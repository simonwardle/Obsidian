This guide gives you a repeatable, safe workflow for creating branches, merging back to main, and avoiding problems with tracked bytecode files. Use it as a checklist every time.

---

## 0) One-time housekeeping (ignore bytecode)

Add ignores for Python bytecode and stop tracking any that slipped into the repo.

1. Ensure .gitignore contains:

```gitignore
# Python bytecode
__pycache__/
*.py[cod]
```

2. Untrack only tracked bytecode and **pycache** paths (safe on any branch):

```bash
# Remove tracked pycache paths from the index
git ls-files -z | xargs -0 -n1 | grep -E '__pycache__/|\.pyc$' | xargs -r git rm --cached -r

# Commit the ignore update
git add .gitignore
git commit -m "Ignore Python bytecode and stop tracking __pycache__/*.pyc"
```

3. Push the change:

```bash
git push origin $(git branch --show-current)
```

Notes

- The `git ls-files` pipeline only targets files Git already tracks—no accidental deletes.
- If many artifacts got committed historically, a more aggressive reindex works too:

```bash
    git rm -r --cached .
    git add .
    git commit -m "Normalize index after adding .gitignore rules"
    git push origin $(git branch --show-current)
    ```


---

## 1) Verify you’re safe to start a new branch

Run this before creating any new branch:

```bash
# See current branch
git branch --show-current

# Make sure the working tree is clean
git status
# If not clean: commit or stash
#   Commit: git add -A && git commit -m "WIP"
#   OR stash: git stash push -u -m "temp: before new branch"

# Ensure latest main
git fetch origin
git switch main
git pull --ff-only
```

If you see errors like “You are in the middle of a rebase”

```bash
git rebase --abort   # if you started a rebase unintentionally
# or
git merge --abort    # if you started a merge unintentionally
```

---

## 2) Create and work on a feature branch

```bash
# Create and switch to a new branch from main
git switch -c feature/my-change

# Work as normal, commit early & often
git add -A && git commit -m "Describe the change"

# Push branch to GitHub (sets upstream, so future 'git push' works)
git push -u origin feature/my-change
```

During development

- Keep tests green (`venv/bin/python manage.py test -v 2`)
- Rebase occasionally to keep up with main if you push changes to main elsewhere

---

## 3) Merge feature branch back to main (clean history)

Recommended: fast-forward merge after a rebase.

```bash
# Ensure main is up to date
git fetch origin
git switch main
git pull --ff-only

# Rebase your feature onto latest main
git switch feature/my-change
git rebase main
# If conflicts: fix files, then
#   git add <fixed-files>
#   git rebase --continue
# Abort rebase if needed: git rebase --abort

# Fast-forward merge into main
git switch main
git merge --ff-only feature/my-change

# Push main to GitHub
git push origin main

# Optional: delete the branch
git branch -d feature/my-change
# And on GitHub
git push origin --delete feature/my-change
```

If you see “Not possible to fast-forward”

- Your branch diverged. Rebase the feature branch onto main (as above), then retry the `git merge --ff-only`.

---

## 4) Common blockers and fixes

Unstaged changes block rebase/switch/merge

```bash
git status
# If changes are disposable (e.g., pycache):
git stash push -u -m "temp: unblock rebase"
# After finishing:
git stash drop  # or 'git stash pop' if you need them back
```

Tracked **pycache** / *.pyc keep blocking branch switches

- Make sure you’ve completed the one-time housekeeping (#0 above).
- If it still happens, run on your current branch:

  ```bash
   git ls-files -z | xargs -0 -n1 | grep -E '__pycache__/|\.pyc$' | xargs -r git rm --cached -r
   git commit -m "Stop tracking bytecode"
   git push
   ```
   

“fatal: pathspec did not match any files” on git rm

- Means Git wasn’t tracking those paths—harmless. Use the `git ls-files` pipeline (above) instead of `find | xargs git rm`.

“cannot rebase: You have unstaged changes”

```bash
git status
git stash push -u -m "temp: before rebase"
# proceed with rebase, then drop stash when done
```

---

## 5) Sanity checks

See your graph:

```bash
git log --oneline --graph --decorate --all | head -n 30
```

Check the last commit:

```bash
git show --name-status
```

Confirm remotes:

```bash
git remote -v
```

---

## 6) Optional: Tag important changes (e.g., migrations)

```bash
git tag -a v0.6.0 -m "Undo rehoming/reservation feature"
git push origin v0.6.0
```

---

## 7) Quick merge summary (copy/paste)

```bash
# From your feature branch
venv/bin/python manage.py test -v 2

git fetch origin
git switch main
git pull --ff-only

git switch feature/my-change
git rebase main

git switch main
git merge --ff-only feature/my-change

git push origin main
```

This process keeps your history clean, avoids merge commits, and prevents pycache from blocking branch operations.