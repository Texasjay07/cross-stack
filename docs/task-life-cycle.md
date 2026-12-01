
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

An **Actionable Item** is one small outcome inside a Task, usually one commit. The steps are in [`handle-task.md`](../skills/cross-execute/playbooks/handle-task.md) and [`task-decompose.md`](../skills/cross-execute/playbooks/task-decompose.md). How an item is built depends on its kind: [`feature`](../skills/cross-execute/playbooks/feature.md), [`bug-fix`](../skills/cross-execute/playbooks/bug-fix.md), [`refactoring`](../skills/cross-execute/playbooks/refactoring.md) or [`prototype`](../skills/cross-execute/playbooks/prototype.md), all adapted from pstack.