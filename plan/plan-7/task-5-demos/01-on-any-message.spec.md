# Spec: What happens on any message

## Behaviors
- **Given** the run waits on a PR, **when** the user sends any message and GitHub can't be reached, **then** the run says it can't check and why, changes nothing, and keeps waiting.
- **Given** the run waits on a PR, **when** the user sends any message and GitHub says the PR is merged (rebase included), **then** the run updates the branch the PR went into, says so in one line, and starts the next entry.
- **Given** the run waits on a PR, **when** the user sends any message and the PR is still open, **then** the run answers the message, says it is still waiting, and starts nothing.
- **Given** the run waits on a PR, **when** the user sends any message and the PR was closed without merging, **then** the run pauses that entry and asks whether to redo it differently, skip it, or stop the run.

## Rules
- `Task merge approval` defaults to `hands-on`; without the user changing it, every Task gets a PR.
- In hands-on mode the run never merges a Task, ❌, `.V` or `.C` PR; the "asks the run to merge it" path is gone.
- The playbooks say the user merges by rebase; "merge commit, never a squash" is gone.
- The run checks GitHub only when a message arrives: no polling, no `/loop`, no watcher.
- The check runs before the reply, for every PR the run is waiting on.

## Examples
| Input | Expected output |
|-------|-----------------|
| "continue" after rebase-merging #41 | "✔ #41 7.V merged. … Starting 7.1 …" |
| "how big is that PR?" while #42 is open | Answer, plus "still waiting for your merge" |
| Message with `gh` logged out | "I can't check GitHub: <error>. Nothing changed." |

## Not shown in the demo
- Deleting the merged PR's branch (Task 7.6).
- Two PRs waiting at once: each is checked; each outcome applies to its own entry.
