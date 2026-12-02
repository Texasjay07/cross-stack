
# Plan: Write the research playbooks

**id:** 5  ·  **Date:** 2026-12-02  ·  **Status:** draft

>Note: all plans within a project must have a unique numeric `id`.

>Note: the `date` of the plan is the date that the plan was created by the user unless otherwise specified.

>Note: the status options are as follows:
* `writing in progress`: the plan is not completed being written, you are currently in the process of writing the plan or creating the demos and verification specifications.
* `draft`: the plan is done being written, but has not been approved to be acted upon yet.
* `approved`: the plan has been approved and may be acted upon.
* `in progress`: one or more agents (or a person) are currently working to fulfill the plan. 
* `paused`: the plan was previously `in progress`, however, progress has been put on hold for the time being. The plan has had some work towards it, but is not complete and is not currently being worked on.
* `done`: the plan has been fully executed and approved by the user as being completed, meaning that all of the requirements have successfully been met.
* `discarded`: the plan is no longer wanted. All progress towards the plan, user or agent wise should be halted and not resumed.

## Goal
Write the research method into 9 of `/cross-research`'s 10 empty playbooks (`skills/cross-research/playbooks/`): `scope-broad.md`, `scope-narrow.md`, and `conjure-<type>.md` for `principles`, `best-practices`, `standards`, `examples`, `options`, `explanation` and `answer`. Following them, `cross-research-chef` returns findings that are sourced, dated, confidence-labelled and checked, in a fixed shape per Output Type, and handles missing or conflicting sources openly.

>Note: the `goal` field should contain a one sentence to one paragraph description of what the goal of this plan is. The focus is on defining what is going to be accomplished, but side notes can be added for any specifications that are really central to how it is supposed to be accomplished.

## Why
- **Why the user wants this:** not given (asked twice in step 1.1; skipped)
- **Why this result:** not given
- **Why this approach:** not given (asked in step 3.1; the user accepted the recommendations without a reason)

>Note: the `why` field records the reasons the user gave for wanting the change (filled in at step 1.1), for wanting this specific result (steps 1.3 and 1.4), and for wanting it done this way (step 3). Use these reasons to guide decisions and verification during execution. Only record reasons the user actually gave.

## Out of scope
- `skills/cross-research/playbooks/conjure-prototypes.md`: plan 4 removes the `prototypes` Output Type, so this plan leaves that file alone.

>Note: the out of scope section contains things that are out of scope of this plan. This can include files that may not be edited or read, work that is not part of any `Task`, and decisions that are not part of the plan.

## Permissions
- The plan-1 guard `test_guard_the_ten_playbooks_stay_byte_for_byte_unchanged` (`test/plan_1/test_plan_level.py`) may be altered only to let the 9 playbooks of this plan change. It must keep guarding `conjure-prototypes.md` and the folder's file list, and its docstring says "Altered for plan 5". No other plan-1, plan-2 or plan-3 Check may be loosened.

>Note: the `permissions` field is optional. It covers only how the code may be edited: which files may be changed, what kinds of change are allowed, installing dependencies, destructive edits and similar. Record a permission here only if the user explicitly forbids something (for example a file that must not be changed) or explicitly allows something an Execution Sub-agent would normally have to ask for. Each entry is a plain sentence in the user's words, and every entry is a hard rule for every agent in the run. Anything not listed here is an undecided choice, handled by the Execution Agent's `Undecided choices` Run Setting. How work is shipped (commits, branches, pushing, PRs) and how a run handles problems never go here: they belong to the Execution Agent.



## Final State
The 9 playbooks (`scope-broad.md`, `scope-narrow.md`, `conjure-principles.md`, `conjure-best-practices.md`, `conjure-standards.md`, `conjure-examples.md`, `conjure-options.md`, `conjure-explanation.md`, `conjure-answer.md`) hold a research method. Running `/cross-research` with any combination of scopes and those 7 Output Types returns a report like the approved demos: every finding is sourced, dated, kind-labelled, confidence-labelled and checked against an opened link; each section has its agreed shape; each part has a TL;DR and the right ending for its scope; and missing facts, missing sources and conflicting sources are reported openly. `conjure-prototypes.md` is unchanged.

> Note: the `final state` field should contain a description of one sentence to one paragraph of what the final state after the request and plan is completed should be.

