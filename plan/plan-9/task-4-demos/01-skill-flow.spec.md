# Spec: `/cross-verification` v2 text

## Behaviors
- **Given** a project with no layer, **when** the skill runs, **then** it weighs the layer's structure and the Seam Map through `/best-options` then `/weigh-options`, adds a runner that writes a Run Record, writes Coverage Maps in the fixed shape and a Seam Map, and every decision leaves a `Decisions` line.
- **Given** an existing layer, **when** the skill runs, **then** it reshapes the Coverage Maps without losing a row, brings old Checks up to plain-words messages and honest errors without weakening or renaming them, and builds or updates the Seam Map.
- **Given** a Check to write, **when** the Verification Handler decides how it reaches the code, **then** it runs `/weigh-options` with the rubric, and the Check sits at the chosen seam.
- **Given** the run ends, **when** the skill returns, **then** the summary includes the Seam Map's path and the command to open the Layer View.

## Rules
- Rubric, exactly: sits at a seam · catches the behavior breaking · survives a rename inside the module · cost to run.
- Playbook choice and batching are not weighed.
- The "Only the Verification Layer", "Red first" and "Impartial judge" bullets are unchanged word for word.
- Only conflicting lines of the existing text change.

## Examples
| Input | Expected output |
|-------|-----------------|
| A fixture plan with 2 Tasks on an empty project | layer with runner, Run Record, 1 Coverage Map in the fixed shape, a Seam Map, ≥ 2 `Decisions` lines |
| This repo's layer (plans 1–5) | maps reshaped, row count per map unchanged, every old Check name present |

## Not shown in the demo
- The exact sentences of the new text (written during the Task).
