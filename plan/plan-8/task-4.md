# Sub-plan: Ingrain cross-execute

**plan-id:** 8  ·  **task-id:** 8.4  ·  **Date:** 2026-12-02  ·  **Status:** approved


**depends-on:** 8.1


## Goal
Write the deep-module push into `/cross-execute`. It gets the one-line header, and its three decision steps do the following: 3.1 never queues an unplanned Foundation Change; 3.2 applies "smallest change inside a module, deep at the seams" (ADR 0013) and stops to ask on an unplanned Foundation Change; 4 reports every leaked seam.

## Why
- **Why the user wants this:** Inherited from plan 8: deep modules with tests at the seams are the architecture to keep a codebase in for good, and the user wants it at the root of every cross skill, pushing hard, not as a bolt-on.
- **Why this result:** Inherited from plan 8: no reason given beyond the above; demos approved as shown.
- **Why this approach:** ADR 0013: a decision about seams belongs to planning, not to one Task, so execution builds to the plan's seams, keeps changes inside a module small, and hands any unplanned seam decision to the user.


## Out of scope
- `skills/cross-execute/playbooks/*` other than `handle-task.md`, and every other file.
- Steps 0, 1 and 2 of `/cross-execute` and "Handle An Unlabeled Entry".
- Anything about tests at the seams (deferred decision, see plan 8 `context`).
- The principle (Task 8.1), `/cross-design` (8.2), cross-plan (8.3), the grill skills (8.5), docs (8.6).

## Permissions
- None beyond plan 8's `permissions`.



## Final State
`skills/cross-execute/SKILL.md` opens with the plan's one-line header. Steps 3.1, 3.2 and 4 carry the push in their own text, and nothing else in the file changes.

### Final Verification
- Demo `plan/plan-8/task-4-demos/01-builds-to-the-seams.html` (+ `.spec.md`): decision tree of what a run does when a change stays inside a module, follows the plan's seams, or is an unplanned Foundation Change (stop, user picks deep or shallow, recorded), and what wrap-up reports about leaked seams. Playbook: `decision-tree`.
- The header line `> Designs for deep modules: small interfaces hiding a lot, tested at their seams (principle-deep-modules).` sits as the first line after the frontmatter, identical to the other 8 skills.
- **Step 3.1:** an entry outside any Task that would add a module, change an interface or move behavior between modules is not queued. The run reports `needs-human` instead.
- **Step 3.2:**
  - a rule states ADR 0013: smallest change inside a module, deep at the seams;
  - a report that names a Foundation Change the plan did not decide makes the entry `needs-human`, whose record asks the user to choose deep or shallow;
  - the answer, and any reason, is added to `road map evolution`;
  - seam notes from reports are kept for wrap-up.
- **Step 4:** the final report lists every leaked seam (an interface that drifted from the plan, or a module only one caller uses), or says "no seam leaks". It never claims to have read a Check.
- With `principle-deep-modules` deleted, steps 3.1, 3.2 and 4 still say these actions in their own words (plan 8 rule 3, deletion test).
- **NN · Minimal edits.** Only the header line and the lines of steps 3.1, 3.2 and 4 that carry the push change. **Verify by:** `git diff skills/cross-execute/SKILL.md` against the Task's start.
- **NN · Step numbers kept.** Every `##`/`###` heading of the file is unchanged. **Verify by:** diff of the headings.
- **NN · No speeches.** No changed line makes an agent spend more than one line on why deep. **Verify by:** reading the changed lines.
- **NN · Experience over depth.** No changed line overrides the user's experience for depth. **Verify by:** reading the changed lines.



## Current Delta
- `skills/cross-execute/SKILL.md` has no header line, and nothing in it mentions modules, interfaces or seams. (gap 2, gap 3)
- Step 3.1 item 5 (l.~96) queues "Any other action the run needs, such as a code change that belongs to no Task" with no check for a Foundation Change.
- Step 3.2 (l.132–181) has no rule about the size or place of a change, and no `needs-human` trigger for an unplanned seam decision.
- Step 4 (l.183–206) reports Tasks, entries not done, choices, the verdict, demos and PRs, but nothing about seams.
- Plan 7 (writing in progress, runs before plan 8) also edits this file: PR flow, the fix ladder, and "Decisions" (goal item 9: "pick the smallest change that works"), which ADR 0013 reconciles. Plan 6 Task 6.5 adds a plan-dependency check to step 1. Line numbers will move; the Execution Sub-agent finds the steps by heading.



## How 
- Add one line to `skills/cross-execute/playbooks/handle-task.md`: the sub-agent names in its report any interface it added or changed beyond the plan, and stops with `needs-human` on a Foundation Change its plan did not decide. Change no other line of that file. (user, step 4.4, N1)
- Add the header exactly as plan 8's `how` gives it, as a quote right under the `# ` title. (gap 3)
- Step 3.1: in item 5 ("List the entries"), add one sentence. An action outside any Task that would add a module, change an interface or move behavior between modules is not an entry; the run reports `needs-human` for it. (gap 2)
- Step 3.2: add one RULES bullet, **Seams** (ADR 0013): smallest change inside a module, deep at the seams; a report naming an unplanned Foundation Change makes the entry `needs-human`; the user's choice goes to `road map evolution`. Add one sentence to step 3 ("Record every report") that seam notes in a report are kept for wrap-up. (gap 2, clash)
- Step 4: add one bullet to the report list in step 4.4: "every leaked seam (an interface that drifted from the plan, or a module only one caller uses), or 'no seam leaks'". (gap 2)
- Add nothing else; reword no existing line. Avoid the words "checklist", "to-do" and "hook".
- **NN · Minimal edits.** (from plan 8) **Verify by:** `git diff` shows only the lines above.
- **NN · Step numbers kept.** (from plan 8) **Verify by:** headings unchanged.
- **NN · Nothing installed.** (from plan 8) **Verify by:** no dependency files in the diff.

### How out of scope
- Shipping, retries and when to ask the user in general (Run Settings, ADR 0004).
- The playbooks' wording, including how a sub-agent writes its seam note.



## Context
- [scope] An Execution Sub-agent's own instructions live in `skills/cross-execute/playbooks/handle-task.md`; the user added it to this Task's file scope (step 4.4, N1).
- [scope] "A Check that tests internals" is not a leaked seam for this Task: Execution agents never read Checks (ADRs 0003, 0005). It waits on the deferred tests-at-the-seams decision (user, step 4.4, N2).
- [demos] Demo 03 (plan 8) listed "a Check that tests internals" as a leaked seam. That is dropped here: the Execution Agent never reads Checks (ADR 0003, ADR 0005).



## Other Specs
- Plan 8: `plan/plan-8.md`; demo `plan/plan-8/demos/03-ingrained-steps.slides.html` (cross-execute slide).
- ADR 0013: `docs/adr/0013-smallest-change-inside-a-module-deep-at-the-seams.md`.
