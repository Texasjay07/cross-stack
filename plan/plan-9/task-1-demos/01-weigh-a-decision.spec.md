# Spec: Weighing one decision

## Behaviors
- **Given** a decision and a rubric of N tests, **when** `/weigh-options` runs, **then** it writes exactly 3 options that differ in approach, and scores every option on every test with 0, 1 or 2.
- **Given** the scores, **when** it picks, **then** it picks the highest total; a tie goes to the better score on the caller's last-listed test, then to the first option written.
- **Given** the caller names where to record, **when** it picks, **then** it writes `chose <X> over <Y>, <Z> because <the tests that decided it>` there.
- **Given** the caller names no place, **when** it picks, **then** it returns that line to the caller.

## Rules
- Exactly 3 options; never 2, never 4.
- No sub-agent is started and the user is never asked.
- Any number of rubric tests works (at least 1).
- The skill can be called by an agent with the Skill tool.

## Examples
| Input | Expected output |
|-------|-----------------|
| Demo's decision, rubric of 4 (cost last) | A 2 · B 6 · C 7 → C, line naming C over B, A |
| Rubric of 2 tests: "catches the break", "cost" | 3 options × 2 scores; pick by total |
| Tie B 6, C 6; B scores 2 on cost, C 1 | B |

## Not shown in the demo
- How a caller turns its own principles into a rubric (each caller's job).
