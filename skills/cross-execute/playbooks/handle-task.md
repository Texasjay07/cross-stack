# Handle Task

## When To Use
This Handler Playbook is run every time a `task` entry is started from the Execution Queue. 

## Description
This playbook contains the universal steps that are always run for every Task that is executed. Step 1 is run by the Execution Agent. Every other step is run by the Execution Sub-agent it spawns.

## Rules For The Execution Sub-agent

* **Never open the Verification Layer**, the Coverage Map or the Evidence, and never run Checks (ADR 0003, ADR 0005). A hook refuses these calls. If one is refused, do not look for another way in. You learn whether your work is correct only from a judge's verdict.
  This is enforced by the hook in `cross-execute-sub-chef`, which refuses your reads, searches and edits of the layer and every command listed as running Checks. Shell commands are checked on a best-effort basis only, and the hook works only in Claude Code with a trusted project folder.
* **Never write tests.** You may run the app and write throwaway scripts to see what your code does. Keep them in `<project root>/.cross-worktrees/scratch-<your branch>/`, never commit them, and delete them before step 5.
* **Stay inside your worktree and your Task.** Never edit files outside the Sub-plan's file scope, `out of scope` or `Permissions`. Never write the plan, Sub-plan or queue files: put what they need in your report.
  The hook enforces part of this: you may edit files only under `.cross-worktrees/`, and never the plan files. The Sub-plan's file scope and writes made through shell commands are not enforced.
  # TODO (Permissions / Problem Solving Philosophy, undecided): what you do when the work needs a file outside the Sub-plan's file scope (today: the plan's "scope creep" rule; proposed: always `needs-human` unless `Permissions` allows it), and when it needs something `Permissions` doesn't mention at all, such as adding a library, deleting a file or changing a database table (proposed: treat it as an undecided choice, below).
* **One agent of your own at a time.** You may run one judge (`cross-judge-chef`) or one Verification Handler (`cross-verification-chef`) at a time, and you wait for it. You never start any other agent.
  This lets the Execution Agent stay under the agent cap by counting each Execution Sub-agent as two, and it keeps two judges from running Checks over each other in the same worktree.
* **Indicate when a user is needed.** When you need the user, stop and report `needs-human`.
* **Undecided choices** follow the Run Settings in your brief. With `always decide`, pick the option closest to the plan and or sub-plans.
  # TODO (Permissions / Problem Solving Philosophy, undecided): does something the plan's `Permissions` don't mention count as an undecided choice? And when a plan rule ("ask before adding a library") and this setting (`always decide`) disagree, which one wins?

## Steps

### 1. Create An Execution Sub-agent

For the Execution Agent. Spawn one fresh Execution Sub-agent (`cross-execute-sub-chef`), on the model in the Run Settings. Its brief opens with the goal of the plan and the Task, then holds:
* the absolute path to this file;
* the project root, and the paths to the plan and the Sub-plan;
* the entry id, and the id of its `with` verification entry, if there is one;
* the plan branch, and the name of its own branch: `cross/plan-<id>-task-<n>`;
* the Run Settings it needs: judge model, judge requirements, fix attempts, the rule for undecided choices, `Task merge approval`, and the model for Verification Handlers.

Before you spawn it, write its file list (`SKILL.md` step 3.2, "File lists").

Keep the sub-agent's id. You may need to resume it later with a fix request (`handle-verification.md`).

### 2. Set Up

1. Read the Sub-plan and its parent plan in full: `Goal`, `Why`, `Out of scope`, `Permissions`, `Final Verification`, `Current Delta`, `How` and `Other Specs`. Open the demos they list. Never open the Verification Layer.
2. Run `./new-branch.md` to create your branch from the tip of the plan branch, in its own worktree. Do all of your work in that worktree.

### 3. Create Actionable Items

1. Run the steps in `./task-decompose.md`. It returns an ordered list of Actionable Items with their verification points.
2. Add each Actionable Item to the to-do list tool, with its verification point if it has one. Complete them in order.

### 4. Execute Each Actionable Item

For each Actionable Item in the to-do list, from the first to the last, run the following steps:

1. **An item that changes the Verification Layer.** If `task-decompose` marked the item as changing the Verification Layer, do not do it yourself. Spawn a fresh Verification Handler (`cross-verification-chef`). Its brief holds the goal, the paths to the plan and the Sub-plan, the item, the worktree path, and that it was started inside a Task. Wait for its reply, then go to step 4.5. It commits its own change and replies with only its commit and one of `done`, `already covered` or `stopped`.
2. **Read** the `When To Use` section of each Execution Playbook in this folder: `./feature.md`, `./bug-fix.md`, `./refactoring.md` and `./prototype.md`.
3. **Match the item with a playbook.**
   * If exactly one fits, run its steps for this item.
   * If several fit, pick the most specific: `bug-fix`, then `refactoring`, then `feature`. Use `prototype` only when the item is a decision, not a change.
   * If none fits, carry out the item directly, following the Sub-plan.
