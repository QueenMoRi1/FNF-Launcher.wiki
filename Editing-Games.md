# Editing Games

Select a game and press **F2** / **Y**. Your changes are saved when you press **SAVE**; **CANCEL** or **B** throws them away.

## Name
Type any name you like. It's only a label: the folder isn't renamed.

**Tip:** the Freeplay skin writes names in FNF's Alphabet font, which only has letters. Numbers and symbols fall back to a plain font, and very long names shrink to fit.

## Executable
A list of every `.exe` in the game folder, including the ones the launcher normally ignores. Pick the actual game. Common names: `Funkin.exe`, `PsychEngine.exe`, `Kade Engine.exe`, or the mod's own name.

If a mod opens a tool, an updater, or nothing at all, the wrong `.exe` was picked; change it here.

## Icon
The launcher uses the first of these it finds:
1. **The icon you chose** with **CHOOSE ICON...** (`.png`, `.ico`, `.jpg`, `.webp`).
2. An `.ico` or `icon*.png` in the game folder.
3. The icon built into the game's `.exe`. Most FNF mods have one.
4. The FNF "face" icon as a last resort.

**AUTO** goes back to automatic.

Icons pulled from `.exe` files are cached in `~/.local/share/godot/app_userdata/FNF Launcher/icons/`. Delete that folder to re-extract them.

## GameBanana page
This links the game to its GameBanana mod. It gives you:
- the mod's art as your menu background (and on the Steam skin's capsule)
- the **Download on GameBanana** button in [Discord Rich Presence](Discord-Rich-Presence)
- the **GET IT** button on your friends' [Friends Page](Friends-Page)
- its link in your exported [Collection](Collections)

**How it's matched automatically:** when a game is first added, the launcher searches GameBanana for its name, ignoring words like "FNF", "Friday Night Funkin'", "VS" and version numbers. It accepts the best result only if enough words match (60% or more). Otherwise the game stays unmatched rather than getting a wrong guess. Games installed from a GameBanana link are matched exactly, with no guessing.

**Fixing a wrong or missing match**
- **FIND ON GAMEBANANA...** searches with thumbnails. Edit the search text if needed, then pick the right mod.
- **Or paste** the mod's `gamebanana.com/mods/12345` link and press **USE LINK**.
- **CLEAR** removes the match. The launcher won't search again for this game.

Art is cached in `~/.local/share/godot/app_userdata/FNF Launcher/gb_art/`.

## Resetting a game's settings and saves
The game's saves, settings and Wine setup live in its prefix: `~/.local/share/fnf-launcher/prefixes/<game-name>/`. Delete that folder to give the game a completely fresh start; it's recreated on the next launch. **This deletes the mod's save data.**

## Editing by hand
Everything here is stored in `library.json`. See [Files & Folders → library.json](Files-and-Folders#libraryjson).
