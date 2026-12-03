# Spec: Grill skills and headers (Task 8.5)

## Behaviors
- **Given** any of the 7 files (`grill-how`, `grill-non-negotiables`, `grill-what`, `grill-what-with-docs`, `grill-how-with-docs`, `cross-verification`, `cross-research`), **when** its `SKILL.md` is opened, **then** the first non-blank line after the frontmatter's closing `---` is exactly `> Designs for deep modules: small interfaces hiding a lot, tested at their seams (`principle-deep-modules`).`
- **Given** a `grill-how` round whose question is a Foundation Change (it adds a module other code calls, changes what a module exposes, or moves behavior between modules), **when** the options are shown, **then** one option is the deep module, listed first and recommended, with at most one line on why.
- **Given** a `grill-how` round whose question is not a Foundation Change, **when** the options are shown, **then** no option is labelled deep and depth is not mentioned.
- **Given** a deep option that makes the user's experience worse, **when** `grill-how` recommends, **then** it recommends the better-experience option and records nothing about the clash.
- **Given** a change inside one module that changes no interface, **when** `grill-how` recommends, **then** it recommends the smallest change that works (ADR 0013).
- **Given** a `grill-non-negotiables` run on a plan that changes a module others call, **when** it probes the categories, **then** it asks about interfaces that must not change.
- **Given** `principle-deep-modules` is deleted, **when** `grill-how` is read, **then** its own bullet still states all five parts of the rule.

## Rules
- The header string is byte-identical across all 7 files, and across Tasks 8.3 and 8.4 (`cross-plan`, `cross-execute`).
- `grill-how` gains exactly: the header (plus one blank line), one Non-Negotiable bullet appended after plans 6 and 4's bullets, and `principle-deep-modules` appended to plan 6's `**Principles:**` line.
- `grill-non-negotiables` gains exactly: the header (plus one blank line), and `* interfaces that must not change (what callers pass in and get back)` directly after `* existing behavior that must not change`.
- `grill-what`, `grill-what-with-docs`, `grill-how-with-docs`, `cross-verification` and `cross-research` gain only the header (plus one blank line).
- No existing line in any of the 7 files is changed, moved or removed.
- Added text never uses the words "checklist", "to-do" or "hook".
- A module that only one caller uses is never proposed just to look deep.

## Examples
| Input | Expected output |
|-------|-----------------|
| `grill-how` on "add login": where does login live? | a) `auth` module (deep) listed first and recommended, one line why |
| `grill-how` on "what should signIn's error say?" | two wording options, no depth mention |
| `grill-how` on sharing, where the deep option adds a confirm dialog | one-click option recommended |
| `grill-how` proposing "`loginHelper` used only by the login page" as a module | not allowed |
| `grill-non-negotiables` on plan 8 | asks whether `/cross-plan`'s inputs and outputs must stay the same |
| `git diff skills/cross-research/SKILL.md` | only the header line and one blank line added |

## Not shown in the demo
- The final wording of the `grill-how` bullet (written during execution; it must contain all five parts).
- How `/best-options` (plan 6) builds the option set; this Task only fixes that the deep option is first on a Foundation Change.
- The exact lines plans 4 and 6 add (shown in purple as placeholders).
- Narrowing of the guard Checks (`test_guard_cross_plan_and_the_grill_skills_unchanged`, `test_guard_grill_how_files_gain_only_principles_lines`), done by a Verification Handler.
