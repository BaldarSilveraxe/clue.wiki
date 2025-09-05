# Clue: Windows Setup Checklist (PowerShell)
## 0) Open PowerShell
Start → type PowerShell (or Windows Terminal → PowerShell tab).
## 1) Install prerequisites
_(PowerShell)_
```
# Git
winget -v
winget install --id Git.Git -e
git --version
# If "git not recognized", add to PATH for this session:
$env:Path += ";C:\Program Files\Git\cmd"

# Node.js LTS (includes npm)
winget install OpenJS.NodeJS.LTS
node -v
npm -v
```
## 2) Clone and run the frontend (Vite)
_(PowerShell)_
```
# Workspace
mkdir "$env:USERPROFILE\projects" -ea 0
cd "$env:USERPROFILE\projects"

# Clone
git clone https://github.com/BaldarSilveraxe/clue.git
cd .\clue

# First-time Git identity (one-time)
git config --global user.name "Your Name"
git config --global user.email "you@example.com"

# Install & run
npm install
npm run dev
# Visit http://localhost:5173/
```
## 3) Realtime client (Yjs + Hocuspocus provider)
_(PowerShell)_
```
# Add deps
npm i yjs @hocuspocus/provider
```
Create src/realtime.js (import it from src/main.js):

_(js)_
```js
// src/main.js
import './realtime.js';
```
src/realtime.js (env-aware & status logs):

_(js)_
```js
import * as Y from "yjs";
import { HocuspocusProvider } from "@hocuspocus/provider";

const params   = new URLSearchParams(location.search);
const roomCode = params.get("room") || "CF-24-019";
const docName  = `clueboard:${roomCode}`;

const isLocal  = ["localhost","127.0.0.1"].includes(location.hostname);
const envWs    = (import.meta?.env?.VITE_WS_URL || "").trim();
const base     = isLocal ? (envWs || "ws://localhost:8080") : envWs;
if (!base) console.error("[Yjs] Missing VITE_WS_URL in production.");
const WS_URL   = base;

const doc    = new Y.Doc();
const yNodes = doc.getMap("nodes");

function pull(m){ if(!m) return; const id=m.get("id"), x=m.get("x"), y=m.get("y");
  if(id!=null && x!=null && y!=null){ window.__clue?.setPos?.(id,x,y); window.__clue?.draw?.(); } }

yNodes.observeDeep(evts => { for (const e of evts) { const t=e.target; if(t?.get?.("id")) pull(t); } });

const provider = new HocuspocusProvider({
  url: WS_URL, name: docName, document: doc,
  onStatus: ({status}) => console.log("[Yjs]", status, "→", WS_URL),
  onClose: () => console.log("[Yjs] provider closed"),
});

function ensureNode(id, init){
  if(!yNodes.has(id)){ const m=new Y.Map(); for (const [k,v] of Object.entries(init)) m.set(k,v); yNodes.set(id,m); }
  return yNodes.get(id);
}
const left   = ensureNode("left",   { id:"left",   x:80,  y:80,  w:160, h:100, label:"Left" });
const center = ensureNode("center", { id:"center", x:320, y:80,  w:160, h:100, label:"Center" });
const right  = ensureNode("right",  { id:"right",  x:560, y:80,  w:160, h:100, label:"Right" });

[left,center,right].forEach(m => { m.observe(e=>{ if(e.keysChanged.has("x")||e.keysChanged.has("y")) pull(m); }); pull(m); });

const _rafById=new Map(), _pending=new Map();
window.__ySetNodePos=(id,x,y)=>{
  const m=yNodes.get(id); if(!m) return;
  const nx=Math.round(x), ny=Math.round(y);
  _pending.set(id,{x:nx,y:ny}); if(_rafById.has(id)) return;
  const rafId=requestAnimationFrame(()=>{
    _rafById.delete(id); const p=_pending.get(id); _pending.delete(id); if(!p) return;
    if(m.get("x")===p.x && m.get("y")===p.y) return;
    doc.transact(()=>{ m.set("x",p.x); m.set("y",p.y); });
  });
  _rafById.set(id,rafId);
};

window.__y = { doc, yNodes, provider };
```
Commit:

