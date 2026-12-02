# Spec: The six principles

## Behaviors
- **Given** an agent applies `principle-get-specific`, **when** the user states a want with a vague word (better, faster, clean, enough, nice, soon, some), **then** the agent names the word and asks for a number, example or named thing, and keeps asking on that statement until it is concrete or the user says "it's fine"; then it marks the answer 🟡.
- **Given** an agent applies `principle-get-measurable`, **when** a statement has no way to check it, **then** the agent asks for one and backs off only when the user says there is no measurable way.
- **Given** an agent applies `principle-get-sharp`, **when** the user's wording is long, jumbled or logically muddled, **then** the agent offers 2–3 precise rewordings and asks which was meant; it never pushes the user for more content.
- **Given** an agent applies `principle-clarify-first`, **when** the user says explain, elaborate, options, "get in the weeds", asks a direct question or says "I don't understand", or when the request is not sharp, **then** the agent asks a follow-up and offers research in the same reply, and runs research only after a yes.
- **Given** an agent applies `principle-prefer-visual-explanation`, **when** it explains anything that can be drawn (options, flows, before/after, structure), **then** the reply contains a visual (table, ASCII, diagram, mockup) plus text.
- **Given** an agent applies `principle-demonstrate-understanding`, **when** a request has been defined, **then** it shows a demo of the result and gets feedback before building.

## Rules
- Each file: frontmatter `name: principle-<name>`, `description: Apply when …` (one sentence), `disable-model-invocation: true`; one `#` heading; 2–5 short paragraphs.
- No file invents a stopping rule other than the ones above.
- The user approves each file's text before the Task is done.

## Examples
| Input | Expected output |
|-------|-----------------|
| "The page should load faster." (get-specific) | "Faster than what? Under 2 s on a 4G phone?" |
| "ok good enough, move on" to a get-specific follow-up | Follow-ups on that statement stop; answer kept, marked 🟡 |
| "give me options" (clarify-first) | Follow-up + "Want me to research X? (yes/no)" |
| A 60-word tangled sentence (get-sharp) | 2–3 one-line rewordings and "which did you mean?" |

## Not shown in the demo
n/a
