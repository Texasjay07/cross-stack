# Spec: /best-options run

## Behaviors
- **Given** a caller's request with one or more questions, **when** `/best-options` runs, **then** it frames a rubric, drafts with arena Phases A–B, attacks with evidence, picks and grafts with arena Phases D–E, and returns 3–4 options per question (never more than 5), a recommendation and one `Also considered:` line.
- **Given** a Foundation Change question, **when** it drafts, **then** a deep option is among the drafts.
- **Given** an attack with no evidence (no quote, codebase fact or probe), **when** it verifies, **then** the attack is dropped and the option stays.
- **Given** the pstack models rule or its lines are missing, **when** it picks seats, **then** every seat runs on the parent model and the run continues.
- **Given** a drafter that produces nothing, **when** it continues, **then** it proceeds with N-1 drafters and notes the dropout.
- **Given** only Claude models, **when** it reaches arena Phase C, **then** it skips the cross-family judge and says so.

## Rules
- Runs once per round for all of that round's questions.
- Reads `skills/arena/SKILL.md` and `skills/interrogate/SKILL.md`; never edits them.
- Attack evidence stays in its own report; the user sees options, the recommendation and one also-considered line.
- Call labels: `Caller:`, `Request:`, `Context:`.
- Listed in `docs/skill-catalogue.md`.

## Examples
| Input | Expected output |
|-------|-----------------|
| grill-how: where does the guessing rule live? | (a) principle-clarify-first ★ · (b) new principle · (c) inside /best-options · Also considered: 3 dropped with reasons |
| cross-plan 1.2 demo menu for plan 6 | 4 ideas shown; video, spec-only and duplicate slides dropped |

## Not shown in the demo
- Real agent runs, timing and cost (faked with fixed sample data).
- The grafting step is summarized, not performed.
