# NTCR — Malay Romance Novel Engine

A research-led, author-controlled system for developing, writing, checking and publishing Malay-language romance fiction.

## Quick start
1. Read [Engine Index](ENGINE_INDEX.md).
2. Read [Engine Architecture](ENGINE_ARCHITECTURE.md).
3. Follow [Engine Constitution](ENGINE_CONSTITUTION.md).
4. Check [Milestone Map](MILESTONES/README.md) and [Cross-Cutting Layers](ENGINE_LAYERS/README.md).
5. For story facts, use the root-level Story Bible, Canon Register, Character Register, Author Decision Log, Open Questions and Story Memory.
6. For the next chapter, use its approved M7 plan, latest PCSE state, M9 production packet and approved M13 evidence ledger.

## Project targets
- Manuscript target: 40,000–55,000 words.
- Typical chapter guide: 1,400–1,700 words; not a padding quota.
- Required macro structure: Hook → Inciting Incident → First Point → Midpoint → Game Changing Point → Disaster Moment → Aha Moment → Resolution.
- Primary language: Bahasa Melayu Malaysia, with project-specific voice and register.
- Author retains final creative authority. Drafting never silently changes canon.

## Milestone status
- M0 Engine Constitution — APPROVED / COMPLETE.
- M1 Market & Reader Research — COMPLETE; exploratory evidence limitations remain.
- M2–M12 — ACTIVE under their existing milestone gates; story-specific approval is separate.
- M13 Chapter Evidence Traceability — APPROVED FRAMEWORK; operational validation continues during live chapter audits.

See [MILESTONES/README.md](MILESTONES/README.md) for purpose, dependencies and current status.

## Repository structure
| Path | Use |
|---|---|
| `ENGINE_CONSTITUTION.md` | Governing rules |
| `ENGINE_INDEX.md`, `ENGINE_ARCHITECTURE.md` | Navigation and system architecture |
| `MILESTONES/M00–M13` | Milestone frameworks, templates, tests and acceptance gates |
| `ENGINE_LAYERS/` | Cross-milestone craft and continuity rules |
| Root story registers | Story facts, decisions, character knowledge and unresolved questions |
| `MANUSCRIPT/` | Active story plans, state sheets and current drafts |
| `ARCHIVE/` | Superseded manuscript versions retained for reference |

## Current novel workspace — Janji Yang Tidak Jadi
Active files are under [MANUSCRIPT/JANJI_YANG_TIDAK_JADI](MANUSCRIPT/JANJI_YANG_TIDAK_JADI/). The [D2.0 Rewrite Tracker](MANUSCRIPT/JANJI_YANG_TIDAK_JADI/D2_0_REWRITE_TRACKER_CH01_CH12.md) identifies the four expanded D2.0 chapter batches and their matching PCSE sheets. Those expanded rewrites remain PROVISIONAL / NOT CANON pending author review. Other chapter files retain their individual status; never infer approval from filename or folder.

Superseded drafts are under [ARCHIVE/MANUSCRIPT/JANJI_YANG_TIDAK_JADI](ARCHIVE/MANUSCRIPT/JANJI_YANG_TIDAK_JADI/). Archive files are not active writing sources and do not override canon.

## Chapter-by-chapter production
The intended operating loop is:
`SOURCE FREEZE → CHAPTER PACKET → PCSE PREFLIGHT → SCENE DRAFT → EVIDENCE LEDGER → M10 QC → AUTHOR REVIEW → APPROVAL → STATE / CANON UPDATE → NEXT HANDOFF`.

Use M9 complete-foundation mode when upstream material is approved. Use Rolling Research-and-Drafting only within the author's bounded instruction; hold only the scene or claim that depends on missing evidence. Apply M13's approved sentence-level traceability protocol to drafting and review. M13 does not itself approve prose or canon.

## Story authority
The Story Bible, Canon Register, Character Register, Author Decision Log, Open Questions and Story Memory are story-specific. If they conflict, apply the M0 source hierarchy, identify the conflict and ask rather than silently selecting a convenient version. A manuscript draft is not itself proof of canon.

## Audit note
The M13 T01–T22 suite was manually run on 1 December 2026 and recorded 22/22 PASS. This validates the defined behaviours in controlled scenarios; it is not automated proof or a sentence-level audit of the manuscript.
