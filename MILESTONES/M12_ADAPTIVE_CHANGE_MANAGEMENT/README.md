# M12 — Adaptive Change Management Engine

Status: ACTIVE — reusable framework foundation. End-to-end story change has not yet been validated against a real approved change request.

## Purpose
Safely adapt the engine when the author changes plot, character, motivation, relationship, setting, world, system, environment, culture, or production requirements. Research first where needed, identify every affected dependency, propose a controlled change set, obtain explicit approval, implement in sequence, then run regression tests and revalidate downstream milestones.

## Core rule
A change request is not approval. "Proceed" authorises the current agreed workflow step; it does not silently approve a proposed canon change, rewrite a previously approved document, draft chapters, or publish content.

## Operating principles
1. Author is the final authority over canon and creative decisions.
2. Preserve the pre-change baseline; never overwrite the only approved version.
3. Separate fact, inference, proposal, author decision, and canon.
4. Research before design when the request depends on law, religion, adat, medicine, business, geography, platform policy, or other external facts.
5. Analyse upstream and downstream impact before editing.
6. Change only approved scope; no opportunistic cleanup or unrelated rewrites.
7. Re-run affected tests and relevant downstream validation.
8. If a change conflicts with an existing canon item, stop and ask for a decision; do not choose silently.
9. A partially approved request must implement only the approved subset.
10. Preserve author wording, revisions, and explicit constraints.

## Lifecycle
INTAKE → CLARIFY → CLASSIFY → RESEARCH → IMPACT ANALYSIS → CHANGE PROPOSAL → AUTHOR DECISION → IMPLEMENTATION → REGRESSION → DOWNSTREAM REVALIDATION → ACCEPT / REJECT / ROLLBACK → ARCHIVE.

## Change classes
- C0 TYPO / PRESENTATION: no semantic effect; preserve meaning.
- C1 LOCAL DETAIL: isolated non-canon detail; verify no continuity impact.
- C2 CHARACTER / RELATIONSHIP: motivation, agency, history, dynamic, or arc.
- C3 PLOT / STRUCTURE: event, cause, stakes, turning point, ending, chapter sequence.
- C4 WORLD / SETTING / CULTURE: location, custom, law, religious context, institutions, business environment.
- C5 PRODUCTION / STYLE: POV, tense, language rules, workflow, word target.
- C6 RIGHTS / PUBLISHING / BUSINESS: platform, contract, schedule, monetisation, marketing.
- C7 ENGINE / MILESTONE: change to workflow, schema, gate, or test itself.
A request may carry multiple classes. Choose the highest-impact class for gate strength, not merely the smallest edit surface.

## Required artifacts
- Change Request Record (CRR), preserving the author's wording.
- Evidence / Research Log when applicable.
- Dependency Impact Map.
- Change Proposal and explicit author approval record.
- Implementation Plan / file manifest.
- Regression Test Report.
- Updated Story Bible, Canon Register, Character Register, Open Questions, Author Decision Log and Story Memory, but only to the extent affected.
- Change closure and rollback record.

## Story source-of-truth integration

For Janji Yang Tidak Jadi, use the root-level records:
- `STORY_BIBLE.md` — story overview and safeguards.
- `CANON_REGISTER.md` — item-level authority and status.
- `CHARACTER_REGISTER.md` — character facts, knowledge and open fields.
- `OPEN_QUESTIONS.md` — unresolved decisions and dependencies.
- `AUTHOR_DECISION_LOG.md` — author choices, approvals and supersession history.
- `STORY_MEMORY.md` — compact operational memory.
- `STORY_CANON_SYSTEM_TESTS.md` — canon integrity checks.

### Update sequence after an author decision
1. Capture the exact request and classify its status. A choice made during exploration remains PRE-CANON unless explicitly approved as canon.
2. Identify affected canon IDs and decision IDs.
3. Research factual dependencies before recommending a change.
4. Map affected milestones and dependent documents.
5. Present the change proposal and consequences; wait for explicit approval when canon is affected.
6. Update only approved scope, preserving the previous decision and its provenance.
7. Update the Story Bible / Canon Register / Character Register / Open Questions / Decision Log / Story Memory as required.
8. Run applicable story-canon tests and milestone regression tests.
9. Revalidate downstream milestones in dependency order.
10. Close with changed files, tests, remaining open questions and rollback reference.

Never let an M2 working-direction file overwrite an approved canon item. If a source conflict appears, stop and resolve it through author decision rather than silently choosing the newest file.

## Dependency model
M0 authority and constraints → M1 market assumptions → M2 premise / foundation → M3 character psychology → M4 cultural / factual context → M5 romance → M6 architecture → M7 chapter plan → M8 style → M9 production → M10 QC → M11 publishing / learning. M12 governs the change process across all of them.

Dependencies are not strictly linear: a character change can affect M3, M5, M6, M7, M9, M10, M11; a location change can affect M4, M6, M7, M9, M10 and possibly M11. Use the impact map, not a blanket assumption that every milestone must be rewritten.

## Completion rule
M12 framework may be accepted after template and test review. M12 itself remains ACTIVE until at least one author-approved change request has completed the full lifecycle, with before/after evidence, regression results, and author acceptance. No chapter drafting is authorised by this milestone.


## Cross-milestone craft layer — protect instinct and momentum

`ENGINE_LAYERS/INSTINCT_AND_NARRATIVE_MOMENTUM.md` is an engine-wide craft capability. When a change request asks to 'make the reason stronger', 'explain why', or 'make the decision logical', M12 first determines whether the issue is a real continuity / causality / consent defect or merely an unanswered motive. Do not convert every such request into added backstory or explanatory dialogue. Map the affected milestone, propose the minimum sufficient change, preserve intentional ambiguity where the author wants it, and run relevant layer tests. Changes to this layer itself are C7 ENGINE / MILESTONE changes and require versioning and regression review.
