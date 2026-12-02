# Spec: cross-plan text changes

## Behaviors
- **Given** any step in sections 0–6 starts, **when** the agent reads its `Principles:` line, **then** it reads each named `skills/principle-<name>/SKILL.md` and prints `📖 Applying principle-<name>` per principle before the step's work.
- **Given** step 0 runs, **when** the plan file is created, **then** the agent runs `python3 <skill-dir>/tools/serve-plan.py <project-root>` and `open <url>?plan=plan/plan-<id>.md`.
- **Given** a user message with more than one point, **when** cross-plan processes it (any step), **then** it prints a table (point → plan field), writes fits-no-field points to `## Context` as `- [tag] text`, and asks about unplaceable points.
- **Given** step 1.2 starts, **when** demos are first discussed, **then** a menu of ≥3 demo ideas with playbooks is shown, the agent names which it starts with, and asks which others the user wants.
- **Given** a demo is approved in 1.3, **when** the loop continues, **then** ≥2 new ideas are offered with "another, or enough?"; only an explicit "enough" ends the loop.
- **Given** the user asks to explain / elaborate / get options, **when** cross-plan replies, **then** it applies `principle-clarify-first` and `principle-prefer-visual-explanation`.

## Rules
- Step numbering 0–6 unchanged; no step removed or renamed.
- Non-Negotiables gain exactly three bullets: read-and-announce principles; extraction table; apply clarify-first and prefer-visual-explanation on explain/elaborate/options.
- `## Principles` end section in `skills/cross-execute/SKILL.md`'s format, listing every principle named in any step with its steps.
- `templates/plan.md` and `templates/sub-plan.md` gain `## Context` with the note: one tagged line per entry; tag = the part of the plan it could affect; not a scratch pad.
- Sketch files `sketch-<nn>-<slug>.html` are never added to Final Verification.
- No to-do, checklist or hook text is added or changed.

## Examples
| Input | Expected output |
|-------|-----------------|
| grep `Principles:` in SKILL.md | one hit per step in sections 0–6 |
| Step 1.2 text | contains "at least 3", "which it will start with", "another, or enough" |
| templates/plan.md | contains `## Context` |

## Not shown in the demo
n/a
