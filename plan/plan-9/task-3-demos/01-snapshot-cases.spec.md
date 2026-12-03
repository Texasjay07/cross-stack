# Spec: Snapshot cases

## Behaviors
- **Given** a run with fails or errors, **when** `snapshot.py` runs, **then** it writes the PNG and a Markdown block with the heading, total line (run time and commit), image placeholder, link with start command, and one `<details>` per fail and error.
- **Given** a run with no fail or error, **when** it runs, **then** the Markdown has no `<details>` and the total starts `Nothing failing`.
- **Given** Chrome cannot be found, **when** it runs, **then** no PNG is written, the Markdown has `_The snapshot image could not be made: Google Chrome was not found (set CHROME_PATH)._` where the image would be, and it exits 0.

## Rules
- The image placeholder is exactly `{{SNAPSHOT_URL}}`.
- No absolute path (`/Users/…`) and no Evidence file content appears in the PNG's text or the Markdown.
- The PNG is 960 CSS px wide at device scale 2, shows the strip and the tree with bad branches open, and no filters or detail panel.

## Examples
| Input | Expected output |
|-------|-----------------|
| 2 fail, 1 error of 26 | 3 `<details>`; total as slide 2 |
| 26 pass | slide 3 |
| `CHROME_PATH` unset, no Chrome installed | slide 4; exit code 0 |

## Not shown in the demo
- The PNG itself: demo 03.
