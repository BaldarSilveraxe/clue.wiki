# Clue Repo — Develop Branch Workflow (Git/GitHub, PowerShell)

> Beginner‑friendly guide for keeping a stable `main` branch and a working `develop` branch. Written step‑by‑step so you don’t need to guess paths or names.

---

## Prereqs

* Install Git and sign in to GitHub.
* Choose a folder on your computer to hold your projects. Example: `C:\Users\\<you>\\projects`.

---

## Cloning the repo (first time)

Go into your projects folder, then run clone:

```powershell
cd "$env:USERPROFILE\projects"

# This makes a new folder called 'clue' automatically
git clone https://github.com/BaldarSilveraxe/clue.git
cd clue
```

👉 If you want a different folder name:

```powershell
git clone https://github.com/BaldarSilveraxe/clue.git clue-dev
cd clue-dev
```

Now you only have one GitHub repo, but you can have multiple local folders if you want (e.g., `clue`, `clue-dev`).

---

## First‑time setup of `develop`

```powershell
# make sure your local repo is up to date
git fetch origin
git switch main
git pull --ff-only

# create and push a new branch called develop
git switch -c develop
git push -u origin develop
```

Now you have two main branches:

* `main` → stable code
* `develop` → where you do day‑to‑day work

---

## Daily workflow on `develop`

```powershell
cd "$env:USERPROFILE\projects\clue"

git switch develop       # make sure you’re on develop
git fetch origin         # get latest changes

git rebase origin/main   # update develop with main (or use merge)

# make changes
git add -A
git commit -m "WIP: your message here"
git push
```

When you’re ready, open a Pull Request on GitHub: **develop → main**.

---

## Feature branches (for specific tasks)

```powershell
# start from develop
git switch develop
git pull --ff-only

# make a branch for your task
git switch -c feature/konva-canvas

# do your work
git add -A
git commit -m "feat(canvas): add Konva board scaffold"
git push -u origin feature/konva-canvas

# open PR: feature → develop

# after merge back on GitHub
git switch develop
git pull --ff-only
git branch -d feature/konva-canvas
git push origin --delete feature/konva-canvas
```

---

## Cutting a release (merge develop → main)

On GitHub: open a Pull Request **develop → main**. After merge:

```powershell
git switch main
git pull --ff-only

# optional: tag a release
git tag -a v2025.09.05 -m "Release v2025.09.05"
git push origin v2025.09.05
```

---

## Good habits for beginners

* Keep `develop` up to date with `main`.
* Use small feature branches instead of doing everything in one.
* Always check your current folder (`pwd` or `Get-Location`) before running Git commands.
* Use `git status` often—it tells you exactly where you are and what’s staged.

---

## Quick reference commands

```powershell
# show all branches
git branch -a

# switch branches
git switch <branch>

# see current repo info
git remote -v
git rev-parse --show-toplevel

# undo last commit but keep files
git reset --soft HEAD~1

# throw away all local changes (danger!)
git reset --hard HEAD
```

---

## Troubleshooting

* **“not a git repository”** → You’re not inside a cloned repo folder. `cd` into it.
* **“destination path already exists”** → The folder is already there. Delete/rename it, or choose a new name when cloning.
* **Merge/rebase conflicts** → Fix files manually, `git add <file>`, then continue (`git rebase --continue`).

---

### Branch naming

* Main line: `main`
* Long‑running dev: `develop`
* Features: `feature/<topic>`
* Fixes: `fix/<bug>`
* Chores: `chore/<task>`
* Releases: `release/<date-or-version>`

*End of beginner‑friendly cheat sheet.*
