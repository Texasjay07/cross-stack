| id | label        | covers                                   | files    | waits-for | run by    | status      |
|----|--------------|------------------------------------------|----------|-----------|-----------|-------------|
| T1 | task         | Task 5.1                                 | Road Map |           | sub-agent | done        |
| V1 | verification | Checks of Task 5.1                       |          | T1        | with T1   | done        |
| T2 | task         | Task 5.2                                 | Road Map |           | sub-agent | done        |
| V2 | verification | Checks of Task 5.2                       |          | T2        | with T2   | done        |
| V3 | verification | every Task in the run                    |          | V1, V2    | judge     | done        |
| E1 |              | ship the run                             |          | V3        | sub-agent | done        |

Plan branch: `cross/plan-5`, started from `main`.

## Needs human

Both records below were answered by the user on 2026-12-02 (live-run Checks left to V3) and are closed.

### T1 · Task 5.1
- **Actionable Item:** none left: both scope playbooks are written (`cross/plan-5-task-1` at e86b9ee) and pass all 25 static Task 5.1 Checks.
- **Failed requirement:** Sub-plan 5.1 FV "Behaviour: plan 5's Evidence run (examples 1, 3, 4 and 5 narrow; example 2 broad) passes every shared rule" and the demo `01-narrow-vs-broad` beside a real report.
- **What the judge observed:** the Evidence-run Checks (`Example_ex1`…`ex6`, `Task1Demo`) refuse to read a report while any conjure playbook is empty (Task 5.2's files, not on this branch); no Evidence run exists; and the run only works from the checkout `~/.claude/skills/cross-research` points at (the project root), not from a worktree. No Check contradicts the plan; the judge says the conflict is in the plan: the item needs Task 5.2 while Task 5.1 has `depends-on: none`.
- **What was tried:** 1. Fixed two wording problems from the first verdict (e86b9ee): all static Checks pass. No further fix is possible inside the file scope.
- **What the sub-agent thinks is wrong:** the Behaviour item can only pass once both Tasks are merged and a real Evidence run is made from the project root.
- **What it needs from the user:** whether V1 may leave the Evidence-run Checks to the final verification V3 (then merge at e86b9ee), or Task 5.1 should wait for Task 5.2 and the Evidence run.

### T2 · Task 5.2
- **Actionable Item:** none left: all 7 conjure playbooks are written (`cross/plan-5-task-2` at 8fb608f) and pass all 37 static Task 5.2 Checks.
- **Failed requirement:** Sub-plan 5.2 FV "Behaviour: plan 5's Evidence run shows each used type in its agreed shape" and the demo `01-section-shapes.slides.html` beside real report sections.
- **What the judge observed:** `Example_ex1..ex6.test_<ex>_section_shapes` and `Task2Demo` fail because `scope-narrow.md` and `scope-broad.md` are empty on this branch and no Evidence run exists. No Check contradicts the plan.
- **What was tried:** 1. Fixed Output Shape and standards-Steps wording from the first verdict (8fb608f): all static Checks pass.
- **What the sub-agent thinks is wrong:** same as T1: the item needs Task 5.1 merged and an Evidence run.
- **What it needs from the user:** the same decision as T1.
