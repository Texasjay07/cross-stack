# Sub-plan: Grill skills handle answers

**plan-id:** 6  ·  **task-id:** 6.2  ·  **Date:** 2026-12-02  ·  **Status:** approved
**depends-on:** 6.3

## Goal
Make the grill skills split too-broad questions, re-ask after research when background is missing, chase every vague term the user uses, offer research when a recommendation is a guess, and send option sets through `/best-options`.

## Why
- **Why the user wants this:** Inherited from plan 6: the delta already shows what `how` must fill in; only the best options should reach the user; deep modules with tests at the seams are the architecture to keep for good; the user should not have to ask for breakdowns or for vague terms to be chased; a plan must not run before the plans it builds on are done.
- **Why this result:** Inherited from plan 6: a refused plan must leave no trace, because a half-started run would leave a mess for the real run later.
- **Why this approach:** Inherited from plan 6: rules live once in the principles with a reminder bullet per grill skill, because the vague-term rule already existed and never fired. See ADRs 0011 and 0012.

## Out of scope
- Editing `grill-what-with-docs` or `grill-how-with-docs`: they only call `grill-what`/`grill-how` and inherit the change.
- The `/cross-prototype` offer in `grill-how` (plan 4, Task 4.2).

## Permissions
- None beyond plan 6's `permissions`.


## Final State
The rules live once in `principle-clarify-first` and `principle-get-specific`; `grill-what`, `grill-how` and `grill-non-negotiables` each carry one short Non-Negotiable bullet pointing at them and a line that sends option sets through `/best-options`; `grill-how` names its principles.

### Final Verification
- Demo `plan/plan-6/task-2-demos/01-grill-lines.slides.html` (+ `.spec.md`): 4 slides: the exact added and edited lines in the two principles and the three grill skills, before and after. Playbook: `slides`.
- `principle-clarify-first` says: when an answer is too broad or vague, the next round splits the question into 2–4 smaller ones without being asked; when "not sure" comes from missing background, offer research or explain, then ask the same question again.
- `principle-clarify-first` says: when a recommendation has no evidence behind it, ask "I'm guessing here; want me to research this first?" before showing it, and on no, show it marked `(a guess: nothing researched)`.
- `principle-get-specific`'s trigger covers any term the user uses, about `what` or `how`, not only a want.
- `grill-what`, `grill-how` and `grill-non-negotiables` each have exactly one new Non-Negotiable bullet that points at these principle rules.
- `grill-what`, `grill-how` and `grill-non-negotiables` each send a round's option sets through `/best-options` (once per round, also outside `/cross-plan`).
- `grill-how` gains a `**Principles:**` line naming at least `principle-clarify-first` and `principle-get-specific`.
- Demo `plan/plan-6/demos/03-answer-handling.html`: every one of its 6 paths is described by the changed text.
- **NN · Only on a yes.** Research never runs without the user's yes. **Verify by:** the wording.


## Current Delta
- None of the 5 grill skills says to split a too-broad question, re-ask after research, or chase the user's own vague terms. (gap 6)
- `principle-get-specific` triggers on "a want with a vague word", so a how term such as "deep, not shallow" never fired it. (gap 6)
- Nothing offers research when a recommendation has no evidence. (gap 4)
- `grill-how` names no principles. Plan 2's guard allows it to gain only `Principles:` lines, so that guard must be narrowed (Verification Handler).


## How 
- Add the split, re-ask and guessing rules as sentences in `principle-clarify-first`; widen `principle-get-specific`'s description and trigger sentence; add one Non-Negotiable bullet in each grill skill pointing at them. (gap 4, gap 6)
- Add the `/best-options` call line once in each of `grill-what`, `grill-how` and `grill-non-negotiables`. (gap 5)
- Wording: research offer `I'm guessing here; want me to research this first? (yes/no)`; guess marking `(a guess: nothing researched)`.
- **NN · Minimal edits.** In every existing file, only the lines this Sub-plan names change or are added; no other line changes. **Verify by:** `git diff` of each existing file shows only those lines.
- **NN · No machinery.** No hook, checklist or to-do enforcement is added, and new text avoids the words "checklist", "to-do" and "hook". **Verify by:** plan 2's machinery guard Checks still pass.
- **NN · No installs.** Nothing new is installed. **Verify by:** no dependency or lock file changes.

### How out of scope
- Shipping, retries and when to ask the user (Run Settings, ADR 0004).


## Context
- [grilling] The user's complaint: questions were too broad and the user's own vague terms ("deep, not shallow") never got a follow-up.
- [grilling] "Not sure" can mean missing background: then research, and ask the same question again, rather than splitting.


## Other Specs
- Plan 6: `plan/plan-6.md`.
