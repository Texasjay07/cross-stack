# Spec: PR size, side by side

## Behaviors
- **Given** a plan run in hands-on mode, **when** the Verification Layer is built, **then** it ships in its own `<plan>.V` PR and no Task PR contains Verification Layer files.
- **Given** option A is picked, **when** a Task finishes, **then** exactly one PR is opened for that Task, holding only that Task's own work.
- **Given** option B is picked, **when** one item of a Task finishes, **then** a PR is opened for that item alone, and the Judge re-runs every Check that passed before (not only the item's) before the PR is opened.

## Rules
- Both options keep the rule that a Task is one real piece of work; neither splits Tasks.
- Both options use the `<plan>.V` PR, `<id>  <title>` titles, the PR template, and show-me visuals (plus plan 9's Layer Snapshot once it exists).
- In option B, item PR ids are the Task id plus a letter (`7.1a`, `7.1b`, …).

## Examples
| Input | Expected output |
|-------|-----------------|
| 3-Task plan, option A | 4 PRs (7.V, 7.1, 7.2, 7.3) + the plan PR; 3 Judge runs + final |
| 3-Task plan, ~4 items each, option B | 13 PRs + the plan PR; 12 Judge runs + final |
| Past PR #8 (Task 1.4): +3016, of which +3002 in `test/` | Under either option the Task PR is ~+14; the +3002 is in the 7.V PR |

## Not shown in the demo
- Data source: `gh pr list --state merged` on 2026-12-02, Task PRs of plans 1–3; "own lines" = additions outside `test/`. Plans 4–6 had no merged Task PRs yet.
- Line counts for plan 7's PRs are estimates from that history.
- Which option is picked: the user decides after this demo.