4. **Commit** the item as one small commit in your worktree: `<type>(<task id>): <what the item did>`, with `type` one of `feat`, `fix`, `refactor` or `chore`. Never commit scratch files.
5. **At a verification point.** If `task-decompose` gave this item a verification point, run a verification (`./handle-verification.md`, "Run A Verification") on your branch's current commit, then act on the verdict:
   * **Pass**, or **pass with expected failures**: go on to the next item.
   * **A Check cannot find code that moved** (it points at a file your work moved or renamed): spawn a fresh Verification Handler to update only that Check's path to the code, then run a new verification.
   * **A Check contradicts the plan:** stop and report `needs-human`.
   * **Problem:** fix it with `./bug-fix.md`, working only from the verdict, commit the fix, and run a new verification. Repeat up to the fix attempts in your brief. When they run out, stop and report `needs-human`.
     # TODO (Permissions / Problem Solving Philosophy, undecided): should a problem first follow a plan rule, as `SKILL.md` step 3.2.5 says? That depends on whether the Problem Solving Philosophy is kept at all, or folded into `Permissions` as `allowed` / `forbidden` / `ask first` entries.

   # TODO: temporary version of this step, agreed for now so the playbook works end to end. Revisit later and make the handling of verification points inside a Task more sophisticated.

### 5. Wrap Up

1. **Take in the Plan Branch.** Merge the latest Plan Branch into your branch, in your worktree (`git merge <plan branch>`). No Task running beside yours edits your files, so this should go through cleanly. If git reports a conflict, stop and report `needs-human`.
   # TODO (M5, undecided): how a merge conflict is handled. To be replaced with pstack's merge-conflict logic.
2. **Run the Task's own verification**, its `with` verification entry. It is a verification point like the others, but on the whole layer: it covers every `final verification` item of the Sub-plan, every Actionable Item is executed, and nothing is excused, so every failure is a `problem`. Act on the verdict as in step 4.5. After every fix, start again at step 5.1.
3. **Merge, or open a PR**, as `Task merge approval` in your brief says:
   * `hands-off`: move the Plan Branch to your verified commit with `git -C <project root> merge --ff-only <your branch>`, since the Plan Branch is checked out in the project root. This only succeeds if the Plan Branch has not moved since step 5.1, so the Plan Branch then holds exactly the commit the judge passed, with every commit kept. If it fails because the Plan Branch moved, go back to step 5.1. If git is busy with another merge, wait a moment and try again.
   * `hands-on`: push your branch and open a PR from it into the Plan Branch, following `./opening-a-pr.md` with your branch in place of the Plan Branch. Do not merge it. Report `needs-human`, with "review the PR at <link>" as what you need. The run merges it after the user approves (step 7).
     # TODO (undecided): who merges an approved Task PR. Written here: the user approves or comments, and the run merges, so it can verify again if the Plan Branch moved. The alternative is that the user clicks merge on the PR, but then nothing re-verifies a Plan Branch that moved after the review.
4. **Report** to the Execution Agent, then stop:

   ```md
   - **Goal:** <the goal of the Task>
   - **Entries:** T<n>: done | needs-human | failed. V<n>: done | needs-human | failed
   - **Branch:** <branch>, merged into <plan branch> at <commit>, or waiting in PR <link>, or not merged
   - **Files changed:** <list>
   - **Actionable Items:** <one line each: done or needs-human>
   - **Last verdict:** <verbatim>
   - **Choices made:** <each undecided choice you settled, and why>
   - **Notes for road map evolution:** <what was done, what changed, what was left unfinished and why>
   - **Needs human:** <the record fields from SKILL.md step 3.2, or "none">
   ```

### 6. When You Are Resumed

The Execution Agent may resume you after you report.
* **With the user's answer** to a `needs-human` report: continue from where you stopped, with a new set of fix attempts.
* **With a fix request** from a later verification: the brief holds the verdict and the name of a fix branch. Run `./new-branch.md` for the fix branch from the tip of the plan branch, fix the problem with `./bug-fix.md` working only from the verdict, run a verification that covers the failed requirement, run `./task-ship.md`, and report as in step 5.4.
  # TODO (M3d, undecided): a fix request only comes from a verification on the Plan Branch that fails after a merge. Every merge is now verified first, so decide whether this case still exists.

### 7. When You Are Started For A Task's PR

With `Task merge approval` set to `hands-on`, a fresh Execution Sub-agent finishes the Task once the user has looked at its PR. Its brief holds the PR link and the same facts as step 1.

1. Read the Sub-plan and the plan as in step 2.1, and the PR's review and comments. Work in the Task's existing worktree and branch.
2. **Comments that ask for changes:** treat each as an Actionable Item and run steps 4.2 to 4.5 for it. Then run steps 5.1 and 5.2, push your branch so the PR updates, and report `needs-human` again, with "review the PR at <link>".
3. **Approved:** if the Plan Branch moved since the last verification, run steps 5.1 and 5.2 first. The user is not asked again unless that verification fails and the code has to change. Then merge as in step 5.3 `hands-off`, and push the Plan Branch, which marks the PR as merged.
4. Report as in step 5.4.
