# Sub-plan: Ingrain cross-plan

**plan-id:** 8  ·  **task-id:** 8.3  ·  **Date:** 2026-12-02  ·  **Status:** approved
**depends-on:** 8.2

## Goal
Write the deep-module push into `skills/cross-plan/SKILL.md` as it stands after plan 6. That means the one-line header as the first line after the frontmatter, a concrete deep-module action in each of the 7 decision steps (1.2, 1.4, 3.1, 3.2, 4.1, 4.2, 4.4), and a new step at the start of 3.1 that offers `/cross-design` once per Foundation Change gap, before plan 6's prototype offer.

## Why
- **Why the user wants this:** Inherited from plan 8: deep modules with tests at the seams are the architecture to keep a codebase in for good. Plan 6 adds the principle at only 4 moments and gently; the user wants it at the root of every cross skill, pushing hard, not as a bolt-on.
- **Why this result:** Inherited from plan 8: no reason given beyond the above; demos 01–04 were approved as shown.
- **Why this approach:** Inherited from plan 8: ADR 0013 (smallest change inside a module, deep at the seams). The push is written into each step's own text so that it still fires when an agent skips the principle file (the deletion test, plan 8 Final Verification rule 3).

## Out of scope
- Every other cross-plan step, including step 2 (Identify The Delta), which stays byte-identical.
- The principle's own text (Task 8.1), `/cross-design` itself (Task 8.2), other skills (Tasks 8.4, 8.5) and docs (Task 8.6).
- Plan 6's edits to cross-plan (the `-with-docs` swap, `(gap N)` tags, the prototype offer at 3.1 step 0.5, `/best-options`, the research line). They are already there when this Task runs, and are kept as they are.
- Tests at the seams: Checks placed at interfaces by `/cross-verification` (deferred, plan 8 `context`).

## Permissions
- None beyond plan 8's `permissions`.



## Final State
`skills/cross-plan/SKILL.md` opens with the shared philosophy header. Each of steps 1.2, 1.4, 3.1, 3.2, 4.1, 4.2 and 4.4 states in its own text what it does about modules, interfaces and seams. Step 3.1 has a new step 0.4 that asks "run `/cross-design` first?" once per Foundation Change gap, runs it only on a yes, saves the Design to `plan/plan-<id>/design.md`, links it from `how`, and makes 4.1 cut Tasks along its seams. No other line changes.

### Final Verification
- Demo `plan/plan-8/task-3-demos/01-cross-plan-push.slides.html` (+ `.spec.md`): 8 slides showing every edit to `skills/cross-plan/SKILL.md` before and after, with plan 6's lines marked as already there, plus a flow of where the `/cross-design` offer sits in step 3.1. Playbook: `slides`.
- **Header.** Directly under `# Cross Plan` sits the same one-line quote that Tasks 8.4 and 8.5 add to their skills, naming `principle-deep-modules`.
- **1.2.** Step 1 (match the request to playbooks) says: when the request is itself a Foundation Change, the demo menu includes a module-map demo showing each module's interface, what it hides, and which seam each test would sit at.
- **1.4.** Step 2 (add rules and specifications) says: on a Foundation Change, add each new or changed module's interface (what goes in, what comes out, its errors) to `final verification` as a rule, so a Check can test at that seam.
- **3.1 offer.** A new step `0.4`, between step 0 and plan 6's step 0.5, says: for each Gap that is a Foundation Change, ask "Gap N <adds/changes …>. Run `/cross-design` on it first? (yes/no)". Run it only on a yes. On a yes, the approved Design is saved to `plan/plan-<id>/design.md`, linked from `how`, and its decisions become `how` items tagged with that Gap. Plan 6's prototype offer (0.5) then runs only for choices the Design left open. A Gap that is not a Foundation Change gets no question.
- **3.1 grill.** Step 1 says: for every Foundation Change the Design did not settle, the options include the deep one, listed first and recommended with at most one line of why, unless it makes the user's experience worse.
- **3.2.** Step 1 says: also input every module interface the plan fixes, and ask for each whether it is an interface that must not change.
- **4.1.** A fifth rule, **Own seam**: where possible a Task owns one module and its interface. (Whether its Checks test that interface rather than the internals waits on the deferred tests-at-the-seams decision; until then the rule says nothing about Checks.) When `plan/plan-<id>/design.md` exists, Tasks are cut along its seams. A Task that adds a module only one caller uses, or whose interface is about as big as what it hides, is flagged to the user before approval.
- **4.2.** Step 1 says: two Tasks on either side of an interface the plan already fixes may run in parallel; a Task that changes that interface comes first.
- **4.4.** Step 2 says: the Sub-plan's `how` names the interface its module exposes and the seam its Checks test.
- **Principles.** Each of the 7 steps' `Principles:` lines names `principle-deep-modules`. The `## Principles` entry for it (added by plan 6) names all 7 steps and says "offer the deep option first and recommend it", with experience over depth. (user, step 4.4, S3)
- **Proof case 13b.** A `/cross-plan` run on "add login" (an app with no auth module) asks the 3.1 offer for the auth Gap. On yes, after the Design is approved, step 4.1 proposes Tasks cut along the `auth` interface (`signIn`, `signOut`, `currentUser`), as in plan 8 demo 04.
- **Proof case 13c.** A `/cross-plan` run on "fix a typo in `grill-what`" shows no `/cross-design` question and no line about depth, modules or seams in any step.
- **NN · Only on a yes.** (from plan 8) **Verify by:** a run answered "no" at 0.4 starts no `/cross-design` and creates no `design.md`.
- **NN · No depth talk on small changes.** (from plan 8) **Verify by:** proof case 13c.
- **NN · No speeches.** (from plan 8) **Verify by:** in the 13b transcript, every recommendation has at most one line on why deep.



