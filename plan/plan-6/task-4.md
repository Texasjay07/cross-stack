# Sub-plan: Cross-plan: swap, delta, prototypes, research, filter

**plan-id:** 6  ·  **task-id:** 6.4  ·  **Date:** 2026-12-02  ·  **Status:** approved
**depends-on:** 6.1, 6.3

## Goal
Make every cross-plan edit except step 4's dependency scan: the `-with-docs` swap, the every-Gap-has-a-decision rule, the prototype offer at the start of step 3, `/cross-research` in the research rule, `/best-options` at 1.2, 1.3 and 4.1, and `principle-deep-modules` in the Principles list.

## Why
- **Why the user wants this:** Inherited from plan 6: the delta already shows what `how` must fill in; only the best options should reach the user; deep modules with tests at the seams are the architecture to keep for good; the user should not have to ask for breakdowns or for vague terms to be chased; a plan must not run before the plans it builds on are done.
- **Why this result:** Inherited from plan 6: a refused plan must leave no trace, because a half-started run would leave a mess for the real run later.
- **Why this approach:** Inherited from plan 6: rules live once in the principles with a reminder bullet per grill skill, because the vague-term rule already existed and never fired. See ADRs 0011 and 0012.

## Out of scope
- Step 4's dependency scan and the plan template (Task 6.5).
- Step 1.2's menu wording (no edit; gap 8).
- Step 2's delta creation.

## Permissions
- None beyond plan 6's `permissions`.


## Final State
`skills/cross-plan/SKILL.md` calls only the `-with-docs` grill skills, step 3.1 tags each `how` item `(gap N)` and goes back to grill-how for any Gap with no decision, a new step before grill-how offers `/cross-prototype`, line 25 names `/cross-research`, the demo menu, new demo ideas and the Task breakdown go through `/best-options`, and the Principles list names `principle-deep-modules` at 3.1 and 4.1.

### Final Verification
- Demo `plan/plan-6/task-4-demos/01-cross-plan-lines.slides.html` (+ `.spec.md`): 4 slides: every edit to `skills/cross-plan/SKILL.md`, before and after, with its Gap. Playbook: `slides`.
- No call to `/grill-what` or `/grill-how` without `-with-docs` remains; the 9 call sites and the line-35 comment use the `-with-docs` names; nothing else on those lines changes.
- Step 3.1 says each `how` item ends with `(gap N)`, and that 3.1 does not end while a Gap has no decision; it says "every gap has a decision", never "checklist".
- A new step in 3.1, before grill-how runs and numbered so no existing step number changes, offers `/cross-prototype` for each Gap with 2 or more real approaches and no codebase pattern, only on the user's yes; on a Foundation Change one prototype is the deep way.
- Line 25 says research runs through `/cross-research`; no text says research is a plain `general-purpose` web agent.
- Steps 1.2 (demo menu), 1.3 (new demo ideas) and 4.1 (Task breakdown) send their options through `/best-options`.
- The Principles list has a `principle-deep-modules` entry naming steps 3.1 and 4.1, and step 4.1 says Task boundaries follow module Seams where possible.
- Demos `plan/plan-6/demos/01-step3-flow.html` and `02-option-building.html` match the text.
- **NN · Every Gap decided.** **NN · Only on a yes.** (from plan 6)


## Current Delta
- Plain `/grill-what` at lines 86, 87, 101, 122, 189, 276, 367; plain `/grill-how` at 276 (4.4), 327 (5.2), 367 (6.1); line 35 comment. (gap 1)
- Step 3.1 (lines 182–189) passes the delta as input only. (gap 2)
- No `/cross-prototype` mention. (gap 3)
- Line 25: "Until `/cross-research` exists, research is a `general-purpose` sub-agent doing web research." (gap 4)
- No option filter at 1.2, 1.3 or 4.1. (gap 5)
- No architecture principle in the Principles list. (gap 7)


## How 
- Swap names only. (gap 1)
- Every-Gap rule and `(gap N)` tag in step 3.1. (gap 2)
- New prototype-offer step numbered `0.5`. (gap 3, gap 7)
- Line 25 rewritten to name `/cross-research`. (gap 4)
- One `/best-options` call line each at 1.2, 1.3 and 4.1. (gap 5)
- One Principles-list entry plus one sentence in 4.1. (gap 7)
- **NN · Minimal edits.** In every existing file, only the lines this Sub-plan names change or are added; no other line changes. **Verify by:** `git diff` of each existing file shows only those lines.
- **NN · No machinery.** No hook, checklist or to-do enforcement is added, and new text avoids the words "checklist", "to-do" and "hook". **Verify by:** plan 2's machinery guard Checks still pass.
- **NN · No installs.** Nothing new is installed. **Verify by:** no dependency or lock file changes.

### How out of scope
- Shipping, retries and when to ask the user (Run Settings, ADR 0004).


## Context
- [delta] The delta's creation is fine; only that it steers grill-how changes.
- [how] Gaps guide grill-how without dictating it; a plan from scratch opens with broad questions.


## Other Specs
- Plan 6: `plan/plan-6.md`.
