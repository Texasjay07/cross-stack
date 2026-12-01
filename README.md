# Cross Skills

A set of [Claude Code](https://claude.com/claude-code) skills and agents for planning a change with a person and then building it with agents that cannot grade their own work.

An agent that writes the code, writes the tests and decides whether the tests pass tends to fit the tests to the code. The cross skills split those jobs apart: you approve a demo of the result before anything is built, the tests are written from that demo before the code exists, and the agent that writes the code never sees them.

The repo also holds the supporting skills this relies on: interview ("grilling") skills, a set of working principles, and skills adapted from [pstack](https://github.com/cursor/plugins/tree/main/pstack) and from Matt Pocock.

## The three ideas

```mermaid
flowchart LR
    subgraph one [1. Demo first]
        A[You describe what you want] --> B[A demo of the finished result] --> C[You approve it]
    end
    subgraph two [2. Red first]
        D[Checks are written from the demo] --> E[Every new Check must fail now]
    end
    subgraph three [3. Separate roles]
        F[One agent writes code] --> G[A different agent runs the Checks]
    end
    one --> two --> three
```

| Idea | What it means | Why |
|---|---|---|
| **Demo first** | `/cross-plan` builds a clickable prototype, slides, a video or a spec of the final state, and you approve it before anyone discusses how to build it. | You and the agents agree on the target while it is still cheap to change. |
| **Red first** | A **Check** is one runnable test tied to one requirement. All Checks are written from the approved demos before execution, and each new one must fail because the behavior is missing. | A Check that has never been seen failing has not been shown to detect anything. ([ADR 0001](docs/adr/0001-red-first-verification-layer.md)) |
| **Separate roles** | The agent that writes code never reads or runs a Check. A fresh **Judge** runs them and reports a verdict. Only a **Verification Handler** may change a Check. | An agent that can see or edit its own tests bends them, and telling it not to has little effect. ([ADR 0003](docs/adr/0003-a-fresh-judge-runs-every-verification.md), [ADR 0005](docs/adr/0005-only-a-verification-handler-changes-the-verification-layer.md)) |

## The big picture

```mermaid
flowchart TD
    R([Your request]) --> P["/cross-plan<br/>interview, demos, Tasks"]
    P --> PF[("plan/plan-7.md<br/>one Sub-plan and demos per Task")]
    PF --> X["/cross-execute"]
    subgraph run [One run of /cross-execute]
        V["Build the Verification Layer<br/>(runs /cross-verification)"] --> Q[Create the Execution Queue]
        Q --> T[Run every Task on its own branch,<br/>each verified by a Judge before it merges]
        T --> FV[Final verification of the whole plan]
    end
    X --> V
    FV --> PR([One pull request for you to approve])
```

| Stage | You | It produces |
|---|---|---|
| [`/cross-plan`](skills/cross-plan/SKILL.md) | Answer questions, approve demos, the Task breakdown and the plan | `plan/plan-<id>.md`, plus one **Sub-plan** and its demos for each **Task** (a separately testable unit of work) |
| [`/cross-verification`](skills/cross-verification/SKILL.md) | Nothing; `/cross-execute` runs it | The **Verification Layer**: every Check, and a **Coverage Map** listing which Checks prove which requirement |
| [`/cross-execute`](skills/cross-execute/SKILL.md) | Choose the settings, answer if an agent gets stuck, approve the result | A **Plan Branch** holding all the work, and one pull request |

## A walk-through

The request: *"add a week view to the calendar."*

1. **`/cross-plan`** interviews you about what a week view must do, builds an interactive HTML prototype, and revises it until you approve.
2. It reads the code to find the gap between now and the demo, interviews you about how you want it built, and records anything you forbid or allow under `Permissions`.
3. It splits the work into Tasks, for example `7.1` week grid, `7.2` view switcher, `7.3` empty-week message, each with its own demo, the exact files it may touch, and which Tasks it must wait for. You approve each one, then the whole plan.
4. **`/cross-execute plan 7`** shows you the run's settings and asks how many Tasks may run at once. From here it works in the background.
5. A Verification Handler turns every requirement and demo into Checks. All the new ones fail, as they should.
6. Tasks `7.1` and `7.2` touch different files, so they run side by side, each in its own copy of the project. `7.3` waits for both.
7. Each Task's agent builds its work in small steps. It asks a Judge for a verdict along the way, and fixes what the Judge reports, without ever seeing a Check.
8. Before a Task merges, it takes in everything merged so far and a Judge runs every Check again. Only a passing Task reaches the Plan Branch.
9. A final Judge verifies the whole plan, the run opens one pull request, and you compare the result with the demos and approve.

## How a run works

### Who does what

```mermaid
flowchart TD
    U([You]) --- M[Main chat]
    M --> EA[Execution Agent<br/>coordinates the run]
    EA --> VH0[Verification Handler<br/>builds the layer]
    EA --> S1[Execution Sub-agent<br/>Task 7.1]
    EA --> S2[Execution Sub-agent<br/>Task 7.2]
    EA --> FJ[Judge<br/>final verification]
    S1 --> J1[Judge]
    S1 --> VH1[Verification Handler]
    S1 --> H1[arena or interrogate helpers]
    S2 --> J2[Judge]
```

| Agent | Defined in | Writes code | Runs Checks | Changes Checks |
|---|---|---|---|---|
| **Execution Agent** | [`cross-execute-chef`](agents/cross-execute-chef/AGENT.md) | never | never | never |
| **Execution Sub-agent** | [`cross-execute-sub-chef`](agents/cross-execute-sub-chef/AGENT.md) | yes, in its own files only | never, and never reads them | never |
| **Judge** | [`cross-judge-chef`](agents/cross-judge-chef/AGENT.md) | never | yes | never |
| **Verification Handler** | [`cross-verification-chef`](agents/cross-verification-chef/AGENT.md) | never | yes | yes, never by weakening one |

These limits are enforced by a hook, [`guard-verification-layer.py`](agents/hooks/guard-verification-layer.py), and not only by instructions. It refuses a sub-agent's attempts to open the Verification Layer, to run Checks, or to edit a file outside its Task's file list.

### The Execution Queue

The Execution Agent first writes down everything the run will do and what each entry waits for. Entries with nothing left to wait for run at the same time.

| id | label | covers | waits for | run by |
|----|-------|--------|-----------|--------|
| E1 | | create the Plan Branch | | sub-agent |
| T1 | task | Task 7.1 | E1 | sub-agent |
| V1 | verification | Checks of Task 7.1 | T1 | with T1 |
| T2 | task | Task 7.2 | E1 | sub-agent |
| V2 | verification | Checks of Task 7.2 | T2 | with T2 |
| T3 | task | Task 7.3 | V1, V2 | sub-agent |
| V3 | verification | Checks of Task 7.3 | T3 | with T3 |
| V4 | verification | every Task in the run | V3 | judge |
| E2 | | ship the run | V4 | sub-agent |

### The life of one Task

```mermaid
flowchart TD
    A[Read the Sub-plan and its demos] --> B[Create a branch and a private copy of the project]
    B --> C[Break the Task into Actionable Items<br/>and check the list covers the Sub-plan]
    C --> D[Build one item, commit]
    D --> E{Does this item complete<br/>a requirement?}
    E -- no --> G
    E -- yes --> F[Judge runs every Check]
    F --> G{More items?}
    G -- yes --> D
    G -- no --> H[Take in the latest Plan Branch]
    H --> I[Judge runs every Check<br/>nothing is excused]
    I -- pass --> J{Task merge approval}
    J -- hands-off --> K[Fast-forward the Plan Branch]
    J -- hands-on --> L[Open a pull request for you]
```

An **Actionable Item** is one small outcome inside a Task, usually one commit. The steps are in [`handle-task.md`](skills/cross-execute/playbooks/handle-task.md) and [`task-decompose.md`](skills/cross-execute/playbooks/task-decompose.md). How an item is built depends on its kind: [`feature`](skills/cross-execute/playbooks/feature.md), [`bug-fix`](skills/cross-execute/playbooks/bug-fix.md), [`refactoring`](skills/cross-execute/playbooks/refactoring.md) or [`prototype`](skills/cross-execute/playbooks/prototype.md), all adapted from pstack.

### What a Judge's verdict leads to

```mermaid
flowchart TD
    V[Judge's verdict] --> P[pass]
    V --> M[moved code:<br/>a Check points at a file that was renamed]
    V --> F[flaky Check:<br/>fails one run, passes the next]
    V --> C[a Check contradicts the plan]
    V --> X[problem]
    P --> N[Carry on]
    M --> VH[Verification Handler re-points<br/>or repairs that one Check]
    F --> VH
    VH --> RJ[New Judge]
    C --> HU[Stop and ask you]
    X --> FX[Fix from the verdict, commit]
    FX --> RJ
    RJ -- same failures --> UN[Undo that fix,<br/>try something different]
    UN --> FX
    RJ -- out of attempts --> HU
    RJ -- pass --> N
```

Each verification point gets a fixed number of fix attempts (3 by default), and no attempt may repeat an earlier one. A Task that is stuck stops and waits for you, while the other Tasks keep running.

### Branches

```mermaid
gitGraph
    commit id: "your branch"
    branch plan-7
    commit id: "plan branch created"
    branch task-1
    commit id: "7.1 item 1"
    commit id: "7.1 item 2"
    checkout plan-7
    branch task-2
    commit id: "7.2 item 1"
    checkout plan-7
    merge task-1 tag: "judge passed"
    checkout task-2
    merge plan-7 id: "take in 7.1"
    commit id: "7.2 item 2"
    checkout plan-7
    merge task-2 tag: "judge passed"
    checkout main
    merge plan-7 tag: "one PR"
```

The real names are `cross/plan-7` for the Plan Branch and `cross/plan-7-task-1` for a Task Branch. A Task Branch always takes in the Plan Branch and is verified again before it merges, and it merges by fast-forward, so the Plan Branch only ever holds commits a Judge has passed. Git rules are in [`new-branch.md`](skills/cross-execute/playbooks/new-branch.md), [`merge.md`](skills/cross-execute/playbooks/merge.md), [`opening-a-pr.md`](skills/cross-execute/playbooks/opening-a-pr.md) and [`shipping.md`](skills/cross-execute/playbooks/shipping.md).

## Settings for a run

The plan says what to build. How a run behaves is chosen when it starts and belongs to the Execution Agent, so the same plan can be run cautiously or freely without rewriting it ([ADR 0004](docs/adr/0004-run-settings-belong-to-the-execution-agent.md), [ADR 0006](docs/adr/0006-problem-handling-belongs-to-the-execution-agent.md)). The full table is in [`cross-execute-chef/AGENT.md`](agents/cross-execute-chef/AGENT.md).

| Setting | Default | In short |
|---|---|---|
| Parallel entries | 2 | How many Tasks run at once. You are always asked. |
| Fix attempts | 3 | Fixes per verification point before it stops for you. |
| Undecided choices | `hands-off` | What happens when the plan leaves something open. |
| Task merge approval | `hands-off` | Whether each Task merges by itself or waits for you. |
| Plan merge approval | `hands-on` | Whether you merge the final pull request yourself. |
| Models | `opus`, effort `medium` | One setting per kind of agent. |

| | `hands-off` | `hands-on` |
|---|---|---|
| The work needs a library the plan never mentioned | adds it and lists the choice in its report | stops and asks you |
| A Task passes its verification | merges into the Plan Branch | opens a pull request for you to merge |
| The work needs a file outside the Task's file list, or would break a `Permissions` line | stops and asks you | stops and asks you |

## Repo layout

```
.
├── README.md
├── GLOSSARY.md                     the vocabulary every cross skill uses
├── TODO.md                         what still needs a decision
├── agents/
│   ├── cross-execute-chef/         Execution Agent, and the default Run Settings
│   ├── cross-execute-sub-chef/     Execution Sub-agent
│   ├── cross-judge-chef/           Judge
│   ├── cross-verification-chef/    Verification Handler
│   └── hooks/
│       └── guard-verification-layer.py   keeps each agent inside its role
├── docs/adr/                       six decision records: why it works this way
└── skills/
    ├── cross-plan/                 plan a request
    │   ├── templates/              plan, Sub-plan and demo-playbook templates
    │   └── playbooks-demos/        how to build each kind of demo
    ├── cross-verification/         build the Verification Layer
    │   └── playbooks/              from scratch, or from existing tests
    ├── cross-execute/              run a plan
    │   └── playbooks/              one file per kind of work (see below)
    ├── grill-*/  domain-modeling/  interview skills, and glossary and ADR upkeep
    ├── principle-*/                working principles the other skills cite
    ├── architect/  arena/  interrogate/  why/  tdd/  ...   adapted from pstack
    └── third-party/                unchanged third-party skills and their licences
```

The playbooks of `/cross-execute`:

| Playbook | Used for |
|---|---|
| `handle-task.md`, `handle-plan.md`, `handle-verification.md` | One per kind of queue entry: a Task, plan-level work, a verification |
| `task-decompose.md` | Breaking a Task into Actionable Items and placing the Judge runs |
| `feature.md`, `bug-fix.md`, `refactoring.md`, `prototype.md` | How one Actionable Item is carried out |
| `new-branch.md`, `merge.md`, `opening-a-pr.md`, `shipping.md` | Everything git |

## Skill catalogue

**The cross skills** (mine)

| Skill | What it does |
|---|---|
| [`cross-plan`](skills/cross-plan/SKILL.md) | Turns a request into an approved, verifiable plan with demos and Tasks. Never executes. |
| [`cross-verification`](skills/cross-verification/SKILL.md) | Creates or extends a project's Verification Layer so it passes only when the plan's final state is reached. |
| [`cross-execute`](skills/cross-execute/SKILL.md) | Executes a plan or selected Tasks with the cross agents. |

**Interview skills**

| Skill | What it does | From |
|---|---|---|
| `grill-what` | Interviews you about what you want and what done means. Never asks how. | mine |
| `grill-how` | Interviews you about how an already-defined request should be done. Never asks what. | mine |
| `grill-non-negotiables` | Finds every requirement you will not compromise on and makes each measurable. | mine |
| `grill-what-with-docs`, `grill-how-with-docs` | The same interviews, also updating the glossary and ADRs as they go. | mine |
| `grill-with-docs`, `domain-modeling` | A general interview with docs, and glossary and ADR upkeep. | adapted from Matt Pocock |
| `grilling`, `grill_me` | The base interview skills. | Matt Pocock, unchanged, in [`third-party/matt_pocock`](skills/third-party/matt_pocock) |

**Principles**

Short rules the other skills cite by name. Five are mine:

| Principle | Apply when |
|---|---|
| `principle-decompose-tasks` | Work is too large to verify in one pass: break it into modular pieces and mark what can run in parallel. |
| `principle-extensive-verification` | Changing a Verification Layer: every requirement, rule and example gets its own Check. |
| `principle-incremental-verification` | Work is built in pieces: every Check runs on its own, and each piece is checked the moment it exists. |
| `principle-never-weaken-a-check` | About to edit, delete or skip a Check: it may only change when the plan changes the behavior, and only to become stricter. |
| `principle-prefer-visual-verification` | Verifying user-facing behavior: drive the real surface and capture what the user would see. |

<details>
<summary>Twenty-four are adapted from pstack</summary>

`principle-attack-the-premise` · `principle-boundary-discipline` · `principle-build-the-lever` · `principle-encode-lessons-in-structure` · `principle-exhaust-the-design-space` · `principle-experience-first` · `principle-explain-the-number` · `principle-fix-root-causes` · `principle-foundational-thinking` · `principle-guard-the-context-window` · `principle-laziness-protocol` · `principle-make-operations-idempotent` · `principle-migrate-callers-then-delete-legacy-apis` · `principle-minimize-reader-load` · `principle-model-the-domain` · `principle-never-block-on-the-human` · `principle-outcome-oriented-execution` · `principle-prove-it-works` · `principle-redesign-from-first-principles` · `principle-separate-before-serializing-shared-state` · `principle-sequence-verifiable-units` · `principle-subtract-before-you-add` · `principle-test-behavior-not-implementation` · `principle-type-system-discipline`

</details>

**Other skills from pstack**

| Skill | What it does | State |
|---|---|---|
| `arena` | Several agents attempt the same task; the best is picked and the others' strong parts are grafted in. | pstack's current text, with its [Claude Code sheet](skills/third-party/pstack/claude-code.md) |
| `architect` | Sketch the shape of a change before writing code. | shortened |
| `interrogate` | Adversaries try to break a change; only findings proven by a run survive. | adapted |
| `why` | A cited read on why code works the way it does. | adapted |
| `tdd` | Failing-test-first, when asked for. | adapted |
| `in-your-own-words` | Restate the user's goal before acting. | adapted |
| `create-verification-skill`, `maintain-verification-skill` | Build and maintain a per-project skill that drives the app the way a user does. | adapted |
| `blast-radius`, `sharpen` | Find what a change could break elsewhere; deepen a task and rewrite its prompt. | unchanged, in [`third-party/pstack`](skills/third-party/pstack) |

Licences for third-party material are in [`skills/third-party/`](skills/third-party).

## Install

From the root of this repo. Everything is linked, not copied, so edits here take effect at once.

**Skills.** This replaces any skill of the same name already in `~/.claude/skills/`.

```sh
mkdir -p ~/.claude/skills
for s in skills/*/ skills/third-party/*/*/; do
  [ -f "$s/SKILL.md" ] && ln -sfn "$PWD/${s%/}" ~/.claude/skills/"$(basename "$s")"
done
```

**Agents and the hook**, which `/cross-execute` needs:

```sh
mkdir -p ~/.claude/agents ~/.claude/hooks
for a in cross-execute-chef cross-execute-sub-chef cross-judge-chef cross-verification-chef; do
  ln -sf "$PWD/agents/$a/AGENT.md" ~/.claude/agents/$a.md
done
ln -sf "$PWD/agents/hooks/guard-verification-layer.py" ~/.claude/hooks/cross-guard-verification-layer.py
```

The hook only works in Claude Code, and only in a project folder you have trusted. In other tools the written rules are the only guard.

Then, in the project you want to change: `/cross-plan`, and once the plan is approved, `/cross-execute`.

## Status

This is a work in progress.

- `/cross-execute` has not yet been run end to end on a real plan. The hook has been tested with sample calls only.
- It is unconfirmed whether Claude Code applies a sub-agent's hook to the agents that sub-agent starts, such as `arena` runners. Until a real run shows it, those are bound by written rules only.
- [`merge.md`](skills/cross-execute/playbooks/merge.md) is a first adaptation of pstack's merge-conflict rules and has not been reviewed.
- `architect` is a two-line version of pstack's skill, and `interrogate` is behind pstack's current one.
- `skills/cross-mode/SKILL.md` is empty.

Open decisions are tracked in [`TODO.md`](TODO.md).

## Where to read more

- [`GLOSSARY.md`](GLOSSARY.md) defines every term used here, and which words to avoid.
- The decision records explain why:

| ADR | Decision |
|---|---|
| [0001](docs/adr/0001-red-first-verification-layer.md) | The Verification Layer is written before execution, and every new Check must fail first. |
| [0002](docs/adr/0002-plan-permissions-cover-editing-not-shipping.md) | A plan's `Permissions` cover how code is edited, not how it ships. |
| [0003](docs/adr/0003-a-fresh-judge-runs-every-verification.md) | A fresh Judge runs every verification. |
| [0004](docs/adr/0004-run-settings-belong-to-the-execution-agent.md) | Run Settings belong to the Execution Agent, never to the plan. |
| [0005](docs/adr/0005-only-a-verification-handler-changes-the-verification-layer.md) | Only a Verification Handler changes the Verification Layer. |
| [0006](docs/adr/0006-problem-handling-belongs-to-the-execution-agent.md) | How a run handles problems belongs to the Execution Agent, never to the plan. |