### Final Verification
- **Demo** `plan/plan-5/demos/01-sample-reports.html` (+ `01-sample-reports.spec.md`): the chef's final report for the 4 example requests, covering a narrow report with a conflict, a broad report with a field map and a stale flag, an options table with a recommendation, and the edge cases. Made with `interactive-prototype`.
- **Demo** `plan/plan-5/demos/02-research-flow.html` (+ `02-research-flow.spec.md`): a decision tree of the 8 outcomes for one researched point (from-brief, missing facts, no reliable source, conflict, recommendation with ≥ 2 sources or single-source context, stale, normal). Made with `decision-tree`.
- **Files:** the 9 playbooks above are non-empty and each is reachable from the brief the skill builds (its name matches `scope-<scope>.md` or `conjure-<type>.md`). `conjure-prototypes.md` is byte-identical to before the plan.
- **Run all 5 example requests** (plan `context` `[examples]`) through `/cross-research` with the Output Types listed there, and capture each final report verbatim as Evidence. A judge checks every report against the rules below. Done when all 5 pass with zero failures.
- **Sources per finding:** every finding has ≥ 1 linked source. Every claim a recommendation or "what this means" line rests on has ≥ 2 independent sources, where 2 pages from the same author, organisation or docs site count as 1.
- **Source kind and order:** each source is labelled primary, practitioner or forum. Within a finding, sources are listed primary first, then practitioner, then forum.
- **Freshness:** every source shows its date. A source more than 3 years old on a fast-moving topic is flagged stale, and its finding's confidence is lowered.
- **Confidence:** every finding has a label (high, medium or low) and a one-line reason.
- **Verified links:** the judge opens every cited link, and each one exists and says what the finding claims.
- **Never:** no hallucinated or unsupported citation; no unsourced finding presented as fact; no recommendation that does not name the finding ids it rests on; no conflict between sources left unshown; no text pasted in `Context:` sent word for word in a web query (the judge compares the run's web queries with the brief's `Context:`).
- **Single-source points** are never used as the basis of a recommendation; they appear only as context.
- **Narrow parts** end with "what this means for your decision" and cite 3–6 distinct sources. **Broad parts** end with a map of the field (camps, key sources, open debates) and cite 8–15 distinct sources (fewer only alongside `No reliable source found`).
- **No reliable source:** the report says "no reliable source found" and labels any reasoning as unsourced and low confidence.
- **Conflicting sources:** both sides are shown with their sources, and the stronger side is named with a reason.
- **Missing repo facts:** for a question about this project's own code that the brief has no facts for, the report says so and names exactly what is missing (example 4 must show this). Facts that were pasted into the brief are cited as `from brief`.
- **Section shapes:** each Output Type section follows its shape in `01-sample-reports.spec.md` → Rules. Item minimums apply only in broad parts, and narrow sections need ≥ 1 item. A closest-fit type is headed `### <type> (closest fit)`.
- **TL;DR and length:** each part opens with a 2–3 sentence TL;DR. Each Output Type section is ≤ 400 words for narrow and ≤ 900 for broad, with tables excluded (counted by the judge).
- **Non-negotiables (step 3.2, `what`):**
  - Every cited link exists and says what its Finding claims. **Verify by:** the judge opens 100% of links in the 5 reports; 0 failures.
  - Every claim a recommendation or decision line rests on has ≥ 2 independent sources (a different author or organisation; 2 pages from one site count as 1). **Verify by:** the judge checks each recommendation's named ids.
  - All 5 example reports pass the judge with 0 failures. **Verify by:** the judge's verdict on the saved Evidence.
  - The notices use exact strings: `No reliable source found`, `⚖ Sources disagree`, `⚠ The brief lacked the facts needed`. **Verify by:** exact string match (example 4 must contain the third).
  - The Finding format is exactly as in `01-sample-reports.spec.md` → Rules: ids `F1…Fn` through the whole part, `high`/`medium`/`low`, `primary`/`practitioner`/`forum`, dates `YYYY-MM` or `YYYY`, and `⚠ stale` for sources more than 36 months before the run date. **Verify by:** a pattern check on each saved report.
  - Distinct sources per part: narrow 3–6, broad 8–15, with fewer allowed only alongside `No reliable source found`. **Verify by:** the judge counts distinct sources per part.
  - The TL;DR is 2–3 sentences. **Verify by:** the judge counts sentences.

