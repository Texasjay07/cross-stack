# Spec: Decision Tree playbook and pointer sentences

## Behaviors
- **Given** a request whose final state is branching or decision logic, **when** an agent reads `skills/cross-plan/playbooks-demos/decision-tree.md`'s `When To Use`, **then** it picks this playbook instead of a spec-only demo.
- **Given** an agent is following the playbook's `Creation Steps`, **when** it builds a demo, **then** it copies `skills/cross-plan/templates/decision-tree-demo.html` and edits only the `tree-data` block.
- **Given** a tree has more than 12 leaves, **when** the agent follows the `Creation Steps`, **then** it splits the tree into sub-trees, each its own demo (`01-…`, `02-…`).
- **Given** a demo has been filled in, **when** the agent finishes the `Creation Steps`, **then** it has checked every path (with Playwright if available, otherwise by hand), confirmed that the counter shows `✓`, and confirmed that the spec's `Behaviors` match the data block word for word.
- **Given** an agent reads `spec.md`, `interactive-prototype.md` or `slides.md` for a tree-shaped request, **when** it reaches the changed line, **then** the pointer sentence sends it to `decision-tree.md`.

## Rules
- `decision-tree.md` has exactly these headings, in order: `# Demo Playbook: Decision Tree`, `## When To Use`, `## Output`, `## Creation Steps`, `## Show User Steps`, `## Spec File`.
- **When To Use** says all of the following: use it when the final state is branching or decision logic (examples: agent logic, skill flows, routing rules, game AI, validation rules); it covers decision trees (one pass, one outcome) and behavior trees (a repeating agent: sequence, fallback, parallel, repeat); prefer it over a spec-only demo for such logic; it may sit alongside other demos (for example a prototype for the UI plus a tree for the logic); and it is not for linear flows with no branches.
- **Output** follows the other playbooks' wording: one self-contained `.html` file plus its spec file, named `<nn>-<slug>.html` and `<nn>-<slug>.spec.md`, in `plan/plan-<id>/demos/` or `plan/plan-<id>/task-<n>-demos/`. One tree per file.
- **Creation Steps**, in order:
  1. List the branch points, answers and outcomes (or, for a behavior tree, the control nodes, conditions and actions) from `what` so far.
  2. If the tree has more than 12 leaves, split it into sub-trees.
  3. Copy the template to the demo's path.
  4. Fill in only the `tree-data` block, writing each behavior next to its path.
  5. Open the file and check that the counter shows `✓`.
  6. Walk every path: use Playwright if available, otherwise do it by hand. Each path must land on its outcome with no page errors.
  7. Write the spec file, copying the behaviors word for word.
- **Show User Steps**:
  1. `open <path>`.
  2. Give a numbered list of things to try: one walk per main branch, and clicking a behavior.
  3. Give the spec path, and summarize what it adds.
- **Spec File** requires exactly one Given/When/Then behavior per root-to-leaf path (for a behavior tree, per reachable set of condition results), and no behavior without a path. The behaviors are copied word for word from the data block. It follows `./playbooks-demos/spec.md`'s structure.
- The playbook never tells the agent to edit the template itself. A bug in the template is reported, not patched in the demo.
- Existing playbooks: the sentence *If the logic branches (if this, then that, otherwise something else), use `decision-tree.md` instead.* is appended to exactly the three lines below. No other byte in those files changes.

## Examples
| Input | Expected output |
|-------|-----------------|
| `spec.md:4` before | `* **As a demo on its own:** only when every visual playbook is impractical, such as for back-end behavior, data rules, APIs, configuration, or internal refactors with no visible change.` |
| `spec.md:4` after | `… or internal refactors with no visible change. If the logic branches (if this, then that, otherwise something else), use \`decision-tree.md\` instead.` |
| `interactive-prototype.md:6` after | `* Not for back-end-only or non-visual behavior. Use \`spec.md\` for that. If the logic branches (if this, then that, otherwise something else), use \`decision-tree.md\` instead.` |
| `slides.md:4` after | `* The final state is best explained as a sequence: before and after, a structure or architecture, a process, or a set of options. If the logic branches (if this, then that, otherwise something else), use \`decision-tree.md\` instead.` |
| `git diff -- skills/cross-plan/playbooks-demos/video.md skills/cross-plan/SKILL.md` | empty |

## Not shown in the demo
- n/a (this spec is the demo).
