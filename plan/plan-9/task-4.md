# Sub-plan: `/cross-verification` v2 text

**plan-id:** 9  ·  **task-id:** 9.4  ·  **Date:** 2026-12-02  ·  **Status:** approved

>Note: the `task id` has the form `<plan-id>.<n>`. The `status` options are the same as in `templates/plan.md`.

**depends-on:** 9.1, 9.2

## Goal
Rewrite the parts of `/cross-verification` and its two playbooks that this plan changes, so every layer it builds weighs its decisions in two tiers, keeps a Seam Map, writes a Run Record, uses the fixed Coverage Map shape and meets the five "pretty good" rules.

## Why
- **Why the user wants this:** Today there is no way to get a general understanding of what is going on inside the Verification Layer without reading piles of files, and the user wants more faith that the layer is well built: pstack-style option weighing for its decisions, and tests at the seams, because the Verification Layer is the testing.
- **Why this result:** The five rules are what "pretty good" means; testing the seams is "really, really important" because the layer is the testing.
- **Why this approach:** ADRs 0013 and 0014.

## Out of scope
- This repo's own layer (the Verification Handler's layer work).
- `/maintain-verification-skill` wiring (a later plan).
- Rewriting existing Checks to test at seams.

## Permissions
- Verification may open one test PR on GitHub only after asking the user first (plan).

## Final State
`skills/cross-verification/SKILL.md`, `playbooks/from-scratch.md` and `playbooks/from-existing.md` instruct a Verification Handler to do everything below, and a run of the skill on a fixture plan produces a layer that does.

### Final Verification
- `plan/plan-9/task-4-demos/01-skill-flow.slides.html` + `.spec.md`: the skill's steps before and after, with where each tier of weighing, the Seam Map, the runner and the view come in. *(slides)*
- `plan/plan-9/demos/04-pretty-good.slides.html` + `.spec.md` (global): the five rules the layers it builds meet.
- Plan final verification items 4, 14–18 and the how NNs on `/weigh-options` records, no Check weakened, no row lost, Check names kept and core rules kept.
- Decisions: the layer's structure on a fresh project and the Seam Map go through `/best-options` then `/weigh-options`; how each Check reaches the code and how a disputed Check is fixed go through `/weigh-options`; each with the rubric "sits at a seam · catches the behavior breaking · survives a rename inside the module · cost to run"; each leaves its line in the Coverage Map's `Decisions` section. Playbook choice and batching stay fixed rules.
- Seam Map: built on the first run at `<verification home>/seam-map.md` (module · seam · how a Check reaches it · Checks), updated every run, following the project's `Design` when one exists.
- Runner: the Verification Handler adds a runner in the project's framework that writes the Run Record of `references/run-record.md`; the Coverage Map's commands use it.
- Coverage Maps use `references/coverage-map-shape.md`; a Check fails when a map does not match it.
- Every assertion message is a sentence naming what was expected and what was found; a missing tool or input is a "cannot run" error.
- From an existing layer: old Checks are brought up to plain-words messages and honest errors, never weakened and never renamed.
- The return summary gains: the command to open the Layer View, and the Seam Map's path.
- **NN** · The three core bullets ("Only the Verification Layer", "Red first", "Impartial judge") are unchanged word for word.

## Current Delta
- Plan Gaps 3, 5, 6, 8, 9: the skill names no pstack skill, no seam or module, no results file, no fixed map shape, no message rule.

## How
- Edit only the lines that conflict with this plan; keep the rest of the skill's text as it is (the user's standing rule to adapt existing text minimally).
- New text sits in the existing steps where possible: decisions in step 3 (playbooks) and step 5.2; the runner, Run Record and map shape in step 1 and the playbooks' setup steps; the Seam Map in the playbooks' "list every Check" step; the return additions in step 7. A new step only if a rule fits no existing one.
- Names `principle-deep-modules` (plan 6) for module and seam, and `/weigh-options` / `/best-options` by path, as the skill already does for bundled skills.
- Two-tier decisions, Seam Map, Run Record, Coverage Map shape, plain words, honest errors, backfill (from the plan's how).

### How out of scope
- The view and snapshot tools themselves (Tasks 9.2 and 9.3).

## Context
- [check-back] After plan 7 runs: did it create a light weighing skill that `/weigh-options` should become or reuse, and does its verification walkthrough overlap the Layer View?
- [reference] Plan 8 will define `/cross-design` and the `Design`; the Seam Map follows it once it exists.

## Other Specs
- ADRs 0005, 0013, 0014; glossary terms Seam Map, Run Record, Option Weighing.
