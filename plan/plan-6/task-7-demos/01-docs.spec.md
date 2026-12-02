# Spec: Docs match the skills

## Behaviors
- **Given** plan 6's skills are in place, **when** a reader opens `docs/principles.md`, **then** they find a `deep-modules` row, a `## principle-deep-modules` section and its diagram, and the `clarify-first` and `get-specific` sections describe the new rules.
- **Given** `docs/skill-catalogue.md`, **when** a reader looks for the option filter, **then** they find a `/best-options` row.
- **Given** `docs/plan-files.md` and `docs/workflow.md`, **when** a reader looks up a plan's header and statuses, **then** they find `depends-on plans` and `queued`.
- **Given** `docs/images/build.py` is run, **when** it finishes, **then** only `plan-status.svg`, `principle-deep-modules.svg`, `principle-clarify-first.svg` and `principle-get-specific.svg` differ from before.

## Rules
- Every new or changed entry follows its file's existing format.
- Diagrams are drawn only through `build.py`; the new principle gets `p_deep_modules`, listed in `PRINCIPLES`.
- Any other SVG changed by a rebuild is put back.

## Examples
| Input | Expected output |
|-------|-----------------|
| `git diff --stat docs/images` after the rebuild | exactly 4 SVGs plus `build.py` |

## Not shown in the demo
- Final diagram styling (drawn by build.py's own renderer; the slides show sketches).
- Exact section wording (written during execution).
