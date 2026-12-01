# M10 — Quality Control & Reader Retention Engine

Status: ACTIVE — reusable QC framework foundation. No chapter prose has been created or assessed for Janji Yang Tidak Jadi.

## Purpose
M10 evaluates a submitted chapter or manuscript against approved story intent, canon, continuity, character logic, cultural/factual boundaries, language, and reader experience. It detects risks and gives actionable evidence. It does not take creative authority away from the author.

M10 is not a single quality score, a taste-enforcement engine, or a promise of commercial success. A chapter can be technically consistent yet emotionally weak; it can also use deliberate stylistic irregularity successfully. Human judgement remains essential.

## Relationship to other milestones
- M2: premise, story promise, external goal, stakes, canon.
- M3: character psychology, agency, motivation, knowledge, arcs.
- M4: Islamic principles, Negeri Sembilan law, adat, family/social norms, specialist flags.
- M5: romance progression, consent, boundaries, earned trust, accountability.
- M6: eight-stage architecture and causal spine.
- M7: chapter and scene plan, POV, entry/exit state, word budget.
- M8: approved Malay style, POV, tense, register, voice.
- M9: production packet, draft scope, version and author approval.
- M10: inspect the output, record evidence, classify defects, propose fixes, and run regression checks.
- M12: govern changes that affect upstream decisions or multiple milestones.

M10 must not repair an upstream story decision silently. Route it to the correct milestone.

## QC layers
1. **Input integrity** — correct draft/version, approved packet, scope, source files, and status.
2. **Canon & architecture** — no contradiction with approved facts, M6 story architecture, or M7 chapter purpose.
3. **Continuity** — timeline, ages, locations, travel, objects, money, documents, injuries, relationships, knowledge, promises, and prior consequences.
4. **Character & agency** — motives, choices, boundaries, accountability, emotional transitions, and credible consequences.
5. **Romance** — reciprocal progression, attraction/trust evidence, consent, conflict, repair, and earned movement.
6. **Scene craft & pacing** — goals, obstacles, stakes, turns, causal links, exposition, repetition, and scene function.
7. **POV & style** — approved focalisation, tense, register, voice distinction, natural Bahasa Melayu, rhythm, clarity, and stylistic intent.
8. **Cultural / religious / legal accuracy** — classify each claim; distinguish Islamic principle, current state law/procedure, adat, family expectation, community norm, and personal choice. Escalate specialist questions.
9. **Reader experience & retention** — opening orientation, reader questions, emotional investment, progression, payoff, suspense, chapter ending, and desire to continue.
10. **Production / publication readiness** — spelling, punctuation, formatting, unresolved placeholders, version status, and handoff.

## Progressive character-state continuity gate

Use `ENGINE_LAYERS/PROGRESSIVE_CHARACTER_STATE_ENGINE.md` as a required continuity source. Audit character knowledge provenance, heard/seen/met/interacted distinctions, off-page events, relationship-state changes, child understanding and next-chapter carry-forward. Every state change needs evidence and a chapter/scene source. A mismatch between the prior exit state and current entry state is at least a MAJOR finding; an unearned meeting, disclosure or child relationship assumption may be a BLOCKER where it breaks the scene's premise. Re-run downstream chapters after revising an earlier event.

## Finding severity
- **BLOCKER** — cannot safely approve: canon contradiction, missing required input, serious factual/legal/religious uncertainty used as settled fact, broken causal premise, or serious agency/consent/welfare issue.
- **MAJOR** — materially weakens comprehension, character logic, romance, continuity, or chapter function; author decision / revision required.
- **MODERATE** — local weakness that affects clarity, rhythm, plausibility, or reader momentum.
- **MINOR** — copyedit, formatting, or optional polish.
- **STYLE CHOICE** — intentional artistic choice, not a defect by default.
- **QUESTION** — insufficient evidence to judge; ask author or research.
- **STRENGTH** — effective element worth preserving.

Every finding must include evidence location, why it matters, affected milestone, suggested options, and whether it is required or optional. Never label taste as objective error.

## QC workflow
1. Confirm exact chapter version and M9 production packet.
2. Read once for reader experience before line-level analysis; note confusion, curiosity, emotional response, and momentum without rewriting.
3. Run structural/canon checks against M2/M6/M7.
4. Run continuity and character/romance checks against M3/M5 and continuity ledgers.
5. Run POV/style/language checks against M8.
6. Run M4 cultural/factual classification and evidence check.
7. Run reader-retention review using the retention rubric; do not force cliffhangers.
8. Consolidate duplicate findings; separate blocker from preference.
9. Produce a QC report with evidence, severity, options, and confidence.
10. Author chooses what to change. Revisions return to M9; upstream changes route to M12 / relevant milestone.
11. Re-run targeted checks and regression checks after edits.
12. Record disposition and update handoff.

## Reader-retention principles
- Retention means a reader has a reason to continue, not that every paragraph must be high-intensity.
- Give readers orientation, a meaningful question, emotional or practical stakes, and progress toward answers.
- Use a mixture of payoff and forward motion: resolve some questions while opening others.
- A chapter ending may be a cliffhanger, revelation, decision, emotional aftershock, reversal, promise, quiet unresolved tension, or satisfying closure with a new question.
- Cliffhangers are an option, not a quota. Experimental research found cliffhanger endings increased desire for a future instalment in two experiments, without a significant difference in enjoyment or suspense versus resolution endings. It does not establish that every chapter needs one.
- Track serial momentum across several chapters, not only at individual chapter ends.
- Do not manufacture danger, misunderstandings, secrets, humiliation, or romantic coercion merely to increase page turns.
- Reader polls, beta comments, platform metrics, and small samples are evidence to interpret, not votes that overwrite canon.

## Output contract
Each QC run produces:
- QC header: work ID, chapter ID, version, date, scope, input references.
- Overall status: PASS / PASS WITH NOTES / REVISION REQUIRED / BLOCKED / NOT ENOUGH EVIDENCE.
- Executive diagnosis: strongest elements and top risks.
- Findings table: ID, severity, location, evidence, impact, milestone, recommendation, confidence.
- Retention report: opening, chapter question, momentum, payoff, ending, multi-chapter thread.
- Cultural / factual report: claim, category, source/status, uncertainty, escalation.
- Regression checklist: what must be rechecked after revision.
- Author decision log: accept / reject / defer / ask / research.
- Handoff to M9 and continuity ledger.

## Approval rules
- Automated or model-generated QC is advisory and fallible.
- A PASS means no known blocker was found within the stated scope; it does not prove the chapter is flawless.
- Only the author can approve a chapter version.
- A style choice is preserved unless it causes a demonstrable conflict with approved constraints or a material reader-comprehension problem.
- M10 cannot change canon, character identity, relationship status, legal outcomes, or story events.

## Cross-milestone QC — productive ambiguity versus defect

Apply `ENGINE_LAYERS/INSTINCT_AND_NARRATIVE_MOMENTUM.md` and its manual test suite. During the first reader-experience pass, distinguish what the reader cannot follow, what the reader understands but is curious about, what the character does not yet understand about themselves, and what the author has deliberately deferred.

Do not issue a finding merely because a motive is not explicitly explained. A question about deeper motivation may be a STRENGTH or STYLE CHOICE. Escalate only when the action is unintelligible, unsupported to the point of implausibility, contradicts established knowledge / canon, damages required causality, or hides a consent, welfare, ethical or factual problem. Prefer the smallest effective correction; do not prescribe an exposition dump.
