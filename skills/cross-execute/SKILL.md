---
name: cross-execute
description: execute a plan or individual task in the format of the plans and tasks created by the `/cross-plan` skill using cross agents. 
---

# Cross Execute

Bundled skills live at `../<name>/SKILL.md` from this file, so put this file's absolute path in every prompt to an agent that you want to use this stack. The agent definitions live at `../../agents/<name>/AGENT.md` from this file's real location, and are installed in `~/.claude/agents/`.

GOALS:
* create an extensive verification layer for a cross style `plan` or individual `task` in the current project.
* complete a `plan` for the current project successfuly
* verify that the plan was completed successfully, through fresh unbiased judge agents during execution and the user's approval at the end.

## Non-negotiables

These hold in every step, for every agent of the run. The Principles section below says where each principle applies. In your reply, name each principle that shaped a decision and the specific choice it changed.

1. **Restate the goal first.** Open your first message, every agent brief, the PR's `## Why` and the final report with the goal of the plan or Task.
2. **A fresh judge runs every verification** (ADR 0003). The agent that did the work never runs Checks and never reads them or their output. It only receives a judge's verdict.
3. **Only a Verification Handler changes the Verification Layer** (ADR 0005), and never by weakening a Check (`principle-never-weaken-a-check`). Agents that write product code never open the layer and never write tests.
4. **Stay within the plan's `out of scope` and `Permissions`.** Work that seems to need more is a problem for the plan's `Problem Solving Philosophy`, not a reason to widen the scope. 
   # TODO (Permissions / Problem Solving Philosophy, undecided): if the Problem Solving Philosophy is dropped, who decides what happens when work needs more than `Permissions` allow? Proposed: always `needs-human` for a file outside the file scope, and the `Undecided choices` Run Setting for anything `Permissions` don't mention.
5. **One writer.** During steps 2 to 4 only the Execution Agent writes the queue file, the plan and Sub-plan files, `road map evolution`, the verdicts and the Verification Layer paths file. Every other agent reports to it.
6. **Run Settings are written nowhere** (ADR 0004). Not in the plan, not in the queue file, not in any other file.
7. **Never block on the user** (`principle-never-block-on-the-human`). Work that does not depend on an open question keeps running.
8. **Never change what the plan asks for.** No agent of the run changes the `Goal`, `Why`, `Out of scope`, `Permissions`, `Final State`, `Final Verification` or `How` of the plan or a Sub-plan, or the Tasks in the Road Map, and none creates a plan or Sub-plan file. The only changes allowed are setting statuses, adding dated lines to `road map evolution`, updating `Current Delta` on major drift (step 3.1.3), and writing the run's own files inside `plan/plan-<id>/`.


STEPS:

## 0. Specify Agents And Autonomy

GOALS:
* The user has seen the Execution Agent's default Run Settings and said which ones to change for this run.
* The user has set the agent cap explicitly.
* The changes are ready to hand to the Execution Agent. Run Settings are written nowhere else (ADR 0004).

STEPS:
1. Read the default Run Settings from the `cross-execute-chef` agent definition (`../../agents/cross-execute-chef/AGENT.md`) and show them to the user as one table.
2. Ask the user explicitly how many agents may run at once, and tell them the default.
3. Ask once whether they want to change any other setting.
4. Keep only the changes. They are passed to the Execution Agent when it is spawned in step 1, and it holds them for the whole run. Do not write them into the plan, the Execution Queue or any other file.

## 1. Identify The Plan or Task

GOALS: 
* Identify if the user wants to execute a full plan and all of it sub tasks, a singular task, or a selection of tasks from a plan.
* Identify the specific plan, task, or plan and tasks by ID within the current project.
* Update the states of the plans and tasks to `in progress`.

