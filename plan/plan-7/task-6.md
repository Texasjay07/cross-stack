# Sub-plan: Branch cleanup

**plan-id:** 7  ·  **task-id:** 7.6  ·  **Date:** 2026-12-02  ·  **Status:** approved

**depends-on:** 7.5

## Goal
A new `cleanup.md` playbook deletes the branches a run made once GitHub says their PR is merged (or closed, at the end of a run) and their tip matches GitHub, prunes dead refs, and never touches anything else.

## Why
- **Why the user wants this:** Inherited from plan 7: PRs are too big to review; the user keeps having to tell the chat about merges and to delete stale branches; lumping the Verification Layer onto the first Task's PR makes no sense.
- **Why this result:** Inherited from plan 7.
- **Why this approach:** ADR 0015: rebase merges make git's own test say "not merged", so GitHub decides, and the tip check stops unpushed work being lost.

## Out of scope
- Branches not named `cross/plan-…`.
- Changing the base branch.

## Permissions
- None beyond plan 7's `permissions`.

## Final State
`playbooks/cleanup.md` exists, adapted from pstack's `worktree-cleanup`; `SKILL.md` calls it when a merge is noticed, at the end of a run and at the start of a run; `merge.md` and `handle-verification.md` point to it instead of `git branch -d`.

### Final Verification
- Demo `plan/plan-7/task-6-demos/01-cleanup-rule.html` (+ `.spec.md`): one path per kind of branch. Playbook: `decision-tree`.
- Global demo `plan/plan-7/demos/07-branch-cleanup.slides.html`.
- **NN · No lost branches**, **NN · Hands off the base branch** (plan 7).
- After a sample run, `git branch -a` and GitHub list only the base branch, the user's own branches and branches with an open PR.

## Current Delta
- Gap 7: `merge.md:26` uses `git branch -d`, which refuses after a rebase merge; nothing deletes on GitHub, the Plan Branch, closed-PR branches or dead refs. Today `cross/plan-3` is on GitHub though PR #17 merged; `origin/cross/plan-5` is a dead ref.

## How
- For each `cross/plan-…` branch: read its PR with `gh pr list --head <branch> --state all --json state,headRefOid`; compare `headRefOid` with the local tip; remove its worktree, then `git branch -D` and `git push origin --delete`; finish with `git fetch --prune`.
- The report lists deleted and kept-on-purpose branches.

### How out of scope
- `git branch --merged` as the test for merged.

## Context
- [pstack] Source playbook: `~/.claude/plugins/cache/cursor-plugins/pstack/0.15.36/skills/poteto-mode/playbooks/worktree-cleanup.md`.

## Other Specs
- Plan 7's non-negotiables apply.
