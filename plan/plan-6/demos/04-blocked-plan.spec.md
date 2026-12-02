# Spec: 04 · Running a plan that depends on unfinished plans

## Behaviors
- **Given** plan N lists plans it depends on, **when** every one of them is done and no running plan touches N's files, **then** plan N runs as it does today.
- **Given** plan N lists plans it depends on, all done, **when** a running plan touches some of N's files and, once that plan is done, the user says yes to 'start plan N now?', **then** /cross-execute first refused, named the running plan and set N to queued, and now sets N to in progress and runs it.
- **Given** plan N lists plans it depends on, all done, **when** a running plan touches some of N's files and, once that plan is done, the user says no, **then** plan N stays queued until the user starts it.
- **Given** plan N lists plans it depends on, **when** one of them is not done and, once it is done, the user says yes to 'start plan N now?', **then** /cross-execute first refused, named the unfinished plan and set N to queued, and now sets N to in progress and runs it.
- **Given** plan N lists plans it depends on, **when** one of them is not done and, once it is done, the user says no, **then** plan N stays queued until the user starts it.

## Rules
- Every plan has a `depends on plans` field (a list of plan ids, possibly empty).
- In step 4, `/cross-plan` scans every plan whose status is not `done` or `discarded` and proposes the list. A plan belongs on it when this plan uses something it creates (a skill, a file, a feature), when both plans change the same files, or when the user names it. The user confirms the list before it is written.
- `queued` is a new plan status, listed in the plan template beside `approved` and `in progress`, and shown in the Plan View like any other status.
- A running plan (status `in progress`) blocks any plan whose files overlap it, even when neither lists the other.
- A queued plan never starts on its own: it starts only after the user says yes.
- Every plan not `done` (plans 3, 4 and 5) gets its `depends on plans` filled in.
- When a plan that a queued plan depends on is `discarded`, the queued plan stays `queued` and the user is asked: "Plan <x> was discarded; plan <n> depended on it. Remove the dependency and start, or keep plan <n> queued?"

## Examples
| Input | Expected output |
|-------|-----------------|
| `/cross-execute plan-6` while plan 4 (which plan 6 depends on) is `approved` | "Plan 6 waits for plan 4 (not done). Queued." Plan 6's status becomes `queued`; nothing runs. |
| Plan 4's run finishes and is approved | Its wrap-up asks: "Plan 6 was waiting for plan 4 and is now unblocked. Start plan 6 now?" |
| `/cross-execute plan-7` (no dependencies) while plan 6 is `in progress` and both change `skills/cross-plan/SKILL.md` | Refused, names plan 6, plan 7 becomes `queued`. |
| `/cross-execute plan-8`, all dependencies done, no overlap | Runs exactly as today. |
| Plan 4 is set to `discarded` while plan 6 is `queued` on it | Plan 6 stays `queued`; the user is asked: "Plan 4 was discarded; plan 6 depended on it. Remove the dependency and start, or keep plan 6 queued?" |

## Not shown in the demo
- How `/cross-plan` finds the dependencies in step 4 (it proposes, the user confirms); covered in Rules.
- How file overlap is computed (from the plans' Road Map file scopes).
- The discarded-blocker case (no path in the tree; covered in Rules and Examples).
