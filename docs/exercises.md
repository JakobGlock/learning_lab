# 📚 Exercise Guide

---

## Exercise 1 – Staging & Committing

**Goal:** Understand the working tree → staging area → repository flow.

**Your task:** Add your name to `attendees.md`.

```bash
# 1. Open attendees.md in your text editor and add your name
#    (keep the alphabetical order!)

# 2. See what changed
git status
git diff attendees.md

# 3. Stage the file
git add attendees.md

# 4. See what's staged vs what isn't
git diff --staged

# 5. Commit it
git commit -m "feat: add <your name> to attendees"

# 6. Check the log
git log --oneline
```

💡 **Bonus:** Make a second change (e.g. move yourself to "Maybe") but DON'T stage it.
Run `git status` and notice the difference between staged and unstaged.

---

## Exercise 2 – Branching & Merging

**Goal:** Create a branch, make changes, merge back with a merge commit.

**Your task:** Add some afternoon activities on a new branch, then merge to main.

```bash
# 1. Create and switch to a new branch
git checkout -b feature/activities

# 2. Edit activities.md — fill in the "Afternoon" section, e.g.:
#      - Team quiz (2:00)
#      - Go-kart racing (3:30)

# 3. Stage and commit
git add activities.md
git commit -m "feat: add afternoon activities to schedule"

# 4. Switch back to main and merge
git checkout main
git merge feature/activities --no-ff -m "merge: add afternoon activities"

# 5. View the history graph
git log --oneline --graph --all
```

---

## Exercise 3 – Conflict Resolution

**Goal:** Experience and resolve a merge conflict.

**The setup:** The repo already has two branches (`feature/menu-a` and `feature/menu-b`)
that both edited the same line in `menu.md`. You'll merge them both into main.

```bash
# 1. Merge the first branch (this will work fine)
git checkout main
git merge feature/menu-a

# 2. Merge the second branch (CONFLICT!)
git merge feature/menu-b

# 3. Git will tell you there's a conflict. Open menu.md and look for:
#
#   <<<<<<< HEAD
#   ... your current version ...
#   =======
#   ... the incoming version ...
#   >>>>>>> feature/menu-b
#
# 4. Edit the file to keep what you want (delete the conflict markers)

# 5. Stage the resolved file and finish the merge
git add menu.md
git commit -m "fix: resolve menu conflict, keep both options"
```

💡 **Tip:** Your IDE likely has a visual merge tool — try it!

---

## Exercise 4 – Rebasing

**Goal:** Replay commits from a feature branch onto the latest main.

**The setup:** `feature/rebase-me` branched off an *old* commit on main.
Since then, main has moved on. You'll rebase so your work sits on top of the latest.

```bash
# 1. See how the history looks (notice the fork)
git log --oneline --graph --all

# 2. Switch to the branch and rebase
git checkout feature/rebase-me
git rebase main

# 3. If there's a conflict, resolve it, then:
git add <file>
git rebase --continue
# (or abort with: git rebase --abort)

# 4. Fast-forward merge into main
git checkout main
git merge feature/rebase-me

# 5. Check the now-linear history
git log --oneline --graph
```

---

## Exercise 5 – Finding Commits

**Goal:** Use log, blame, and bisect to investigate history.

```bash
# --- git log tricks ---
git log --oneline --graph --all          # visual overview
git log --author="Learning Lab"          # filter by author
git log --since="1 hour ago"             # filter by time
git log --grep="menu"                    # search commit messages
git log -S "Dave"                        # find when "Dave" was added/removed

# --- git blame ---
git blame attendees.md                   # see who last changed each line

# --- git bisect ---
# Branch `bugfix/bisect-practice` has a bad commit (someone was
# accidentally removed from attendees.md). Find which commit did it!

git checkout bugfix/bisect-practice
git bisect start
git bisect bad                           # current state is broken
git bisect good 7d8440e  # first commit on this branch        # paste the hash shown below
# Git will check out commits for you — run:
#   grep -q "Carol Smith" attendees.md && git bisect good || git bisect bad
# Repeat until Git finds the culprit commit.
git bisect reset                         # clean up when done
```

---

## Exercise 6 – Stashing

**Goal:** Shelve half-finished work, switch context, then restore it.

```bash
# 1. Start editing team-names.md — add a few team name ideas (don't commit)

# 2. Oh no — you need to urgently switch to another branch!
#    Stash your changes:
git stash push -m "wip: new team name ideas"

# 3. Your working tree is clean now. Switch branches, do something, come back.
git stash list                           # see your stash
git stash pop                            # restore your changes
```

---

## Exercise 7 – Amending & Resetting

**Goal:** Fix mistakes before and after committing.

```bash
# --- Fix a typo in your last commit message ---
git commit --amend -m "the correct message"

# --- Add a forgotten change to the last commit ---
git add forgotten-change.md
git commit --amend --no-edit

# --- Unstage a file you didn't mean to stage ---
git restore --staged menu.md

# --- Undo the last commit but keep your changes (unstaged) ---
git reset HEAD~1

# --- Undo the last commit and keep changes STAGED ---
git reset --soft HEAD~1

# ⚠️  Nuclear option – discard ALL uncommitted changes ---
git restore .
```
