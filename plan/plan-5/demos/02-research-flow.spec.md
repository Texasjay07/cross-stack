# Spec: How cross-research-chef handles one researched point

## Behaviors
- **Given** a point the chef is researching, **when** it is about this project's own code and the brief holds the facts, **then** it is answered from the brief and cited as 'from brief'.
- **Given** a point the chef is researching, **when** it is about this project's own code and the brief lacks the facts, **then** the report says so and names exactly what is missing.
- **Given** a point the chef is researching, **when** no reliable source is found, **then** the report says 'no reliable source found' and labels any reasoning as unsourced and low confidence.
- **Given** a point the chef is researching, **when** reliable sources disagree, **then** both sides are shown with their sources and the stronger side is named with a reason.
- **Given** a point the chef is researching, **when** a recommendation rests on it and it has at least 2 independent sources, **then** it is used in the recommendation and named there by id.
- **Given** a point the chef is researching, **when** a recommendation would rest on it but it has only 1 source, **then** it is kept as single-source context and not used to recommend.
- **Given** a point the chef is researching, **when** its newest source is more than 3 years old on a fast-moving topic, **then** the finding is kept, the source is flagged stale and the confidence is lowered.
- **Given** a point the chef is researching, **when** its sources are reliable, agree and are current, **then** the finding is shown with each source's kind, date and a confidence label with its reason.

## Rules
- Every point the chef researches ends in exactly one of the 8 outcomes in the tree.
- A finding counts as "reliably sourced" only once its link has been opened and says what the finding claims.
- "Independent" sources are sources from different authors or organisations; two pages from the same docs site count as one.
- A finding answered from the brief is cited as `from brief`. It needs no web source, but must quote or name the pasted fact it rests on.

## Examples
| Input | Expected output |
|-------|-----------------|
| "Why does the plan view poll?" with no code pasted in the brief | Path 2: the report names `serve-plan.py` and any ADR as missing facts. |
| "Hook needed?" where the docs and a forum thread disagree | Path 4: both sides are shown, and the docs side is named stronger because it is primary. |
| Live reload options, where recommendation A rests on F1 + F2 | Path 5: the recommendation names F1 and F2. |
| An eval standard whose only source is HELM (2022) | Path 7: HELM is flagged stale, and the confidence is lowered to medium or low. |

## Not shown in the demo
- The stale check (paths 7 and 8) also applies to findings in paths 4–6. The tree checks it in one place only, to stay readable.
- How many searches the chef runs before deciding "no reliable source found" is not shown, and is decided in `how`.
- How each finding is turned into a section shape and a part ending (TL;DR, narrow decision line, broad field map) is shown in demo 01, not here.
