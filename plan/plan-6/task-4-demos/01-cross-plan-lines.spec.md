# Spec: cross-plan/SKILL.md edits

## Behaviors
- **Given** `skills/cross-plan/SKILL.md`, **when** it is searched for `/grill-what` or `/grill-how` without `-with-docs`, **then** nothing is found.
- **Given** step 3.1, **when** a Gap has 2 or more real approaches and no codebase pattern, **then** step 0.5 asks whether to run `/cross-prototype` on it, and runs it only on a yes.
- **Given** step 3.1, **when** grill-how returns, **then** each `how` item ends with `(gap N)`, and 3.1 does not end while any Gap has no decision.
- **Given** the demo menu, new demo ideas or the Task breakdown, **when** options are drafted, **then** they go through `/best-options`.
- **Given** the research rule, **when** the user says yes to research, **then** `/cross-research` runs.

## Rules
- Only the lines shown in the deck change or are added.
- New step numbered `0.5`; no existing step number changes.
- New text never says "checklist", "to-do" or "hook".
- Step 1.2's menu wording and step 2 are unchanged.

## Examples
| Input | Expected output |
|-------|-----------------|
| Search `skills/cross-plan/SKILL.md` for `/grill-what` or `/grill-how` not followed by `-with-docs` | no matches |
| Plan 5's 5-Gap delta through 3.1 | every `how` item tagged; 3.1 ends only when gaps 1–5 each appear |

## Not shown in the demo
- Step 4's dependency scan (Task 6.5).
