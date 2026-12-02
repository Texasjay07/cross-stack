# Spec: Decision Tree demo playbook

## Behaviors
- **Given** a request whose final state is branching or decision logic (conditions that lead to different outcomes), **when** cross-plan step 1.2 picks demo playbooks, **then** it picks `decision-tree.md` instead of a spec-only demo.
- **Given** a request that has both a UI and branching logic behind it, **when** cross-plan picks demo playbooks, **then** it may pick `decision-tree.md` alongside another playbook (for example `interactive-prototype.md`).
- **Given** a tree demo has been made, **when** the user opens its `.html` file in a 1280px-wide window, **then** every node shows its label, node text is never smaller than 11px, and the whole tree is visible without horizontal scrolling whenever it fits at 11px. If it does not fit, only the tree area scrolls sideways.
- **Given** a decision-tree demo is open, **when** the user picks an answer at each branch point, **then** the path taken is highlighted from the root to one outcome, and that outcome is shown in words.
- **Given** a behavior-tree demo is open, **when** the user picks success or failure for each condition it reaches, **then** the nodes ticked are highlighted, each ticked node shows what it returned (success or failure), and the resulting action or loop end is shown in words.
- **Given** a tree demo is open, **when** the user clicks a behavior from the attached spec, **then** the tree highlights that behavior's path.
- **Given** a case has been walked, **when** the user clicks "Start over", **then** all highlighting and answers are cleared.

## Rules
- The playbook lives at `skills/cross-plan/playbooks-demos/decision-tree.md` and has exactly the sections of `skills/cross-plan/templates/playbook-demo.md`, in order: `When To Use`, `Output`, `Creation Steps`, `Show User Steps`, `Spec File`.
- The playbook covers both styles: decision trees (question nodes, answer-labelled branches, outcome leaves) and behavior trees (sequence, fallback and repeat/parallel control nodes, plus condition and action nodes).
- Its output is one self-contained `.html` file (all CSS and JavaScript inline, no external requests) named `<nn>-<slug>.html`, plus `<nn>-<slug>.spec.md`, in the same demo folders as the other playbooks.
- The attached spec has **exactly one** Given/When/Then behavior per root-to-leaf path in the tree (for a behavior tree: per distinct combination of condition results that leads to a distinct result), and **no** behavior that does not match a path.
- The `When To Use` section names branching or decision logic as the trigger (examples: agent logic, skill flows, routing rules, game AI, validation rules), says it is preferred over a spec-only demo for that, and says it may be combined with other demos.
- Existing playbooks change only by a one-sentence pointer to `decision-tree.md` where their `When To Use` could otherwise claim tree-shaped requests (at least the "data rules" line in `spec.md`). No other line in an existing playbook changes.
- The playbook tells the agent to split any tree with more than 12 leaves into smaller sub-trees, each its own demo.
- The demo works when opened as a local file in current Chrome and current Safari on macOS.
- Sample 1 matches cross-plan's actual step 1.3 in `skills/cross-plan/SKILL.md`: every branch and action in that step appears in the tree, and the tree has none that the step lacks. Sample 2 (agent loop) is illustrative and need not match `/cross-execute`.
- Node visuals follow the repo's diagram style in `docs/images/`: amber pills for questions/conditions, blue boxes for actions, green for outcomes, purple for control nodes.
- Two worked samples are made by following the playbook: a decision tree of cross-plan step 1.3 (revision loop) and a behavior tree of a Task-running agent loop. The user approves both.

## Examples
| Input | Expected output |
|-------|-----------------|
| Request: "if a Task fails verification, retry up to 2 times, then ask the user" | `decision-tree.md` is chosen; demo has one behavior per path (pass / retry / ask) |
| Request: "add a settings page with a dark-mode toggle" | `decision-tree.md` is not chosen (no branching logic); `interactive-prototype.md` is |
| Request: "a checkout page that applies discounts: >$100 → 10%, member → 5%, else none" | Both `interactive-prototype.md` (the page) and `decision-tree.md` (the discount rules) |
| Sample 1 tree (step 1.3) | 2 paths, 2 behaviors: satisfied → step 1.4; not satisfied → ask what to change and what misses the final state, run /grill-what and add reasons to "why this result", update, re-show, ask again |
| Sample 2 tree (8 leaves) at a 1280px window | Node text is 11px; the tree area scrolls sideways; the page itself does not |
| Sample 2 tree (agent loop) | 4 paths, 4 behaviors: no Tasks → stop; pass → mark done; fail & retries < 2 → retry; fail & retries = 2 → ask user |

## Not shown in the demo
- The playbook file `decision-tree.md` itself and its wording: the demo only shows what the playbook produces.
- The one-sentence pointer edits to existing playbooks.
- How cross-plan chooses this playbook over others (shown only as rules and examples above).
- Parallel nodes in behavior trees: the sample uses sequence, fallback and repeat only.
- The two samples in the demo are prototypes; the real worked samples are made later by following the finished playbook.
