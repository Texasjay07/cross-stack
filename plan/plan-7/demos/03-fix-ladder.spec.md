# Spec: How a failing Check gets fixed

## Behaviors
- **Given** a Check the Judge found failing, **when** the root cause shows the Check contradicts the plan, **then** the run stops and asks the user, and changes nothing just to make the Check match.
- **Given** a Check the Judge found failing, **when** attempt 1 (the smallest fix, applied to every copy of the fault) passes and no earlier passing Check fails, **then** the fix is kept and the PR names the root cause.
- **Given** a Check the Judge found failing, **when** attempt 1 fails or breaks an earlier passing Check, **then** it is reverted, attempt 2 is a different fix checked by interrogate (and blast-radius if it touches shared code), and if that passes with nothing re-broken it is kept.
- **Given** a Check the Judge found failing, **when** attempts 1 and 2 both fail, **then** both are reverted, the shared premise is written down and tested, architect runs an arena redesign, and if that passes with nothing re-broken it is kept.
- **Given** a Check the Judge found failing, **when** all three attempts fail, **then** the last one is reverted, the Task's PR is still opened marked ❌ with the failing Checks and options, and the run asks the user (needs-human).

## Rules
- Every attempt fixes every copy of the same fault, not only the place the Check hit.
- A fix is kept only if its Check passes **and** no Check that passed before now fails; otherwise it is reverted before the next attempt.
- Nothing is reworded or reshaped only so that a Check matches. A Check that seems wrong goes to the user.
- No Check is ever weakened.
- Each attempt is different from the ones before it; attempt 3 first writes down the premise attempts 1 and 2 shared, and tests it.
- Effort goes up one rung at a time: attempt 1 adds no extra agents, attempt 2 adds interrogate (and blast-radius only if shared code is touched), attempt 3 adds architect with arena.
- Every kept fix's PR has a Fixes section naming the root cause and every attempt (demo 01, Task 7.4).
- At the end of a run, if the same kind of mistake was fixed in two or more Tasks, `correct` runs once to make it impossible (a lint rule, type, test or structure).

## Examples
| Input | Expected output |
|-------|-----------------|
| A Check fails because a sentence lacks a required clause | Attempt 1 adds the clause; kept; PR names "clause missing" as root cause |
| A Check reads only the first `for` loop; the fix adds a second, duplicate loop in front so it matches (like `7ccb077`) | Not allowed: it reshapes code to fit the Check. Either the real loop is fixed, or the run asks the user |
| Attempt 1 passes its Check but breaks an earlier one | Attempt 1 reverted; attempt 2 with interrogate |
| The same "missing clause" fault fixed in 7.2 and 7.5 | `correct` runs once at the end of the run |

## Not shown in the demo
- How root causes are found (`why` for regressions, reproduction and binary search otherwise).
- The end-of-run `correct` step (it is not part of one fix).
- The number of attempts follows the `Fix attempts` Run Setting (default 3); the tree shows the default.
- Who makes each attempt and what each costs (decided in the `how` step).
