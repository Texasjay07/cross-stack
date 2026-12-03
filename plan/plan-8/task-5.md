# Sub-plan: Ingrain the grill skills, plus headers

**plan-id:** 8  ·  **task-id:** 8.5  ·  **Date:** 2026-12-02  ·  **Status:** approved


**depends-on:** 8.1


## Goal
Put the deep-modules push where the grill skills decide something. `grill-how` lists the deep option first and recommends it on a Foundation Change. `grill-non-negotiables` asks about interfaces that must not change. All 7 files in scope gain the same one-line philosophy header. In `cross-verification` and `cross-research`, the header is the only change.

## Why
- **Why the user wants this:** Inherited from plan 8: deep modules with tests at the seams are the architecture to keep a codebase in for good (from plan 6). Plan 6 adds the principle at only 4 moments and gently; the user wants it at the root of every cross skill, pushing hard, not as a bolt-on.
- **Why this result:** Inherited from plan 8: no reason given beyond the `why the user wants this`; demos 01–04 were approved as shown.
- **Why this approach:** Inherited from plan 8: ADR 0013 (smallest change inside a module, deep at the seams). For this Task: the push is written into the skill's own text, so it still works if an agent never reads `principle-deep-modules` (the deletion test from plan 8, rule 3).


## Out of scope
- `cross-plan`, `cross-execute` and `principle-deep-modules` (Tasks 8.3, 8.4, 8.1).
- Any step of `cross-verification` beyond the header. Its steps 3–6 wait on the deferred tests-at-the-seams decision (plan 8 rule 14).
- `cross-research` step 5 (Build The Brief), which stays untouched (○): research never decides a design.
- Any ● text in `grill-what`. It defines `what`, never a structure, so it gets the header only.
- Making `grill-what-with-docs` and `grill-how-with-docs` deeper, even though `/cross-design`'s audit flags them as shallow. That is for a later `/cross-design` run, not this plan.
- Narrowing the old guard Checks (a Verification Handler's job, ADR 0005).
- Docs (Task 8.6).

## Permissions
- None beyond plan 8's `permissions`.



## Final State
These 7 files open with the same one-line philosophy header, placed directly after the frontmatter: `grill-how`, `grill-non-negotiables`, `grill-what`, `grill-what-with-docs`, `grill-how-with-docs`, `cross-verification` and `cross-research`. `grill-how` has one new Non-Negotiable bullet that puts the deep option first on a Foundation Change. `grill-non-negotiables` has one new category, "interfaces that must not change". No other line in the 7 files changes.

### Final Verification
- Demo `plan/plan-8/task-5-demos/01-grill-skills-and-headers.slides.html` (+ `.spec.md`): 9 slides. They show the header in each of the 7 files, `grill-how`'s Non-Negotiables before and after, a mock `grill-how` round on a Foundation Change ("add login") with the deep option first, a question that is not a Foundation Change with no depth talk, the experience exit, `grill-non-negotiables`' category list before and after, the four header-only files, the deletion test, and what done looks like. Playbook: `slides`.
- **Header.** Each of the 7 files has the exact line `> Designs for deep modules: small interfaces hiding a lot, tested at their seams (`principle-deep-modules`).` as the first non-blank line after the closing `---` of the frontmatter. It is byte-identical in all 7 files, and identical to the header Tasks 8.3 and 8.4 add.
- **`grill-how` deep option first.** `grill-how/SKILL.md` gains exactly one new bullet in `## Non-Negotiables`, saying:
  - when a question is a Foundation Change (it adds a module other code calls, changes what a module exposes, or moves behavior between modules), one option is the deep module (a small interface hiding the work), listed first and recommended;
  - the reason given for depth is at most one line;
  - a module that only one caller uses is never proposed just to look deep;
  - when the deep option makes the user's experience worse, the better-experience option is recommended instead;
  - inside one module, where no interface changes, the smallest change that works is recommended (ADR 0013).
- **Deletion test.** With `principle-deep-modules` removed, the `grill-how` bullet alone still tells an agent all five things above.
- **No depth talk on small questions.** A `grill-how` round on a question that is not a Foundation Change (for example "what should the error message say?") shows no deep option and no mention of depth.
- **`grill-non-negotiables`.** Its `## Process` step 2 category list gains exactly one bullet, `interfaces that must not change (what callers pass in and get back)`, directly after `existing behavior that must not change`.
- **Header only.** In `grill-what`, `grill-what-with-docs`, `grill-how-with-docs`, `cross-verification` and `cross-research`, the header line (plus one blank line) is the only change.
- **NN · Minimal edits.** In each of the 7 files, the only lines added are the header (and its blank line) and the two bullets above, and no existing line changes. **Verify by:** `git diff` of each file against the state after plans 4 and 6 have run.
- **NN · Experience over depth.** (from plan 8) **Verify by:** the `grill-how` bullet says so.
- **NN · No speeches.** (from plan 8) **Verify by:** the bullet caps the depth reason at one line; the demo's mock round shows a single line.
- **NN · No fake depth.** (from plan 8) **Verify by:** the bullet forbids a module that only one caller uses being proposed to look deep.



## Current Delta
- None of the 7 files states a design philosophy. The 5 grill files start straight after the frontmatter with no `#` title. `cross-verification` and `cross-research` start with a `#` title. (gap 3)
- `grill-how/SKILL.md` builds options under the `## Non-Negotiables` bullet "Ground recommendations in the codebase… Present the real options with a one-line trade-off each". Nothing mentions modules, interfaces or seams. By the time this Task runs, plan 6 Task 6.2 will have added a `**Principles:**` line, a clarify/vague-term bullet and a `/best-options` line, and plan 4 Task 4.2 an "Offer a prototype" bullet. (gap 2)
- `grill-non-negotiables/SKILL.md` `## Process` step 2 lists 9 categories, starting with "existing behavior that must not change". None covers interfaces. Plan 6 adds a clarify/vague-term bullet and a `/best-options` line to this file. (gap 2)
- `grill-what-with-docs` and `grill-how-with-docs` are each a single line ("Call the Skill tool twice, for … and "domain-modeling"."). (gap 3)
- Guard Checks that will fail on this Task's edits:
  - `test/plan_1/test_plan_level.py::test_guard_cross_plan_and_the_grill_skills_unchanged` (hashes `grill-what`, `grill-how`, `grill-non-negotiables`);
  - `test/plan_2/test_plan_level.py::test_guard_grill_how_files_gain_only_principles_lines` (allows only `Principles:` lines in `grill-how` and `grill-how-with-docs`);
  - `test/plan_2/test_task_3_grill_what.py::test_guard_round_format_frontier_and_return_unchanged`, which protects `grill-what`'s round format and Return. It should still pass, because the header is added above them.
  A Verification Handler narrows them; none is removed.



## How 
- Add the header as the first line after the frontmatter's closing `---`, followed by one blank line. Use the exact text in Final Verification. The grill files have no `#` title, so "right under the title" (plan 8 `how`) means right after the frontmatter. In `cross-verification` and `cross-research`, it goes in the same place, above `# Cross Verification` / `# Cross Research`, so it sits in the same spot in all 9 skills. (gap 3)
- Append the `grill-how` bullet as the last bullet of `## Non-Negotiables`, after plan 6's and plan 4's bullets. Suggested wording, to be finalized during execution within the rules above: `- **Deep option first on a Foundation Change**: when a question adds a module other code calls, changes what a module exposes, or moves behavior between modules, one option is the deep module (a small interface hiding the work), listed first and recommended, with at most one line on why. Never propose a module only one caller uses just to look deep. If the deep option makes the user's experience worse, recommend the better experience instead. Inside one module, recommend the smallest change that works (ADR 0013).` (gap 2)
- Add `principle-deep-modules` to the end of the `**Principles:**` line that plan 6 adds to `grill-how`. This line is in addition to the bullet, not instead of it. (gap 2)
- Insert the `grill-non-negotiables` category bullet directly after `* existing behavior that must not change`, at the same indent. (gap 2)
- Avoid the words "checklist", "to-do" and "hook" in any added text (plan 2's machinery guards).
- **NN · Minimal edits.** Only the lines named in this `how` are added; no existing line changes. **Verify by:** `git diff` of each file.

### How out of scope
- Shipping, retries and when to ask the user (Run Settings, ADR 0004).
- How `/best-options` (plan 6) builds its option sets. This Task only requires that, on a Foundation Change, one of the options shown is the deep one and is listed first.



## Context
- [sequencing] Plans 4 and 6 edit `grill-how` and `grill-non-negotiables` first; this Task appends after their lines and must not move or reword them.
- [consistency] The header string must be byte-identical across Tasks 8.3, 8.4 and 8.5, so all three copy it from plan 8's `how`.
- [later] `/cross-design`'s audit (demo 01) flags the two `-with-docs` skills as shallow. This Task only adds their header; any deepening is a later decision.




## Other Specs
- Plan 8: `plan/plan-8.md` (Final Verification rules 3, 4, 5, 12, 14; the non-negotiables).
- Plan 8 demo 03 spec: `plan/plan-8/demos/03-ingrained-steps.spec.md`.
- ADR 0013: `docs/adr/0013-smallest-change-inside-a-module-deep-at-the-seams.md`.
- Plan 6 Task 6.2: `plan/plan-6/task-2.md`; plan 4 Task 4.2: `plan/plan-4/task-2.md`.
