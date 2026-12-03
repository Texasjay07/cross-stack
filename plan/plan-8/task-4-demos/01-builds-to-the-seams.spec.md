# Spec: Task 8.4, cross-execute builds to the seams

## Behaviors
- **Given** an entry being built, **when** the change stays inside one module and adds or changes no interface, **then** the smallest change that works is made, with no depth talk.
- **Given** an entry being built, **when** the change adds a module, changes an interface or moves behavior between modules and the plan or its Design already decided it, **then** it is built to the interfaces the plan fixes, without reaching into another module's internals.
- **Given** a Foundation Change the plan did not decide, **when** the run meets it (in the queue in 3.1 or inside a Task in 3.2) and the user picks the deep option, **then** the entry stops as needs-human, is built the deep way after the answer, and the choice is recorded in road map evolution.
- **Given** a Foundation Change the plan did not decide, **when** the run meets it and the user picks the shallow option with a one-line reason, **then** the entry stops as needs-human, is built the shallow way after the answer, and the choice and reason are recorded in road map evolution.
- **Given** a run reaching wrap-up, **when** a report names a seam that leaked (an interface that drifted from the plan, or a module only one caller uses), **then** the final report lists each leaked seam.
- **Given** a run reaching wrap-up, **when** no report names a leaked seam, **then** the final report says “no seam leaks”.

## Rules
- `skills/cross-execute/SKILL.md` opens with the plan's one-line header, as a quote right under the title: `> Designs for deep modules: small interfaces hiding a lot, tested at their seams (principle-deep-modules).`
- Only these parts of `skills/cross-execute/SKILL.md` change: the header line, step 3.1 (an entry outside any Task that would add a module, change an interface or move behavior between modules is not queued; the run stops with `needs-human`), step 3.2 (a rule: smallest change inside a module, deep at the seams, per ADR 0013; a report naming an unplanned Foundation Change makes the entry `needs-human`; reports' seam notes are kept for wrap-up), and step 4 (the report lists every leaked seam, or says "no seam leaks").
- Steps 0, 1 and 2 and "Handle An Unlabeled Entry" are byte-identical. No step heading or step number changes.
- At most one line of "why deep" in any text the changed steps make an agent say.
- When a deep option would make the user's experience worse, the change follows the better experience (the plan's NN · Experience over depth).
- A "leaked seam" is an interface that drifted from the plan, or a module only one caller uses. It never includes "a Check that tests internals": the Execution Agent never reads Checks (ADR 0003, ADR 0005).
- The text avoids the words "checklist", "to-do" and "hook" (plan 2's machinery guards).

## Examples
| Input | Expected output |
|-------|-----------------|
| Task 9.2 changes how the login page calls `auth.signIn` inside the page module | smallest change; no `needs-human`; no depth talk |
| Task 9.1 builds `auth` with `signIn/signOut/currentUser`, as the plan's Design fixes | built to those interfaces |
| A sub-agent on Task 9.2 finds it needs a new `sessionStore` module that the plan does not name | entry `needs-human`; the record asks the user deep or shallow; the answer goes to `road map evolution` |
| Step 3.1 finds a plan `how` item "move email sending out of `orders` into a new `mailer`" that no Task covers | not queued as an unlabeled entry; `needs-human` |
| Wrap-up after a run where one report says "widened `auth.signIn` to take a `remember` flag not in the plan" | final report lists that seam |
| Wrap-up after a run with no seam notes | final report says "no seam leaks" |

## Not shown in the demo
- The exact wording of the changed lines (written during execution).
- How an Execution Sub-agent notices and reports a seam change. Its instructions live in `skills/cross-execute/playbooks/handle-task.md`, outside this Task's file scope (see the Sub-plan's Context).
- Plan 7's edits to the same file, which land first.
