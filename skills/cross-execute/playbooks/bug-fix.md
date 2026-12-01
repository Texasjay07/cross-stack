### Bug fix

# TODO (G, adapting the pstack method, undecided):
# 1. `architect` (steps 2 and 3) can start an `arena` of agents, but an Execution Sub-agent may only start one judge or Verification Handler at a time. Keep `architect` without `arena`, drop it, or plan the fix yourself?
# 2. Driving a long hunt with `/loop` (step 2): can a sub-agent use it at all, and should it, given the fix attempts in the Run Settings?
# 3. The **why** skill (step 2) reads regression history. Keep it as is?
# 4. This playbook is also the fix loop for a failed verdict (`handle-task.md` step 4.5). Should a fix from a verdict skip step 1 (reproduce), since the judge already named the cause with file and line?

## When To Use
The Actionable Item corrects behavior that is wrong: something the Sub-plan says is broken, or a failure that a judge's verdict marked `problem`.

## Steps

**You own this task. Plan, review, verify.** Do the investigation and the fix yourself; you start no helpers. You never read the Checks, so work from the item or the judge's verdict.

Be scientific. Every shipped line traces to runtime evidence. Belt-and-suspenders that "might help" is a hypothesis, not a fix. It does not ship. When evidence refutes a hypothesis, revert what it motivated. The smallest change the evidence justifies ships, nothing more.

1. Reproduce it yourself on the matching surface by running the app or a throwaway script in your scratch folder, even when a debug or instrumentation protocol says to ask the user to reproduce. If you cannot reach the target at all, report `needs-human` with the specific reason, and only after driving it as far as it goes. If it won't reproduce directly, synthesize the trigger, tighten conditions, or instrument until it fires.
2. Binary-search the cause. Form the candidate hypotheses, then rule them out until one survives. Seed them with a trace of the affected subsystem and the **why** skill for regression history. Each pass, take the split that cuts the most remaining problem space, get runtime evidence, eliminate. When program state is unclear, add instrumentation or logging and read it as the code runs. Don't guess. Drive a long or stubborn hunt with `/loop` command. Confirm the surviving *mechanism* with runtime evidence before step 3's `architect`.
3. Plan the fix. If it crosses a function boundary, `architect` first. Make the fix yourself, inside the Task's file scope.
4. Verify on the same surface. The original repro now passes. "Inconclusive" or wrong-surface is not a pass. Flag it. This is not proof: the next judge's verdict is.
5. Remove the temporary logging and throwaway scripts, then commit the fix. Write no failing test: the Verification Layer already holds the Checks, and you never write tests (ADR 0005).

**Report**, in the notes for `road map evolution` (`handle-task.md` step 5.4): what was broken, root cause, fix, how you checked it. Paste failing-then-passing repro output verbatim.