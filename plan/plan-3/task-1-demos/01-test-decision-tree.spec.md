# Spec: Template test, decision tree (route a support ticket)

## Behaviors
- **Given** an English ticket, **when** it is urgent, **then** the on-call agent is paged and it goes to the urgent EN queue.
- **Given** an English ticket, **when** it is not urgent, **then** it goes to the standard EN queue.
- **Given** a ticket, **when** it is in Spanish, **then** it goes to the ES queue.
- **Given** a ticket, **when** it is in any other language, **then** it is auto-translated and goes to the standard EN queue.

## Rules
- The file is a copy of `skills/cross-plan/templates/decision-tree-demo.html` where only the `<script type="application/json" id="tree-data">` block differs.
- The tree uses every decision-tree node type: question (with 2 and 3 answers), action, and outcome.
- The counter reads `4 root-to-leaf paths · 4 behaviors · 1 behavior per path ✓`, computed from the tree itself.
- Clicking each behavior lights up its path and shows the outcome named in its **then**.
- Opened in a 1280px-wide window, node text is at least 11px, and the tree does not scroll sideways.
- No page errors. No external requests.

## Examples
| Input | Expected output |
|-------|-----------------|
| Walk: English → yes | Outcome: Urgent EN queue; path 1 highlighted |
| Walk: other | Outcome: Standard EN queue; path 4 highlighted |
| Remove one behavior from the data block | Counter turns red: `✗ 1 path(s) without a behavior …` |

## Not shown in the demo
- The data is a made-up test tree, not a real feature.
- Keyboard-only use is not required.
