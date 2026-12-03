# Sub-plan: PR titles and the body template

**plan-id:** 7  ·  **task-id:** 7.3  ·  **Date:** 2026-12-02  ·  **Status:** approved

**depends-on:** 

## Goal
Every PR a run opens is titled `<id>  <title>` and its body is filled from one template with pstack's headings, show-me visuals, Tradeoffs, Fixes, the ❌ banner and the Layer Snapshot slot.

## Why
- **Why the user wants this:** Inherited from plan 7: the user loves how pstack corrects problems and makes clean, minimal decisions; PRs are too big to review; the user keeps having to tell the chat about merges and stale branches.
- **Why this result:** Inherited from plan 7.
- **Why this approach:** Inherited from plan 7 (ADR 0015 for branches). Only `/cross-execute` opens PRs, and the repo keeps templates in a skill's `templates/` folder.

## Out of scope
- When PRs are opened, and which (Tasks 7.4, 7.5, 7.7).
- Filling the Fixes and Tradeoffs sections with real data (Tasks 7.7, 7.8).
- The Layer Snapshot (plan 9).

## Permissions
- None beyond plan 7's `permissions`.

## Final State
`skills/cross-execute/templates/pr-body.md` holds the body; `playbooks/opening-a-pr.md` builds titles and fills it; no other PR body format remains.

### Final Verification
- Demo `plan/plan-7/task-3-demos/01-pr-template.slides.html` (+ `.spec.md`): the template, the titles, the three shapes of a Task PR, the `.V` body. Playbook: `slides`.
- Global demo `plan/plan-7/demos/01-pr-page.html` (+ spec): how the PRs look on GitHub.
- **NN · Exact titles** (plan 7).
- `opening-a-pr.md` no longer says `type(scope): subject`.

## Current Delta
- Gaps 1 and 2: `opening-a-pr.md:10` sets `type(scope): subject` and lists the six headings inline; there is no template file, no show-me visual, no Fixes section, no ❌ banner and no Layer Snapshot slot.

## How
- `templates/pr-body.md` is Markdown with named placeholders for each part; `opening-a-pr.md` says how each is filled and when a section is dropped.
- The Verification section ends with `<!-- LAYER SNAPSHOT (plan 9) -->`.
- Show-me visuals follow humanlayer's show-me: the smallest text view that makes the point (diff tree, call tree, file tree, Mermaid).

### How out of scope
- Images of any kind.
- A `.github/` template or a separate PR skill.

## Context
- [show-me] https://github.com/humanlayer/skills/tree/main/plugins/show-me and `plugins/visual-pr` are the reference for text visuals.

## Other Specs
- Plan 7's non-negotiables apply.