## Current Delta
These describe `skills/cross-plan/SKILL.md` after plan 6. Line numbers are today's, before plan 6.
- No header after `# Cross Plan` (l.7).
- 1.2 (l.91), 1.4 (l.130), 3.2 (l.191), 4.2 (l.236) and 4.4 (l.259) say nothing about modules, interfaces or seams.
- 3.1 (l.179): plan 6 adds the principle to its `Principles:` line and the step-0.5 prototype offer ("on a Foundation Change, one prototype is the deep way"). There is no `/cross-design` offer, no rule saving a Design, and no deep-first rule in step 1.
- 4.1 (l.220): plan 6 adds the principle to the `Principles:` line and one sentence ("Task boundaries follow module seams where possible"). There is no Own seam rule, no link to a Design, and no flag for single-caller or shallow Tasks.
- `## Principles`: plan 6's `principle-deep-modules` entry names only 3.1 and 4.1, gently ("favor depth unless it costs the user's experience").


## How 
- Edit only the lines named in Final Verification; add new lines rather than reword existing ones wherever possible. Where plan 6's 4.1 sentence ("Task boundaries follow module seams where possible") and the new Own seam rule say the same thing, the Own seam rule replaces that one sentence.
- The header sentence is the one shared with Tasks 8.4 and 8.5: `> Designs for deep modules: small interfaces hiding a lot, tested at their seams (principle-deep-modules).`
- Number the new 3.1 step `0.4` so no existing number changes, including plan 6's `0.5`.
- Use the `GLOSSARY.md` terms exactly: Module, Interface, Seam, Foundation Change, Design, Deep Module.
- **NN · Minimal edits.** (from plan 8) Only the lines this Sub-plan names change. **Verify by:** `git diff skills/cross-plan/SKILL.md` shows only those lines.
- **NN · Step numbers kept.** (from plan 8) **Verify by:** the list of step headings and numbered steps is unchanged apart from the added `0.4`.
- **NN · Step 2 untouched.** (from plan 8) **Verify by:** section `## 2. Identify The Delta` is byte-identical before and after.
- New text avoids the words "checklist", "to-do" and "hook" (plan 2's machinery guards).

### How out of scope
- Shipping, retries and when to ask the user (Run Settings, ADR 0004).
- Narrowing the old guard Checks that pin this file (a Verification Handler does it, ADR 0005).



## Context
- [sequencing] Runs after plan 6 Task 6.4 and 6.5 have edited this file, and after Task 8.2 has created `/cross-design` (the offer names it and its Design file).
- [demos] Plan 8 demos 02 (when the push happens) and 04 (plan cut along seams) show this Task's behavior end to end.



## Other Specs
- Plan 8: `plan/plan-8.md`; demos `plan/plan-8/demos/02-when-the-push-happens.spec.md`, `03-ingrained-steps.spec.md`, `04-plan-cut-along-seams.spec.md`.
- ADR 0013: `docs/adr/0013-smallest-change-inside-a-module-deep-at-the-seams.md`.
- Plan 6 Task 6.4: `plan/plan-6/task-4.md`.
