# Spec: Branch cleanup

## Behaviors
- **Given** a branch a run made whose PR GitHub reports as merged (including a rebase merge), **when** the user sends the first message after that merge, **then** the run deletes the branch locally and on GitHub.
- **Given** a branch a run made whose PR was closed without merging, **when** the run ends, **then** the run deletes it locally and on GitHub.
- **Given** a branch a run made with no PR (hands-off work), **when** its work has landed in the branch it was going into, **then** the run deletes it locally.
- **Given** a branch a run made whose PR is still open, **when** any cleanup happens, **then** the branch is kept.
- **Given** a branch a run made that holds commits not on GitHub, **when** cleanup would delete it, **then** it is kept and the run tells the user which branch and why.
- **Given** a remote-tracking ref whose branch no longer exists on GitHub, **when** the run checks GitHub, **then** the ref is pruned.
- **Given** a branch the user made, **when** any cleanup happens, **then** it is never touched.
- **Given** branches left by earlier runs (for example `cross/plan-3`, whose PR #17 is merged), **when** the next run starts, **then** the same rules are applied to them.
- **Given** a cleanup deleted anything, **when** it finishes, **then** the chat lists each branch deleted, where (here, GitHub or both), and every branch kept on purpose.

## Rules
- A branch counts as "made by a run" only if its name follows the run's branch naming (`cross/plan-<id>…`).
- "Merged" is decided by asking GitHub about the branch's PR, never by git's `--merged` test, which fails after rebase merges.
- Deletion never uses force on a branch with commits not on GitHub.
- After every run: `git branch -a` lists only the base branch, the user's own branches, and branches with an open PR; GitHub lists the same.

## Examples
| Input | Expected output |
|-------|-----------------|
| Today's repo: `origin/cross/plan-3` (PR #17 merged), `origin/cross/plan-5` (gone on GitHub) | Next run start: `cross/plan-3` deleted on GitHub, both refs gone |
| `cross/plan-7-task-2`, PR #43 merged by rebase; user types "continue" | Deleted here and on GitHub; chat says so |
| `cross/plan-7-task-5`, PR #46 closed | Deleted at the end of the run |
| `my-experiment` (user's) | Kept, always |
| `cross/plan-7-task-3` with 1 commit never pushed | Kept; chat names it |

## Not shown in the demo
- The git and gh commands used.
- Worktrees: a run's worktree is removed together with its branch (as today).
- Branch names, PR numbers and the user's branch are examples, except today's state on slide 1, which is real (2026-12-02).
