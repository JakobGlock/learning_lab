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

## Timing suggestion (90-min session)

| Time | Exercise |
|------|----------|
| 0–15 min | Ex 1 – Staging & Committing |
| 15–30 min | Ex 2 – Branching & Merging |
| 30–50 min | Ex 3 – Conflict Resolution |
| 50–65 min | Ex 4 – Rebasing |
| 65–80 min | Ex 5 – Finding Commits |
| 80–90 min | Ex 6 & 7 – Stash, Amend, Reset |
