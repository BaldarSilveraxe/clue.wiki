# Windows Setup Checklist

Quick reference for setting up a Windows machine to work on the Clue Board project.

---

## 1. Install Git
- Download: https://git-scm.com/download/win
- Recommended installer options:
  - **Editor**: VS Code (or your choice)
  - **PATH**: *Use Git from the command line and also from 3rd‑party software*
  - **HTTPS transport**: *Use the OpenSSL library*
  - **Line endings**: *Checkout Windows‑style, commit Unix‑style (recommended)*
  - **Terminal emulator**: Windows Console (or MinTTY if preferred)
  - **Credential helper**: Git Credential Manager
- Verify:
  ```bash
  git --version
  # expected: git version 2.51.0.windows.1 (or newer)
  ```

### First‑time Git Config
```bash
git config --global user.name "Your Name"
git config --global user.email "you@example.com"
git config --global init.defaultBranch main
git config --global core.autocrlf true
git config --global credential.helper manager
```

---

## 2. Install Node.js
- Download LTS 20.x: https://nodejs.org/en/download
- During setup, ensure **Add to PATH** is checked.
- Verify:
  ```bash
  node -v   # v20.x
  npm -v    # 10.x (bundled)
  ```

---

## 3. Clone the Repo
```bash
cd %USERPROFILE%/projects
mkdir clue && cd clue

# if not cloned yet
git clone https://github.com/BaldarSilveraxe/clue.git
cd clue
```

---

## 4. Install Dependencies
```bash
npm ci
```

---

## 5. Run Locally
- Start frontend:
  ```bash
  npm run dev
  ```
- Start Hocuspocus backend (if included):
  ```bash
  npm run server:dev
  ```

---

## 6. Day‑to‑Day Git Commands
```bash
# sync with origin
git pull --rebase

# check status
git status

# new branch
git checkout -b feature/my-change
```

---

## 7. Optional: SSH Setup
```bash
ssh-keygen -t ed25519 -C "you@example.com"
ssh-add ~/.ssh/id_ed25519
cat ~/.ssh/id_ed25519.pub  # copy into GitHub → Settings → SSH and GPG keys
```

---

✅ With this, you can pull, build, and run Clue Board locally on Windows.

