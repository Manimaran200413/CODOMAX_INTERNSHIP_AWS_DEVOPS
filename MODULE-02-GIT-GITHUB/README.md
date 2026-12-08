# Git & GitHub Task: Module 02

**Week 2: Version Control & Repository Management**
Codomax Internship Program

| | |
|---|---|
| **Intern** | Manimaran P G |
| **Department** | Computer Science and Engineering |
| **GitHub** | [Manimaran200413](https://github.com/Manimaran200413) |
| **Repository** | [git-task-module2](https://github.com/Manimaran200413/git-task-module2) |

## About

This repository was used to practise a complete Git and GitHub workflow for Module 02 of the Codomax internship: tracking changes, creating and merging branches, resolving merge conflicts, and working with pull requests.

## Tools Used

- Git
- GitHub
- VS Code (integrated terminal, Source Control view and merge editor)

## Branches

| Branch | Purpose |
|---|---|
| `main` | Default branch; receives all merged work |
| `left-branch1` | First practice branch |
| `left-branch-1.1` | Branch with a change that conflicted with `main` (PR #1) |
| `right-branch1` | Branch used to resolve a conflict locally (PR #2) |

## Workflow Followed

1. Created `left-branch1`, `left-branch-1.1` and `right-branch1` from the local repository.
2. Fixed a push error on a new branch with `git push --set-upstream origin <branch>`.
3. Made separate commits to `README.md` on `main` and on `left-branch-1.1`, so the branches diverged.
4. Opened **Pull Request #1** (`left-branch-1.1` into `main`). GitHub reported a conflict.
5. Resolved the conflict in the GitHub web editor, keeping both lines, then merged PR #1.
6. Ran `git pull` on `main` to sync the local copy.
7. On `right-branch1`, ran `git merge main`, which produced a second conflict in `README.md`.
8. Resolved it in the VS Code merge editor, then ran `git add`, `git commit` and `git push`.
9. Opened **Pull Request #2** (`right-branch1` into `main`) and merged it with no conflicts.
10. Pulled the final `main` locally. The branch has 8 commits.

## Pull Requests

| PR | From | Into | Result |
|---|---|---|---|
| [#1](https://github.com/Manimaran200413/git-task-module2/pull/1) | `left-branch-1.1` | `main` | Conflict resolved on GitHub, merged |
| [#2](https://github.com/Manimaran200413/git-task-module2/pull/2) | `right-branch1` | `main` | Conflict resolved locally, merged |

## Merge Conflicts

A conflict occurs when two branches change the same lines of the same file. Git marks the file like this:

```text
<<<<<<< HEAD (current change)
lines from the current branch
=======
lines from the incoming branch
>>>>>>> main (incoming change)
```

To resolve it, decide which lines to keep (current, incoming, or both), delete the three marker lines, then stage and commit the file.

| Conflict | Where resolved | Outcome |
|---|---|---|
| PR #1 (`left-branch-1.1` and `main`) | GitHub web editor | Both changes kept |
| `git merge main` on `right-branch1` | VS Code merge editor | Both changes kept |

## Key Commands

| Command | Purpose |
|---|---|
| `git checkout -b <branch>` | Create and switch to a new branch |
| `git checkout <branch>` | Switch to an existing branch |
| `git add .` | Stage all changes |
| `git commit -m "message"` | Commit staged changes |
| `git push` | Push commits to the remote branch |
| `git push --set-upstream origin <branch>` | Push a new branch and link it to the remote |
| `git pull` | Fetch and merge remote changes |
| `git merge <branch>` | Merge another branch into the current one |
| `git status` | Show modified and staged files |

## Challenges and Fixes

| Problem | Fix |
|---|---|
| `fatal: The current branch has no upstream branch` | `git push --set-upstream origin <branch>` |
| `'right-branch1' does not appear to be a git repository` | The remote name was missing; use `git push -u origin right-branch1` |
| PR blocked by conflicts | Resolve in the web editor, then merge |
| Local `main` behind after a GitHub merge | `git pull` |

## What I Learned

- Branches isolate work without affecting `main`.
- Merge conflicts are resolved by choosing which content to keep, then committing.
- Pull requests make merging visible and reviewable.
- Local and remote repositories must be kept in sync with `git pull` and `git push`.
- A new branch needs its upstream set the first time it is pushed.

## Author

**Manimaran P G**, [GitHub](https://github.com/Manimaran200413)
