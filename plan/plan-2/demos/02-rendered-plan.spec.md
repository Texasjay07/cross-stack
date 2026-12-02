# Spec: Rendered plan view

## Behaviors
- **Given** cross-plan has created `plan/plan-<id>.md` in step 0, **when** step 0 finishes, **then** a rendered view of that file is open for the user, styled the way GitHub renders Markdown (headings, lists, tables, blockquotes, inline code, links).
- **Given** the rendered view is open, **when** cross-plan changes any field of the plan file, **then** the view shows the new content within 2 seconds, without the user doing anything.
- **Given** the plan links to a demo file (`.html`, `.png`, `.gif`, `.webm`, `.svg`), **when** the view renders that link, **then** the demo is shown inline (embedded page, image or video) with an "open" link, not as a bare path.
- **Given** a field still holds template text like `<description>`, **when** it is rendered, **then** it appears greyed and italic so unfilled fields stand out.
- **Given** the view is opened as a plain file (no local server), **when** it loads, **then** it still shows the plan as it was when the view was last written, and says so in the status bar.

## Rules
- The view shows one thing: the plan file. No template beside it, no history, no diff.
- Nothing is required of the user to keep it fresh: no manual refresh, no re-running a command.
- The view is created from the plan file; the plan file is never edited through the view.
- The same view works for Sub-plans (`plan/plan-<id>/task-<n>.md`) when cross-plan reaches section 4.

## Examples
| Input | Expected output |
|-------|-----------------|
| plan-2.md `## Goal` filled in | Rendered "Goal" heading with the paragraph below it, within 2 s |
| `- [demos] User finds demos fastest` in `## Context` | A bullet reading "[demos] User finds demos fastest" |
| `[Mock run](plan/plan-2/demos/01-mock-cross-plan-run.html)` in final verification | An embedded frame showing that demo, with an "open" link |
| `<description>` under `## Final State` | Greyed italic `<description>` |
| Road map table with 3 rows | A bordered table with a header row and 3 body rows |

## Not shown in the demo
- How the view is opened automatically at step 0 (browser tab, VS Code panel or other) and how the local server, if any, is started: a `how` decision for section 3.
- The demo uses a small hand-written renderer; the real one may use any Markdown renderer as long as the output matches GitHub's for the constructs above.
- Sub-plan rendering is not exercised, since plan-2 has no Sub-plans yet.
