# Spec: Docs name the new skill and the view

## Behaviors
- **Given** `docs/skill-catalogue.md`, **when** a reader looks for `/weigh-options`, **then** a row reads: `` | [`weigh-options`](../skills/weigh-options/SKILL.md) | Weighs one decision: writes 3 options, scores them against the caller's rubric and picks one, recording why. | ``
- **Given** its `/cross-verification` row, **when** read, **then** it ends: `… so it passes only when the plan's final state is reached, and shows it in the Layer View.`
- **Given** `docs/picking-a-skill.md`'s `/cross-verification` row, **when** read, **then** its result column reads: `The Checks, a Coverage Map, a Seam Map and the Layer View (python3 skills/cross-verification/tools/serve-layer.py .). /cross-execute normally runs this for you`

## Rules
- No other line of either file changes.
- Rows follow the files' existing table style.

## Examples
| Input | Expected output |
|-------|-----------------|
| `git diff docs/skill-catalogue.md` | 1 row added, 1 row changed |
| `git diff docs/picking-a-skill.md` | 1 row changed |

## Not shown in the demo
n/a
