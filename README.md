# Sarthi — Verified Mentorship Platform (Demo)

A single-file prototype of a mentorship platform: verified mentors from premier institutes, token-based wallet, timed chat / voice / video sessions, and a graphics-only mentor feed.

No build tools required — React, Babel, and Tailwind load from a CDN inside `index.html`.

## 🚀 Deploy on GitHub Pages (5 minutes, free)

1. **Create a repository**
   - Go to [github.com/new](https://github.com/new)
   - Name it anything, e.g. `sarthi` (or `<your-username>.github.io` for a cleaner URL)
   - Keep it **Public**, click **Create repository**

2. **Upload the file**
   - On the repo page, click **Add file → Upload files**
   - Drag in `index.html` (and this `README.md` if you like)
   - Click **Commit changes**

3. **Turn on GitHub Pages**
   - Go to **Settings → Pages** (left sidebar)
   - Under *Build and deployment*, set **Source** to `Deploy from a branch`
   - Choose branch `main`, folder `/ (root)`, click **Save**

4. **Open your site**
   - Wait ~1 minute, then visit:
     `https://<your-username>.github.io/sarthi/`
   - (If you named the repo `<your-username>.github.io`, the URL is just `https://<your-username>.github.io/`)

That's it. Every time you edit `index.html` and commit, the site updates automatically within a minute or two.

## ✏️ Editing the app

Everything lives in `index.html`:
- **Mentors** — edit the `MENTORS` array
- **Feed posts** — edit the `FEED_SEED` array
- **Token pricing** — edit `TOKEN_PACKS` and `RATES` (chat/voice/video per-minute cost)
- **Colors** — edit the `C` object at the top

You can edit directly in the browser on GitHub (press `.` on the repo page to open the web editor) — no software needed.

## ⚠️ What this demo is (and isn't)

This is a front-end prototype: all data is in-memory mock data, chat replies are simulated, and calls are UI-only. For production you'd add:
- **Auth & mentor verification** — e.g. Firebase Auth + an admin approval workflow
- **Payments** — Razorpay (India-friendly) for token purchases
- **Real-time chat** — Firebase Firestore or Socket.io
- **Voice/video** — WebRTC via 100ms, Agora, or Twilio
- **Backend token metering** — sessions terminated server-side when balance hits zero
