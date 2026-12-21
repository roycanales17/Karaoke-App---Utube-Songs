# Encore karaoke: YouTube edition setup

Encore turns your YouTube account into a karaoke app: your YouTube playlists are your library, you search karaoke videos, and playlists you make in Encore are saved back to YouTube. It's built for one person: you.

The folder has four files:

| File | What it is |
|---|---|
| `index.html` | The whole app |
| `config.js` | Where your Google client ID goes |
| `icon-180.png` | Home-screen icon for your iPhone |
| `SETUP.md` | This guide |

Total setup time is about 15–20 minutes. You do it once.

---

## 0. Try the demo first (optional, 1 minute)

You can click through Encore with sample data before setting anything up. Do step 1, then open:

```
https://YOUR-GITHUB-USERNAME.github.io/encore/?demo
```

The demo has no real videos and saves nothing to YouTube.

---

## 1. Put the files on GitHub Pages

1. On github.com, create a new **public** repository named `encore`.
2. Upload `index.html`, `config.js` and `icon-180.png` to the root of the repo.
3. Go to **Settings → Pages**. Under **Build and deployment**, set **Source: Deploy from a branch**, **Branch: main**, folder **/ (root)**, then **Save**.
4. After a minute your app is live at `https://YOUR-GITHUB-USERNAME.github.io/encore/`.

Write down the **origin**, which is the address without any path: `https://YOUR-GITHUB-USERNAME.github.io`. You'll need it in step 4.

> A private repo needs a paid GitHub plan for Pages. A public repo is fine here, since the files hold no secrets: a client ID only works on the addresses you allow in Google Cloud.

---

## 2. Create a Google Cloud project and turn on the YouTube API

1. Go to <https://console.cloud.google.com/> and sign in with **the same Google account as your YouTube Premium**.
2. At the top, open the project picker → **New project** → name it `Encore` → **Create**, then make sure it's selected.
3. Go to **APIs & Services → Library**, search **YouTube Data API v3**, open it and click **Enable**.

No billing account is needed; the YouTube Data API is free within its daily allowance.

---

## 3. Set up the sign-in screen

Google renamed some of these menus recently. You may see **Google Auth Platform** (Branding / Audience / Data access) or the older **OAuth consent screen**. They're the same settings.

1. Open **Google Auth Platform** (or **APIs & Services → OAuth consent screen**) and click **Get started**.
2. **App name:** `Encore`. **User support email:** your Gmail. **Audience:** **External**. **Contact email:** your Gmail. Agree and **Create**.
3. **Audience → Test users → Add users** → add **your own Gmail address** (the YouTube Premium one) → **Save**.
   Leave the app in **Testing**. Don't publish it.
4. **Data access → Add or remove scopes** → find `https://www.googleapis.com/auth/youtube` ("Manage your YouTube account") → tick it → **Update** → **Save**.

---

## 4. Create the client ID

1. Go to **Google Auth Platform → Clients** (or **APIs & Services → Credentials → Create credentials → OAuth client ID**).
2. **Application type:** **Web application**. **Name:** `Encore web`.
3. Under **Authorized JavaScript origins**, add your origin from step 1, for example `https://yourname.github.io`.
   - No path, no trailing slash.
   - To test on your computer too, also add `http://localhost:8080`.
4. Leave **Authorized redirect URIs** empty. **Create**.
5. Copy the **Client ID**. It ends in `.apps.googleusercontent.com`.

---

## 5. Paste the client ID into `config.js`

Edit `config.js` in your repo (the pencil icon on GitHub works) so it reads:

```js
window.ENCORE_CONFIG = {
  clientId: "1234567890-abc123.apps.googleusercontent.com"
};
```

Commit. GitHub Pages updates within a minute.

---

## 6. Sign in on your iPhone

1. Open your Encore address in **Safari**.
2. Tap **Sign in with Google** and choose your YouTube Premium account.
3. You'll see **"Google hasn't verified this app."** That's expected for a personal project in Testing. Tap **Continue**, then allow access to your YouTube account.
4. Your YouTube playlists appear on Home and in Your Library.
5. Tap **Share → Add to Home Screen** to get the Encore icon.

