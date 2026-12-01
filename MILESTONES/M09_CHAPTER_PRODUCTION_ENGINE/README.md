# M9 — Chapter Production Engine

Status: ACTIVE — reusable production workflow foundation. Rolling Research-and-Drafting Mode (RRD) added by CRR-2026-11-30-001. Janji Yang Tidak Jadi D0.1 prose exists and is awaiting author review.

## Purpose
Turn an author-approved M7 chapter plan and M8 style profile into a controlled, repeatable chapter-production workflow. M9 defines how a chapter is prepared, drafted when explicitly authorised, checked, reviewed, revised, and approved.

M9 is a workflow, not an autonomous licence to write. The author remains the decision-maker at every canon-sensitive point.

## Production modes

### Mode A — Complete-foundation production (default)
Use the approved M2–M8 inputs below. This remains the preferred route for chapters whose story function depends on settled architecture, research or relationship progression.

### Mode B — Rolling Research-and-Drafting (RRD)
Use only when the author explicitly authorises a bounded chapter or scene scope before all upstream milestones are complete. Write what is sufficiently known, then research and validate as the story reaches each unresolved dependency.

**Minimum viable chapter packet for RRD:**
- Explicit author instruction identifying the chapter(s) or scene(s) to draft.
- Current canon / pre-canon facts and prohibited assumptions.
- Available chapter purpose and causal handoff (may be proposed, not falsely labelled approved).
- POV and character knowledge at the scene's entry.
- Approved style guide and language policy.
- Immediate goal, pressure, choice or scene turn, and intended exit state.
- Unresolved research / author decisions listed explicitly.
- Consent, agency, child-welfare, and continuity checks relevant to the scene.

**Complete-foundation inputs:** approved M2 premise and stakes; M3 character profiles; M4 research ledger; M5 relationship progression; M6 architecture; M7 blueprint and scene cards; M8 style constitution and POV / voice rules; current continuity state.

A missing complete-foundation input does not automatically block the whole chapter in RRD. Mark the dependent scene or claim as BLOCKED / RESEARCH REQUIRED / NEEDS AUTHOR DECISION. Draft independent material only when doing so will not prejudge that dependency. Use neutral placeholders where practical. Never invent missing facts to keep prose moving.

## Mandatory progressive-state preflight and handoff

Before drafting or revising any chapter, load the latest `PROGRESSIVE_CHARACTER_STATE` sheet. Verify every character's entry knowledge, contact history, location, commitments, boundaries and relationship state. The chapter packet must state planned state changes and prohibited assumptions. After drafting, update actual exit states from what is present in the draft—not from intended beats—and generate the next chapter's handoff. A draft that assumes an unrecorded meeting, disclosure, promise or emotional upgrade is QC HOLD until corrected. Apply `ENGINE_LAYERS/PROGRESSIVE_CHARACTER_STATE_ENGINE.md` and its template.

## Production lifecycle
1. **Preflight** — verify chapter brief, available canon, character knowledge, prior chapter state, POV, word budget, and unresolved questions.
2. **Mode selection** — choose complete-foundation production or RRD. RRD requires a bounded explicit author instruction.
3. **Production brief** — record chapter function, known beats, provisional beats, prohibited assumptions, research holds, and acceptance criteria.
4. **Draft authorisation** — require an explicit user instruction for the target chapter(s) or scene(s). "Proceed" through milestone setup alone is not drafting authorisation.
5. **Draft** — produce only the authorised scope. Preserve the available chapter function, scene causality, POV, and style; label provisional material.
5. **Self-check** — compare draft against brief, scene cards, M8 rules, continuity, and word budget. Report issues honestly.
6. **Author review** — present the draft and a concise change / risk summary. Do not treat silence or an assistant score as approval.
7. **Revision** — implement only requested or explicitly accepted changes. If feedback changes canon or architecture, route through the relevant milestone and M12 change process.
8. **Chapter QC** — run M10-compatible checks available at this stage; unresolved specialist matters remain flagged.
9. **Approval and lock** — mark AUTHOR-APPROVED only after explicit author approval. Record version, date, and accepted decisions.
10. **Handoff** — update continuity, knowledge, relationship, timeline, thread, and next-chapter handoff ledgers.

