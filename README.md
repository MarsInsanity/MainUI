# MainUI for Android

An OnionOS / Miyoo MainUI style frontend and home screen for Android handhelds,
built for the **Retroid Pocket Mini V2** (rooted with Magisk). It keeps what
Android does well (fast standalone emulators, RetroArch, Android games and apps)
and puts a Miyoo Mini style interface in front of it, so you rarely need the
stock launcher.

> Status: tested on an Android 11 emulator at the Mini V2's 1240x1080 resolution, with
> RetroArch 1.22.2 (Gambatte, mGBA, Yabadabadoo) and root. Tested there: launching games,
> pausing them behind the in-game menu, the Game Switcher, downloading cores, the App Store
> (F-Droid index, install), the theme downloader and OnionOS themes.
> Only partly tested on real Retroid hardware so far; see [Known limitations](#known-limitations).

| Main menu | Games | More systems |
|---|---|---|
| ![Main menu](docs/screenshots/main-menu.png) | ![Games grid](docs/screenshots/games-grid.png) | ![Games grid page 2](docs/screenshots/games-grid-2.png) |

| In-game menu (Home in a game) | Game Switcher (hold Home) | Game list (Logiqx DAT names) |
|---|---|---|
| ![In-game menu](docs/screenshots/ingame-menu.png) | ![Game Switcher](docs/screenshots/game-switcher.png) | ![Game list](docs/screenshots/game-list.png) |

| Controls (Home button) | RetroArch cores | About |
|---|---|---|
| ![Controls](docs/screenshots/controls.png) | ![Cores](docs/screenshots/cores.png) | ![About](docs/screenshots/about.png) |

| Apps | App Store (F-Droid repos) | Theme downloader (OnionUI/Themes) |
|---|---|---|
| ![Apps](docs/screenshots/apps.png) | ![App Store](docs/screenshots/app-store.png) | ![Theme downloader](docs/screenshots/theme-downloader.png) |

| App Store > Emulators | An emulator's page |
|---|---|
| ![Emulators](docs/screenshots/emulators.png) | ![Emulator page](docs/screenshots/emulator-page.png) |

Screenshots use the bundled **MainUI** theme and placeholder roms; any OnionOS theme replaces the look.

## Features

| # | Feature | How it works |
|---|---------|--------------|
| 0 | **Default theme** | A blue OnionOS-format theme ("MainUI") ships with the app: gradients, card tiles, and its own picture for **every** system MainUI knows (126 + Android): the console, handheld or computer itself (no logos), including PS2, PS3, Vita, Switch, Xbox, Wii, GameCube and 3DS. No two systems share an icon. OnionOS themes that lack an icon for a system use OnionOS's default icons, then this theme's. "MainUI Classic" keeps the old flat look. Generated in the [MainUI themes repository](https://github.com/MainUI-Android/themes) (`kit/make_mainui_theme.py`, system pictures in `kit/system_glyphs.py`). |
| 1 | **OnionOS theme support** | Reads Onion `config.json` (title / hint / list / grid / currentpage / total / batteryPercentage / hideLabels / frame), with the same defaults and fallback rules as Onion's `theme_loadFromPath()`. Uses `skin/*.png`, `skin/extra/*`, `icons/*.png`, `icons/sel/*.png`, `icons/app/*.png`, `sound/change.wav`, `sound/bgm.mp3` and `preview.png`. Anything a theme lacks comes from OnionOS's own fallback files where OnionOS has one, otherwise MainUI draws it, so partial themes still look complete. |
| 2 | **OnionOS layout** | Header and footer bars, 1x4 main menu that slides one tile at a time instead of paging (so no half-empty last page; one dot per tile), 4x2 games grid, 60 px small / 90 px large lists anchored like Onion's (the selection bar keeps its rounded ends when a game's picture makes the list narrower: its middle is shortened, not its end cut off), `A SELECT  B BACK` hints, `n/total` status. Optional **row view**: on the Games screen, the systems as the main menu's own tall tiles (the theme's blank `bg-home-tile-f/n` when it has one, as MainUI's theme does; an OnionOS theme's own Games tile with its picture taken out; otherwise the same tile drawn in the theme's accent: gradient, glowing border and underline when selected, faint bordered cards otherwise; with the system icon, glowing when selected, the name shrunk or put on two lines to fit, and the game count) sliding the same way, with its page dots (one per system, or per group when they don't fit) instead of arrows; as the home screen, the grid's cells in one scrolling row. Games lists Search, then Android, then the systems. |
| 3 | **dArkOS folder structure** | `roms/<system>/` with dArkOS folder names for 120+ systems (generated from the dArkOS wiki), plus `ps2`, `ps3`, `psvita`, `switch`, `xbox`, `wii`. **Create dArkOS folders** asks for Internal storage or SD card and only adds missing folders: existing rom folders are used as they are. Rom folders anywhere can be added with a folder browser. Artwork from `gamelist.xml`, `images/`, `media/images/`, `Imgs/` (Onion) and more, on either volume. Full `gamelist.xml` parser and writer, and **Logiqx DAT** (`.dat`, Skraper's generic profile) as an alternative or addition (Settings > Library > Game metadata). Folders without playable files (e.g. RetroArch's per-core save folders) are hidden. |
| 4 | **Scraper** | ScreenScraper (multi-threaded: uses the `maxthreads` your account allows, honours per-minute limits, CRC/MD5/SHA1 matching, region and language priority, 8 media types) plus box art without an account from **GameTDB**, **libretro thumbnails** and the **LaunchBox Games DB**, matched exactly by game id, CRC or the serial in the cartridge / disc header, then by strict title only. Saves images to the **SD card or internal storage** and updates `gamelist.xml`. Runs as a foreground service. |
| 5 | **Emulator / core detection** | Detects RetroArch and its cores wherever they are: the `libretro_directory` from `retroarch.cfg`, `/data/data/<pkg>/cores`, the app's native libraries and split APKs (Play Store builds), re-checked when you come back to MainUI and before every launch. 25+ standalone emulators (ES-DE's launch rules). Per-system and per-game core selection like Onion (`SELECT` on a game > Core). **Missing cores are downloaded** from the libretro buildbot (same files as RetroArch's Online Updater) when you launch a game or pick one; *Get cores for my games* fetches one for every system that has roms but no core. Custom builds go in `MainUI/cores`. |
| 6 | **Rom search** | Search tile in the games grid (or `Y` on most screens): on-screen keyboard (A types, B deletes, START or OK confirms, SELECT or CANCEL leaves without changes), results across every system and Android games. |
| 7 | **Game Switcher** | Onion's GameSwitcher: full screen screenshots of recent games, `LEFT/RIGHT` browse, `A` resume, `X` remove, `Y` view mode, `SELECT` play time, `UP/DOWN` brightness, `gs-top-bar` / `gs-bottom-bar` / `gs-legend` / `lum0-10` theme art. Like Onion: the footer shows **A RESUME / B BACK** and the game count (a theme's `gs-bottom-bar` replaces it), and the legend (Y view, X remove, SELECT time, START full screen) shows for 5 s on entering and after SELECT, drawn by MainUI when the theme has no `gs-legend`. |
| 8 | **Apps menu** | Every launchable Android app with its icon. `Y` hides an app; hidden apps live in their own **Hidden apps** menu (with *Edit hidden apps...* to toggle any app). `SELECT` for app info, uninstall, move to Android games or to Ports. |
| 9 | **Theme Switcher + downloader** | Full screen previews, applies instantly, installs `.zip` themes dropped into a `Themes` folder. **Theme Downloader** browses the [OnionUI theme repository](https://github.com/OnionUI/Themes) on GitHub (200+ themes, the repository's featured ones first) with previews: `A` get, `Y` get and apply, `START` refresh. |
| 10 | **Android system** | An "Android" system for native games. Add games by hand (`SELECT` on an app in Apps > *Move to Android games*, or `SELECT` on the Android tile > *Add an Android app...*) or let MainUI sort apps that declare themselves games into it automatically on install. `SELECT` on a game: move it back to Apps or to Ports, hide it, **uninstall it**. |
| 10a | **Emulators** | A main menu entry with the emulator apps (RetroArch and every emulator MainUI knows, found by themselves), out of the Apps list. `SELECT` in Apps > *Move to Emulators* adds any other app; `SELECT` on an emulator: move back to Apps, hide, app info, uninstall. Settings > User interface > *Show Emulators*. **HOME works in an emulator opened by itself** too (from here, Apps, or a game started in its own menu): the in-game menu opens for it, so its Save / Load keys can be set there. It isn't added to Recents. |
| 10b | **Ports** | A **Ports** system for unofficial ports (Android builds of PC games: Doom, Quake, SM64...), tied to the rom root's `ports` folder like any other system. Put an Android app there with `SELECT` on it in Apps (or in Games > Android) > *Move to Ports*, or `SELECT` on the Ports tile > *Add an Android app...*. See [Ports](#ports). |
| 11 | **Process manager** | The apps that are running, one row per app, with memory and CPU; the current game and apps MainUI launched come first. Only apps you open yourself are listed: System UI, Google Play services, the keyboard, the launcher, accessibility services and other parts of Android are never offered. Switch to one, force stop one, or stop everything MainUI launched (root). **Hold Back anywhere** for a compact version: a rounded panel over the app in front (which stays visible around it), with A switch, X twice to stop, Y refresh, B or a tap outside to close. |
| 12 | **In-game menu** | Press **Home** in a game: the game is paused, then a Miyoo style menu appears over it (one press, flush with the top of the screen) with **Continue, Save / Load, Native Menu, Game Switcher, Exit Game**. Hold Home for the Game Switcher; both are configurable, also for Home inside MainUI. See [Emulators](#emulators) for what Save/Load can do per emulator. |
| 13 | **App Store** | Controller driven client for F-Droid compatible repositories (F-Droid and IzzyOnDroid by default, add your own with `?fingerprint=`): signed index verification, search, categories, updates, install (silent with root, otherwise Android's installer). Downloads (indexes, APKs, cores, themes) use up to 6 parallel connections when the server supports ranges, an unchanged index is not downloaded again, repositories refresh at the same time, and the mirrors listed in a repository's signed index are used if the repository itself fails. Its **Emulators** section lists every emulator MainUI can launch, what it runs, and installs it from the best source: an F-Droid repository (RetroArch, PPSSPP, Dolphin...), the project's latest GitHub release (Azahar, Flycast, melonDS, MAME4droid, hakuX, Vita3K, ARMSX1, ARMSX2, ARMSX3, RPCSX, PICO-8; when a release has builds per Android version or CPU level, the newest one this device can run), retroarch.com, or the project's own download page (DuckStation); otherwise it opens the Google Play page or website. Launching a game whose emulator is missing offers its page. |
| 14 | **About** | Device, chipset, CPU, display, RAM and storage use, battery, MainUI / Android / kernel versions, root and RetroArch status. *Build number* opens Developer options (turning them on first with root). |
| 15 | **Touch** | Tap to select / open, tap the button hints (`B BACK` etc.), drag to scroll, swipe to change page. |

## Install

1. Build (see below) or download the APK and install it.
2. Open MainUI. The setup screen walks you through:
   - **All files access** (required, to read roms and themes).
   - **Set MainUI as home app** so the Home button returns to it.
   - **In-game menu overlay**: Android Settings > Accessibility > *MainUI in-game menu*. On Android 13
     and newer, an APK installed from a file has it greyed out ("Restricted setting"): open
     Settings > Apps > MainUI, then the three-dot menu > *Allow restricted settings*, and turn it on
     again (Setup has a shortcut to App info).
   - **Root**: grant MainUI superuser in Magisk (core detection, process manager, key injection, force stop).
3. In **Settings > Emulators & cores**, run **Configure RetroArch for MainUI** once. It makes RetroArch
   pause itself while MainUI's menu is open, flush in-game saves every 10 s, auto save / load states,
   treat MainUI's virtual keyboard as a keyboard (`input_android_physical_keyboard`), set its keyboard
   hotkeys F1 / F2 / F4, and turns on the network command port (used by RetroArch builds that include
   it; the official Android builds don't, see below). It also takes out the Save / Load State
   controller binds MainUI 0.1.59-0.1.61 added (key codes 132 / 134), leaving binds of your own.
   MainUI applies newer settings by itself the next time a RetroArch game starts while RetroArch is closed.
   With root, MainUI presses RetroArch's Save, Load and Menu hotkeys on its own keyboard. RetroArch
   counts at most three keyboards per run (the volume keys included) and takes a later one for a
   controller with a port, so MainUI's keyboard introduces itself (a Ctrl tap) as soon as a RetroArch
   game is up (once per RetroArch process; not before every hotkey, which made each Save / Load slower).
   **Nothing is injected as the handheld's controller**: since Android 12 an injected event arrives
   from device -1 ("Virtual") whatever device it names, and RetroArch made that a new controller with
   a port (port 1 when it came first). MainUI 0.1.5x did that for Save / Load and for handing back
   moved triggers; that phantom controller is gone once RetroArch restarts.
   What MainUI did around games (launches, the in-game menu, save / load keys, auto load) is written to
   `MainUI/logs/session.txt`, to send along with a problem report.
4. **Settings > Emulators & cores > RetroArch cores > Get cores for my games** downloads a core for
   every system you have roms for (root).

## Storage layout

```
<SD card or internal storage>/
├── roms/                    dArkOS layout (also roms2/)
│   ├── gba/
│   │   ├── Game.gba
│   │   ├── gamelist.xml     names, descriptions, image paths (ES / Skraper / MainUI scraper)
│   │   └── images/Game.png  artwork (also media/images, Imgs, downloaded_images, boxart)
│   ├── psx/ snes/ nds/ ...
│   ├── ports/
│   │   ├── Doom 64.android  an Android app in the Ports system (its package name inside)
│   │   └── images/Doom 64.png
│   └── bios/
├── Themes/                  OnionOS themes (folders or .zip)
└── MainUI/
    ├── config/              recents, favorites, Android games, hidden apps, core choices, play time
    ├── Screenshots/         Game Switcher screenshots
    ├── States/              save slot thumbnails
    ├── Fonts/               extra fonts themes may reference
    ├── theme_overrides/     like Onion's Saves/CurrentProfile/theme (config.json + skin/ overrides)
    ├── cores/               custom RetroArch cores to install (<name>_libretro_android.so or .zip)
    └── emulators.json       optional: your own emulator launch recipes
```

Settings > Library & storage > **Create dArkOS folders** creates every rom folder for you on the
volume you pick, and never touches folders that already exist. **Rom folders** adds other folders
with a folder browser (no typing paths).
Folder names come from the [dArkOS emulator list](https://github.com/christianhaitian/dArkOS/wiki/dArkOS-Emulators-and-Ports-information);
`tools/gen_systems.py` regenerates `app/src/main/assets/systems.json` from that wiki page.
Android-only systems were added with the same naming: `ps2`, `wii`, `switch`.

### Ports

The **Ports** system is the `ports` folder of a rom root (`roms/ports`, any letter case), so it is
read like every other system: names and descriptions from its `gamelist.xml`, art from
`ports/images/<Name>.png`, sub folders as folders. It is listed in Games even before the folder
exists (Settings > User interface > *Show Ports system*); adding the first port creates the folder
in the first rom root.

An **Android app** becomes a port with *Move to Ports* (`SELECT` on it in Apps or Games > Android),
or *Add an Android app...* (`SELECT` on the Ports tile in Games). MainUI then writes a
small text file into the ports folder, `<App name>.android`, whose first line is the app's package
name:

```
# Doom 64 (lines starting with # are comments)
com.nightdive.doom64ex
```

You can make these by hand too (on a PC, for apps you'll install later). A port is listed in Games >
Ports only: not in Apps or Games > Android, and Android games auto-sort leaves it alone. It starts
like an Android game (recents, favorites, Game Switcher, play time; the in-game menu has no save
states). Without its own art it shows the app's banner or icon. `SELECT` on it: *Move back to Apps*
or *Move to Android games* (both delete its `.android` file), favorites, hide, *Uninstall game* (once
it is uninstalled, from here or anywhere else, its `.android` file and its Recents / Favorites
entries go too).

[PortMaster](https://portmaster.games/) ports (a `.sh` script each, plus a data folder) can stay in
the same folder: they don't run on Android, so MainUI doesn't list them yet, only counts them on
the empty Ports screen. The `ports` folder is no longer skipped as a non-rom folder.

When a game exists on both the SD card and internal storage the lists merge them.
Artwork is looked up at the same relative path on every volume, so images scraped to
internal storage work for roms on the SD card and the other way round.

## Themes

MainUI ships with its own theme, **MainUI** (blue, with art for every system). It is a normal OnionOS
theme and can be copied to a Miyoo Mini.

MainUI's other themes live in their own repository, [MainUI-Android/themes](https://github.com/MainUI-Android/themes)
(licensed CC BY-NC 4.0): each with its own fonts and its own style for every system's icon, made with the
theme kit there, which also builds the MainUI theme. **Apps > Theme Downloader** lists them first, as
"MainUI theme", and marks one whose installed copy is older than the repository's with "update" (A
installs the new one over it). They are OnionOS themes too. Themes earlier versions of MainUI came with
are moved into `Themes/` on the first start, so they stay in the Theme Switcher.

The Theme Downloader also lists the [OnionUI theme repository](https://github.com/OnionUI/Themes)'s themes.
Or copy an OnionOS theme folder (or its `.zip`) into `Themes/`, then pick it in **Apps > Theme Switcher**.
A pack folder copied as it is ("Material (6-pack)") lists each theme in it, and a `.zip` with the pack's
folder on top installs each theme. Systems a theme has no icon for get OnionOS's own default icons, as
on a Miyoo, and systems OnionOS doesn't have (PS2, Switch...) the MainUI icons (Settings > User
interface > *OnionOS icons for missing systems* off: the MainUI icons for all of them, one style). The
same goes for apps: OnionOS's default app icons for those a theme has none for.

Like a Miyoo, a theme without one of OnionOS's own `skin/extra/` pictures gets OnionOS's (toggles,
Game Switcher arrows, legend and brightness bar), and a theme folder without `config.json` gets the
settings of OnionOS's default theme. Colours are read as a Miyoo reads them: `#DDDDDD;` works, and
values stock MainUI can't read (`#000`, `white`, `rgba(...)`) keep the default, except the battery
percentage, which OnionOS draws and reads with its own rules (`#000` and `white` are black there).

What MainUI draws that OnionOS has no picture for follows the theme's own pictures: the Emulators
tile is the theme's Games tile with its picture swapped for a handheld in the picture's colour, X / Y /
START buttons are its A button with another letter, and toggles, panels and progress bars take the
colour of its selection bar. Themes whose footer picture carries the hints (GBOnion, Onion Boy, win98...)
show only their own A / B there, as OnionOS does. Like OnionOS, MainUI shows `background.png` turned
180 degrees: themes store it upside down. The main menu and Games grid of a theme without a
`"mainui"` block are laid out like the Miyoo's: tile pictures at their own size on its 155 px slots
(full-screen ones too), one dot per entry, bars and hints under the tiles, the battery (composed as
OnionOS composes it) and the Wi-Fi signal (`icon-wifi-signal-01..04`) over them, the grid's names in
the grid1x4 font and its page number in the footer. List text is bold whatever the font, as OnionOS
draws it.

Differences from a Miyoo Mini, due to the screen:

- The Retroid Pocket Mini V2 screen (1240x1080) is narrower than 4:3. MainUI keeps the theme's
  640 px width and gains about 77 px of height (a 640x557 canvas). Header and footer stay at the
  top and bottom, content is centred, and lists show one extra row.
- Systems whose folders are empty stay hidden (unless *Show empty systems*), but a folder with files
  MainUI can't play is shown as "no playable files", and opening it lists what it found and what that
  system takes ("Found: 2 .7z, 1 .xbe / XBOX games must be: .iso .xiso .cso .cci .zip").
- **Xbox and GameCube games in .zip files**: hakuX opens .iso / .xiso / .cso / .cci images and Dolphin
  (standalone or RetroArch core) .iso / .gcm / .rvz / .gcz / .wia / .wbfs / .ciso..., but neither opens
  archives, so the first time a zipped game is started MainUI offers to unpack its image next to the zip
  (`Halo.zip` -> `Halo.iso`; progress on screen, B stops, free space checked first, never a half
  written image left behind), then asks whether to delete the zip, and launches. From then on the
  image is launched and the zip is no longer listed. Systems opt in with `"unzip"` in systems.json.
- **Settings > Device**: the handheld's own settings without leaving MainUI: brightness (0-100% in
  tens), auto brightness, media volume, screen timeout, Wi-Fi, Bluetooth and battery saver, plus
  Android's display and sound pages. Brightness, auto brightness and timeout need MainUI's "modify
  system settings" permission (a row offers it) or root; Wi-Fi, Bluetooth and battery saver can only be
  switched by apps with root (`svc wifi`, `cmd bluetooth_manager`, `cmd power set-mode`), so without
  root those rows open Android's own panel.
- **Haptic feedback** (Settings > User interface, *Light* by default; Off / Light / Medium / Strong): a
  short pulse when the selection moves (d-pad, L/R paging, swipes) and a firmer one for buttons and
  taps, in MainUI and its in-game menu. Timed pulses long enough for a handheld's rumble motor to
  spin up on a single press (35-85 ms, starting with a short full-strength kick), sent to every motor found: Android's vibrator and the built-in controller's
  (where many handhelds have theirs, the way games rumble). They count as media vibration (game
  rumble), not touch feedback, and follow MainUI's setting; moves are spaced at least 45 ms apart so
  holding a direction doesn't become a buzz. Choosing a level says so if no motor is found.
- The top bar clock (Settings > User interface > *Show clock*) is 24-hour, 12-hour or like Android's
  own setting (*Clock format*).
- Backgrounds (Settings > User interface > Background fit: Auto / Crop / Stretch / Fit): on Auto an
  OnionOS theme's is shown 1:1 as on a Miyoo, its header and footer rows behind the bars on a taller
  screen (full-screen main menu pictures likewise) and its edges at the sides of a wider one, with a
  row or column stretched across the gaps; MainUI's own themes' are cropped to fill the screen. On a
  wider screen an OnionOS theme's header and footer stay in the centred 640 px column, their bars'
  end columns stretched to the edges.
- Fonts that Onion ships (`/mnt/SDCARD/miyoo/app/...`) are matched by file name. BPreplay, Exo 2 and
  Adobe Blank are bundled. Helvetica and Microsoft YaHei are not, because of their licences, so the
  system font is used instead (regular, or bold for `HENB.TTF`). A font a theme names but doesn't
  ship falls back as on a Miyoo: Exo 2 for hints and the battery, `HENB.TTF` (the system bold font
  unless it is in `MainUI/Fonts/`) for titles, lists and the grid. You can drop font files into
  `MainUI/Fonts/`.
- Theme authors can add an optional `"mainui": { "accent": "#RRGGBB", "panel": "#AARRGGBB", "background": "#RRGGBB" }`
  block to choose those colours instead.

## Controls

| Where | Button | Action |
|-------|--------|--------|
| Everywhere | D-pad / left stick | Move (held = repeat) |
| | A / B | Select / Back (swap in Settings > Controls) |
| | L1 / R1 | Page up / down |
| | L2 / R2 | Jump to previous / next letter |
| | Home | Main menu, then Game Switcher; hold: Game Switcher (configurable) |
| Main menu / grid | SELECT | Game Switcher (grid: system options) |
| | Y | Search |
| | START (grid) | Rescan roms |
| Game list | Y | Toggle favorite |
| | X | Search this system's games |
| | SELECT | Game options: favorite, core for this game (*Default* follows the system's core), system core, scrape, info, **Hide ROM** / **Unhide ROM** (for files that must stay but aren't games; known arcade BIOS sets such as `neogeo.zip`, `pgm.zip`, `qsound.zip` are hidden by themselves; *Settings > Library & storage > Show hidden games* lists them, marked "hidden"), **Delete ROM** (asks first; also deletes the files that belong to the game: `.cue` / `.gdi` tracks, `.m3u` discs, CloneCD / Alcohol companions, the zip an image was unpacked from, its box art and gamelist entry, never a track another game uses) |
| Games / a system's list | SELECT on a system, or the system's "No games found" screen | **Unzip all N .zip / .rar files**, for systems whose emulators can't open them (Game & Watch's `.mgw`, disc images...; never arcade, which plays zips): looks inside the archives first and only touches those holding games the system plays (RAR4 and RAR5, solid and multi-part `.part1.rar` / `.r00` sets, read with [junrar](https://github.com/junrar/junrar); password-protected or damaged ones are listed, not tried), then offers *Unzip all, then delete them* (needs room for all of it; the zips go only at the end, and none if it was stopped or ran short, so running it again finishes the job), *One at a time, delete each* (needs room for the biggest zip's contents only: for a card that can't hold the games twice) or *Unzip, keep the zips* / *archives* (needs room for all of it), each only when that storage (SD card or internal) has the room plus 64 MB, and says what it needs and what is free. Each archive is unpacked next to itself (its folders kept, readmes and Mac files left out) through a temporary `.part` file, never over an existing file (a different file of the same name keeps its archive), and an archive (all its parts) is deleted only once all of it is out. Progress with STOP; a folder MainUI can't write to is unzipped with root. |
| Game Switcher | A / B / X / Y | Resume / back / remove / view mode |
| | SELECT / UP / DOWN | Play time / brightness |
| In game | Home | In-game menu, opened on the press itself (hold: Game Switcher). A trigger or stick that moves while MainUI's menu or Game Switcher has focus is reported to the game again afterwards (root: one stick axis of that controller moves a hair and back through its own `/dev/input` node, so Android re-sends all its axes as that controller), so a released R2 doesn't stay "held" in it (RetroArch: fast-forward, muted). |
| Anywhere | hold Back | Process manager popup (Settings > Controls > Hold Back) |
| Touch | tap / drag / swipe / long press | Select, tap a hint to use it / scroll / next page / SELECT |

### Emulator controls

*Settings > Controls > Emulator controls* holds one set of buttons for every emulator, and
**Set up emulators** writes it into each installed emulator MainUI knows (root: their settings are
in their private folders). Each emulator is closed first, so it can't write its old settings back;
a file's first change keeps the original next to it as `<file>.mainui.bak`. It sets up Dolphin,
RetroArch, PPSSPP, ARMSX2, Azahar (and Lime3DS), melonDS, SeedlessDS, Flycast, Mupen64Plus AE / FZ
and MAME4droid (2024), official and MainUI builds. Dolphin MMJR, DuckStation, DraStic, NetherSX2 and
the other closed or unresearched emulators are left alone. An emulator that hasn't made its
settings yet says so: start it once, then set up again.

- **Handheld buttons**: which key each button sends (*Face buttons*: press the bottom face
  button, and the four are set by whether it sends A or B), or any button bound by pressing it (handhelds that report odd keys; a d-pad reported as
  a hat counts as its keys), and which axes each analog stick reports, bound by moving it
  (*Automatic*: X / Y on the left, Z / RZ or RX / RY on the right).
- **Hotkeys**: a hotkey button (Select) held with another button: fast forward (R1), screenshot
  (L1), and for Wii games the Home button (Start), turning the Wii Remote sideways (Y) and
  recentering the motion pointer (R3). Holding the hotkey button also presses its own button in
  the game (the Wii Remote's −).
- **Hide touch controls** (on by default): Set up also turns each emulator's on-screen controls
  off. Flycast and Mupen64Plus have no off switch, so theirs are made fully transparent instead
  (Flycast's virtual pad is also taken off the Dreamcast ports, so a touch can't press it).
  MAME4droid then opens its menu when the screen is touched.
- **Wii**: the default controller (Wii Remote + Nunchuk, sideways Wii Remote, Classic Controller,
  or a GameCube controller), the pointer (right stick, tilting the handheld, or the touchscreen),
  and motion controls (the handheld's accelerometer and gyroscope are the Wii Remote's, so shaking
  and tilting the handheld shake and tilt it).

Dolphin gets GameCube controller 1 (`GCPadNew.ini [GCPad1]`, laid out like Dolphin's own gamepad
profile), Wii Remote 1 as the default controller (`WiimoteNew.ini [Wiimote1]`), a Wii Remote
profile for each way to play (`Config/Profiles/Wiimote/MainUI ….ini`), and hotkeys
(`Hotkeys.ini`, read by Dolphin builds from September 2026 on: fast forward, screenshot, and slot 1
save / load on MainUI's keyboard keys, which MainUI presses for Save / Load when Dolphin has no
State API). Each Wii game can be played its own way: **Wii controller...** in its options
(SELECT) writes `GameSettings/<disc id>.ini [Controls] WiimoteProfile1`, which Dolphin loads when
the game starts. Some games are set already (sideways: New Super Mario Bros. Wii, Kirby's Return to
Dream Land, Donkey Kong Country Returns...; Classic Controller: Xenoblade, Monster Hunter Tri...;
GameCube controller: Smash Bros. Brawl, Mario Kart Wii); *Automatic* goes back to that.
Dolphin names the handheld's controller by its Android name and number, so a controller plugged in
before it at boot can take its number: set up again then.

The others get player 1's controller by position, each system laid out like its own controller
(the bottom face button is A on a GameCube or Dreamcast pad, Cross on a PSP, B on a DS or 3DS), the analog sticks and triggers the handheld has, and hotkeys:

| Emulator | What it gets |
|---|---|
| RetroArch | `retroarch.cfg` player 1 binds (they win over the controller's autoconfig profile); hotkey button with fast forward and screenshot |
| PPSSPP | `controls.ini [ControlMapping]` (and each game's own `_ppsspp.ini`); menu on L2, fast forward on R2 and the hotkey combo, screenshot combo, save / load keys |
| ARMSX2 | its settings' `pad.map.*`; fast forward and screenshot combos, save / load keys; holding Back no longer exits |
| Azahar | `config.ini [Controls]`, or the older settings form; fast forward on R3, swap screens on L3, save / load keys |
| melonDS | `controller_config.json`; fast forward on R2, swap screens on L2, save / load keys |
| SeedlessDS | its active key profile; fast forward on R3, swap screens on L3 |
| Flycast | `mappings/Android_<controller>.cfg` (and `_arcade` for Naomi / Atomiswave: coin on Select); fast forward and screenshot combos (Flycast 2.6+); save / load on MainUI's keyboard (its own mapping file) |
| Mupen64Plus | a "MainUI" controller profile chosen for player 1; C buttons on the right stick (the d-pad without one; the stick on the d-pad without sticks), Z on L2, fast forward on R2 (held), save / load keys. Hold-to-trigger for menu buttons is turned off so the load key works on a tap |
| MAME4droid | its key map, under the id it keeps for the handheld's controller: button 1 on the right face button, coin on Select |

Emulators without button combos put their hotkeys on buttons their system doesn't have.

Set up also gives each emulator MainUI's game folders for its systems (`Roms/gc` and `Roms/wii`
for Dolphin, on every storage that has them), so it lists those games itself and can open the
ones MainUI starts. Most emulators open games through Android's folder access, which normally
takes the folder picker in each one: MainUI gives it with root instead (it plays the picker's
part, keeps each folder, passes it on and makes the emulator's access lasting), then adds the
folders to the emulator's own list (Dolphin's game paths, PPSSPP's start folder and pinned
folders, ARMSX2's, melonDS's, SeedlessDS's and Flycast's folders, Azahar's games folder,
MAME4droid's ROMs folder: the arcade one). Mupen64Plus has no folder setting: it lists a game
once it has opened it. RetroArch opens games by path: it gets All files access and starts Load
Content in the ROMs folder.

## Emulators

RetroArch cores come from the dArkOS list (default core first), followed by any other
installed core whose `.info` file lists a matching extension.

Standalone launch recipes follow [ES-DE](https://es-de.org)'s maintained Android rules
(`es_find_rules.xml` / `es_systems.xml`), which are kept up to date as emulators change their
package or activity names. The in-game menu's Save/Load support depends on what each emulator
exposes:

| Emulator | Systems (folder) | Save / Load from MainUI's in-game menu |
|---|---|---|
| RetroArch (all cores) | everything | Official Android builds: **Save / Load** through RetroArch's keyboard hotkeys (F2 / F4, root), **slots 0-9** (F7 / F6 step RetroArch's slot), *Native Menu* = F1. Builds with network commands: slots 0-9 while paused |
| ARMSX2 | PS2 (`ps2`) | **MainUI build: slots 0-9**; official: hotkeys F1 / F3 (PCSX2's defaults) |
| NetherSX2 / AetherSX2 | PS2 (`ps2`) | Hotkeys F1 / F3 |
| ARMSX3 | PS3 (`ps3`: disc images, game folders, `.ps3` files holding a title ID) | **MainUI build: slots 0-9**; official: none from MainUI |
| RPCSX | PS3 (`ps3`, `.ps3` files holding the title ID of a game installed in RPCSX; root) | No save states |
| Vita3K | PS Vita (`psvita`, `.psvita` files holding the title ID) | No save states |
| hakuX | Xbox (`xbox`) | **MainUI build: slots 0-9**; official: through hakuX's own menu |
| PPSSPP | PSP (`psp`) | **MainUI build: slots 0-9**; official: hotkeys F2 / F4 (PPSSPP's keyboard defaults) |
| DuckStation | PS1 (`psx`) | Hotkeys F2 / F1 (DuckStation's defaults: F1 loads, F2 saves) |
| [ARMSX1](https://github.com/ARMSX2/ARMSX1) | PS1 (`psx`) | **MainUI build: slots 0-9** (its picker's Slot 1-10); official: through its own menu (Back) |
| melonDS | DS (`nds`) | **MainUI build: slots 0-8**; official: hotkeys F1 / F2 |
| DraStic | DS (`nds`) | Hotkeys F1 / F2 |
| SeedlessDS (open source, DraStic's core rebuilt from source) | DS (`nds`) | **MainUI build: slots 0-9**; official: through its own menu |
| Dolphin | GameCube / Wii (`gc`, `wii`) | **MainUI build: slots 0-9**; official: hotkeys F1 / F2 |
| Azahar | 3DS (`3ds`) | **MainUI build: slots 0-9** (Azahar's 1-10); official: hotkeys F1 / F2 |
| Lime3DS, Citra, AzaharPlus | 3DS (`3ds`) | Hotkeys F1 / F2 |
| Flycast | Dreamcast, Naomi, Atomiswave | **MainUI build: slots 0-9**; official: hotkeys F1 / F2 |
| [Joey64](https://github.com/JoeysRetroHandhelds/Joey64) (N64 made for handhelds; the N64 and 64DD default when installed) | N64, 64DD (`n64`, `n64dd`; 64DD disks need its IPL BIOS, set once in Joey64) | **MainUI build: slots 0-9** (Joey64's Slots 1-10; none in a netplay room, no loads in Hardcore); official: through its own pause menu (Back) |
| Mupen64Plus AE / M64Plus FZ | N64 (`n64`) | **MainUI build (of AE): slots 0-9**; FZ / official AE: hotkeys F1 / F2 |
| MAME4droid | arcade | **MainUI build: positions 0-9** (MAME's own save positions; some drivers can't save); official: through its own menu |
| [Arqulation](https://github.com/Arqulation)'s arqNES, arqATR, arqGEN, arqSAT, arqSNES, arqPSX, arqN64, arqGBA (MainUI builds only, see below) | arqNES: `nes`, `fds`; arqATR: `atari2600`, `atari5200`, `atari7800`, `atarilynx`, `atari800`, `atarixegs`; arqGEN: `megadrive`, `segacd`, `sega32x`, `mastersystem`, `gamegear`, `sg-1000`; arqSAT: `saturn`; arqSNES: `snes`, `satellaview`, `sufami`, `sgb`; arqPSX: `psx`; arqN64: `n64`, `n64dd`; arqGBA: `gb`, `gbc`, `gba`, `megaduck` | **MainUI build: slots 0-9** (the app's own slots) |
| Dolphin MMJR, Citra MMJ, Redream, Yaba Sanshiro 2 | | Through the emulator's own menu |
| Eden, Kenji-NX | Switch (`switch`) | No save states |
| PICO-8 ([pico8-android](https://github.com/Macs75/pico8-android): runs your own PICO-8 Raspberry Pi zip from lexaloffle.com) | PICO-8 (`pico-8/carts`, or ES-DE's `pico8`; `.p8`, `.p8.png`) | No save states (PICO-8 has none) |

### MainUI builds (the MainUI State API)

Dolphin, melonDS, Flycast, ARMSX2, ARMSX3, hakuX, PPSSPP, Azahar, Mupen64Plus AE, SeedlessDS,
MAME4droid, Joey64, ARMSX1 and Arqulation's emulators (arqNES, arqATR, arqGEN, arqSAT, arqSNES, arqPSX,
arqN64, arqGBA) also come as **MainUI builds**:
[MainUI-Android](https://github.com/MainUI-Android)'s forks of them, "Dolphin (MainUI)" and so on,
package `<official>.mainui`, installed beside the official app. They take MainUI's save / load
commands directly (the **MainUI State API**, `tools/stateapi`), so for them:

- **Save / Load have slots** (left / right on Save or Load; 0-9, melonDS 0-8: the emulator's own
  slots, the same ones its menu shows), with MainUI's screenshot of each slot. **No root and no hotkeys**
  needed (and no *Save / load keys...*).
- MainUI's **resume state** (Exit Game / the Game Switcher with auto save, loaded when the game starts
  again) is a separate slot of its own, so it never overwrites yours. It is loaded only when it is
  the last thing the game did: after a session that ended another way (MainUI or the emulator closed,
  the emulator stopped in the background) it is older than the game's own saves, and loading it would
  bring back the save data it holds (Dolphin writes the memory card in a state over newer saves), so
  the game starts from its own saves instead. Exiting waits until the emulator has written everything
  (a save the game just made included) before stopping it.
- Commands wait for **the best moment**: the emulator itself waits until the game has booted and runs,
  not paused, not loading, not in its own menu, steadily for a moment, then saves or loads and answers
  once the state is written. Auto load on start therefore needs no *Auto load wait*: the emulator
  loads as soon as the game runs (only *Off* is honoured).
- A failed save or load says why (the emulator's own reason: an empty slot, a memory card being written,
  RetroAchievements hardcore mode...).

MainUI uses the MainUI build when it is installed (it is listed first in each recipe) and the official
app otherwise; any app whose manifest declares the State API is treated the same way. The App Store
offers **Install the MainUI build** first for these emulators (from the fork's GitHub releases), and
Emulator updates keeps it up to date from there; their own in-app updaters are switched off.
Joey64's MainUI build gets box art from Joey64's own covers only: its ScreenScraper login is the
official app's own and isn't in the fork's builds. MainUI starts it without Joey64's own *Continue on
Play* question (*Pick where to start*), since MainUI resumes the game itself; the official app still asks.
Arqulation's official apps take no game from another app, so MainUI starts those games only in their
MainUI builds (through its `ArqLaunch`, with the game's path) and offers the MainUI build when only the
official app is installed (`noLaunch` in `emulators.json`). Both builds keep their states and settings
in shared storage (`.config/<app id>`, `.local/share/<app id>`), so they share them; the MainUI build
needs All files access (it asks on its first start; MainUI gives it with root). Most of those forks have
no stable release yet: MainUI installs their nightly until they do.

How the forks are kept up to date: each is upstream plus a few patch commits. Every night at 00:00
PST its CI merges upstream and builds a *nightly* (pre-release); when upstream publishes a release, CI
builds that release with the patch on top as a **stable** release (`<tag>-mainui`), which is what
MainUI installs. A merge or patch that no longer applies opens an issue (and fails the run) instead of
publishing anything; a maintenance session fixes it. The protocol, the shared Java file and the CI
script are in `tools/stateapi/`.

**PICO-8 with Splore:** while the PICO-8 app is installed, the *Pico-8* system is in Games even without
a carts folder, and its list starts with **Splore** (PICO-8's own cart browser): MainUI starts the app
with a cart named `Splore.p8`, which the app answers with Splore (the file needn't exist; a
`Splore.p8` of your own isn't listed twice). Splore works from Recents, Favorites and the Game Switcher
too. The same works for any system: a `"menu"` list in `systems.json` (`name`, `emulator`, `rom`).

**No official Android emulator offers a remote save/load command** (hence the MainUI builds above). RetroArch has one (network commands),
but the official Android builds are compiled without it (checked in 1.22.2). Keys injected the usual
way (`input keyevent`, accessibility actions) don't reach it either: they come from Android's virtual
keyboard device, which RetroArch ignores, and it only treats Back from player 1's controller as the
menu key. So MainUI creates its own keyboard ("MainUI Keyboard", F keys only, through `/dev/uinput`
by a small root helper) and presses RetroArch's keyboard hotkeys on it: **F1** menu, **F2** save
state, **F4** load state (RetroArch's defaults; *Configure RetroArch* makes sure they are set and that
no keyboard hotkey-enable key blocks them). The device only has F keys, so the on-screen keyboard is
not affected. Without root, *Native Menu* sends Back. For the
"hotkeys" emulators MainUI closes the menu, unpauses the game and presses the key with root, on its
virtual keyboard (F keys and Shift / Ctrl / Alt), so the emulator sees the same device every time.

**Save / Load are pressed quickly:** 150 ms after the menu closes for RetroArch, 250 ms for
standalone emulators (counted from when the frozen game runs again; a key sent to a frozen game
arrives pressed and released at once and can be missed), 450 ms from the fallback menu. Android
hands the game its focus back within a frame or two and holds keys for it meanwhile. RetroArch's
state files are read while the menu is open, and its keyboard is introduced once per RetroArch run
(when the game starts), not before every key. MainUI is root-first: it checks root, opens its root
shell and creates its virtual keyboard as soon as it starts, and remembers root from its last run,
so a game started right after MainUI (re)starts gets every root feature at once.

**Save / load keys...** in the in-game menu sets those keys for any standalone emulator, including
ones MainUI knows no keys for: *Save key* and *Load key* change with left / right (F1-F12, alone or
with Shift, Ctrl or Alt) and are kept per emulator; once both are set, the menu gets **Save** and
**Load** for it. The same keys must be bound in the emulator: open its hotkey settings, start binding
"Save state", press Home and pick **Send save key** (then the same for Load). MainUI sends the key to
the waiting emulator, so you can bind it with only the handheld's buttons. *Use defaults* goes back
to the keys in `emulators.json`. Without root, hotkey emulators fall back to "Save / Load (in
emulator)", which opens the emulator's own menu.

Recipes live in `app/src/main/assets/emulators.json`. To fix or add one without rebuilding,
copy that file to `MainUI/emulators.json` and edit it (Settings > Emulators & cores, `Y` rescans).
The file documents every field: launch components, intent action / category / data / extras
(`array:` extras for Vita3K), and the in-game `states` / `save` / `load` / `menu` behaviour.
Emulators are recognised by the application ids in their recipes, and also when installed as another
build: an id that extends a recipe's (`com.rfandango.haku_x.debug`, `org.vita3k.emulator.debug`,
`com.armsx2.nightly`) or an app named exactly like the emulator, or like it plus a build word
("hakuX Debug", "ARMSX2 Nightly"; never "Dolphin Browser"). Those builds are launched with the recipe's
activity classes (they keep their names) or their launcher activity, are never sorted into the
Android games, and on start any emulator that had been sorted in there is taken out again. A
recipe's `noLaunch` packages (Arqulation's official apps) are recognised the same way but never launched.

Emulators launched with `%ROMSAF%` (most of them: DuckStation, DraStic, Dolphin...) need to have been
given access to your rom folder once in their own settings, exactly as with ES-DE. Android only lets
them open a game through a folder they were given, so MainUI builds the game's link through that
folder: with root it reads the folders each emulator was given (`dumpsys activity permissions`) and
uses the deepest one holding the game (`roms`, `roms/psx`, the whole storage...); without root it uses
the ROMs folder (`roms`), so give the emulator that one.

PPSSPP needs none of that: it is launched with `%ROMDOC%`, the game as a single document served by
MainUI (`content://<MainUI>.roms/document/...`, the form a file manager uses), and MainUI grants it
read access to that one file. (With `%ROMSAF%`, a PPSSPP that had never been given the rom folder
opened its own menu instead of the game.)

### In-game menu: how it works

1. An accessibility service watches which app is in front. Only while a game MainUI launched is
   in front does it consume the Home key. Everywhere else Home behaves normally.
2. **The game is paused first**: MainUI builds of emulators with their own pause (State API 2,
   no root), other standalone emulators by freezing their process with `SIGSTOP`
   (root). RetroArch is never frozen (a frozen RetroArch could be left without sound): it pauses itself
   when MainUI's menu takes focus (`pause_nonactive`), and builds with network commands get
   `PAUSE_TOGGLE`. Then the paused frame is captured and the menu is
   drawn over it. Android sends the game a "focus lost" event when the menu appears; a frozen app
   can't acknowledge it and would be reported as *not responding* after 5 s, so MainUI lets the
   game's main thread run just long enough to handle it (until it is back in its event loop, usually
   a few milliseconds) and freezes it again. RetroArch is also set to pause itself on focus loss.
   Freezing goes through one persistent root shell, so it takes milliseconds. An emulator that runs
   the game in helper programs of its own has just those frozen (`"freeze"` in `emulators.json`):
   PICO-8 runs it in `proot` / `pico8_64`, and freezing those is how the app pauses itself.
3. Every way out of the menu (Continue, Native Menu, Save, Load, Game Switcher, Home, the overlay
   service stopping) resumes the game. **Behind MainUI's own screen** (the Game Switcher, MainUI's
   menus) a standalone emulator's game is paused the same way: emulators like ARMSX2 keep playing
   in the background, sound and all, since Android only tells them they're not in front. It is
   paused 0.8 s after MainUI's screen appears (once the emulator has taken in that it's in the
   background, and after the Game Switcher's save) and resumed before it is brought back, before
   any other game or app is started, when the session ends, and whenever MainUI's screen goes
   (another app). RetroArch pauses itself; Android games are left alone.
   Freezing follows the *Freeze standalone emulators (root)* setting like the menu does. The paused package is also remembered on disk and resumed when
   MainUI or the service starts, so a crash can't leave a game paused.
   **While the device sleeps** the game is paused the same way, whatever was in front: an emulator
   that plays on in the background would play on with the screen off, and its sound keeps the device
   from sleeping (it gets hot and drains the battery). It runs again once the device is woken and
   unlocked, unless MainUI's screen or in-game menu is what comes back (they hold it paused). Settings
   > Controls > *Pause game while asleep* turns this off.
4. *Native Menu* opens the emulator's own menu (Back, or `MENU_TOGGLE` where RetroArch has commands).
   *Exit Game* force stops the emulator with root (without root, Android 14 and later don't let
   MainUI stop it: it says so, and the emulator is closed from Recents) (RetroArch flushes SRAM saves every 10 s once
   configured), after an auto save via its hotkey if it has one (the menu closes first so the key
   reaches the running game).

**Auto save & load** (Settings > Controls, on by default), like OnionOS: leaving a game for the Game
Switcher (hold Home, or the menu's *Game Switcher*) or exiting it saves its state first. For RetroArch
MainUI presses Save (F2), which writes RetroArch's **current slot**: RetroArch sets that to 0 (or the
game's last slot) whenever it loads a game, whatever `state_slot` says in retroarch.cfg. Its auto load
(`savestate_auto_load`, set by MainUI) only reads the **auto slot** (`<game>.state.auto`), which
RetroArch itself only writes when a game is closed properly, never when MainUI switches games or
stops it. So MainUI copies the state it just saved into the auto slot, and RetroArch starts the game
from there by itself the next time: picking a game in the Game Switcher continues it where you left.
**Slots:** on Save or Load in the menu, `LEFT / RIGHT` picks slot 0-9 (with the slot's thumbnail).
MainUI moves RetroArch to it with its slot keys (F7 next, F6 previous; *Configure RetroArch* sets
them, and MainUI applies that by itself the next time RetroArch is closed), counting from slot 0
where RetroArch starts each game and correcting its count from the file each save writes. The
slot picked is remembered per game. Leaving for the Game Switcher saves into the slot RetroArch is
on (it's copied into the auto slot either way). Standalone emulators: one slot, their own.
RetroArch saves are **checked**: MainUI watches the game's state files (`<game>.state`,
`<game>.stateN`, `<game>.state.auto`) in RetroArch's savestate folders (its `savestate_directory`,
`RetroArch/states`, its app folder or the game's folder, sorted subfolders included), waits until
RetroArch has finished writing, and presses Save again once if nothing changed within 3 s. If still
nothing did, a toast says the game wasn't saved, instead of the Game Switcher quietly leaving nothing
to load. (Switching RetroArch to another game restarts it without saving, so this save is the only
one.) Exit Game waits for the checked save before stopping RetroArch.
MainUI applies these RetroArch settings by itself before a RetroArch game starts (while RetroArch isn't
running) whenever it needs new ones, so *Configure RetroArch* doesn't have to be run again. Standalone
emulators with save / load keys (DuckStation, PPSSPP, ... with root) save with their save key, and when
a game MainUI saved that way starts again, MainUI presses the emulator's load key once the game is up:
when the emulator's screen has stayed the same for the emulator's wait (6 s; 8 s Flycast, 10 s Dolphin
and the 3DS emulators, 15 s ARMSX2 / NetherSX2), counted from its last screen change, so a loading screen
or dialog restarts it. A toast says when it is coming. The wait is set per emulator in **Settings > Emulators &
cores > Auto load waits** or the in-game menu (*Save / load keys... > Auto load wait*), 0-60 s, "Off"
to never load by itself; the default comes from `"loadDelay"` in the emulator's `ingame` entry of
`emulators.json`. Skipped if you open the menu or leave first; picking the
game in the Game Switcher continues it too. A game the emulator still has running is just brought back.
The session log says why an auto load didn't happen (never saved by MainUI, the last session ended
without MainUI's save, no load key, the
emulator never came to the front, the game was left first) and, for RetroArch, whether it has an auto
slot to load when the game starts.

**Resuming from the Game Switcher** brings the game's own task back to the front (with root:
Android's task switch, `moveTaskToFront`), so nothing new is started in the emulator. Before, MainUI
sent a plain launch; for emulators whose game screen is an ordinary activity (Flycast's
`NativeGLActivity`) Android answered that with a second, empty game screen on top of the running one:
a black screen until the in-game menu was opened and closed. Without root, the intent that started
the game is sent again for such emulators (Android matches it to the running task), and a plain launch
only for emulators that handle new launches themselves (RetroArch).

RetroArch only takes note of a new keyboard when it gets its first key, and ignored that key, so the
first Save or Load did nothing. MainUI now taps Ctrl (unused by RetroArch) on its virtual keyboard
when a RetroArch game is up, once per RetroArch process. RetroArch forgets its keyboards when it
restarts its input inside the same process (content loaded from RetroArch's own menu), which can't
be seen from outside: the first Load or Menu key after that can be missed, so press it again (Save
checks that RetroArch wrote the state and presses again by itself).

**Home button behaviour is configurable** (Settings > Controls): *Press Home in game* and *Hold Home
in game* can each be the in-game menu, the Game Switcher, "Go to MainUI" or nothing; *Hold time*
sets how long counts as a hold (0.3-1.5 s). Defaults: press = in-game menu, hold = Game Switcher.
The menu opens as soon as Home goes down, without waiting for the release; if Home is still held after
the hold time, the menu gives way to the hold action (the game is resumed and the Game Switcher opens).
Some handhelds only hand Android the Home key once the button is released, too late to tell a hold, so
with root MainUI also watches the button itself (`getevent`, `KEY_HOMEPAGE` / `BTN_MODE`): whichever
notices the hold first runs it, and the late Home that follows is ignored.
A second press while the menu is still opening is ignored, so it can't close the menu it opened.
The root shell and the game's controller are prepared as soon as the game is in front, so the first
press is as quick as the later ones.

**Hold Back** (anywhere, Settings > Controls > *Hold Back*) opens the process manager as a popup over
the app in front, after the same hold time. Back is only watched, never taken from the app, so a short
press still goes to the app as usual (Android apps act on the release, which the popup cancels; apps
that act as soon as Back goes down, like RetroArch opening its menu, still do). B or Home closes the
popup, A switches to the app.
Without the accessibility service, MainUI only receives Android's Home intent, so a hold can't be
detected and the *press* action is used.

Optional extra trigger: Select+Start or L3+R3 (Settings > Controls > Extra menu combo), read through
root `getevent`. It adds no latency, but the game also receives the buttons.

Accessibility key filtering sends every key press through the service before it reaches the game.
The handler returns straight away for anything but Home; if you ever notice input lag, set both
Home actions to "Go to MainUI" (the service then stops consuming keys) and use the combo trigger.

## Getting emulators

Apps > App Store > **Emulators** (also Settings > Emulators & cores > *Get emulators*, the core picker,
and the prompt when a game's emulator is missing). For each emulator, in order:

0. **MainUI build** (Dolphin, melonDS, Flycast, ARMSX2, ARMSX3, hakuX, PPSSPP, Azahar, Mupen64Plus AE,
   SeedlessDS, MAME4droid, Joey64, ARMSX1, arqNES, arqATR, arqGEN, arqSAT, arqSNES, arqPSX, arqN64,
   arqGBA): *Install the MainUI build*, the
   latest release of MainUI-Android's fork (see *MainUI builds* above). The official sources follow.
1. **F-Droid compatible repository**: if any enabled repository has the package (found by package
   name in the signed index; F-Droid itself has RetroArch, PPSSPP, Dolphin, Mupen64Plus AE, Lemuroid).
2. **GitHub**: the APK of the project's latest release (`api.github.com`, no account needed; 60
   requests per hour). The APK matching the device's CPU is picked; store and debug flavours are skipped,
   and GitHub's SHA-256 digest is checked when the release has one.
3. **retroarch.com** for RetroArch (the 64-bit build on arm64 devices).
4. **The project's own download page** (`"apkpage"`): the newest APK it links, straight from the
   project's site. DuckStation: the official beta from `downloads.duckstation.org/android-testing/`,
   signed like the Google Play version (installed over it, saves, memory cards and BIOS stay;
   settings don't). Updates are found by the build number in the APK's name.
5. Otherwise **Google Play** or the project's **website** is opened. Redream and Yaba Sanshiro 2
   have no Android download outside Google Play (their pages say what else runs those systems).
   DraStic is no longer sold anywhere; SeedlessDS runs its core.

Sources live in `emulators.json` (`"get"`), so they can be fixed in `MainUI/emulators.json` without
an update. An app installed from one source can't be updated from another (Android checks the
signature); MainUI says so instead of offering it.

### Emulator updates

Settings > Emulators & cores > **Emulator updates** lists newer builds of the installed emulators and
installs them (one, or *Update all*): silently with root, otherwise through Android's installer. With
*Check automatically* (on), the home screen checks once a day and says when there are updates;
Settings shows the count. Where each update comes from:

- an **F-Droid compatible repository** with the same package signed like the installed app: its build
  number against the installed one (repositories are refreshed first; unchanged indexes cost nothing);
- **retroarch.com**: the newest stable version against the installed one (`1.22.2_GIT` reads as 1.22.2);
- the project's **GitHub releases**: the release's version against the installed one, ignoring git
  hashes (`0.2.0-3600-g1f2e3d4` is 0.2.0 build 3600). A tag that is just a build number is compared
  with the installed build (Vita3K's release `v12` is the app's `0.2.0-12`, version code 12). When the
  two can't be compared otherwise (a date tag against a version number), a release published after the
  app was installed counts as newer.

- a **MainUI build** (`<official>.mainui`): its fork's GitHub releases (`<tag>-mainui`), the same way.

Apps installed by Google Play are left to it.

## RetroArch cores

Settings > Emulators & cores > **RetroArch cores** lists installed cores and every core MainUI
recommends. `A` on a missing core downloads it from `buildbot.libretro.com/nightly/android/latest/<abi>/`
and installs it into RetroArch's core folder with RetroArch's owner and SELinux label (root).
Launching a game whose core is missing offers the same download instead of failing.
Android 11+ hides every other app's `/data/data` folder from an app, and Magisk's `su` starts in the
app's view by default, so MainUI runs its root commands in the system-wide view (`nsenter -t 1 -m`,
or `su --mount-master` if `nsenter` is missing). Without that, RetroArch's core folder looks empty.
Play Store RetroArch keeps each downloaded core in a feature module (`core_mgba`, holding `libmgba.so`)
and links it into its cores folder when it starts; MainUI lists that folder with root and, without
root, recognizes the installed modules.
**Download all cores** fetches every core the buildbot has that isn't installed yet (about 250 for
arm64, roughly 0.9 GB to download): it shows the count and size first, warns if storage looks too
small, installs three at a time, and B stops it after the cores in progress.

**Yabadabadoo** (a Saturn core tuned for the Miyoo Mini) isn't on the buildbot, and its own releases are
Miyoo (Linux) builds Android can't load, so MainUI's GitHub Actions build it for Android from its source
(`.github/workflows/cores.yml`, weekly and on demand) into this repository's **`cores`** release
(`yabadabadoo_libretro_android-<abi>.zip`); MainUI downloads it from there like any other core. The
same goes for Magnominus' cores, offered for their systems: **armGBA** (GBA / GB / GBC), **armNES** (NES /
FDS; **armNES Arcade** for VS. System / PlayChoice-10 sets in arcade) and **armN64** (N64). armSNES has no
RetroArch core yet.
(Up to 0.1.33 MainUI asked for `..._android.so-<abi>.zip`, which doesn't exist: HTTP 404.) Other cores that aren't on the buildbot can be installed
from **`MainUI/cores`**: drop `<name>_libretro_android.so` (or a `.zip` of it, optionally with
`<name>_libretro.info`) there and it appears in the list.

## Scraper

Settings > **Scraper** fetches box art (and, from ScreenScraper, game information). *Box art sources*:
**All** (ScreenScraper first, then the free sources for whatever it lacks), **Free only** (no account
needed) or **ScreenScraper**.

While it collects the games to scrape, the progress screen counts them per system ("Collecting games:
GBA... 340 found (120 already have art)"). Checking which games already have art lists each image
folder once instead of testing a few hundred possible file names per game, which on an SD card took
minutes for a large library and looked stuck. Every run is logged to **`MainUI/logs/scraper.txt`**:
the sources, the ScreenScraper account answer, how many games, and each game's outcome or error. If a
run finds nothing, the progress screen says so, and that file says why.

### Free sources: GameTDB, libretro thumbnails, LaunchBox, TheGamesDB

*Box art sources* switches each source on or off; they are tried in this order: ScreenScraper,
GameTDB, libretro, LaunchBox, TheGamesDB. The free ones need no account, and matching is built to be exact
rather than to guess:

1. **GameTDB** covers GameCube, Wii, DS, 3DS and PS3 by the game id in the disc or cartridge header
   (GameCube / Wii .iso .rvz .wia .wbfs .ciso, DS game codes, 3DS product codes, PS3 title ids). For
   GameCube / Wii the front is cut from the full HQ cover (483x680, three times the small cover's
   resolution; the URLs Dolphin uses); DS / 3DS / PS3 get the HQ or medium cover.
2. **libretro thumbnails**: the dump is identified with libretro-database's No-Intro / Redump / FBNeo
   DATs (downloaded once per system, refreshed monthly):
   - by **CRC32**: of the file, or of the files inside a zip, read from the zip's index without unpacking;
   - by **serial / game id** read from the cartridge header or disc, which works on images far too
     big to checksum: GBA and DS game codes, N64 codes (any byte order), 3DS product codes,
     GameCube / Wii disc ids, PS1 / PS2 `SYSTEM.CNF`, PSP `UMD_DATA.BIN` / `PARAM.SFO`, PS1 EBOOT.PBP,
     PS3 title ids, Saturn / Dreamcast / Mega-CD headers;
   - arcade zips by their short name (`sf2.zip`) through both the **FBNeo** DAT and the **MAME** DAT
     (`metadat/mame/MAME.dat`, every MAME version's sets), with libretro's "FBNeo - Arcade Games" and
     "MAME" thumbnail sets: FBNeo first in `arcade`, `neogeo` and `cps1-3`, MAME first in `mame`,
     `mame2003` and `atomiswave`, and Naomi zips through MAME after Redump's Naomi DAT. A game only
     one of them knows (Cruis'n USA, Killer Instinct, Area 51... are MAME only) still gets its box,
     and the second DAT is only read for games the first doesn't cover.
   The canonical name is exactly what libretro's thumbnails are filed under. Only if nothing
   identifies the dump is its file name matched by title, strictly (below).
3. **LaunchBox Games Database**: MainUI downloads its public `Metadata.zip` (about 110 MB, once a
   month, skipped when unchanged) and keeps a small index per system (about 10 MB in all, front boxes
   only); images come from images.launchbox-app.com (typically 800 px wide). A game is looked up by
   title, using the canonical name when the dump was identified, against LaunchBox's names *and*
   alternate names, so European and Japanese titles find their game ("4x4 World Trophy" is LaunchBox's
   "Test Drive: Off-Road 3"). When two LaunchBox games share a title on one system (NES "Tetris"),
   neither is used. The box is the dump's own region, then its continent (a French dump gets the
   European box), then *Region priority*.

Title matching ignores case, punctuation, accents and articles ("Legend of Zelda, The - A Link to the
Past" = "The Legend of Zelda: A Link to the Past", "Pokémon" = "Pokemon"), and never takes a
neighbour ("Super Mario Bros. 2" never gets "Super Mario Bros. 3"). Among same-title boxes the dump's
own region wins; betas, demos, kiosk, prototype and hack boxes only go to dumps tagged the same way.
No match means no art, never a guess.

Tested against real data: identified GBA / PS1 dumps get their exact libretro box 87% / 86% of the
time; LaunchBox matches 93% of No-Intro's retail GBA titles and 85% of Redump's PS1 discs, all of the
sampled matches being the right game.

4. **TheGamesDB** (thegamesdb.net): MainUI streams its public dump (`database-latest.json`, 36 MB
   compressed on the wire, once a month, skipped when unchanged) into small per-system indexes of
   front boxes; images come from cdn.thegamesdb.net (1080 px "large", 720 px "medium" when *Max image
   width* is 720 or less). Disc games are found by their **serial** first (TheGamesDB lists them for
   PS1, PS2, PS3, Dreamcast...: `SLUS-20672`, `T1202N`), then by exact title or alternate title like
   LaunchBox. TheGamesDB keeps one entry per release region, so among same-title entries the dump's
   own region wins, then its wider region (a German dump gets the PAL box), then *Region priority*;
   two different games with one title in that region are skipped. Against the real dump: 71% of
   No-Intro's GBA dumps, 78% of SNES, 55% of Redump's PS1 and 61% of PS2 find a box; of the serial
   matches 87% carry the dump's own title and the rest are the same game under a localized or longer
   title. On by default for new installs; turn it on under *Box art sources* otherwise.

Arcade sets have a few names (MAME's "Marvel vs. Capcom 2" / "Marvel Vs. Capcom 2 New Age of
Heroes"): LaunchBox and TheGamesDB try each identified name, then the file name.

libretro's thumbnail lists are web pages with thousands of links (FBNeo's: 1.7 MB, 6,500 boxes).
They are now read with one regular expression matcher for the whole page; Kotlin's `findAll` made a
new one per link, and on Android every one copied the whole page, which on the FBNeo list kept all
scraper threads waiting for minutes (over 15 minutes on the Android emulator, 50 s with the fix).

The Cover Project isn't a source: its site refuses automated clients.

### ScreenScraper

ScreenScraper requires a **developer ID** for every application that uses its API. Developer
IDs are free; ask the ScreenScraper team for one through the forum on [screenscraper.fr](https://www.screenscraper.fr).
Enter it under Settings > Scraper > Developer ID, or build it into the APK. *Software name* (Settings >
Scraper) is the `softname` sent with every request, `MainUI-Android` by default; set it to the name
your developer ID was registered for:

```properties
# local.properties (not committed)
screenscraper.devid=yourDevId
screenscraper.devpassword=yourDevPassword
```

Then add your normal ScreenScraper username and password. The scraper reads your account's
`maxthreads` and runs that many workers (anonymous: 1; free sources alone: 4). Metadata goes to
`gamelist.xml` (a `gamelist.xml.bak` is kept the first time) or a Logiqx DAT. What other tools wrote
there (Skraper's `<provider>`, ES-DE's `<alternativeEmulator>`, `<scrap>` entries, DAT `<release>` /
`<disk>` entries and attributes) is written back unchanged, and a file MainUI can't read completely is
never overwritten. A DAT that isn't Logiqx XML (a clrmamepro text DAT) is left alone: MainUI writes
`<folder>.mainui.dat` next to it. If ScreenScraper is down or fails for a game, the free sources are
still tried for it. Scraping keeps running
in the background with a notification. `SELECT` on a system or game scrapes just that. To stop it:
**A** on the progress screen (B hides it and keeps scraping), *Stop scraping* under *Show progress*,
or **Stop** in the notification; games already being scraped finish and the art found is kept.

## Updates

**Settings > Updates** (also *About > MainUI*) checks the project's GitHub releases, shows the newest
build and installs it: silently with root (MainUI restarts by itself), otherwise through Android's
installer. The download's SHA-256 is checked against GitHub's, and its signing key against the
installed MainUI's. With *Check automatically* on, MainUI checks every few hours when the home screen
opens and says when a newer build is out.

Releases come from GitHub Actions (`.github/workflows/build.yml`): every push runs the unit tests,
builds `MainUI-0.1.<n>.apk` (`n` = commit count, also the version code, so a later commit is always a
newer version) and keeps it as a workflow artifact. It is published as a release only when the
signing key is set as repository secrets, because Android installs an update only when it is signed
with the same key as the installed app:

| Secret | Value |
| --- | --- |
| `MAINUI_KEYSTORE` | the keystore file, base64 encoded (required) |
| `MAINUI_KEYSTORE_PASSWORD` | its password (default `android`) |
| `MAINUI_KEY_ALIAS` | the key's alias (default `androiddebugkey`) |
| `MAINUI_KEY_PASSWORD` | the key's password (default `android`) |

The key is never committed. The newest 20 releases are kept.

## Building

Requirements: JDK 17 to 24 (Gradle 8.14.3 doesn't run on 25 or newer), Android SDK with platform
35, build-tools 35 and NDK 27.2.12479018 (for the small native library in `app/src/main/jni`).

```bash
./gradlew assembleRelease
```

```bash
./gradlew testDebugUnitTest
```

Debug builds read a few system properties so root features and downloads can be tested on an
emulator without internet or a working `su`: `debug.mainui.rootport` (a root shell server on
127.0.0.1:<port>), `debug.mainui.themebase` and `debug.mainui.corebase` (local mirrors of the theme
repository and the libretro buildbot), `debug.mainui.updateapi` (a stand-in for the GitHub releases
API) and `debug.mainui.artbase` (libretro DATs, thumbnails and GameTDB covers). Release builds ignore them.

Without the `MAINUI_KEYSTORE` environment variable (the path of a keystore; CI sets it from the
secret), builds are signed with the machine's debug key. Such builds install fine, but a build signed
with a different key can't update them.

## Known limitations

- **Standalone emulators are only partly tested.** RetroArch was tested on the emulator; PPSSPP
  launches. The other recipes come from ES-DE's maintained rules, and the save/load hotkeys listed
  above are those emulators' defaults, not verified one by one. Use `MainUI/emulators.json` to fix one.
- The RetroArch UDP command path (pause, slots, quit) is only used by builds that answer on the port;
  the official Android builds don't. There, slots are stepped with F7 / F6: a game loaded from
  RetroArch's own menu starts at its slot 0 unseen by MainUI, so the first slot change may count
  from the wrong slot until the next save (whose file says where RetroArch is).
- Retroid's Home button must arrive as a normal `KEYCODE_HOME` key for the overlay to catch it.
  Keys injected with `adb shell input` skip accessibility filters, so test with the real button.
- ScreenScraper system IDs in `systems.json` were mapped by hand; a few rare systems may be wrong
  or missing (`null` = not scraped).
- RetroArch core detection and downloads need root for the default core folder (RetroArch's private
  storage). Without root, cores packed in RetroArch's APKs are still found; others are marked `?`.
- Play Store RetroArch builds deliver cores as split APKs; MainUI finds them there, but launching
  them that way is untested. The website / F-Droid builds are recommended (as with ES-DE).
- `SAVE_STATE_SLOT` / `LOAD_STATE_SLOT` need RetroArch 1.17 or newer; older versions fall back to
  stepping slots.
- Ports (PortMaster) are Linux-only and are not shown.
- No Wi-Fi / Bluetooth / volume settings yet. Settings > Android settings opens the stock ones. Replacing
  more of the stock UI is the next step.

## Licence

GPL-3.0 (see `LICENSE`). Bundled fonts are under the SIL Open Font License (`app/src/main/assets/fonts/OFL-*.txt`,
and each bundled theme's `OFL-*.txt` next to its fonts).
OnionOS's default system and app icons (`app/src/main/assets/onion_icons/`) and OnionOS's own fallback
pictures and default theme settings (`app/src/main/assets/onion_res/`), from the
[OnionOS repository](https://github.com/OnionUI/Onion), GPL-3.0, are bundled; no Miyoo or OnionOS theme art is.

## Third-party code

- [junrar](https://github.com/junrar/junrar) (RAR extraction for *Unzip all*) is under the UnRAR licence: free to use and
  redistribute for extracting, but its code may not be used to make a RAR compressor. That condition is stricter than
  the GPL, so a binary with junrar is not plain GPL-3; MainUI uses it only to unpack.
