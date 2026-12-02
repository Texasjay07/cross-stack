# Spec: Conjure section shapes (Task 5.2)

## Behaviors
- **Given** a part with Output Type `<type>`, **when** its researcher follows `conjure-<type>.md`, **then** it searches the type's "look first" sources before its "then" sources.
- **Given** a researcher's section, **when** it is returned, **then** it follows its type's Output Shape and ends with that type's ending.
- **Given** a narrow part, **when** a section is written, **then** it needs ≥ 1 item. **Given** a broad part, **then** the shape's minimums apply. The maximums apply in both.
- **Given** a type the skill marked as closest fit, **when** its section is written, **then** the heading reads `### <type> (closest fit)`.

## Rules
| Type | When To Use (SKILL.md step 3.4) | Look first | Then | Output Shape | Ends with |
|---|---|---|---|---|---|
| principles | "get into the weeds", "dig into" | foundational papers, books, official design docs | practitioner essays | 3–7 principles: one-line rule + why it holds + source | which ones bear on the request |
| best-practices | "get into the weeds", "dig into" | named projects' docs and engineering blogs, conference talks | forums, only to confirm something is common | 3–7 practices: who (named) + why + trade-off | what's common vs. contested |
| standards | "not sold on this", "is this how it's done", "would I need …"; "get into the weeds" | standards bodies (IETF, W3C, ISO, ECMA), official vendor specs | dominant tools' docs as de facto standards | each standard: name, version or body · formal or de facto · what it requires (MUST vs SHOULD) | whether the request's case is covered |
| examples | "come up with examples", "different ways", "what do others do"; after standards | public repos (source code), case studies, postmortems | blog write-ups | 3–6 real cases: what they did + link + how it relates | the pattern across them |
| options | "what are my choices", "which approach" | each option's official docs | practitioner comparisons | comparison table: 2–5 options × criteria from the decision | one recommendation naming the Findings it rests on |
| explanation | "does X guarantee …", "why", "what does this mean", "explain" | specs, source code, official docs | expert explainers | the finding, then a causal chain with every step sourced | a one-line "so what" |
| answer | "which one should I use", "tell me" | the primary source that settles it fastest | one confirming source | the direct answer in ≤ 2 sentences first, then the evidence | confidence + what would change the answer |

- Each conjure file has exactly `## When To Use`, `## Steps`, `## Output Shape` and `## Checks`, in that order.
- No conjure file restates a shared rule from the scope playbooks. It may point to "the scope playbook".

## Examples
| Input | Expected output |
|-------|-----------------|
| Example 3 (options) | A table of 2–5 options, then `**Recommendation: X**` naming its Findings. |
| Example 5 ("Which Python version …? Just tell me.") | `**Answer:**` in ≤ 2 sentences, then evidence, then confidence and what would change the answer. |
| Example 2 (broad; principles, best-practices, standards) | ≥ 3 principles, ≥ 3 practices and ≥ 1 standard, each section with its ending. |

## Not shown in the demo
- The snippets are illustrative and short. Real sections follow the shared rules (full Finding format and sources) from the scope playbooks.
- The `## Checks` content of each file is not drawn. It checks the Output Shape row above before handing back.
