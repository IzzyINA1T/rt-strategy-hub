# Reserve‑Trip Strategy Hub (Netlify + Notion Embed)

Single‑file app refactored into a tiny repo with external JS and JSON state so you can:
- deploy to **Netlify** in ~30 seconds,
- embed in **Notion** via an `Embed` block,
- **sync/share state** across devices using either:
  1) Import/Export JSON (easy + offline), or
  2) Shareable URL: the app can encode state in the URL (`?state=<base64>`).

## Quick Deploy (Netlify)
1. Create a new Git repo and add these files.
2. Push to GitHub/GitLab/Bitbucket.
3. In Netlify, **New site from Git** → pick your repo.
4. Build command: _none_ (static site)
5. Publish directory: `/`

Optional: drag‑and‑drop this folder to [app.netlify.com/drop](https://app.netlify.com/drop).

## Notion Embed
- Use your Netlify public URL with `?embed=1` to simplify UI for embeds:
  `https://YOUR-SITE.netlify.app/?embed=1`

## Data Sync Options
- **JSON**: Use the Settings → Save/Export to download `strategy-state.json`, then overwrite `data/default-state.json` in your repo or host it anywhere and open the app with `?data=<PUBLIC_JSON_URL>`
- **URL**: Use Settings → “Shareable URL” to copy a link with the state embedded (base64). Anyone opening it will load that state instantly.

## Files
- `index.html` – main page (loads Chart.js & Tailwind via CDN)
- `assets/app.js` – all interactivity (hash‑router, charts, tracker, settings, syncing)
- `data/default-state.json` – default state loaded on first visit
- `netlify.toml` – headers & basic security



---

## Multi-user Sync (Server-side)

This repo includes a Netlify Function at `netlify/functions/state.js` that stores the hub's state in **Netlify Blobs** (built-in object storage). No database, no repo commits.

**How it works:**
- On load, the app calls **GET `/api/state`** to pull the latest shared state.
- On Save in Settings, it writes via **POST `/api/state`**.
- If the function isn't available, the app falls back to `data/default-state.json`, URL state, and localStorage.

**Enable in your site:**
1. Netlify will auto-detect `netlify/functions/` and deploy the function.
2. In Site Settings → Functions → Blobs, enable Blobs (if not already enabled for your team/plan).

**Endpoints:**
- `GET /.netlify/functions/state` (or `/api/state` via redirect)
- `POST /.netlify/functions/state` with JSON body:
  ```json
  {
    "interestMin": [9,12,18,10,16],
    "interestMax": [16,28,36,20,34],
    "vpropInc": [7,6.5,7.5,7,7],
    "kpis": {"hotels":{"t":40,"a":0},"subs":{"t":75,"a":0},"ttv":{"t":300000,"a":0},"iata":{"t":15,"a":0}}
  }
  ```

**CORS:** The function allows any origin by default; tighten it by checking `request.headers.get('origin')` against an allowlist.


---

## Extras Included
- **Read-only mode**: add `?readonly=1` to the URL to hide Settings and all editing/reset buttons (perfect for a public embed).
- **Environment Check**: in **Help & About**, click **Run Check** to validate Function/Blobs connectivity, tenant, token presence, and read/write status.
- **Per-tenant export filenames**: exported JSON becomes `strategy-state-<tenant>.json`.

## Local development
- Install Netlify CLI (`npm i -g netlify-cli`), then run `netlify dev`.
- Copy `.env.example` to `.env` and set `RT_API_TOKEN` and (optionally) `ALLOWED_ORIGINS`.
