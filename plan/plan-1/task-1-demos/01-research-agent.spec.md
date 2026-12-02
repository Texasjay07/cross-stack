# Spec: Research Agent definition

## Behaviors
- **Given** `agents/cross-research-chef/AGENT.md`, **when** Claude Code loads it as an agent, **then** it starts as a background agent (`background: true`) on `opus` at effort `medium`.
- **Given** a brief with the five items in order (Research Request; pasted context; parts with Research Scope and Output Types in run order; save decision and path; absolute paths to `SKILL.md` and the playbooks to run), **when** the agent starts, **then** it reads only `SKILL.md` and those playbooks, and nothing else unless one of them tells it to.
- **Given** a brief missing any of the five items, **when** the agent starts, **then** it ends at once with a report naming the missing item, and researches nothing.
- **Given** the agent needs a decision only the user can make, **when** that happens, **then** it ends with a report to the main agent stating the question; it never addresses the user itself.
- **Given** `save: no` in the brief, **when** the agent finishes, **then** `git status` of the project is unchanged by the agent.
- **Given** `save: yes` and a path, **when** the agent finishes, **then** exactly one new file exists at that path and nothing else changed.
- **Given** context pasted into the brief, **when** the agent searches the web, **then** no query contains that text verbatim.
- **Given** the agent finishes, **when** it writes its final message, **then** the message is the findings: one section per Output Type per part, in brief order, followed by "Assumptions" when the brief says the caller was an agent.

## Rules
- Frontmatter has exactly `name`, `description`, `model`, `effort`, `background` and nothing else.
- The body names the five brief items in order.
- The body contains the six rules listed in `task-1.md`'s Final Verification, each as its own bullet.
- Prose uses the glossary names Research Agent, Research Request, Output Type, Research Scope.
- The file hard-codes no paths.

## Examples
| Input | Expected output |
|-------|-----------------|
| `grep -c "^background: true$" agents/cross-research-chef/AGENT.md` | `1` |
| `grep -c "^model: opus$" agents/cross-research-chef/AGENT.md` | `1` |
| `grep -c "^hooks:\|^disallowedTools:" agents/cross-research-chef/AGENT.md` | `0` |
| `grep -ci "never ask" agents/cross-research-chef/AGENT.md` | ≥ `1` |
| `grep -ci "verbatim" agents/cross-research-chef/AGENT.md` | ≥ `1` |
| `grep -ci "research chef\|researcher\|orchestrator" agents/cross-research-chef/AGENT.md` (excluding the heading line) | `0` |
| `git status --short agents/` | exactly `?? agents/cross-research-chef/` |

## Not shown in the demo
n/a
