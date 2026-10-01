# Friends Page

Press **F3** / **Start** to see which of your **Steam friends** are on FNF Launcher right now and what they're playing. If a friend is playing a mod you don't have, press **GET IT** to add it to your download queue. If you already have it, the row says **INSTALLED**.

## How it works
- **Your friends list** comes straight from your Steam install on your PC. No login or API key is needed.
- **Who's online:** Steam can't share "playing mod X" for non-Steam apps, so the launchers share it through a **small free server you deploy once**. Everyone in your group points their launcher at the same server.
- **Updates:** each launcher posts its status (menu, or the mod it's playing) when it changes, plus a heartbeat every 5 minutes. A status expires after 15 minutes, so someone who went offline drops off the list. The page refreshes every minute while it's open, and the bottom bar shows **N FRIENDS ONLINE**.

## Setting up the server (free, about 5 minutes)
The server is `server/worker.js` in the [source repo](https://github.com/QueenMoRi1/FNF-Launcher). It runs on Cloudflare Workers' free tier.

1. Make a free account at [dash.cloudflare.com](https://dash.cloudflare.com).
2. **Storage & Databases → KV → Create**, and name it `fnf_status`.
3. **Workers & Pages → Create → Worker** → **Deploy** → **Edit code**. Delete everything, paste in `worker.js`, and press **Deploy**.
4. In the Worker's **Settings → Bindings → Add → KV namespace**:
   - Variable name: `STATUS`
   - KV namespace: `fnf_status`
5. Copy your Worker's address, like `https://fnf-friends.yourname.workers.dev`. Open it in a browser to check: it should say *FNF Launcher friends server is running.*
6. In the launcher: **Settings → Friends server**, paste the address, and press **SAVE**.
7. Send the same address to your friends.

## Privacy
- **What's shared:** your Steam account number, your Steam name, and the name, GameBanana link and art of what you're playing. Only people whose launcher uses your server, and who have you as a Steam friend, can see it.
- **To stop sharing,** switch **SHARE MY STATUS** to **DON'T SHARE** in Settings. You can still see friends who do share.
- **There's no login,** so statuses aren't verified. It's meant for friends, not strangers.
- **Download links are restricted:** the server only accepts `gamebanana.com/mods/…` pages and GameBanana art, so a friend's status can never point your launcher at another download.

## Not working?
See [Troubleshooting → Friends page](Troubleshooting#friends-page-is-empty).
