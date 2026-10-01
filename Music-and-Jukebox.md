# Music & Jukebox

## What plays
- **During the intro:** Freaky Menu, FNF's menu theme.
- **In the menu:** Freaky Menu finishes, then a shuffled playlist starts with the **instrumentals from every mod you have installed**, plus Freaky Menu.
- **While a game is running:** the music pauses, then resumes when you quit the game.

## The now-playing widget
It sits in the top right (Freeplay) or bottom right (Steam skin) and shows:
- the song title and which mod it's from
- a progress bar, time played, and time left (`-1:23`)
- buttons: `<<` previous · `||` pause · `>>` next · **SHUF** shuffle on/off

Keyboard and controller: **Space** / **Select** to pause, **Q** / **LB** for previous, **W** / **RB** for next. Pressing previous more than 3 seconds into a song restarts it.

## How songs are found
On every scan, the launcher looks through each game folder (up to 7 levels deep) for instrumental files named `Inst.ogg`, `Inst-<variant>.ogg`, or the same in `.mp3`.
- **Song name:** from its folder, so `assets/songs/its-complicated/Inst.ogg` becomes **Its Complicated**. Variants like `Inst-erect.ogg` become **(Erect)**.
- **Skipped:** developer test charts (`test`, `testsong`, `offsettest`).
- **Duplicates:** the same file shipped twice by one mod plays once. Base-game songs that many engine mods include (Bopeebo, Fresh…) also play only once across your whole library.
- **Same name, different audio:** gets the parent folder added, e.g. *Rolling Girl (All Is Fair)*.

New mods' songs join the playlist straight after a download or rescan.

## No songs from a mod?
- **The mod may keep its audio in an engine `mods/` folder.** Those are still found if they're named `Inst.ogg`.
- **Some mods pack their assets inside the `.exe`.** Those can't be read.
- **`.wav` instrumentals aren't played.** Only `.ogg` and `.mp3` are.

## Turning the music off
Pause it with **Space** / **Select**. There's no permanent off switch in Settings yet. To change the menu theme or other music behaviour, see [Skins & Customization](Skins-and-Customization#menu-music).
