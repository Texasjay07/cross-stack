# Sub-plan: Layer View tool

**plan-id:** 9  ·  **task-id:** 9.2  ·  **Date:** 2026-12-02  ·  **Status:** approved

>Note: the `task id` has the form `<plan-id>.<n>`. The `status` options are the same as in `templates/plan.md`.

**depends-on:** (none)

## Goal
Build the Layer View: a local page, served by `skills/cross-verification/tools/serve-layer.py`, that shows the whole Verification Layer of any project from its Run Record and Coverage Maps, as demos 01 and 02 show; and write down the two formats it reads.

## Why
- **Why the user wants this:** Today there is no way to get a general understanding of what is going on inside the Verification Layer without reading piles of files, and the user wants more faith that the layer is well built: pstack-style option weighing for its decisions, and tests at the seams, because the Verification Layer is the testing.
- **Why this result:** To see "all the stuff relating to this area" together and what passes and fails at a glance, without opening files.
- **Why this approach:** The Run Record is the one seam between any project's layer and the view (ADR 0013); the Plan View is an existing, working pattern.

## Out of scope
- The Layer Snapshot (Task 9.3) and the skill text (Task 9.4).
- This repo's runner, Coverage Map reshaping and Seam Map (the Verification Handler's layer work).
- A re-run button, a by-plan grouping, a seam-map picture, opening on its own.

## Permissions
- Verification may open one test PR on GitHub only after asking the user first (plan).

## Final State
`serve-layer.py <project-root>` serves `layer-view.html`, which renders demo 01's page from the project's real Run Record and Coverage Maps, with states decided as demo 02 says; `references/run-record.md` and `references/coverage-map-shape.md` define the two formats.

### Final Verification
- `plan/plan-9/demos/01-layer-view.html` + `.spec.md` (global, interactive-prototype) and `plan/plan-9/demos/02-check-states.html` + `.spec.md` (global, decision-tree): the page and the state rules this Task builds.
- `plan/plan-9/task-2-demos/01-formats.slides.html` + `.spec.md`: one Check traced from its Run Record entry and Coverage Map row to its row and detail panel in the view, and how the stale fingerprint works. *(slides)*
- Plan final verification items 1, 2, 5–12, 19–22, 24, 26, 27 (the view parts).
- **NN** · Any project: a fixture project whose Run Record is written by a shell script, with one Coverage Map, renders correctly. **Verify by:** the fixture.
- **NN** · No install, offline: standard library only; the page makes no external request.
- **NN** · Plan View untouched: `skills/cross-plan/tools/` hashes unchanged.
- When a Coverage Map does not match `coverage-map-shape.md`, the view shows a banner naming the file and the first line that does not match, instead of silently dropping rows.

## Current Delta
- Plan Gaps 1 (no view), 2 (no results kept: the format is defined here), 3 (areas: the view reads `area ▸ feature`), 4 (states not joined), 10 (surface for the verify recipe).

## How
- Python standard library only; `layer-view.html` self-contained, all CSS and JS inline, light and dark themes like the Plan View.
- `serve-layer.py <project-root> [--port N] [--record <path>]`: default port 8770; if it already serves this project there, it prints the URL and exits; if another program holds the port, it tries the next. It finds the Run Record by `--record`, else the newest `run-record.json` under the project, skipping `.git/`, `node_modules/` and `.cross-worktrees/`.
- **Run Record v1** (`references/run-record.md`): `version`, `started`, `finished`, `commit`, `files` (path → sha256 of every project file outside the evidence folder at the start), `coverage_maps` (paths), and `checks`: one entry per Check with `id`, `name`, `ran` (reached its end), `passed`, `message` (plain words), `evidence` (folder), `command` (runs only this Check).
- **Coverage Map shape** (`references/coverage-map-shape.md`): the current header bullets, then for each group (plan level, each Task) one table with exactly the columns `area ▸ feature | requirement | source | check | run command | evidence | status`. `requirement` quotes the item, `source` is `<file> · <item>`, `check` is the Check's `id` or empty for an uncovered row (then `status` holds the reason); a Check on two areas appears in two rows.
- State = demo 02's rules; "work done" reads the `status` of the Task's Sub-plan (or the plan, for a plan-level Check; guards count as done).
- Stale = any file whose hash differs from `files`, or a file added or removed.
- Every state has its own shape (✓ ✗ ◆ ○ ⬚); Areas worst first; exact totals wording (plan NNs 24, 26, 27).

### How out of scope
- How a project's runner produces the Run Record (Task 9.4 instructs it; this repo's runner is layer work).

## Context
- [scope] The user is the only reader of the view; it is meant for them, not for agents.
- [quality bar] The layer need not be "built in the most beautiful possible way ever", but should be pretty good.

## Other Specs
- ADR 0013; glossary terms Run Record, Area, Layer View, Expected Red, Stale Result.
- 🟡 The strip shows within 2 s for a layer of 1,000 Checks.
