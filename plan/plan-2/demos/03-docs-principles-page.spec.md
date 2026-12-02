# Spec: Docs principles page

## Behaviors
- **Given** a reader opens `docs/skill-catalogue.md`, **when** they reach the Principles part, **then** it links to the principles page (`docs/principles.md`, or the same content inline if the user prefers).
- **Given** a reader opens the principles page, **when** it loads, **then** it starts with a short intro and an index table (principle, one line, used by) covering every principle cross-plan applies.
- **Given** any principle in the index, **when** the reader follows its link, **then** they find an entry with exactly these parts, in this order: one-line rule (blockquote), What it does, Why it matters, What it asks of the agent, How it gets that across (a visual plus a bad/good example pair), Related.
- **Given** an entry's visual, **when** it is drawn, **then** it uses the palette and node kinds of `docs/images/build.py` (amber = user, blue = step, purple = decision, green = done, red = stop) and is stored as an SVG in `docs/images/`.
- **Given** a principle file `skills/principle-<name>/SKILL.md`, **when** the docs entry is written, **then** the entry's one-line rule matches that file's description, and the two never contradict.

## Rules
- One entry per principle cross-plan applies: the six new ones plus `exhaust-the-design-space`, `experience-first`, `prefer-visual-verification`, `test-behavior-not-implementation` and `decompose-tasks`.
- The user approves each entry's text and visual before it is final.
- No entry for principles cross-plan does not apply.
- Entries are written in plain language a reader new to the project can follow; the entry explains the principle, it does not restate the skill file verbatim.

## Examples
| Input | Expected output |
|-------|-----------------|
| Index row for `get-specific` | Link to its entry; "Used by: cross-plan, grill-what" |
| `get-specific` › How it gets that across | A loop diagram: statement → vague word? → ask with a concrete option → still vague? loop / concrete ✅ / "it's fine" 🟡 |
| `get-specific` › bad/good pair | Bad: "load faster" accepted. Good: pushed to "under 2 s on a 4G phone" |
| An entry missing "Why it matters" | Not acceptable; every entry has all six parts |

## Not shown in the demo
- The text of the other ten entries. Only `get-specific` is written out; the rest are stubs showing the shape.
- Whether the content lives in `docs/principles.md` or inline in `skill-catalogue.md` (a `how` decision; the demo assumes a separate file).
- The SVGs as separate files in `docs/images/`; the demo inlines one.
