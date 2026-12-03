# Spec: The deep-module push in cross-plan

## Behaviors
- **Given** a request whose delta has a Gap that is a Foundation Change, **when** step 3.1 starts, **then** step 0.4 asks "Gap N <adds or changes …>. Run `/cross-design` on it first? (yes/no)" once for that Gap, before plan 6's prototype offer (0.5).
- **Given** the user answers yes at 0.4, **when** `/cross-design` finishes, **then** the approved Design is at `plan/plan-<id>/design.md`, the plan's `how` links to it, and its decisions are `how` items tagged `(gap N)`.
- **Given** the user answers no at 0.4, **when** 3.1 continues, **then** no `/cross-design` runs, no `design.md` exists, and grill-how's options for that Gap include the deep option, listed first and recommended.
- **Given** a Gap that is not a Foundation Change, **when** 3.1 runs, **then** no `/cross-design` question is asked for it.
- **Given** the deep option would make the user's experience worse, **when** options are shown in 3.1, **then** the better-experience option is recommended and nothing is recorded about the clash.
- **Given** a request that is itself a Foundation Change, **when** step 1.2 shows the demo menu, **then** the menu includes a module-map demo.
- **Given** a Foundation Change, **when** step 1.4 builds `final verification`, **then** each new or changed module's interface is a rule in it.
- **Given** a plan with fixed interfaces, **when** step 3.2 runs, **then** `/grill-non-negotiables` gets those interfaces and the user is asked whether each must not change.
- **Given** `plan/plan-<id>/design.md` exists, **when** step 4.1 proposes Tasks, **then** the Tasks are cut along the Design's seams, each owning one module and its interface where possible.
- **Given** a proposed Task that adds a module only one caller uses, or whose interface is about as big as what it hides, **when** 4.3 shows the breakdown, **then** that Task is flagged to the user.
- **Given** two Tasks on either side of an interface the plan fixes, **when** 4.2 marks dependencies, **then** they may be parallel; a Task that changes the interface comes first.
- **Given** a Sub-plan written in 4.4, **when** its `how` is filled, **then** it names the interface its module exposes and the seam its Checks test.

## Rules
- The header line under `# Cross Plan` is exactly the one shared with Tasks 8.4 and 8.5.
- Only the lines shown on slides 2–7 change; section `## 2. Identify The Delta` is byte-identical.
- No existing step number changes; the only new number is `0.4` in 3.1.
- `/cross-design` runs only on the user's explicit yes.
- At most one line of "why deep" per recommendation.
- New text never contains "checklist", "to-do" or "hook".
- Terms match `GLOSSARY.md`: Module, Interface, Seam, Foundation Change, Design, Deep Module.

## Examples
| Input | Expected output |
|-------|-----------------|
| `/cross-plan "add login"` on an app with no auth module | 0.4 asks about the auth Gap; on yes, 4.1 proposes: auth module behind `signIn / signOut / currentUser`; login page uses `signIn` only; protected pages use `currentUser` only |
| Same, answered "no" at 0.4 | No `design.md`; grill-how lists the auth-module option first and recommends it in one line |
| `/cross-plan "fix a typo in grill-what"` | No 0.4 question; no line about depth, modules or seams in any step |
| `/cross-plan "add a helper two files call"` | 0.4 asks about it (every Foundation Change, however small) |
| `git diff skills/cross-plan/SKILL.md` after the Task | Only the header, 0.4, and the named lines in 1.2, 1.4, 3.1, 3.2, 4.1, 4.2, 4.4 and the Principles list |

## Not shown in the demo
- The exact final wording of each line (the slides are close to final but written during execution).
- How an agent decides a Gap is a Foundation Change beyond the `GLOSSARY.md` definition.
- What `/cross-design` does inside its session (plan 8 demo 01, Task 8.2).
- Whether 4.1's Checks are actually placed at seams by `/cross-verification` (deferred; plan 8 `context`).
