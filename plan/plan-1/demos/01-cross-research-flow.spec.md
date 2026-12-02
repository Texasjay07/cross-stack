# Spec: /cross-research flow

## Behaviors
- **Given** a call to `/cross-research` with a Research Request, **when** the skill starts, **then** it reads exactly four input items: Research Request (required), caller's context (optional), wanted output types (optional), save decision and path (optional, default: do not save).
- **Given** a call with no Research Request, **when** the skill starts, **then** it stops and says a Research Request is required.
- **Given** a Research Request that begins with "teach me" (or otherwise asks to be taught rather than for a researched finding), **when** the skill starts, **then** it stops before any research, says the request is a teaching request that `/cross-research` does not handle (a future `/cross-teach` will), and starts no chef.
- **Given** a human caller, **when** the skill reaches the clarify step, **then** it continues only once three gates are closed: (1) it knows which decision, task or problem the finding will serve, or that there is none (then the part is `broad`); (2) it knows which output types the caller wants back, given or inferred and confirmed; (3) it knows what the caller already knows or has ruled out. While any gate is open it asks. When the request already closes all three, it asks nothing.
- **Given** an agent caller (another skill passed the request), **when** the skill reaches the clarify step, **then** it asks nothing, writes down its assumptions, and continues. The assumptions go into the chef's brief and into the final report.
- **Given** a clarified request, **when** the skill splits it, **then** every part gets exactly one scope (`narrow` or `broad`) and at least one of the 8 output types, listed in run order.
- **Given** a request with one broad part and one narrow part, **when** the parts are ordered, **then** the broad part runs first and its findings are passed into the narrow part as context.
- **Given** a part where no output type fits cleanly, **when** types are chosen, **then** the closest type is chosen and the report says that it was the closest fit.
- **Given** wanted output types from the caller, **when** types are chosen, **then** the given types are kept and marked as given; the skill may add inferred types, never drop a given one.
- **Given** a save path (or the default `research/`), **when** the skill reaches the earlier-results step, **then** it looks in that folder for a saved result on the same topic; if one exists, its content is pasted into the brief as context.
- **Given** parts, scopes, output types and the save decision, **when** the brief is built, **then** it holds exactly five items (see Rules) and the paths to only the playbooks that will run.
- **Given** a complete brief, **when** the chef is started, **then** it runs in the background (`cross-research-chef`), never asks the user, and reports to the main agent when stuck.
- **Given** the chef finishes, **when** the result is returned, **then** it is returned in chat (to the user, or to the calling skill as text it can show to the user unchanged), with one section per output type per part.
- **Given** save = yes, **when** the result is returned, **then** it is also written to `<path>/<nn>-<slug>.md` where `<nn>` is the next free two-digit number in that folder.
- **Given** save = no (the default), **when** the result is returned, **then** no file is written.

## Rules
- The Research Request is the only required input.
- Every run returns at least one of the 8 output types: `answer`, `options`, `best-practices`, `standards`, `principles`, `explanation`, `examples`, `prototypes`. No other output type exists.
- Scope is set by the outcome, not by the material read: `narrow` = the finding serves one specific task, choice or problem; `broad` = a sourced finding about a field, not yet tied to a decision. Background reading done to serve a narrow outcome does not make a part broad.
- The chef's brief holds exactly these five items and nothing more: (1) the Research Request; (2) the caller's context pasted in as text, plus any earlier saved result, the user's clarifying answers, and the stated assumptions; (3) the parts with their scope and output types in run order; (4) the save decision and path; (5) absolute paths to `skills/cross-research/SKILL.md` and only the playbooks that will run. The brief never lists project files for the chef to go and explore.
- The chef reads nothing beyond what the brief lists, unless a playbook it runs tells it to read something.
- Every run goes through `cross-research-chef`. The skill never does the research inline in the main chat, however small the request.
- The skill asks questions only before the chef starts. The chef never asks the user.
- The 10 playbooks in `skills/cross-research/playbooks/` are not written, edited or deleted by this plan. `SKILL.md` only refers to them by path and chooses which ones run.
- An agent caller marks itself with a first line `Caller: <skill name>`. No such line means a human caller. The other input labels are exactly `Request:`, `Context:`, `Outputs:` and `Save:`.
- The chef creates, edits or deletes no file in the project except the one saved result when the brief says save. Not even files under `plan/`.
- Text pasted into the brief as context is never sent verbatim in a web query. Only the chef's own rephrased search terms leave the machine.
- The "teach me" stop message names `/cross-teach` as the future home of the request. Its other wording is free.

## Examples
| Input | Expected output |
|-------|-----------------|
| Agent caller (from `/grill-what` in `/cross-plan`): "Q9) OK, you're gonna have to come up with some examples like different ways that we could approach this then ask again we're gonna need to get into the weeds on this." Context pasted: plan goal, the Q9 topic, decisions so far. | No questions asked; assumptions stated. One narrow part. Output types in run order: `principles` → `best-practices` → `standards` → `examples`. Brief lists `scope-narrow.md` and the four `conjure-*.md` files. Result returned to `/grill-what` as text with references. Not saved. |
| Agent caller (from `/grill-how`): "Q7) I'm not entirely sold on this idea … does the to-do list tool guarantee that the different things are run? Would I need to use a hook to make sure? I don't know what to do here again." | No questions asked; assumptions stated. One narrow part. Output types: `standards` → `examples` → `explanation`. Result: what established agent stacks do, with examples and references. Not saved. |
| Human caller: "What are the industry standards and best practices for having several agents research the same question in parallel?" Wanted outputs: `standards`, `best-practices`. Save: yes. | Follow-up questions asked (which sources count as a standard; grounding only or feeding a decision; depth). One broad part. Output types: `standards`, `best-practices`, both marked given. Saved to `research/01-industry-standards-and-best.md` (next free number). |
| Human caller: "Research what the standard approaches to job queues are, and then tell me which job queue this project should use." | Follow-up questions asked. Two parts: part 1 broad (`standards`, `options`), part 2 narrow (`options`, `answer`). Part 1 runs first and its findings are carried into part 2. |
| Human caller: "Dig into how CRDTs are actually used in production collaborative editors and what trips teams up." | No type fits cleanly. `examples` chosen as closest fit and flagged; `best-practices` added. Report states the closest-fit choice. |
| Any caller: "Teach me how OAuth works." | Stopped at the start. Message: this is a teaching request; `/cross-research` does not handle it. No chef started. |
| Any caller, empty request | Stopped. Message: a Research Request is required. |

## Not shown in the demo
- The research itself: what sources are consulted, how many sub-agents the chef creates, how a jury is run, and how findings and their sources are formatted. All of that lives in the playbooks, which this plan does not write. The prototype fakes every result.
- The exact wording of the follow-up questions. The prototype shows representative questions; `SKILL.md` defines the three gates that must be closed before continuing, not a fixed script.
- How the caller type is detected. The prototype uses a toggle; the real rule is the `Caller:` first line.
- How the main agent asks the user when the chef reports it is stuck.
- The `cross-research-chef` agent definition file itself and the docs updates. See demo 02 (slides).
