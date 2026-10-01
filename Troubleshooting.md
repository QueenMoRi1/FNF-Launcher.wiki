# Troubleshooting

Find your symptom below. The single most useful tool is the **game logs**: **Settings → OPEN LOGS**, or `~/.local/share/godot/app_userdata/FNF Launcher/logs/`. Each game writes `<game-name>.log` every time it launches.

**Contents**
- [GE-Proton not found](#ge-proton-not-found)
- [A game won't launch](#a-game-wont-launch)
- [A game launches but has problems](#a-game-launches-but-has-problems)
- [Controller problems](#controller-problems)
- [Download problems](#download-problems)
- [Wrong name, icon, art or exe](#wrong-name-icon-art-or-exe)
- [Music problems](#music-problems)
- [Steam & Game Mode problems](#steam--game-mode-problems)
- [Discord status not showing](#discord-status-not-showing)
- [Friends page is empty](#friends-page-is-empty)
- [Launcher won't open](#launcher-wont-open)
- [Installer problems](#installer-problems)
- [Starting over](#starting-over)

---

## GE-Proton not found
**The popup says "GE-Proton was NOT found" and A does nothing on a game.**

1. **Run the installer again** with **Install GE-Proton** ticked. That's the easiest fix.
2. **Or install it yourself** with **ProtonPlus** or **ProtonUp-Qt**: pick a *numbered* release like **GE-Proton11-7**.
3. **Press RETRY** in the popup, or restart the launcher.

> ⚠️ **Don't use ProtonPlus's "Proton-GE Latest" option.** It can download the **ARM** build, which looks installed but can't run on a PC. The launcher detects and ignores ARM builds, which is why it still says "not found". Delete that one in ProtonPlus and install a numbered version.

**Where GE-Proton must be:** `~/.local/share/Steam/compatibilitytools.d/` (or the Flatpak Steam equivalent). Each version is a folder containing a `proton` file. If several are installed, the newest x86_64 one is used.

**The popup says "DETECTED" but also "No Steam Linux Runtime was found".** Games also need **Steam Linux Runtime 4.0**. Open `steam://install/4183110` in a browser (or run the installer again), let Steam download it, then press **RETRY**.

---

## A game won't launch
**You press A, the flicker plays, and nothing appears (or it closes right away).**

1. **Wait 30 seconds.** The very first launch of each mod creates its Wine prefix, which takes a moment.
2. **Check the log:** Settings → **OPEN LOGS** → `<game>.log`.
   | You see | Fix |
   |---|---|
   | `FileNotFoundError ... default_pfx` or `qemu-aarch64` | You have the ARM GE-Proton build. See [above](#ge-proton-not-found). |
   | `Failed to match ... container runtime` | Old umu-launcher path. Update the launcher, and make sure Steam Linux Runtime 4.0 is installed. |
   | `err:module:import_dll Library X.dll not found` | The mod is missing a file. Re-download it. |
   | The log is empty | The `.exe` may be wrong: see [Wrong exe](#wrong-name-icon-art-or-exe). |
3. **Wrong `.exe`?** Press **Y**/**F2** → **Executable** and pick the real game.
4. **Not a standalone game?** Mods that are just a `mods/` folder for Psych Engine need the engine. See [Adding Games → Which mods work](Adding-Games#which-mods-work).
5. **Reset the prefix:** delete `~/.local/share/fnf-launcher/prefixes/<game>/` and launch again. ⚠️ This deletes that mod's saves.
6. **Still stuck?** Try launching it outside the launcher, the same way the launcher does:
   ```sh
   cd ~/Games/FNF/"<Game Folder>"
   STEAM_COMPAT_DATA_PATH=~/.local/share/fnf-launcher/prefixes/test \
   STEAM_COMPAT_CLIENT_INSTALL_PATH=~/.local/share/Steam \
   ~/.local/share/Steam/steamapps/common/SteamLinuxRuntime_4/_v2-entry-point --verb=waitforexitandrun -- \
   ~/.local/share/Steam/compatibilitytools.d/GE-Proton*-x86_64/proton waitforexitandrun ./Game.exe
   ```
   If it fails here too, the problem is the mod or GE-Proton, not the launcher.

---

## A game launches but has problems
| Problem | Try |
|---|---|
| **Black screen during cutscenes, or a crash at a video** | GE-Proton includes the video codecs most mods need; make sure you're on a recent GE-Proton. Some mods' cutscenes simply don't work under Wine; check the mod's GameBanana page for a "no cutscenes" option. |
| **No sound** | Check your system volume and output device. Some old mods need their prefix reset (step 5 above). |
| **Lag or stutter** | Use the game's own options to lower quality, turn off shaders, or cap FPS. In Game Mode, the **···** menu has frame-limit and TDP options. |
| **The game opens in a small window** | Most FNF mods toggle fullscreen with **F11** or **Alt+Enter**. |
| **The controller doesn't work in the game** | Many FNF mods only support the keyboard. In Game Mode, set a **Steam Input** layout for FNF Launcher that maps the pad to D F J K / arrow keys. |
| **Saves disappeared** | Saves live in the game's prefix. They're only lost if the prefix was deleted. |

---

## Controller problems
**A / B / Y do nothing (but the d-pad moves the list).** Update the launcher. Older versions only listened to "controller #0", and handhelds like the ROG Ally often show up as #1.

**The launcher reacts while I'm in a game.** It shouldn't: input is ignored while a launched game runs. If you started the game outside the launcher, the launcher doesn't know it's running; quit the launcher first.

**Nothing responds after closing a game (desktop mode).** The launcher ignores input while its window isn't focused. Click it or Alt+Tab to it; it normally brings itself to the front.

**Stuck after pressing FROM FILE... / IMPORT LIST... in Game Mode.** Update the launcher. Newer versions use their own picker in Game Mode. Until then, press **B** / **Esc** to close the picker.

---

## Download problems
| Message | Meaning and fix |
|---|---|
| *That link is a web page, not a file* | The site (Mediafire, Drive…) shows a page instead of the file. Download it in your browser, then **FROM FILE...** |
| *That's a mod folder for an FNF engine…* | It's not a standalone game; it goes in an engine's `mods/` folder. See [Which mods work](Adding-Games#which-mods-work). |
| *No game .exe inside that download* | The archive has no Windows build (maybe Linux/Mac/mobile only). Pick a different file on GameBanana. |
| *Couldn't unpack the archive* | The download is corrupt or password-protected. Re-download it. Password-protected archives aren't supported. |
| *7-Zip isn't installed* | Run the installer again; it fetches 7-Zip if your system lacks it. |
| *Couldn't load that GameBanana mod (offline?)* | No internet, or GameBanana is down. Try again later. |
| *Download failed (HTTP 404/403)* | The link is dead or private. |

**Running out of space?** Unfinished downloads are cleaned up automatically. If the launcher was force-closed mid-download, delete `~/Games/FNF/.downloads/`.

---

## Wrong name, icon, art or exe
All fixed in **[Editing Games](Editing-Games)** (**Y** / **F2**):
- **Wrong art or no art:** GameBanana page → **FIND ON GAMEBANANA...** or paste the mod's link.
- **Generic face icon:** **CHOOSE ICON...**, or put an `icon.png` in the game's folder.
- **Weird characters in the name:** just rename it.
- **Art or icons look outdated:** delete `~/.local/share/godot/app_userdata/FNF Launcher/gb_art/` and `/icons/`, then restart.

---

## Music problems
- **Only Freaky Menu plays.** No instrumentals were found. The jukebox only plays `Inst.ogg` / `Inst.mp3` files; some mods pack their audio inside the `.exe`. Press **X** / **F5** to rescan.
- **The same song keeps coming back.** Turn **SHUF** off and on to reshuffle.
- **Music is slower than normal.** You told the idle popup to *Kill him*. 😔 Restart the launcher to undo it.

---

## Steam & Game Mode problems
- **No custom artwork in Steam:** restart Steam; it only loads custom art at startup. If it's still missing, run the installer again with **Add to Steam** ticked.
- **"Steam isn't running" during install:** start Steam, then run the installer again.
- **The launcher isn't in my Game Mode library:** look under **Library → Non-Steam**. If it isn't there, add it with Steam's **Add a Non-Steam Game** → `~/.local/bin/fnf-launcher`.
- **No icon in the Steam list:** see [Steam & Game Mode → The small list icon](Steam-and-Game-Mode#the-small-list-icon).
- **The PC sleeps while a long download runs:** that's your system's power settings. On KDE: System Settings → Power Management. In Game Mode: Steam → Settings → Power.

---

## Discord status not showing
1. Is the Discord desktop app (or Vesktop) **open on this PC**? A browser tab won't work.
2. **Settings → Discord Rich Presence:** is it **ON**, with the right Application ID, and did you press **SAVE**?
3. Discord → User Settings → **Activity Privacy** → *Share your detected activities* must be on.
4. **Remember you can't see your own buttons;** ask a friend to check.
5. **Still nothing?** Test the connection from a terminal:
   ```sh
   echo '{"activity":{"details":"test"}}' | python3 ~/.local/share/fnf-launcher/app/tools/discord_rpc.py YOUR_APP_ID
   ```
   `connected to …discord-ipc-0` means it works. `rejected the handshake` means the Application ID is wrong. No output means Discord isn't reachable; if Discord is a Flatpak, try restarting it.

---

## Friends page is empty
- **"Set up the friends server first":** paste your server link in Settings. See [Friends Page](Friends-Page).
- **"Couldn't read your Steam friends list":** open Steam and log in at least once on this PC.
- **"No friends online right now":**
  - Your friends need **the same server link** and the launcher open.
  - They need **SHARE MY STATUS** on.
  - You need to be Steam friends.
- **Check the server:** open its address in a browser. It should say *FNF Launcher friends server is running*. If you see an error, check that the Worker's KV binding is named exactly `STATUS`.

---

## Launcher won't open
1. Run it from a terminal to see the error:
   ```sh
   ~/.local/bin/fnf-launcher
   ```
2. **`SCRIPT ERROR` / `Parse Error`** after you edited a file: undo your change, or reinstall to restore the original files.
3. **A missing texture or `res://assets/funkin/...` error:** the FNF assets didn't download. Run the installer again.
4. **Stuck on a black screen:** delete `~/.local/share/fnf-launcher/app/.godot/` (Godot's import cache) and start it again.

---

## Installer problems
| Problem | Fix |
|---|---|
| Double-clicking opens a text editor | Right-click → Properties → tick **Is executable**, or run `bash FNF-Launcher-Installer.sh` in a terminal. |
| *Missing programs: …* | Install the listed ones with your package manager. On SteamOS and Bazzite this shouldn't happen. |
| *Couldn't reach GitHub* / *download failed* | Check your internet; GitHub may be briefly down. Run it again. |
| *failed its checksum* | The download got corrupted. Just run it again. |
| *This installer file is damaged* | Re-download the installer; the file got cut off. |
| The window never appears | Run it in a terminal with `--cli` to see what's happening. |
| *Needs an x86_64 PC* | ARM devices (Raspberry Pi, Apple Silicon Linux…) aren't supported. |

---

## Starting over
To reset only the launcher's settings and library (your games are kept):
```sh
rm -rf ~/.local/share/godot/app_userdata/"FNF Launcher"
```
For a full uninstall, see [Installing → Uninstalling](Installing#uninstalling).

---

**Still stuck?** [Open an issue](https://github.com/QueenMoRi1/FNF-Launcher/issues). Include your game's log and what you tried.