STEPS:
1. The input for this skill should include identification of the task or full plan that is to be executed. If it was not provided in the input or was unclear in any way, ask the user for the plan or plan and task ID. Additionally, if it was unclear of the user wanted to complete an entire plan or just a task of a plan ask the user explicitly.
2. Identify and explicitly confirmed with the user the ID of the plan or task that is to be executed is correct. When individual tasks were selected, also tell the user which unfinished tasks will run as well because the selected ones depend on them, directly or through other tasks. This is a notice, not a question. Also tell them that the project folder will be switched to a new branch for the run (see `playbooks/new-branch.md`).
3. Update the state of the plan and or task/s to `in progress`.
4. Hand over to the Execution Agent. Spawn `cross-execute-chef` as a background agent. Its brief holds the goal, the absolute path to this file, the project root, the confirmed ids, and the Run Settings changes from step 0. If the user changed the Execution Agent's model, pass it as the spawn's model. The Execution Agent runs steps 2 to 4.4. The main agent runs none of them: it only passes the Execution Agent's questions to the user, resumes it with the answers, and runs steps 4.5 and 4.6.

## 2. Update The Verification Layer

GOALS:
* Create or expand an existing cross style verification layer for the current project corresponding to the plan and or task being executed.
* The hook that keeps code-writing agents out of the layer knows where the layer is.

STEPS: 
0. get the **path/s from the root folder of the project to the `plan` and or `tasks`** of the plan and or task that is being executed.
1. Spawn a fresh Verification Handler (`cross-verification-chef`) to run the `/cross-verification` skill, and keep only the summary it returns. **Input the list of path/s identifyed in step 0 of this section, and the judge model and judge requirements from the Run Settings.**
2. Write `plan/plan-<id>/verification-layer-paths.txt` from the paths the Verification Handler returned: one path per line, relative to the project root, for the verification home, the Evidence folder, the Coverage Map, the verify skill and any Check outside the verification home. Add one line `command: <command>` for every command in the Coverage Map that runs Checks. The hook `agents/hooks/guard-verification-layer.py` reads this file.
3. Save the red-first result as `plan/plan-<id>/verdicts/baseline.md`: every Check, and whether it passed. It is the Baseline of the first verification of the run.

## 3. Execute The Plan

GOALS:
* Carry out every Task in the run as its Sub-plan describes.
* Have a fresh judge confirm that the Checks of every Task in the run pass and that nothing that passed before has stopped passing.
* Stay within the plan's `out of scope` and `Permissions`.
* Keep the Execution Queue and `road map evolution` true: what was done, what changed, and anything left unfinished with its reason.

STEPS: 

### 3.1. Create The Execution Queue

GOALS:
* The current state of the plan and every Task in scope is known: which are done, which are not, and whether the code has drifted from what the plan assumed.
* `plan/plan-<id>/execution-queue.md` lists every Queue Entry of this run: what will be carried out, what each entry waits for, and who runs it.
* Nothing has been executed and the Verification Layer is unchanged. This step only reads, plans, and writes the queue file and, on major drift, the plan.

STEPS:
1. **Read the state.** Open the plan, every Sub-plan in its Road Map, the Coverage Map, and the red-first result returned by step 2. For each Task, note its `Status`, its `depends-on`, whether its Checks passed in step 2's run, and anything about it in `road map evolution`. When only Tasks were selected, still read the parent plan.
2. **Fix the scope.** Start from the plan or Tasks identified in step 1. Add every Task they depend on, directly or through other Tasks, that is not done. A Task counts as done only if its status is `done` and its Checks passed in step 2's run. Leave done Tasks out of the queue. Name every Task added this way in the summary of step 9 and in the final report.
3. **Check for drift.** Skim the commits since the plan's `Date` that touch the file scope of any Task in scope. Only if a remaining Task's `How` can no longer be followed as written, because files, modules or APIs it names were removed, moved or rewritten, update that plan's or Sub-plan's `Current Delta` and add a dated line to `road map evolution` saying what changed. Ignore any smaller drift.
4. **Check the Road Map.** Treat each Task's `depends-on` and parallel marking as given. If the Road Map contradicts itself or the state from step 1 (a dependency cycle, a Task with no Sub-plan, a status its Checks contradict), stop and handle it under the plan's `Problem Solving Philosophy`. Never redesign the plan in this step.
   # TODO (Permissions / Problem Solving Philosophy, undecided): if the Problem Solving Philosophy is dropped, a Road Map that contradicts itself has no plan rule to follow. Proposed: always `needs-human`, since the run never changes the plan.
