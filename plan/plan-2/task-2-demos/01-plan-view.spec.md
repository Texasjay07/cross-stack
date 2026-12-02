# Spec: Plan View tool

## Behaviors
- **Given** `python3 skills/cross-plan/tools/serve-plan.py <project-root>` is run, **when** nothing serves the port, **then** it starts a server and prints `http://127.0.0.1:<port>/plan-view.html`.
- **Given** the port is already served by serve-plan.py, **when** it is run again, **then** it prints the same URL and exits without error.
- **Given** the browser opens `plan-view.html?plan=plan/plan-2.md`, **when** the page loads, **then** it fetches `/plan/plan-2.md` from the project and renders it.
- **Given** the view is open, **when** the file changes on disk, **then** the view re-renders within 2 s with no reload.
- **Given** the plan links a `.html` demo, **when** rendered, **then** it is embedded in an iframe with an "open" link; `.png/.gif/.svg` as images; `.webm` as video.
- **Given** `?plan=plan/plan-2/task-1.md`, **when** loaded, **then** the Sub-plan renders the same way.
- **Given** the view is opened as a plain file without the server, **when** it loads, **then** it says a server is needed and how to start it.

## Rules
- Python 3 standard library only. No Node, npm, pip installs.
- Renders: `#`–`###` headings, paragraphs, bold/italic/inline code, links, bullet and numbered lists, blockquotes, pipe tables, images, `---`. Placeholders like `<description>` are greyed italic.
- Only the plan file is shown: no template pane, no history, no diff.
- The view never writes to the plan file.

## Examples
| Input | Expected output |
|-------|-----------------|
| `serve-plan.py . --port 8765` | prints `http://127.0.0.1:8765/plan-view.html` |
| Edit `## Goal` text, save | New text visible within 2 s |
| `?plan=../../etc/passwd` | 404; paths outside `plan/` are refused |

## Not shown in the demo
- Starting the server from cross-plan step 0 (Task 2.4).
