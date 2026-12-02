# Spec: Docs, glossary and ADR

## Behaviors
- **Given** `README.md`, **when** read after the Task, **then** its Overview table, "Who does what" table, Repo Layout tree, agents install loop and ADR table each contain the research row or line described in `task-3.md`.
- **Given** `docs/skill-catalogue.md`, **when** read, **then** "The cross skills" table has a `cross-research` row.
- **Given** `docs/architecture.md`, **when** read, **then** the agents table has a Research Agent row and a sentence cites ADR 0008.
- **Given** `docs/picking-a-skill.md`, **when** read, **then** "The skills you call yourself" has a `/cross-research` row.
- **Given** `docs/adr/0008-…md`, **when** read, **then** its frontmatter says `status: accepted`.
- **Given** `GLOSSARY.md`, **when** read, **then** the four research entries exist and the intro mentions research.

## Rules
- Only rows and lines are added; no heading, table column or paragraph elsewhere changes.
- Prose uses Research Agent, Research Request, Output Type, Research Scope.
- Lines changed by another session (ADR 0007, Demo Playbook entry) are left as they are.

## Examples
| Input | Expected output |
|-------|-----------------|
| `grep -l "cross-research" README.md docs/skill-catalogue.md docs/architecture.md docs/picking-a-skill.md \| wc -l` | `4` |
| `grep -c "cross-research-chef" README.md` | ≥ `3` (agents table, layout tree, install loop) |
| `grep -c "Research Agent" docs/architecture.md` | ≥ `1` |
| `grep -c "0008" README.md` | ≥ `1` |
| `head -3 docs/adr/0008-research-runs-in-a-background-agent-with-a-fixed-brief.md \| grep -c "status: accepted"` | `1` |
| `grep -c "^\*\*Research Request\*\*\|^\*\*Research Agent\*\*\|^\*\*Output Type\*\*\|^\*\*Research Scope\*\*" GLOSSARY.md` | `4` |
| `git diff --stat -- docs/workflow.md docs/when-it-asks-you.md docs/plan-files.md` | empty |

## Not shown in the demo
n/a
