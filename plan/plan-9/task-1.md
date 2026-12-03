# Sub-plan: `/weigh-options`

**plan-id:** 9  ·  **task-id:** 9.1  ·  **Date:** 2026-12-02  ·  **Status:** approved

>Note: the `task id` has the form `<plan-id>.<n>`. The `status` options are the same as in `templates/plan.md`.

**depends-on:** (none)

## Goal
Write `/weigh-options`, a light, generic skill that, given one decision and a rubric from its caller, writes exactly 3 options, scores each against the rubric, picks one and records why, with no sub-agents.

## Why
- **Why the user wants this:** Today there is no way to get a general understanding of what is going on inside the Verification Layer without reading piles of files, and the user wants more faith that the layer is well built: pstack-style option weighing for its decisions, and tests at the seams, because the Verification Layer is the testing.
- **Why this result:** It is "not a full-blown skill … just a simple skill from pstack that helps make the agent a little wiser about making decisions"; generic so other cross skills (plan 7's decisions among them) can reuse it.
- **Why this approach:** Two tiers (ADR 0014): `/best-options` spawns several agents per decision, which is too heavy for the small decisions inside a run.

## Out of scope
- Any caller's wiring (`/cross-verification` calls it in Task 9.4).
- Changing `/best-options`, `/arena` or `/interrogate`.

## Permissions
- Task 9.1: may add the link `~/.claude/skills/weigh-options → <project>/skills/weigh-options`, like the other cross skills' links there.
- Verification may open one test PR on GitHub only after asking the user first (plan).

## Final State
`skills/weigh-options/SKILL.md` exists and, followed by an agent for a decision and a rubric, produces 3 distinct options, a score per rubric test for each, one pick, and the record line in the place the caller names.

### Final Verification
- `plan/plan-9/task-1-demos/01-weigh-a-decision.slides.html` + `.spec.md`: one real decision ("how should a Check prove the Plan View shows a research report?") weighed step by step: the input, 3 options, the score table, the pick, the record line. *(slides)*
- **NN** · It always writes exactly 3 options, and every decision leaves `chose X over Y, Z because …` where the caller says. **Verify by:** follow the skill for the demo's decision and 2 other decisions; each output has 3 options and the line.
- The 3 options differ in approach (not only in a detail). **Verify by:** a fresh judge reads each output and names what makes each option different.
- It spawns no sub-agent and never asks the user. **Verify by:** the skill text contains no instruction to start an agent or ask the user; a run's transcript shows no Agent call.
- It works with any caller's rubric: given a rubric of 2 tests or of 6, it scores every test for every option. **Verify by:** run with both rubrics.
- Without a record location from the caller, it returns the record line to the caller.

## Current Delta
- No light weighing skill exists; `skills/` has `/arena` (fan-out, `disable-model-invocation: true`), `/interrogate` (attack a change) and, after plan 6, `/best-options` (options for the user). (plan Gap 8)

## How
- Each rubric test is scored 0 (fails it), 1 (partly) or 2 (meets it); the pick is the highest total; a tie goes to the option with the better score on the caller's last-listed test (the caller lists cost last), then to the first written.
- The record line is exactly `chose <X> over <Y>, <Z> because <the tests that decided it>`.
- The skill is model-invocable (no `disable-model-invocation`), so an agent can call it with the Skill tool.
- Two-tier decisions (from the plan's how): callers use it alone for light decisions, and after `/best-options` for big ones.
- **NN · pstack skills untouched** (plan how).

### How out of scope
- Which decisions a caller sends through it (each caller decides; `/cross-verification`'s list is in Task 9.4).

## Context
- [check-back] After plan 7 runs: did it create a light weighing skill that `/weigh-options` should become or reuse, and does its verification walkthrough overlap the Layer View?
- [pstack] The user is bringing pstack-style decision making into every place an agent decides; this skill is the light tier of that.

## Other Specs
- `GLOSSARY.md` term **Option Weighing**; ADR 0014.
