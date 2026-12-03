# Spec: /cross-design, part 1: from the call to the proposal

## Behaviors
- **Given** /cross-design called on existing code with a named area, such as "the grill skills", **when** its explorer finds a real shallow spot there, **then** it writes a self-contained HTML report to the system temp folder, with one card per candidate (badge, before/after, Files, Problem, Solution, Benefits) and a Top recommendation, and asks "Which of these would you like to explore?".
- **Given** /cross-design called on existing code with a named area, **when** no real shallow spot is found there, **then** it says so in chat, saves nothing and changes no code.
- **Given** /cross-design called on existing code with no area named, such as on this repo, **when** its explorer finds a real shallow spot in the git log hot spots, such as the one-line -with-docs skills, **then** it writes the same self-contained HTML report to the system temp folder and asks "Which of these would you like to explore?".
- **Given** /cross-design called on existing code with no area named, **when** no real shallow spot is found in the hot spots, **then** it says so in chat, saves nothing and changes no code.
- **Given** /cross-design called for new work on an empty project, such as "a recipe-sharing app", **when** it proposes the design, **then** it shows a whole-app module map, with each module's interface, what it hides and which tests sit at which seam.
- **Given** /cross-design called for new work in an existing project, such as "add payments", **when** it proposes the design, **then** it shows a map of the new modules and the existing callers that use only their interfaces, such as payments with charge(order) and refund(receipt).

## Rules
- `/cross-design` has two modes: **audit** for existing code and **design-first** for new work, at any size (one change, an area of the code, a whole codebase).
- Audit scope: the area the caller named; otherwise the hot spots of `git log --oneline` (the files and areas that keep changing), widening when there is no clear hot spot.
- Before exploring, it reads `GLOSSARY.md` and the ADRs in `docs/adr/` of the area it is looking at.
- Exploring is done by a sub-agent with a fresh context window, on the model in the `how explorer` line of the pstack models rule, or the parent model when that line is missing.
- A shallow spot is judged with the deletion test: deleting the module would barely change its callers.
- The report is one self-contained HTML file in the system temp folder (`$TMPDIR`, else `/tmp`), named `architecture-review-<timestamp>.html`, opened for the user, with inline CSS and SVG and no external request. Nothing is written to the repo.
- Each card has Files, Problem, Solution, Benefits (locality, leverage, tests), a before/after diagram and one badge: `Strong`, `Worth exploring` or `Speculative`. The report ends with a Top recommendation.
- A candidate that contradicts an ADR appears only with the callout "contradicts ADR-00xx, but worth reopening because…".
- A design-first map gives each module's interface, what it hides, and which tests sit at which seam; callers use only interfaces.
- No module with a single caller is proposed just to look deep (one adapter = hypothetical seam).
- No product code is changed at any point.

## Examples
| Input | Expected output |
|-------|-----------------|
| `/cross-design` on this repo, no area named | Report card for the one-line `-with-docs` skills, badge `Strong` |
| `/cross-design "the grill skills"` | Audit of `skills/grill-*` only |
| `/cross-design` on a repo with no shallow spot in its hot spots | "None found" in chat; no file written |
| `/cross-design "add payments"` on a shop app | Map: `payments` with `charge(order) → receipt`, `refund(receipt)`; callers: checkout page, admin refunds |
| `/cross-design "a recipe-sharing app"` on an empty project | Whole-app map: `recipes`, `accounts`, `sharing` |

## Not shown in the demo
- The layout of the report and of the session; see global demo `plan/plan-8/demos/01-cross-design-session.html`.
- How the explorer reads code, and the exact git-log window.
- What the user does after the report or map: see `02-cross-design-finish.html`.
