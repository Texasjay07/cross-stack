# Spec: /cross-prototype flow, up to the build

## Behaviors
- **Given** a call with a demo, **when** the agent has proposed its options with a one-line reason for the number and the person says yes, **then** the demo fixes the what and the build starts, with only the how prototyped.
- **Given** a call with a demo, **when** the person does not say yes to the proposed options, **then** nothing is built and nothing is saved.
- **Given** a call with no demo, **when** /grill-what has defined the what and the person says yes to the proposed options, **then** the what is written into the prototype README and the build starts.
- **Given** a call with no demo, **when** /grill-what has defined the what but the person does not say yes to the proposed options, **then** nothing is built and nothing is saved.
- **Given** a call that references a demo, **when** that demo is missing or unclear, **then** it stops and asks which demo was meant, and builds nothing.

## Rules
- Anyone can start it: a person (`/cross-prototype <anything>`), `/grill-how`, `/grill-how-with-docs`, any skill or agent identifying itself with a `Caller:` line, and `/cross-execute`. Every caller follows the same flow; the caller does not change any path.
- Nothing is built before a person says yes, whoever called it. The ask-first message lists the approaches it proposes to build, says in one line why that number of options, and lets the person add or drop options.
- It finds out how the thing is typically built before proposing approaches when it is asked for options or the usual way is unknown. It does not call `/cross-research` while that skill's playbooks are empty.
- With a demo, the demo's what is never changed; a conflict with it is raised to the person, not resolved silently.
- With no demo, `/grill-what` runs first and its result is written into the prototype's README only.

## Examples
| Input | Expected output |
|-------|-----------------|
| `/cross-prototype how should the Plan View refresh when the plan file changes?` (no demo) | `/grill-what` runs; then: "2 options: polling and server-sent events (SSE) are the only two that fit `serve-plan.py` without a new dependency. Build them? (yes/no/change)" |
| `/grill-how` in cross-plan step 3, demo `plan/plan-5/demos/01-live-refresh.html` | Demo fixes the what; it asks before building options for how |
| Reference to `plan/plan-5/demos/09-missing.html` (does not exist) | "I can't find that demo; which did you mean?" and nothing is built |
| The person answers "not now" to the ask-first message | Nothing is built, nothing is saved |

## Not shown in the demo
- Who called it: every caller follows the same tree.
- The wording of the ask-first message, and how approaches are found (the "usual way" lookup).
- That an agent caller still gets a person's yes; the tree shows only "person says yes".
- The rule may change later so that agents can prototype and judge on their own (plan context `[future]`).
