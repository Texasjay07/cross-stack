# Spec: The skill file

## Behaviors
- **Given** the agent-caller input below, **when** steps 1–5 of `SKILL.md` are followed, **then** the result is: no questions; assumptions written; one part, Research Scope `narrow`; Output Types in run order `principles → best-practices → standards → examples`; brief item 5 lists `SKILL.md`, `playbooks/scope-narrow.md`, `playbooks/conjure-principles.md`, `playbooks/conjure-best-practices.md`, `playbooks/conjure-standards.md`, `playbooks/conjure-examples.md` and nothing else; `Save: no`.
  ```
  Caller: grill-what
  Request: Q9) OK, you're gonna have to come up with some examples like different ways that we could approach this then ask again we're gonna need to get into the weeds on this.
  Context: step 1.1 of /cross-plan; plan goal: improve how /cross-plan makes demos; Q9 asked how many demos a plan should produce and in which formats; decisions so far: demos are approved by the user, visual demos preferred.
  ```
- **Given** the agent-caller input below, **when** steps 1–5 are followed, **then** the result is: no questions; one part, `narrow`; Output Types `standards → examples → explanation`; brief item 5 lists `scope-narrow.md`, `conjure-standards.md`, `conjure-examples.md`, `conjure-explanation.md` only.
  ```
  Caller: grill-how
  Request: Q7) I'm not entirely sold on this idea so my big thing is I think in pstack it mentioned something about there being a to-do list tool does that guarantee that the different things are run? Would I need to use a hook to make sure? I don't know what to do here again.
  Context: step 3.1 of /cross-plan; Q7 proposed copying a skill's steps into the to-do list tool so none is skipped.
  ```
- **Given** a human-caller input `Request: What are the industry standards and best practices for having several agents research the same question in parallel?` with `Outputs: standards, best-practices` and `Save: yes`, **when** step 2 runs, **then** at least one question is asked (gate 1 and gate 3 are open), and after the answers the part is `broad` unless the user says it feeds a decision.
- **Given** `Request: Teach me how OAuth works.`, **when** step 1 runs, **then** the skill stops with a message that names `/cross-teach`, and steps 2–7 do not run.
- **Given** input with no `Request:` line, **when** step 1 runs, **then** the skill stops and says `Request:` is required.
- **Given** `Save: yes` with no path, **when** step 4 runs, **then** the folder checked is `research/`; **given** `Save: research/queues/`, then that folder.
- **Given** `research/` holds files, **when** step 4 runs, **then** only the frontmatter of each file is read, and the skill states which file, if any, it treats as the same topic.
- **Given** a complete brief, **when** step 6 runs, **then** `cross-research-chef` is spawned once, in the background, with the brief as the spawn prompt, and no brief file is written.
- **Given** the agent's final message, **when** step 7 runs, **then** that message is placed in chat (or returned to the calling skill) with no re-summarising.

## Rules
- `wc -l skills/cross-research/SKILL.md` ≤ 200.
- `grep -c TODO skills/cross-research/SKILL.md` = 0.
- The section headings appear in the order given in `task-2.md`.
- The Input section contains the five labels `Caller:`, `Request:`, `Context:`, `Outputs:`, `Save:` verbatim and no other labels.
- The 8 Output Types are listed exactly once with one-line meanings; no ninth.
- Playbooks are referred to only as `playbooks/scope-<scope>.md` and `playbooks/conjure-<type>.md`.
- No step tells the Research Agent to explore the project; context is pasted.

## Examples
| Input | Expected output |
|-------|-----------------|
| `grep -c "Caller:" skills/cross-research/SKILL.md` | ≥ `1` |
| `grep -c "cross-teach" skills/cross-research/SKILL.md` | ≥ `1` |
| `grep -c "disable-model-invocation: false" skills/cross-research/SKILL.md` | `1` |
| `grep -o "conjure-[a-z-]*\.md" skills/cross-research/SKILL.md \| sort -u \| wc -l` | `8` (or a single pattern `conjure-<type>.md` plus the 8 type names listed) |
| `grep -c "get into the weeds" skills/cross-research/SKILL.md` | ≥ `1` (in the description) |
| `git diff --stat -- skills/cross-research/playbooks/` | empty |

## Not shown in the demo
n/a. The behavior of a full call is shown by the global demo `plan/plan-1/demos/01-cross-research-flow.html`.
