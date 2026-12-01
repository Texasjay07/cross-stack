### Feature

# TODO (G, adapting the pstack method, undecided):
# 1. `architect` (steps 2 and 4) can start an `arena` of agents for a large or contested design, but an Execution Sub-agent may only start one judge or Verification Handler at a time. Keep `architect` without `arena`, drop it, or design yourself?
# 2. The throughput checkpoint (step 3) is about fanning work out to workers, but the sub-agent starts no helpers. Keep it, reword it for one agent, or drop it?
# 3. "Commit liberally" (step 4) and "small, ordered commits" (step 6) clash with `handle-task.md` step 4.4, one commit per Actionable Item. Which wins?
# 4. "Port shared-primitive improvements to all consumers" (step 4) can need files outside the entry's file list, which the hook now refuses. Drop it, or turn it into "report it"?

## When To Use
The Actionable Item adds behavior that does not exist yet.

## Steps

**You own the design. Plan, review, verify.** You build it yourself; you start no helpers.

1. Trace the affected subsystem.
2. `architect` for the shape.
3. Write the throughput checkpoint as four todo items. A dimension that genuinely does not apply (single file, no fan-out) keeps its item with `n/a: <reason>` rather than being dropped:
   - **Blocking first steps.** Gates run before fan-out.
   - **Independent workstreams.** Disjoint files, services, or layers parallelize. Shared writes serialize.
   - **Shared mutable state.** Default to splitting the target (the **separate-before-serializing-shared-state** principle skill). Serialize only for real invariants.
   - **Smallest safe decomposition.** If one worker is best, name why.
4. Write the code yourself, with a specific scope (file paths, named data shape and its organizing structure per **principle-model-the-domain**, a state machine over scattered booleans, a table/registry over branching, a typed model over repeated shape assumptions, chosen before you write logic, and success criteria).
When the implementation admits multiple valid shapes (error handling, abstraction layer), choose by the Run Settings' rule for undecided choices and note the choice in your report.
Surgical edits, re-ground against the source for upstream-derived files. Port shared-primitive improvements to all consumers and verify each. Commit liberally.
5. Verify on the matching surface by running the app or a throwaway script. This is not proof: the next judge's verdict is. "Inconclusive" or wrong-surface is not a pass. Flag it.
6. Keep small, ordered commits.
   Use the **sequence-verifiable-units** principle skill, building, verifying, and committing each small unit before the next.
7. If the design is contested, settle it by the Run Settings' rule for undecided choices and note it in your report.

**Report**, in the notes for `road map evolution` (`handle-task.md` step 5.4): what you built, what you chose and why, the throughput checkpoint, open decisions. Tables for design alternatives.