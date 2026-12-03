# Sub-plan: Strengthen the principle

**plan-id:** 8  ·  **task-id:** 8.1  ·  **Date:** 2026-12-02  ·  **Status:** approved

>Note: the `task id` has the form `<plan-id>.<n>`. The `status` options are the same as in `templates/plan.md`.

**depends-on:** none (plan 8 itself waits for plans 4, 6 and 7 to be `done`; plan 6 Task 6.1 creates the file this Task extends)


## Goal
Extend plan 6's `skills/principle-deep-modules/SKILL.md` so that it carries Pocock's full vocabulary, the two push strengths (strong everywhere, very strong in `/cross-design`), experience over depth, the failure list, the ADR 0013 rule and a pointer to the future-skills rule. It stays the only principle on deep modules.

## Why
- **Why the user wants this:** Inherited from plan 8. Deep modules with tests at the seams are the architecture to keep a codebase in for good. Plan 6 adds the principle at only 4 moments and gently, and the user wants it at the root of every cross skill, pushing hard, not as a bolt-on.
- **Why this result:** Inherited from plan 8: demos 01–04 were approved as shown.
- **Why this approach:** Inherited from plan 8: ADR 0013 (smallest change inside a module, deep at the seams). The user asked to reuse plan 6's principle rather than create a second one.

## Out of scope
- Writing `/cross-design` (Task 8.2).
- Any edit to `cross-plan`, `cross-execute`, the grill skills, `cross-verification` or `cross-research` (Tasks 8.3–8.5).
- The "What every cross skill carries" section in `docs/architecture.md`, and every other docs change, including the `docs/principles.md` row (Task 8.6).
- `GLOSSARY.md`: its terms were already added during plan 8's grilling.
- A separate `codebase-design` skill: never created.
- Tests at the seams in `cross-verification` (deferred; see plan 8 `context`).

## Permissions
- None beyond plan 8's `permissions`.


## Final State
`skills/principle-deep-modules/SKILL.md` is still one short principle, in the same frontmatter shape as the others (`name`, `description`, `disable-model-invocation: true`). Read on its own, on any project, it tells an agent what a deep module is, how hard to push for one where, when to stop pushing, and what counts as failing.

### Final Verification
- Demo `plan/plan-8/task-1-demos/01-principle-strengthened.slides.html` (+ `.spec.md`): an 8-slide before/after of the principle. It covers plan 6's gentle version vs plan 8's, the full vocabulary with this repo's examples, strong vs very strong, experience wins, ADR 0013, the failure list, and the deletion test on the principle. Playbook: `slides`.
- **Vocabulary.** The principle uses these terms exactly as `GLOSSARY.md` defines them: Module, Interface, Deep Module, Shallow Module, Seam, Adapter, Leverage, Locality, Foundation Change. It also uses these phrases: "the deletion test", "the interface is the test surface", "one adapter = hypothetical seam, two = real".
- **Any project.** It names no path or file of this repo. It says that in a skill repo, skills, playbooks and principles count as modules.
- **Strong.** It says that in every cross skill except `/cross-design`, on a Foundation Change, the options include a deep option, listed first and recommended.
- **Very strong.** It says that in `/cross-design` the deep design is the stated default, and going shallow happens only after the user's "no" plus a one-line reason. Only a lasting reason is offered as an ADR.
- **Experience wins.** It says that when depth makes the user's experience worse, experience wins, and nothing is recorded about the clash. **NN · Experience over depth** (from plan 8). **Verify by:** the principle says so.
- **ADR 0013.** It says: smallest change that works inside one module; deep at a Foundation Change; an Execution Sub-agent that meets a Foundation Change its plan did not decide stops and asks the user.
- **Failure list.** It says these must never happen: a change that is not a Foundation Change gets a `/cross-design` offer or depth talk; a module with one caller is proposed just to look deep; depth beats the user's experience; a recommendation spends more than one line on why deep. **NN · No speeches**, **NN · No fake depth**, **NN · No depth talk on small changes** (from plan 8).
- **Scope kept.** It still says it does not apply to `cross-plan` step 2 (Identify The Delta), and that a change inside one module is not a Foundation Change.
- **Future skills.** One line points to the "What every cross skill carries" section of `docs/architecture.md`.
- **Short.** It is at most 6 short paragraphs, like the other principles.



## Current Delta
- `skills/principle-deep-modules/SKILL.md` is created by plan 6 Task 6.1 (not run yet). That version is gentle: it recommends depth only when depth decides, uses no tags, and holds only deep module, shallow module, the deletion test, seam, "the interface is the test surface" and Foundation Change. (gap 1)
- It lacks Interface, Adapter, Leverage, Locality and "one adapter = hypothetical seam, two = real", the two push strengths, the failure list, the ADR 0013 rule and the future-skills pointer. (gap 1)
- `GLOSSARY.md` already defines every term the principle needs (Module, Interface, Adapter, Leverage, Locality and Design were added during plan 8's grilling). (gap 1)



## How 
- Reuse plan 6's `principle-deep-modules` rather than create a second principle. (from initial request)
- Extend `skills/principle-deep-modules/SKILL.md`; never create a second principle. Add Pocock's full vocabulary (module, interface, depth, seam, adapter, leverage, locality, deletion test, "the interface is the test surface", "one adapter = hypothetical seam, two = real"), the two push strengths, experience over depth, the failure list (plan 8 Final Verification rule 12), the ADR 0013 rule, and one line pointing to the future-skills rule. No separate `codebase-design` skill. (gap 1)
- Use the `GLOSSARY.md` terms exactly. (gap 1)
- Write in the repo's own words from `skills/third-party/matt_pocock/improve-codebase-architecture/SKILL.md`; never copy that file or change it.
- **NN · One principle.** Exactly one principle defines Deep Module, and no `codebase-design` skill exists. **Verify by:** `ls skills/` and a grep of the principles.
- **NN · Pocock's copy untouched.** `skills/third-party/matt_pocock/` is byte-for-byte unchanged. **Verify by:** file hashes before and after.
- Remove plan 6's line saying a recommendation mentions depth only when depth decided it, and replace it with "deep option first, at most one line on why". Do not keep both. (user, step 4.4 Q-b)
- **NN · Minimal edits.** Plan 6's lines that still hold (definitions, Foundation Change, step 2 exclusion, experience wins) stay as they are. Only lines that conflict with the stronger push (for example "mention depth only when it decided") change, and new lines are added. **Verify by:** `git diff` of the file against plan 6's version.
- **NN · Nothing installed, no internet.** **Verify by:** no dependency or lock file changes.

### How out of scope
- Shipping, retries and when to ask the user (Run Settings, ADR 0004).
- Where the push is written into each skill's steps (Tasks 8.3–8.5).



## Context
- [scope] Plan 6 is read for background only; this plan does not edit plan 6.
- [failure] Counts as failing: a typo fix gets a design session; a module only one place uses is invented to look deep; depth beats the user's experience; a question comes with a speech about depth.
- [users] The user alone runs these skills for now; agents affected are `/cross-plan`, Execution Sub-agents and Verification Handlers.
- [scope] Tests at the seams: asked again once the other plans being written are further along.
- [reference] Source: `skills/third-party/matt_pocock/improve-codebase-architecture/SKILL.md`.



## Other Specs
- Plan 8: `plan/plan-8.md`.
- ADR 0013: `docs/adr/0013-smallest-change-inside-a-module-deep-at-the-seams.md`.
- Plan 6 Task 6.1: `plan/plan-6/task-1.md` (the version this Task extends).
