# Adding Games

There are three ways to add games.

## 1. Download queue (easiest)
Press **F4** / **R3** (or **Settings → DOWNLOAD A GAME**).

1. Paste a link and press **ADD TO QUEUE**. The box clears, so you can paste the next link straight away.
2. Close the window whenever you like. Downloads keep going in the background, and progress shows in the bottom-left corner of the menu.
3. Each finished game appears in your library automatically. Your current selection doesn't move, so it won't interrupt you.

**Links that work**
- **GameBanana mod pages**, like `https://gamebanana.com/mods/44334`. The mod's name and art are filled in automatically, with no guessing.
- **Direct links to a `.zip`, `.7z` or `.rar` file.**

**Links that don't work directly:** Mediafire, Google Drive, Mega, Discord attachments behind a page, and other sites that show a web page instead of the file. Download those in your browser, then use **FROM FILE...** (below).

**Mods with several downloads:** some GameBanana mods offer several files (e.g. Windows / Linux / Mac, or 32-bit / 64-bit). The queue shows them as buttons; pick the **Windows** version. The launcher plays Windows builds through GE-Proton.

**In the queue window**
- **CANCEL** stops a download and deletes the partial file.
- **CLEAR FINISHED** tidies up done, failed and canceled jobs.
- Several GameBanana lookups can run at once, but downloads run one at a time so they don't fight over your bandwidth.

**What happens behind the scenes**
1. The archive downloads to `~/Games/FNF/.downloads/`.
2. It's unpacked with 7-Zip.
3. Wrapper folders are removed (`Mod.zip → Mod/ → game files`), and macOS `__MACOSX` junk is ignored.
4. The game folder moves to `~/Games/FNF/<Mod Name>/`. If that name is taken, it becomes `<Mod Name> (2)`.
5. The archive and temp files are deleted.

## 2. From a file you already downloaded
In the Downloads window, press **FROM FILE...** and pick a `.zip`, `.7z` or `.rar`. It installs the same way, but **your original file is kept**.

## 3. By hand
1. Make a folder for the game inside `~/Games/FNF/` and extract the mod into it:
   ```
   ~/Games/FNF/
   ├── VS Whitty/
   │   ├── Kade Engine.exe
   │   ├── assets/
   │   └── ...
   └── Some Other Mod/
       └── bin/Funkin.exe     ← up to 3 folders deep is fine
   ```
2. Press **F5** / **X** to rescan.

**How the `.exe` is chosen**
- It looks up to 3 folders deep.
- It ignores uninstallers, crash handlers, setup programs and updaters: `unins*`, `*crash*`, `*setup*`, `*installer*`, `*updater*`, `vc_redist*`, `dxsetup*`, `lime.exe` and similar.
- If several are left, it prefers one named like the folder, then the shallowest, then the biggest.
- If it picks wrong, fix it in [Editing Games](Editing-Games).

A folder with **no `.exe` at all** doesn't show up.

## Which mods work?
| Kind of mod | Works? |
|---|---|
| **Standalone Windows builds** (an `.exe` with an `assets/` folder: Kade, Psych, Codename, base game, most "Executables" on GameBanana) | ✅ Yes |
| **Native Linux builds** | ❌ Not yet. The launcher runs Windows builds through GE-Proton. Grab the Windows version instead. |
| **Engine mod folders** (just `data/`, `images/`, `songs/`; made to drop into Psych Engine's `mods/` folder) | ⚠️ Not on their own. Install the engine (e.g. **Psych Engine**, `gamebanana.com/mods/309789`) as a game, then put the mod folder in that game's `mods/` folder. The downloader recognises these and tells you so. |
| **Web / browser builds** | ❌ No |
| **V-Slice / base-game mod folders** | ⚠️ Same as engine mods: they go inside the base game's `mods/` folder. |

## Removing a game
Delete its folder from `~/Games/FNF/` and press **F5** / **X**.

Its Wine prefix (saves and settings) stays in `~/.local/share/fnf-launcher/prefixes/<name>/`; delete that too if you want it completely gone.

## Changing the games folder
**Settings → CHANGE FOLDER...** Any folder works, including a microSD card or a second drive. Each subfolder is one game.
