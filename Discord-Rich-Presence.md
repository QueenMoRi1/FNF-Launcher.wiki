# Discord Rich Presence

Show what you're playing on your Discord profile:

| When | Your status shows |
|---|---|
| In the menu | **Choosing a mod** · ♪ *current song* |
| Playing | **Playing VS Whitty** · via GE-Proton11-7 · elapsed time · the mod's GameBanana art · a **Download on GameBanana** button |

The download button only appears if the game has a [GameBanana page](Editing-Games#gamebanana-page).

## Setup (one time, about 2 minutes)
1. Go to [discord.com/developers/applications](https://discord.com/developers/applications) and log in.
2. Press **New Application** and name it **Friday Night Funkin'**. Whatever you type is what friends see after "Playing".
3. Copy the **Application ID**, a long number on the General Information page.
4. In the launcher: **Settings → Discord Rich Presence**, paste the ID, switch it **ON**, and press **SAVE**.
5. **Optional:** under **Rich Presence → Art Assets**, upload an image named exactly `logo`. It's shown while you're in the menu.

## Works with
- The **Discord** app (normal or Flatpak)
- **Vesktop** / Vencord
- **Discord Canary**

The launcher talks to whichever of these is running, through Discord's local connection. Discord must be **open on the same PC**; the web version in a browser doesn't support Rich Presence.

## Things to know
- **You can't see your own buttons.** Discord hides Rich Presence buttons on your own profile, but your friends see them.
- **Activity privacy:** Discord → User Settings → **Activity Privacy** → *Share your detected activities with others* must be on.
- **If Discord restarts,** the launcher reconnects within a few seconds.

## Not showing up?
See [Troubleshooting → Discord](Troubleshooting#discord-status-not-showing).
