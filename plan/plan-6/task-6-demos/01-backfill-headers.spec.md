# Spec: Backfill plans 3–5

## Behaviors
- **Given** plans 3, 4 and 5, **when** Task 6.6 runs, **then** the agent proposes each plan's list, the user confirms it, and only then is one `**depends-on plans:**` line written under that plan's header.

## Rules
- No other line of plans 3–5 changes.
- Plans 1 and 2 are not touched.

## Examples
| Input | Expected output |
|-------|-----------------|
| plan 4 (may share `skills/cross-research/SKILL.md` with plan 5) | proposed: `**depends-on plans:** 5` (example) |

## Not shown in the demo
- The real lists: proposed at execution and confirmed by the user.
