Eleven files still need something from you: seven carry a TODO marker or are unfinished, and four have no marker but need an update.

## Files with a TODO

| File | Decision you need to make |
|---|---|
| [handle-task.md:64](skills/cross-execute/playbooks/handle-task.md#L64) | Step 4.5 is a "temporary version". What should happen at a verification point inside a Task, beyond the current "pass → go on, problem → fix up to `Fix attempts`"? |
| [task-decompose.md:18](skills/cross-execute/playbooks/task-decompose.md#L18) | "First version". How should a Task be split into Actionable Items, where do the judge runs go (each is now the whole layer), and should anything check that the breakdown covers the whole Sub-plan? |
| [feature.md:3](skills/cross-execute/playbooks/feature.md#L3) | 1. Keep, reword or drop the "throughput checkpoint", which is about fanning work out to workers. 2. "Commit liberally" versus one commit per Actionable Item: which wins? |
| [bug-fix.md:3](skills/cross-execute/playbooks/bug-fix.md#L3) | 1. Keep the `why` skill for regression history as is? 2. When a fix starts from a judge's verdict that already names the cause, does it still reproduce the bug first? |
| [refactoring.md:3](skills/cross-execute/playbooks/refactoring.md#L3) | 1. A refactor asks for two extra judge runs (a "pin" before, a "proof" after). Keep both, or let the planned verification points do that job? 2. A refactor too big for one Actionable Item: split it into more items, or stop for you? |
| [prototype.md:3](skills/cross-execute/playbooks/prototype.md#L3) | 1. After a prototype picks a direction, is the real build simply the next Actionable Item, and who adds it? 2. In hands-off, how far may it go inventing variations nobody reviews? 3. Is web access for gathering references allowed by default, or a `Permissions` matter? |
| [arena/SKILL.md](skills/arena/SKILL.md#L17) | Seven bare `... # TODO` lines (17, 19, 24, 31, 36, 43, 50), one in each phase. Each marks a spot where text is missing; you need to say what goes there, or delete the markers. |

## Files with no TODO marker that still need an update

| File | Decision you need to make |
|---|---|
| [cross-mode/SKILL.md](skills/cross-mode/SKILL.md) | The file is empty. Decide what `cross-mode` is, or delete it. |
| [arena/SKILL.md:30](skills/arena/SKILL.md#L30) | It looks for a line called `arena judge pool`, but your models file calls it `arena cross-judge pool`. Pick one name; until then the judge lookup misses. |
| [cross-verification-chef/AGENT.md](agents/cross-verification-chef/AGENT.md) | Nothing technically stops a Verification Handler from editing product code. Leave it as a written rule, or add a hook like the other agents have? |
| [cross-execute-chef/AGENT.md](agents/cross-execute-chef/AGENT.md) | `Parallel entries` defaults to 2 (same parallelism as the old cap of 4). Confirm or change the default. |
| [merge.md](skills/cross-execute/playbooks/merge.md) | My adaptation of pstack's conflict rules, which you haven't reviewed: the sub-agent resolves a clear conflict by merging, and undoes an unclear one and stops for you. Approve or change it. |
| ADRs [0003](docs/adr/0003-a-fresh-judge-runs-every-verification.md#L16) and [0005](docs/adr/0005-only-a-verification-handler-changes-the-verification-layer.md#L18) | Both still say "agent cap" in their consequences. Leave them as historical records, or update the wording to `Parallel entries`? |

Nothing from this session is committed yet.