5. **List the entries.** Break the run down into everything it has to do, without labeling anything yet (`principle-decompose-tasks`, applied to the run, not to the Tasks).
   * Fixed: every Task in scope is exactly one entry. It is broken into Actionable Items later, in step 3.2.
   * Fixed: every Task ends with its own verification of the whole layer, run on its Task Branch after the branch takes in the latest Plan Branch (`playbooks/handle-task.md` step 5). It is the `verification` entry run `with` that Task.
   * Fixed: the run starts with an entry that creates the plan branch, and ends with one verification of every Task in the run followed by one entry that ships the run.
   * Wherever sensible: a verification where Tasks built separately first meet (`principle-incremental-verification`).
     # TODO (M3d, undecided): since every Task Branch is verified together with the latest Plan Branch before it merges, every state of the Plan Branch has already passed the whole layer. Decide whether checkpoint verifications on the Plan Branch (the bullet above) are still needed, and whether the final verification stays as a second opinion and as the verdict the PR reports.
   * One entry for each item of the plan's own `How` or `final verification` that no Task covers.
   * Any other action the run needs, such as a code change that belongs to no Task but is required by the plan.
   * For every entry that edits code and is not a Task, work out which files it will edit. They are its file list.
     # TODO (M3d, undecided): must an entry that edits code and is not a Task also get its own branch and a passing verification (with the latest Plan Branch taken in) before it merges, exactly like a Task?
   * Never an entry that changes the Verification Layer. A change to the layer only happens inside a Task (`playbooks/handle-task.md`) or after the user decides a Check is wrong (step 3.2).
6. **Label the entries.** Go through the finished list and give each entry the one label that fits, or none:
   * `task`: one Task of the Road Map.
   * `verification`: runs Checks and edits nothing.
   * `plan`: work at the scale of the whole plan that no Task covers.
   * no label: anything else, such as creating the plan branch, shipping, or a code change that belongs to no Task.
7. **Set the order.** Give every entry a `waits-for` list of the entries that must be done before it may start. Build it from the Road Map's `depends-on`, then add any other ordering the plan, the Run Settings or the Execution Playbooks require. Two entries that edit the same file never run at the same time: make one wait for the other, directly or through others. A Task's file list is its file scope in the Road Map. Every entry waits, directly or through others, for the entry that creates the plan branch. The final verification waits, directly or through others, for every entry except the ship entry, and the ship entry waits for the final verification. Step 3.2 starts an entry as soon as everything it waits for is done and follows no other order, so every ordering rule must be written here.
8. **Write the queue file** to `plan/plan-<id>/execution-queue.md` as one table. An id is a letter for the label (`T` task, `V` verification, `P` plan, `E` no label) and a number. `run by` is:
   * `with <id>` for a `verification` entry that directly follows one `task` or `plan` entry and waits for nothing else. The Execution Sub-agent of that entry runs it at the end of its work.
   * `judge` for every other `verification` entry. The Execution Agent starts a fresh judge for it.
   * `sub-agent` for everything else. A fresh Execution Sub-agent runs it.

   `files` is `Road Map` for a `task` entry, the file list from step 5 for any other entry that edits code, and empty otherwise. Every `status` starts as `pending`. Under the table, write the plan branch and the branch it starts from once the first entry reports them. For example:

   ```md
   | id | label        | covers                                  | files          | waits-for | run by    | status  |
   |----|--------------|-----------------------------------------|----------------|-----------|-----------|---------|
   | E1 |              | create the plan branch                  |                |           | sub-agent | pending |
   | T1 | task         | Task 7.1                                | Road Map       | E1        | sub-agent | pending |
   | V1 | verification | Checks of Task 7.1                      |                | T1        | with T1   | pending |
   | T2 | task         | Task 7.2                                | Road Map       | E1        | sub-agent | pending |
   | V2 | verification | Checks of Task 7.2                      |                | T2        | with T2   | pending |
   | V3 | verification | Checks of Tasks 7.1 and 7.2 together    |                | V1, V2    | judge     | pending |
   | T3 | task         | Task 7.3                                | Road Map       | V3        | sub-agent | pending |
   | V4 | verification | Checks of Task 7.3                      |                | T3        | with T3   | pending |
   | P1 | plan         | plan `How`: "bump the package version"  | `package.json` | V4        | sub-agent | pending |
   | V5 | verification | every Task in the run                   |                | P1        | judge     | pending |
   | E2 |              | ship the run                            |                | V5        | sub-agent | pending |

   Plan branch: `cross/plan-7`, started from `main`.
   ```

   # TODO (M3d, undecided): V3 (a checkpoint on the Plan Branch) and V5 (the final verification) stay in this example until M3d is decided.
