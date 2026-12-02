# Sub-plan: The deep-modules principle

**plan-id:** 6  ·  **task-id:** 6.1  ·  **Date:** 2026-12-02  ·  **Status:** approved
**depends-on:** none

## Goal
Write `principle-deep-modules`, a principle skill that holds Matt Pocock's deep-module definitions and tells an agent how to apply them to `how` decisions.

## Why
- **Why the user wants this:** Inherited from plan 6: the delta already shows what `how` must fill in; only the best options should reach the user; deep modules with tests at the seams are the architecture to keep for good; the user should not have to ask for breakdowns or for vague terms to be chased; a plan must not run before the plans it builds on are done.
- **Why this result:** Inherited from plan 6: a refused plan must leave no trace, because a half-started run would leave a mess for the real run later.
- **Why this approach:** Inherited from plan 6: rules live once in the principles with a reminder bullet per grill skill, because the vague-term rule already existed and never fired. See ADRs 0011 and 0012.

## Out of scope
- Wiring the principle into `/cross-plan` (Task 6.4) or `/best-options` (Task 6.3).
- Adapting Matt Pocock's `improve-codebase-architecture` or writing a `codebase-design` vocabulary skill (later plan).
- Verification at the seams (later plan).
- Any docs change, including `docs/principles.md` (Task 6.7).

## Permissions
- None beyond plan 6's `permissions`.


## Final State
`skills/principle-deep-modules/SKILL.md` exists, in the same shape and length as the other principles (frontmatter with `name`, `description`, `disable-model-invocation: true`; 3–4 short paragraphs).

### Final Verification
- Demo `plan/plan-6/task-1-demos/01-deep-modules.slides.html` (+ `.spec.md`): 4 slides: the principle's terms, deep vs shallow using this repo's own skills and the deletion test, Foundation Change yes/no cases, and what it makes an agent do. Playbook: `slides`.
- The principle defines a Deep Module (small interface hiding a lot of behavior), a Shallow Module (interface nearly as complex as what it hides), the deletion test, a Seam, and "the interface is the test surface", using the `GLOSSARY.md` terms exactly.
- It defines a Foundation Change as adding a module other code calls, changing what a module exposes, or moving behavior between modules, and says editing the inside of one module is not one.
- It says that for a Foundation Change the options include a deep one and the recommendation favors depth.
- It says that when depth clashes with the user's experience, experience wins and nothing is recorded.
- It says that skills, playbooks and principles count as modules in skill repos.
- It says that options carry no deepens/shallows tags, and a recommendation's reason mentions depth only when depth decided it.
- It says it does not apply to step 2 (Identify The Delta).
- **NN · Experience over depth.** (from plan 6) **Verify by:** the principle says so.


## Current Delta
- No principle covers deep modules or seams; `principle-foundational-thinking` and `principle-boundary-discipline` are different ideas. (gap 7)
- Matt Pocock's definitions exist only in `skills/third-party/matt_pocock/improve-codebase-architecture/SKILL.md`; his `codebase-design` vocabulary skill is missing.


## How 
- Write the definitions from `skills/third-party/matt_pocock/improve-codebase-architecture/SKILL.md` (deep vs shallow, the deletion test, seam, the interface is the test surface) in the repo's own words. (gap 7)
- Follow the shape of an existing principle such as `skills/principle-experience-first/SKILL.md`.
- **NN · Minimal edits.** In every existing file, only the lines this Sub-plan names change or are added; no other line changes. **Verify by:** `git diff` of each existing file shows only those lines.
- **NN · No machinery.** No hook, checklist or to-do enforcement is added, and new text avoids the words "checklist", "to-do" and "hook". **Verify by:** plan 2's machinery guard Checks still pass.
- **NN · No installs.** Nothing new is installed. **Verify by:** no dependency or lock file changes.

### How out of scope
- Shipping, retries and when to ask the user (Run Settings, ADR 0004).


## Context
- [architecture] The ideal applies to every `how` decision involving a Foundation Change, even small ones, when there is no clear best option.
- [later] Deep modules matter most for the Verification Layer (tests at the seams); that is a later plan.


## Other Specs
- Plan 6: `plan/plan-6.md`.
