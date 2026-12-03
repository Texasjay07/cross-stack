# Sub-plan: Write /cross-design

**plan-id:** 8  ·  **task-id:** 8.2  ·  **Date:** 2026-12-02  ·  **Status:** approved

>Note: the `task id` has the form `<plan-id>.<n>`. The `status` options are the same as in `templates/plan.md`.

**depends-on:** 8.1


## Goal
Write `/cross-design`, the skill that pushes very strongly for deep modules on any big structural change. It has an audit mode for existing code and a design-first mode for new work, never changes code, and ends at an approved Design.

## Why
- **Why the user wants this:** Inherited from plan 8: deep modules with tests at the seams are the architecture to keep a codebase in for good. The user wants that at the root of every cross skill, pushing hard, not as a bolt-on. `/cross-design` is the skill dedicated to it, for a big change at any scale.
- **Why this result:** Inherited from plan 8: no reason given beyond the one above; global demos 01–04 were approved as shown.
- **Why this approach:** Inherited from plan 8: no reason given beyond ADR 0013 (smallest change inside a module, deep at the seams).

>Note: the `why` field is inherited from the plan's `why` field, plus any reasons specific to this `Task`.

## Out of scope
- The `/cross-design` offer inside `/cross-plan`, and Tasks following a Design's seams (Task 8.3).
- Any change to `principle-deep-modules` (Task 8.1) or to the docs (Task 8.6).
- Whether `/cross-verification` puts Checks at the seams a Design names (deferred: plan 8 `context`).
- Any change to `skills/third-party/matt_pocock/`.
- A separate `codebase-design` vocabulary skill.

## Permissions
- None beyond plan 8's `permissions`.

>Note: the `permissions` field holds the plan's `Permissions`, plus any rule that narrows them for this `Task`. A `Sub-plan` never allows what its plan forbids.


## Final State
`skills/cross-design/` holds `SKILL.md` and three playbooks: `audit.md`, `design-first.md` and `report.md`. Run in either mode, the skill behaves as global demo 01 and the two Task demos show. It goes from the call to a report or module map, then from the deep default to a saved Design, a recorded "no", or an offer of `/cross-plan`, and it never changes product code.

### Final Verification
- Demo `plan/plan-8/task-2-demos/01-cross-design-start.html` (+ `.spec.md`): decision tree from the call to the proposal. Existing code with or without a named area leads to an audit (temp HTML report, or "none found"). New work on an empty or existing project leads to a design-first map. 6 paths. Playbook: `decision-tree`.
- Demo `plan/plan-8/task-2-demos/02-cross-design-finish.html` (+ `.spec.md`): decision tree from the proposal to the end. It covers experience over depth, the "Going with …" deep default, the save location by caller, the offer of `/cross-plan`, and "no" with no reason, a lasting reason (ADR offered, yes or no) or a temporary reason. 8 paths. Playbook: `decision-tree`.
- Global demo `plan/plan-8/demos/01-cross-design-session.html` (+ `.spec.md`): the look of a session in both modes. Not rebuilt here; the skill must match it. Playbook: `interactive-prototype`.
- `skills/cross-design/SKILL.md` follows the cross-skill shape of `skills/cross-research/SKILL.md`: frontmatter (`name: cross-design`, a `description` with trigger phrases such as "design this", "architecture", "deepen", "shallow", "module map", and `disable-model-invocation: false`), then `## Goal`, `## Non-Negotiables`, `## Input`, `## Output`, numbered steps, and `## Principles`.
- The playbooks live at `skills/cross-design/playbooks/`. `audit.md` holds Pocock's explore steps (scope, hot spots, a fresh-context explorer, the deletion test). `design-first.md` holds the module map steps. `report.md` holds the HTML report layout, adapted from Pocock's `HTML-REPORT.md`. `SKILL.md` names which playbook each mode runs and does not repeat their steps.
- `SKILL.md` names `principle-deep-modules` and uses its vocabulary exactly: module, interface, depth, seam, adapter, leverage, locality, the deletion test, "the interface is the test surface", "one adapter = hypothetical seam, two = real".
- `SKILL.md` credits Matt Pocock's `improve-codebase-architecture` (MIT) as the source of the audit mode and the report.
- Proof case 13a: `/cross-design` on this repo with no direction reports at least one real shallow spot (for example the one-line `-with-docs` skills) with a before/after.
- **NN · Never changes product code.** After any run, the only files changed are a saved Design, `GLOSSARY.md` and an ADR the user said yes to. **Verify by:** `git status` after an audit run and a design-first run on this repo.
- **NN · No fake depth.** No module with a single caller is proposed just to look deep. **Verify by:** the runs above propose no single-caller module without a stated reason.
- **NN · No speeches.** At most one line of "why deep" per recommendation. **Verify by:** line count in the transcripts of the runs above.
- **NN · Experience over depth.** When the deep design makes the user's experience worse, the better experience is proposed and nothing is recorded. **Verify by:** demo 02 path 1, and `SKILL.md` says so.


