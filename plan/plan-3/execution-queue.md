| id | label        | covers                                 | files    | waits-for | run by    | status  |
|----|--------------|----------------------------------------|----------|-----------|-----------|---------|
| T1 | task         | Task 3.1                               | Road Map |           | sub-agent | done |
| V1 | verification | Checks of Task 3.1                     |          | T1        | with T1   | done |
| T2 | task         | Task 3.2                               | Road Map | V1        | sub-agent | done |
| V2 | verification | Checks of Task 3.2                     |          | T2        | with T2   | done |
| T3 | task         | Task 3.3                               | Road Map | V2        | sub-agent | done |
| V3 | verification | Checks of Task 3.3                     |          | T3        | with T3   | done |
| V4 | verification | every Task in the run                  |          | V3        | judge     | done |
| E1 |              | ship the run                           |          | V4        | sub-agent | done |

Plan branch: `cross/plan-3`, started from `main`.





