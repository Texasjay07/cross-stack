# Spec: Ingrained decision steps

## Behaviors
- **Given** any of the 9 existing cross and grill skills (`cross-plan`, `cross-execute`, `cross-verification`, `cross-research`, `grill-what`, `grill-how`, `grill-non-negotiables`, `grill-what-with-docs`, `grill-how-with-docs`), **when** its `SKILL.md` is opened, **then** a one-line design-philosophy header ("deep modules, tested at their seams", naming `principle-deep-modules`) appears before its first `##` section.
- **Given** a ● step (list under Rules), **when** `principle-deep-modules` is deleted, **then** the step's own text still tells the agent a concrete deep-module action (offer the deep option first, name an interface, put a Check at a seam, flag a module that only one caller uses), not only "apply the principle".
- **Given** a `how` question that is a Foundation Change, **when** `/grill-how` (or `/cross-plan` 3.1) builds its options, **then** one option is the deep way, listed first and recommended, with one line on why, unless it makes the user's experience worse, in which case the better-experience option is recommended.
- **Given** a Foundation Change in a plan, **when** `/cross-plan` reaches 3.1, **then** the user is asked "run `/cross-design` on this first?" before `/grill-how-with-docs` runs, and `/cross-design` runs only on a yes.
- **Given** a proposed Task in `/cross-plan` 4.1 that adds a module only one caller uses, or whose interface is as big as its body, **when** the Task list is shown in 4.3, **then** that Task is flagged.
- **Given** an execution entry outside any Task that adds a module or changes an interface, **when** `/cross-execute` 3.1 or 3.2 meets it, **then** it stops with `needs-human` rather than doing it.
- **Given** a run of `/cross-execute`, **when** it wraps up (step 4), **then** the report lists every leaked seam: an interface that drifted from the plan, a module only one caller uses, or a Check that tests internals (none = "no seam leaks").
- **Given** a typo fix or a reworded step run through `/cross-plan`, **when** it completes, **then** no ● text fires: no `/cross-design` offer and no deep option.

## Rules
- ● steps (approved by the user: 12 now, plus 4 waiting on Q6):
  - `cross-plan`: 1.2, 1.4, 3.1, 3.2, 4.1, 4.2, 4.4
  - `cross-execute`: 3.1, 3.2, 4 (step 2 is ○: it only hands off to `/cross-verification`)
  - `cross-verification`: 3, 4, 5, 6 (all wait on Q6, tests at the seams, deferred; decided only once Q6 is)
  - `cross-research`: none (step 5 is ○: research never decides a design; the push lives in the caller)
  - `cross-mode`: none (empty file; covered by the future-cross-skills rule)
  - `grill-how` option building; `grill-non-negotiables` category list (+ "interfaces that must not change")
- Every ○ step is unchanged by this work, apart from the header line.
- Never apply the push to `cross-plan` step 2 (Identify The Delta).
- No ● text may produce a speech about depth: at most one line of "why deep" per recommendation.
- No ● text may cause a module that only one caller uses to be created to look deep.
- The user's experience beats depth in every ● step.
- A written rule requires every future cross skill (`cross-design`, `cross-prototype`, `cross-eval`, `cross-map`, `cross-mode`) to carry the header and to write the push into its own design, structure, Task-boundary and test steps.
- Plan 6's 4 moments (3.1 Principles line, best-option rubric, 4.1 Principles line, prototype "deep way") are kept. Plan 8 adds to them and replaces none of them.

## Examples
| Input | Expected output |
|-------|-----------------|
| `/cross-plan "add login"` (new `auth` module that 6 places call) | 3.1 asks "run `/cross-design` first?"; options list "auth module (deep)" first and recommended; 4.1 gives `auth` its own Task, with Checks on `signIn/signOut/currentUser` |
| `/cross-plan "fix a typo in grill-what"` | no `/cross-design` offer, no deep option, no seam rule fires |
| 4.1 proposes Task "add `formatDate` helper used by 1 file" as a new module | flagged in 4.3: a module only one caller uses |
| Deep option makes the user click through an extra screen | the better-experience option is recommended; at most one line notes the depth trade-off |
| `principle-deep-modules/SKILL.md` deleted, then 4.1 is read | the "Own seam" rule is still in 4.1's text |
| Execution sub-agent wants to import another Task's module internals | stops and asks (`needs-human`) |

## Not shown in the demo
- The exact wording of every header and ● step (written during execution; the slides are illustrative).
- Where the future-skills rule is written down (a `how` question for step 3).
- Whether `cross-verification` 3–6 belong to this plan (Q6, deferred until other plans are further along).
- The very strong push inside `/cross-design` itself (covered by demo 01).
- How plan 6's gentle principle text is turned up to "strong" (a `how` question).
