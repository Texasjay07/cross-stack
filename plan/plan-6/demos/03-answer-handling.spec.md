# Spec: 03 · Handling the user's answer (all 5 grill skills)

## Behaviors
- **Given** a grill question, **when** the user gives a clear answer, **then** the decision and its why are recorded, the gaps it addresses are ticked, and the next question follows.
- **Given** a grill question, **when** the user is not sure because they lack background and says yes to research, **then** /cross-research runs and the same question is asked again.
- **Given** a grill question, **when** the user is not sure because they lack background and says no to research, **then** the agent explains from what is already known and asks the same question again.
- **Given** a grill question, **when** the user says it is too broad or answers vaguely, **then** without being asked, the next round splits it into 2–4 smaller questions.
- **Given** a grill question, **when** the user's answer uses a vague term such as 'deep' or 'clean', **then** the next round asks what that term means concretely.
- **Given** a grill question, **when** the user answers 'ok' or 'good enough', **then** the answer is kept as given, marked 🟡, and only that question stops.

## Rules
- Applies in all 5 grill skills: grill-what, grill-how, grill-what-with-docs, grill-how-with-docs, grill-non-negotiables.
- The agent decides whether 'not sure' means missing background (research or explain, then re-ask) or a question that is too big (split).
- Splitting and chasing vague terms happen without the user asking for them.

## Examples
| Input | Expected output |
|-------|-----------------|
| user: 'deep, not shallow' | next round: 'What does deep mean concretely? e.g. a small interface hiding a lot of behavior?' |
| user: 'I don't really know what I want yet' on a broad question | next round has 2–4 smaller lettered sub-questions, each with a recommendation |

## Not shown in the demo
- How the agent tells missing background apart from a too-broad question: judged per answer.
