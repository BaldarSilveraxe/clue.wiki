# Clue: Windows Setup Checklist (PowerShell)
## 0) Open PowerShell
Start → type PowerShell (or Windows Terminal → PowerShell tab).
## 1) Install prerequisites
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
```powershell
# Add deps
npm i yjs @hocuspocus/provider
```