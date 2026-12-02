# Spec: /cross-research hands off to /cross-prototype

## Behaviors
- **Given** a Research Request worded "try it" or "build a quick version", **when** `/cross-research` runs, **then** no `prototypes` part is made, and the report's last line is `This needs /cross-prototype: <the question>`.
- **Given** that report, **when** the main agent passes it on, **then** it asks the user yes/no before calling `/cross-prototype`.

## Rules
| Line | Before | After |
|---|---|---|
| 3 | `… explanation, examples, prototypes), …` | `… explanation, examples), …` |
| 93 | `These are the only 8:` | `These are the only 7:` |
| 101 | `* \`prototypes\`: throwaway builds that try an idea.` | (deleted) |
| 108 | `* "try it", "build a quick version" → \`prototypes\`.` | `* "try it", "build a quick version" → not research: end the report with "This needs /cross-prototype: <the question>", and the main agent asks the user (yes/no).` |
| 110 | `… → \`answer\` → \`prototypes\`.` | `… → \`answer\`.` |
- `skills/cross-research/playbooks/conjure-prototypes.md` is deleted.
- No other line of `SKILL.md` and no other file in `skills/cross-research/` changes.
- The word `prototypes` no longer appears in `skills/cross-research/SKILL.md`, except inside the pointer text (`/cross-prototype`).

## Examples
| Input | Expected output |
|-------|-----------------|
| `Request: try a quick version of a debounce` | Report ends with "This needs /cross-prototype: a quick version of a debounce", then a yes/no |
| `Outputs: prototypes` | Not a valid Output Type. It is handled as a "try it" request, with the pointer |

## Not shown in the demo
n/a
