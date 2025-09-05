# Sanity check (run in PowerShell)
```
# 1) Go to your project (adjust path if needed)
cd "$env:USERPROFILE\projects\clue"

# 2) Is this a git repo? What’s the remote?
git status
git remote -v          # Should show origin -> https://github.com/BaldarSilveraxe/clue.git (or SSH)

# 3) Which branch am I on, and what’s tracking?
git branch -vv         # Shows current branch and its upstream (e.g., origin/main)

# 4) Get latest from GitHub (safe: doesn’t overwrite uncommitted work)
git pull --rebase

# 5) What changed locally?
git status
git diff               # See unstaged changes
```
