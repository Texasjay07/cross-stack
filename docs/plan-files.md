# What ends up on disk

Everything the stack writes lives in the project you are changing, never in this repo. This page shows each file, who writes it and whether you need to read it.

## The folders

```
your-project/
├── plan/
│   ├── plan-7.md                         the plan                                  ★ you approve this
│   └── plan-7/
│       ├── demos/                        demos of the finished result              ★ you approve these
│       │   ├── 01-week-view.html
│       │   └── 01-week-view.spec.md      what the demo cannot show
│       ├── task-1.md                     the Sub-plan of Task 7.1                  ★ you approve this
│       ├── task-1-demos/                 that Task's own demos                     ★ you approve these
│       ├── task-2.md
│       ├── task-2-demos/
│       ├── execution-queue.md            what the run will do, and how far it is   ☆ worth watching
│       ├── verdicts/                     what each Judge found                     ☆ read when stuck
│       │   ├── baseline.md               which Checks passed before any work
│       │   └── V1.md
│       ├── verification-layer-paths.txt  where the Checks are, for the hook
│       └── file-scopes/                  which files each running entry may edit, for the hook
├── test/  (or wherever the project keeps tests)
│   ├── plan-7-coverage.md                the Coverage Map: which Check proves which requirement
│   ├── ...the Checks...
│   └── evidence/                         the output of the latest run of each Check   ☆ read when stuck
└── .cross-worktrees/                     one private copy of the project per running Task
```

★ you read and approve it. ☆ useful to look at. Everything else is bookkeeping for the agents.

`.cross-worktrees/` and the evidence folder are hidden from git. The plan files, the verdicts and the Checks are committed on the Plan Branch and arrive in the pull request. The queue file and `file-scopes/` are never committed.

## Who writes what

```mermaid
flowchart LR
    subgraph P ["/cross-plan, with you"]
        P1["plan-7.md"]
        P2["Sub-plans: task-1.md, task-2.md ..."]
        P3["Demos and their spec files"]
    end

    subgraph V ["Verification Handler, at the start of a run"]
        V1["The Checks"]
        V2["Coverage Map"]
        V3["Evidence of each Check run"]
    end

    subgraph X ["Execution Agent, during a run"]
        X1["execution-queue.md"]
        X2["verdicts/"]
        X3["verification-layer-paths.txt and file-scopes/"]
        X4["Statuses and the road map evolution log inside plan-7.md"]
    end

    subgraph S ["Execution Sub-agents, one per Task"]
        S1["Your product code, on a Task Branch"]
    end

    P3 --> V1
    P1 --> V1
    P2 --> V1
    P1 --> X1
    P2 --> S1
    V1 --> X2
    X2 --> S1
```

Arrows mean "is built from". Two things are worth noticing:

- **The Checks are built from the plan and the demos, never from the code.** They exist, and fail, before any product code is written.
- **Product code is built from the Sub-plan and from verdicts.** The agent writing it never opens the Checks, the Coverage Map or the evidence.

## How one requirement travels

Take one thing you asked for during planning: *"an empty week shows the message 'Nothing planned this week'."*

```mermaid
flowchart TD
    A["You say it in the interview"] --> B["It appears in a demo you approve,<br/>or as a row in that demo's spec file"]
    B --> C["It is listed under Final Verification<br/>in the plan and in the Sub-plan of Task 7.3"]
    C --> D["A Verification Handler writes a Check for it"]
    D --> E["The Check is run and fails,<br/>because the message does not exist yet"]
    E --> F["The Coverage Map records: this requirement, this Check, this evidence folder"]
    F --> G["A Sub-agent builds Task 7.3 from the Sub-plan, without seeing the Check"]
    G --> H{"A Judge runs the Check"}
    H -- "fails" --> I["The verdict names the cause in the code.<br/>The Sub-agent fixes it"]
    I --> H
    H -- "passes" --> J["Task 7.3 merges into the Plan Branch"]
    J --> K["The final Judge runs it once more with everything merged"]
    K --> L["The pull request reports the result and points to the evidence"]
```

If a requirement has no Check, the Coverage Map says so with a reason, and the run reports it.

## Reading the plan file

| Section | What it holds | Written in |
|---|---|---|
| Goal | One sentence to one paragraph on what will be accomplished | Step 1.1 |
| Why | Why you want it, why this result, why this approach | Steps 1 and 3 |
| Out of scope | What the plan deliberately does not cover | Any step |
| Permissions | Hard rules about how the code may be edited, in your words | Step 5 |
| Final State | A description of the finished result | Step 1.4 |
| Final Verification | Every demo, rule and spec that must hold | Steps 1.4 and 3.2 |
| Current Delta | The gap between the code today and the final state | Step 2 |
| How | The directions you gave for building it | Step 3 |
| Road Map | One row per Task: its Sub-plan, the files it may touch, what it waits for | Step 4.5 |
| Road map evolution | A dated log of what a run did and changed | During execution |

A Sub-plan has the same sections for one Task, except the Road Map. A Task's file scope is written only in the plan's Road Map.

## Reading the Execution Queue

```md
| id | label        | covers                | files    | waits-for | run by    | status  |
|----|--------------|-----------------------|----------|-----------|-----------|---------|
| T1 | task         | Task 7.1              | Road Map |           | sub-agent | done    |
| V1 | verification | Checks of Task 7.1    |          | T1        | with T1   | done    |
| T2 | task         | Task 7.2              | Road Map |           | sub-agent | running |
| V2 | verification | Checks of Task 7.2    |          | T2        | with T2   | running |
| T3 | task         | Task 7.3              | Road Map | V1, V2    | sub-agent | pending |
| V3 | verification | Checks of Task 7.3    |          | T3        | with T3   | pending |
| V4 | verification | every Task in the run |          | V3        | judge     | pending |
| E1 |              | ship the run          |          | V4        | sub-agent | pending |
```

- `T` is a Task, `V` a verification, `P` work the plan asks for outside any Task, `E` anything else, such as shipping.
- An entry starts as soon as everything in its `waits-for` is `done`.
- `with T1` means the Task's own agent asks a Judge for that verification at the end of its work.

An entry moves through these statuses:

```mermaid
stateDiagram-v2
    state "needs-human" as needs
    [*] --> pending
    pending --> running: everything it waits for is done
    running --> done: verified and merged
    running --> needs: only you can decide
    needs --> running: you answer
    needs --> skipped: you drop the entry
    running --> failed: its agent could not run, twice
    pending --> skipped: it waits for a failed or dropped entry, or you stop the run
    done --> [*]
    skipped --> [*]
    failed --> [*]
```

## Reading a verdict

Every Judge replies in the same form, saved under `verdicts/`:

```md
- **Verified:** cross/plan-7-task-2 at 4f1c2ab, in .cross-worktrees/cross-plan-7-task-2
- **Baseline:** baseline.md
- **Checks:** one line each: name · Baseline or Target · pass or fail
- **Failures:** one block each: the Check, the requirement, the Task that owns it, the kind of failure, what was observed, and the cause in the code with file and line
- **Checks that contradict the plan:** none
- **Result:** pass | pass with expected failures | problem
```

What each kind of failure leads to is drawn in [a Judge's verdict](judge-decision.md).
