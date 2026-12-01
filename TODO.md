Five files still need something from you: one carries a TODO marker, and four have no marker but need an update.

## Files with a TODO

| File | Decision you need to make |
|---|---|
| [arena/SKILL.md](skills/arena/SKILL.md#L17) | Seven bare `... # TODO` lines (17, 19, 24, 31, 36, 43, 50), one in each phase. Each marks a spot where text is missing; you need to say what goes there, or delete the markers. |

## Files with no TODO marker that still need an update

| File | Decision you need to make |
|---|---|
| [arena/SKILL.md:30](skills/arena/SKILL.md#L30) | It looks for a line called `arena judge pool`, but your models file calls it `arena cross-judge pool`. Pick one name; until then the judge lookup misses. |
| [cross-verification-chef/AGENT.md](agents/cross-verification-chef/AGENT.md) | Nothing technically stops a Verification Handler from editing product code. Leave it as a written rule, or add a hook like the other agents have? |
| [cross-execute-chef/AGENT.md](agents/cross-execute-chef/AGENT.md) | `Parallel entries` defaults to 2 (same parallelism as the old cap of 4). Confirm or change the default. |
| [merge.md](skills/cross-execute/playbooks/merge.md) | My adaptation of pstack's conflict rules, which you haven't reviewed: the sub-agent resolves a clear conflict by merging, and undoes an unclear one and stops for you. Approve or change it. |
| ADRs [0003](docs/adr/0003-a-fresh-judge-runs-every-verification.md#L16) and [0005](docs/adr/0005-only-a-verification-handler-changes-the-verification-layer.md#L18) | Both still say "agent cap" in their consequences. Leave them as historical records, or update the wording to `Parallel entries`? |

Nothing from this session is committed yet.