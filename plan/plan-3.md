
# Plan: Decision-tree demos for cross-plan

**id:** 3  ·  **Date:** 2026-12-01  ·  **Status:** approved

>Note: all plans within a project must have a unique numeric `id`.

>Note: the `date` of the plan is the date that the plan was created by the user unless otherwise specified.

>Note: the status options are as follows:
* `writing in progress`: the plan is not completed being written, you are currently in the process of writing the plan or creating the demos and verification specifications.
* `draft`: the plan is done being written, but has not been approved to be acted upon yet.
* `approved`: the plan has been approved and may be acted upon.
* `in progress`: one or more agents (or a person) are currently working to fulfill the plan. 
* `paused`: the plan was previously `in progress`, however, progress has been put on hold for the time being. The plan has had some work towards it, but is not complete and is not currently being worked on.
* `done`: the plan has been fully executed and approved by the user as being completed, meaning that all of the requirements have successfully been met.
* `discarded`: the plan is no longer wanted. All progress towards the plan, user or agent wise should be halted and not resumed.

## Goal
Add a "Decision Tree" demo playbook to cross-plan (`skills/cross-plan/playbooks-demos/decision-tree.md`) for requests whose final state is branching or decision logic, such as agent logic, skill flows, routing rules, game AI or validation rules. One playbook covers both decision trees (one pass, one outcome) and behavior trees (a repeating agent built from sequence, fallback and parallel nodes). The demo it produces shows the whole tree and lets the user walk a case through it, and its attached spec has exactly one Given/When/Then behavior per root-to-leaf path. Existing playbooks get one-sentence pointers to it only where they could claim tree-shaped requests, and two worked samples (one per tree style) prove that the playbook produces good demos.

>Note: the `goal` field should contain a one sentence to one paragraph description of what the goal of this plan is. The focus is on defining what is going to be accomplished, but side notes can be added for any specifications that are really central to how it is supposed to be accomplished.

## Why
- **Why the user wants this:** No reason given (asked during step 1.1).
- **Why this result:** The user gave no reasons of their own. They accepted these recommended reasons with "yes": one playbook covers both tree styles so cross-plan has one choice to make; the full tree catches missing branches while walking a case checks outcomes; one behavior per path keeps the tree fully verifiable; and worked samples are required because a playbook nobody has run might not produce anything usable.
- **Why this approach:** The user gave no reasons of their own. They accepted the recommended reason for the template with "yes": walking a case through a tree, and especially ticking a behavior tree, is easy to get subtly wrong (two such bugs appeared while building the prototype), so one tested template beats rebuilding that logic for every demo (ADR 0007).

>Note: the `why` field records the reasons the user gave for wanting the change (filled in at step 1.1), for wanting this specific result (steps 1.3 and 1.4), and for wanting it done this way (step 3). Use these reasons to guide decisions and verification during execution. Only record reasons the user actually gave.

## Out of scope
- Any change to `skills/cross-plan/SKILL.md` or `skills/cross-plan/playbooks-demos/video.md`.
- Any change to existing playbooks beyond the one pointer sentence on each of the three named lines.
- Keyboard-only use of the tree demo (a nice-to-have, not required).
- Firefox and mobile browsers (only current Chrome and Safari on macOS are required).
- Several trees in one HTML file, or tabs.
- Matching Sample 2 (agent loop) to `/cross-execute`'s real behavior. It is illustrative.

>Note: the out of scope section contains things that are out of scope of this plan. This can include files that may not be edited or read, work that is not part of any `Task`, and decisions that are not part of the plan.

## Permissions
- Playwright (`playwright-core`, driving the installed Chrome) may be installed only outside the repo, in a temporary folder. The plan's work never adds `package.json`, `package-lock.json` or `node_modules` to the repo.

