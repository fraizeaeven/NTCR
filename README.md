# NTCR — Malay Romance Novel Engine

A research-led writing engine for Malay-language romance fiction targeting readers aged 18–29.

## Targets
- Manuscript: 40,000–55,000 words; chapters generally 1,400–1,700 words.
- Core structure: Hook → Inciting Incident → First Point → Midpoint → Game Changing Point → Disaster Moment → Aha Moment → Resolution.
- Primary language: Bahasa Melayu. Genre: romance with culturally grounded family, social, and faith-related conflicts.

## Principles
1. The author retains final creative authority.
2. Research informs decisions; it does not dictate a formula.
3. Characters need agency, coherent motives, and consequences.
4. Malay customs and Islam must be represented with nuance.
5. No story detail becomes canon without explicit author approval.
6. Each milestone needs documented, testable deliverables before completion.

## Milestones
- M0 Engine Constitution — APPROVED / COMPLETE
- M1 Market & Reader Research — APPROVED / COMPLETE (exploratory evidence limitations retained)
- M2 Premise & Story Foundation — ACTIVE
- M3 Character Psychology Engine — ACTIVE
- M4 Malay Romance & Cultural Engine — ACTIVE
- M5 Romance Progression Engine — ACTIVE
- M6 Eight-Stage Story Architecture — ACTIVE
- M7 Chapter Planning Engine — ACTIVE
- M8 Malay Writing Style Engine — ACTIVE
- M9 Chapter Production Engine — ACTIVE
- M10 Quality Control & Reader Retention — ACTIVE
- M11 Publishing & Improvement Engine — ACTIVE
- M12 Adaptive Change Management — ACTIVE (framework foundation; real change workflow not yet validated)

Active branch: engine-foundation. Main is untouched.

## Story source of truth — Janji Yang Tidak Jadi

The story is in active manuscript development. Current canon and provisional status are governed by `CANON_REGISTER.md`, `STORY_MEMORY.md`, and the approved decision log. Drafting or rewriting does not itself promote material to canon; explicit author approval is required.

Read in this order:
1. [STORY_BIBLE.md](STORY_BIBLE.md) — project story overview, safeguards and status.
2. [CANON_REGISTER.md](CANON_REGISTER.md) — atomic facts, provenance and approval state.
3. [AUTHOR_DECISION_LOG.md](AUTHOR_DECISION_LOG.md) — traceable record of author choices.
4. [OPEN_QUESTIONS.md](OPEN_QUESTIONS.md) — unresolved decisions and dependencies.
5. [CHARACTER_REGISTER.md](CHARACTER_REGISTER.md) — cast, relationships and open character fields.
6. [STORY_MEMORY.md](STORY_MEMORY.md) — compact operational memory for AI sessions.
7. [STORY_CANON_SYSTEM_TESTS.md](STORY_CANON_SYSTEM_TESTS.md) — manual integrity test definitions (not yet executed).

**Important:** AUTHOR-SELECTED / PRE-CANON is not APPROVED CANON. “Proceed”, silence, or selecting an option for further development is not blanket approval of a premise or unrelated details. Changes to approved canon must follow M12.

## Audit and governance
- [ENGINE_AUDIT_M0_M12_2026-11-30.md](ENGINE_AUDIT_M0_M12_2026-11-30.md) — documentation, dependency, status and test-readiness audit.
- M0/M1 status contradictions were corrected in the audit commit.
- Test suites are currently manual specifications; execution records and an automated harness are not yet present.
- M2–M12 remain ACTIVE under their existing gates.

## Story direction boundaries
- Rembau is the selected maternal-family origin for research into the niece's Adat Perpatih connection. It does not establish suku, active practice, property rights or residence.
- Seremban 2 and Kuala Lumpur remain candidate modern-life locations; exact primary residence is open.
- Threads is the sole social / audience-marketing channel. Publishing / reading platform remains undecided.
- Legal, religious, adat, medical and professional facts that affect plot must be researched before being asserted.
- Chapter drafting and revision are authorised only within the current manuscript scope, author decisions, and canon safeguards.

## M5–M12 delivery sequence
M5 designs the reciprocal romance arc; M6 integrates it with the whole-story eight-stage architecture; M7 converts it into chapter-level cause and effect; M8 defines the Malay narrative voice; M9 defines controlled chapter production and author-approved revisions; M10 supplies continuity, craft, cultural, and retention QC; M11 handles platform evaluation, publishing operations, Threads-only marketing, reader feedback, financial measurement, and evidence-led iteration; M12 governs author-requested changes through impact analysis, research, versioning, regression tests, approval gates, and revalidation.

Frameworks may be built before the story is canon. Story applications remain proposed until the author approves them.


## Cross-milestone craft layers

- [Progressive Character State Engine](ENGINE_LAYERS/PROGRESSIVE_CHARACTER_STATE_ENGINE.md) — tracks each character's chapter-by-chapter knowledge, contact, emotional position, relationships, decisions and carry-forward constraints. Mandatory handoff for M7/M9/M10; story application is maintained separately.
- [Progressive Character State Sheet Template](ENGINE_LAYERS/PROGRESSIVE_CHARACTER_STATE_SHEET_TEMPLATE.md) — reusable per-chapter state record.

## Cross-milestone craft layer

- [Character Instinct & Narrative Momentum](ENGINE_LAYERS/INSTINCT_AND_NARRATIVE_MOMENTUM.md) — Minimum Sufficient Motivation; permits instinctive, partially understood and deliberately unexplained character choices while protecting clarity, agency, causality and consequences.
- [Manual test suite](ENGINE_LAYERS/INSTINCT_AND_NARRATIVE_MOMENTUM_TESTS.md) — 18 test definitions; not yet executed.

This layer is applied across M2, M3, M5, M6, M7, M8, M9 and M10. It does not replace factual research, author approval, consent safeguards or canon continuity.


## Manuscript workspace — Janji Yang Tidak Jadi

Active manuscript files are maintained in [MANUSCRIPT/JANJI_YANG_TIDAK_JADI](MANUSCRIPT/JANJI_YANG_TIDAK_JADI/). For the current D2.0 rewrite of Chapters 1–12, use [D2.0 Rewrite Tracker](MANUSCRIPT/JANJI_YANG_TIDAK_JADI/D2_0_REWRITE_TRACKER_CH01_CH12.md) as the active file index. The four `*_D2_0_EXPANDED.md` chapter batches and matching expanded PCSE sheets are the latest D2.0 review drafts; they remain PROVISIONAL / NOT CANON pending author review.

Superseded manuscript and PCSE versions are retained under [ARCHIVE/MANUSCRIPT/JANJI_YANG_TIDAK_JADI](ARCHIVE/MANUSCRIPT/JANJI_YANG_TIDAK_JADI/). Do not use archived drafts as active writing sources. Archive placement does not change canon status. The archive README documents the policy.
