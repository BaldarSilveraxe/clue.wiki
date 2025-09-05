# Clue Architecture (Vite + Yjs + Hocuspocus)

> High‑level map of how the app is wired today and where to extend it safely.

---

## Big Picture

* **Client (Vercel)**: Vite bundle (HTML/CSS/JS). Renders the UI (canvas boards, panels) and runs the Yjs client.
* **Realtime (Render)**: Node service running **Hocuspocus**, a WebSocket server that syncs Yjs docs between clients.
* **Transport**: WebSocket. Frontend gets the WS URL via `VITE_WS_URL`.

```
┌────────────────────────┐        wss://…onrender.com          ┌────────────────────────────┐
│ Browser (Vite bundle)  │  ◀──────────────────────────────▶  │ Hocuspocus (Yjs server)    │
│  - Canvas UI           │             (Y-WebSocket)           │  - Doc routing             │
│  - Yjs (doc)           │                                      │  - Auth/origin hooks       │
│  - Hocuspocus provider │                                      │  - (optional) persistence  │
└────────────────────────┘                                      └────────────────────────────┘
```

---

## Realtime Model

### Document naming

* One Yjs document per room: `clueboard:<roomCode>` (e.g., `clueboard:CF-24-019`).
* Future: multiple docs per room (boards, chat, notes): `board:<room>`, `chat:<room>`, etc.

### Data shape (current)

`src/realtime.js` uses a Y.Map called `nodes` with nested Y.Maps for each node:

```ts
nodes: Map<string, YMap> where YMap has keys: { id, x, y, w, h, label }
```

Example:

```
YDoc
 └─ nodes (YMap)
     ├─ left   (YMap: { id:"left",   x:80,  y:80,  w:160, h:100, label:"Left" })
     ├─ center (YMap: { id:"center", x:320, y:80,  w:160, h:100, label:"Center" })
     └─ right  (YMap: { id:"right",  x:560, y:80,  w:160, h:100, label:"Right" })
```

### Inbound updates (pull)

* We use `yNodes.observeDeep` to catch ANY nested map changes.
* For each changed node map, we read `{id,x,y}` and apply to the canvas via `window.__clue.setPos(id,x,y); draw()`.

### Outbound updates (push)

* The canvas drag handler calls `window.__ySetNodePos(id, x, y)`.
* Writes are **throttled** by `requestAnimationFrame` per id (prevents flooding the WS).
* Within a Yjs transaction, we set `x`,`y` on the node map if they actually changed.

---

## Hocuspocus Server (Render)

* Accepts WS upgrades and routes clients to a document by `name` (room).
* Hooks used:

  * `onConnect` — log origin & doc name; enforce origin allowlist.
  * `onRequest` — simple healthcheck `GET / → ok`.
  * `onListen`  — log port & allowed origins.
* **Origins**: during development we allow all (unset `ALLOW_ORIGINS`). In production, allowlist Vercel domains + localhost.
* **PORT**: Render provides `PORT`; the server uses `process.env.PORT`.

### Persistence (future)

* Today: ephemeral memory (state vanishes if the WS restarts).
* Options to persist:

  * Hocuspocus persistence adapters (e.g., SQLite, Postgres, or filesystem snapshots).
  * Redis for pub/sub scaling across instances.
* Recommendation: start with **single instance + snapshots**, then add **Redis** when you have multi‑instance.

---

## Security & Access

* **Origin allowlist** in the WS server to prevent drive‑by connections.
* **Room secrecy**: avoid guessable room names for private sessions. Consider short join codes.
* **Auth (later)**: signed tokens or session cookies checked in `onConnect`; enforce roles (GM vs Player).
* **Rate limiting**: not usually required for Hocuspocus traffic, but consider IP rate limits for HTTP endpoints.

---

## Performance Notes

* **CRDT granularity**: keep Yjs values small and structured; large blobs (images, PDFs) should live on CDN/storage, referenced by URL.
* **UI frequency**: throttle drag writes (done), debounce resizes.
* **Render cost**: a single WS instance is cheap for small rooms; add Redis pub/sub when you need horizontal scale.

---

## Observability

* **Client**: Console logs show provider `connecting/connected/disconnected`; the browser Network tab shows **101 Switching Protocols** for WS.
* **Server**: Render logs show `onConnect` lines with origin & doc; blocked origins are explicit.
* **Uptime**: simple external ping of `GET /` (expects `ok`). Add alerts if needed.

---

## Extension Points

* **Presence**: add Yjs Awareness for cursors and “is typing”.
* **More tools**: maps, notebooks, timelines can share the same room doc or get separate docs.
* **Permissions**: per‑node locks, GM‑only write access.
* **Persistence**: autosave snapshots (interval) and restore on boot; allow exporting a board to JSON.

---

## Developer Workflow (tl;dr)

* Local: run Vite + local Hocuspocus (`npm run dev` & `node server/server.js`), set `WS_URL` to `ws://localhost:8080`.
* Preview/Prod: Vercel deploys the bundle; Render hosts WS; `VITE_WS_URL` points to `wss://…onrender.com`.
* Debug: check Console logs, Network WS status 101, Render logs for origin or connect events.

---

## Known Gotchas

* Vite envs are **compile‑time**: after changing `VITE_WS_URL`, redeploy.
* WebSockets must use **wss\://** on HTTPS pages (mixed content otherwise).
* VPNs/corporate networks can block WS; test with `wss://echo.websocket.events` to isolate client issues.

---

## Glossary

* **Yjs**: CRDT framework enabling conflict‑free shared state.
* **Hocuspocus**: WS server for Yjs, with hooks for auth/persistence.
* **CRDT**: Conflict‑free Replicated Data Type; merges concurrent edits deterministically.
* **Awareness**: lightweight transient presence channels on top of Yjs.
