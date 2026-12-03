# Spec: /weigh-options

## Behaviors
- **Given** a caller passes one decision and a rubric, **when** `/weigh-options` runs, **then** it writes exactly 3 options that differ in approach, scores each against every rubric line, picks one, and returns one line `chose <X> over <Y>, <Z> because <reason>`.
- **Given** the caller gives no rubric, **when** it runs, **then** it uses: smallest change, fits the plan, fits the existing code, easy to undo.
- **Given** fewer than 3 real options exist, **when** it runs, **then** it still writes 3, and marks any that is clearly unfit as such in its scores rather than inventing a fit.

## Rules
- No sub-agents and no web research.
- The output is the score table plus the one `chose … because …` line; where it is saved is the caller's choice.
- The skill is generic: it names no cross skill, so plan 9 can reuse it unchanged.

## Examples
| Input | Expected output |
|-------|-----------------|
| "Where does the PR template live?" + the default rubric | 3 options scored; `chose templates/pr-body.md over a /write-pr skill, .github/pull_request_template.md because …` |

## Not shown in the demo
- The scoring scale (the demo uses 1–3) is the skill's choice, as long as it is the same for every option.
