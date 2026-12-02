# Spec: Sample research reports

## Behaviors
- **Given** a brief with any part, **when** `cross-research-chef` returns, **then** each part opens with a TL;DR of 2–3 lines.
- **Given** a finding in any Output Type section, **when** the report is returned, **then** it shows ≥ 1 source, each with its kind (primary, practitioner or forum), its date, and a sign that the link was opened.
- **Given** a claim that a recommendation or "what this means" line rests on, **when** the report is returned, **then** that claim has ≥ 2 independent sources and the line names the findings it rests on by id.
- **Given** a finding, **when** the report is returned, **then** it has a confidence label (high, medium or low) and a one-line reason.
- **Given** a source more than ~3 years old on a fast-moving topic, **when** it is cited, **then** it is flagged as stale.
- **Given** sources that disagree, **when** the report is returned, **then** both sides are shown with their sources, and the report says which side is stronger and why.
- **Given** no reliable source exists for a point, **when** the report is returned, **then** it says "no reliable source found" and labels any reasoning as unsourced and low confidence.
- **Given** a question about the project's own code or conventions that the brief has no facts for, **when** the report is returned, **then** it says the brief lacked the facts and names exactly what is missing.
- **Given** a `narrow` part, **when** it ends, **then** it ends with "what this means for your decision", using ~3–6 sources.
- **Given** a `broad` part, **when** it ends, **then** it ends with a map of the field (camps, key sources, open debates), using ~8–15 sources.

## Rules
- Section shapes. In a `broad` part the item counts below are minimums and maximums. In a `narrow` part each section needs only ≥ 1 item, and the maximums still hold. A type marked closest fit has `(closest fit)` in its heading, for example `### options (closest fit)`.
  - `principles`: 3–7 principles (one-line rule + why it holds + source), ending with which ones bear on the request.
  - `best-practices`: 3–7 practices (who does it, why, trade-off), ending with what is common and what is contested.
  - `standards`: each standard by name, version or body, formal or de facto, with what it requires (MUST vs. SHOULD), ending with whether the request's case is covered.
  - `examples`: 3–6 real cases (what they did, link, relation), ending with the pattern across them.
  - `options`: a comparison table of 2–5 options × criteria from the decision, ending with one recommendation that names the findings it rests on.
  - `explanation`: the finding, then a causal chain with every step sourced, ending with a one-line "so what".
  - `answer`: the direct answer in ≤ 2 sentences first, then the evidence, ending with confidence and what would change the answer.
- Each Output Type section is ≤ 400 words for `narrow` and ≤ 900 for `broad`. Tables are not counted.
- Each part opens with a TL;DR of 2–3 sentences.
- Finding ids are `F1…Fn`, numbered through the whole part across all its type sections.
- A Finding in the Markdown report has this shape:
  ```
  **F3** · medium: SSE keeps one connection open, and some proxies buffer it.
    _Why medium: primary source, but proxy behaviour varies._
    - [MDN: Using server-sent events](https://…) · primary · 2026-05
  ```
  Confidence is `high`, `medium` or `low`. Kind is `primary`, `practitioner` or `forum`. The date is `YYYY-MM`, or `YYYY` when only the year is known. A source dated more than 36 months before the run date is marked `⚠ stale`.
- The notices use these exact strings: `No reliable source found`, `⚖ Sources disagree`, `⚠ The brief lacked the facts needed`.
- Distinct sources per part: 3–6 for `narrow` and 8–15 for `broad`. Fewer is allowed only when the part carries `No reliable source found`.
- "Independent" means a different author or organisation. Two pages from the same site count as one source.
- Never: a hallucinated citation, an unsourced finding presented as fact, a recommendation that does not name its findings, a hidden conflict, or pasted context sent word for word in a web query.

## Examples
| Input | Expected output |
|-------|-----------------|
| "Would I need a hook to make sure steps get copied into the to-do list?" (narrow; standards, examples) | Tab 1: TL;DR, standards with a shown conflict and a "covered?" ending, examples with a pattern, and a decision ending. |
| "Get into the weeds on how people write LLM evals" (broad; principles, best-practices, standards) | Tab 2: three sections, one stale-flagged source, and a field map (camps, key sources, open debates). |
| "What are my choices for serving a local HTML preview with live reload?" (narrow; options) | Tab 3: a comparison table and one recommendation naming F1 and F2. |
| "Explain why the plan view uses polling instead of websockets" (narrow; explanation) | Tab 4: a missing-repo-facts notice, a sourced causal chain, a "no reliable source found" note, and a decision ending. |

## Not shown in the demo
- The sources are illustrative. Real runs cite real, opened links, and the "✓ opened" mark stands for that check.
- Word counts are shown as labels. The real report needs no counter, but must stay within the caps.
- The `answer` and `principles`-only shapes are not shown on their own tab. `answer` follows the Rules above.
- In real use the report arrives as Markdown in chat, not as HTML. The page only lays it out for review.
- Tab 2 is an excerpt: it shows 2 principles and 1 best-practice to keep the page short. A real broad report has ≥ 3 of each.
- Reports are mocked for 4 examples only (example 5, `answer`, follows its Rule). A part can have several Output Types in any combination.
