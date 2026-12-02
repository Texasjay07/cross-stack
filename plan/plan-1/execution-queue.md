| id | label        | covers                  | files    | waits-for | run by    | status      |
|----|--------------|-------------------------|----------|-----------|-----------|-------------|
| T1 | task         | Task 1.1                | Road Map |           | sub-agent | done        |
| V1 | verification | Checks of Task 1.1      |          | T1        | with T1   | done        |
| T4 | task         | Task 1.4                | Road Map |           | sub-agent | done        |
| V4 | verification | Checks of Task 1.4      |          | T4        | with T4   | done        |
| T2 | task         | Task 1.2                | Road Map | V1        | sub-agent | done        |
| V2 | verification | Checks of Task 1.2      |          | T2        | with T2   | done        |
| T3 | task         | Task 1.3                | Road Map | V2        | sub-agent | done        |
| V3 | verification | Checks of Task 1.3      |          | T3        | with T3   | done        |
| V5 | verification | every Task in the run   |          | V3, V4    | judge     | done        |
| E1 |              | ship the run            |          | V5        | sub-agent | done        |

Plan branch: `cross/plan-1`, started from `main`.

## Needs human

none open (V5 rerun in a clean worktree at the user's instruction, 2026-12-02).
