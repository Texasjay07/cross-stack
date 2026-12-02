# Spec: Narrow vs broad part (Task 5.1)

## Behaviors
- **Given** a report with a broad part and a narrow part that uses it, **when** the narrow part cites a broad Finding, **then** it writes `Part <n>·F<k>`, does not research or link-check it again, and counts its sources toward its own 3–6.
- **Given** any part, **when** it is returned, **then** it opens with its own TL;DR of 2–3 sentences, and the report has no overall TL;DR.
- **Given** a broad part, **when** it ends, **then** it ends with `Map of the field` listing camps, key sources and open debates, and cites 8–15 distinct sources.
- **Given** a narrow part, **when** it ends, **then** it ends with `What this means for your decision` and cites 3–6 distinct sources.
- **Given** the Link Checker dropped Findings in a part, **when** the part is returned, **then** its last line is `Link Checker dropped <n> finding(s): <reasons>`. **Given** nothing was dropped, **then** there is no such line.
- **Given** a section over its word cap, **when** the Research Agent trims it, **then** it cuts the lowest-confidence Findings first, then shortens the longest "why" lines, and never cuts a Finding that a recommendation or decision line rests on.
- **Given** an agent caller, **when** the report is returned, **then** `Assumptions` is the last section.

## Rules
- `scope-narrow.md` and `scope-broad.md` differ only in: the ending, the distinct-source range, and the word cap per section (400 or 900). Every other rule is worded identically in both.
- The shared rules are those in `plan/plan-5/demos/01-sample-reports.spec.md` → Rules and `plan/plan-5/demos/02-research-flow.spec.md` → Behaviors, plus the behaviors above.

## Examples
| Input | Expected output |
|-------|-----------------|
| "Get grounded in how dev tools do live reload, then pick one for our plan view." | Part 1 broad (8 sources, field map) → Part 2 narrow (6 sources, recommendation resting on F5 and `Part 1·F2`, decision line, Link Checker line). |

## Not shown in the demo
- The sources are illustrative. Word counts and source counts are demo annotations, not part of the report.
- The sub-agent run (researchers in parallel, then the Link Checker) cannot be seen in the report. The plan's Evidence run checks it.
- The Assumptions section for agent callers is not drawn.
