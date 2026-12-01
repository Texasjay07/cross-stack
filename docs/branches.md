
### Branches

```mermaid
gitGraph
    commit id: "your branch"
    branch plan-7
    commit id: "Checks committed"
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

The real names are `cross/plan-7` for the Plan Branch and `cross/plan-7-task-1` for a Task Branch. The Plan Branch is created first and the Checks are committed on it, so every Task Branch starts with them. A Task Branch always takes in the Plan Branch and is verified again before it merges, and it merges by fast-forward, so the Plan Branch only ever holds commits a Judge has passed. Git rules are in [`new-branch.md`](../skills/cross-execute/playbooks/new-branch.md), [`merge.md`](../skills/cross-execute/playbooks/merge.md), [`opening-a-pr.md`](../skills/cross-execute/playbooks/opening-a-pr.md) and [`shipping.md`](../skills/cross-execute/playbooks/shipping.md).