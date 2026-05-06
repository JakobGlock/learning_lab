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
| `feature/menu-a` | Ex 3 – conflict (first) | changes dietary notes to nut allergy |
| `feature/menu-b` | Ex 3 – conflict (second) | changes dietary notes to vegan/veggie |
| `feature/rebase-me` | Ex 4 – rebase | forked from 2nd commit, 2 team-name commits |
| `bugfix/bisect-practice` | Ex 5 – bisect | Carol Smith removed in commit 3 of 6 |

## Bisect spoiler

The bad commit message is **"chore: tidy up attendees formatting"** — it accidentally removed Carol Smith.
The test command participants can run each step:
```bash
grep -q "Carol Smith" attendees.md && git bisect good || git bisect bad
```

## GitHub setup (do this before the session)

1. Create a new GitHub repo (public or private — private recommended for internal teams)
2. Push this repo to it — make sure to push ALL branches, not just main:
   ```bash
   git remote add origin https://github.com/<org>/<repo>.git
   git push --all origin
   ```
   > ⚠️ `git push origin main` only pushes main. `--all` is required to get all the exercise branches up too. Confirm they're there by checking the **branches** dropdown on GitHub after pushing.
3. Add all participants as **Collaborators** (Settings → Collaborators → Add people)
4. Set up branch protection on `main` (Settings → Branches → Add rule):
   - ✅ Require a pull request before merging
   - ✅ Require at least 1 approval
   - ✅ Dismiss stale reviews when new commits are pushed
5. Share the repo URL with participants at the start of Exercise 3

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