## Current Delta
- `skills/cross-design/` is empty. (gap 5)
- The source is `skills/third-party/matt_pocock/improve-codebase-architecture/` (`SKILL.md` + `HTML-REPORT.md`). It has only an audit mode, is set to `disable-model-invocation: true`, calls a `codebase-design` vocabulary skill that is not in the repo, and calls `grilling` and `domain-modeling` (both present in `skills/`). Its report loads Tailwind and Mermaid from CDNs. (gap 5)
- No design-first mode exists anywhere, and no skill has the "no + one-line reason" rule, the save locations or the closing offer of `/cross-plan`. (gap 5)


## How 
- Build `/cross-design` in the cross-skill shape, with Pocock's skill as the source: `skills/cross-design/SKILL.md` (Goal, Non-Negotiables, numbered steps, Principles) and `skills/cross-design/playbooks/audit.md`, `design-first.md` and `report.md` (the last adapted from `HTML-REPORT.md`). Credit Pocock under his MIT licence. (gap 5)
- Vocabulary comes from `principle-deep-modules` and `GLOSSARY.md` (Module, Interface, Adapter, Leverage, Locality, Design, Deep Module, Shallow Module, Seam, Foundation Change). Never call a `codebase-design` skill. (gap 5)
- An audit that finds no real shallow spot says "none found" in chat and writes and saves nothing, not even an empty report. (user, step 4.4, D1)
- Design-first grills the user on the proposed map before "Approve", like the audit does on a picked candidate. (user, step 4.4, D2)
- The grilling on a picked candidate or a map uses `/grilling` and keeps `GLOSSARY.md` and the ADRs current with `/domain-modeling`, as in Pocock's step 3. (gap 5)
- The report is a single self-contained HTML file in the system temp folder: inline CSS and SVG, no CDN or other external request. (gap 5)
- The code-reading sub-agent uses the `how explorer` line of the pstack models rule, and the parent model when that line is missing. (gap 5)
- Save an approved Design to `plan/plan-<id>/design.md` (linked from the plan's `how`) when `/cross-plan` called `/cross-design`, and to `docs/design/<name>.md` when it ran on its own. (gap 5)
- Report badges: `Strong` / `Worth exploring` / `Speculative`. A saved Design has the sections module map, each module's interface, what it hides, tests at each seam, and options the user turned down with their reasons. (gap 5)
- `skills/cross-design/SKILL.md` has `disable-model-invocation: false`, so `/cross-plan` can call it with the Skill tool; it still runs only on the user's yes. (gap 5)
- Very strong push: the deep design is the default. Going shallow needs "no" plus a one-line reason. Only lasting reasons get an ADR offer, written only on yes. An audit candidate that contradicts an ADR appears only with the "contradicts ADR-00xx, but worth reopening because…" callout. (gap 5)
- **NN · Pocock's copy untouched.** `skills/third-party/matt_pocock/` is byte-for-byte unchanged. **Verify by:** file hashes before and after.
- **NN · Nothing installed, no internet.** No new package or lock file, and the report makes no external request. **Verify by:** the diff has no dependency files; `report.md` and any report it describes have no `http` reference.
- **NN · One principle.** No `codebase-design` skill is created. **Verify by:** `ls skills/`.

### How out of scope
- Shipping, retries and when to ask the user during a run (Run Settings, ADR 0004).
- Where `/cross-plan` asks about `/cross-design` (Task 8.3).


## Context
- [reference] Source: `skills/third-party/matt_pocock/improve-codebase-architecture/SKILL.md` and `HTML-REPORT.md`.
- [cross-design] Saying no to the deep option: every "no" needs a one-line reason; only lasting reasons become ADRs. The same holds when the user overrules the deletion test.
- [cross-design] An ADR that chose the shallow way is raised again only when the pain is real, marked "contradicts ADR-00xx, but worth reopening because…".
- [failure] Counts as failing: a module only one place uses is invented to look deep; depth beats the user's experience; a recommendation comes with a speech about depth.
- [examples] Proof case: `/cross-design` on this repo finds a real shallow spot and proposes a deepening with a before/after.
- [scope] Tests at the seams: deferred until the other plans being written are further along.


## Other Specs
- Plan 8: `plan/plan-8.md`.
- Global demo 01 and its spec: `plan/plan-8/demos/01-cross-design-session.html`, `.spec.md`.
- ADR 0013: `docs/adr/0013-smallest-change-inside-a-module-deep-at-the-seams.md`.
