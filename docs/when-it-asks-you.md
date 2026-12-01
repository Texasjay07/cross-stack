# When it stops and asks you

Planning is a conversation, so `/cross-plan` asks you things all the time. `/cross-execute` is the opposite: it asks a few things before it starts, then works in the background and comes back only when a decision is yours alone. This page lists every such moment and what your answer leads to.

## The three moments of a run

```mermaid
flowchart LR
    A["BEFORE<br/>settings and confirmation"] --> B["DURING<br/>only when stuck"]
    B --> C["AFTER<br/>approval and merge"]
```

## Before the run starts

```mermaid
flowchart TD
    A["You type /cross-execute plan 7"] --> B["You are shown the default Run Settings"]
    B --> C["Asked: how many entries may run at once?<br/>Always asked. The default is 2"]
    C --> D["Asked once: change any other setting?"]
    D --> E["Asked: is plan 7, with these Tasks, the right thing to run?"]
    E --> F{"Did you pick only some Tasks?"}
    F -- "yes" --> G["Told, not asked: which unfinished Tasks<br/>will also run because yours depend on them"]
    F -- "no" --> H
    G --> H{"Uncommitted changes outside plan/?"}
    H -- "yes" --> I["Asked: commit them, stash them, or cancel?"]
    H -- "no" --> J(["The run starts in the background"])
    I --> J
```

## During the run

The run stops for you only in the situations below. Each produces a `needs-human` record. Entries that do not wait for the stuck one keep running, and you get all open records in one message once nothing else can move.

```mermaid
flowchart TD
    subgraph ALWAYS ["Always stops, whatever your settings"]
        A1["The work needs a file outside the Task's file scope"]
        A2["The work would break a line of the plan's Permissions or Out of scope"]
        A3["A Check contradicts the plan"]
        A4["The fix attempts for one verification ran out. The default is 3"]
        A5["A merge conflict has no clear resolution,<br/>or touches a file outside the Task's file scope"]
        A6["The Road Map contradicts itself, such as two Tasks waiting for each other"]
        A7["A Task can no longer be built as written,<br/>because the code it names was removed or rewritten"]
        A8["A change to a Check would weaken it"]
    end

    subgraph SETTING ["Stops only with a hands-on setting"]
        B1["Undecided choices set to hands-on:<br/>the plan leaves a choice open, such as adding a library"]
        B2["Task merge approval set to hands-on:<br/>a Task passed and its pull request waits for you"]
    end

    A1 --> R(["A needs-human record"])
    A2 --> R
    A3 --> R
    A4 --> R
    A5 --> R
    A6 --> R
    A7 --> R
    A8 --> R
    B1 --> R
    B2 --> R
```

One case is reported but not asked: an agent that cannot run at all is retried once with a fresh agent. If that fails too, its entry is marked `failed`, everything that waits for it is `skipped`, and the final report says so.

### What a record looks like

```md
### T2 · Task 7.2
- **Actionable Item:** the item that is stuck
- **Failed requirement:** the final verification item
- **What the judge observed:** from the last verdict
- **What was tried:** one line per attempt, with its result
- **What the sub-agent thinks is wrong:** its diagnosis
- **What it needs from the user:** the decision or information
```

### What your answer leads to

You answer in your own words. No fixed options are offered. Your answer is treated as one of these:

```mermaid
flowchart TD
    Q(["You read a needs-human record"]) --> A{"What do you say?"}

    A -- "Here is how to do it" --> G1["The same Sub-agent is resumed with your guidance"]
    G1 --> G2["It gets a fresh set of fix attempts"]
    G2 --> RUN(["The entry is running again"])

    A -- "I fixed it myself" --> F1["A fresh Judge verifies the entry"]
    F1 --> F2{"Does it pass?"}
    F2 -- "yes" --> DONE(["The entry is done"])
    F2 -- "no" --> RUN

    A -- "That Check is wrong" --> C1["A Verification Handler changes only that Check,<br/>as you described"]
    C1 --> F1

    A -- "Drop this entry" --> D1["The entry is skipped"]
    D1 --> D2["Every entry that waits for it is skipped too"]
    D2 --> REST(["The rest of the run continues"])

    A -- "Stop the run" --> S1["Nothing new starts. Running entries finish"]
    S1 --> S2["Everything still pending is skipped"]
    S2 --> S3(["The plan is set to paused, and you get the report"])
```

### When a Task's pull request waits for you

This only happens with `Task merge approval` set to `hands-on`. The record says "review the PR at" with a link.

```mermaid
flowchart TD
    P(["A Task's pull request is open"]) --> A{"What do you do on GitHub?"}
    A -- "Merge it" --> M1["The run notices, and brings the Plan Branch up to date"]
    M1 --> M2{"Is the merged result exactly what a Judge already passed?"}
    M2 -- "yes" --> GO(["Entries that waited for this Task start"])
    M2 -- "no, other work was merged in between" --> M3["A Judge verifies the Plan Branch first"]
    M3 --> GO
    A -- "Leave comments" --> C1["A fresh Sub-agent treats each comment as a piece of work"]
    C1 --> C2["A Judge verifies again, and the pull request is updated"]
    C2 --> P
    A -- "Ask the run to merge it" --> R1["It is verified again if the Plan Branch moved"]
    R1 --> R2["The run merges it. You are not asked again unless that verification fails"]
    R2 --> GO
```

Merge with a merge commit, never a squash, so every verified commit is kept.

## After the run

```mermaid
flowchart TD
    A["You receive the final report"] --> B["Asked: do you approve the result?"]
    B -- "yes" --> C["Finished Tasks are set to done.<br/>The plan is done if every Task is"]
    B -- "no" --> D["Your reasons are logged in the plan. Everything stays in progress"]
    C --> E{"Plan merge approval"}
    E -- "hands-on, the default" --> F["You merge the pull request yourself"]
    E -- "hands-off" --> G["Already merged by the run once the final verification passed"]
```

## Hands-off and hands-on

Three Run Settings decide how often you are asked. You choose them before the run starts. The full list of settings is in [execution settings](execution-settings.md).

| Setting | Default | With `hands-off` | With `hands-on` |
|---|---|---|---|
| Undecided choices | `hands-off` | The agent picks the option closest to the plan and lists the choice in its report | It stops and asks you |
| Task merge approval | `hands-off` | A Task that passes its verification is merged into the Plan Branch | A pull request is opened for each Task and waits for you |
| Plan merge approval | `hands-on` | The final pull request is merged once the final verification passes | You merge the final pull request |

```mermaid
flowchart LR
    subgraph OFF ["Everything hands-off"]
        direction TB
        O1["Start the run"] --> O2["Answer only if it is truly stuck"] --> O3["Read the report. The pull request is already merged"]
    end
    subgraph DEF ["The defaults"]
        direction TB
        D1["Start the run"] --> D2["Answer only if it is truly stuck"] --> D3["Read the report, approve, merge one pull request"]
    end
    subgraph ON ["Everything hands-on"]
        direction TB
        N1["Start the run"] --> N2["Decide every open choice"] --> N3["Review and merge one pull request per Task"] --> N4["Read the report, approve, merge the final pull request"]
    end
```

No setting lets a run edit a file outside a Task's file scope or break a line of `Permissions`. Those always stop for you.
