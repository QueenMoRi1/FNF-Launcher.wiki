# Installing

## Requirements
- An **x86_64 Linux** PC or handheld (Steam Deck, ROG Ally, Legion Go…). ARM devices aren't supported.
- **Steam**, installed and logged in at least once. Games run through Steam's Linux runtime, and the friends page reads your Steam friends.
- **Internet** during install.
- These programs: `curl`, `tar`, `xz`, `python3`. SteamOS and Bazzite already have all of them.

You don't need 7-Zip, Godot or GE-Proton beforehand. The installer gets them for you.

## Option 1: Graphical installer (recommended)
1. Download **`FNF-Launcher-Installer.sh`** from [itch.io](https://queenmori1.itch.io/fnf-launcher) or the GitHub Releases page.
2. Double-click it.
   - If it opens as text, right-click it → **Properties → Permissions** → tick **Is executable**, then try again.
   - On KDE, if it asks whether to *Execute* or *Open*, choose **Execute**.
3. A small "Getting the installer ready…" window appears for 20–60 seconds. It's unpacking the launcher, downloading the FNF menu assets and downloading the engine.
4. The FNF-styled installer opens, with Freaky Menu playing. Anything already set up shows **OK**. Tick what you want:
   - **Install GE-Proton**: needed to play. It's skipped if you already have a working GE-Proton.
   - **Install Steam Linux Runtime 4.0**: also needed to play. Steam downloads it.
   - **Add to Steam with custom covers & artwork**: puts FNF Launcher in your library for Game Mode. **Steam must be running** for this.
5. Press **INSTALL**, wait for **ALL DONE! LET'S FUNK**, then press **PLAY NOW**.

## Option 2: Steam Deck / SteamOS (`.desktop` file)
1. Switch to **Desktop Mode**.
2. Download **`Install FNF Launcher.desktop`** and double-click it.
   - If `FNF-Launcher-Installer.sh` is in the same folder, it runs that.
   - Otherwise it downloads the latest installer from GitHub Releases.
3. Follow the graphical installer as above.
4. Switch back to **Game Mode**. FNF Launcher is in your library, under **Non-Steam** in the collections.

## Option 3: Text installer (terminal)
```sh
bash FNF-Launcher-Installer.sh --cli          # asks before optional steps
bash FNF-Launcher-Installer.sh --cli --yes    # no questions
```

## What gets installed
| What | Where |
|---|---|
| The launcher | `~/.local/share/fnf-launcher/app/` |
| Godot 4.7.2 (the engine) | `~/.local/share/fnf-launcher/godot/godot` |
| 7-Zip, only if your system lacks it | `~/.local/share/fnf-launcher/bin/7zz` |
| GE-Proton | `~/.local/share/Steam/compatibilitytools.d/GE-Proton…-x86_64/` |
| Your games folder | `~/Games/FNF/` |
| Start command | `~/.local/bin/fnf-launcher` |
| App menu entry | `~/.local/share/applications/fnf-launcher.desktop` |

Downloads are checked against their published checksums: Godot against `SHA512-SUMS.txt`, and GE-Proton against its `.sha512sum` file. See [Files & Folders](Files-and-Folders) for everything else.

## Updating
Download the newest `FNF-Launcher-Installer.sh` and run it again. It replaces the launcher and keeps your games, saves, Wine prefixes, settings, and the Steam shortcut.

## Uninstalling
```sh
bash FNF-Launcher-Installer.sh --uninstall
```
This removes the launcher, Godot, the bundled 7-Zip, the start command and the menu entry.

It **keeps** your games (`~/Games/FNF`), saves and Wine prefixes, launcher settings, and GE-Proton. Remove the Steam shortcut in Steam: right-click → **Manage → Remove non-Steam game**.

To wipe absolutely everything, also delete:
```
~/Games/FNF
~/.local/share/fnf-launcher
~/.local/share/godot/app_userdata/FNF Launcher
```

## If the installer fails
See [Troubleshooting → Installer problems](Troubleshooting#installer-problems).