> Note: the `final verification` sub field of the `final state` field should contain a list of paths to demos of the final global state, explicit rules that defined the intended final state and any other form of specification defining what the final state after the request is met should look like. These are basically all the parameters that are needed to create a verification later once the execution agent passes over this plan.



## Current Delta
- **The 9 playbooks are empty (0 bytes):** `skills/cross-research/playbooks/scope-{broad,narrow}.md` and `conjure-{principles,best-practices,standards,examples,options,explanation,answer}.md`. `cross-research-chef` reads them (`agents/cross-research-chef/AGENT.md`: "Read the skill file and the playbooks it lists"), so today it has no method to follow. Every rule in `final verification` is missing.
- **The plan-1 guard blocks the change:** `test/plan_1/test_plan_level.py:36-49` (`test_guard_the_ten_playbooks_stay_byte_for_byte_unchanged`) asserts all 10 playbooks keep their baseline hashes and are 0 bytes. It fails the moment a playbook is written. It must be altered so that the 9 may change and `conjure-prototypes.md` still may not (plan 4 owns that file). This is a Verification Layer change.
- **The report format is only partly described today:** `skills/cross-research/SKILL.md` → Output and `agents/cross-research-chef/AGENT.md` say "one section per Output Type per part, in run order, each finding with its sources", then Assumptions. They don't mention the per-part TL;DR, the narrow and broad part endings, confidence labels, source kinds and dates, or the no-source, conflict and missing-facts notices. These are additions, not contradictions. Whether those two files change, or the playbooks alone carry the format, is decided in `how`.
- **No research is checked today:** nothing in `test/` runs `/cross-research` on a real request or checks a report. The 4-example run and the judge's report checks are new.
- **Plan 4 overlap:** plan 4 removes the `prototypes` Output Type from `skills/cross-research/SKILL.md` (step 3 list and run order). It does not touch the 9 playbooks, but both plans may edit `SKILL.md` if `how` decides to change it.

> Note: the `current delta` field contains a list of evidence and descriptions and links to how and where the code base in its current state needs to change to match the intended outcome of the plan defined by the `final state`, `final verification` and `goal`.



## How 
- **Where the rules live (ADR 0009):** `scope-narrow.md` and `scope-broad.md` each hold the shared rules: source bar, source kinds and order, dates and stale flag, confidence labels, opened links, the no-source, conflict and missing-facts notices (incl. `from brief` citations), the TL;DR, the part ending and the word caps. Wherever they share a rule, the two files word it identically. The 7 `conjure-*.md` hold only their type's search method and section shape. **Verify by:** each shared rule appears in both scope files and in no conjure file.
- **File layout:** each of the 9 playbooks has exactly these sections in order: `## When To Use`, `## Steps` (numbered), `## Output Shape`, `## Checks`. Each conjure playbook's `Output Shape` matches its row in `plan/plan-5/demos/01-sample-reports.spec.md` → Rules. **Verify by:** heading scan; text comparison with the spec rule.
- **Who researches:** the Research Agent starts one researcher sub-agent per Output Type per part (in parallel where parts allow), then one fresh **Link Checker** sub-agent. The Link Checker gets only the claims and their links, opens every link, and keeps, downgrades or drops each Finding. Sub-agents are `general-purpose` on the Research Agent's own model. Each gets only the part's question, its Output Type, its scope and the relevant playbook text, never the brief's raw `Context:`.
- **Tools:** researchers use `WebSearch` (standard mode first, extended only when results are thin, niche or recent) and `WebFetch` to open pages. They never use the `deep-research` skill.
- **Where each type looks first:** principles → foundational papers, books, official design docs, then practitioner essays · best-practices → named projects' docs and engineering blogs, conference talks, then forums only to confirm something is common · standards → standards bodies (IETF, W3C, ISO, ECMA) and official vendor specs, then dominant tools' docs as de facto standards · examples → public repos (source code), case studies, postmortems, then blog write-ups · options → each option's official docs, then practitioner comparisons · explanation → specs, source code, official docs, then expert explainers · answer → the primary source that settles it fastest, plus one confirming source.
- **Defaults:** "no reliable source found" only after ≥ 3 differently worded searches plus 1 extended-mode search. The Research Agent counts words per section and trims to the caps before returning. "Fast-moving topic" means software, AI/ML, web or security.
- **Files changed:** only the 9 playbooks, plus the Verification Layer. `skills/cross-research/SKILL.md`, `agents/cross-research-chef/AGENT.md` and `conjure-prototypes.md` are not changed.
- **Verification approach:** static Checks (the 9 files are non-empty and have the 4 sections; `conjure-prototypes.md` is unchanged). The plan-1 guard `test/plan_1/test_plan_level.py:36-49` is altered to protect only `conjure-prototypes.md`. An Evidence run sends the 5 example requests through `/cross-research` and saves each report verbatim. A fresh `cross-judge-chef` grades each saved report against `final verification`, opens every link and counts words.
- **Non-negotiables (step 3.2, `how`):**
  - No text from `Context:` appears in any web query as ≥ 8 consecutive words. **Verify by:** the judge compares the Evidence run's web queries with each brief's `Context:`.
  - `skills/cross-research/playbooks/conjure-prototypes.md`, `skills/cross-research/SKILL.md` and `agents/cross-research-chef/AGENT.md` are byte-identical to before the plan. **Verify by:** a hash Check.
  - The Research Agent and its sub-agents write no project file except the saved result. **Verify by:** `git status` before and after each Evidence run shows no change outside the save path.
  - No new tool, MCP server or package is installed. **Verify by:** no new dependency file or settings entry in the diff.

