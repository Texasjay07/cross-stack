# Spec: The fix ladder in the skill

## Behaviors
- **Given** a Judge verdict fails a Task's Check, **when** a Fix Attempt starts, **then** a fresh Execution Sub-agent makes it, briefed with that verdict, the attempt log so far and the Task Branch.
- **Given** attempt 1 fails, **when** attempt 2 is made, **then** it differs in cause or approach, and `interrogate` attacks it before the Judge runs; `blast-radius` also runs if the fix changes something other files use.
- **Given** attempts 1 and 2 failed, **when** attempt 3 is made, **then** the sub-agent first writes down and tests the premise both shared, then `architect` runs an `arena` redesign.
- **Given** any Fix Attempt, **when** its Judge reports a Check that passed before now fails, **then** the attempt is reverted.
- **Given** any Fix Attempt, **when** its Judge runs, **then** the verdict says whether the fix was reshaped only to fit a Check, with why; a yes counts as a failed attempt.
- **Given** any Judge run on a Task, **when** it ends, **then** its verdict is saved as `plan/plan-<id>/verdicts/<task-id>-attempt-<n>.md`, with the root cause in one line.
- **Given** every attempt failed, **when** the ladder ends, **then** the Task's PR is opened with the ❌ banner and the chat asks the user.
- **Given** a run is ending, **when** two or more Tasks' attempt files share a kind of root cause, **then** the Execution Agent runs `correct` once in its own entry and opens `<plan>.C  Make <mistake> impossible`.

## Rules
- The same rules apply to fixes of the final verification (`handle-verification.md`).
- The number of attempts is the `Fix attempts` Run Setting (default 3); with more than 3, extra attempts repeat rung 3 with a new premise.
- No Check is weakened; a Check that contradicts the plan goes to the user.

## Examples
| Input | Expected output |
|-------|-----------------|
| Planted reword-only fix | Verdict "reshaped? yes"; attempt 2 starts |
| Planted fix that breaks an earlier Check | Reverted; verdict names both Checks |
| Same root cause in 7.2 and 7.5 | One `.C` PR at the end |

## Not shown in the demo
- The models of interrogate's adversaries come from the user's pstack model rules.
