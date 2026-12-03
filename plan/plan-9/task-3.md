# Sub-plan: Layer Snapshot

**plan-id:** 9  ·  **task-id:** 9.3  ·  **Date:** 2026-12-02  ·  **Status:** approved

>Note: the `task id` has the form `<plan-id>.<n>`. The `status` options are the same as in `templates/plan.md`.

**depends-on:** 9.2

## Goal
Write `skills/cross-verification/tools/snapshot.py`, which turns the latest run into the Layer Snapshot of demo 03: a PNG of the whole view and the Markdown block a PR includes.

## Why
- **Why the user wants this:** Today there is no way to get a general understanding of what is going on inside the Verification Layer without reading piles of files, and the user wants more faith that the layer is well built: pstack-style option weighing for its decisions, and tests at the seams, because the Verification Layer is the testing.
- **Why this result:** The snapshot goes into every PR "so I can see it in the PR" without opening anything.
- **Why this approach:** It reuses the view (Task 9.2) as the single picture, so the PR and the page never disagree.

## Out of scope
- Putting the block into PRs (Task 9.5).
- Hosting or committing the image (Task 9.5).

## Permissions
- Verification may open one test PR on GitHub only after asking the user first (plan).

## Final State
`python3 skills/cross-verification/tools/snapshot.py <project-root> <folder>` writes `<folder>/layer-snapshot.png` and `<folder>/layer-snapshot.md` as demo 03 shows.

### Final Verification
- `plan/plan-9/demos/03-pr-snapshot.html` + `.spec.md` (global, interactive-prototype): the block this Task produces.
- `plan/plan-9/task-3-demos/01-snapshot-cases.slides.html` + `.spec.md`: the Markdown it writes in three cases: some failing, nothing failing, Chrome missing. *(slides)*
- Plan final verification items 3, 13, 25, 27 (the PR part), 28.
- The image shows the whole view (strip and tree, bad branches open) without the filters, the detail panel or any banner other than stale; it is 960 CSS px wide at device scale 2.
- Without Chrome, the Markdown is complete and has the line `_The snapshot image could not be made: Google Chrome was not found (set CHROME_PATH)._` in place of the image, and the command exits 0.
- The Markdown's image reference is the placeholder `{{SNAPSHOT_URL}}`, for the caller to replace with the image's hosted URL.
- **NN** · Nothing private: no `/Users/…` path and no Evidence file content in the PNG's text or the Markdown.

## Current Delta
- Plan Gap 7: nothing produces a snapshot image or Markdown block.

## How
- Headless Chrome found as `test/helpers/cdp.py` finds it (`CHROME_PATH`, then the usual macOS and Linux locations); the script drives the page served by `serve-layer.py` with a snapshot flag (`?snapshot=1`) that hides the filters and detail panel and opens every bad branch.
- Markdown shape exactly as demo 03: `## Verification Layer`, the total line with run time and commit, the image, `[Open the full view →](http://127.0.0.1:<port>/layer-view.html)` followed by the start command in backticks, then one `<details>` per fail and error with why, the quoted requirement with its source, and the re-run command.
- Paths in the Markdown are relative to the project root.

### How out of scope
- Which folder the caller passes, and when it is called (Task 9.5).

## Context
- [privacy] The repository `cross-stack` is public, so anything in a PR is public.

## Other Specs
- Glossary term Layer Snapshot.
