# Spec: /cross-design, part 2: from the proposal to the end

## Behaviors
- **Given** a picked audit candidate or a proposed map, **when** the deep design would make the user's experience worse, such as a confirm dialog on every share, **then** the design that keeps the better experience is proposed and nothing is recorded about the clash.
- **Given** /cross-plan called /cross-design after the user's yes, **when** the user accepts the deep default, **then** the approved Design is saved to plan/plan-{id}/design.md, linked from the plan's how, no code is changed, and /cross-plan continues.
- **Given** the user ran /cross-design on its own, **when** the user accepts the deep default and says yes to "Turn this into a plan with /cross-plan?", **then** the Design is saved to docs/design/{name}.md and /cross-plan starts with it as its how.
- **Given** the user ran /cross-design on its own, **when** the user accepts the deep default and says no to "Turn this into a plan with /cross-plan?", **then** the Design is saved to docs/design/{name}.md, the session ends and no code is changed.
- **Given** the deep default "Going with the deep design", **when** the user says "no" with no reason, **then** it asks for a one-line reason and keeps the deep default until one is given.
- **Given** the deep default, **when** the user says "no" with a lasting reason, such as "throwaway prototype, deleted next month", and says yes to the ADR offer, **then** an ADR records the reason and the shallow way is saved in the Design.
- **Given** the deep default, **when** the user says "no" with a lasting reason and says no to the ADR offer, **then** the shallow way is saved in the Design and nothing else is recorded.
- **Given** the deep default, **when** the user says "no" with a reason only for now, such as "not today", **then** the shallow way is saved in the Design and no ADR is offered.

## Rules
- Push strength is very strong: the deep design is stated as the default ("Going with …"), with at most one line on why it is deep.
- Going shallow needs the user's "no" plus a one-line reason. The same holds when the user overrules the deletion test.
- An ADR is offered only for a lasting reason (one a future agent would need so it does not suggest the same thing again), and written only on yes, in the `docs/adr/` format.
- When depth and the user's experience clash, the user's experience wins and nothing is recorded about the clash.
- A saved Design has these sections: module map, each module's interface, what it hides, tests at each seam, and options the user turned down with their reasons.
- Save location: `plan/plan-{id}/design.md`, linked from the plan's `how`, when `/cross-plan` called `/cross-design`; `docs/design/{name}.md` when the user ran it on its own.
- New terms named during the session are added to `GLOSSARY.md` as they are settled.
- Run on its own, the session ends by asking "Turn this into a plan with /cross-plan? (yes/no)".
- After any session, `git status` shows only a saved Design, `GLOSSARY.md` and an ADR the user said yes to as changed. No product code.

## Examples
| Input | Expected output |
|-------|-----------------|
| Deep `sharing` module would add a confirm dialog on every share | One-click sharing kept; nothing recorded |
| Called from `/cross-plan` for plan 9, user approves | `plan/plan-9/design.md` written, linked from plan 9's `how` |
| Run on its own for "payments", user approves, then "yes" | `docs/design/payments.md`; `/cross-plan` starts |
| User: "no" | "What's the one-line reason?"; nothing changes yet |
| User: "no, throwaway prototype, deleted next month" → ADR "yes" | `docs/adr/00NN-….md` written; shallow way in the Design |
| User: "no, not today" | Shallow way in the Design; no ADR offer |

## Not shown in the demo
- The grilling questions on a picked candidate (shape of the module, what sits behind the seam, which tests survive); see global demo 01.
- The exact wording of the "Going with …" line and of the ADR offer.
- The 🟡 deferred decision on whether `/cross-verification` puts Checks at the seams the Design names.
