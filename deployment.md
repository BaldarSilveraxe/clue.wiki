# Clue Board — Deployment Guide (Vercel + Render)

This guide covers environment setup, build/publish flows, rollbacks, and common troubleshooting for the Clue Board project.

---

## Overview
- **Frontend**: Static Vite app → **Vercel** (CDN, previews, envs)
- **Realtime backend**: **Hocuspocus** WebSocket server → **Render** (or any long‑running Node host)
- **Optional persistence**: Redis/Postgres/S3

---

## Environments & Variables

### Required Variables (Frontend)
These are consumed at **build time** (prefixed with `VITE_`).

| Key | Example | Purpose |
|---|---|---|
| `VITE_WS_URL` | `wss://your-ws.onrender.com` | Browser connects to Hocuspocus via secure WebSocket |

> On Vercel, set these per‑environment (Production, Preview, Development).

### Required Variables (Hocuspocus Server)
Provided to the Render service (or equivalent host).

| Key | Example | Purpose |
|---|---|---|
| `PORT` | `10000` (injected by Render) | Port your server binds to |
| `NODE_ENV` | `production` | Enable prod behavior |
| `ALLOWED_ORIGINS` | `https://clue.example.com,https://clue-*.vercel.app` | CORS/WSS origin checks |
| `PERSISTENCE` | `redis` | `none` \| `redis` \| `postgres` |
| `REDIS_URL` | `rediss://:pwd@host:port/0` | If using Redis persistence |
| `LOG_LEVEL` | `info` | `debug` \| `info` \| `warn` \| `error` |

> Keep secrets (tokens, URLs with creds) out of the repo. Use Vercel/Render dashboards.

---

## Prerequisites
- **Node.js LTS 20.x**
- **Git** (Windows/macOS/Linux). Tested on Windows: `git version 2.51.0.windows.1` or newer.

### Install Git (Windows)
1. Download **Git for Windows**: https://git-scm.com/download/win
2. During setup, recommended options:
   - **Editor**: your choice (VS Code is fine)
   - **Adjust PATH**: *Use Git from the command line and also from 3rd‑party software*
   - **HTTPS transport**: *Use the OpenSSL library*
   - **Line endings**: *Checkout Windows‑style, commit Unix‑style (recommended)*
   - **Terminal emulator**: *Use Windows’ default console* (or MinTTY if preferred)
   - **Credential helper**: *Git Credential Manager*
3. Verify:
   ```bash
   git --version
   # expected: git version 2.51.0.windows.1 (or newer)
   ```

### First‑time Git config (any OS)
```bash
# identify yourself
git config --global user.name "Your Name"
git config --global user.email "you@example.com"

# sensible defaults
git config --global init.defaultBranch main
# On Windows, keep this to avoid CRLF diffs
git config --global core.autocrlf true
# Use the modern credential manager on Windows
git config --global credential.helper manager
```

### (Optional) SSH instead of HTTPS
```bash
# generate key (ed25519)
ssh-keygen -t ed25519 -C "you@example.com"
# add to ssh-agent
ssh-add ~/.ssh/id_ed25519
# copy the public key and add to GitHub → Settings → SSH and GPG keys
cat ~/.ssh/id_ed25519.pub
```

### Clone & keep up to date
```bash
# one‑time clone
cd %USERPROFILE%/projects
git clone https://github.com/BaldarSilveraxe/clue.git
cd clue

# day‑to‑day
git pull --rebase
# check status / branches
git status
git branch -vv
```

---

## Local Development
1. **Install** Node.js LTS 20.x
2. `npm ci`
3. Start Hocuspocus locally (if repo has `server/`):
   ```bash
   npm run server:dev
   # or: node server/index.js
   ```
4. Start the frontend:
   ```bash
   npm run dev
   ```
5. Set `VITE_WS_URL` to your local WS (e.g., `ws://localhost:1234`) via `.env.local`.

---

## Frontend: Deploy on Vercel
1. **Import GitHub repo** in Vercel → select project.
2. **Framework preset**: Vite.
3. **Build & Output** (defaults unless customized):
   - Build Command: `npm run build`
   - Install Command: `npm ci`
   - Output Dir: `dist`
4. **Environment Variables** → add `VITE_WS_URL` for Production and Preview.
5. **Custom Domain** (optional): add domain and verify DNS.
6. **Preview Deploys**: Every PR auto‑builds (great for testing against a Preview WS).

