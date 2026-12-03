# Spec: PR wiring

## Behaviors
- **Given** `/cross-execute` is about to open a Task's PR, **when** its PR step runs, **then** it runs `snapshot.py`, commits the PNG as `.cross/layer-snapshots/<task-id>.png` on the Task's branch, replaces `{{SNAPSHOT_URL}}` with the file's GitHub raw URL, and puts the Markdown into the PR template's slot.
- **Given** the PR is opened, **when** it is viewed on GitHub, **then** the image renders.
- **Given** no PNG was made, **when** the PR is opened, **then** the Markdown with its note is in the PR, and no image commit is made.

## Rules
- The image commit is part of the Task's own PR.
- The URL is `https://github.com/<owner>/<repo>/blob/<branch>/.cross/layer-snapshots/<task-id>.png?raw=true`, owner and repo from `origin`.
- Only the PR step of `/cross-execute` and the template's slot change.

## Examples
| Input | Expected output |
|-------|-----------------|
| Task 9.2 PR on branch `cross/plan-9/task-2`, origin `rosscarmen71/cross-stack` | image URL `https://github.com/rosscarmen71/cross-stack/blob/cross/plan-9/task-2/.cross/layer-snapshots/9.2.png?raw=true` |

## Not shown in the demo
- The rest of plan 7's PR template and when verification runs.
