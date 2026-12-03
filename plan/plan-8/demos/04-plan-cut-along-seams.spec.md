# Spec: A feature plan cut along the seams

## Behaviors
- **Given** a `/cross-plan` run on "add login" for a web app with no auth module, **when** the plan would add a module other code calls, **then** cross-plan asks "Want to run `/cross-design` on it first? (yes/no)" before continuing, and runs it only on a yes.
- **Given** the user said yes and approved a design with an `auth` module whose interface is `signIn`, `signOut` and `currentUser`, **when** step 4.1 proposes Tasks, **then** one Task owns the `auth` module behind its interface, and every other Task is a caller that uses only that interface.
- **Given** that Task list, **when** step 4.2 marks dependencies, **then** each caller Task depends on the module Task, and caller Tasks that share no files are marked parallel with each other.
- **Given** a proposed Task whose file scope reaches into the module's internals (e.g. a page Task that edits `src/auth/`), **when** the breakdown is shown for approval, **then** that Task is flagged before the user approves.
- **Given** the user is shown the deep option inside `/cross-design`, **when** they say "no" with a one-line reason, **then** the plan is built the shallow way they asked for.
- **Given** that "no" reason would stop a future agent from suggesting the same module again (e.g. "throwaway prototype"), **when** it is given, **then** the user is offered an ADR recording it; a passing reason (e.g. "not today") is not offered as an ADR.
- **Given** a typo fix, **when** it goes through `/cross-plan`, **then** no `/cross-design` question and no depth talk appear.

## Rules
- Task boundaries follow module seams (interfaces) when a design was approved; the plan must follow the approved design.
- Only the module Task's file scope includes the module's internals.
- A "no" to the deep option always needs a one-line reason; the user's call wins.
- The deletion test decides depth: if deleting the module would spread its work to every caller, it is deep; if callers barely change, it is shallow. A module invented only to look deep counts as a failure.
- ⏸ Pending (Q6): whether each Task's Checks must sit at the interface rather than on internals is decided later.

## Examples
| Input | Expected output |
|-------|-----------------|
| "add login", user says yes to `/cross-design` | Tasks: 9.1 auth module behind `signIn/signOut/currentUser`; 9.2 login page uses `auth.signIn` only (depends 9.1); 9.3 protected routes use `currentUser` only (depends 9.1); 9.2 and 9.3 parallel |
| "add login", user says no to the deep option: "throwaway prototype" | one inline login Task; ADR offered |
| "add login", user says no: "not today" | one inline login Task; no ADR offered |
| "fix typo in README" | no `/cross-design` question, no depth talk |
| delete `auth` module | login page, logout button and every page take back hashing and session work → deep |
| delete `loginHelper` that only calls `api.login` | callers barely change → shallow |

## Not shown in the demo
- The app, its file paths and the Task ids (9.x) are imaginary.
- The `/cross-design` session itself (shown in demo 01); this deck shows only its approved output.
- The exact wording of the flag on a Task that reaches past the interface.
- Whether Checks are required at the seams (Q6, pending).
