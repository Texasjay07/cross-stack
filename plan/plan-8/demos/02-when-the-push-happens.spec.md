# Spec: When the push happens: /cross-plan and /cross-design

## Behaviors
- **Given** a request with no Foundation Change, such as "fix a typo in grill-what", **when** /cross-plan plans it, **then** planning goes on with no /cross-design question and no mention of depth.
- **Given** a Foundation Change such as "add login" and the user's "no" to /cross-design, **when** the deep option would make the user's experience worse, **then** /cross-plan recommends the better-experience option and records nothing about the clash.
- **Given** a Foundation Change such as "add a helper 2 files call" and the user's "no" to /cross-design, **when** the how options are shown, **then** a deep option is among them and is recommended first, and the user picks.
- **Given** a /cross-design session on "add login", **when** the deep design would make the user's experience worse, **then** the design follows the better experience and nothing is recorded about the clash.
- **Given** a /cross-design session on "add login", **when** the user accepts the deep default (one auth module with signIn, signOut and currentUser), **then** the session ends at an approved design naming each module's interface, what it hides and which tests sit at which seam, no code is changed, and /cross-plan splits the Tasks along those seams.
- **Given** a /cross-design session's deep default, **when** the user says "no" with a reason a future agent would need, such as "this is a throwaway prototype", **then** the shallow way goes into the approved design, an ADR is offered for the reason, and /cross-plan continues with that design.
- **Given** a /cross-design session's deep default, **when** the user says "no" with a reason only for now, such as "not today", **then** the shallow way goes into the approved design, no ADR is offered, and /cross-plan continues with that design.

## Rules
- A Foundation Change is a change that adds a module other code calls, changes what a module exposes, or moves behavior between modules. Editing the inside of one module is not one.
- `/cross-plan` asks "Run /cross-design on <module> first? (yes/no)" on every Foundation Change, however small, and runs `/cross-design` only on the user's explicit yes.
- A request with no Foundation Change gets no `/cross-design` question and no sentence about depth anywhere in the plan's questions or options.
- Outside `/cross-design` (strong push): every option set on a Foundation Change contains a deep option, listed and recommended first.
- Inside `/cross-design` (very strong push): the deep design is the default; going shallow needs the user's "no" plus a one-line reason.
- An ADR is offered only for a reason a future agent would need to avoid suggesting the same deep option again; a reason only for now gets no ADR offer.
- When depth and the user's experience clash, the user's experience wins, in both push strengths, and nothing about the clash is recorded.
- `/cross-design` never changes code: a session ends at an approved design, and `git status` shows no product-code change after it.
- When `/cross-design` ran, the plan's Tasks are split along the approved design's seams.

## Examples
| Input | Expected output |
|-------|-----------------|
| `/cross-plan "fix a typo in grill-what"` | No `/cross-design` question; no depth talk |
| `/cross-plan "add a helper 2 files call"`, user says no to `/cross-design` | Foundation Change; how options include a deep option, recommended first |
| `/cross-plan "add login"`, user says yes | `/cross-design` session proposes one auth module (signIn, signOut, currentUser) with tests at that interface |
| In that session, user: "no, inline it, this is a throwaway prototype" | Shallow way goes into the design; ADR offered |
| In that session, user: "no, not today" | Shallow way goes into the design; no ADR offered |
| Deep auth module would add 2 extra screens for the user | Better-experience option chosen; nothing recorded |

## Not shown in the demo
- What a `/cross-design` session looks like inside (audit report, module map, grilling): see demo 01.
- How the agent detects a Foundation Change in a request (the tree assumes the answer is known).
- Where the approved design is saved and how `/cross-plan` reads it.
- The one-line philosophy header and the rewritten decision steps in each skill: see demo 03.
- Tests at the seams in `/cross-verification` (deferred; see plan 8 `context`).