9. **Report and continue.** Give the path to the queue file and a one-paragraph summary of it, then go on to step 3.2. Wait for the user first only if the Run Settings say to.

### 3.2. Run The Execution Queue

GOALS:
* Every Queue Entry is `done`, or is reported with the reason it is not.
* Every verification was run by a fresh judge. No agent that did the work read a Check or its output.
* The queue file and the plan files show the true state of the run at every moment.

RULES:
* **One branch per entry of work.** Every `task`, `plan` and unlabeled code entry is carried out on its own branch, in its own worktree at `<project root>/.cross-worktrees/<branch name with every "/" replaced by "-">`. How branches are created, merged and shipped is decided by the git playbooks (`new-branch`, `task-ship`, `merge`, `opening-a-pr`, `shipping`), never by this step.
* **Verified before merged.** A Task Branch is merged into the Plan Branch only after the Task's own verification passed with the latest Plan Branch taken in, and only if the Plan Branch has not moved since. Otherwise it takes in the new work and is verified again (`playbooks/handle-task.md` step 5). With `Task merge approval` set to `hands-on`, it also needs the user's approval of its PR.
* **File lists.** When you start an entry that edits code, write its file list to `plan/plan-<id>/file-scopes/<worktree folder>.txt`, one path, folder or glob per line, relative to the worktree: the Task's file scope from the Road Map, or the entry's `files` from the queue. The hook refuses the sub-agent's edits outside it.
* **One writer.** See the Non-negotiables. Save every verdict you receive as `plan/plan-<id>/verdicts/<entry id>.md`, replacing an older one for the same entry.
* **Statuses.** An entry is `pending`, `running`, `needs-human`, `done`, `failed` or `skipped`. A `task` entry is `done` only once its branch is merged into the Plan Branch, so nothing that waits for it starts before its work is there. Tasks and the plan stay `in progress` throughout this step; `done` is set in step 4.
* **Independent verification** (ADR 0003, ADR 0005). An agent that writes code never runs Checks and never opens the Verification Layer, the Coverage Map or the Evidence. It only receives a judge's verdict. The Execution Agent never writes code, never runs Checks and never edits the Verification Layer.
* **Agent cap.** Never have more agents running at once than the agent cap in the Run Settings. Count each running Execution Sub-agent as two, since it may run one judge or Verification Handler of its own at a time. Count each judge or Verification Handler you start yourself as one. The Execution Agent does not count.