_(PowerShell)_
```
git add src\realtime.js src\main.js package.json package-lock.json
git commit -m "feat: realtime client (Yjs + Hocuspocus)"
git push
```
## 4) Local WebSocket server (Hocuspocus)
_(PowerShell)_
```
mkdir server -ea 0
notepad .\server\server.js
```
Paste:

_(js)_
```js
import { Server } from "@hocuspocus/server";

const ALLOW = (process.env.ALLOW_ORIGINS || "")
  .split(",").map(s => s.trim()).filter(Boolean);
const isAllowed = o => (ALLOW.length===0) || (!!o && ALLOW.includes(o));

const port = Number(process.env.PORT) || 8080;

const server = Server.configure({
  address: "0.0.0.0",
  port,
  async onConnect({ request, documentName }) {
    const origin = request.headers.origin || "";
    if (!isAllowed(origin)) { console.warn("[WS] Blocked origin:", origin); throw new Error("Blocked origin"); }
    console.log("[WS] connect", { origin, documentName });
  },
  async onRequest({ request, response }) {
    if (request.method==="GET" && request.url==="/") {
      response.writeHead(200, {"content-type":"text/plain"}); response.end("ok"); return;
    }
    response.writeHead(404, {"content-type":"text/plain"}); response.end("not found");
  },
  async onListen({ port }) {
    console.log(`[WS] Hocuspocus listening on ${port}`);
    console.log(ALLOW.length ? "[WS] Allowed origins: " + ALLOW.join(", ") : "[WS] Allowed origins: (ALL)");
  },
});
server.listen();
```
server/package.json:

_(PowerShell)_
```
notepad .\server\package.json
```

```json
{
  "name": "clue-ws",
  "private": true,
  "type": "module",
  "scripts": { "start": "node server.js" },
  "dependencies": { "@hocuspocus/server": "^2.10.0" }
}
```
Install & run (in the server folder):

_(PowerShell)_
```
cd .\server
npm install
node server.js
# Expect: [WS] Hocuspocus listening on 8080
```
## 5) Deploy WS server (Render)
On render.com → New → Web Service:
* Repo: this GitHub repo
* Root Directory: server
* Build Command: npm install
* Start Command: npm start
* Environment: leave ALLOW_ORIGINS empty while testing (allows all)
* Deploy → visit https://<your-service>.onrender.com/ → should show ok.
6) Frontend → WS URL

## Option A (Vercel env var):
Vercel → Project (clue-lf82) → Settings → Environment Variables

Add:
* Key: VITE_WS_URL
* Value: wss://<your-service>.onrender.com
* Target: Preview (and Production)
* Redeploy (Deployments → latest → Redeploy).
Option B (tracked file):

_(PowerShell)_
```
@' 
VITE_WS_URL=wss://<your-service>.onrender.com
'@ | Set-Content -Encoding utf8 .env.production
"`n!.env.production" | Out-File -Encoding utf8 -Append .gitignore
git add .gitignore .env.production
git commit -m "chore: set VITE_WS_URL for production"
git push
```
## 7) Verify sync
* Open the latest Vercel deployment (Deployments → newest → Open).
* DevTools → Console should show:

_(csharp)_
```csharp
[Yjs] connecting → wss://...
[Yjs] connected  → wss://...
```
* Open the same URL in a second tab (same ?room=CF-24-019), drag a node. Both should move.
## 8) Common Git fixes
_(PowerShell)_
```
# Remote ahead (push rejected): bring local up to date
git pull --rebase --autostash origin main
git push

# Force-add ignored env (if you didn’t add the .gitignore exception)
git add -f .env.production
git commit -m "chore: env"
git push
```
## 9) Quick debug tips
* WS sanity test (Console):

_(js)_
```
const s = new WebSocket('wss://<your-service>.onrender.com');
s.onopen=()=>console.log('WS open');
s.onerror=e=>console.log('WS error',e);
s.onclose=e=>console.log('WS close', e.code, e.reason||'(no reason)');
```
* Network tab: filter ws → check status 101 Switching Protocols.
* Render logs: look for Blocked origin: (set/clear ALLOW_ORIGINS accordingly).
