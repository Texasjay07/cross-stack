# Sub-plan: Docs match the skills

**plan-id:** 6  ·  **task-id:** 6.7  ·  **Date:** 2026-12-02  ·  **Status:** approved

**depends-on:** 6.1, 6.2, 6.3, 6.5


## Goal
Bring the docs in line with plan 6's skills: the new principle, the changed principles, `/best-options`, the `depends-on plans` field and the `queued` status.

## Why
- **Why the user wants this:** Inherited from plan 6: the delta already shows what `how` must fill in; only the best options should reach the user; deep modules with tests at the seams are the architecture to keep for good; the user should not have to ask for breakdowns or for vague terms to be chased; a plan must not run before the plans it builds on are done.
- **Why this result:** Inherited from plan 6: a refused plan must leave no trace, because a half-started run would leave a mess for the real run later.
- **Why this approach:** Inherited from plan 6: rules live once in the principles with a reminder bullet per grill skill, because the vague-term rule already existed and never fired. See ADRs 0011 and 0012.

## Out of scope
- Any skill or template change (Tasks 6.1–6.5).
- Restyling any diagram other than the 4 named here.

## Permissions
- Task 6.7: may run `docs/images/build.py`, but only `plan-status.svg`, `principle-deep-modules.svg`, `principle-clarify-first.svg` and `principle-get-specific.svg` may end up changed; any other SVG that changes is put back.


## Final State
`docs/principles.md` has a row, a section and a diagram for `principle-deep-modules`, and updated sections and diagrams for `principle-clarify-first` and `principle-get-specific`; `docs/skill-catalogue.md` lists `/best-options`; `docs/plan-files.md` describes `depends-on plans`; `plan-status.svg` and `docs/workflow.md` show `queued`.

### Final Verification
- Demo `plan/plan-6/task-7-demos/01-docs.slides.html` (+ `.spec.md`): 5 slides of each doc's before/after, with sketches of the new and changed diagrams. Playbook: `slides`.
- `docs/principles.md` has a `deep-modules` row in the index table (same format; Used by: cross-plan, best-options) and a `## principle-deep-modules` section with its diagram `images/principle-deep-modules.svg`, drawn by a new `p_deep_modules` in `build.py` and listed in `PRINCIPLES`.
- The `clarify-first` section and diagram show the split and re-ask paths and the "I'm guessing" offer; the `get-specific` section says its trigger covers any term about what or how; both rows' "Used by" add `grill-how` and `grill-non-negotiables`.
- `docs/skill-catalogue.md` has a `/best-options` row in the existing format.
- `docs/plan-files.md` has a row or line describing `depends-on plans`, and says `queued` exists.
- `docs/images/plan-status.svg` shows `queued` between `approved` and `in progress`, and `docs/workflow.md`'s text under it mentions `queued`.
- Only the 4 named SVGs differ after `build.py` runs.
- **NN · Docs match the skills.** (from plan 6)


## Current Delta
- `docs/principles.md` has no `deep-modules` row, section or diagram; the `clarify-first` diagram has no split or re-ask path. (gap 6, gap 7)
- `docs/skill-catalogue.md` has no `/best-options`. (gap 5)
- `docs/plan-files.md`'s plan table has no `depends-on plans`; `plan_status()` in `build.py` has no `queued` node. (gap 9)


## How 
- Follow each doc's existing format; draw diagrams only through `build.py`.
- **NN · Minimal edits.** Only the lines this Sub-plan names change or are added. **Verify by:** `git diff`.
- **NN · No installs.** **Verify by:** no dependency or lock file changes.

### How out of scope
- Shipping, retries and when to ask the user (Run Settings, ADR 0004).


## Context
- [docs] Each principle in `docs/principles.md` has a row, a section and a diagram drawn by `docs/images/build.py`.


## Other Specs
- Plan 6: `plan/plan-6.md`.
