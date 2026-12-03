# Spec: What cleanup does with each branch

## Behaviors
- **Given** a branch during cleanup, **when** its name does not start with <code>cross/plan-</code>, **then** it is never touched.
- **Given** a branch during cleanup, **when** a run made it and its PR is open, **then** it is kept.
- **Given** a branch during cleanup, **when** a run made it without a PR and its work has landed, **then** it is deleted locally, as today.
- **Given** a branch during cleanup, **when** its PR is merged or closed but its local tip is not the PR's last commit on GitHub, **then** it is kept and the run names it to the user.
- **Given** a branch during cleanup, **when** its PR is merged, or closed and the run is ending, and its tip matches GitHub, **then** it is deleted locally and on GitHub and listed in the run's report.
- **Given** a branch during cleanup, **when** its PR is closed, its tip matches GitHub, and the run is not ending, **then** it is kept until the run ends.

## Rules
- Cleanup runs when a merge is noticed, at the end of a run, and at the start of a run (for leftovers of earlier runs).
- "Merged" or "closed" is read from GitHub, never from git's `--merged` (ADR 0015).
- Deleting means `git branch -D` locally and `git push origin --delete` on GitHub, with the run branch's worktree removed first; dead remote refs are pruned with `git fetch --prune`.
- No force push; no change to the base branch.
- The report lists every branch deleted, where, and every branch kept on purpose.

## Examples
| Input | Expected output |
|-------|-----------------|
| Today's `cross/plan-3` (PR #17 merged), next run starts | Deleted on GitHub; `origin/cross/plan-3` gone |
| `cross/plan-7-task-3` with 1 unpushed commit, PR merged | Kept; "cross/plan-7-task-3 has 1 commit not on GitHub, kept" |
| `my-experiment` | Never touched |

## Not shown in the demo
- If GitHub can't be reached, cleanup does nothing and says so (Task 7.5's rule).
