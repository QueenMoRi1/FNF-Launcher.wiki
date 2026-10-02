# Files & Folders

`~` is your home folder, e.g. `/home/deck`.

## Your stuff
| Path | What |
|---|---|
| `~/Games/FNF/` | Your games, one folder each. Change it in Settings. |
| `~/Games/FNF/.downloads/` | Temporary download and unpack folder. Safe to delete when nothing is downloading. |
| `~/.local/share/fnf-launcher/prefixes/<game>/` | Each game's Wine prefix: **its saves and settings**. |

## Launcher data
`~/.local/share/godot/app_userdata/FNF Launcher/`
| Path | What |
|---|---|
| `library.json` | Your library and settings. See below. |
| `achievements.json` | Your unlocked achievements, and the unlock sound you picked |
| `achievement_sounds/` | The Xbox 360 / PS3 unlock sounds, once downloaded |
| `blades/` | The Xbox 360 skin's background, once downloaded |
| `logs/<game>.log` | Each game's output from its last launch. **Look here first when a game won't start.** |
| `gb_art/` | Cached GameBanana art and thumbnails. Safe to delete. |
| `icons/` | Icons pulled from `.exe` files. Safe to delete. |

## The app itself
`~/.local/share/fnf-launcher/`
| Path | What |
|---|---|
| `app/` | The launcher: scripts, scenes, assets. Replaced on update. |
| `app/assets/funkin/` | FNF menu art and music, downloaded from FunkinCrew at install. |
| `app/tools/` | Helpers: Discord bridge, Steam art maker, installer pieces. |
| `godot/godot` | The Godot 4.7.2 engine that runs the launcher. |
| `bin/7zz` | 7-Zip, only if your system didn't have it. |

## Shortcuts
| Path | What |
|---|---|
| `~/.local/bin/fnf-launcher` | Start command |
| `~/.local/share/applications/fnf-launcher.desktop` | App menu entry |
| `~/.local/share/Steam/userdata/<id>/config/grid/<appid>*.png` | The Steam artwork |

## Proton
| Path | What |
|---|---|
| `~/.local/share/Steam/compatibilitytools.d/GE-Proton*-x86_64/` | GE-Proton |
| `~/.local/share/Steam/steamapps/common/SteamLinuxRuntime_4/` | Steam Linux Runtime 4.0 |

For Flatpak Steam, the same folders are under `~/.var/app/com.valvesoftware.Steam/data/Steam/`.

## library.json
Plain JSON you can edit with the launcher **closed**:
```json
{
  "games_dir": "/home/deck/Games/FNF",
  "settings": {
    "skin": "freeplay",                // "freeplay" or "steam"
    "discord_enabled": false,
    "discord_client_id": "",
    "friends_server": "",
    "friends_share": true
  },
  "games": {
    "/home/deck/Games/FNF/VS Whitty": {
      "name": "VS Whitty",             // shown in the menu
      "exe": "/home/deck/Games/FNF/VS Whitty/Kade Engine.exe",
      "icon_override": "",             // path to a custom icon, or ""
      "slug": "vs-whitty",             // used for the prefix and log names
      "prefix": "/home/deck/.local/share/fnf-launcher/prefixes/vs-whitty",
      "gb": { "id": 44214, "name": "...", "url": "https://gamebanana.com/mods/44214", "art_url": "..." },
      "source": "",                    // the direct link it was downloaded from, if any
      "songs": [ { "title": "Lo-Fight", "path": ".../Inst.ogg" } ]
    }
  }
}
```
(The `//` comments are only for this page. Real JSON can't contain them.)
- `"gb": {"none": true}` means "searched GameBanana, no match; don't search again". Delete the `gb` key to make it search again.
- `songs` is rebuilt on every scan.
- A broken `library.json` is replaced with an empty one, so back it up before editing.
