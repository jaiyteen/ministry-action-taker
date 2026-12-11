# Ministry Action Hub — web app

A single-file, offline-capable front end for the church action tracker. Every action lives in the
**Actions** tab of the *Ministry Action Hub* Google Sheet; this app only reads and writes through an
Apps Script web app.

No build step. No dependencies. Everything (CSS, JS, icons) is inline or in `icons/`.

## Files

| File | What it does |
|---|---|
| `index.html` | The whole app — Active / Reminders / History, urgency colours, search, sort, add/edit, notes, stats, export, dark mode, sync queue |
| `manifest.json` | PWA metadata so it installs to a home screen |
| `sw.js` | Service worker — offline shell + background sync of queued edits |
| `vercel.json` | Headers: `sw.js` never cached (so updates land), correct manifest MIME, no-cache HTML |
| `icons/` | 192/512 px install icons + SVG source |

## Deploy (Vercel)

1. Push this folder to a GitHub repo (these five items at the repo root).
2. <https://vercel.com/new> → **Import** the repo.
3. Framework Preset **Other**, Build Command **empty**, Output Directory `.` → **Deploy**.
4. Every push to the default branch redeploys automatically.

Any static host works the same way — Netlify, Cloudflare Pages, GitHub Pages. HTTPS is required for
the service worker and notifications.

## After deploying, point it at your backend

Open the site → **Settings** → paste the Apps Script Web App URL (ends in `/exec`) → **Save**.
Items appear tagged with where they came from: `via form`, `via voice`, `via email`, `via link`.

The backend (`Code.gs`) lives in the Google Sheet under **Extensions ▸ Apps Script**. It is
deliberately **not** in this repo.

## Two things to never commit

- The **Gemini API key** — it is stored in Apps Script *Script Properties*, never in code.
- Nothing else here is secret; the `/exec` URL is shareable but anyone with it can add actions.

## Updating the app later

`sw.js` caches the shell, so after changing `index.html` bump `const CACHE = "action-hub-v2"` to
`v3`. Otherwise phones keep serving the old copy from cache.
