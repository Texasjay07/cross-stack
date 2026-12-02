# Spec: 02 · Building one question's options

## Behaviors
- **Given** a foundation change, so a deep option is among the drafts and options that make a module shallower are attacked, **when** the filter has run and the recommendation is backed by evidence, **then** the user sees 3–4 options (never more than 5), the recommendation and one 'also considered' line.
- **Given** a foundation change, so a deep option is among the drafts and options that make a module shallower are attacked, **when** the recommendation has nothing behind it and the user says yes to research, **then** /cross-research runs first and the user sees 3–4 sourced options, the recommendation and one 'also considered' line.
- **Given** a foundation change, so a deep option is among the drafts and options that make a module shallower are attacked, **when** the recommendation has nothing behind it and the user says no to research, **then** the user sees 3–4 options with the recommendation marked as a guess, and one 'also considered' line.
- **Given** a question that is not a foundation change, **when** the filter has run and the recommendation is backed by evidence, **then** the user sees 3–4 options (never more than 5), the recommendation and one 'also considered' line.
- **Given** a question that is not a foundation change, **when** the recommendation has nothing behind it and the user says yes to research, **then** /cross-research runs first and the user sees 3–4 sourced options, the recommendation and one 'also considered' line.
- **Given** a question that is not a foundation change, **when** the recommendation has nothing behind it and the user says no to research, **then** the user sees 3–4 options with the recommendation marked as a guess, and one 'also considered' line.

## Rules
- Every option set at these 6 moments goes through the adversarial best-option filter: the demo menu (1.2), new demo ideas (1.3), grill-what questions with 3+ options, grill-how options, prototype approaches and the Task breakdown (4.1).
- The user sees 3–4 options, never more than 5, plus exactly one 'also considered: X (why dropped)' line.
- 🟡 Which options are 'best' is the agent's call, but it must consider: fit with the user's goal, why and past answers; distinct from each other; survives attack; fits the deep-modules ideal; feasible in this project.
- A foundation change is adding a module others call, changing what a module exposes, or moving behavior between modules. Editing the inside of one module is not.
- No 'deepens/shallows' tags are shown; the recommendation's reason mentions depth only when depth decided it.
- When depth clashes with the user's experience, experience wins and nothing is recorded.
- Research runs only on the user's yes.

## Examples
| Input | Expected output |
|-------|-----------------|
| demo menu with 8 drafted ideas | 3–4 ideas shown, plus 'Also considered: video of B (adds nothing B does not show)' |
| grill-how question: add a 3rd caller to a shallow helper vs fold it into one deep save() | the deep option is present; the recommendation favors it, reason: 'keeps save() as the only entry point' |

## Not shown in the demo
- How the filter calls /interrogate and /arena (how, decided in step 3).
- The deep-modules principle text (Matt Pocock's definitions, the deletion test).
