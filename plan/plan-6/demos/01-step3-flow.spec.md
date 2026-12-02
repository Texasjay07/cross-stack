# Spec: 01 · Step 3.1: the delta guides grill-how, prototypes come first

## Behaviors
- **Given** the delta's gaps are on the checklist and no big how choice needs a prototype, **when** the grill-how-with-docs rounds have addressed every gap, **then** step 3.1 may end and step 3.2 starts.
- **Given** the delta's gaps are on the checklist and no big how choice needs a prototype, **when** a gap has not been addressed by any decision yet, **then** grill-how asks about that gap and step 3.1 cannot end.
- **Given** a big how choice that a running prototype could settle, **when** the user says yes, /cross-prototype builds 2–3 ways (one of them deep if it is a foundation change), the user picks one and every gap is then addressed, **then** the pick goes into how and step 3.1 may end.
- **Given** a big how choice that a running prototype could settle, **when** the user says yes and picks a prototype, but a gap is still unaddressed after the grill-how rounds, **then** grill-how asks about that gap and step 3.1 cannot end.
- **Given** a big how choice that a running prototype could settle, **when** the user says no to the prototype and the grill-how rounds address every gap, **then** nothing is built and step 3.1 may end.
- **Given** a big how choice that a running prototype could settle, **when** the user says no to the prototype and a gap is still unaddressed, **then** nothing is built, grill-how asks about that gap and step 3.1 cannot end.

## Rules
- Step 3.1 runs `/grill-how-with-docs`, never `/grill-how`.
- The delta's gaps guide where grill-how starts, but do not set its agenda: it may merge gaps, ask broader questions (for example when the plan starts from scratch) or follow other threads.
- Step 3.1 cannot end while any gap in `current delta` has no decision addressing it.
- `/cross-prototype` builds only after the user's yes.

## Examples
| Input | Expected output |
|-------|-----------------|
| plan 5's delta with 5 gaps, re-run through 3.1 | the opening questions each name a gap, e.g. 'Gap: plan-1 guard blocks change: relax the old test, or replace it?'; 3.1 ends only once all 5 gaps have a decision |
| a plan that starts from scratch (one huge gap) | grill-how opens with broad shape questions, not one question per sub-gap; the gap is ticked once decisions cover it |

## Not shown in the demo
- How the agent judges which how choice is 'big' enough to offer a prototype: left to the agent.
- The inside of a grill-how round: see trees 02 and 03.
- `/cross-prototype`'s own steps (plan 4).
