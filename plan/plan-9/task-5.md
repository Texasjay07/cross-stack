# Sub-plan: PR wiring

**plan-id:** 9  ·  **task-id:** 9.5  ·  **Date:** 2026-12-02  ·  **Status:** approved

>Note: the `task id` has the form `<plan-id>.<n>`. The `status` options are the same as in `templates/plan.md`.

**depends-on:** 9.3

## Goal
Make every PR `/cross-execute` opens carry the Layer Snapshot, through a small edit to its PR step and plan 7's PR template.

## Why
- **Why the user wants this:** Today there is no way to get a general understanding of what is going on inside the Verification Layer without reading piles of files, and the user wants more faith that the layer is well built: pstack-style option weighing for its decisions, and tests at the seams, because the Verification Layer is the testing.
- **Why this result:** The PR is where the user looks; a reviewer sees the layer's health without opening anything.
- **Why this approach:** Plan 7 runs first and owns the PR template; plan 9 adds only the snapshot call and its slot.

## Out of scope
- Whether a PR is opened when Checks fail, and anything else about shipping: the Execution Agent's Run Settings and plan 7.
- The rest of the PR template.

## Permissions
- Task 9.5: always stop and ask the user before changing `skills/cross-execute/SKILL.md`.
- Verification may open one test PR on GitHub only after asking the user first (plan).
- Edit only the PR step of `skills/cross-execute/SKILL.md` and the snapshot slot of plan 7's PR template.

## Final State
Right before `/cross-execute` opens a PR, it runs `snapshot.py`, commits the PNG to `.cross/layer-snapshots/<task-id>.png` on the PR's branch, replaces `{{SNAPSHOT_URL}}` with that file's GitHub URL, and puts the Markdown in the template's slot.

### Final Verification
- `plan/plan-9/task-5-demos/01-pr-step.slides.html` + `.spec.md`: the PR step before and after, and the PR it produces (demo 03). *(slides)*
- **NN** · Every PR has the Layer Snapshot, and the image renders in the PR on GitHub (plan item 23). **Verify by:** a test PR on a scratch branch.
- The "Open the full view →" link is the `localhost` URL with the start command beside it.
- When the snapshot has no image (no Chrome), the PR still has the Markdown with its one-line note.

## Current Delta
- Plan Gap 7: `/cross-execute` asks for no snapshot.
- Plan 7's PR template does not exist yet; its path is known once plan 7 runs.

## How
- The GitHub URL is `https://github.com/<owner>/<repo>/blob/<branch>/.cross/layer-snapshots/<task-id>.png?raw=true`, with owner and repo read from the `origin` remote.
- The snapshot commit is part of the Task's PR, not a separate PR.

### How out of scope
- When verification runs before a PR (plan 7 / the Execution Agent).

## Context
- [check-back] After plan 7 runs: did it create a light weighing skill that `/weigh-options` should become or reuse, and does its verification walkthrough overlap the Layer View?
- [plan 7] The user wondered whether a PR could be opened even when not every Check passes; that belongs to plan 7 / the Execution Agent.
- [privacy] The repository is public.

## Other Specs
- File scope note: the PR template's exact path is filled into this Sub-plan and the road map once plan 7 has run.
