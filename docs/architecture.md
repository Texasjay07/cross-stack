# Architecture: the pieces and who may do what

You do not need this page to use the stack. It explains the names that appear in reports and why the work is split the way it is. Every term is defined in the [glossary](../GLOSSARY.md), and the reasons behind each rule are in the [decision records](adr/).

## The idea

An agent that writes the code, writes the tests and decides whether the tests pass tends to fit the tests to the code. The stack gives those three jobs to three different kinds of agent, and puts your approval before and after all of them.

```
 You approve    ▶  Verification Handler  ▶  Execution Sub-agent   ▶  Judge         ▶  You compare
 demos of          writes Checks            writes the code,         runs the         the result
 the result        from the demos           never sees the Checks    Checks           with the demos
                                                   ▲                   │
                                                   └── problem: the cause in the code
```

## The three skills

```
 Your request
   ▶ /cross-plan            interviews you, builds demos, splits the work into Tasks
   ▶ the plan, one Sub-plan per Task, and the demos
   ▶ /cross-execute         runs the plan with the agents below
       ▶ /cross-verification    called first: turns every requirement into a Check
       ▶ the Tasks are built, each verified before it merges
   ▶ one pull request
```

## The agents

```
 You
 └── Claude in your session          asks you things and shows you reports
     └── Execution Agent             coordinates one run in the background
         ├── Verification Handler    builds the Checks at the start
         ├── Execution Sub-agent     builds Task 7.1
         │   ├── Judge               verifies Task 7.1
         │   └── Runner              one attempt in an arena
         ├── Execution Sub-agent     builds Task 7.2
         │   └── Judge               verifies Task 7.2
         └── Judge                   final verification
```

| Agent | Its job | Product code | The Checks | Plan files, queue, verdicts |
|---|---|---|---|---|
| **Execution Agent** | Works through the queue, starts each entry when it is ready | never writes it | blocked | writes them |
| **Execution Sub-agent** | Builds one Task on its own branch | writes it, only the files in its Task's file scope | blocked, cannot even read them | reads the plan |
| **Runner** | One attempt or one adversary when a Sub-agent uses `arena` or `interrogate` | writes only in a scratch folder | blocked, cannot even read them | reads the plan |
| **Judge** | Runs the Checks, finds the cause of every failure, returns a verdict | reads it | reads and runs them | reads them |
| **Verification Handler** | Writes the Checks, and repairs one when a verdict or you say so | blocked | writes them, never weakening one | reads the plan |

Every Judge is new. It knows nothing of the reasoning of the agent whose work it examines, and is given facts and paths only.

"Blocked" is enforced by a hook, [`guard-verification-layer.py`](../agents/hooks/guard-verification-layer.py), and not only by instructions. It refuses a Sub-agent's attempts to open the Checks, to run them, or to edit a file outside its Task's file scope. The hook works in Claude Code only, and shell commands are checked on a best-effort basis.

## Where the work lives in git

Each run has one Plan Branch, and each Task its own Task Branch in its own copy of the project. A Task Branch merges into the Plan Branch only after a Judge has passed it. The picture is on the [branches](branches.md) page.

## Going deeper

| To understand | Read |
|---|---|
| What happens to one Task | [Task life cycle](task-life-cycle.md) |
| What each verdict leads to | [A Judge's verdict](judge-decision.md) |
| The exact rules each agent follows | The agent definitions in [`agents/`](../agents/) and the playbooks in [`skills/cross-execute/playbooks/`](../skills/cross-execute/playbooks/) |
| Why a rule exists | The [decision records](adr/) |
