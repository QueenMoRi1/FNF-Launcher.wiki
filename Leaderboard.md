# Leaderboard

Press **F7**, or on a controller open the **Friends** page (Start) and pick **LEADERBOARD**, to see your mods ranked by your **total score**.

- **A mod's total score** is the sum of your best score on every song you've played in it. Each song counts once, at its best difficulty.
- **Pick a mod** to see the songs behind its total: each song's best score and the difficulty it was set on.
- **Mods you haven't scored in** show as *NOT PLAYED YET* at the bottom.

## Where the scores come from
The launcher doesn't track anything itself: it reads the high scores each mod saves. FNF mods built on HaxeFlixel (Psych Engine, Kade Engine and friends) keep a `songScores` list in a save file in the mod's Wine prefix:

```
~/.local/share/fnf-launcher/prefixes/<mod>/pfx/drive_c/users/steamuser/AppData/Roaming/<company>/<game>/…/*.sol
```

So scores appear as soon as the mod saves them, usually when you finish a song in Story Mode or Freeplay.

## Troubleshooting
**A mod I've played says NOT PLAYED YET.**
- The mod only saves when a song is *finished*. Quitting halfway doesn't count.
- A few mods keep scores somewhere else, or in their own format, which the launcher can't read.
- Week scores aren't counted, only songs.

**The leaderboard is desktop-only for now.**
