# Spec: Grill skill lines

## Behaviors
- **Given** a grill question, **when** the user answers too broadly or vaguely, **then** the next round splits it into 2–4 smaller questions without being asked.
- **Given** a grill question, **when** the user is not sure because they lack background, **then** research or an explanation is offered and the same question is asked again.
- **Given** an answer with a vague term about what or how (e.g. "deep"), **when** the next round is built, **then** it asks what the term means concretely.
- **Given** a recommendation with no evidence, **when** it is about to be shown, **then** the user is first asked "I'm guessing here; want me to research this first? (yes/no)", and on no it is shown marked `(a guess: nothing researched)`.
- **Given** a grill round with option sets, **when** it is built, **then** its options go through `/best-options` once before the round is shown.

## Rules
- Changes are additions plus two minimal line edits in `principle-get-specific`; no other line changes.
- `grill-what-with-docs` and `grill-how-with-docs` are not edited.
- `grill-how` gains exactly one `**Principles:**` line.
- Research never runs without the user's yes.

## Examples
| Input | Expected output |
|-------|-----------------|
| User: "make it deep, not shallow" | next round: "What does deep mean concretely?" |
| User: "I don't really know what I want yet" on a broad question | next round: 2–4 lettered sub-questions, each with a recommendation |

## Not shown in the demo
- How a real agent judges missing background vs a too-broad question (judged per answer).
- Plan 4's prototype-offer bullet in `grill-how`, which lands before this Task.
