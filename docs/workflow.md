# Workflow: using the stack, step by step

This page follows one change from idea to merged pull request and shows what you do at each point. The running example is the one from the main README: *"add a week view to the calendar"*, planned as plan `7` with three Tasks.

- [The whole journey](#the-whole-journey)
- [Before you start](#before-you-start)
- [Part 1: `/cross-plan`](#part-1-cross-plan)
- [Part 2: `/cross-execute`](#part-2-cross-execute)
- [Part 3: approve and merge](#part-3-approve-and-merge)
- [Coming back to a plan](#coming-back-to-a-plan)

Related pages: [what ends up on disk](plan-files.md), [when it stops and asks you](when-it-asks-you.md), [picking a skill](picking-a-skill.md).

## The whole journey

You are involved at the start (planning) and at the end (approving). In between, the run works in the background and only comes to you when it is stuck.

```mermaid
flowchart TD
    A(["You have a change in mind"]) --> B["Open Claude Code in the project folder"]
    B --> C["Type /cross-plan and describe the change"]
    C --> D["Answer the interview about WHAT you want"]
    D --> E["Review the demos until they show the result you want"]
    E --> F["Answer the interview about HOW it should be built"]
    F --> G["Approve the Task breakdown, each Task, then the whole plan"]
    G --> H[("Approved plan in plan/plan-7.md")]
    H --> I["Type /cross-execute plan 7"]
    I --> J["Choose the settings for this run"]
    J --> K["The run works in the background"]
    K --> L{"Is the run stuck on something only you can decide?"}
    L -- "yes" --> M["Read the question and answer it"]
    M --> K
    L -- "no" --> N["Read the final report"]
    N --> O["Compare the result with the demos"]
    O --> P{"Do you approve?"}
    P -- "yes" --> Q["Merge the pull request"]
    P -- "no" --> R["Say why. The plan stays in progress"]
    Q --> S(["Done"])

    classDef you fill:#fff3c4,stroke:#b58900,color:#1d1d1b
    classDef stack fill:#dbeafe,stroke:#2563eb,color:#1d1d1b
    class A,C,D,E,F,G,I,J,M,N,O,P,Q,R you
    class B,H,K,L,S stack
```

Yellow boxes are things you do. Blue boxes are things the stack does or holds.

## Before you start

1. Install the skills, the agents and the hook once, as the [main README](../README.md#install) describes.
2. **Start Claude Code in the root folder of the project you want to change.** Plans are stored in that project's `plan/` folder, and the run creates its branches there.
3. Commit or stash your own unfinished work. `/cross-execute` switches the folder to a new branch and asks you what to do with any uncommitted change outside `plan/`.
4. For the pull request at the end, the project needs a GitHub remote and the `gh` command signed in. Without them the run still finishes, and reports that the branch is ready locally.

## Part 1: `/cross-plan`

`/cross-plan` only plans. It never changes your code. You type it yourself: Claude cannot start it for you.

It works in six steps. The first decides **what** you want, and nothing about **how** is decided until you have approved a demo of the result.

```mermaid
flowchart TD
    S0["Step 0. A new plan file is created.<br/>You are asked for a title"] --> S11

    subgraph WHAT ["Step 1. Define WHAT you want"]
        S11["Interview: what should change, and what does done mean?"] --> S12["One or more demos of the finished result are built"]
        S12 --> S13{"Are you satisfied with the demos?"}
        S13 -- "no: you say what is wrong" --> S13b["More questions, then the demo is revised"]
        S13b --> S13
        S13 -- "yes" --> S14["The plan records the final state and its final verification list"]
    end

    S14 --> S2["Step 2. Claude reads the code and writes down the gap<br/>between today and the demos. No questions"]

    S2 --> S31
    subgraph HOW ["Step 3. Scope HOW it is built"]
        S31["Interview: how do you want it built?"] --> S31b{"Did an answer change WHAT you want?"}
        S31b -- "yes" --> BACK["Back to step 1 for that change"]
        S31b -- "no" --> S32["Interview: what must hold no matter what?<br/>Each non-negotiable gets a way to verify it"]
    end

    S32 --> S41
    subgraph ROAD ["Step 4. Break it into Tasks"]
        S41["Claude proposes Tasks, each with the files it may touch<br/>and the Tasks it must wait for"] --> S43{"Do you approve the breakdown?"}
        S43 -- "no" --> S41
        S43 -- "yes" --> S44["For each Task: a Sub-plan and its own demos are written"]
        S44 --> S44b{"Are you satisfied with this Task's demos?"}
        S44b -- "no" --> S44
        S44b -- "yes, next Task" --> S45["The Road Map table is filled in"]
    end

    S45 --> S5["Step 5. Questions about risky work only,<br/>such as deleting data. Often there are none"]

    S5 --> S61
    subgraph FINAL ["Step 6. Finalize"]
        S61["Loose ends are swept up with you"] --> S62{"Any changes to the plan and its demos?"}
        S62 -- "yes" --> CH["The change goes back through the step that owns it"]
        CH --> S62
        S62 -- "no" --> S63{"Do you approve each Task?"}
        S63 -- "changes" --> CH
        S63 -- "all approved" --> S65{"Do you approve the whole plan?"}
        S65 -- "not yet" --> CH
    end

    S65 -- "yes" --> DONE(["Status: approved. Ready for /cross-execute"])
    BACK --> S11
```

### What you are asked to approve

| When | What you see | What your yes means |
|---|---|---|
| Step 1.3 | Each demo of the finished result | "This is the result I want." Every later Check is written from these demos. |
| Step 4.3 | The list of Tasks with their file scopes and dependencies | "This is how the work may be split." |
| Step 4.4 | Each Task's own demos | "This is what this one Task must show." |
| Step 6.2 | The whole plan and its demos | "Nothing here needs changing." |
| Step 6.3 | Each Task's Sub-plan | "This Task may be built as written." |
| Step 6.5 | The whole plan | "Execute this." The status becomes `approved`. |

### The kinds of demo

A demo is something you can look at, with a spec file beside it for everything it cannot show.

| Demo | Used when |
|---|---|
| Interactive prototype | The change is something you click through or type into. A single HTML page with fake data. |
| Slides | The change is best shown as a few before-and-after pictures. |
| Video | The behavior only makes sense in motion. |
| Spec alone | Nothing visual is practical, such as a rule inside the code. A table of exact inputs and expected outputs. |

### What the plan must not contain

How work is shipped (branches, commits, pull requests) and how a run behaves when it is stuck are **Run Settings**. You choose them when you execute, not when you plan, so the same plan can be run cautiously one day and freely the next. If you bring one up during planning, Claude tells you so and leaves it out.

### The life of a plan

```mermaid
stateDiagram-v2
    state "writing in progress" as writing
    state "in progress" as running
    [*] --> writing: /cross-plan step 0
    writing --> draft: loose ends swept up
    draft --> approved: you approve the whole plan
    approved --> running: /cross-execute starts
    running --> paused: you stop the run
    paused --> running: /cross-execute again
    running --> done: you approve the result and every Task is done
    running --> running: you do not approve, or Tasks remain
    writing --> discarded: you no longer want it
    draft --> discarded
    approved --> discarded
    paused --> discarded
    done --> [*]
```

Each Sub-plan carries the same statuses for its own Task.

## Part 2: `/cross-execute`

Type `/cross-execute plan 7` to run the whole plan, or name Tasks to run only those (see [coming back to a plan](#coming-back-to-a-plan)).

### What you do, and what happens meanwhile

```mermaid
sequenceDiagram
    actor You
    participant Chat as Claude in your session
    participant Run as The run, in the background

    You->>Chat: /cross-execute plan 7
    Chat->>You: Here are the default Run Settings
    Chat->>You: How many Tasks may run at once?
    You->>Chat: 2
    Chat->>You: Change any other setting?
    You->>Chat: No
    Chat->>You: Confirm: plan 7, all three Tasks. The folder will switch to a new branch
    You->>Chat: Yes
    Chat->>Run: Start, with these settings

    Note over Run: Creates the Plan Branch
    Note over Run: Writes the Checks from the demos. The new ones all fail, as they should
    Note over Run: Writes the Execution Queue
    Note over Run: Runs the Tasks. A Judge verifies each before it merges

    opt Only if something needs you
        Run->>Chat: Stuck on Task 7.2, with a record of what was tried
        Chat->>You: Here is what it needs. What do you want to do?
        You->>Chat: Your answer, in your own words
        Chat->>Run: Resume with the answer
    end

    Note over Run: Final verification of the whole plan
    Note over Run: Opens one pull request
    Run->>Chat: Final report
    Chat->>You: The report, the demos to compare against, and the pull request
    You->>Chat: Approved
    Note over Chat: Sets the plan and its Tasks to done
```

### Inside the run

You do not have to follow this to use the stack, but it explains what the report and the files in `plan/plan-7/` are telling you.

```mermaid
flowchart TD
    A["Plan Branch cross/plan-7 is created from the branch you were on"] --> B["Checks are written from every demo, spec and rule,<br/>and committed on the Plan Branch"]
    B --> C{"Do all new Checks fail,<br/>and all old ones still pass?"}
    C -- "no" --> B
    C -- "yes" --> D["The Execution Queue is written:<br/>every entry and what it waits for"]
    D --> E["Start every entry that waits for nothing,<br/>up to your Parallel entries setting"]

    E --> T1["Task 7.1 on its own branch and its own copy of the project"]
    E --> T2["Task 7.2 on its own branch and its own copy of the project"]

    T1 --> J1{"Judge: do the Checks pass?"}
    T2 --> J2{"Judge: do the Checks pass?"}
    J1 -- "no: fix from the verdict" --> T1
    J2 -- "no: fix from the verdict" --> T2
    J1 -- "yes" --> M1["Merged into the Plan Branch"]
    J2 -- "yes" --> M2["Merged into the Plan Branch"]

    M1 --> T3["Task 7.3, which waited for both"]
    M2 --> T3
    T3 --> J3{"Judge: do the Checks pass?"}
    J3 -- "no: fix from the verdict" --> T3
    J3 -- "yes" --> M3["Merged into the Plan Branch"]

    M3 --> FV{"Final Judge: does every Check of the plan pass?"}
    FV -- "no" --> FX["A fix is built on its own branch, verified and merged"]
    FX --> FV
    FV -- "yes" --> PR(["One pull request into the branch you started from"])

    J1 -. "out of fix attempts" .-> H(["Stops and asks you"])
    J2 -. "out of fix attempts" .-> H
    J3 -. "out of fix attempts" .-> H
    FV -. "out of fix attempts" .-> H
```

Three rules explain most of what you will see:

- **The agent that writes the code never sees the Checks.** It only receives a Judge's verdict: what failed and where in the code the cause is. A hook blocks it from opening the Checks.
- **A Task merges only after a Judge has passed it** with everything merged so far taken in. So the Plan Branch only ever holds verified work.
- **A stuck Task does not stop the others.** Everything that does not wait for it keeps running, and you get one message listing every open question once nothing else can move.

### How a run uses time

Two Tasks that share no files run side by side. A Task that needs both waits. The times below are only an illustration of the order.

```mermaid
gantt
    title Plan 7 with Parallel entries set to 2
    dateFormat HH:mm
    axisFormat %H:%M
    section Setup
    Create the Plan Branch            :a1, 09:00, 2m
    Write and commit the Checks       :a2, after a1, 12m
    Write the Execution Queue         :a3, after a2, 3m
    section Task 7.1 week grid
    Build in small steps              :b1, after a3, 15m
    Judge, then merge                 :b2, after b1, 5m
    section Task 7.2 view switcher
    Build in small steps              :c1, after a3, 10m
    Judge finds a problem             :crit, c2, after c1, 4m
    Fix from the verdict              :c3, after c2, 6m
    Judge, then merge                 :c4, after c3, 5m
    section Task 7.3 empty week
    Waits for 7.1 and 7.2             :done, d0, after b2, 5m
    Build in small steps              :d1, after c4, 8m
    Judge, then merge                 :d2, after d1, 5m
    section Finish
    Final verification                :e1, after d2, 6m
    Open the pull request             :e2, after e1, 2m
```

## Part 3: approve and merge

When the run ends you get one report. It always opens with the goal of the plan, then lists:

- the Tasks completed, and any Task added to the run because another depended on it;
- every entry that is not done, with the reason;
- the choices the run made where the plan left something open;
- the verdict of the final verification and where its evidence is stored;
- the demos to compare the result against;
- the link to the pull request.

```mermaid
flowchart TD
    R["You receive the final report"] --> A["Open the demos you approved during planning"]
    A --> B["Open the pull request, or run the project on the Plan Branch"]
    B --> C{"Does the result match the demos?"}
    C -- "yes" --> D["Tell Claude you approve"]
    D --> E["Tasks and plan are set to done"]
    E --> F{"Plan merge approval setting"}
    F -- "hands-on, the default" --> G["You merge the pull request on GitHub"]
    F -- "hands-off" --> H["The run already merged it after the final verification"]
    C -- "no" --> I["Tell Claude what is wrong"]
    I --> J["Your reasons are logged in the plan.<br/>Everything stays in progress"]
    J --> K["Change the plan with /cross-plan, or run /cross-execute again"]
```

Merge pull requests with a merge commit, never a squash, so every commit a Judge verified is kept.

## Coming back to a plan

| Situation | What to type | What happens |
|---|---|---|
| Run the whole plan | `/cross-execute plan 7` | Every Task that is not done is queued. |
| Run only some Tasks | `/cross-execute plan 7, tasks 7.1 and 7.2` | Those Tasks run, plus any unfinished Task they depend on. You are told which were added. |
| The run was stopped | `/cross-execute plan 7` again | A Task counts as done only if its status is `done` and its Checks pass, so finished work is skipped and the rest is queued. |
| You did not approve the result | Fix the plan with `/cross-plan`, or run `/cross-execute` again | The plan stays `in progress` until you approve. |
| The code changed a lot since planning | `/cross-execute plan 7` | The run notes the drift in the plan. If a Task can no longer be built as written, it stops and asks you. It never redesigns the plan itself. |
