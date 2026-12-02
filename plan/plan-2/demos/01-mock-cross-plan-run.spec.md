# Spec: Mock run of the improved `/cross-plan` (section 1)

## Behaviors
- **Given** cross-plan starts any step, **when** that step lists principles, **then** the agent reads each principle's `SKILL.md` and prints one `📖 Applying principle-<name>` line per principle before doing the step's work.
- **Given** the user sends a message with more than one point, **when** cross-plan processes it, **then** it shows a table with one row per point and the plan field each point went to, and asks about every point that fits no field.
- **Given** a point fits no existing field, **when** the table is shown, **then** the point is written to the plan's `context` section as a one-line, tagged entry (`- [tag] text`).
- **Given** grill-what asks a question whose options can be drawn, **when** it shows the options, **then** each option has a sketch (ASCII in chat, or an HTML page it opens).
- **Given** the user answers a question with "ok", "fine", "good enough" or similar, **when** grill-what receives it, **then** it stops following up on that question only, keeps the answer as given, marks it 🟡 in the read-back and the plan, and continues with the other questions.
- **Given** the user says "explain", "elaborate", "options", "get in the weeds", "I don't understand", or asks a direct question, **when** cross-plan or grill-what replies, **then** the reply includes a visual whenever one can be made, plus text, and offers research in the same reply, asking before running it.
- **Given** step 1.2 begins, **when** demos are first discussed, **then** cross-plan shows a menu of at least 3 demo ideas with a playbook each, says which it will start with, and asks which others the user wants.
- **Given** the user approves a demo in step 1.3, **when** the revision loop continues, **then** cross-plan offers at least 2 new demo ideas and asks "another, or enough?".
- **Given** the user says "enough" (or an explicit equivalent) about demos, **when** cross-plan hears it, **then** the demo loop ends and step 1.4 starts. No other answer ends the loop.
- **Given** grill-what wants to finish, **when** it reads back the decisions, **then** it shows the coverage check (users, success, failure, edge cases, examples) and finishes only when every area is covered and the user confirms the read-back, or the user explicitly says stop.

## Rules
- Every step in cross-plan's `SKILL.md` names the principles it applies, and a principle-to-step list exists at the bottom of the skill, in the same style as cross-execute's.
- The six principles `get-specific`, `get-sharp`, `get-measurable`, `clarify-first`, `prefer-visual-explanation` and `demonstrate-understanding` exist as `skills/principle-<name>/SKILL.md` and are not empty.
- The plan template has a `context` section with a note explaining the tag format.
- Research is never run without the user saying yes first. Until `/cross-research` exists, research is a web-research sub-agent.
- No step checklist, to-do list requirement or hook that proves steps ran is added.

## Examples
| Input | Expected output |
|-------|-----------------|
| Request: "add dark mode… settings page is a mess… export button" | Table with 3 rows; cleanup point goes to `context` and is asked about |
| User answers Q3 with "whatever, it should just look right" | One follow-up making "right" concrete; if the next answer is "good enough", Q3 is marked 🟡 and the interview continues |
| User: "give me options" | Reply includes a visual if drawable and asks "Run the research? (yes/no)" |
| Step 1.2 starts | Menu of ≥3 demo ideas, each with its playbook |
| User approves demo ① | ≥2 new ideas and "Want another demo, or is that enough?" |
| User: "that's enough" | Loop ends, step 1.4 starts |
| User: "yeah ok" to a single demo | Loop does **not** end |

## Not shown in the demo
- The actual text of the six principles (approved separately, demo ⑤ territory).
- Sections 2–6 of cross-plan: the principles also apply there, but this demo stops at the end of section 1.
- The exact ASCII form of a sketch in chat; the demo uses HTML boxes to stand in for it.
- grill-what's full round structure (design tree, frontier); only the new behaviors are shown.