## Production states
- NOT READY — missing or unapproved dependencies.
- READY FOR AUTHORISATION — chapter packet is complete; no prose permission yet.
- AUTHORISED — user explicitly requested drafting within a defined scope.
- DRAFT — first prose version, not canon by default.
- IN REVIEW — author feedback pending.
- REVISION — changes being made under approved scope.
- QC HOLD — unresolved factual, continuity, style, or safety issue.
- AUTHOR-APPROVED — explicit author approval recorded.
- SUPERSEDED — replaced by a newer approved version; retained for traceability.

## Version and change control
- Use stable chapter IDs (e.g., CH-001) and version labels (D0.1, D0.2, R1.0, A1.0).
- Never overwrite the only copy of an approved chapter.
- Every revision records what changed, why, who requested/approved it, affected dependencies, and regression checks.
- A change to a chapter's plot function, event, motive, relationship state, legal/cultural implication, or timeline is not a mere prose edit.
- Keep rejected alternatives and superseded drafts clearly labelled; never merge them into canon silently.
- Do not mark a chapter AUTHOR-APPROVED because it passes automated checks.

## Drafting rules
- In complete-foundation mode, draft from the approved chapter packet. In RRD mode, draft from the minimum viable packet and label proposed / provisional beats; never present an unapproved outline as canon.
- Respect M7's entry/exit state, scene order, POV, timeline, and chapter ending function.
- Respect M8's language, register, character voices, and POV boundary.
- Do not add new canon, new characters, new backstory, new legal outcomes, or new story threads without author approval.
- Do not solve an unresolved issue by silently changing it in prose; flag it.
- Preserve character agency, consent, accountability, child welfare, and the established romance progression.
- Avoid padding to meet a word count. If the natural chapter falls outside its guide range, explain why and request direction only if the variance affects the plan.
- No mandatory formula for number of scenes, dialogue ratio, cliffhanger, or paragraph length.

## Revision ladder
Use separate passes, in order, and return to an earlier pass if a later pass exposes a higher-level defect:
1. Story / canon / chapter-function pass.
2. Character motivation, agency, and relationship-state pass.
3. Scene causality, stakes, and pacing pass.
4. POV, voice, dialogue, and emotional logic pass.
5. Line-level clarity, rhythm, and repetition pass.
6. Language consistency / copyedit pass.
7. Proofread / formatting pass.

Do not polish sentences before structural decisions are stable. This order is an efficiency rule, not a claim that every chapter requires the same number of passes.

## Chapter packet
Before prose production, assemble the complete packet in Mode A or the minimum viable packet in Mode B. Record the mode and authorisation scope. For either mode:
- Approved chapter blueprint and scene cards.
- Chapter purpose, reader question, entry/exit state, and ending function.
- POV / tense / timeline / location.
- Character knowledge and emotional / relationship states at entry.
- Required setups, payoffs, and thread movements.
- Relevant M4 research notes and exact factual boundaries.
- M8 style and voice rules.
- Word budget and intentional flexibility.
- Forbidden assumptions / unresolved questions.
- Acceptance criteria and author-approved scope.

## Exit gate
M9 framework may be accepted as a reusable process while story production remains chapter-scoped. A chapter may enter AUTHORISED only after the author explicitly requests its prose and the relevant packet is ready. In RRD, unresolved dependencies may remain open only when they do not materially determine the drafted scene; otherwise that scene is held. Drafts remain D0.x / IN REVIEW until explicit author approval. M9 completion does not authorise all chapters or bypass M10 QC.

## Cross-milestone layer — draft forward, explain selectively

Apply `ENGINE_LAYERS/INSTINCT_AND_NARRATIVE_MOMENTUM.md` during character, scene and pacing passes. Draft instinctive decisions as actions first when that best serves the scene. Do not automatically patch a surprising choice with backstory, internal monologue or explanatory dialogue. During revision, add only the minimum cue needed to make the action followable or repair a genuine continuity, agency, consent or factual defect. A question intentionally left open is not an unfinished draft by default.


## Author Voice D2.0 integration

All chapter prose production and revision passes for *Janji Yang Tidak Jadi* must apply [Author Voice D2.0](../../ENGINE_LAYERS/AUTHOR_VOICE_D2_0.md) (DEC-034). For an authorised rewrite, preserve the beat sheet, approved canon, character knowledge and PCSE state; score the rewrite with the D2.0 rubric; and keep the new text provisional until explicit chapter-level approval. Do not overwrite approved source text before replacement approval.
