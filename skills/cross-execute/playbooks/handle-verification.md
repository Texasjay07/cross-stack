# Handle Verification

## When To Use
This Handler Playbook is run for every `verification` entry whose `run by` is `judge`, by the Execution Agent.

## Description
Every verification is run by a fresh judge (ADR 0003). The agent that reaches the verification, called the caller here, only briefs the judge and reads its verdict. It never runs Checks and never reads them or their output.

## Run A Verification

Apply `principle-incremental-verification`.

1. **Name what to verify.**
   * Inside a Task: the current commit of the Task's branch, in its worktree.
   * A `verification` entry run by `judge`: the current tip of the plan branch. For the final verification, the project root itself, since nothing else is running.
2. **Spawn a fresh judge** (`cross-judge-chef`), on the judge model in the Run Settings. Use a new judge for every run.
3. **Brief it with facts and paths only**, never an explanation, reasoning or opinion of your own:
   * the goal of the plan;
   * the project root, the folder to run in, and the branch and commit to verify;
   * the paths to the plan, the Sub-plans involved, the Coverage Map and `plan/plan-<id>/verdicts/`;
   * the `final verification` items expected to be met by now, or the Tasks named in the entry;
   * inside a Task, the list of Actionable Items, each marked executed or not yet executed;
   * whether this is a Task's own verification or the final verification, where nothing is excused;
   * the judge requirements from the Run Settings;
   * inside a Task, the smaller set of Checks to run, only if `task-decompose` chose one for this verification point because the whole layer is too slow. Otherwise the judge runs the whole layer.
     # TODO (E-b, undecided): the sub-agent never sees the layer, so it cannot know the layer is slow or name Checks. Who decides on a smaller set: the judge, from how long the layer takes; the step 2 Verification Handler, by recording a fast-subset command in the Coverage Map; or the sub-agent, by naming `final verification` items whose Checks the judge runs?
4. **The judge** works as its definition says: it picks the Baseline, runs the whole layer, compares, investigates every failure and returns a verdict. It never changes code or Checks.
5. **Read only the verdict.** Then act on it, as `./handle-task.md` step 4.5 says inside a Task, or as below for a `verification` entry.

## Verdict Format

The judge replies with exactly this:

```md
- **Verified:** <branch> at <commit>, in <folder>
- **Baseline:** <the verdict file used, or baseline.md>
- **Checks:** <one line each: name · Baseline or Target · pass or fail>
- **Failures:** <one block each: Check · requirement · owning Task · `expected: unfinished work`, `problem` or `moved code` (with the old and new location) · what the Check observed · the cause the judge found, with file and line>
- **Checks that contradict the plan:** <each, with the plan text it contradicts, or "none">
- **Result:** pass | pass with expected failures | problem
```

## Steps, For A Verification Entry Run By A Judge

For the Execution Agent.

# TODO (M3d, undecided): every Task Branch is now verified with the latest Plan Branch taken in, and merged only if the Plan Branch has not moved since, so every state of the Plan Branch has already passed a verification of the whole layer. Decide: (1) whether `verification` entries run on the Plan Branch (checkpoints such as "Tasks 7.1 and 7.2 together") are still needed at all; (2) whether the final verification stays, as a second opinion, a guard against flaky Checks and the verdict the PR reports; (3) whether this fix loop (fix branches, resuming the owning Task's sub-agent) is still needed, since it only runs when a verification on the Plan Branch fails after a merge. This section is unchanged until then.

1. **Run A Verification**, as above.
2. **Save the verdict** as `plan/plan-<id>/verdicts/<entry id>.md`.
3. **Pass:** mark the entry `done`.
4. **A Check contradicts the plan:** mark the entry `needs-human` and write its record (`SKILL.md` step 3.2).
5. **Problem:** follow the plan's `Problem Solving Philosophy` if it has a rule for it. Otherwise run the fix loop:
   # TODO (Permissions / Problem Solving Philosophy, undecided): if the Problem Solving Philosophy is dropped, a regression is handled like any other failure (this fix loop) and there is no plan rule to check first. Decide whether it stays.
   1. For each failed requirement, find the Task that owns it in the Coverage Map.
   2. Resume that Task's Execution Sub-agent with a fix request: the verdict, verbatim, and a fix branch named `cross/plan-<id>-fix-<entry id>-<attempt>`. If no single Task owns the requirement, or the sub-agent cannot be resumed, spawn a fresh Execution Sub-agent with `./handle-task.md`, the verdict as its instructions, the plan paths and the fix branch.
   3. When it reports that its fix is merged, run a new verification for the same entry.
   4. Repeat up to the fix attempts in the Run Settings. When they run out, mark the entry `needs-human` and write its record.
