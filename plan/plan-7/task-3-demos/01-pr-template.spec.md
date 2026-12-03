# Spec: Titles and the PR body template

## Behaviors
- **Given** a Task PR, **when** `opening-a-pr.md` builds it, **then** the title is the Task id, two spaces and the road map title, and the body is `templates/pr-body.md` filled in.
- **Given** the Verification Layer PR, the `correct` PR or the plan PR, **when** it is built, **then** the titles are `<plan>.V  Verification Layer for plan <plan>`, `<plan>.C  Make <mistake> impossible` and `<plan>  <plan title>`.
- **Given** a section has nothing to say, **when** the body is filled, **then** that section is dropped, except Verification, which is always present.
- **Given** the ladder ran out on the Task, **when** the body is filled, **then** the ❌ banner is the first line.
- **Given** the `.V` PR, **when** the body is filled, **then** How to run it comes first, listing the whole-layer command, one command per Task, the Coverage Map path, the red-first counts and every rescoped guard.

## Rules
- The Verification section ends with the marker comment `<!-- LAYER SNAPSHOT (plan 9) -->`, where plan 9 adds the Layer Snapshot.
- At least one show-me text visual under What changed.
- The prose is under 40 lines; visuals, Tradeoffs and Fixes do not count (a default, not a non-negotiable).

## Examples
| Input | Expected output |
|-------|-----------------|
| Road map `7.3 | Write the PR template` | `7.3  Write the PR template` |
| Task with no decisions and no fixes | No Tradeoffs, no Fixes; Verification present |

## Not shown in the demo
- The exact placeholder syntax in `pr-body.md` (`{{…}}` in the demo).
