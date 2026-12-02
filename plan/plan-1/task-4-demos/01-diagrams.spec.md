# Spec: Diagrams

## Behaviors
- **Given** the repo after this Task, **when** `python3 docs/images/build.py` runs, **then** it exits 0 and the working tree is unchanged afterwards (the committed SVGs equal the generated ones).
- **Given** `pick-a-skill.svg`, **when** opened, **then** it shows a question node "Need findings with sources?" reached from "Just thinking: what is unclear?" by a "no" edge, and a command node `/cross-research` reached from that question by a "yes" edge. All earlier nodes and edges are still present.
- **Given** `agents.svg`, **when** opened, **then** it shows a node "Research Agent / answers a Research Request" with a two-way edge from "Claude in your session", beside "Execution Agent / coordinates the run". All earlier nodes and edges are still present.

## Rules
- Only `pick()` and `agents()` change in `build.py`.
- Node kinds used: `judge` for the question, `cmd` for the command, `step` for the agent.
- No new import, class, or helper in `build.py`.
- No node or label overlaps another in either SVG.

## Examples
| Input | Expected output |
|-------|-----------------|
| `python3 docs/images/build.py; git status --short docs/images/` | empty (nothing regenerated differently) |
| `git diff --stat docs/images/` (against the pre-Task commit) | exactly `build.py`, `pick-a-skill.svg`, `agents.svg` |
| `grep -c "cross-research" docs/images/pick-a-skill.svg` | ≥ `1` |
| `grep -c "Research Agent" docs/images/agents.svg` | ≥ `1` |
| `git diff docs/images/build.py \| grep -c "^+import\|^+from"` | `0` |

## Not shown in the demo
- Exact pixel positions. The slides sketch where the nodes go; `build.py`'s grid decides the coordinates.
