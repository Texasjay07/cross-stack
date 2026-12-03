# Spec: How a Check's state is decided

## Behaviors
- **Given** no project file changed after the last run, **when** a requirement has no Check, **then** it is shown ⬚ uncovered with the Coverage Map's reason.
- **Given** no project file changed after the last run, **when** a Check crashed, was skipped or never ran, **then** it is shown ◆ error, never pass.
- **Given** no project file changed after the last run, **when** a Check ran to the end and passed, **then** it is shown ✓ pass.
- **Given** no project file changed after the last run, **when** a Check ran and failed and the Task (or plan, for a plan-level Check) it checks is not done yet, **then** it is shown ○ expected red.
- **Given** no project file changed after the last run, **when** a Check ran and failed and its Task (or plan) is done, or it is a guard Check, **then** it is shown ✗ fail.
- **Given** project files changed after the last run, **when** a requirement has no Check, **then** it is shown ⬚ uncovered with the Coverage Map's reason, and the view shows the stale banner with every state faded.
- **Given** project files changed after the last run, **when** a Check crashed, was skipped or never ran, **then** it is shown ◆ error, never pass, and the view shows the stale banner with every state faded.
- **Given** project files changed after the last run, **when** a Check ran to the end and passed, **then** it is shown ✓ pass, and the view shows the stale banner with every state faded.
- **Given** project files changed after the last run, **when** a Check ran and failed and the Task (or plan, for a plan-level Check) it checks is not done yet, **then** it is shown ○ expected red, and the view shows the stale banner with every state faded.
- **Given** project files changed after the last run, **when** a Check ran and failed and its Task (or plan) is done, or it is a guard Check, **then** it is shown ✗ fail, and the view shows the stale banner with every state faded.

## Rules
- The questions are asked in this order, and the first answer that settles a state wins: Check exists → ran to the end → passed → work done.
- "Ran to the end" is false when the Check crashed, raised an error before reaching its assertions, was skipped, timed out, or was not part of the last run. Such a Check is ◆ error, never ✓ pass.
- "The work it checks is done" means: for a Task's Check, that Task's `status` is `done` in its Sub-plan; for a plan-level Check, the plan's `status` is `done`. A guard Check always counts as done, because what it guards is already true.
- A requirement's state is the worst state of its Checks (fail > error > uncovered > expected red > pass); an area's or feature's state is the worst state inside it.
- Stale is an overlay, not a sixth answer to "what happened": the state underneath stays visible, faded.
- "Changed after the last run" means a tracked or untracked project file outside the evidence folder differs from the moment the last run started.

## Examples
| Input | Expected output |
|-------|-----------------|
| Plan 5 Task 5.2 `status: draft`; `test_conjure_options_shape` fails | ○ expected red |
| Plan 5 Task 5.1 `status: done`; `test_ex2_broad_scope_word_cap` fails | ✗ fail |
| `test_guard_no_new_file_outside_the_research_agent_definition` fails | ✗ fail (guard) |
| Chrome missing; `test_plan_view_shows_research_report` stops before its assertions | ◆ error |
| Plan 5's Evidence run was not done, so `Example_ex3` Checks were not run | ◆ error |
| Plan 4 item "prototypes type removed" has no row in a Coverage Map | ⬚ uncovered |
| Any of the above, and `skills/cross-research/SKILL.md` was edited after the run | the same state, faded, under the stale banner |

## Not shown in the demo
- Where each input comes from: the Check list and requirements from the Coverage Maps, ran/passed from the last run's results, Task and plan `status` from the plan files, changed files from the project's files compared with the run's start.
- A requirement with several Checks in different states; the Rules give the worst-state order.
