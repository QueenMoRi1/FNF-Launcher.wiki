# Collections

A collection is a plain `.txt` list of download links, one per game. Use it to back up your library, move to a new PC, or share your mods with a friend.

## Exporting
**F4** / **R3** → **EXPORT LIST...** → choose where to save `fnf-collection.txt`.

```
# FNF Launcher game collection (2026-10-01)
# One download link per line. Lines starting with # are ignored.
# To install everything: FNF Launcher > Downloads (F4) > IMPORT LIST...

https://gamebanana.com/mods/44683   # Arcade Showdown - VS. Kapi
https://gamebanana.com/mods/523551   # FNF Soft
https://gamebanana.com/mods/44334   # The Full-Ass Tricky Mod

# Not included:
# My Custom Mod (no download link known: set its GameBanana page with F2)
```

Each game's link is either:
- its **GameBanana page**, or
- the **direct link you installed it from** through the download queue.

Games with neither, like a folder you copied in by hand with no GameBanana match, are listed as comments at the bottom. Give them a GameBanana page in [Editing Games](Editing-Games) and export again.

## Importing
**F4** / **R3** → **IMPORT LIST...** → pick the `.txt`.

- Every link is added to the download queue.
- **Games you already have are skipped**, matched by GameBanana ID or by the original link.
- Duplicate lines, comments (`# …`) and anything that isn't a link are ignored.

You'll see something like **QUEUED 5 GAMES, SKIPPED 2 YOU ALREADY HAVE**. Mods with several downloads wait in the queue for you to pick a file.

## Writing your own list
It's just text, so you can make one in any editor:
```
# my favourite mods
https://gamebanana.com/mods/44214
https://gamebanana.com/mods/166531  # garcello
https://example.com/some-mod.zip
```
