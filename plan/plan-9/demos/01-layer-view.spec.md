# Spec: The Verification Layer view

## Behaviors
- **Given** the layer has been run, **when** the user opens the view, **then** the top shows an overview strip with one box per area, each box sized by its number of Checks and colored by the worst state inside it (fail > error > uncovered > expected red > pass), with the area name and a one-line count ("1 fail · 1 error · 12 Checks").
- **Given** the overview strip, **when** the user looks at it for 5 seconds without clicking or scrolling, **then** they can say whether anything is failing or erroring and in which area.
- **Given** the view, **when** the user scrolls below the strip, **then** a tree shows area ▸ feature ▸ requirement ▸ Check, each row with its state and (for areas and features) a stacked bar and count of its states.
- **Given** an area or feature holds a fail or an error, **when** the view opens, **then** that branch is expanded down to the failing Check; every other branch starts collapsed.
- **Given** the user clicks a box in the strip, **when** that area has a fail or an error, **then** the tree scrolls to the area, expands every bad branch inside it, and opens the first failing Check in the detail panel.
- **Given** the user clicks a Check, **when** the detail panel opens, **then** it shows: the state; why it is in that state in one or two plain sentences; its Evidence (files, and for visual Checks the demo screenshot beside the real screenshot); the requirement it proves, quoted, with the plan file and item it comes from as a link; and the command to re-run just that Check with a Copy button.
- **Given** the user clicks a requirement that has no Check, **when** the detail panel opens, **then** it shows the state `uncovered`, the quoted requirement and the reason the Coverage Map gives for it being uncovered.
- **Given** the user picks a plan (and optionally a Task) in the filter, **when** the filter changes, **then** the strip, the totals and the tree show only that plan's (or Task's) Checks and uncovered requirements.
- **Given** a file in the project changed after the last run, **when** the user opens the view, **then** a banner names how many files changed since the run and when the run was, every state is drawn faded, and the banner shows the command to run the whole layer.
- **Given** a PR is about to be opened, **when** the layer has run, **then** a snapshot image of the whole view (strip plus tree, bad branches expanded) is produced, along with a folded text list of every failing and erroring Check (why, requirement quote, re-run command), for plan 7's PR template to include.

## Rules
- Every state has its own shape as well as its own color (✓ pass, ✗ fail, ◆ error, ○ expected red, ⬚ uncovered), so the view reads correctly in grayscale.
- Areas, in the strip and in the tree, are ordered worst first (fail, error, uncovered, expected red, pass), ties alphabetical.
- Exactly six states: `pass`, `expected red` (the Check's Task is not built yet), `fail`, `error` (the Check itself could not run), `uncovered` (a requirement with no Check), and `stale` (drawn as a faded overlay on any of the other five when code changed since the result).
- A Check that crashed, was skipped or did not run is never shown as `pass`.
- `expected red` is used only for a Check whose Task has not been executed yet; a Check whose Task is done and that fails is `fail`.
- The view covers the whole Verification Layer, every plan, and is grouped only by area of the codebase; there is no by-plan grouping or toggle.
- Guard Checks that belong to no single feature live in an area named `Guards`.
- A Check that tests two areas is listed under both, tagged `shared ↔ <other area>`, and counted once in every total.
- A plan that has not been verified yet has no entries.
- The page never runs Checks itself: no re-run button, and it never opens on its own after a run. It opens with one command or from the link in a PR.
- The totals line always reads `<n> failing · <n> erroring of <total> · <n> not built yet · <n> uncovered`, or `Nothing failing · <total> total`.

## Examples
| Input | Expected output |
|-------|-----------------|
| `test_ex2_broad_scope_word_cap` fails (report is 1,140 words, cap 900) | `cross-research` box is red; tree auto-expands `cross-research ▸ Scope playbooks ▸ Broad scope stays within 900 words`; detail says "The broad-scope report for example 2 is 1,140 words; the limit is 900." and quotes plan 5 Task 5.1 Final Verification #4 |
| Task 5.2 not executed; its 2 Checks fail | both shown ⚪ `expected red`; the `Conjure playbooks` feature is not red; the totals say "2 not built yet" |
| Chrome missing, so a visual Check cannot start | shown 🟠 `error`, with "The Check could not run: Google Chrome was not found (set CHROME_PATH)." |
| Plan 4 requirement "prototypes type removed" has no Check | ⚠ `uncovered` row under `cross-research ▸ Conjure playbooks`, with the Coverage Map's reason |
| `test_plan_view_shows_research_report` covers the Plan View and cross-research | appears under both areas tagged shared; counted once in the totals |
| User edits a skill file after the 14:10 run | banner "Stale: 1 file changed since this run (2026-12-02 14:10)"; all states faded |
| Filter: plan 3 | only `cross-plan` (and `docs`, `Guards` where plan 3 has Checks) remain; totals count only plan 3 |

## Not shown in the demo
- The data is fake: in the real view, states come from the latest run of the layer, the areas and requirements from the Coverage Maps, and the "why" from each Check's own failure message.
- How "files changed since the run" is detected is faked with a checkbox.
- The Evidence links and screenshots are placeholders; the real ones open the files in `test/evidence/`.
- The PR snapshot image and its folded list are not shown here (a separate demo idea).
- How the page is opened (the command, and the link from the PR) is not shown.
- 🟡 Speed: the page opens and shows the strip within 2 s for a layer of 1,000 Checks.
