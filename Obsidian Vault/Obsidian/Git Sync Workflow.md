# Git Sync Workflow for Obsidian Vault

## Why Conflicts Happen

Obsidian writes frequently to files in `.obsidian/` (especially `workspace.json` and `workspace-mobile.json`) every time you open or close panes. If two machines both modify these without syncing first, you get conflicts.

**Rules to avoid this:**
1. **Always pull before you start working**
2. **Always push when you finish**

---

## Daily Workflow

### When You Sit Down to Work

```bash
cd ~/Documents/Obsidian
git pull
```

If there are changes, Obsidian will detect them automatically. You're good to go.

### When You're Done (or Taking a Break)

```bash
cd ~/Documents/Obsidian
git add .
git commit -m "Notes update - $(date '+%Y-%m-%d')"
git push
```

That's it. If you make this a habit, you'll rarely see conflicts.

---

## Adding New Files (Like Today)

You've just added two folders and an image. To commit them:

```bash
cd ~/Documents/Obsidian
git add .
git commit -m "Add MarkDown and Only Office folders, new image"
git push
```

---

## If You Get a Conflict

This happens when both machines have made commits since the last sync.

### Step 1 — Try a rebase pull first

```bash
git pull --rebase
```

If it succeeds with no conflicts, just `git push` and you're done.

### Step 2 — If there are conflicts, check what's conflicting

```bash
git status
```

Look for files listed as `both modified`.

### Step 3 — For `.obsidian/` conflicts, just take one version

Workspace and settings files don't need merging — just pick one:

```bash
# Keep the incoming (remote) version:
git checkout --theirs "Obsidian Vault/.obsidian/workspace.json"

# OR keep your local version:
git checkout --ours "Obsidian Vault/.obsidian/workspace.json"
```

Then mark it resolved:

```bash
git add "Obsidian Vault/.obsidian/workspace.json"
```

### Step 4 — For actual note conflicts

Open the file — git inserts conflict markers like this:

```
<<<<<<< HEAD
Your local version of the text
=======
The incoming version of the text
>>>>>>> origin/main
```

Edit the file to remove the markers and keep what you want, then:

```bash
git add "Obsidian Vault/path/to/note.md"
```

### Step 5 — Finish the rebase

```bash
git rebase --continue
git push
```

---

## Reduce Conflicts with a Good `.gitignore`

The biggest source of conflicts is `.obsidian/workspace.json`. You can ignore it:

Create or edit `~/Documents/Obsidian/.gitignore`:

```
# Obsidian workspace state (changes on every open — causes conflicts)
Obsidian Vault/.obsidian/workspace.json
Obsidian Vault/.obsidian/workspace-mobile.json

# Trash
Obsidian Vault/.trash/

# OS junk
.DS_Store
Thumbs.db
```

Then commit the `.gitignore`:

```bash
git add .gitignore
git commit -m "Add .gitignore to reduce workspace conflicts"
git push
```

> **Note:** If `workspace.json` is already tracked, you need to untrack it first:
> ```bash
> git rm --cached "Obsidian Vault/.obsidian/workspace.json"
> ```

---

## Quick Reference Card

| Situation | Command |
|---|---|
| Start of session | `git pull` |
| End of session | `git add . && git commit -m "message" && git push` |
| Conflict on pull | `git pull --rebase` |
| Abandon a bad merge | `git rebase --abort` |
| Check what's changed | `git status` |
| See recent commits | `git log --oneline -10` |

---

## On Each Machine — One-Time Setup

Make sure git knows who you are (run once per machine):

```bash
git config --global user.name "Simon"
git config --global user.email "your@email.com"
```

Set the default pull strategy to rebase (avoids noisy merge commits):

```bash
git config --global pull.rebase true
```
