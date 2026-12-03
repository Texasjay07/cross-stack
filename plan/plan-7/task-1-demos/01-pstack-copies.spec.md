# Spec: The pstack copies

## Behaviors
- **Given** pstack 0.15.36 at `~/.claude/plugins/cache/cursor-plugins/pstack/0.15.36/skills/`, **when** each of `architect`, `arena`, `interrogate`, `why` and `correct` in `skills/` is diffed against its pstack folder, **then** the only differing lines are adapter edits.
- **Given** pstack's `architect` and `why` have a `references/` folder, **when** 7.1 is done, **then** `skills/architect/references/` and `skills/why/references/` hold the same files, with only adapter edits.

## Rules
- The adapter edits are exactly: (1) a `disable-model-invocation: true` line is removed; (2) the adapter link `../../docs/harness/claude-code.md` becomes `../third-party/pstack/claude-code.md` (one level deeper in `references/`); (3) a clause naming `poteto-mode` is removed, keeping the rest of its sentence.
- Nothing else in the repo changes in this Task.

## Examples
| Input | Expected output |
|-------|-----------------|
| `diff skills/arena/SKILL.md <pstack>/arena/SKILL.md` | 3 changed lines: the flag, the adapter link, the poteto-mode clause |
| `diff skills/correct/SKILL.md <pstack>/correct/SKILL.md` | 2 changed lines: the flag, the adapter link |

## Not shown in the demo
- Line counts are from 2026-12-02.
