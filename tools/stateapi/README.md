# MainUI State API

Lets MainUI save and load states in an Android emulator directly, with broadcasts, instead of
pressing hotkeys with root. The emulators' MainUI builds
([MainUI-Android](https://github.com/MainUI-Android): Dolphin, melonDS, Flycast, ARMSX2, ARMSX3,
hakuX, PPSSPP, Azahar, Mupen64Plus AE, SeedlessDS, MAME4droid, Joey64, ARMSX1 and Arqulation's arqNES,
arqATR, arqGEN, arqSAT, arqSNES, arqPSX, arqN64 and arqGBA) carry it; MainUI's side is
`app/src/main/java/.../emu/StateApi.kt`.

## Protocol (version 2)

- The emulator declares `<meta-data android:name="io.github.mainui.STATE_API" android:value="2"/>`
  in its application and an exported receiver
  `io.github.mainui.stateapi.MainUIStateApi$Receiver` for `io.github.mainui.stateapi.COMMAND`.
- MainUI sends that broadcast to the emulator's package (foreground queue) with extras `command`
  (`save` / `load` / `status`), `slot` (0-based; `-1` is MainUI's own resume state, never one of the
  user's slots), `request` (an id), `reply_to` (MainUI's package), `wait_ms` (how long to wait for
  the game to be ready, 15000 by default), `settle_ms` (how long it must have been ready, 300 by
  default) and `not_before` (`SystemClock.uptimeMillis`: only a game attached at or after it counts).
- The emulator waits for the best moment ([`MainUIStateApi.waitReady`](MainUIStateApi.java)): a game
  attached, running and ready (unpaused, not loading, not in its menu: whatever the emulator can tell)
  steadily for `settle_ms`. Then it saves or loads on a worker thread and answers with
  `io.github.mainui.stateapi.RESULT` to `reply_to`: `request`, `ok`, `error` (words for the user),
  `path` (save), `version`; `status` answers `running`, `ready`, `slots`, `slot_times` (ms, 0 =
  empty) and `resume_time`.
- Version 2: `pause` and `resume` are carried out at once (not behind a waiting save or load):
  the game pauses the way the emulator's own menu pauses it, sound included, while MainUI's menu is
  over it. MainUI freezes (SIGSTOP) emulators without it, and a frozen app's audio stream can be
  reclaimed, leaving the game without sound. A save or load comes after `resume`.
- The emulator must not be frozen while a command is under way: MainUI thaws it first.

## Files

- `MainUIStateApi.java`: the emulator side, the same file in every fork
  (`io/github/mainui/stateapi/`); each fork adds an `Emulator` adapter (`isRunning`, `isReady`,
  `slotCount`, `save`, `load`, `slotTime`, `pause`, `resume`, and where the emulator has a pause
  of its own, `liftOwnPause` / `restoreOwnPause` around a save or load) and attaches it while a
  game runs. `resume` lifts only a pause `pause` made: a game the user paused stays paused.
- `ci.sh`: the forks' CI helper (`.github/mainui/ci.sh` in each): nightly upstream merge, the stable
  release to build (upstream's newest release matching the fork's tag pattern, again when the
  patch's fingerprint in its notes is not the current one), the patch's net change applied onto
  it (or, for a release whose code it doesn't fit, the fork's `.github/mainui/stable/<tag>.patch`:
  the patch outside `.github` with its conflicts resolved on that tag, first line
  `MainUI patch <patch_id>` naming the patch it was made from: one made from an older patch is
  refused, and a new one is built again), version numbers, signing (organization secrets `MAINUI_KEYSTORE` (base64),
  `MAINUI_KEYSTORE_PASSWORD`, `MAINUI_KEY_ALIAS`, `MAINUI_KEY_PASSWORD`) and publishing.

## Forks

| Fork | Upstream | Adapter | Resume state |
|---|---|---|---|
| dolphin-mainui | dolphin-emu/dolphin | `DolphinStates.kt` (slots 0-9: Dolphin's own) | `StateSaves/<game id>.mainui.sav` |
| melonDS-android-mainui | rafaelvcaetano/melonDS-android | `MelonStates.kt` (slots 0-8) | `<rom>.mainui` beside the slots |
| flycast-mainui | flyinghead/flycast | `FlycastStates.java` + JNI (`gui_mainuiState`) | slot 99 |
| ARMSX2-mainui | ARMSX2/ARMSX2 | `Armsx2States.java` (`saveStateToSlot` / `loadStateFromSlot`) | slot 99 |
| armsx3-mainui | ARMSX2/ARMSX3 | `Armsx3States.kt` (waits for RPCS3's stop-and-restart) | slot 99 |
| hakuX-mainui | rfandango/hakuX | in `NativeCoreActivity` (a load restarts the core: it answers first) | slot 99 |
| ppsspp-mainui | hrydgard/ppsspp | `PpssppStates.java` + JNI in app-android.cpp (SaveState::SaveSlot / LoadSlot, answered on PPSSPP's callback) | slot 99 |
| azahar-mainui | azahar-emu/azahar | `AzaharStates.kt` + JNI in native.cpp (MainUI's 0-9 are Azahar's 1-10) | slot 99 |
| mupen64plus-ae-mainui | mupen64plus-ae/mupen64plus-ae | `MainUIStates.java` in the emulation process (the core's slots, its save / load complete callback) | MainUI/resume.st |
| SeedlessDS-mainui | SapphireRhodonite/SeedlessDS | in `EmulatorActivity` (the core's slots, written by the emulation thread) | slot 99 |
| MAME4droid-Current-mainui | seleuco/MAME4droid-Current | `Mame4droidStates.java` (MAME's save / load key, then the position key); CI takes the MAME core from upstream's release APK | position "m" |
| Joey64-MainUI | JoeysRetroHandhelds/Joey64 | `Joey64States.kt` (MainUI's 0-9 are Joey64's Slots 1-10, on Joey64's state thread; none in a netplay room, no loads in Hardcore); CI takes the native parts upstream doesn't commit (core, librashader, vosk, Vulkan drivers) from upstream's release APK, or builds the core `core-version.txt` names from joey64-core | `files/mainui/<save name>.state` |
| ARMSX1-mainui | ARMSX2/ARMSX1 | `Armsx1States.kt` (MainUI's 0-9 are PSX Lab's slots 0-9, the picker's Slot 1-10, through the picker's calls on its emulation thread; ARMSX1's own pause is kept through a save or load) | slot 99 |
| arqNES-mainui, arqATR-mainui, arqGEN-mainui, arqSAT-mainui, arqSNES-mainui, arqPSX-mainui, arqN64-mainui, arqGBA-mainui | Arqulation/arqNES ... Arqulation/arqGBA | `mainui/`, the same in each: `ArqStates.java` and `mainui.c` (the app's slots 0-9, on its thread between passes of its main loop), `ArqLaunch` (starts a game: the app's own activities take none) and `arqulators.patch`, which CI applies to the app (Arqulation/Arqulators, a submodule kept as upstream's) | `<game>.state.mainui` beside the slots |

Not patched: RetroArch (its official Android builds already have network commands, which MainUI
uses), RPCSX (its emulator core is a separate library the app downloads; it has no state calls).

Every fork's default branch is upstream plus the patch commits; keep the patch small and in new
files where possible, so nightly merges stay clean.
