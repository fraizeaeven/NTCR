# NTCR Engine Index & Operating Map

**Purpose:** One navigation point for the reusable writing engine, its milestone dependencies, cross-cutting layers, story authority and production workflow.

## 1. Read order

1. `README.md` — project overview and quick navigation.
2. `ENGINE_CONSTITUTION.md` — highest-level rules and author authority.
3. `ENGINE_ARCHITECTURE.md` — how milestones, layers, story records and production artifacts fit together.
4. `MILESTONES/README.md` — milestone map, status and dependencies.
5. `ENGINE_LAYERS/README.md` — cross-cutting rules that apply across milestones.
6. Story source-of-truth records: `STORY_BIBLE.md`, `CANON_REGISTER.md`, `CHARACTER_REGISTER.md`, `AUTHOR_DECISION_LOG.md`, `OPEN_QUESTIONS.md`, `STORY_MEMORY.md`.
7. The relevant chapter's approved plan, PCSE state, production packet, draft and QC report.

## 2. Repository domains

| Path | Responsibility | Authority |
|---|---|---|
| `ENGINE_CONSTITUTION.md` | Global rules, source hierarchy, author control | Governing |
| `MILESTONES/M00–M12` | Reusable milestone frameworks and acceptance gates | Framework |
| `MILESTONES/M13` | Approved sentence-level evidence and traceability framework | Approved framework; operational validation tracked separately |
| `ENGINE_LAYERS/` | Cross-milestone craft / continuity rules | Layer-specific status |
| Root story registers | Story facts, decisions, unresolved items and memory | Story source of truth |
| `MANUSCRIPT/` | Active story plans, state sheets and manuscript drafts | Per-file status |
| `ARCHIVE/` | Superseded files retained for history | Never an active source |

## 3. Dependency flow

`M0 Governance → M1 Market → M2 Premise → M3 Character → M4 Cultural / factual research → M5 Romance → M6 Whole-story architecture → M7 Chapter / scene plan → M8 Voice / prose rules → M9 Draft production → M10 QC / regression → M11 Publishing & learning`.

M12 governs changes across the whole system. Cross-cutting layers (PCSE, CEMS, instinct / narrative momentum, author voice and M13 evidence traceability) are invoked wherever relevant; they are not additional linear story stages.

A dependency is a gate only for the chapter, scene or claim that actually relies on it. Rolling Research-and-Drafting may proceed on supported material while a dependent scene remains on hold.

## 4. Status vocabulary

- **APPROVED / COMPLETE:** accepted at the stated scope.
- **ACTIVE:** work remains open; not a claim of completion.
- **APPROVED FRAMEWORK / OPERATIONAL VALIDATION IN PROGRESS:** reusable rules are author-approved; live application checks remain.
- **BLOCKED:** a named dependency prevents the specified work.
- **PROVISIONAL / NOT CANON:** draft material awaiting author decision.
- **APPROVED CANON:** only when explicitly recorded in the Canon Register / decision log.

Framework completion never implies story approval. A draft existing in the repository never makes it canon.

## 5. Chapter production source hierarchy

For a specific chapter, use the latest applicable approved source in this order:

1. Latest explicit author instruction / decision, within its stated scope.
2. Approved Canon Register and Story Bible.
3. Approved character profile and chapter-by-chapter PCSE state.
4. Approved M6 architecture and M7 chapter / scene plan, if available.
5. Verified M4 research and open-question decisions.
6. Approved M8 style constitution and character voice profiles.
7. Current M9 production packet and previous approved chapter handoff.
8. Provisional drafts, clearly labelled as provisional; never use them to override higher authority.

If two authoritative sources conflict, stop the affected passage and report the conflict. Do not resolve it by choosing the newest timestamp.

## 6. Current writing operating mode

M9 supports both complete-foundation production and author-authorised Rolling Research-and-Drafting. For every chapter:
- Freeze the scope and source versions.
- Build a chapter production packet.
- Load the previous chapter's actual exit state.
- Trace each meaningful sentence to its source, inference or explicitly permitted creative function using the approved M13 evidence ledger.
- Ground instinctive behaviour in character psychology and scene pressure without forcing a full verbal explanation.
- Use CEMS to plan / audit scene-level emotional intensity and expression alongside PCSE state; do not collapse them into a single relationship score.
- Run continuity, knowledge, causality, style, factual and reader-experience checks.
- Produce the next handoff only from what the draft actually establishes.
- Keep the draft provisional until author approval.

See `MILESTONES/M09_CHAPTER_PRODUCTION_ENGINE/README.md`, `MILESTONES/M13_CHAPTER_EVIDENCE_TRACEABILITY/` and `ENGINE_LAYERS/CHARACTER_EMOTIONAL_METER_SYSTEM.md`.

## 7. Maintenance rule

Update this index whenever milestone names, dependencies, source hierarchy or repository domains change. Do not duplicate story facts here; link to the story registers.