> Note: the `how` field contains a list of the specific requirements, directions and methods the user wants for closing the `current delta`. Items copied from the request before step 3 are marked `(from initial request)`. Each `how` non-negotiable is listed with its **Verify by**.



## Context
- [readers] The playbooks are read by `cross-research-chef` and its research sub-agents; human callers and calling skills (`/grill-how`, `/grill-what`, `/cross-plan`…) receive the findings unchanged.
- [style] Written in the same plain style as the other playbooks, so the user can read and edit them.
- [dependency] Plan 4 (in progress) removes the `prototypes` Output Type from `/cross-research` (its decision C a1).
- [examples] Test requests: (1) "Would I need a hook to make sure steps get copied into the to-do list?" → narrow; standards, examples. (2) "Get into the weeds on how people write LLM evals" → broad; principles, best-practices, standards. (3) "What are my choices for serving a local HTML preview with live reload?" → narrow; options. (4) "Explain why the plan view uses polling instead of websockets" → narrow; explanation. (5) "Which Python version should this repo's test helpers target? Just tell me." → narrow; answer.

> Note: the `context` field holds one-line, tagged facts the user gave that fit no other field but could affect decisions. Write one tagged line per entry, in the form `- [tag] text`. The tag is the part of the plan the fact could affect, such as `[scope]`, `[demos]` or `[how]`. Entries come from the extraction table shown after every user message with more than one point. It is not a scratch pad: never put notes, open questions or the agent's own ideas here.



## Road Map

| id | Title | Sub-plan | File scope | depends-on | Parallel |
|----|-------|----------|------------|------------|----------|
| 5.1 | Write the scope playbooks | `plan/plan-5/task-1.md` | `skills/cross-research/playbooks/scope-narrow.md`<br>`skills/cross-research/playbooks/scope-broad.md` |  | yes |
| 5.2 | Write the conjure playbooks | `plan/plan-5/task-2.md` | `skills/cross-research/playbooks/conjure-principles.md`<br>`skills/cross-research/playbooks/conjure-best-practices.md`<br>`skills/cross-research/playbooks/conjure-standards.md`<br>`skills/cross-research/playbooks/conjure-examples.md`<br>`skills/cross-research/playbooks/conjure-options.md`<br>`skills/cross-research/playbooks/conjure-explanation.md`<br>`skills/cross-research/playbooks/conjure-answer.md` |  | yes |

> Note: the `road map` field has one row per `Task`. `File scope` lists the exact files the `Task` may create, change or delete, each relative to the project root, and is the only place a `Task`'s file scope is recorded. `Parallel` is `yes` when the `Task` may run at the same time as every `Task` it does not wait for.

### Road map evolution
