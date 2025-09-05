# Clue Repo — Develop Branch Workflow (Git/GitHub, PowerShell)

> One‑page reference for a persistent `develop` branch + short‑lived feature branches. Assumes remote `origin` on GitHub and default mainline `main`.

---

## Prereqs
- Install Git + sign in to GitHub.
- Local repo path: `C:\Users\<you>\projects\clue` (adjust if needed).
- Remote should be your GitHub repo.

```powershell
cd "$env:USERPROFILE\projects\clue"
git status
git rev-parse --show-toplevel
git remote -v
```

If not a repo yet:
```powershell
git clone https://github.com/BaldarSilveraxe/clue.git
cd clue
```

---

## First‑time setup of `develop`
```powershell
git fetch origin
git switch main
git pull --ff-only

git switch -c develop
git push -u origin develop
```

> On GitHub: (optional) protect `main` and `develop` (require PRs, status checks).

---

## Daily loop (working on `develop`)
1) Sync and work
```powershell
cd "$env:USERPROFILE\projects\clue"

# ensure you're on develop
git switch develop

# get latest from remote
git fetch origin

# rebase or merge from main (pick one)
git rebase origin/main   # keeps history linear
# git merge origin/main  # simpler, allows merge commits

# do work
git add -A
git commit -m "WIP: ..."
git push
```

2) Open PR: **develop → main** on GitHub when you’re ready to release.

---

## Feature branches (recommended)
Create from `develop`, keep small, merge back quickly.
```powershell
# start
git switch develop
git pull --ff-only

git switch -c feature/konva-canvas

# work
git add -A
git commit -m "feat(canvas): add Konva board scaffold"
git push -u origin feature/konva-canvas

# open PR: feature → develop (GitHub)

# after merge
git switch develop
git pull --ff-only

git branch -d feature/konva-canvas
git push origin --delete feature/konva-canvas
```

---

## Cutting a release from `develop`
```powershell
# on GitHub: open PR develop → main, get reviews/CI green, merge

# tag the release (optional)
git switch main
git pull --ff-only

$tag = "v2025.09.05"   # example
git tag -a $tag -m "Release $tag"
git push origin $tag
```

---

## Keeping `develop` healthy
- Rebase/merge from `main` regularly.
- Keep feature branches short‑lived (hours/days, not weeks).
- Prefer small PRs with clear titles and conventional commits (e.g., `feat:`, `fix:`, `chore:`).

---

## Quick fixes & safety nets
```powershell
# see all branches
git branch -a

# rename current branch
git branch -m new-name

# undo last commit (keep changes staged)
git reset --soft HEAD~1

# discard local changes (careful!)
git reset --hard HEAD

# find where a change came from
git log --oneline --graph --decorate --all
```

---

## Troubleshooting
- **“not a git repository”** → `cd` into the repo or `git clone` it.
- **“fatal: not possible to fast-forward”** on `pull --ff-only` → `git fetch` then `git rebase origin/<branch>` (or use `git pull --rebase`).
- **Conflicts during rebase** → fix files, `git add <file>`, continue with `git rebase --continue`.

---

## Optional: Use `-C` to target by path
Run Git from anywhere but act on the repo path explicitly.
```powershell
git -C "$env:USERPROFILE\projects\clue" status
```

---

### Branch naming
- Long‑running: `develop`
- Features: `feature/<topic>`
- Fixes: `fix/<bug>`
- Chores: `chore/<task>`
- Releases (if used): `release/<date-or-version>`

*End of cheat sheet.*

