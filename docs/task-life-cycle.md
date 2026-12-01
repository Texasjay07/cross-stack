
### The life of one Task

```
 Read the Sub-plan and its demos
      │
 Create a branch and a private copy of the project
      │
 Break the Task into Actionable Items, and check the list covers the Sub-plan
      │
      ▼
 ┌─▶ Build one item, commit
 │        │
 │   Does it complete a requirement? ── yes ──▶ Judge runs every Check
 │        │ no                                        │
 │        ▼                                           │
 └── More items? ◀────────────────────────────────────┘
          │ no
          ▼
 Take in the latest Plan Branch
      │
 Judge runs every Check, nothing is excused
      │ pass
      ▼
 Task merge approval:   hands-off ▶ fast-forward the Plan Branch
                        hands-on  ▶ open a pull request for you
```

An **Actionable Item** is one small outcome inside a Task, usually one commit. The steps are in [`handle-task.md`](../skills/cross-execute/playbooks/handle-task.md) and [`task-decompose.md`](../skills/cross-execute/playbooks/task-decompose.md). How an item is built depends on its kind: [`feature`](../skills/cross-execute/playbooks/feature.md), [`bug-fix`](../skills/cross-execute/playbooks/bug-fix.md), [`refactoring`](../skills/cross-execute/playbooks/refactoring.md) or [`prototype`](../skills/cross-execute/playbooks/prototype.md), all adapted from pstack.