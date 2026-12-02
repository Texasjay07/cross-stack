# Spec: Template test, behavior tree (pull request bot)

## Behaviors
- **Given** no open pull request, **when** the bot ticks, **then** the loop stops.
- **Given** an open pull request, **when** lint and tests both pass, **then** the bot merges it.
- **Given** an open pull request, **when** lint passes but tests fail, **then** the bot requests changes.
- **Given** an open pull request, **when** lint fails but tests pass, **then** the bot requests changes.
- **Given** an open pull request, **when** lint and tests both fail, **then** the bot requests changes.

## Rules
- The file is a copy of `skills/cross-plan/templates/decision-tree-demo.html` where only the `<script type="application/json" id="tree-data">` block differs.
- The tree uses every behavior-tree node type: repeat, sequence, fallback, parallel, condition, action.
- A sequence stops at its first failing child. A fallback stops at its first succeeding child. A parallel node ticks **all** of its children and succeeds only if all succeed. A repeat ticks its child again until it fails.
- Each ticked node shows ✓ (success) or ✗ (failure) for the current walk.
- The counter reads `5 root-to-leaf paths · 5 behaviors · 1 behavior per path ✓`, computed from the tree itself. For a behavior tree, a "path" is one distinct set of condition results that the walk can reach.
- Opened in a 1280px-wide window, node text is at least 11px. If the tree doesn't fit at that size, only the tree area scrolls sideways.
- No page errors. No external requests.

## Examples
| Input | Expected output |
|-------|-----------------|
| Walk: open PR yes, lint yes, tests no | Parallel ✗, inner sequence ✗, fallback ✓; outcome "Request changes, then ↺ repeat with the next tick."; path 3 highlighted |
| Walk: open PR no | Outcome "Loop stops: no open pull requests."; path 1 highlighted |
| Remove one behavior from the data block | Counter turns red: `✗ 1 path(s) without a behavior …` |

## Not shown in the demo
- The data is a made-up test tree, not a real feature.
- Actions always succeed in the walk; only conditions are asked. A tree whose actions can fail models that with a condition after the action.
