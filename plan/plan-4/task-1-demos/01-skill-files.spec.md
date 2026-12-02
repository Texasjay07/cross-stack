# Spec: /cross-prototype files

## Behaviors
- **Given** `/cross-prototype` with no `Request:`, **when** step 1 runs, **then** it stops and says `Request:` is required.
- **Given** the PROPOSE report, **when** step 4 runs, **then** the message shows each option, REAL/DUMMY, size estimate, why N, any new dependency, and yes / no / change.
- **Given** a BUILD or REVISE report, **when** step 6 runs, **then** every option with a page is opened, and each run command, an output excerpt and the REAL/DUMMY parts are shown.
- **Given** an approval and a save answer other than "don't save", **when** step 7 runs, **then** the scratch option folders are copied to `<target>/prototypes/<nn>-<slug>/` and the README's Verdict is filled in.
- **Given** nothing is kept, **when** step 9 runs, **then** `$TMPDIR/cross-prototype/<slug>/` is deleted.

## Rules
- `SKILL.md` has Non-Negotiables at the top, then steps 1–9 as on slide 2, each with GOALS and STEPS, the same shape as `skills/cross-research/SKILL.md`.
- `SKILL.md` names and announces 📖 the five principles in plan `how` Q20.
- `AGENT.md` has the frontmatter and the five-item brief from slide 3. It reports an incomplete brief instead of guessing.
- The README template has exactly the sections on slide 5, in that order.
- Each plan non-negotiable N1–N9 and N12–N16 is stated in at least one of the five files:

| N | File(s) |
|---|---|
| N1, N2, N4, N14 | SKILL.md |
| N3, N15 | SKILL.md, AGENT.md |
| N5, N7 | AGENT.md, both playbooks |
| N6 | SKILL.md |
| N8, N9 | AGENT.md (N8 also SKILL.md) |
| N12 | SKILL.md (ask-first), AGENT.md (install only in scratch) |
| N13 | SKILL.md, README template |
| N16 | shape-visual.md |

## Examples
| Input | Expected output |
|-------|-----------------|
| `/cross-prototype` with an empty `Request:` | "Request: is required" and nothing else runs |
| An algorithm question ("which diff algorithm for plan versions?") | The builder uses `shape-logic.md`: terminal output on one shared sample input |

## Not shown in the demo
- The exact wording of each file. The slides show structure and rules only.
