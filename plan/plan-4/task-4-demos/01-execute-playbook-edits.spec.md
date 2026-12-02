# Spec: /cross-execute reuses saved prototypes

## Behaviors
- **Given** an open decision during execution, **when** a `plan/plan-<id>/prototypes/*/README.md` verdict answers that decision, **then** the playbook uses that verdict, builds nothing, and goes to Report.
- **Given** no saved verdict answers it, **when** the playbook builds variants, **then** each part is marked REAL or DUMMY and the verdict is written in the format of `skills/cross-prototype/templates/prototype-readme.md`.
- **Given** an open decision, **when** the playbook decides, **then** it may call `/cross-prototype` instead, which pauses the run to ask the user.

## Rules
- Exactly three additions to `skills/cross-execute/playbooks/prototype.md`, and no line removed:
  1. After step 1, a new step: `1b. Check \`plan/plan-<id>/prototypes/*/README.md\`. If one already answers this decision, use its verdict and skip to Report.`
  2. At the end of step 3: `Mark every part REAL or DUMMY, and write the verdict in the format of \`skills/cross-prototype/templates/prototype-readme.md\`.`
  3. At the end of step 6: `Or call \`/cross-prototype\` instead, which pauses the run to ask the user.`
- No other `/cross-execute` file changes.

## Examples
| Input | Expected output |
|-------|-----------------|
| Open decision "polling or SSE?" with `plan/plan-5/prototypes/01-plan-view-refresh/README.md` picking B | SSE is used and nothing is built |
| Open decision "card or table layout?" with no saved prototype | Throwaway variants, REAL/DUMMY marked, verdict in the template's format |

## Not shown in the demo
n/a
