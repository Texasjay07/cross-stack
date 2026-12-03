# Spec: The Verification Layer PR

## Behaviors
- **Given** a run starts, **when** it creates the Plan Branch, **then** it first runs `git fetch` and starts the Plan Branch from the base branch as it is on GitHub, and pushes it.
- **Given** the Plan Branch exists, **when** the Verification Handler builds the layer, **then** it commits on `cross/plan-<id>-v`, started from the Plan Branch, and the run opens PR `<id>.V  Verification Layer for plan <id>` into the Plan Branch with the 7.3 template.
- **Given** the `.V` PR is open, **when** anything else would start, **then** nothing starts: no Task branch is created until the user merges `.V`.
- **Given** the user merged `.V`, **when** the run sees it, **then** it updates the local Plan Branch, writes `verification-layer-paths.txt` and the Baseline from the merged Plan Branch, and starts the first entries.
- **Given** `Task merge approval` is `hands-off`, **when** the layer is built, **then** the `.V` PR is still opened and waited on.

## Rules
- The `.V` PR holds only Verification Layer files (and rescoped guards, listed in its body).
- The user's own branch is never changed.

## Examples
| Input | Expected output |
|-------|-----------------|
| Local `main` 3 commits behind GitHub | Plan Branch starts at GitHub's `main` |
| Hands-off run of plan 7 | PR `7.V` opened; run waits for the merge |

## Not shown in the demo
- How the run learns of the merge (Task 7.5) and cleans up `cross/plan-<id>-v` (Task 7.6).
