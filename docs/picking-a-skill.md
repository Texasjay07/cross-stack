# Picking a skill

Most of the time you need two commands: `/cross-plan`, then `/cross-execute`. The other skills are the parts those two are built from, and you can call some of them on their own.

## Which one do I type?

```mermaid
flowchart TD
    A(["What do you have right now?"]) --> B{"An approved plan?"}

    B -- "yes" --> C{"What do you want to run?"}
    C -- "all of it" --> C1["/cross-execute plan 7"]
    C -- "only some Tasks" --> C2["/cross-execute plan 7, tasks 7.1 and 7.2"]
    C -- "a run that was stopped" --> C3["/cross-execute plan 7 again.<br/>Finished Tasks are skipped"]

    B -- "no" --> D{"Do you want it built by the stack?"}
    D -- "yes" --> E["/cross-plan, then describe the change.<br/>It runs the interviews for you"]

    D -- "no, I only want to think it through" --> F{"What is unclear?"}
    F -- "what I want, and what done means" --> G["/grill-what"]
    F -- "how it should be built" --> H["/grill-how"]
    F -- "what must hold no matter what" --> I["/grill-non-negotiables"]
    F -- "all of it, and keep the glossary<br/>and decision records up to date" --> J["/grill-with-docs"]

    A --> K{"A plan, but you only want its Checks written?"}
    K -- "yes" --> L["/cross-verification with the path to the plan"]

    A --> M{"A project with no scripted way to drive the app?"}
    M -- "yes" --> N["/create-verification-skill"]
```

## The skills you call yourself

| Skill | Use it when | It gives you |
|---|---|---|
| `/cross-plan` | You want a change planned so that agents can build and verify it | An approved plan, one Sub-plan per Task, and demos |
| `/cross-execute` | You have an approved plan | The work on one branch, verified, and one pull request |
| `/cross-verification` | You want the Checks for a plan without running it | The Checks and a Coverage Map. `/cross-execute` normally runs this for you |
| `/grill-what` | You have an idea and want it pinned down | A list of decisions and a "done when" list |
| `/grill-how` | What you want is settled and the approach is not | A list of directions for building it |
| `/grill-non-negotiables` | You want to find the requirements you will not trade away | Each one made specific, with a way to verify it |
| `/grill-with-docs` | You want a general interview that also updates `GLOSSARY.md` and decision records | Decisions, plus the updated files |

`/cross-plan`, `/arena` and `/create-verification-skill` can only be started by you typing them. Claude will not start them on its own.

## What `/cross-plan` and `/cross-execute` call for you

You never need to type these during a plan or a run. They are listed so the names in a report make sense.

```mermaid
flowchart LR
    CP["/cross-plan"] --> GW["grill-what<br/>step 1, and for gaps later"]
    CP --> GH["grill-how-with-docs<br/>step 3"]
    CP --> GN["grill-non-negotiables<br/>step 3"]
    CP --> GH2["grill-how<br/>steps 4 and 5"]

    CE["/cross-execute"] --> CV["cross-verification<br/>writes the Checks first"]
    CE --> PB["One playbook per piece of work:<br/>feature, bug-fix, refactoring or prototype"]
    PB --> AR["architect<br/>sketch the shape before code"]
    PB --> AN["arena<br/>several attempts, best one kept"]
    PB --> IN["interrogate<br/>try to break a contested design"]
    PB --> WH["why<br/>find the cause of a bug"]
```

Every skill, with where it came from, is listed in the [skill catalogue](skill-catalogue.md).

## Is the stack the right tool?

| The change | Use |
|---|---|
| Several separately testable parts, where you care that the result matches what you pictured | `/cross-plan` and `/cross-execute` |
| A one-line fix, a rename, a typo | Ask Claude directly. Planning, Checks and Judges cost more than the change |
| An idea you are still shaping | A grill skill first, then `/cross-plan` once you know what you want |
| A project where nothing can be run or checked | Start with `/create-verification-skill`, or expect many requirements to be reported as uncovered |
