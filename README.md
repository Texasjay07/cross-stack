# Cross Skills

This repo contains my custom skills and my favorite skills from others.


the following principles and other skills are adapted from pstack:
* `principle-attack-the-premise`
* `principle-boundary-discipline`
* `principle-build-the-lever`
* `principle-encode-lessons-in-structure`
* `principle-exhaust-the-design-space`
* `principle-experience-first`
* `principle-explain-the-number`
* `principle-fix-root-causes`
* `principle-foundational-thinking`
* `principle-guard-the-context-window`
* `principle-laziness-protocol`
* `principle-make-operations-idempotent`
* `principle-migrate-callers-then-delete-legacy-apis`
* `principle-minimize-reader-load`
* `principle-model-the-domain`
* `principle-never-block-on-the-human`
* `principle-outcome-oriented-execution`
* `principle-prove-it-works`
* `principle-redesign-from-first-principles`
* `principle-separate-before-serializing-shared-state`
* `principle-sequence-verifiable-units`
* `principle-subtract-before-you-add`
* `principle-test-behavior-not-implementation`
* `principle-type-system-discipline`
* `maintain-verification-skill`
* `create-verification-skill`
* `architect`
* `arena`
* `why`
* `tdd`
* `interrogate`
* `in-your-own-words`

my own principles:
* `principle-decompose-tasks`
* `principle-extensive-verification`
* `principle-incremental-verification`
* `principle-never-weaken-a-check`
* `principle-prefer-visual-verification`


The following skills are adapted from Mat Pocock's skills:
* `grill-with-docs`
* `domain-modeling`

## Installing the cross agents and their hook

`/cross-execute` needs its agent definitions and its hook in `~/.claude/`. Link them from this repo, so edits here take effect at once:

```sh
mkdir -p ~/.claude/agents ~/.claude/hooks
for a in cross-execute-chef cross-execute-sub-chef cross-judge-chef cross-verification-chef; do
  ln -sf "$PWD/agents/$a/AGENT.md" ~/.claude/agents/$a.md
done
ln -sf "$PWD/agents/hooks/guard-verification-layer.py" ~/.claude/hooks/cross-guard-verification-layer.py
```

The hook only works in Claude Code, and only in a project folder you have trusted.
