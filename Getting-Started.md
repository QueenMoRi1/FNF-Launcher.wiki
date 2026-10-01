# Getting Started

## Opening it
- **App menu:** search for **FNF Launcher**.
- **Steam / Game Mode:** it's in your library if you added it during install.
- **Terminal:** `~/.local/bin/fnf-launcher`

## The intro
Every launch plays an FNF-style intro, timed to Freaky Menu:
- "Made by Orang Entertainment"
- "Borrowing assets from the FNF idiots"
- a random quip
- "Friday Night Funkin'"

Press **Enter**, **A**, or click to skip it.

## The GE-Proton check
Next you'll see **THIS LAUNCHER REQUIRES GE-PROTON**.
- **Green "DETECTED: GE-Proton…"** means you're good. Press **OK**.
- **"NOT found"** means games can't launch yet. Run the installer again, or install a *numbered* x86_64 GE-Proton (e.g. `GE-Proton11-7`) with ProtonPlus or ProtonUp-Qt, then press **RETRY**. See [Troubleshooting](Troubleshooting#ge-proton-not-found).

## The menu
```
 ┌─────────────────────────────────────────────┐
 │  [icon] SOME MOD                    ┌───────┐│
 │  [icon] SELECTED MOD    ◀ big & bright │ ♪ now ││
 │  [icon] ANOTHER MOD                 │playing││
 │                                     └───────┘│
 │ ⬇ DOWNLOADING X 45%                          │
 │ A PLAY  Y EDIT  START FRIENDS …   GE-PROTON ✓│
 └─────────────────────────────────────────────┘
```
- **The game list.** In the default **Freeplay** skin it's a vertical list like FNF's Freeplay menu. The background turns into the selected mod's GameBanana art, or a tint of its icon colour if it has no art.
- **Top right: the jukebox.** It shows the song playing (an instrumental from your mods), how long is left, and buttons. See [Music & Jukebox](Music-and-Jukebox).
- **Bottom left: download progress,** shown while the download queue is working.
- **Bottom bar:** the controls, how many friends are online, and the GE-Proton version.

## Playing your first mod
1. **Get a mod.** Press **F4** (or **R3**), paste a GameBanana link such as `https://gamebanana.com/mods/44334`, and press **ADD TO QUEUE**. Close the window; it installs in the background. See [Adding Games](Adding-Games) for other ways.
2. When "INSTALLED …" appears, select the mod and press **A** / **Enter**.
3. **The first launch of each mod takes longer,** around 10–30 seconds, while its Wine prefix is created. After that it starts quickly.
4. While the game runs, the launcher pauses its music and ignores your controller. When you quit the game, everything comes back.

## Next steps
- [Controls](Controls)
- [Editing Games](Editing-Games): fix a name, icon or `.exe`.
- [Steam & Game Mode](Steam-and-Game-Mode)
- [Skins & Customization](Skins-and-Customization)
