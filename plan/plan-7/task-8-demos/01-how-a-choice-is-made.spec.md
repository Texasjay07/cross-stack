# Spec: How an open choice is made

## Behaviors
- **Given** a choice the plan left open, **when** it is only naming, wording or order, **then** the option closest to the plan is picked and nothing is weighed.
- **Given** a choice the plan left open, **when** the item is itself an open decision, Undecided choices is hands-on, and a prototype verdict was saved during planning, **then** that verdict is reused.
- **Given** a choice the plan left open, **when** the item is itself an open decision, Undecided choices is hands-on, and no prototype verdict was saved, **then** <code>/cross-prototype</code> builds the options and the user picks.
- **Given** a choice the plan left open, **when** it changes behaviour or structure and depends on a fact outside the repo, **then** <code>/cross-research</code> finds the fact and <code>/weigh-options</code> decides.
- **Given** a choice the plan left open, **when** it changes behaviour or structure and there are several real ways to build it, **then** <code>arena</code> decides.
- **Given** a choice the plan left open, **when** it changes behaviour or structure and none of the above applies, **then** <code>/weigh-options</code> decides.

## Rules
- Every weighed choice (all paths but the first) is reported in the sub-agent's "Choices made" with the options, one line each on why it lost or won, and the winner marked as the smallest change that works; the PR's Tradeoffs shows it.
- With `Undecided choices` hands-on, the weighed options go to the user to pick instead of the run picking.
- `/best-options` is never called during a run.
- `/cross-research` and `/cross-prototype` are called at no other moment.

## Examples
| Input | Expected output |
|-------|-----------------|
| Plan leaves the YAML library open; maintenance status matters | `/cross-research` on maintenance, then `/weigh-options`; Tradeoffs lists 3 libraries |
| Two shapes for splitting `handle-task.md` | `arena`; Tradeoffs lists the shapes |
| Name of a helper | Closest to the plan; no Tradeoffs entry |

## Not shown in the demo
- How the prototype verdict saved during planning is found (`/cross-prototype`'s saved `prototypes/` folder, plan 4).
