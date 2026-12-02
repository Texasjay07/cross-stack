# Spec: A full /cross-prototype run

## Behaviors
- **Given** `/grill-how` is grilling a how question that has 2 or more real approaches, **when** it offers a prototype, **then** it names `/cross-prototype`, says it costs more than a normal question, and waits for yes or no.
- **Given** the user says yes, **when** `/grill-how` calls `/cross-prototype`, **then** the call carries `Caller: grill-how`, the question, and the plan's demo path if there is one.
- **Given** a call with a demo, **when** `/cross-prototype` starts, **then** it skips `/grill-what` and takes the demo's what as fixed.
- **Given** a call, **when** it has found the usual approaches, **then** it shows a list of them with a rough size (S/M/L) and any drawback, before building anything.
- **Given** that list, **when** it asks first, **then** the message names each option to build, what is real and what is dummy in each, its size in lines and files, and one line on why that number of options, and it offers yes / no / change.
- **Given** a yes, **when** the options are built, **then** each one has a one-line run command and shows output (a log, and a page when one is possible), and each part is tagged REAL or DUMMY.
- **Given** built options, **when** the user asks for more real code in one option, **then** only that option changes, its new size is stated, and the loop continues.
- **Given** the user approves an option, **when** the save question is asked, **then** it offers exactly: current plan, another plan, project `prototypes/`, don't save.
- **Given** the user saves into a plan, **when** the prototype is saved, **then** it asks "link or specs?" and shows a draft of both `how` texts.
- **Given** the user picks specs, **when** the plan is updated, **then** only the picked plan's `how` field gets new lines, and each one names the prototype folder and option it comes from.

## Rules
- The transcript's wording is an example. The order of the moments (offer → usual approaches → ask first → build → revise → verdict → save question → link or specs) is the rule.
- Nothing is built between the offer and the user's yes to the ask-first message.
- The real source (here `serve-plan.py`) is never edited. A higher-fidelity option runs on a copy of it or imports it.
- Every option is kept in the saved folder, the unpicked ones too.

## Examples
| Input | Expected output |
|-------|-----------------|
| Plan 5 demo "refresh within ~1 s", question "how does the page learn the plan changed?" | Options A (polling, ~60 lines, 2 files) and B (SSE, ~90 lines, 2 files). C (WebSocket) is left out because it needs a new dependency |
| "B looks right, use the real plan file" | B now runs on the real server and file: ~140 lines, 3 files |
| Approve B → save in plan-5 → specs | `plan/plan-5/prototypes/01-plan-view-refresh/` plus 2 `how` lines in `plan-5.md`, each citing option B |

## Not shown in the demo
- Plan 5, its demo and the numbers in the transcript are made up for illustration.
- The no-demo path (`/grill-what` first) is only mentioned. It is shown in demo 01.
- The reject-all path. It is shown in demo 02.
- How the usual approaches are found. Only the list it produces is shown.
