# Spec: docs and glossary

## Behaviors
- **Given** a reader opens `docs/skill-catalogue.md`, **when** they reach Principles, **then** a link leads to `docs/principles.md`.
- **Given** `docs/principles.md`, **when** opened, **then** it has an intro, an index table (principle, one line, used by), and one `##` entry per principle in cross-plan's `## Principles` section, each with: one-line rule (blockquote), What it does, Why it matters, What it asks of the agent, How it gets that across (SVG + bad/good pair), Related.
- **Given** `python3 docs/images/build.py` is run, **when** it finishes, **then** `docs/images/principle-<name>.svg` exists for every entry and is byte-identical to the committed file.
- **Given** `docs/plan-files.md`, **when** the "Reading the plan file" table is read, **then** it has a `Context` row.
- **Given** `docs/workflow.md` and `README.md`, **when** step 0 / cross-plan is described, **then** the Plan View is mentioned in one sentence.
- **Given** `GLOSSARY.md`, **when** read, **then** `Context`, `Plan View`, `Accepted As Given`, `Demo Menu`, `Sketch` are defined in the existing `**Term**:` / `_Avoid_:` format with no implementation detail.

## Rules
- Each entry's one-line rule matches its principle's `description`.
- No entry for a principle cross-plan does not apply.
- The user approves every entry and visual.

## Examples
| Input | Expected output |
|-------|-----------------|
| Count `## principle-` headings in principles.md | equals count of bullets in cross-plan's `## Principles` |
| `get-specific` entry | loop diagram: statement → vague word? → ask → concrete ✅ / "it's fine" 🟡 |
| Glossary `Context` | "The section of a plan or Sub-plan that holds facts the user gave which fit no other field…" |

## Not shown in the demo
- The text of the ten entries other than `get-specific`.
