# Sub-plan: Backfill plans 3–5

**plan-id:** 6  ·  **task-id:** 6.6  ·  **Date:** 2026-12-02  ·  **Status:** approved
**depends-on:** 6.5

## Goal
Give plans 3, 4 and 5 their `**depends-on plans:**` line, proposed by the agent and confirmed by the user.

## Why
- **Why the user wants this:** Inherited from plan 6: the delta already shows what `how` must fill in; only the best options should reach the user; deep modules with tests at the seams are the architecture to keep for good; the user should not have to ask for breakdowns or for vague terms to be chased; a plan must not run before the plans it builds on are done.
- **Why this result:** Inherited from plan 6: a refused plan must leave no trace, because a half-started run would leave a mess for the real run later.
- **Why this approach:** Inherited from plan 6: rules live once in the principles with a reminder bullet per grill skill, because the vague-term rule already existed and never fired. See ADRs 0011 and 0012.

## Out of scope
- Any other change to plans 3, 4 or 5.
- Plans 1 and 2 (already `done`).

## Permissions
- Task 6.6: stop and ask before editing a plan whose status is `in progress`.


## Final State
Each of `plan/plan-3.md`, `plan/plan-4.md` and `plan/plan-5.md` has a `**depends-on plans:**` line under its header, with the list the user confirmed.

### Final Verification
- Demo `plan/plan-6/task-6-demos/01-backfill-headers.slides.html` (+ `.spec.md`): 4 slides: plans 3, 4 and 5's headers before and after, with example lists that the user confirms at execution. Playbook: `slides`.
- Each of the 3 plans has exactly one new line, `**depends-on plans:** <ids or none>`, under its header, and no other change.
- The user confirmed each list before it was written.
- **NN · Only on a yes.** (from plan 6)


## Current Delta
- None of plans 3, 4, 5 has the field. (gap 9)


## How 
- Propose each list with the step 4 rule (output used, same files, or named by the user), then ask the user. (gap 9)
- **NN · Minimal edits.** In every existing file, only the lines this Sub-plan names change or are added; no other line changes. **Verify by:** `git diff` of each existing file shows only those lines.
- **NN · No machinery.** No hook, checklist or to-do enforcement is added, and new text avoids the words "checklist", "to-do" and "hook". **Verify by:** plan 2's machinery guard Checks still pass.
- **NN · No installs.** Nothing new is installed. **Verify by:** no dependency or lock file changes.

### How out of scope
- Shipping, retries and when to ask the user (Run Settings, ADR 0004).


## Context
- [sequencing] By the time plan 6 runs, plans 4 and 5 are expected to be `done`.


## Other Specs
- Plan 6: `plan/plan-6.md`.
