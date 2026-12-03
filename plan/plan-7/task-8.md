# Sub-plan: Decisions, research and prototypes

**plan-id:** 7  ·  **task-id:** 7.8  ·  **Date:** 2026-12-02  ·  **Status:** approved

**depends-on:** 7.2, 7.7

## Goal
Every open choice that changes behaviour or structure is made with `/weigh-options` or `arena` (with `/cross-research` or `/cross-prototype` at their one moment each) and reported with its options and reasons.

## Why
- **Why the user wants this:** Inherited from plan 7: the user loves how pstack corrects problems and makes clean, minimal, non-sloppy decisions, and cross-execute doesn't reach that quality.
- **Why this result:** Inherited from plan 7. Past fixes reworded or reshaped work to fit Checks (`7ccb077`, `b9f836b`, `74342c2`, `e1a5d3a`).
- **Why this approach:** Research found cross-execute needs research only for outside facts and prototypes only for open decisions when the user is already asked; every other moment is covered by arena or by the plan.

## Out of scope
- `/best-options` (never mid-run).
- Docs (Task 7.9).

## Permissions
- None beyond plan 7's `permissions`.

## Final State
`feature.md`, `prototype.md`, `refactoring.md`, `handle-task.md` and the `Undecided choices` Run Setting follow demo 7.8's tree; "Choices made" carries the options and reasons that the PR's Tradeoffs shows.

### Final Verification
- Demo `plan/plan-7/task-8-demos/01-how-a-choice-is-made.html` (+ `.spec.md`). Playbook: `decision-tree`.
- **NN · No heavy filter mid-run** (plan 7).
- `/cross-research` and `/cross-prototype` are named only at their moments in `skills/cross-execute` and `agents/`.

## Current Delta
- Gap 9: `Undecided choices` (hands-off) picks "the option closest to the plan" and logs it (`AGENT.md:37`); no PR shows options weighed.
- Gap 10: neither `/cross-research` nor `/cross-prototype` is mentioned; ADR 0010's reuse of a saved prototype verdict is not built.

## How
- The `Undecided choices` text in `AGENT.md` names `/weigh-options` as how an open choice is picked in hands-off, and shown to the user in hands-on.
- `prototype.md` first looks for a saved prototype verdict, then calls `/cross-prototype` when Undecided choices is hands-on.

### How out of scope
- Research or prototypes at any other moment.

## Context
- [research/prototype] The plan dependency on plans 4, 5 and 6 is the "only once finished" guard.

## Other Specs
- Plan 7's non-negotiables apply.
