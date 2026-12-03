# Spec: The Verification Layer block in a PR

## Behaviors
- **Given** the layer has just run before a PR is opened, **when** the PR block is produced, **then** it has, in this order: a one-line total, a snapshot image of the whole view, an "Open the full view →" link, and a folded list of every failing and erroring Check.
- **Given** the snapshot image, **when** it is produced, **then** it shows the whole view as the local page shows it (overview strip, then the area tree with every bad branch expanded down to its Check), without the filters, the detail panel or any prototype-only control.
- **Given** the folded list, **when** a row is collapsed, **then** it shows the state, the Check's name and where it sits (`area ▸ feature`, plus `shared ↔ <area>` when shared); **when** it is expanded, **then** it shows why in plain words, the requirement it proves quoted with its plan file and item, and the command to re-run just that Check.
- **Given** nothing fails or errors, **when** the block is produced, **then** the total reads `Nothing failing · <n> Checks · <n> not built yet · <n> uncovered`, and the folded list is left out.
- **Given** the reader clicks "Open the full view →", **when** the local page opens, **then** it shows the same run the snapshot shows.

## Rules
- The block is produced by `/cross-verification` (or its view tool) as files a PR can include: the image and the Markdown of the block. Plan 7 decides where in the PR they go.
- The total line uses the same counts as the view: each Check counted once, even when shared.
- The total line names the run's date, time and commit.
- `expected red` and `uncovered` are counted in the total but are not in the folded list; only `fail` and `error` are.
- The block holds only what the view shows (names, states, plain-words messages, requirement quotes, commands): never the contents of an Evidence file and never an absolute path from the user's machine (such as `/Users/…`), since the repository is public.
- The image is committed to the PR's branch under `.cross/layer-snapshots/<task-id>.png` and linked by its GitHub URL, so it renders in the PR.
- The image is readable at GitHub's PR width (about 900 px) without zooming: area names and Check names legible.

## Examples
| Input | Expected output |
|-------|-----------------|
| 26 Checks: 2 fail, 1 error, 2 expected red, 1 uncovered | total "2 failing · 1 erroring of 26 Checks · 2 not built yet · 1 uncovered · run 2026-12-02 14:10 on 022a6b1"; 3 folded rows |
| All 26 pass | total "Nothing failing · 26 Checks · 0 not built yet · 0 uncovered"; no folded list |
| The erroring Check is shared by cross-plan and cross-research | one folded row, labelled `cross-plan ▸ Plan View · shared ↔ cross-research` |

## Not shown in the demo
- The rest of the PR description and where the block sits: plan 7's PR template.
- Whether a PR is opened at all when Checks fail: the Execution Agent's Run Settings (plan 7).
- How the "Open the full view" link reaches the local page from a PR viewed on GitHub (the demo links to the prototype file).
- The snapshot here is a screenshot of demo 01; the real one is made from the real run.
