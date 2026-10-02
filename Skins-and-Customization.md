# Skins & Customization

## Settings (Esc / B)
| Setting | What it does |
|---|---|
| **Games folder** | **CHANGE FOLDER...** picks where your games live. **OPEN FOLDER** shows it, **RESCAN** re-reads it, **DOWNLOAD A GAME** opens the queue. |
| **Skin** | `<` `>` switches between **Freeplay** and **Steam**, instantly. |
| **Discord Rich Presence** | ON/OFF plus your Application ID. See [Discord Rich Presence](Discord-Rich-Presence). |
| **Friends server** | Your friends server link, and whether to share what you're playing. See [Friends Page](Friends-Page). |
| **GE-Proton info** | Shows which GE-Proton and runtime games launch with. |
| **Open logs** | The folder with every game's launch log. See [Troubleshooting](Troubleshooting). |
| **Quit** | Closes the launcher. |

## Skins
### Freeplay (default)
FNF's Freeplay menu: a vertical list in the bold Alphabet font. The background is the selected mod's GameBanana art, or a tint of its icon colour. Navigate with ↑ ↓.

### Steam
Steam Big Picture / Steam Deck style: a blurred hero banner of the mod's art, a row of capsules, a green **PLAY** button, a clock, and Steam's own UI sounds, loaded from your Steam install. Navigate with ← →.

### Xbox 360
The 2005 Xbox 360 "Blades" dashboard: stacked blades on the left, a glossy white games list with the green highlight bar, and the mod's art in a white frame. The background is the real Blades wallpaper. The first time you pick this skin, it's downloaded from the [Internet Archive](https://archive.org/details/xbox-blades) and cached in `blades/` in the launcher's data folder. Until then you see a plain green gradient. It's Microsoft's artwork, so it isn't included in the launcher itself. Navigate with ↑ ↓.

Popups, settings and the jukebox restyle themselves to match the skin.

---

## Deeper customization (editing files)
The launcher is made of plain, readable [Godot](https://godotengine.org) script files, so you can change almost anything with a text editor. After an install they're in:
```
~/.local/share/fnf-launcher/app/
```
> ⚠️ **Updating the launcher overwrites these files.** Keep a copy of your changes, or work from the source as described in [Building from Source](Building-from-Source).

Restart the launcher after editing. If it won't start after a change, see [Troubleshooting → Launcher won't open](Troubleshooting#launcher-wont-open).

### Intro quips
`scripts/quips.gd` holds the list of two-line quips shown in the intro. Add your own:
```gdscript
	["the orang", "is watching"],
	["your line one", "your line two"],
```
Letters and spaces look best in the Alphabet font.

### Intro credits
`scripts/intro.gd` → `_beat_hit()`. Each beat number (at 102 BPM) shows a line, for example:
```gdscript
		1:
			_set_text(["made by"])
		3:
			_add_text("orang entertainment")
```

### The idle popup timer
`scripts/main.gd`:
```gdscript
const IDLE_SECONDS := 3600.0   # one hour
```

### Cheat codes
`scripts/cheats.gd` → `_input()`. Change the words in `typed.ends_with("...")`. Codes can be up to 16 characters.

### Changing the buttons
`scripts/input_setup.gd`:
```gdscript
	_add("edit", KEY_F2, JOY_BUTTON_Y)
	_add("rescan", KEY_F5, JOY_BUTTON_X)
	_add("friends", KEY_F3, JOY_BUTTON_START)
	_add("download", KEY_F4, JOY_BUTTON_RIGHT_STICK)
	_add("music_pause", KEY_SPACE, JOY_BUTTON_BACK)
	_add("music_prev", KEY_Q, JOY_BUTTON_LEFT_SHOULDER)
	_add("music_next", KEY_W, JOY_BUTTON_RIGHT_SHOULDER)
```
Key names come from Godot's [`Key`](https://docs.godotengine.org/en/stable/classes/class_%40globalscope.html#enum-globalscope-key) list, and button names from [`JoyButton`](https://docs.godotengine.org/en/stable/classes/class_%40globalscope.html#enum-globalscope-joybutton).

### Menu music
`scripts/music.gd` → `MENU_THEME` is the intro and menu song. It must be an `.ogg` inside the app folder (`res://` means the app folder).

### Which `.exe` files are ignored
`scripts/library.gd` → `IGNORE_PATTERNS`. Add patterns like `"*launcher*"` if a mod ships extra programs that keep getting picked.

### Songs the jukebox skips
`scripts/library.gd` → `SKIP_SONGS` (folder names).

### Images and sounds
| File (in `assets/`) | Used for |
|---|---|
| `orang/real_orang.png` | the intro orange, app icon and Steam art |
| `orang/orange.webp` + `orang/vine_boom.mp3` | a certain secret 👀 |
| `funkin/menuDesat.png` | the Freeplay background when a mod has no art |
| `funkin/scrollMenu.ogg`, `confirmMenu.ogg`, `cancelMenu.ogg` | Freeplay UI sounds |

Replace a file with your own of the **same name and type**, then delete the `.godot` folder in the app directory so Godot re-imports everything on the next start.

### Making a new skin
Skins live in `scripts/skins/`. Each one is a `SkinView` (`skin_view.gd`) that draws the game list. Copy `freeplay_view.gd` or `steam_view.gd` as a starting point, then:
1. Rename `class_name` and change the drawing code.
2. Add its id to `SKINS` and `SKIN_NAMES` in `scripts/main.gd`.
3. Add a `match` case in `main.gd`'s `_apply_skin()` that creates it.

The base class documents what a skin can set: navigation axis, accent colour, sounds, theme, and where the jukebox widget goes.
