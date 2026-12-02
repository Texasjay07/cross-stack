# Sub-plan: Write /best-options

**plan-id:** 6  ·  **task-id:** 6.3  ·  **Date:** 2026-12-02  ·  **Status:** approved
**depends-on:** 6.1

## Goal
Write `/best-options`, the Best-Option Filter: it drafts many options for a round's questions, attacks them with evidence, and returns 3–4 options per question (never more than 5) plus one "also considered" line.

## Why
- **Why the user wants this:** Inherited from plan 6: the delta already shows what `how` must fill in; only the best options should reach the user; deep modules with tests at the seams are the architecture to keep for good; the user should not have to ask for breakdowns or for vague terms to be chased; a plan must not run before the plans it builds on are done.
- **Why this result:** Inherited from plan 6: a refused plan must leave no trace, because a half-started run would leave a mess for the real run later.
- **Why this approach:** Inherited from plan 6: rules live once in the principles with a reminder bullet per grill skill, because the vague-term rule already existed and never fired. See ADRs 0011 and 0012.

## Out of scope
- Editing `skills/arena/` or `skills/interrogate/`.
- Adding the call lines in the callers (Tasks 6.2 and 6.4).
- Any docs change, including `docs/skill-catalogue.md` (Task 6.7).

## Permissions
- None beyond plan 6's `permissions`.


## Final State
`skills/best-options/SKILL.md` exists. A caller hands it one or more questions with their context and gets back, per question, 3–4 options, a recommendation, and one `Also considered: X (why dropped); Y (why dropped)` line.

### Final Verification
- Demo `plan/plan-6/task-3-demos/01-best-options-run.html` (+ `.spec.md`): A clickable run viewer: pick a request, step through Frame, Draft, Attack, Pick and What the user sees, with toggles for a missing models rule and a dropped drafter. Playbook: `interactive-prototype`.
- It frames a rubric of the 5 tests (fit with the user's goal, why and past answers; distinct; survives attack; fits `principle-deep-modules`; feasible), and 🟡 weighs them by the agent's judgment.
- It drafts with `/arena` Phases A–B, attacks `/interrogate`-style where a finding survives only with evidence (a quote from the plan or the user's answers, a codebase fact, or a probe), then picks and grafts with `/arena` Phases D–E, reading both files rather than calling them.
- It runs once per round for all of that round's questions.
- It takes models from the `arena runners` and `interrogate reviewers` lines, and runs on the parent model when the rule or a line is missing. When no other-family judge exists, it skips `/arena`'s Phase C and says so.
- It returns at most 5 options per question and exactly one `Also considered:` line; the attack evidence stays in its own report, not in what the user sees.
- Demo `plan/plan-6/demos/02-option-building.html` matches its behavior.
- **NN · At most 5 options.** **NN · Works without the models rule.** **NN · `/arena` and `/interrogate` untouched.** (from plan 6)


## Current Delta
- No skill filters options adversarially. (gap 5)
- `/arena` has `disable-model-invocation: true`; `/interrogate` keeps only findings proven by a run. Neither is shaped for a question's options.
- `/arena` falls back to Cursor model names when the models rule is missing; those do not exist in Claude Code.


## How 
- Follows ADR 0011. (gap 5)
- File at `skills/best-options/SKILL.md`, the same shape as the other skills.
- Call labels mirror `/cross-prototype`'s: `Caller:`, `Request:` (the questions), `Context:` (paths to the plan and answers so far).
- **NN · Minimal edits.** In every existing file, only the lines this Sub-plan names change or are added; no other line changes. **Verify by:** `git diff` of each existing file shows only those lines.
- **NN · No machinery.** No hook, checklist or to-do enforcement is added, and new text avoids the words "checklist", "to-do" and "hook". **Verify by:** plan 2's machinery guard Checks still pass.
- **NN · No installs.** Nothing new is installed. **Verify by:** no dependency or lock file changes.

### How out of scope
- Shipping, retries and when to ask the user (Run Settings, ADR 0004).


## Context
- [filter] There are endless possible options; only the best and most relevant should reach the user (the user's example: demo ideas).
- [filter] The user does not want a wait-time limit or a "you may get stuck on" line.


## Other Specs
- Plan 6: `plan/plan-6.md`.
