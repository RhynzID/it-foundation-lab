# Git Revert Practice

- **Symptom:** A faulty change in `notes/git-practice.md` removed 7 lines and added 1 bad line (`bb54ea8`).
- **Root Cause:** Simulated faulty change committed directly to `main`.
- **Verification:** Ran `git revert --no-edit HEAD` (`3a661f0`), restoring the 7 lines while keeping commit history intact.

## Before Revert (`git log --oneline -n 5`)
```text
bb54ea8 (HEAD -> main) Simulate faulty change for revert  practice
176f6ce (origin/main) Resolve merge confllict inn gi-practice note
a7f8bd8 Update git practice note on main branch
2d84978 update git practice note on feature branch
bbc4308 add git practice note
```

## After Revert (`git log --oneline -n 5`)
```text
3a661f0 (HEAD -> main) Revert "Simulate faulty change for revert  practice"
bb54ea8 Simulate faulty change for revert  practice
176f6ce (origin/main) Resolve merge confllict inn gi-practice note
a7f8bd8 Update git practice note on main branch
2d84978 update git practice note on feature branch
```