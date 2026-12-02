# Spec: /cross-research structure

## Behaviors
- **Given** the repository after this plan, **when** `skills/cross-research/SKILL.md` is read, **then** it contains no `TODO` marker and has these parts: frontmatter (`name`, `description`), Goal, Non-Negotiables, Input, Output, and numbered steps that cover, in order: take the input, clarify, split into parts with scope and output types, check earlier saved results, build the brief, start `cross-research-chef`, return the result.
- **Given** the frontmatter `description`, **when** an agent reads it, **then** it can tell the skill is for researched findings backed by sources (standards, best practices, examples, options), that it is triggered by wording such as "I don't know what to do", "not sure", "not sold on this", "get into the weeds", "come up with examples", "explain", "research", "what does this mean", and that "teach me" requests are not for it.
- **Given** `agents/cross-research-chef/AGENT.md`, **when** it is read, **then** it has frontmatter in the same shape as `agents/cross-execute-chef/AGENT.md` (`name`, `description`, `model`, `effort`, `background: true`) and states: it runs one research brief in the background, never asks the user, reports to the main agent when stuck, reads only what its brief lists unless a playbook it runs says otherwise, and creates research sub-agents.
- **Given** `GLOSSARY.md`, **when** it is read, **then** it defines **Research Request**, **Research Agent**, **Output Type** and **Research Scope**, each with an `_Avoid_` line, in the glossary's existing style.
- **Given** `README.md`, `docs/skill-catalogue.md`, `docs/architecture.md` and `docs/picking-a-skill.md`, **when** they are read, **then** each lists `/cross-research` (and `README.md` and `architecture.md` also list the Research Agent, defined in `cross-research-chef`) wherever it lists the other cross skills or agents.
- **Given** `docs/adr/0008-research-runs-in-a-background-agent-with-a-fixed-brief.md`, **when** it is read, **then** its status is `accepted` and the README's ADR table has a row for it.

## Rules
- The 10 files in `skills/cross-research/playbooks/` are byte-for-byte unchanged by this plan (they stay empty).
- `skills/cross-plan/`, `skills/grill-what/`, `skills/grill-how/` and `skills/grill-non-negotiables/` are unchanged by this plan.
- `SKILL.md` refers to playbooks only by path and by the rule for choosing them (`scope-<scope>.md` for each part's scope, `conjure-<type>.md` for each output type). It does not describe how research is done.
- `SKILL.md` does not define the research sub-agents.
- Every new glossary term and every new doc row uses the vocabulary already in `GLOSSARY.md` (for example "Execution Agent", "Judge", "brief") and does not introduce a synonym for an existing term.

## Examples
| Input | Expected output |
|-------|-----------------|
| `grep -c TODO skills/cross-research/SKILL.md` | `0` |
| `git diff --stat -- skills/cross-research/playbooks/` after the plan | empty |
| `git diff --stat -- skills/cross-plan skills/grill-what skills/grill-how skills/grill-non-negotiables` after the plan | empty |
| `grep -n "Research Request" GLOSSARY.md` | at least one definition line |
| `grep -n "cross-research" README.md docs/skill-catalogue.md docs/architecture.md docs/picking-a-skill.md` | at least one hit per file |
| `grep -n "background: true" agents/cross-research-chef/AGENT.md` | one hit |

## Not shown in the demo
- The exact prose of `SKILL.md` and `AGENT.md`. The slides show their required parts and rules, not the text.
- Whether `docs/images/*.svg` are regenerated to show the new skill and agent. Decided in the `how` step.
- The behavior of a single call. See demo 01.