STEPS, for the Execution Agent:
1. **Start what is ready.** An entry is ready when it is `pending` and every entry in its `waits-for` is `done`. Start ready entries in Road Map order, then queue order, as far as the agent cap allows, and mark each `running`. Follow no order other than `waits-for`. A `with <id>` entry is marked `running` together with its entry.
2. **Run each entry by its label and `run by`.**
   * A `task` entry: run the Handler Playbook `./playbooks/handle-task.md`.
   * A `plan` entry: run the Handler Playbook `./playbooks/handle-plan.md`.
   * A `verification` entry run by `judge`: run the Handler Playbook `./playbooks/handle-verification.md`.
   * An entry with no label: follow ["Handle An Unlabeled Entry"](#handle-an-unlabeled-entry) below.
3. **Record every report.** When an agent reports, set the status of its entries in the queue file, save its last verdict, and add its notes and the choices it made to `road map evolution` as dated lines.
4. **Handle a question for the user.** When a report is `needs-human`, mark the entry `needs-human` and write its record in a `## Needs human` section under the table (format below). Keep starting every entry that does not wait for it. Once nothing else can start and nothing is running, finish with one report to the main agent that lists every record. The main agent shows the records to the user and asks what they want to do, without offering fixed options. When it resumes you with the answers, act on each one:
   * Guidance for the work: resume the same Execution Sub-agent with the answer, and mark the entry `running`. It gets a new set of fix attempts.
   * A Task's PR, with `Task merge approval` set to `hands-on`: its record says "review the PR at <link>". If the user approved it, or left comments on it, spawn a fresh Execution Sub-agent with `./playbooks/handle-task.md` step 7, the PR link and the Task's paths, and mark the entry `running`.
   * The user fixed it themselves: start a fresh judge for the entry (`handle-verification.md`).
   * A Check is wrong: start a fresh Verification Handler (`cross-verification-chef`) with the user's answer, the Check named in the verdict and the plan paths. It changes only that Check. Then start a fresh judge for the entry.
   * Drop the entry: mark it `skipped`, and every entry that waits for it, directly or through others, `skipped` as well.
   * Stop the run: start nothing new, let running entries finish, mark everything still `pending` as `skipped`, set the plan to `paused`, and go on to step 4.
5. **Handle a problem.** A problem is a verdict failure marked `problem`, or a report that says the work cannot go on.
   * First, follow the plan's `Problem Solving Philosophy` if it has a rule for this kind of problem.
     # TODO (Permissions / Problem Solving Philosophy, undecided): keep the Problem Solving Philosophy, or fold it into `Permissions` (`allowed` / `forbidden` / `ask first`)? If it is dropped: regressions go through the normal fix loop, a demo that can't be reached or looks wrong is always `needs-human`, and scope creep is always `needs-human` unless `Permissions` allows it.
   * Inside a `task` or `plan` entry, the Execution Sub-agent handles it itself (see `handle-task.md`) and only reports the outcome.
   * In a `verification` entry run by `judge`, follow the fix loop in `handle-verification.md`.
   * When the fix attempts in the Run Settings run out, or a verdict says a Check contradicts the plan, the entry becomes `needs-human` (step 4).
   * An agent that cannot run at all (it crashes, or its branch cannot be created) is retried once with a fresh agent. If that fails too, the entry is `failed`, and every entry that waits for it is `skipped`.
6. **Repeat** steps 1 to 5 until no entry is `pending` or `running`, then go on to step 4.

A `## Needs human` record has this form:

```md
### T2 · Task 7.2
- **Actionable Item:** <the item that is stuck, or "none" for a verification entry>
- **Failed requirement:** <the `final verification` item>
- **What the judge observed:** <from the last verdict>
- **What was tried:** <one line per attempt, with its result>
- **What the sub-agent thinks is wrong:** <its diagnosis>
- **What it needs from the user:** <the decision or information>
```

## 4. Wrap Up

GOALS:
* The user knows exactly what the run did and did not do, and has approved it or not.
* The status of the plan and every Task in the run is true.

STEPS, for the Execution Agent:
1. **Check the queue.** No entry is `pending` or `running`. Every entry that is not `done` has a reason in the queue file: a `needs-human` record, or a note in `road map evolution`.
2. **Check that the run shipped.** If the ship entry is not `done`, nothing was shipped. Do not ship from here. Say so in the report, and leave the worktrees under `.cross-worktrees/` in place so the user can inspect them.
3. **Write the closing line** in `road map evolution`: the date, the entries done, and the entries not done with their reason.
4. **Report to the main agent** and end. The report opens with the goal, then lists:
   * the Tasks completed, and the Tasks added to the run because others depended on them;
   * every entry not `done`, with its reason, and every open `needs-human` record;
   * the choices made under the Run Settings' rule for undecided choices;
   * the last verdict of the final verification, and the path to its Evidence;
   * the demos to compare the result against;
   * the PR link, and whether it was merged, and with `Task merge approval` set to `hands-on`, the link of every Task's PR.

STEPS, for the main agent:

5. **Ask for approval.** Show the user the report, point them to the demos and the PR, and ask whether they approve the result.
6. **Set the statuses.**
   * Approved: set every Task of the run that is fully done to `done`, and the plan to `done` if every one of its Tasks is now `done`. Otherwise the plan stays `in progress`.
   * Not approved: leave everything `in progress` and add the user's reasons to `road map evolution` as a dated line.
   * If the plan branch has a PR that is still open, commit these changes on the plan branch and push them.


## Handle An Unlabeled Entry

Every unlabeled entry is carried out by a fresh Execution Sub-agent (`cross-execute-sub-chef`), on the model in the Run Settings. Its brief opens with the goal, then holds the absolute path to the playbook it must follow, the project root, the paths to the plan, the entry's id and `covers` text, and the facts that playbook asks for.

* **Creating the plan branch:** the sub-agent runs `./playbooks/new-branch.md` for the plan branch. Write the plan branch and the branch it started from under the queue table from its report.
* **Shipping the run:** the sub-agent runs `./playbooks/shipping.md`. The brief also holds the plan branch, the branch it started from, the `Plan merge approval` from the Run Settings, and the path to the last verdict of the final verification.
* **Any other git action:** the sub-agent runs the git playbook that fits it.
* **Anything else**, such as a code change that belongs to no Task: run `./playbooks/handle-task.md` exactly as for a `task` entry, with the entry's `covers` text as the sub-agent's instructions in place of a Sub-plan, and its branch named `cross/plan-<id>-e<n>`.

## Principles

Read the leaf skill in full whenever you apply one. Each entry says when it applies.

* **`principle-decompose-tasks`**: step 3.1, to break the run into Queue Entries with their `waits-for`. Step 3.2, when an Execution Sub-agent breaks its entry into Actionable Items (`playbooks/task-decompose.md`).
* **`principle-incremental-verification`**: step 3.1, to place the `verification` entries. Step 3.2, at every verification point: Baseline, Target Checks, run, compare.
* **`principle-sequence-verifiable-units`**: steps 3.1 and 3.2. Each entry of work ends in a state its verification can check before anything that waits for it starts.
* **`principle-guard-the-context-window`**: step 3.2. The Execution Agent hands every long piece of work to a fresh agent and keeps only its report.
* **`principle-separate-before-serializing-shared-state`**: step 3.2. One branch and one worktree per entry of work, and one writer for the shared files.
* **`principle-never-weaken-a-check`**: steps 2 and 3.2. A failing Check is fixed in the code, never in the Check. Only a Verification Handler changes a Check: when the user decided it is wrong, or, without asking, to point it at code that moved (`moved code` in a verdict), changing nothing it asserts.
* **`principle-never-block-on-the-human`**: step 3.2. An entry that needs the user never stops the entries that do not depend on it.
