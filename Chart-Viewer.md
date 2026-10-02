# Chart Viewer

Press **F6** (controller: **L3**, click the left stick) to open the chart viewer. It plays a song from your mods **in full**, instrumental and vocals together, and scrolls its chart with every note auto-hit, over a PS3-CD-player-style visualizer.

It starts on the selected mod's songs. Up and down move through every song from every mod.

## Controls
| Action | Keyboard | Controller |
|---|---|---|
| Previous / next song | ↑ / ↓ (or mouse wheel) | D-pad up / down |
| Seek 5 seconds (hold to keep going) | ← / → | D-pad left / right |
| Change difficulty | Q / W | LB / RB |
| Pause | Space or Enter | A or Select |
| Back to the menu | Esc | B |

When a song ends, the next one starts.

## What you're seeing
- **Left side:** the opponent's notes. **Right side:** the player's. Notes light up their arrow and throw sparkles as they hit.
- **Grey notes** with a red outline are special notes (Tricky's hurt notes, Psych note types, and so on).
- **The disc and the ring:** the ring around the spinning disc is a live spectrum of the song.
- **The trippy part:**
  - The background ribbons and the RGB split follow the bass and the beat.
  - Busy sections, around five or more notes a second, fold the background into a kaleidoscope.
- **The bottom line:** the mod, difficulty, note count and BPM.

## Which charts work
The viewer reads the chart formats mods use:
- **Classic:** `data/<song>/<song>-hard.json`, used by the base game before v0.3, Psych Engine, Kade and most older mods.
- **Psych Engine 1.0** charts.
- **Base game v0.3+:** `data/songs/<song>/<song>-chart.json`, with every difficulty in one file.
- **Codename Engine:** `songs/<song>/charts/*.json`.

Vocals come from `Voices.ogg` next to the instrumental, or from split `Voices-Player` / `Voices-Opponent` files.

**"NO CHART FOUND. JUST VIBES"** means the song plays, but no chart was found next to it. This happens with mods that pack charts into their own archives, or that name them differently. The visualizer still runs.
