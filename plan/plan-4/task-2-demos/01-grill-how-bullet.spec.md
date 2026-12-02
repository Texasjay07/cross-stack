# Spec: /grill-how offers /cross-prototype

## Behaviors
- **Given** `/grill-how` is asking a how question that has 2 or more real approaches and no codebase pattern, **when** it asks, **then** it also offers `/cross-prototype` with a yes/no.
- **Given** the user says "not sure", "options" or "try it" about a how question, **when** `/grill-how` replies, **then** it offers `/cross-prototype` with a yes/no.
- **Given** the user says yes, **when** `/grill-how` calls `/cross-prototype`, **then** the call is `Caller: grill-how`, `Request:` the question, `Demo:` any demo paths in its input, `Context:` the decisions so far.
- **Given** the user says no or does not answer, **when** the round goes on, **then** `/cross-prototype` is not run.

## Rules
- The bullet is appended as the last item of `## Non-Negotiables` in `skills/grill-how/SKILL.md`, with exactly this text:
  ```
  - **Offer a prototype**: when a how question has 2 or more real approaches and the codebase sets no pattern for it, or the user says "not sure", "options" or "try it", offer **`/cross-prototype`** with a yes/no, and never run it without a yes. On yes, call it with `Caller: grill-how`, the question as `Request:`, any demo paths the input names as `Demo:`, and the decisions so far as `Context:`.
  ```
- `git diff skills/grill-how/SKILL.md` shows exactly one added line and no removed line.
- `skills/grill-how-with-docs/SKILL.md` is byte-for-byte unchanged.

## Examples
| Input | Expected output |
|-------|-----------------|
| How question "which queue library?", with 3 viable libraries and none in the repo | The offer appears |
| How question "tabs or spaces?", with an `.editorconfig` in the repo | No offer: the codebase sets the pattern |
| The user says "no" to the offer | No `/cross-prototype` call |

## Not shown in the demo
n/a
