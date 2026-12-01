
### Branches

```
 your branch   ●─────────────────────────────────────────────────────▶ ●  one pull request
               │                                                       ▲
 plan-7        └▶ ●─ Checks ──┬─┬──────────▶ ◆ ──┬─────────────▶ ◆ ────┘
                              │ │            ▲   │               ▲
 task-1                       │ └▶ ●─●───────┘   │               │
 task-2                       └───▶●─────────────┴▶ ●────────────┘

 ●  a commit      ◆  a Judge passed and the Task Branch was merged by fast-forward
 task-2 takes in the Plan Branch, which now holds 7.1, and is verified again before it merges
```

The real names are `cross/plan-7` for the Plan Branch and `cross/plan-7-task-1` for a Task Branch. The Plan Branch is created first and the Checks are committed on it, so every Task Branch starts with them. A Task Branch always takes in the Plan Branch and is verified again before it merges, and it merges by fast-forward, so the Plan Branch only ever holds commits a Judge has passed. Git rules are in [`new-branch.md`](../skills/cross-execute/playbooks/new-branch.md), [`merge.md`](../skills/cross-execute/playbooks/merge.md), [`opening-a-pr.md`](../skills/cross-execute/playbooks/opening-a-pr.md) and [`shipping.md`](../skills/cross-execute/playbooks/shipping.md).