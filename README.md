# Abingdon 2026 — Deployment & Setup

## Files in this folder

```
index.html                         ← your plan (renamed from joel-abingdon-v8-2.html)
manifest.json                      ← PWA manifest (makes it installable)
sw.js                              ← service worker (offline caching)
icon-192.png / icon-512.png        ← app icons
netlify.toml                       ← Netlify config (functions + headers)
netlify/functions/strava-webhook.js ← Strava → Firebase auto-completion
```

---

## Part 1 — Deploy to Netlify via GitHub

The plan now needs a proper deploy (not drag-and-drop) because Netlify Functions
require the functions folder to be present at build time.

1. Create a new GitHub repository (can be private)
2. Push all the files in this folder to that repo
3. In Netlify: Sites → Add new site → Import from Git → pick the repo
4. Build settings: leave everything blank (no build command needed, publish directory is `/`)
5. Deploy

Your site URL will be something like `https://joel-abingdon.netlify.app`

---

## Part 2 — PWA install

Once deployed over HTTPS (Netlify handles this automatically):

**Android:** Chrome will show an "Add to Home Screen" banner automatically, or use the ⋮ menu → Install app.

**iOS (Safari):** Tap the Share button → Add to Home Screen. The app will open full-screen with no browser chrome. Requires iOS 16.4+ for full PWA support.

Offline mode kicks in after the first load — the plan is cached locally and works without internet. Firebase sync (save/load state) still needs network.

---

## Part 3 — Strava auto-completion setup

This is a one-time setup. You need three things:

### Step 1 — Create a Strava API app

1. Go to https://www.strava.com/settings/api
2. Create a new app (name it anything, "Abingdon Plan" works)
3. Set "Authorization Callback Domain" to your Netlify URL (e.g. `joel-abingdon.netlify.app`)
4. Note your **Client ID** and **Client Secret**

### Step 2 — Get your refresh token

Run this URL in a browser (replace CLIENT_ID with yours):

```
https://www.strava.com/oauth/authorize?client_id=CLIENT_ID&redirect_uri=http://localhost&response_type=code&scope=activity:read_all
```

Authorise the app. You'll be redirected to localhost with a `code` parameter in the URL.
Copy that code, then run this curl command (replace CLIENT_ID, CLIENT_SECRET, and CODE):

```bash
curl -X POST https://www.strava.com/oauth/token \
  -d client_id=CLIENT_ID \
  -d client_secret=CLIENT_SECRET \
  -d code=CODE \
  -d grant_type=authorization_code
```

The response will contain a `refresh_token`. Save it — this is long-lived and won't expire.

### Step 3 — Add environment variables to Netlify

In Netlify: Site settings → Environment variables → Add variable

| Variable | Value |
|---|---|
| `STRAVA_CLIENT_ID` | your Strava app client ID |
| `STRAVA_CLIENT_SECRET` | your Strava app client secret |
| `STRAVA_REFRESH_TOKEN` | the refresh token from Step 2 |
| `STRAVA_VERIFY_TOKEN` | any string you choose, e.g. `abingdon2026` |
| `FIREBASE_PROJECT_ID` | `runner-plan-host` |
| `FIREBASE_API_KEY` | `AIzaSyC5QoBcLCQR-YwDzLL9FSuHtYd2LbzSHDQ` |
| `PLAN_ID` | `joel-abingdon-2026` |

Redeploy after adding env vars (Netlify → Deploys → Trigger deploy).

### Step 4 — Register the webhook with Strava

Run this once from your terminal (replace the values):

```bash
curl -X POST https://www.strava.com/api/v3/push_subscriptions \
  -F client_id=YOUR_CLIENT_ID \
  -F client_secret=YOUR_CLIENT_SECRET \
  -F 'callback_url=https://YOUR-SITE.netlify.app/.netlify/functions/strava-webhook' \
  -F 'verify_token=abingdon2026'
```

Strava will immediately send a GET verification request to your function.
If it responds with a subscription ID, you're done.

---

## How it works end to end

1. You run → COROS syncs to Strava automatically (as it does now)
2. Strava sends a webhook event to your Netlify Function
3. The function fetches the run's date from Strava API
4. It writes that date to Firebase under `strava_completed_dates`
5. Next time you open the plan, it reads that array and ticks the matching session automatically

Running sessions tick themselves. Strength sessions still need a manual tick.

---

## Troubleshooting

**PWA not installing:** Make sure you're on HTTPS and have visited the site at least once in the last 30 days.

**Sessions not auto-ticking:** Check the Netlify Function logs (Netlify → Functions → strava-webhook → logs). The function logs every run it processes.

**Webhook verification failed:** Double-check that `STRAVA_VERIFY_TOKEN` in Netlify matches exactly what you used in the curl command.