### Promote/Rollback (Vercel)
- From a preview, **Promote to Production**.
- To rollback, open **Deployments → Production → Rollback** to a previous successful build.

---

## Realtime Backend: Deploy on Render
> Assumes a `server/` folder with a minimal Hocuspocus entry (e.g., `server/index.ts|js`).

### 1) Create a Web Service
- **New → Web Service**
- **Repository**: select your GitHub repo/monorepo path
- **Environment**: Node
- **Build Command**: `npm ci && npm run build` (or `npm ci` if plain JS)
- **Start Command**: `npm run start` (e.g., `node server/index.js`)

### 2) Environment
- Add `ALLOWED_ORIGINS`, `NODE_ENV=production`, optional `PERSISTENCE`, `REDIS_URL`.
- Render injects `PORT` — your server must listen on `process.env.PORT`.

### 3) Health & Scaling
- **Health Check**: Expose `GET /healthz` in the same server (HTTP) to return `200` quickly.
- **Instance Type**: Start small, scale vertically as needed.
- **Autoscaling**: Optional; WS loads are connection‑heavy.

### 4) WebSockets
- Render supports WS/WSS out of the box. Use **WSS** in production.
- Ensure your server rejects non‑allowed origins (compare `Origin` header to `ALLOWED_ORIGINS`).

### 5) Persistence (Optional)
- **Redis**: Use Render Redis or Upstash. Provide `REDIS_URL` and enable the Hocuspocus Redis provider in your code.
- **Backups**: If critical, snapshot Redis or mirror to object storage.

### Rollback (Render)
- **Deploys** tab → select prior successful deploy → **Rollback**.

---

## Minimal Hocuspocus Server (Example)
```ts
// server/index.ts
import { Server } from '@hocuspocus/server'
import { Logger } from '@hocuspocus/extension-logger'
import { cors } from './lib/cors' // your tiny origin check helper

const allowed = (process.env.ALLOWED_ORIGINS || '')
  .split(',')
  .map(s => s.trim())
  .filter(Boolean)

const server = Server.configure({
  port: Number(process.env.PORT) || 1234,
  extensions: [Logger()],
  onConnect: ({ request }) => {
    const origin = request.headers.get('origin') || ''
    if (!allowed.length || allowed.includes(origin)) return
    throw new Error('Origin not allowed')
  },
})

server.listen()

// Optional express/fastify above for GET /healthz → res.status(200).send('ok')
```

---

## Verification Checklist
- **Frontend** loads from Vercel on custom domain/preview URL.
- **WSS** connects: open DevTools → Network → `wss://…` shows `101 Switching Protocols`.
- **Presence**: open two browser windows and confirm cursors/updates sync.
- **CORS/Origins**: Confirm only allowed domains connect.

---

## Troubleshooting
- **WS fails to connect**
  - Check `VITE_WS_URL` (scheme `wss://` in prod, host reachable).
  - Confirm server binds to `process.env.PORT` (Render injects random).
  - Review `ALLOWED_ORIGINS` formatting (comma‑separated, no spaces or include trimming).
- **Mixed Content**
  - Using `http://` WS under `https://` site → must use `wss://`.
- **Sticky sessions?**
  - Hocuspocus is CRDT‑based; sticky not required, but avoid frequent restarts.
- **Performance**
  - Many idle clients → consider ping/keepalive. Size instances for concurrent sockets.

---

## Release Management Tips
- Tag releases in Git (`vX.Y.Z`).
- Use Vercel previews tied to PRs; promote after WS is deployed.
- Keep a **staging** WS URL and map staging Preview builds to it via Vercel Environment Variables.

---

## .env Templates

**Frontend (`.env`)**
```
# Used at build time; safe to commit only if values are non‑secret
VITE_WS_URL=wss://your-hocuspocus.onrender.com
```

**Server (`.env`)**
```
NODE_ENV=production
ALLOWED_ORIGINS=https://clue.example.com,https://clue-*.vercel.app
PERSISTENCE=none
# REDIS_URL=rediss://:pwd@host:port/0
```

---

## Rollback Playbook (Quick)
1. **Render (WS)**: Roll back service to last green deploy.
2. **Vercel (FE)**: Promote last good Preview to Production **or** rollback Production to prior deploy.
3. **Verify**: Health check, WS connections, presence sync.

