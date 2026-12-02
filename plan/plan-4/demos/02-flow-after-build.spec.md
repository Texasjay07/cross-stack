# Spec: /cross-prototype flow, after the build

## Behaviors
- **Given** built options, **when** the person rejects every option, **then** nothing is kept, it says so, and the save question is not asked.
- **Given** an approved prototype, **when** the person saves it into a plan they pick and chooses link, **then** the README and every option are saved to plan/plan-N/prototypes/<nn>-<slug>/ and one line in that plan's how links to it.
- **Given** an approved prototype, **when** the person saves it into a plan they pick and chooses specs, **then** the README and every option are saved to plan/plan-N/prototypes/<nn>-<slug>/ and that plan's how gets specs drawn from it, each pointing back to it.
- **Given** an approved prototype, **when** the person picks project prototypes/, **then** the README and every option are saved to prototypes/<nn>-<slug>/ at the project root and no plan file is touched.
- **Given** an approved prototype, **when** the person picks don't save, **then** nothing is saved and no plan file is touched.

## Rules
- Every option contains code that runs. Whatever the prototype exists to compare or decide is real, working code; parts already decided or unrelated may be dummy. The README marks every part real or dummy.
- Every option produces output when output is possible, and visual output when that is possible. A comparison of algorithms may be code only.
- Unless the person asked for more, each option is at most 300 non-blank code lines and at most 5 files (hard limit).
- The person can ask for more real code (higher fidelity) at any revision.
- The revise loop ends only on the person's explicit verdict: approval of an option, or rejection of every option.
- The save question is asked after every approval, every time, including outside a plan, with exactly four answers: this plan, another plan (both "into a plan"), project `prototypes/`, don't save.
- A saved prototype is a folder `<nn>-<slug>/` holding a README (the how question, every option, which was picked and why, real vs dummy parts, the run command per option, the linked demo if any) and every option, the unpicked ones too.
- Prototype code is never written into the project's real source, only into a `prototypes/` folder or scratch.
- No plan file is edited except the one plan the person picked, and only its `how` field.

## Examples
| Input | Expected output |
|-------|-----------------|
| Options A (polling) and B (SSE) built; the person asks for B to watch the real plan file, then approves B and picks plan 5, link | `plan/plan-5/prototypes/01-plan-view-refresh/` with README, `option-a-polling/`, `option-b-sse/`; one `how` line in `plan-5.md` links the folder |
| Same, but the person picks specs | Same folder; `plan-5.md` `how` gets specs such as "the server pushes a change event within 1 s of the file changing (see prototypes/01-plan-view-refresh)" |
| The person approves and picks project `prototypes/` | `prototypes/01-plan-view-refresh/` at the project root; no plan file changes |
| The person rejects both options | "Nothing kept." The save question is not asked |
| An option grows past 300 non-blank code lines without the person asking | Breaks the size rule: a failing case |

## Not shown in the demo
- What real vs dummy code looks like inside an option, and the size limit.
- The README's contents.
- Whether "into a plan" is the current plan or another one: both behave the same.
- `/cross-execute` reusing a saved prototype's verdict, and `/cross-research` handing "try it" requests to `/cross-prototype`.
