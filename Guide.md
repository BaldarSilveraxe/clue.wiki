<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Clue Deployment Guide (Vercel + Render)</h1>
<blockquote>
<p>One‑pager to build, ship, verify, and roll back the Clue app. Frontend on <strong>Vercel</strong> (Vite), realtime WS on <strong>Render</strong> (Hocuspocus).</p>
</blockquote>
<hr>
<h2>Overview</h2>
<ul>
<li>
<p><strong>Frontend</strong>: Vite site, deployed to Vercel.</p>
</li>
<li>
<p><strong>Realtime</strong>: Hocuspocus (Yjs) WebSocket server, deployed to Render.</p>
</li>
<li>
<p><strong>Env config</strong>: <code inline="">VITE_WS_URL</code> tells the frontend where the WS server lives.</p>
</li>
</ul>
<p>Repo layout (key bits):</p>
<pre><code>/                    # Vercel picks this as the project root
  index.html
  public/            # static assets served at /
    css/style.css
    img/... svg/... pdf/...
    mindmap.ico
  src/
    main.js          # imports realtime.js and feature modules
    realtime.js      # Yjs + Hocuspocus provider, env-aware
  server/            # Render web service root
    server.js        # Hocuspocus server with healthcheck &amp; origin allow
    package.json
  vercel.json        # (optional) redirect /index.html -&gt; /
</code></pre>
<hr>
<h2>Prereqs</h2>
<ul>
<li>
<p>GitHub repo connected to Vercel &amp; Render.</p>
</li>
<li>
<p>Node LTS 20.x locally (optional for local dev): <code inline="">node -v</code>.</p>
</li>
</ul>
<hr>
<h2>Environments &amp; Variables</h2>
<h3>Frontend (Vercel)</h3>
<p>Add an environment variable in <strong>Vercel → Project → Settings → Environment Variables</strong>:</p>

Key | Value (example) | Target
-- | -- | --
VITE_WS_URL | wss://clue-wr2x.onrender.com | Preview + Production


<p>Render automatically provides <code inline="">PORT</code>; don’t hardcode it.</p>
<hr>
<h2>Deploying</h2>
<h3>A) Frontend → Vercel</h3>
<ol>
<li>
<p>Push to <code inline="">main</code> on GitHub.</p>
</li>
<li>
<p>Vercel auto-builds (Vite) and deploys.</p>
</li>
<li>
<p>Confirm the new deployment under <strong>Deployments</strong> and open it.</p>
</li>
</ol>
<h3>B) WebSocket → Render</h3>
<p><strong>Service settings</strong></p>
<ul>
<li>
<p><strong>Root Directory</strong>: <code inline="">server</code></p>
</li>
<li>
<p><strong>Build Command</strong>: <code inline="">npm install</code></p>
</li>
<li>
<p><strong>Start Command</strong>: <code inline="">npm start</code></p>
</li>
</ul>
<p><strong>Files</strong></p>
<ul>
<li>
<p><code inline="">server/server.js</code> (Hocuspocus with healthcheck and origin allow)</p>
</li>
<li>
<p><code inline="">server/package.json</code>:</p>
<pre><code class="language-json">{ "name":"clue-ws","private":true,"type":"module","scripts":{"start":"node server.js"},"dependencies":{"@hocuspocus/server":"^2.10.0"} }
</code></pre>
</li>
</ul>
<p>Deploy and verify healthcheck:</p>
<ul>
<li>
<p>Visit <code inline="">https://&lt;your-service&gt;.onrender.com/</code> → should show <code inline="">ok</code>.</p>
</li>
</ul>
<hr>
<h2>Verification</h2>
<p><strong>Frontend console</strong> (DevTools → Console):</p>
<pre><code>[Yjs] VITE_WS_URL = wss://...
[Yjs] connecting → wss://...
[Yjs] connected  → wss://...
</code></pre>
<p><strong>Network tab</strong>: filter <code inline="">ws</code> → the <code inline="">wss://…</code> request should be <strong>101 Switching Protocols</strong>.</p>
<p><strong>Render logs</strong>: on page load you should see a connect line:</p>
<pre><code>[WS] connect { origin: "https://&lt;your-vercel-domain&gt;", documentName: "clueboard:CF-24-019" }
</code></pre>
<p>Open two browser tabs to the same room (<code inline="">/?room=CF-24-019</code>) and drag a node; both should move.</p>
<hr>
<h2>Rollback</h2>
<p><strong>Vercel (frontend)</strong></p>
<ul>
<li>
<p>Vercel → Project → <strong>Deployments</strong> → open an older deployment → <strong>Promote to Production</strong>.</p>
</li>
</ul>
<p><strong>Render (WS)</strong></p>
<ul>
<li>
<p>Re-deploy a previous commit (Render → Deploys → select older → <strong>Redeploy</strong>), or push a revert commit in <code inline="">server/</code>.</p>
</li>
</ul>
<hr>
<h2>Common Pitfalls &amp; Fixes</h2>
<ul>
<li>
<p><strong>Missing <code inline="">VITE_WS_URL</code></strong> in production → set it in Vercel envs + redeploy, or commit <code inline="">.env.production</code> with the value.</p>
</li>
<li>
<p><strong>WS won’t connect</strong> but healthcheck is <code inline="">ok</code> → likely <strong>origin blocked</strong>. Remove <code inline="">ALLOW_ORIGINS</code> while testing, then set a proper allowlist.</p>
</li>
<li>
<p><strong>/favicon.ico 404</strong> → place <code inline="">mindmap.ico</code> in <code inline="">/public</code> and <code inline="">&lt;link rel="icon" href="/mindmap.ico"&gt;</code>.</p>
</li>
<li>
<p><strong>Push rejected</strong> (remote ahead) → <code inline="">git pull --rebase --autostash origin main</code> then <code inline="">git push</code>.</p>
</li>
</ul>
<hr>
<h2>One‑Minute Checklist</h2>
<ul class="contains-task-list">
<li class="task-list-item">
<p><input type="checkbox" disabled=""> <code inline="">VITE_WS_URL</code> set in Vercel (Preview + Production) and redeployed.</p>
</li>
<li class="task-list-item">
<p><input type="checkbox" disabled=""> Render WS healthcheck shows <code inline="">ok</code>.</p>
</li>
<li class="task-list-item">
<p><input type="checkbox" disabled=""> Console shows <code inline="">[Yjs] connected</code> and Network shows <strong>101</strong> for <code inline="">wss://…</code>.</p>
</li>
<li class="task-list-item">
<p><input type="checkbox" disabled=""> Two tabs in the same room stay in sync.</p>
</li>
<li class="task-list-item">
<p><input type="checkbox" disabled=""> (After testing) <code inline="">ALLOW_ORIGINS</code> restricted to production + preview + localhost.</p>
</li>
</ul></body></html><!--EndFragment-->
</body>
</html>