**For ad-free videos:** also sign in at <https://www.youtube.com> in the same Safari with your Premium account. YouTube usually recognises Premium inside embedded players then. If Safari's tracking protection blocks that, you may see an occasional ad; it isn't something the app can switch off.

---

## How it works day to day

- **Playlists sync both ways.** Make, rename or delete a playlist in Encore and it changes on YouTube. Add songs in the YouTube app and tap the reload button on a playlist page in Encore to see them. New playlists from Encore are **private** on your channel.
- **Signing in again.** Google gives Encore access for about an hour at a time. When it runs out, Encore shows **"Your YouTube session ended. Reconnect"**. Tap it; it's usually one tap since you've already approved the app. You don't need to type your password again unless Google asks.
- **Daily allowance.** Google gives each project a free daily budget. Adding or removing a song or playlist costs 50 units out of 10,000 (about 200 changes a day). Searches are tighter at about 100 a day, so Encore keeps every search result on your phone for a week and reopening an artist or mix doesn't search again. The allowance resets at midnight US Pacific time (around 3–4 pm in Manila).
- **Search filters.** **Music only** limits searches to YouTube's Music category. **Karaoke versions only** keeps videos whose title, tags or description say karaoke, videoke, minus one or instrumental. Shorts (under 1 minute) and compilations (over 15 minutes) are always hidden. A note under the results says how many were hidden, with **Show them** to see everything. Checking tags and length costs 1 unit per search, on top of the search's 100.
- **Save searches with links.** In Encore's Search tab, **Search on YouTube** opens the YouTube app with your search. There, tap **Share → Copy link** on a song, come back and tap **Paste YouTube link** (or paste it straight into the search box). A link costs 1 unit instead of 100 for a search. Playlist links work too and open as a playlist you can sing through.
- **The video must stay on screen.** YouTube's rules don't allow playing a video hidden or as audio only, so Encore pauses when you leave the player and the mini player's play button reopens it. Lyrics come from the karaoke video itself.
- **Sound presets and key change aren't available.** Browsers don't let a web page process audio coming from YouTube's player. Use your JBL's EQ in its app, and plug your mic straight into the speaker for echo.
- **Some videos won't play.** A few channels block playback outside YouTube. Encore tells you and skips to the next song.

## If something goes wrong

| What you see | Fix |
|---|---|
| "Setup needed" in Your Library | `config.js` still has `YOUR_CLIENT_ID`. Do step 5. |
| Google error **"redirect_uri_mismatch"** or **"origin not allowed"** | The address in step 4 doesn't match exactly. Use only `https://yourname.github.io`. |
| Google error **"access_denied"** or **"app is in testing"** | Your Gmail isn't in **Test users** (step 3.3). |
| "Today's YouTube limit is used up" | Wait until the allowance resets, around 3–4 pm Manila time. Meanwhile, saved searches and opened playlists still play, and adding songs in the YouTube app still works. |
| "Safari blocked the Google sign-in window" | In iPhone **Settings → Safari**, turn off **Block Pop-ups** (or allow them for this site), then tap Sign in again. |
| "Encore needs permission" | You unticked the YouTube box on Google's permission screen. Tap **Allow** or **Sign in again** and keep it ticked. |
| "Your YouTube session ended" | Normal after about an hour. Tap **Sign in**. |
| "Can't play this video here" | That channel blocks playback outside YouTube. Pick another karaoke version. |
| "Couldn't reach YouTube" / orange **You're offline** bar | Check your connection. When it comes back, Encore reloads the screen by itself, or tap **Try again**. |
| Several songs in a row skip, then it stops | Encore stops after 3 failed videos in a row so it can't skip through your whole playlist. Check your connection, then play again. |

## Testing on your computer

```bash
cd encore
python3 -m http.server 8080
# open http://localhost:8080 (and http://localhost:8080/?demo for the demo)
```

Make sure `http://localhost:8080` is in the authorized JavaScript origins (step 4).
