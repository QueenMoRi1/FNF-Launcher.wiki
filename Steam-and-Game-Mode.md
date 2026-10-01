# Steam & Game Mode

## Adding FNF Launcher to Steam
The installer does this for you if Steam is running: tick **Add to Steam with custom covers & artwork**. It adds the shortcut, then generates artwork straight into Steam:
- **cover:** the FNF logo plus "LAUNCHER", Girlfriend on her speakers, and the orange
- **wide cover:** the same lockup on the classic yellow menu background
- **game page banner:** the purple menu sketch with Girlfriend
- **logo:** drawn over the banner

**Steam only loads custom art when it starts, so restart Steam** to see it.

Steam wasn't running during install? Start Steam and run the installer again; it only adds what's missing. Or add it by hand: Steam → **Games → Add a Non-Steam Game to My Library → Browse…** → `~/.local/bin/fnf-launcher`.

## The small list icon
Steam's icon next to the name can't be set safely while Steam is running. Set it yourself: right-click **FNF Launcher → Properties**, click the icon square, and choose `~/.local/share/fnf-launcher/app/icon.png`.

## Remaking the artwork
For example, after changing the art files, or if Steam's cache shows old art:
```sh
python3 ~/.local/share/fnf-launcher/app/tools/make_steam_art.py \
  ~/.local/share/fnf-launcher/app/assets/funkin \
  ~/.local/share/fnf-launcher/app/assets/orang/real_orang.png \
  ~/.local/share/Steam/userdata/<YOUR_ID>/config/grid \
  <SHORTCUT_APPID>
```
- **`<YOUR_ID>`** is the folder name under `~/.local/share/Steam/userdata/`.
- **The installer finds `<SHORTCUT_APPID>` for you.** By hand, the easiest way is to run the installer again with only the Steam option ticked.

This needs `python3-pillow`, which is included on Bazzite and SteamOS.

## Using your own artwork
Steam's own way: right-click the game → **Manage → Set custom artwork**, or download covers from [SteamGridDB](https://www.steamgriddb.com) with its Decky plugin. Your own art replaces the generated art.

## Playing in Game Mode
- **Everything works with a controller.** See [Controls](Controls).
- **Text boxes:** open the on-screen keyboard with **Steam + X**.
- **File pickers** (FROM FILE..., IMPORT LIST...): in Game Mode the launcher uses its own controller-friendly picker, because Game Mode has no system file dialog.
- **Games start inside the same Game Mode session.** When you quit a game, you're back in the launcher.
- **Performance overlay, frame limits** and similar work as they do for any Steam game, through the Quick Access menu (**···**).

## Desktop Mode
Games open in their own window. When you close the game, the launcher comes back to the front and accepts input again.

## Other apps in Game Mode
To add another Linux app (Discord, Vesktop…) to Game Mode the same way, use Steam's **Add a Non-Steam Game**. On Bazzite and SteamOS, you can also right-click an app's menu entry and choose **Add to Steam**.
