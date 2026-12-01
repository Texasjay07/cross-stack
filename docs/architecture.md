# Architecture: the pieces and who may do what

You do not need this page to use the stack. It explains the names that appear in reports and why the work is split the way it is. Every term is defined in the [glossary](../GLOSSARY.md), and the reasons behind each rule are in the [decision records](adr/).

## The idea in one picture

An agent that writes the code, writes the tests and decides whether the tests pass tends to fit the tests to the code. The stack gives those three jobs to three different kinds of agent, and puts your approval before and after all of them.

```mermaid
flowchart LR
    Y1(["You approve demos<br/>of the result"]) --> VH["A Verification Handler<br/>writes Checks from the demos"]
    VH --> SA["An Execution Sub-agent<br/>writes the code,<br/>never seeing the Checks"]
    SA --> J["A Judge<br/>runs the Checks<br/>and reports a verdict"]
    J -- "problem: the cause in the code" --> SA
    J -- "pass" --> Y2(["You compare the result<br/>with the demos"])
```

## The three skills

```mermaid
flowchart TD
    R(["Your request"]) --> P["/cross-plan<br/>interviews you, builds demos, splits the work into Tasks"]
    P --> PF[("The plan, one Sub-plan per Task, and the demos")]
    PF --> X["/cross-execute<br/>runs the plan with the agents below"]
    X --> V["/cross-verification<br/>called by /cross-execute first:<br/>turns every requirement into a Check"]
    V --> L[("The Verification Layer: every Check, and a Coverage Map")]
    L --> W["The Tasks are built, each verified before it merges"]
    W --> PR(["One pull request"])
```

## The agents

```mermaid
flowchart TD
    U(["You"]) --- M["Claude in your session<br/>asks you things and shows you reports"]
    M --> EA["Execution Agent<br/>coordinates one run in the background"]
    EA --> VH0["Verification Handler<br/>builds the Checks at the start"]
    EA --> S1["Execution Sub-agent<br/>builds Task 7.1"]
    EA --> S2["Execution Sub-agent<br/>builds Task 7.2"]
    EA --> FJ["Judge<br/>final verification"]
    S1 --> J1["Judge<br/>verifies Task 7.1"]
    S1 --> RN["Runner<br/>one attempt in an arena"]
    S2 --> J2["Judge<br/>verifies Task 7.2"]
```

| Agent | Its job | Writes product code | Runs Checks | Changes Checks |
|---|---|---|---|---|
| **Execution Agent** | Works through the queue, starts each entry when it is ready, keeps the plan files up to date | never | never | never |
| **Execution Sub-agent** | Builds one Task on its own branch | yes, only the files in its Task's file scope | never, and never reads them | never |
| **Runner** | One attempt or one adversary when a Sub-agent uses `arena` or `interrogate` | only in a scratch folder | never, and never reads them | never |
| **Judge** | Runs the Checks, finds the cause of every failure in the code, returns a verdict | never | yes | never |
| **Verification Handler** | Writes the Checks, and repairs one when a verdict or you say so | never | yes | yes, never by weakening one |

Every Judge is new. It knows nothing of the reasoning of the agent whose work it examines, and is given facts and paths only.

## Who may touch what

```mermaid
flowchart LR
    subgraph AG ["Agents"]
        SA["Execution Sub-agent"]
        VH["Verification Handler"]
        J["Judge"]
        EA["Execution Agent"]
    end
    subgraph FILES ["In your project"]
        CODE["Product code"]
        CHECKS["The Checks, the Coverage Map and the evidence"]
        PLAN["Plan files, queue and verdicts"]
    end

    SA -- "writes" --> CODE
    SA -. "blocked" .-x CHECKS
    VH -- "writes" --> CHECKS
    VH -. "blocked" .-x CODE
    J -- "reads and runs" --> CHECKS
    J -- "reads" --> CODE
    EA -- "writes" --> PLAN
    EA -. "blocked" .-x CHECKS
```

The dotted lines are enforced by a hook, [`guard-verification-layer.py`](../agents/hooks/guard-verification-layer.py), and not only by instructions. It refuses a Sub-agent's attempts to open the Checks, to run them, or to edit a file outside its Task's file scope. The hook works in Claude Code only, and shell commands are checked on a best-effort basis.

## Where the work lives in git

Each run has one Plan Branch, and each Task its own Task Branch in its own copy of the project. A Task Branch merges into the Plan Branch only after a Judge has passed it. The picture is on the [branches](branches.md) page.

## Going deeper

| To understand | Read |
|---|---|
| What happens to one Task | [Task life cycle](task-life-cycle.md) |
| What each verdict leads to | [A Judge's verdict](judge-decision.md) |
| The exact rules each agent follows | The agent definitions in [`agents/`](../agents/) and the playbooks in [`skills/cross-execute/playbooks/`](../skills/cross-execute/playbooks/) |
| Why a rule exists | The [decision records](adr/) |
