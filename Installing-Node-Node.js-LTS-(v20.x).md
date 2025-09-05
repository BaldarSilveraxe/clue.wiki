Here’s a quick, Windows-focused refresher for installing Node.js LTS (v20.x) and confirming it’s good to go.

Install (pick one)

### A) Using Winget (easiest)

_(PowerShell)_
```
winget install OpenJS.NodeJS.LTS
```

### B) Using the official installer

Go to [(https://nodejs.org)](https://nodejs.org?utm_source=chatgpt.com)

 → download LTS (Windows x64 .msi).

Run it → keep defaults (includes npm) → finish.

### Verify

Open a new PowerShell (so PATH refreshes), then:

_(PowerShell)_
```
node -v   # expect v20.x.x
npm -v    # expect 10.x or 11.x (varies)
```

_(PowerShell)_
```
Optional: update npm
npm install -g npm@latest
npm -v
```

### Common fixes

"node/npm not recognized” right after install:
* Close and reopen PowerShell (PATH reload).
* Or for this session:

_(PowerShell)_
```
$env:Path += ";C:\Program Files\nodejs"
```

Had an old Node installed?
* _Uninstall from Apps & Features, then reinstall LTS._