>Note: the `permissions` field is optional. It covers only how the code may be edited: which files may be changed, what kinds of change are allowed, installing dependencies, destructive edits and similar. Record a permission here only if the user explicitly forbids something (for example a file that must not be changed) or explicitly allows something an Execution Sub-agent would normally have to ask for. Each entry is a plain sentence in the user's words, and every entry is a hard rule for every agent in the run. Anything not listed here is an undecided choice, handled by the Execution Agent's `Undecided choices` Run Setting. How work is shipped (commits, branches, pushing, PRs) and how a run handles problems never go here: they belong to the Execution Agent.



## Final State
cross-plan has a fifth demo playbook, `skills/cross-plan/playbooks-demos/decision-tree.md`, which follows the demo playbook template and tells cross-plan to use it for any request whose final state is branching or decision logic, instead of a spec-only demo and alongside other demos where useful. Following it produces one self-contained HTML page that shows a whole decision tree or behavior tree, lets the user walk a case through it with the path highlighted, and comes with a spec that has exactly one Given/When/Then behavior per path. Existing playbooks point to it in one sentence where they could otherwise claim tree-shaped requests, and two worked samples made by following it (a decision tree and a behavior tree) exist and are approved by the user.

> Note: the `final state` field should contain a description of one sentence to one paragraph of what the final state after the request and plan is completed should be.

### Final Verification
- **Demo:** `plan/plan-3/demos/01-decision-tree-demo.html` (made with the `interactive-prototype` playbook). A working mockup of the page the new playbook produces, loaded with both samples: the cross-plan step 1.3 decision tree and the Task-running agent behavior tree. Shows the whole tree, walking a case with the path highlighted, success/failure badges on behavior-tree nodes, and clicking a behavior to light up its path. Approved by the user in step 1.3.
- **Spec:** `plan/plan-3/demos/01-decision-tree-demo.spec.md` (made with the `spec` playbook). Every behavior, rule and example in it must hold.
- `skills/cross-plan/playbooks-demos/decision-tree.md` exists and has exactly the sections of `skills/cross-plan/templates/playbook-demo.md`, in order: `When To Use`, `Output`, `Creation Steps`, `Show User Steps`, `Spec File`.
- The playbook covers both decision trees and behavior trees, including sequence, fallback and parallel nodes.
- The demo the playbook produces is one self-contained `.html` file that shows the whole tree **and** lets the user walk a case through it: pick an answer at each branch point and see the path highlighted down to its outcome.
- Its `When To Use` says to pick it whenever the final state is branching or decision logic, in place of a spec-only demo, and that it may sit alongside other demos.
- Its `Spec File` section requires exactly one Given/When/Then behavior per root-to-leaf path, and no behavior without a path.
- Existing playbooks get a one-sentence pointer to `decision-tree.md` only where they could otherwise claim tree-shaped requests (at least the "data rules" line in `skills/cross-plan/playbooks-demos/spec.md`). Nothing else in them changes.
- **Non-negotiables (`what`, from step 3.2):**
  - `decision-tree.md` has exactly the 5 sections of `templates/playbook-demo.md`, in order. **Verify by:** compare the headings against the template.
  - The playbook and template cover decision trees and behavior trees (sequence, fallback, parallel, repeat). **Verify by:** the playbook text names each one, and the template renders and walks each node type.
  - Exactly one behavior per root-to-leaf path, and no behavior without a path. The page counter shows a match. **Verify by:** count the paths in each sample's tree data against its spec behaviors.
  - The demo is one self-contained HTML file with no external requests or build step, and it works opened from disk. **Verify by:** no `http` in any `src=`/`href=`, and it loads via `file://` with no page errors.
  - At a 1280px-wide window, node text is never smaller than 11px. The tree has no horizontal scroll if it fits at 11px; otherwise only the tree area scrolls sideways. The playbook says to split trees with more than 12 leaves into sub-trees. **Verify by:** measure the rendered font size and scroll in headless Chrome at 1280px, and check the playbook text. *Why:* a tree you can't read can't be checked.
  - Walking a case highlights the path and shows the outcome in words. Behavior-tree nodes show ✓/✗. **Verify by:** Playwright walks every path of both samples.
  - The demo works opened locally in current Chrome and current Safari on macOS. **Verify by:** open in both browsers and walk one path.
  - Existing playbooks change only by the exact pointer sentence at `spec.md:4`, `interactive-prototype.md:6` and `slides.md:4`. `video.md` and `skills/cross-plan/SKILL.md` are untouched. **Verify by:** `git diff` of `skills/cross-plan/` shows only those three appended sentences besides the new files.
  - Both samples exist, are made by following the finished playbook, and are approved by the user. **Verify by:** the files are in `plan/plan-3/task-<n>-demos/` and the user approved them.
  - Sample 1 matches cross-plan's actual step 1.3, with no missing or extra branches or actions. **Verify by:** compare it step by step against `skills/cross-plan/SKILL.md` §1.3. *Why:* a sample that misdescribes the skill is a bad first example.
