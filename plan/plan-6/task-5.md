# Sub-plan: Plan dependencies

**plan-id:** 6  ·  **task-id:** 6.5  ·  **Date:** 2026-12-02  ·  **Status:** approved
**depends-on:** 6.4

## Goal
Plans record which unfinished plans they depend on, and `/cross-execute` queues a blocked plan instead of running it, then asks about it once its blocker is done or discarded.

## Why
- **Why the user wants this:** Inherited from plan 6: the delta already shows what `how` must fill in; only the best options should reach the user; deep modules with tests at the seams are the architecture to keep for good; the user should not have to ask for breakdowns or for vague terms to be chased; a plan must not run before the plans it builds on are done.
- **Why this result:** Inherited from plan 6: a refused plan must leave no trace, because a half-started run would leave a mess for the real run later.
- **Why this approach:** Inherited from plan 6: rules live once in the principles with a reminder bullet per grill skill, because the vague-term rule already existed and never fired. See ADRs 0011 and 0012.

## Out of scope
- Filling in plans 3–5 (Task 6.6).
- Any change to the Plan View code.
- Any docs change (Task 6.7).

## Permissions
- None beyond plan 6's `permissions`.


## Final State
`templates/plan.md` has a `**depends-on plans:**` line and a `queued` status; cross-plan step 4 proposes the list and the user confirms; `/cross-execute` checks in step 1 and refuses, queues and later asks.

### Final Verification
- Demo `plan/plan-6/task-5-demos/01-queued-plan.html` (+ `.spec.md`): A Plan View and chat side by side for 5 scenarios: a blocked plan is refused and queued, the blocker finishes, the blocker is discarded, a running plan blocks an overlapping one, and an unblocked plan runs as today. Playbook: `interactive-prototype`.
- `skills/cross-plan/templates/plan.md` has a `**depends-on plans:** <plan ids or none>` line under the header and `queued` in its status list, described as in `GLOSSARY.md`.
- Cross-plan step 4 scans every plan not `done` or `discarded`, proposes the list (output used, same files, or named by the user) and writes it only after the user confirms.
- `/cross-execute` step 1, before confirming the plan id, refuses a plan whose listed plans are not all `done`, or whose Road Map file scopes overlap an `in progress` plan's; it prints `Plan <n> waits for plan <x> (<status>). Queued.` and sets the status to `queued`.
- At the start and end of every run, `/cross-execute` lists queued plans whose blockers are now `done` or `discarded` and asks about each; a discarded blocker leads to "Remove the dependency and start, or keep plan <n> queued?".
- The Plan View shows the `depends-on plans` line and a `queued` status (a Check drives it).
- Demo `plan/plan-6/demos/04-blocked-plan.html`: its 5 paths and the discarded case behave as specified.
- **NN · A refusal leaves no trace.** **NN · Unblocked plans unchanged.** **NN · Only on a yes.** (from plan 6)


## Current Delta
- `templates/plan.md` has no such field and no `queued` status. (gap 9)
- Cross-plan step 4 never looks at other plans. (gap 9)
- `/cross-execute` runs any plan it is given and never offers to start a waiting plan. (gap 9)
- The Plan View renders the plan's Markdown as is. (gap 10)


## How 
- Follows ADR 0012. (gap 9)
- Field mirrors the Sub-plan template's `**depends-on:**` line. (gap 9)
- No Plan View code change. (gap 10)
- **NN · Minimal edits.** In every existing file, only the lines this Sub-plan names change or are added; no other line changes. **Verify by:** `git diff` of each existing file shows only those lines.
- **NN · No machinery.** No hook, checklist or to-do enforcement is added, and new text avoids the words "checklist", "to-do" and "hook". **Verify by:** plan 2's machinery guard Checks still pass.
- **NN · No installs.** Nothing new is installed. **Verify by:** no dependency or lock file changes.

### How out of scope
- Shipping, retries and when to ask the user (Run Settings, ADR 0004).


## Context
- [plan dependencies] Running plans take precedence: a running plan blocks any plan touching its files.
- [plan dependencies] A blocked plan is queued so it can run, if the user wants, once the other plan is done.


## Other Specs
- Plan 6: `plan/plan-6.md`.
