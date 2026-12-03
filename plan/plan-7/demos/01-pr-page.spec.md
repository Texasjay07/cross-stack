# Spec: The PR page

## Behaviors
- **Given** a plan with id 7 and a road map row `7.3 | Write the PR template`, **when** `/cross-execute` opens that Task's PR, **then** the PR title is exactly `7.3  Write the PR template` (the id, two spaces, the road map title).
- **Given** the Verification Layer for plan 7 has been built, **when** `/cross-execute` opens its PR, **then** the title is `7.V  Verification Layer for plan 7`, it is the first PR of the run, and it holds only Verification Layer files.
- **Given** the `7.V` PR, **when** the user reads its body, **then** a "How to run it" section comes first with the command for the whole layer, the command for each Task, the Coverage Map path, and the red-first result as counts.
- **Given** the final verification passes, **when** `/cross-execute` opens the plan PR, **then** its title is `7  <plan title>` and its body lists every Task PR with its number, title and state.
- **Given** `Task merge approval` was not changed by the user, **when** a Task finishes, **then** a PR is opened and the run waits for the user's merge (hands-on is the default).
- **Given** the `7.V` PR is open, **when** the user has not merged it, **then** no Task starts.
- **Given** any PR the run opens, **when** the user reads its body, **then** it has the headings Why, What changed, Scope, Tradeoffs, Blast Radius, Verification (empty ones dropped; Verification always present), at least one show-me style text visual (diff tree, call tree, file tree or Mermaid) under What changed, and in Verification the Judge's verdict as Checks passed/total, the Evidence path, and one marked place for plan 9's Layer Snapshot.
- **Given** a Task needed fixes, **when** its PR opens, **then** a Fixes section shows each failing Check in plain words, the root cause, every attempt with its result, which rung of the escalation ladder each attempt used, whether every copy of the fault was fixed, and the three rule marks (no earlier Check broke, nothing reshaped to fit a Check, no Check weakened).
- **Given** every fix attempt on a Task failed, **when** the ladder ends, **then** the Task's PR is still opened with its usual title, a ❌ banner first in the body giving Checks passed/total, each failing Check in plain words, the Fixes section with the root cause so far, and the options the run sees.
- **Given** a decision that changes behaviour or structure was made in a Task, **when** its PR opens, **then** Tradeoffs shows the 2–3 options weighed, one line per option on why it lost or won, and marks the winner as the smallest change that works.

## Rules
- Failing Checks are named in plain words from the Coverage Map, never by function name.
- Every visual in a PR body is text that GitHub renders on its own (fenced `diff`, trees, Mermaid). The only image is plan 9's Layer Snapshot, which plan 7 does not make.
- The run never merges a Task PR, a ❌ PR or the `7.V` PR itself.

## Examples
| Input | Expected output |
|-------|-----------------|
| Road map row `7.1 | Add ids to PR titles` | Title `7.1  Add ids to PR titles` |
| Verification Layer PR, plan 12 | Title `12.V  Verification Layer for plan 12` |
| Plan PR, plan 7, title "Cross-execute v2: …" | Title `7  Cross-execute v2: …` |
| Task 7.6, all 3 attempts failed, 5 of 6 Checks pass | PR `7.6  …` opened; body starts "❌ Not passing: 5/6 Checks"; chat asks the user |
| Before plan 9 runs | Verification shows the verdict and Evidence path, and the marked place reads "Layer Snapshot: added by plan 9" |

## Not shown in the demo
- The real GitHub page: the demo imitates its look.
- The Layer Snapshot itself (plan 9); the demo shows only where it goes.
- PR numbers, commit hashes, Check counts and Task titles are made up and are not the approved road map.
