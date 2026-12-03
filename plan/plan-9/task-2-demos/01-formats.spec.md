# Spec: The Layer View's two inputs

## Behaviors
- **Given** a Run Record and Coverage Maps, **when** the view opens, **then** every Check in the Run Record appears in the tree under the `area ▸ feature` its Coverage Map row names, with its requirement quoted from the same row.
- **Given** a Check in the Run Record with no Coverage Map row, **when** the view opens, **then** it appears under an Area named `Unmapped`, so no Check is hidden.
- **Given** a Coverage Map row with no Check, **when** the view opens, **then** it appears as ⬚ uncovered with the reason from its `status` cell.
- **Given** a Coverage Map that does not match the shape, **when** the view opens, **then** a banner names the file and the first line that does not match, and its rows are not shown.
- **Given** a file's hash differs from the Run Record's `files`, or a file was added or removed, **when** the view opens, **then** the stale banner shows and every state fades.

## Rules
- Run Record v1 fields: `version`, `started`, `finished`, `commit`, `files`, `coverage_maps`, `checks[]` with `id`, `name`, `ran`, `passed`, `message`, `evidence`, `command`.
- Coverage Map table columns, exactly: `area ▸ feature | requirement | source | check | run command | evidence | status`.
- The view reads nothing from the layer except these two formats and the plan and Sub-plan `status` fields.

## Examples
| Input | Expected output |
|-------|-----------------|
| The Run Record entry and map row on slide 2; Task 5.1 `done` | ✗ fail row, message and quote as shown |
| Same, Task 5.1 `draft` | ○ expected red |
| `ran: false` | ◆ error |
| A shell-script runner writes a Run Record for a 3-Check fixture project | the view shows 3 Checks correctly |
| `plan-3-coverage.md` line 42 has 5 columns | banner naming that file and line |

## Not shown in the demo
- The rendered page itself: demos 01 and 02.
