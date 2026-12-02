# Spec: Queued plans

## Behaviors
- **Given** plan 6 depends on plan 4, which is `approved`, **when** `/cross-execute plan-6` runs, **then** it prints `Plan 6 waits for plan 4 (approved). Queued.`, sets the status to `queued`, and changes nothing else.
- **Given** plan 6 is queued on plan 4, **when** plan 4's run ends with plan 4 `done`, **then** it asks `Plan 6 was waiting for plan 4 and is now unblocked. Start plan 6 now? (yes/no)`; yes sets plan 6 to `in progress` and starts it, no leaves it `queued`.
- **Given** plan 4 was set to `discarded` by hand, **when** any `/cross-execute` run starts, **then** it asks `Plan 4 was discarded; plan 6 depended on it. Remove the dependency and start, or keep plan 6 queued?`.
- **Given** plan 6 is `in progress` and plan 7's file scopes overlap it, **when** `/cross-execute plan-7` runs, **then** plan 7 is refused, named as waiting for plan 6, and set to `queued`.
- **Given** plan 8's dependencies are all `done` and nothing running overlaps it, **when** `/cross-execute plan-8` runs, **then** it runs exactly as today.

## Rules
- The Plan View shows the `**depends-on plans:**` line and the status as plain rendered Markdown; no Plan View code change.
- A refusal changes only the plan file's Status line: no branch, no queue file.
- `docs/plan-files.md` describes the field; `docs/images/plan-status.svg`, rebuilt by `build.py`, shows `queued`.

## Examples
| Input | Expected output |
|-------|-----------------|
| `/cross-execute plan-6`, plan 4 approved | refusal + `queued`; `git status` shows only `plan/plan-6.md` |

## Not shown in the demo
- How file overlap is computed (Road Map file scopes).
- The plan-status diagram's new look.
- Cross-plan step 4's proposal of the list.
