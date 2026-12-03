# Spec: The Verification Layer walkthrough page

## Behaviors
- **Given** `/cross-verification` has just built plan 7's Verification Layer, **when** the build ends, **then** `test/plan-7-walkthrough.html` exists and opens in a browser with no server.
- **Given** the page is open, **when** the user looks at the top, **then** they see when it was rebuilt, three copyable commands (run every Check, run one Task's Checks, rebuild this page), and four counts: total, passing, failing, not built yet.
- **Given** the page is open, **when** the user clicks a final-verification item on the left, **then** the right side lists every Check for that item, each with a plain-words sentence of what it proves, its function name in small type, its status, and whether it drives the real thing or reads a file.
- **Given** a Check in the list, **when** the user clicks it, **then** it opens to show what it proves, how it checks, when it passes, the command to run only that Check, and its Evidence from the last run (log, screenshots, verdict), or its red-first proof if it is not built yet.
- **Given** the user clicks one of the four counts, **when** the list redraws, **then** only Checks with that status show.
- **Given** a Check that passed before now fails, **when** the page is rebuilt, **then** that Check opens by itself, and a "Since the last refresh" line names it and the Task it belongs to.
- **Given** the user runs the rebuild command, **when** it finishes, **then** the page shows the results of the latest Judge run.
- **Given** the last run crashed before finishing, **when** the page is rebuilt, **then** a warning says so, gives the log path, and the counts come from the last run that finished.

## Rules
- Status has exactly three values: passing (green), failing = built but broken (red), not built yet = the Task that makes it pass hasn't run (grey). Grey never counts as failing.
- Every final-verification item and every Check in the Coverage Map appears on the page; the counts match the Coverage Map exactly.
- Each item says where it came from (its final-verification line, and the demo if one) and which Task builds it.
- The plain-words sentence comes from the Coverage Map, not the function name.
- The page is one self-contained HTML file: no external requests.
- A screenshot of the page, taken when the layer is built, is in the `<plan>.V` PR (demo 01).

## Examples
| Input | Expected output |
|-------|-----------------|
| Layer just built, 58 Checks | 58 total · 0 passing · 0 failing · 58 not built yet |
| After 7.3, one 7.2 Check broke | "failing" count 1; that Check open; since-line names it and 7.2 |
| User clicks "failing" | Only the 1 failing Check listed |
| `python3 -m test.walkthrough 7` after a new run | Timestamp and counts update |

## Not shown in the demo
- How the page is built, where the data comes from, and how statuses are worked out; the demo uses made-up data.
- Real Evidence files and thumbnails; the demo shows placeholders.
- Command names (`test.plan_7`, `test.walkthrough`) are examples; the real ones are decided in `how`.
- The demo shows 17 of the Checks and 6 items, not the full set.
- The "Demo state" switcher in the corner is only for the demo.
