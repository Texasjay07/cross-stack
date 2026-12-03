# Spec: Docs match the skills (Task 8.6)

## Behaviors
- **Given** the docs after Task 8.6, **when** a reader opens `docs/architecture.md`, **then** a `## What every cross skill carries` section follows `## The three skills`. It quotes the philosophy header exactly as the skills use it, says that every decision step carries the push in its own text, names the two push strengths and experience over depth, names `cross-mode`, `cross-eval`, `cross-map` and `cross-prototype` as bound by it, and links `principle-deep-modules` and ADR 0013.
- **Given** `docs/skill-catalogue.md`, **when** a reader scans the first table, **then** a `cross-design` row says it audits or designs deep modules, never changes code, and is adapted from Matt Pocock's `improve-codebase-architecture`.
- **Given** `docs/picking-a-skill.md`, **when** a reader looks for what to type, **then** the table has a `/cross-design` row, and the note under it says `/cross-plan` can start it, only on the user's yes.
- **Given** `python3 docs/images/build.py` is run, **when** `pick-a-skill.svg` is opened, **then** it shows "Designing modules, or code feels tangled?" → `/cross-design`, plus every node it had before, including "Need findings with sources?" → `/cross-research` and the `/cross-prototype` node.
- **Given** `docs/workflow.md`, **when** a reader reads step 3 of Part 1, **then** the row says the user is first asked whether to run `/cross-design` when the plan adds or changes a module other code calls, and that the user says yes or no.
- **Given** `README.md`, **when** a reader reads the skill table and the repo layout, **then** both mention `cross-design`.
- **Given** `docs/principles.md`, **when** a reader reads the `deep-modules` row, **then** its summary names the strong and very strong push and experience over depth, and *Used by* includes `cross-design`, `cross-execute`, `grill-how` and `grill-non-negotiables`.

## Rules
- Only the lines named in `plan/plan-8/task-6.md` change or are added; `README.md` only gains lines.
- `build.py`: only `pick()` changes; no new import or class.
- After `build.py` runs, `pick-a-skill.svg` is the only SVG that differs from its committed version, and the output has no `OVERFLOW`.
- The header sentence in `docs/architecture.md` is character-for-character the one in the skills.
- No dependency or lock file changes.

## Examples
| Input | Expected output |
|-------|-----------------|
| `grep -n "What every cross skill carries" docs/architecture.md` | one heading line, after `## The three skills` |
| `grep -c "cross-design" docs/skill-catalogue.md` | ≥ 1 |
| `python3 docs/images/build.py && git status docs/images` | only `pick-a-skill.svg` (and `build.py`) modified |
| `git diff README.md` | only `+` lines |
| The `deep-modules` row in `docs/principles.md` | contains "very strong" and "cross-design" |

## Not shown in the demo
- The exact wording of each added line; the slides show the intended content, and close wording is acceptable.
- The exact grid position of the new node in `pick-a-skill.svg` (the slide is a sketch, not `build.py` output).
- Plan 4's and plan 6's own edits to the same docs, which land first.
- Whether `calls.svg` and the `## principle-deep-modules` section are also updated (open questions for the user).
