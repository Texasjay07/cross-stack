# Sub-plan: Docs match the skills

**plan-id:** 8  ·  **task-id:** 8.6  ·  **Date:** 2026-12-02  ·  **Status:** approved

**depends-on:** 8.2, 8.3, 8.4, 8.5


## Goal
Bring the docs in line with plan 8's skills. `docs/architecture.md` gets a "What every cross skill carries" section. `/cross-design` is listed everywhere the other cross skills are. The `principle-deep-modules` row in `docs/principles.md` states the stronger push.

## Why
- **Why the user wants this:** Inherited from plan 8: deep modules with tests at the seams are the architecture to keep a codebase in for good, so the philosophy must sit at the root of every cross skill, pushing hard, not bolted on at a few moments.
- **Why this result:** Inherited from plan 8: demos 01–04 were approved as shown. The docs are where the author of a future cross skill finds the rule (plan 8 how, gap 4).
- **Why this approach:** Inherited from plan 8: no reason given beyond ADR 0013.

## Out of scope
- Any skill, principle or template change (Tasks 8.1–8.5).
- Redrawing any diagram other than `pick-a-skill.svg`, `calls.svg` and (only if it contradicts the new wording) `principle-deep-modules.svg`.
- Fixing unrelated stale lines, such as README's "six decision records".
- Tests at the seams (deferred in plan 8's `context`).

## Permissions
- Task 8.6: may run `docs/images/build.py`, but only `pick-a-skill.svg`, `calls.svg` and `principle-deep-modules.svg` may end up changed; any other SVG that changes is put back.


## Final State
`docs/architecture.md` has a "What every cross skill carries" section that `principle-deep-modules` points to. `/cross-design` appears in `docs/skill-catalogue.md`, `docs/picking-a-skill.md` (its table and the rebuilt `pick-a-skill.svg`), `docs/workflow.md`'s step 3 row, `README.md`'s skill table and repo layout, and `docs/architecture.md`. The `deep-modules` row in `docs/principles.md` names both push strengths.

### Final Verification
- Demo `plan/plan-8/task-6-demos/01-docs.slides.html` (+ `01-docs.spec.md`): 9 slides. Each doc's before/after text, a sketch of the new `pick-a-skill` branch, and "what done looks like". Playbook: `slides`.
- **`docs/architecture.md`** has a `## What every cross skill carries` section, placed after `## The three skills`. It says:
  - every cross skill, existing or future, opens with the one-line philosophy header (quoted exactly as in plan 8's `how`);
  - every step that decides a design, structure, Task boundary or test carries the deep-module push in its own text;
  - the push is strong everywhere and very strong in `/cross-design`, and the user's experience beats depth;
  - `cross-mode`, `cross-eval`, `cross-map` and `cross-prototype` follow this rule when they are written.
  It links `../skills/principle-deep-modules/SKILL.md` and ADR 0013.
- **`docs/skill-catalogue.md`** has a `/cross-design` row in the first table (the cross skills), in the existing two-column format. The row says it designs deep modules, in audit and design-first modes, never changes code, and is adapted from Matt Pocock's `improve-codebase-architecture`.
- **`docs/picking-a-skill.md`**:
  - its "skills you call yourself" table has a `/cross-design` row: *Use it when* "you are about to change how code is split into modules, or existing code feels tangled"; *It gives you* "an approved Design: a module map, each module's interface, and where tests sit";
  - the note under the table says `/cross-design` can also be started by `/cross-plan`, only on your yes.
- **`docs/images/pick-a-skill.svg`** is rebuilt with `python3 docs/images/build.py` from an edited `pick()`. It shows a new question node "Designing modules, or code feels tangled?" leading to a `/cross-design` node, and keeps every node it has today, including plan 1's "Need findings with sources?" → `/cross-research` and plan 4's `/cross-prototype` node.
- **`docs/workflow.md`**'s Part 1 table, row "3. How": *What happens* gains "If the plan adds or changes a module other code calls, you are first asked whether to run `/cross-design`". *What you do* gains "Say yes or no".
- **`README.md`**:
  - the skill table gains a `/cross-design` row (*You do*: "Answer questions, approve the design"; *You get*: "A Design: module map, interfaces, tests at each seam");
  - the repo-layout tree gains `cross-design/   design deep modules (audit or design-first)` under `skills/`, with its `playbooks/` line.
- **`docs/principles.md`**: the `deep-modules` index row's one-line summary names both push strengths (for example "Small interfaces hiding a lot, tested at their seams; strong push everywhere, very strong in `/cross-design`, experience wins"). Its *Used by* column lists `cross-plan`, `cross-design`, `cross-execute`, `grill-how` and `grill-non-negotiables`, plus whatever plan 6 already lists.
- After `build.py` runs, `pick-a-skill.svg` is the only SVG that differs from its committed version, and `build.py` reports no `OVERFLOW`.
- **NN · Minimal edits.** In every doc, only the lines named above are added or changed. In `README.md` lines are only added. **Verify by:** `git diff` of each doc.
- **NN · No installs.** **Verify by:** no dependency or lock file changes.


## Current Delta
- `docs/architecture.md` has no section on what every cross skill carries. Its `## The three skills` section shows only the overview diagram. (gap 4)
- `docs/skill-catalogue.md`'s first table lists `cross-plan`, `cross-verification`, `cross-execute` and `cross-research` (plus plan 4's `cross-prototype` once it runs), but no `cross-design`. (gap 7)
- `docs/picking-a-skill.md`'s table and `pick()` in `docs/images/build.py` (l.406–421) have no `/cross-design`. (gap 7)
- `docs/workflow.md`'s "3. How" row (l.42) says only "An interview about how it should be built, then about what must hold no matter what". (gap 7)
- `README.md`'s skill table (l.25–28) and repo layout (l.96–109) have no `cross-design`. (gap 7)
- `docs/principles.md` has no `deep-modules` row today. Plan 6 Task 6.7 adds it ("Used by: cross-plan, best-options") with the gentle wording. (gap 7)
- **Verification Layer conflicts.** These old guard Checks pin these docs or `build.py`:
  - `test/plan_1/test_task_3_docs.py::test_guard_docs_readme_and_out_of_scope_docs_unchanged`: `docs/workflow.md` is in plan 1's out-of-scope docs (hash-pinned);
  - `test/plan_1/test_task_3_docs.py::test_guard_readme_glossary_docs_readme_and_adrs_only_gain_lines`: `README.md` may only gain lines;
  - `test/plan_2/test_task_5_docs.py::test_guard_readme_and_glossary_only_gain_lines`: same for `README.md`;
  - `test/plan_2/test_task_5_docs.py::test_guard_build_py_leaves_existing_svgs_byte_identical`: `pick-a-skill.svg` must still show plan 1's "Need findings with sources?" and `/cross-research` nodes, and every other SVG stays byte-identical;
  - `test/plan_1/test_task_4_diagrams.py::test_guard_build_py_regenerates_every_committed_svg_unchanged`: the committed SVGs must equal what `build.py` draws, so the rebuilt `pick-a-skill.svg` must be committed;
  - `test/plan_1/test_task_4_diagrams.py::test_only_build_py_pick_a_skill_and_agents_change_in_docs_images` and `::test_guard_build_py_changes_only_pick_and_agents_and_adds_no_import`: only `pick()` and `agents()` may change in `build.py`, with no new import.
  Plans 4 and 6 narrow some of these first. A Verification Handler narrows them again for exactly this Task's edits, never removing one (plan 8 how).
- **Sequencing.** Plan 4 Task 4.5 edits the same docs and `pick()` (adds `/cross-prototype`). Plan 6 Task 6.7 adds the `deep-modules` row and edits `docs/workflow.md`. Both run before plan 8.


## How 
- `docs/images/calls.svg` gains a node "`/cross-design` · step 3, on your yes" under `/cross-plan`, drawn by `calls()` in `docs/images/build.py`. (user, step 4.4, DC1)
- `docs/principles.md`'s `## principle-deep-modules` section (written by plan 6 Task 6.7): its "What it does" and "What it asks of the agent" text are updated to the two push strengths (strong everywhere, very strong in `/cross-design`, experience wins). Its diagram `principle-deep-modules.svg` is kept unless it contradicts the new wording; if it does, it is redrawn with `build.py`. (user, step 4.4, DC2)
- Follow each doc's existing format and voice. Add a row or a line; never rewrite a row that exists. The `deep-modules` row in `docs/principles.md` is the only existing row that changes. (gap 7)
- Draw the diagram only through `build.py`: change `pick()` alone, add no import or class, then run `python3 docs/images/build.py` and commit the rebuilt `pick-a-skill.svg`. (gap 7)
- Quote the philosophy header in `docs/architecture.md` exactly as the skills use it (plan 8 `how`, gap 3), so the doc and the skills say the same sentence. (gap 4)
- **NN · Minimal edits.** In every doc, only the lines this Sub-plan names change or are added. **Verify by:** `git diff`.
- **NN · No installs.** **Verify by:** no dependency or lock file changes.

### How out of scope
- Shipping, retries and when to ask the user (Run Settings, ADR 0004).


## Context
- [scope] Tests at the seams are deferred (plan 8 `context`), so no doc describes them yet.


## Other Specs
- Plan 8: `plan/plan-8.md`.
- Plan 6 Task 6.7: `plan/plan-6/task-7.md` (writes the `deep-modules` row and section first).
- Plan 4 Task 4.5: `plan/plan-4/task-5.md` (adds `/cross-prototype` to the same docs and to `pick()` first).
