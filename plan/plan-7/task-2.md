# Sub-plan: Write /weigh-options

**plan-id:** 7  ·  **task-id:** 7.2  ·  **Date:** 2026-12-02  ·  **Status:** approved

**depends-on:** 

## Goal
A light, generic skill: one decision and a rubric in, 3 options scored, one picked, and a `chose X over Y, Z because …` line out, with no sub-agents.

## Why
- **Why the user wants this:** Inherited from plan 7: the user loves how pstack corrects problems and makes clean, minimal decisions; PRs are too big to review; the user keeps having to tell the chat about merges and stale branches.
- **Why this result:** Inherited from plan 7.
- **Why this approach:** Inherited from plan 7 (ADR 0015 for branches). Plan 7 runs before plan 9, needs a light decision tool, and plan 9 asked whether plan 7 would make one.

## Out of scope
- Calling it from cross-execute (Task 7.8).
- `/best-options` (plan 6).
- Docs (Task 7.9).

## Permissions
- None beyond plan 7's `permissions`.

## Final State
`skills/weigh-options/SKILL.md` exists and does what its demo shows; it names no cross skill, so plan 9 can reuse it.

### Final Verification
- Demo `plan/plan-7/task-2-demos/01-weigh-options.slides.html` (+ `.spec.md`): the flow, a worked example with a score table and the recorded line, where callers keep the record. Playbook: `slides`.
- Given a sample decision and rubric, a run of `/weigh-options` returns exactly 3 options that differ in approach, a score for every option on every rubric line, one pick, and one `chose … over …, … because …` line.
- With no rubric given, it uses the default rubric: smallest change, fits the plan, fits the existing code, easy to undo.
- The skill spawns no sub-agent and does no web research.

## Current Delta
- Gap 9: nothing light exists for weighing options; `/best-options` (plan 6) is heavy and plan 9's `/weigh-options` is not written.

## How
- One `SKILL.md`, in this repo's skill style (front matter, goal, steps).
- Follow plan 9's description: "Given a decision and a rubric, it writes 3 options, scores each one, picks one, and records 'chose X over Y, Z because …'".

### How out of scope
- Sub-agents, arenas or adversarial attacks (that is `/best-options` and `arena`).

## Context
- [plan 9] Plan 9 plans to reuse this skill for `/cross-verification`'s light decisions.

## Other Specs
- Plan 7's non-negotiables apply.
