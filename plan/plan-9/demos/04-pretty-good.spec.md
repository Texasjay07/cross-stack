# Spec: A "pretty good" Verification Layer

## Behaviors
- **Given** a Check of a module's behavior, **when** a file inside that module is renamed or moved without changing what the module does at its seam, **then** the Check's state does not change.
- **Given** a Check of a module's behavior, **when** what the module returns at its seam changes so a requirement is no longer met, **then** the Check turns red.
- **Given** a Check fails, **when** its result is shown in the view or the PR, **then** the message names in plain words what was expected and what was found (with the number or item where there is one), with no traceback.
- **Given** a `final verification` item has no Check, **when** the view is shown, **then** the item appears as ⚠ uncovered with the reason recorded in the Coverage Map.
- **Given** a Check is skipped, crashes, times out or is left out of the run, **when** the view is shown, **then** it is 🟠 error, never 🟢 pass.
- **Given** one Task's command from the Coverage Map, **when** it runs alone in a fresh checkout, **then** every Check in it gives the same state as in a whole-layer run.

## Rules
- Checks reach a module only through its seam: its public entry, such as running the skill, calling its tool or CLI, or reading the files it is meant to produce. A Check reads an internal file of a module only when the requirement itself is about that file (for example a guard that a file stays unchanged), and says so in the Coverage Map.
- Which parts of the codebase are modules and where their seams are follows `principle-deep-modules` (plan 6) and the design work of plan 8.
- A Check's failure message is written for a person: one or two sentences, the expected and the found.
- A Check never skips itself silently; a missing tool or input is an error with a message naming what is missing.
- A Check never depends on a file another Check writes; shared fixtures and helpers are made before any Check runs or by the Check itself.

## Examples
| Input | Expected output |
|-------|-----------------|
| `scope-narrow.md` renamed to `narrow.md`; reports unchanged | the TL;DR Check stays 🟢 |
| Reports stop starting with a TL;DR | the TL;DR Check turns 🔴 "Example 1's report does not start with a TL;DR; it starts with '## Part 1'." |
| `assertLessEqual(1140, 900)` fails | view shows "The broad-scope report for example 2 is 1,140 words; the limit is 900." |
| Plan 4 item has no Check | ⚠ uncovered, "plan 4 not verified yet" |
| Chrome missing | visual Checks 🟠 "The Check could not run: Google Chrome was not found (set CHROME_PATH)." |
| `python3 -m unittest test.plan_5.test_task_2_conjure` alone in a fresh clone | same states as in the whole run; no `FileNotFoundError` |

## Not shown in the demo
- How `/cross-verification` decides which seams to test and how it weighs options while building the layer (pstack-style decisions; a `how` matter for step 3).
- How existing Checks from plans 1–5 that break these rules are treated (for step 3: rewrite, leave, or only apply to new Checks).
