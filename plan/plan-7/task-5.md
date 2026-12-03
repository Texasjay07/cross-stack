# Sub-plan: Hands-on by default, merges on any message

**plan-id:** 7  ·  **task-id:** 7.5  ·  **Date:** 2026-12-02  ·  **Status:** approved

**depends-on:** 7.4

## Goal
`Task merge approval` defaults to hands-on, only the user merges (by rebase), and every user message makes the run read its waiting PRs' state from GitHub first, handling merged, open, closed and unreachable.

## Why
- **Why the user wants this:** Inherited from plan 7: PRs are too big to review; the user keeps having to tell the chat about merges and to delete stale branches; lumping the Verification Layer onto the first Task's PR makes no sense.
- **Why this result:** Inherited from plan 7.
- **Why this approach:** The check already exists at `SKILL.md:158` but only runs after the user reports back; moving it to every message is the smallest change, and a hook would fire in every chat.

## Out of scope
- Deleting branches (Task 7.6).
- Watching GitHub between messages (plan 7's out of scope).

## Permissions
- None beyond plan 7's `permissions`.

## Final State
Run Settings show `hands-on` by default; the main agent checks every waiting PR before each reply; playbooks say the user merges by rebase and never ask the run to merge.

### Final Verification
- Demo `plan/plan-7/task-5-demos/01-on-any-message.html` (+ `.spec.md`): reachable? → merged / open / closed. Playbook: `decision-tree`.
- Global demo `plan/plan-7/demos/04-run-from-your-side.slides.html`, slides 1–7.
- **NN · Only the user merges**, **NN · Never assume merged**, **NN · No watching**, **NN · Existing runs keep working** (plan 7).

## Current Delta
- Gap 5: `agents/cross-execute-chef/AGENT.md:38` defaults to `hands-off` and lets the user ask the run to merge; `handle-task.md:81` and `shipping.md:11` say merge commit.
- Gap 6: PR state is read only when the run is resumed (`SKILL.md:158`).

## How
- `AGENT.md`: change the default and the `hands-on` text.
- `SKILL.md`: a step for the main agent: before replying to any message while an entry waits on a PR, run `gh pr view <link> --json state,mergedAt` for each; then follow the 4 outcomes of the demo.
- `handle-task.md`, `shipping.md`: rebase wording; drop "asks the run to merge it".

### How out of scope
- A `UserPromptSubmit` hook.

## Context
- [git] The user rebase-merges on GitHub.

## Other Specs
- Plan 7's non-negotiables apply.
