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

## Exercise 3 – Pull Requests on GitHub

**Goal:** Push a branch to GitHub, open a Pull Request, get it reviewed by a colleague, and merge it.

**The setup:** Your trainer will share a GitHub repository URL at the start of this exercise.
Everyone works in the **same shared repo** — no forking needed.

### Step 1 — Connect your local clone to GitHub

If you cloned from a local file path earlier, you'll need to point your clone at the GitHub remote:

```bash
git remote set-url origin https://github.com/<org>/<repo>.git

# Verify it's correct
git remote -v
```

If you're cloning fresh from GitHub, just do:

```bash
git clone https://github.com/<org>/<repo>.git git-learning-lab
cd git-learning-lab
```

### Step 2 — Create a personal branch

Use your own name in the branch so it doesn't clash with anyone else's:

```bash
git checkout main
git pull origin main                      # make sure you're up to date first

git checkout -b feature/team-name-<yourname>
# e.g.  git checkout -b feature/team-name-sarah
```

### Step 3 — Make a change

Open `team-names.md` and add your own team name suggestion at the bottom.
Keep it to one line — this avoids any conflicts with teammates doing the same thing.

```bash
# Stage and commit
git add team-names.md
git commit -m "feat: add <yourname>'s team name suggestion"
```

### Step 4 — Push your branch to GitHub

```bash
git push origin feature/team-name-<yourname>
```

### Step 5 — Open a Pull Request

1. Go to the repo on GitHub
2. You'll see a yellow banner: **"Your branch had recent pushes — Compare & pull request"** — click it
3. Set the base branch to `main`
4. Write a short title and description (e.g. *"Add The Merge Mavericks as a team name"*)
5. Click **Create pull request**

### Step 6 — Review a colleague's PR

While you wait for someone to review yours, go and review someone else's:

1. Click the **Pull requests** tab in GitHub
2. Open a teammate's PR
3. Click **Files changed** to see what they edited
4. Leave a comment (try the line-by-line comment feature — hover over a line and click the **+**)
5. Click **Review changes → Approve**

### Step 7 — Merge your PR

Once you have an approval:

1. Click **Merge pull request → Confirm merge**
2. Delete the branch on GitHub when prompted (good hygiene!)

### Step 8 — Sync your local main

```bash
git checkout main
git pull origin main

# You should now see your commit in the log alongside your teammates'
git log --oneline
```

💡 **Notice:** If someone else merged before you, GitHub may show an **"Update branch"** button on your PR before you can merge. Click it — GitHub rebases your branch onto the latest main automatically. This is the everyday reality of working in a shared repo, and it's completely fine.

---

## Exercise 4 – Conflict Resolution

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

## Exercise 5 – Rebasing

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

## Exercise 6 – Finding Commits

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
git bisect good FIRST_COMMIT_HASH        # paste the hash shown below
# Git will check out commits for you — run:
#   grep -q "Carol Smith" attendees.md && git bisect good || git bisect bad
# Repeat until Git finds the culprit commit.
git bisect reset                         # clean up when done
```

---

## Exercise 7 – Stashing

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

## Exercise 8 – Amending & Resetting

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
