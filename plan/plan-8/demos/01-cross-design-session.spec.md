# Spec: A /cross-design session, both modes

## Behaviors
- **Given** `/cross-design` is run with no direction, **when** it starts, **then** it picks where to look from the commit history's hot spots, reads `GLOSSARY.md` and the ADRs, and writes an HTML report to the system temp folder (never the repo), then asks "Which of these would you like to explore?".
- **Given** `/cross-design` is run with a direction (a module, an area, a pain point), **when** it starts, **then** it looks there and skips the hot-spot search.
- **Given** the audit report, **when** the user reads it, **then** each candidate card shows Files, Problem, Solution, Benefits (in terms of locality, leverage and tests), a before/after diagram, and one badge: `Strong`, `Worth exploring` or `Speculative`. The report ends with a Top recommendation.
- **Given** a candidate that contradicts an existing ADR, **when** it is shown, **then** it appears only if the pain is real, with a callout "contradicts ADR-00xx, but worth reopening because…".
- **Given** the user picks a candidate, **when** the grilling starts, **then** the deep version is stated as the default ("Going with …"), and the user is told that going shallow needs "no" plus a one-line reason.
- **Given** a request for new work (design-first), **when** `/cross-design "<request>"` runs, **then** it shows a module map: each module's interface, what it hides, and which tests sit at which interface, plus the callers that use only the interfaces.
- **Given** a proposed module map, **when** the user has not yet approved it, **then** design-first grills them on it (as the audit does on a picked candidate) before "Approve" is offered.
- **Given** an audit that finds no real shallow spot, **when** it ends, **then** it says "none found" in chat and writes no report.
- **Given** an empty project, **when** design-first runs, **then** the map covers the whole app.
- **Given** a deep option would make the user's experience worse, **when** the design is proposed, **then** the experience-preserving choice is used and nothing is recorded about the clash.
- **Given** the user says "no" to the deep option, **when** they give no reason, **then** a one-line reason is asked for before going shallow.
- **Given** a "no" with a lasting reason (one a future agent would need), **when** it is given, **then** an ADR is offered ("Want me to record this as an ADR…?") and written only on yes. A temporary reason ("not today") records nothing.
- **Given** the design is approved or shallow is kept, **when** the session ends, **then** no code has changed, decisions are saved (design file, `GLOSSARY.md` terms, ADR when accepted), and, when run on its own, it asks "Turn this into a plan with /cross-plan? (yes/no)".

## Rules
- `/cross-design` never changes product code.
- It uses Pocock's vocabulary exactly: module, interface, depth, seam, adapter, leverage, locality; deletion test; "one adapter = hypothetical seam, two = real".
- Push strength is very strong: deep is the default, shallow only on the user's "no" + reason.
- The user's experience beats depth.
- No module with a single caller is proposed just to look deep.
- Works at any size: one change, an area of the code, a whole codebase.
- In a skill repo, skills, playbooks and principles count as modules.

## Examples
| Input | Expected output |
|-------|-----------------|
| `/cross-design` on this repo, no direction | Report includes the three `-with-docs` skills as a shallow spot (each is one line: "call X, then domain-modeling"), badge `Strong` |
| `/cross-design` on this repo | A candidate touching `/arena`, `/interrogate`, `/best-options` carries the ADR-0011 callout |
| `/cross-design "add payments"` on a shop app | Map: `payments` with interface `charge(order) → receipt`, `refund(receipt)`; hides Stripe, retries, webhooks; tests at `charge()`, `refund()` |
| `/cross-design "recipe app"` on an empty project | Map: `recipes`, `accounts`, `sharing`, each with interface, hidden parts, tests at interface |
| User: "no" → "throwaway prototype, deleted next month" | ADR offered |
| User: "no" → "not today" | Nothing recorded |

## Not shown in the demo
- The grilling on a design-first map before approval (the demo jumps straight to Approve).
- The real exploration (a fresh sub-agent walking the code) and the real report file in the temp folder; both are faked.
- The real git hot-spot numbers (faked).
- The exact file name and location of a saved design (`design/<name>.md` is illustrative).
- Whether Checks are actually placed at the seams by `/cross-verification` (deferred: Q6 in `context`).
- How `/cross-plan` offers `/cross-design` (demo 02).
