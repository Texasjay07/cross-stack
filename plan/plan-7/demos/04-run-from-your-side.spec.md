# Spec: A hands-on run, from the user's side

## Behaviors
- **Given** the user starts `/cross-execute` on a plan and does not change `Task merge approval`, **when** the Run Settings are shown, **then** `Task merge approval` reads `hands-on`.
- **Given** a run is starting, **when** it creates the plan branch, **then** it first fetches GitHub and branches from the up-to-date base branch, not a stale local copy.
- **Given** the Verification Layer is built, **when** the run opens the `<plan>.V` PR, **then** the chat names the PR by number and title, gives the command that runs the layer and the Coverage Map path, and asks the user to merge it and then send any message.
- **Given** a PR the run is waiting on, **when** the user sends any message, **then** the run checks that PR's state on GitHub before replying, without the user saying it was merged.
- **Given** that PR is merged, **when** the run sees it, **then** it says so in one line, updates the local branch the PR went into, deletes the PR's branch locally and on GitHub, and starts the next entry.
- **Given** that PR is still open, **when** the user sends a message, **then** the run answers the message, says it is still waiting for the merge, and starts nothing new.
- **Given** that PR was closed without merging, **when** the user sends a message, **then** the run pauses at that entry and asks whether to redo it differently, skip it, or stop the run.
- **Given** a Task's fixes succeeded within its fix attempts, **when** the Task's PR is opened, **then** the chat gives the attempt count and root cause in one line and the details are in the PR's Fixes section; the user was not interrupted.
- **Given** all fix attempts failed, **when** the ladder ends, **then** the run opens the Task's PR marked ❌, and the chat links it and asks the user, naming the failing Check, the root cause so far, and options.
- **Given** the plan PR is merged, **when** the user sends any message, **then** the run deletes the plan branch and every closed-but-unmerged run branch, locally and on GitHub, prunes stale remote refs, checks out and updates the base branch, and reports what it deleted.

## Rules
- The run never merges a Task PR or the `<plan>.V` PR itself in hands-on mode.
- "Merged" means GitHub says the PR is merged; this works for rebase merges, where git's own "is it merged" test says no.
- Only branches the run created are ever deleted. A branch the user made is never touched.
- An open PR's branch is never deleted.
- The run never watches GitHub between messages; it checks only when the user sends one.

## Examples
| Input | Expected output |
|-------|-----------------|
| User merges #41 (rebase), types "continue" | "✔ #41 7.V merged. Branch cross/plan-7-v deleted here and on GitHub. Starting 7.1 …" |
| User types "how big is that PR?" with #42 open | Answers the size; "Still open, so I'm waiting for your merge." |
| User closes #46 and says so | Run pauses at 7.5 and asks: redo, skip or stop |
| Plan PR merged; `my-experiment` exists locally | `cross/plan-7` and closed run branches gone; `my-experiment` kept; local `main` up to date |

## Not shown in the demo
- The exact git and gh commands; the slides show sample ones.
- Parallel Tasks waiting on two PRs at once.
- What happens if GitHub can't be reached when a message arrives.
- PR numbers, titles and counts are made up.
