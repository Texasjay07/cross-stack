# Sub-plan: Docs name the new skill and the view

**plan-id:** 9  ·  **task-id:** 9.6  ·  **Date:** 2026-12-02  ·  **Status:** approved

>Note: the `task id` has the form `<plan-id>.<n>`. The `status` options are the same as in `templates/plan.md`.

**depends-on:** 9.4, 9.5

## Goal
Make the docs name `/weigh-options` and the Layer View, so a reader of `docs/` finds both.

## Why
- **Why the user wants this:** Today there is no way to get a general understanding of what is going on inside the Verification Layer without reading piles of files, and the user wants more faith that the layer is well built: pstack-style option weighing for its decisions, and tests at the seams, because the Verification Layer is the testing.
- **Why this result:** A new skill missing from the catalogue makes the docs wrong.
- **Why this approach:** Edit only the rows and lines that change.

## Out of scope
- New diagrams, and any doc page not named below.

## Permissions
- Verification may open one test PR on GitHub only after asking the user first (plan).

## Final State
`docs/skill-catalogue.md` has a `/weigh-options` row and its `/cross-verification` row names the Layer View; `docs/picking-a-skill.md` says how to open the Layer View.

### Final Verification
- `plan/plan-9/task-6-demos/01-doc-lines.spec.md`: the exact rows and lines to add or change. *(spec: a text change has no visual beyond the lines themselves)*
- Plan final verification item 29.
- No other line of either file changes. **Verify by:** a diff of each file shows only the named rows and lines.

## Current Delta
- `docs/skill-catalogue.md` line 9 describes `/cross-verification` without the view; no `/weigh-options` row; `docs/picking-a-skill.md` line 15 names Checks and a Coverage Map only.

## How
- Match the files' existing table style and wording.

### How out of scope
- `docs/images/` and `build.py`.

## Context
- [reference] Plan 6 Task 6.7 also edits `docs/skill-catalogue.md` and `docs/picking-a-skill.md`; plan 9 runs after it.

## Other Specs
- none
