# Spec: Docs match the skills

## Behaviors
- **Given** plan 7's skills are in place, **when** a reader opens each of the 7 docs, **then** it describes the new flow as the demo's table lists.
- **Given** `docs/images/build.py` is run, **when** it finishes, **then** only `docs/images/task-life-cycle.svg` changes, and it shows the three rungs and the ❌ PR.

## Rules
- No doc says `type(scope)`, "merge commit", or that `Task merge approval` defaults to `hands-off`.
- The SVG uses `build.py`'s existing palette and shapes.

## Examples
| Input | Expected output |
|-------|-----------------|
| `grep -r "type(scope)" docs README.md` | no match |

## Not shown in the demo
- The exact wording of each doc.
