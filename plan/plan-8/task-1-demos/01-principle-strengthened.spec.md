# Spec: principle-deep-modules, strengthened

## Behaviors
- **Given** a `how` decision that is a Foundation Change in any cross skill except `/cross-design`, **when** an agent that read the principle drafts options, **then** one option is deep, it is listed first, and it is recommended, with at most one line on why deep.
- **Given** a `/cross-design` session, **when** the agent proposes a design, **then** the deep design is stated as the default, and shallow is chosen only after the user's "no" plus a one-line reason.
- **Given** a "no" with a lasting reason, **when** the agent records it, **then** an ADR is offered; for a temporary reason ("not today"), nothing is recorded.
- **Given** a deep option that makes the user's experience worse, **when** the agent recommends, **then** it recommends the better experience and records nothing about the clash.
- **Given** a change inside one module that changes no interface, **when** the agent decides how, **then** it is not a Foundation Change, the smallest change that works wins, and no depth is mentioned.
- **Given** an Execution Sub-agent meets a Foundation Change its plan did not decide, **when** it reads the principle, **then** it stops and asks the user.
- **Given** `cross-plan` step 2 (Identify The Delta), **when** the agent writes the delta, **then** the principle does not apply.

## Rules
- Terms match `GLOSSARY.md` exactly: Module, Interface, Deep Module, Shallow Module, Seam, Adapter, Leverage, Locality, Foundation Change.
- The phrases "the deletion test", "the interface is the test surface" and "one adapter = hypothetical seam, two = real" appear.
- No path or file of this repo is named; skills, playbooks and principles count as modules in a skill repo.
- The failure list appears: no `/cross-design` offer or depth talk on a non-Foundation change; no single-caller module made to look deep; depth never beats the user's experience; at most one line of why deep.
- One line points to "What every cross skill carries" in `docs/architecture.md`.
- Same frontmatter shape as the other principles (`name`, `description`, `disable-model-invocation: true`); at most 6 short paragraphs.
- Plan 6's lines that still hold are unchanged; only lines that conflict with the stronger push change.
- Exactly one principle defines Deep Module; no `codebase-design` skill exists; `skills/third-party/matt_pocock/` is byte-identical.

## Examples
| Input | Expected output |
|-------|-----------------|
| "Add login" in `/cross-plan` 3.1 | Options start with an `auth` module (signIn/signOut/currentUser), recommended |
| "Add login" in `/cross-design` | "Going with: auth module"; shallow only on "no" + reason |
| "Fix a typo in grill-what" | Not a Foundation Change; no depth mentioned |
| "No, throwaway prototype" | ADR offered |
| "No, not today" | Nothing recorded |
| Deep `sharing` adds a confirm dialog per share | One-click sharing kept; nothing recorded |
| Sub-agent finds Task 9.2 needs a new `session` interface the plan never mentioned | Stops and asks the user |

## Not shown in the demo
- The exact wording of the principle (written during execution; the slides show illustrative lines).
- The final paragraph order.
- The `docs/architecture.md` section the pointer leads to (Task 8.6).