- `skills/cross-plan/templates/decision-tree-demo.html` exists: one self-contained, tested template that holds one tree. The playbook tells the agent to copy it and fill in only the tree data and behaviors. It supports decision trees (questions, answer-labelled branches, outcomes) and behavior trees (sequence, fallback, parallel and repeat control nodes, plus conditions and actions). (Added at step 3.1, approved by the user.)
- Two sample demos made by following the finished playbook exist: a decision tree of cross-plan step 1.3 (revision loop) and a behavior tree of a Task-running agent loop. The user has approved both.

> Note: the `final verification` sub field of the `final state` field should contain a list of paths to demos of the final global state, explicit rules that defined the intended final state and any other form of specification defining what the final state after the request is met should look like. These are basically all the parameters that are needed to create a verification later once the execution agent passes over this plan.



## Current Delta
- **Missing playbook.** `skills/cross-plan/playbooks-demos/` holds only `interactive-prototype.md`, `slides.md`, `spec.md` and `video.md`. `decision-tree.md` must be **added**, following `skills/cross-plan/templates/playbook-demo.md`.
- **Today, tree-shaped requests are steered elsewhere.** Three existing `When To Use` lines could claim branching logic and need a one-sentence pointer to `decision-tree.md` (**change**, one sentence each, nothing else):
  - `skills/cross-plan/playbooks-demos/spec.md:4`: "…back-end behavior, **data rules**, APIs…" sends rule logic to a spec-only demo.
  - `skills/cross-plan/playbooks-demos/interactive-prototype.md:6`: "Not for back-end-only or **non-visual behavior**. Use `spec.md` for that." sends non-visual decision logic to spec.
  - `skills/cross-plan/playbooks-demos/slides.md:4`: "…a structure or architecture, **a process**, or a set of options." could claim a branching process.
  - `video.md` ("a flow over time") does not claim branching logic and is left unchanged.
- **No worked samples exist.** The two samples (a decision tree of cross-plan step 1.3 and a behavior tree of a Task-running agent loop) must be **added** by following the finished playbook. The prototype `plan/plan-3/demos/01-decision-tree-demo.html` is a mockup made before the playbook existed, so it does not count as a sample.
- **No change needed in `skills/cross-plan/SKILL.md`.** Step 1.2 (`SKILL.md:83`) finds playbooks by kebab-case title in `./playbooks-demos/`, so a new file is picked up without edits. Its "strong preference for visual playbooks" rule already covers the new playbook, since the new playbook is visual.
- **Missing template.** `skills/cross-plan/templates/` holds only `plan.md`, `sub-plan.md` and `playbook-demo.md`. `decision-tree-demo.html` must be **added**, built from the approved prototype `plan/plan-3/demos/01-decision-tree-demo.html` (see `how`).
- **Glossary and docs are already done.** During step 3.1 (`/grill-how-with-docs`), `GLOSSARY.md` "Demo Playbook" was changed to "The instructions, and any template they use, …", `docs/adr/0007-decision-tree-playbook-ships-a-tested-template.md` was written, and its row was added to the ADR table in `README.md`. No other doc lists the playbooks by name, so nothing else needs changing.
- **Nearby work:** plan 2 ("Improve cross-plan's what", still `writing in progress`) changes how cross-plan step 1.2 offers demos. It does not touch the playbook files this plan edits.

