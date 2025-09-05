# What we deployed (frontend)
* Stack: Vite (static front end) + vanilla JS/Canvas + Yjs client.
* Repo layout (key bits):
```
/index.html
/public/               # static assets served at /
  css/style.css
  img/...
  svg/...
  pdf/...
  mindmap.ico          # favicon (This file name has changed but need a <link> in the <header> on index.html)
/src/
  main.js              # imports features + realtime.js
  realtime.js          # Yjs + Hocuspocus provider
  features/*.js
vercel.json            # optional redirect /index.html → /
```
Index links:
```html
<link rel="icon" href="/mindmap.ico">
<link rel="stylesheet" href="/css/style.css">
<script type="module" src="/src/main.js"></script>
```
## Vercel: project setup

1. Import GitHub repo into Vercel (project = clue-lf82).
     * Vercel auto-detects Vite → build & deploy on every push.
2. Environment variable (critical for realtime):
     * ```VITE_WS_URL = wss://<your-render-service>.onrender.com```
     * Set it in Project → Settings → Environment Variables.
     * Target at least Production (and Preview if you want previews to work too).
     * Redeploy after adding/changing envs.
3. (Optional) Redirect /index.html → / with vercel.json at the repo root:
```json{ "redirects": [ { "source": "/index.html", "destination": "/", "permanent": true } ] }```
4. Static assets live under /public and are served at /.
     * Example: ```/public/mindmap.ico``` → ```https://…/mindmap.ico```.
Realtime: where it runs

## The WebSocket server (Hocuspocus) is not on Vercel; you deployed it to Render:
* Root dir: ```server```
* Build: ```npm install```
* Start: ```npm start```
* Healthcheck: ```https://<your-service>.onrender.com/``` returns ```ok```
* ```src/realtime.js``` reads ```VITE_WS_URL``` (in production) or falls back to ```ws://localhost:8080``` in dev.

## Debugging you did (and why it helped)
* 404 /index.html → Vercel serves ```index.html``` at ```/```. We added a redirect to tidy links.
* /favicon.ico 404 → fixed by placing ```mindmap.ico``` in ```/public``` and linking it. (THIS IS NOT DONE AND FILE NAME IS CHANGED)
* WS failing to connect → confirmed server up (```ok``` page), then checked Console/Network; issues were typically:
     * Env var not injected yet (fixed by redeploy).
     * Origin filtering on the WS server (we recommended allowing all while testing or setting ```ALLOW_ORIGINS```).

## Common Git/Vercel workflow you used
* Push rejected (remote ahead):
```
git pull --rebase --autostash origin main
git push
```
* Track a production env file (optional approach):
     * Create ```.env.production``` with ```VITE_WS_URL=...```
     * Add exception to ```.gitignore```: ```!.env.production```
     * Commit & push → Vercel picks it up.

## How to confirm it’s really working
1. Open your deployed URL (prefer production domain).
2. DevTools → Console should show:
_(CSHARP)_
```
[Yjs] VITE_WS_URL = wss://...
[Yjs] connecting → wss://...
[Yjs] connected  → wss://...
```
3. Open a second tab to the same room (/?room=CF-24-019) and drag a node → both move.
4. If it doesn’t connect:
     * Network tab filter ws → check status is 101 Switching Protocols.
     * Render logs → look for ```Blocked origin``` or errors.
     * Ensure ```VITE_WS_URL``` is set and you redeployed.

## “Why Vercel + Render?”
* Vercel excels at static frontends/CDN; WebSockets on Vercel are limited.
* Render is simple for a persistent Node WS process. This split is a common, solid pattern.

## Next small polish
* Lock down ```ALLOW_ORIGINS``` on Render to your production and preview Vercel domains.
* Add a custom domain on Vercel (optional).
* Add a simple room picker UI (```?room=...``` under the hood).
* Gate rooms with a short code or token if you want basic access control.