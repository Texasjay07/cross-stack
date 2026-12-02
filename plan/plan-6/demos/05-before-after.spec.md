# Spec: 05 · Plan 6 before/after

## Behaviors
- **Given** `skills/cross-plan/SKILL.md`, **when** it is searched for a call to `/grill-what` or `/grill-how` that has no `-with-docs` suffix, **then** none is found, and steps 1.1, 1.2, 1.3, 3.1, 4.4 and 6.1 name `/grill-what-with-docs` and steps 4.4, 5.2 and 6.1 name `/grill-how-with-docs`.
- **Given** a plan in step 3.1, **when** any gap in its `current delta` has no decision addressing it, **then** step 3.1 does not end (demo 01).
- **Given** the research rule in cross-plan's Non-Negotiables, **when** the user says yes to research, **then** `/cross-research` runs, not a plain `general-purpose` web agent.
- **Given** a recommendation with no evidence behind it, **when** the agent is about to show it, **then** it first asks "I'm guessing here; want me to research this first?" and, on no, shows it marked as a guess (demo 02).
- **Given** any of the 6 option moments, **when** options are shown, **then** 3–4 appear (never more than 5) plus exactly one "also considered" line (demo 02).
- **Given** any of the 5 grill skills, **when** the user answers too broadly, is unsure for lack of background, or uses a vague term, **then** the skill splits the question, re-asks after research or an explanation, or asks what the term means concretely, respectively (demo 03).
- **Given** a how decision that is a foundation change, **when** options are drafted, **then** one deep option is among them and the recommendation favors depth unless it costs the user's experience (demo 02).
- **Given** a plan run in step 1.2, **when** no demo has been built yet, **then** a menu of at least 3 demo ideas, each with its playbook, is shown first, naming which one comes first.
- **Given** a plan whose `depends on plans` lists a plan that is not done, or whose files a running plan also touches, **when** `/cross-execute` is run on it, **then** it refuses, names the blocking plan and sets the status to `queued` (demo 04).

## Rules
- The swap changes only the skill names at each call site; no other wording in those lines changes.
- A new principle file holds Matt Pocock's definitions (deep module, shallow module, the deletion test, seam, testing at the seams) and is named `principle-deep-modules` and is listed in cross-plan's Principles list at steps 3.1 and 4.1.
- Foundation change = adding a module others call, changing what a module exposes, or moving behavior between modules. Editing the inside of one module is not.
- The deep-modules ideal does not change step 2 (Delta).
- Skills, playbooks and principles count as modules in skill repos.
- The plan template gains a `depends on plans` field and a `queued` status.
- Every plan not `done` (plans 3, 4 and 5) gets `depends on plans` filled in.
- Research never runs without the user's yes.

## Examples
| Input | Expected output |
|-------|-----------------|
| `grep -nE "/grill-(what|how)\b" skills/cross-plan/SKILL.md` (no `-with-docs`) | no matches |
| Plan 5's delta (5 gaps) re-run through step 3.1 | opening questions each name a gap; 3.1 ends only once all 5 have a decision |
| Grill question where the user writes "make it deep, not shallow" | next round asks what "deep" means concretely |
| `/cross-execute plan-6` while plan 4 is `approved` | "Plan 6 waits for plan 4 (not done). Queued." |

## Not shown in the demo
- Exact new wording of each changed step (written during execution, following the minimal-edit rule for existing skill text).
- How the best-option filter invokes `/interrogate` and `/arena` (decided in step 3).
- The later plans' work (right column of the last slide) is out of scope.
