# Spec: Contents of the two worked samples

## Behaviors
**Sample 1:** `plan/plan-3/task-3-demos/01-cross-plan-revision-loop.html` + `.spec.md`. A decision tree of `skills/cross-plan/SKILL.md` step 1.3, with exactly these 2 behaviors:
- **Given** the demos from step 1.2 have been shown, **when** the user says they are satisfied, **then** cross-plan moves on to step 1.4.
- **Given** the demos from step 1.2 have been shown, **when** the user says they are not satisfied, **then** cross-plan asks what they want changed, asks what does not reflect the intended final state, runs `/grill-what` on both answers, adds any reasons to "why this result", updates the demo, shows it again and repeats from step 1.

**Sample 2:** `plan/plan-3/task-3-demos/02-task-agent-loop.html` + `.spec.md`. A behavior tree of a Task-running agent loop, with exactly these 4 behaviors:
- **Given** no Tasks are left in the queue, **when** the agent ticks, **then** the loop stops.
- **Given** a Task is left, **when** it runs and verification passes, **then** the agent marks it done and repeats with the next Task.
- **Given** a Task is left and has been retried fewer than 2 times, **when** verification fails, **then** the agent retries the Task.
- **Given** a Task is left and has already been retried 2 times, **when** verification fails, **then** the agent asks the user.

## Rules
- Sample 1's tree, from root to leaves: question "Is the user satisfied with the demos?". On `yes`: outcome "Go to step 1.4". On `no`: actions "Ask what they want changed" → "Ask what does not reflect the final state" → "Run /grill-what on both answers" → "Add reasons to 'why this result'" → "Update the demo" → "Show the updated demo", then outcome "↺ Repeat from step 1". Every step-1.3 action appears once, in the order `SKILL.md` gives, and nothing appears that step 1.3 lacks.
- Sample 2's tree: Repeat → Sequence [condition "Tasks left in the queue?", action "Pick next Task", action "Run the Task", Fallback [Sequence [condition "Verification passes?", action "Mark Task done"], Sequence [condition "Retried fewer than 2 times?", action "Retry the Task"], action "Ask the user"]]. Its `onFailure` text is "Loop stops: all Tasks are done." It is illustrative and need not match `/cross-execute`.
- Both samples are made by following `skills/cross-plan/playbooks-demos/decision-tree.md` step by step: each is a copy of the template with only the data block changed. The counter shows `✓`, and every path was walked with no page errors.
- Each sample's `.spec.md` holds the behaviors above word for word, matching its data block.
- If following the playbook or template shows a problem, the agent stops and reports it. It does not patch the playbook or template in this Task.
- The user approves both samples.

## Examples
| Input | Expected output |
|-------|-----------------|
| Sample 1, walk `no` | Path through all 6 actions to "↺ Repeat from step 1"; behavior 2 highlighted |
| Sample 2, walk yes / no / yes | Outcome "Retry the Task, then ↺ repeat with the next tick." |
| Sample 2 at a 1280px window | Node text 11px; only the tree area scrolls sideways |

## Not shown in the demo
- n/a (this spec is the demo). The look of both samples is the approved global prototype `plan/plan-3/demos/01-decision-tree-demo.html`.
