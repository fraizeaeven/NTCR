# M13 — Chapter Evidence Traceability

**Status:** PROPOSED — not yet author-approved as a permanent engine milestone.  
**Purpose:** Make chapter drafting auditable at sentence level so the writer can show exactly what information supports each meaningful line, including instinctive character actions.

## Problem M13 solves

The existing engine already separates canon, character profiles, progressive character state, chapter plans, research, style and Minimum Sufficient Motivation. The remaining risk is that the writing assistant may remember the general story but silently fill a gap while composing a sentence.

M13 adds a sentence-level evidence ledger. It does not turn fiction into academic prose, add citations to the reader-facing chapter, or remove creative freedom.

## Outputs
1. Chapter Evidence Ledger (one sidecar per chapter/version).
2. Sentence-anchor map.
3. Confidence and unsupported-assumption report.
4. Character-instinct trace for meaningful instinctive actions.
5. Blocked / open item list.
6. Post-revision re-audit record.

## Mandatory rule proposed

Every meaningful sentence in the chapter must map to at least one evidence/function class and source reference. Purely connective or stylistic sentences may use CREATIVE, provided they do not smuggle in new facts, history, knowledge, motives, promises, skills or relationship states.

## Confidence target

C95 is required for claims about approved canon, established timeline, character knowledge, contact, commitments, finances, legal/religious/cultural facts and established character history. Narrow inferences may be C90 and must be labelled. C70/C0 material is held, researched, neutralised or sent to the author. These are operational confidence grades, not statistically calibrated probabilities.

## Character instinct

For each significant instinctive action, record the established trait / belief / coping pattern, immediate trigger, perception, pressure or need, impulse, chosen action and consequence. The chain need not be explained fully in the prose. This protects the user's preference for show-don't-tell and Minimum Sufficient Motivation while preventing arbitrary behaviour.

## Relationship to existing milestones

- M3 supplies specific traits, beliefs, wounds, coping patterns, contradictions, boundaries and demonstrated behaviours.
- M4 supplies external facts that need research.
- M7 supplies chapter purpose, scene causality, intended state change and ending function.
- M8 supplies voice and prose execution.
- M9 creates the draft and its evidence ledger.
- M10 audits the draft against evidence, state, continuity, style and reader experience.
- M12 governs changes to this process.

## Gate

M13 does not approve a chapter. It returns one of: TRACEABLE, TRACEABLE WITH LOW-RISK INFERENCE, HOLD FOR RESEARCH, HOLD FOR AUTHOR DECISION, or FAIL — SOURCE CONFLICT. Author review remains mandatory.

See `EVIDENCE_LEDGER_SCHEMA.md`, `CHAPTER_EVIDENCE_LEDGER_TEMPLATE.md` and `M13_TEST_SUITE.md`.
