# Execution Queue: plan 2

| id | label        | covers                                                                 | files                       | waits-for          | run by    | status  |
|----|--------------|------------------------------------------------------------------------|-----------------------------|--------------------|-----------|---------|
| T1 | task         | Task 2.1                                                               | Road Map                    |                    | sub-agent | done |
| V1 | verification | Checks of Task 2.1                                                     |                             | T1                 | with T1   | done |
| T2 | task         | Task 2.2                                                               | Road Map                    |                    | sub-agent | done |
| V2 | verification | Checks of Task 2.2                                                     |                             | T2                 | with T2   | done |
| T3 | task         | Task 2.3                                                               | Road Map                    | V1                 | sub-agent | done |
| V3 | verification | Checks of Task 2.3                                                     |                             | T3                 | with T3   | done |
| T4 | task         | Task 2.4                                                               | Road Map                    | V1, V2             | sub-agent | done |
| V4 | verification | Checks of Task 2.4                                                     |                             | T4                 | with T4   | done |
| P1 | plan         | plan `How`: "Research stand-in: `general-purpose` sub-agents doing web research, until `/cross-research` exists" | `skills/grill-what/SKILL.md` | V3 | sub-agent | skipped |
| V5 | verification | the whole layer after P1                                               |                             | P1                 | with P1   | skipped |
| T5 | task         | Task 2.5                                                               | Road Map                    | V1, V3, V4     | sub-agent | done |
| V6 | verification | Checks of Task 2.5                                                     |                             | T5                 | with T5   | done |
| V7 | verification | every Task in the run                                                  |                             | V6                 | judge     | done |
| E1 |              | ship the run                                                           |                             | V7                 | sub-agent | done |

Plan branch: `cross/plan-2`, started from `main`.

## Needs human

None open. T1 and T2 resolved 2026-12-02: the user merged PRs #1 and #2 (merging #1 is the user's approval of the six principle texts). T3 and T4 resolved 2026-12-02: the user merged PRs #3 and #4.

P1 and V5 skipped 2026-12-02: the plan `How` item "Research stand-in" is already met by Task 2.4's Non-Negotiable in `skills/cross-plan/SKILL.md` line 25 ("Until `/cross-research` exists, research is a `general-purpose` sub-agent doing web research."); V4's judge found `test_research_stand_in_is_a_web_research_sub_agent` passing. V5 removed from T5's `waits-for`.


T5 resolved 2026-12-02: the user merged PR #5 (also approving the 11 docs entries and the 11 SVGs).
