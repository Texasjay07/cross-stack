# Spec: grill-what's new rules

## Behaviors
- **Given** a question's options can be drawn, **when** grill-what asks it, **then** each option has an ASCII sketch in chat; with more than 3 options or when layout, color or motion matters, an HTML page is written to `plan/plan-<id>/demos/sketch-<nn>-<slug>.html` and opened with `open`.
- **Given** the user answers a question with "ok", "fine", "good enough" or an equivalent, **when** grill-what receives it, **then** it stops following up on that question only, keeps the answer as given, marks it 🟡, and continues the other questions.
- **Given** grill-what wants to finish, **when** it reads back, **then** it shows the coverage areas (users, success, failure, edge cases, examples) each ✅ or ❌ and the **Done when** list with 🟡 items marked; it finishes only when every area is ✅ and the user confirms, or the user explicitly says stop; on stop, ❌ areas are listed as open.
- **Given** the user says explain / elaborate / options / "get in the weeds" / a direct question / "I don't understand", **when** grill-what replies, **then** the reply contains a visual where one can be made plus text, and offers research, running it only after a yes.
- **Given** grill-what starts, **when** it prints its first round, **then** it has printed `📖 Applying principle-<name>` for get-specific, get-measurable, get-sharp, clarify-first and prefer-visual-explanation.

## Rules
- The round format (❓ **Qn** - title / ➡️ recommendation, "yes accepts"), the design-tree/frontier text and the Return list are unchanged; additions only.
- The Return gains **Accepted as given:** listing every 🟡 item.
- "ok" to a question is an answer, not a stop for the interview.

## Examples
| Input | Expected output |
|-------|-----------------|
| Q with 3 layout options | 3 ASCII boxes in chat |
| Q with 5 color options | `sketch-01-colors.html` opened |
| "whatever, good enough" on Q3 | Q3 🟡, round continues with Q4 |
| "stop" | Read-back with open areas listed; interview ends |
| "yes" to a read-back with ❌ failure cases | Not finished; asks the failure-case question |

## Not shown in the demo
n/a
