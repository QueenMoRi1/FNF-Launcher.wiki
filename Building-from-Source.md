# Building from Source

## Running from the source
1. Install [Godot 4.7](https://godotengine.org/download/linux/) (standard build, not .NET).
2. Clone the repo:
   ```sh
   git clone https://github.com/QueenMoRi1/FNF-Launcher.git
   cd FNF-Launcher
   ```
3. Get the FNF menu assets. They aren't in the repo because they're not ours to redistribute:
   ```sh
   mkdir -p assets/funkin
   for f in fonts/vcr.ttf preload/images/{menuBG,menuBGMagenta,menuDesat,alphabet,logoBumpin,gfDanceTitle}.png \
            preload/images/{alphabet,logoBumpin,gfDanceTitle}.xml preload/images/icons/icon-face.png \
            preload/music/freakyMenu/freakyMenu.ogg preload/sounds/{scrollMenu,confirmMenu,cancelMenu}.ogg; do
     curl -fsSL -o "assets/funkin/$(basename "$f")" "https://raw.githubusercontent.com/FunkinCrew/Funkin.assets/main/$f"
   done
   ```
4. Open the folder in Godot and press **F5**, or run `godot --path .`.

## Project layout
| Path | What |
|---|---|
| `project.godot` | Project settings and autoloads (`Music`, `Cheats`, `Discord`) |
| `scenes/intro.tscn` | The beat-synced intro (main scene) |
| `scenes/main.tscn` | The launcher menu |
| `scenes/installer.tscn` | The graphical installer screen |
| `scripts/main.gd` | Menu controller: input, overlays, launching, settings, downloads, friends UI |
| `scripts/skins/` | `SkinView` base, `FreeplayView`, `SteamView` |
| `scripts/library.gd` | Game scanning, exe and song detection, `library.json`, collections |
| `scripts/proton.gd` | GE-Proton detection, and launching through Steam Linux Runtime |
| `scripts/downloader.gd` | Download queue: fetch, type check, 7-Zip unpack, install |
| `scripts/gamebanana.gd` | GameBanana API: search, matching, file lists, image cache |
| `scripts/icon_loader.gd` | `.ico` and PE (`.exe`) icon extraction |
| `scripts/music.gd` | Jukebox autoload |
| `scripts/achievements.gd` | Achievements autoload: list, unlocking, `achievements.json`, the toast and unlock sounds |
| `scripts/scores.gd` | Leaderboard: reads `songScores` from mods' Haxe-serialized `.sol` save files |
| `scripts/chart.gd`, `scripts/chart_viewer.gd`, `shaders/` | Chart reading (classic, Psych 1.0, V-Slice, Codename), the chart viewer and its visualizer shaders |
| `scripts/friends_service.gd`, `steam_friends.gd` | Friends server client, and the Steam VDF parser |
| `scripts/discord.gd`, `tools/discord_rpc.py` | Discord Rich Presence (the Python helper uses only the standard library) |
| `scripts/cheats.gd`, `xp_popup.gd`, `quips.gd`, `intro.gd` | The fun stuff |
| `scripts/installer.gd` | Graphical installer UI; it drives `installer_header.sh --run-steps` |
| `server/worker.js` | Friends server (Cloudflare Worker) |
| `tools/installer_header.sh` | The installer logic (GUI bootstrap, text mode, steps, uninstall) |
| `tools/build_installer.sh` | Packs everything into `dist/FNF-Launcher-Installer.sh` |
| `tools/make_steam_art.py` | Generates the Steam artwork (needs Pillow) |
| `tools/Install FNF Launcher.desktop` | The SteamOS one-click installer |

## How launching works
```
FNF Launcher ── sh ─▶ SteamLinuxRuntime_4/_v2-entry-point ─▶ GE-Proton/proton ─▶ Game.exe
                     (STEAM_COMPAT_DATA_PATH = the game's prefix)
```
This is the same chain Steam itself uses. umu-launcher is only a fallback when no Steam runtime is installed. The game's output goes to `logs/<slug>.log`.

## Building the installer
```sh
bash tools/build_installer.sh        # -> dist/FNF-Launcher-Installer.sh
```
It packs the project (minus `.godot/`, `assets/funkin/`, `dist/`, `promo/`, `wiki/`) as a tar.gz after the installer script.

Installer modes, for testing:
```sh
bash dist/FNF-Launcher-Installer.sh --cli --yes      # text install
bash dist/FNF-Launcher-Installer.sh --probe          # JSON of what's installed
bash dist/FNF-Launcher-Installer.sh --uninstall
FNF_SKIP_PROTON=1 FNF_SKIP_STEAM_PROMPTS=1 ...       # skip the heavy and interactive steps
```
To test without touching your real setup, use a fake home: `HOME=/tmp/fakehome bash dist/... --cli --yes`.

## Versions and releasing
Versions are **MAJOR.MINOR.PATCH**:
- **MAJOR** is for big or breaking changes.
- **MINOR** is for new features, and resets PATCH to 0.
- **PATCH** is for bug fixes only.

The version lives in one place, `application/config/version` in `project.godot`. The corner label, the installer and the release folder all read it from there.

```sh
bash tools/version.sh            # show it
bash tools/version.sh minor      # 1.4.0 -> 1.5.0 (or: patch, major, set X.Y.Z)
# write a "## v1.5.0" section in CHANGELOG.md
bash tools/release.sh            # -> ~/Desktop/FNF Launcher v1.5.0/
```
`release.sh` builds the installer and puts it in the release folder, with the SteamOS `.desktop` file and `COMMIT_MESSAGE_vX.Y.Z.txt`, which is that version's changelog section. Then:
1. `git add -A && git commit -F "<release folder>/COMMIT_MESSAGE_vX.Y.Z.txt"`, then `git tag vX.Y.Z` and push.
2. Make a GitHub Release for the tag and attach `FNF-Launcher-Installer.sh` **with exactly that name**. The `.desktop` file downloads `releases/latest/download/FNF-Launcher-Installer.sh`.
3. Upload the installer and the `.desktop` file to itch.io too, and tick **Linux** on both.

## Contributing
Bug fixes, new skins, more quips: pull requests are welcome. Keep the code style of the file you're editing, and test with a controller if you change input.
