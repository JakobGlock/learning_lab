# 🎓 Trainer Notes

## Setup for participants

```bash
git clone <path-or-url-to-this-repo> git-learning-lab
cd git-learning-lab
git branch -a   # confirm all branches are visible
```

## Branch overview

| Branch | Exercise | Notes |
|--------|----------|-------|
| `main` | baseline | 4 commits, plain text files |
| `feature/activities` | Ex 2 – merge | adds afternoon activities to activities.md |
| `feature/menu-a` | Ex 4 – conflict (first) | changes dietary notes to nut allergy |
| `feature/menu-b` | Ex 4 – conflict (second) | changes dietary notes to vegan/veggie |
| `feature/rebase-me` | Ex 5 – rebase | forked from 2nd commit, 2 team-name commits |
| `bugfix/bisect-practice` | Ex 6 – bisect | Carol Smith removed in commit 3 of 6 |

## Bisect spoiler

The bad commit message is **"chore: tidy up attendees formatting"** — it accidentally removed Carol Smith.
The test command participants can run each step:
```bash
grep -q "Carol Smith" attendees.md && git bisect good || git bisect bad
```

## GitHub setup (do this before the session)

1. Create a new GitHub repo (public or private — private recommended for internal teams)

2. Unzip `git-learning-lab.zip` and clone from the bare repo inside it:
   ```bash
   unzip git-learning-lab.zip
   git clone git-learning-lab.git lab
   cd lab
   ```

3. At this point the exercise branches only exist as remote-tracking refs, not local branches.
   Check each one out to make them real local branches:
   ```bash
   git checkout feature/activities
   git checkout feature/menu-a
   git checkout feature/menu-b
   git checkout feature/rebase-me
   git checkout bugfix/bisect-practice
   git checkout main
   ```

4. Add your GitHub repo as a remote and push all branches:
   ```bash
   git remote add github git@github.com:<org>/<repo>.git
   git push --all github
   ```

5. Confirm all branches are on GitHub — check the **branches** dropdown on the repo page.
   You should see all 5 exercise branches alongside `main`.

6. Add all participants as **Collaborators** (Settings → Collaborators → Add people)

7. Set up branch protection on `main` (Settings → Branches → Add rule):
   - ✅ Require a pull request before merging
   - ✅ Require at least 1 approval
   - ✅ Dismiss stale reviews when new commits are pushed

8. Share the repo URL with participants at the start of Exercise 3

## Timing suggestion (90-min session)

| Time | Exercise |
|------|----------|
| 0–15 min | Ex 1 – Staging & Committing |
| 15–25 min | Ex 2 – Branching & Merging |
| 25–45 min | Ex 3 – Pull Requests on GitHub |
| 45–60 min | Ex 4 – Conflict Resolution |
| 60–75 min | Ex 5 – Rebasing |
| 75–85 min | Ex 6 – Finding Commits |
| 85–90 min | Ex 7 & 8 – Stash, Amend, Reset |
