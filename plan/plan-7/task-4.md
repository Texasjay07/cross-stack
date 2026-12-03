# Sub-plan: The Verification Layer PR

**plan-id:** 7  ·  **task-id:** 7.4  ·  **Date:** 2026-12-02  ·  **Status:** approved

**depends-on:** 7.3

## Goal
The Verification Layer is built on its own branch from a freshly fetched base and shipped as the `<plan>.V` PR, in hands-on and hands-off runs, and no Task starts until the user merges it.

## Why
- **Why the user wants this:** Inherited from plan 7: PRs are too big to review; the user keeps having to tell the chat about merges and to delete stale branches; lumping the Verification Layer onto the first Task's PR makes no sense.
- **Why this result:** Inherited from plan 7.
- **Why this approach:** Hands-off is chosen for Tasks, not for the Checks that judge them.

## Out of scope
- Noticing the merge (Task 7.5) and deleting `cross/plan-<id>-v` (Task 7.6).
- What `/cross-verification` builds (unchanged).

## Permissions
- None beyond plan 7's `permissions`.

## Final State
`/cross-execute` step 2 fetches, starts and pushes the Plan Branch from the up-to-date base, has the Verification Handler commit on `cross/plan-<id>-v`, opens the `.V` PR with the 7.3 template, and waits for the merge before the Baseline and the first entry.

### Final Verification
- Demo `plan/plan-7/task-4-demos/01-verification-layer-pr.slides.html` (+ `.spec.md`): today vs after, the steps, hands-on vs hands-off, done. Playbook: `slides`.
- Global demo `plan/plan-7/demos/04-run-from-your-side.slides.html`, slides 2–3.
- **NN · Checks before work**, **NN · Task PRs hold only Task work**, **NN · Hands off the base branch** (plan 7).
- In a sample run whose local base is behind GitHub, the Plan Branch starts at GitHub's base commit.

## Current Delta
- Gap 3: `SKILL.md:66-67` commits the layer on the Plan Branch; no `.V` PR; Tasks don't wait.
- Gap 6 (part): `playbooks/new-branch.md:16` starts the Plan Branch from the local branch with no fetch, and pushes it only in hands-on runs (`:18`).

## How
- Step 2 of `SKILL.md` gets the new order; `new-branch.md` gets a "For The Verification Layer Branch" part next to its Plan Branch part; `handle-verification.md` takes the Baseline after the `.V` merge.
- The Plan Branch is always pushed.

### How out of scope
- Opening a PR for the layer's later changes mid-run (Actionable Items still go to a Verification Handler as today).

## Context
- [plan 6] Plan 6 Task 6.5 adds a plan-dependency check to `SKILL.md` step 1; keep it intact.

## Other Specs
- Plan 7's non-negotiables apply.