> Note: the `current delta` field contains a list of evidence and descriptions and links to how and where the code base in its current state needs to change to match the intended outcome of the plan defined by the `final state`, `final verification` and `goal`.



## How 
- The playbook ships a tested template at `skills/cross-plan/templates/decision-tree-demo.html`. The agent copies it and fills in only the tree data and behaviors. It never hand-builds the walk or tick logic. (ADR 0007)
  - **Non-negotiable.** **Verify by:** the playbook's `Creation Steps` say to copy the template, and each sample's code matches the template apart from its data block.
- **Non-negotiable:** behaviors in the HTML and the `.spec.md` match word for word. **Verify by:** a text diff of the two lists for each sample.
- The template is built from the approved prototype `plan/plan-3/demos/01-decision-tree-demo.html`, with the tabs and the sample data removed.
- One tree per HTML file, with no tabs. Two trees are two demos (`01-…`, `02-…`), each with its own `.spec.md`.
- Each behavior is written once, in the tree data next to its path, then copied word for word into the spec's `Behaviors` section. A creation step checks that the two match exactly.
- Self-check in the playbook's `Creation Steps`: if Playwright is available, a script clicks every path, confirms that each one lands on its outcome, and checks for page errors. If not, the agent walks every path by hand. In both cases the page's "N paths · N behaviors" counter must match.
- Parallel nodes succeed only if all of their children succeed.
- Node colors follow the repo's diagram style in `docs/images/`: amber pills for questions and conditions, blue for actions, green for outcomes, purple for control nodes.
- The two worked samples are stored in this plan's Task demo folder, `plan/plan-3/task-<n>-demos/`.
- The pointer sentence, word for word: *"If the logic branches (if this, then that, otherwise something else), use `decision-tree.md` instead."* It is appended to the end of `skills/cross-plan/playbooks-demos/spec.md:4`, `interactive-prototype.md:6` and `slides.md:4`. Nothing else in those files changes.

> Note: the `how` field contains a list of the specific requirements, directions and methods the user wants for closing the `current delta`. Items copied from the request before step 3 are marked `(from initial request)`. Each `how` non-negotiable is listed with its **Verify by**.



## Road Map

| id | Title | Sub-plan | File scope | depends-on | Parallel |
|----|-------|----------|------------|------------|----------|
| 3.1 | Build the tree template | `plan/plan-3/task-1.md` | `skills/cross-plan/templates/decision-tree-demo.html` | | no |
| 3.2 | Write the playbook and pointers | `plan/plan-3/task-2.md` | `skills/cross-plan/playbooks-demos/decision-tree.md`<br>`skills/cross-plan/playbooks-demos/spec.md`<br>`skills/cross-plan/playbooks-demos/interactive-prototype.md`<br>`skills/cross-plan/playbooks-demos/slides.md` | 3.1 | no |
| 3.3 | Make the two worked samples | `plan/plan-3/task-3.md` | `plan/plan-3/task-3-demos/01-cross-plan-revision-loop.html`<br>`plan/plan-3/task-3-demos/01-cross-plan-revision-loop.spec.md`<br>`plan/plan-3/task-3-demos/02-task-agent-loop.html`<br>`plan/plan-3/task-3-demos/02-task-agent-loop.spec.md` | 3.2 | no |

> Note: the `road map` field has one row per `Task`. `File scope` lists the exact files the `Task` may create, change or delete, each relative to the project root, and is the only place a `Task`'s file scope is recorded. `Parallel` is `yes` when the `Task` may run at the same time as every `Task` it does not wait for.

### Road map evolution
