# Progressive Character State Engine (PCSE-01)

**Type:** Cross-milestone operational layer  
**Applies to:** M3, M5, M6, M7, M9, M10 and M12  
**Status:** FRAMEWORK DRAFT — author review required before treating as an approved engine rule  
**Scope:** Reusable across all NTCR stories; story-specific sheets remain provisional unless their source chapters are approved.

## 1. Purpose

Prevent character and relationship continuity errors by tracking each character's exact state at the end of every chapter and the changes that occur inside the next chapter.

A character profile answers: **Who are they?**  
A progressive character state sheet answers: **Where are they now, what do they know, what have they experienced, what do they believe, and what can they reasonably do next?**

The engine must distinguish:
- knowing about a person;
- having seen or met that person;
- having spoken or interacted with that person;
- having built familiarity;
- trusting that person;
- accepting a relationship or responsibility.

These are separate states. One must never be silently upgraded into another.

## 2. Core model: Character State ≠ Character Profile

Maintain both:

1. **Static Character Profile** — identity, background, psychology, voice, goals, fears, boundaries and long-term arc.
2. **Progressive Character State** — chapter-specific knowledge, presence, relationships, emotional position, decisions, promises, resources and unresolved changes.

Static profiles do not prove that a character knows or has experienced something in the current timeline.

## 3. Required state dimensions

Every recurring or plot-relevant character receives a state entry for every chapter, including chapters where they do not appear.

| Dimension | Record |
|---|---|
| Presence | On-page / off-page but referenced / absent / unknown |
| Knowledge | Exact facts known, source of knowledge, and facts not yet known |
| Awareness | Has heard of / has seen / has met / has spoken to / has interacted with |
| Relationship | Current relationship to every relevant character; do not infer intimacy |
| Emotional state | Observable emotional position supported by prior events |
| Beliefs / assumptions | What the character currently believes, including mistaken beliefs |
| Goal / intention | Immediate aim at this point in the story |
| Agency / boundary | What the character chooses, refuses, permits or cannot decide |
| Commitments | Promises, agreements, expectations and obligations; distinguish proposal from acceptance |
| Physical / practical state | Location, possessions, injury, work, care arrangements or other plot-relevant facts |
| Change this chapter | Exact state delta caused by on-page events |
| Carry-forward | What must remain true at the next chapter's opening |
| Open questions | Unknowns that must not be filled by invention |

## 4. Knowledge and contact ladder

Use explicit labels. Do not skip levels without an on-page event or a documented off-page event.

- **K0 — No established awareness:** no evidence the character knows this person / fact.
- **K1 — Heard about:** knows the person or fact only through another source.
- **K2 — Seen:** has visually seen the person, without a confirmed introduction or interaction.
- **K3 — Met:** a face-to-face introduction / encounter has occurred.
- **K4 — Interacted:** direct conversation or meaningful exchange has occurred.
- **K5 — Familiar:** repeated contact has created recognisable familiarity.
- **K6 — Trust / reliance:** specific earned evidence supports trust or reliance. Record what evidence supports it.

K-levels are not a universal emotional score. A character may distrust someone after K4, or trust someone at K3 due to prior history. Record the actual emotional state separately.

For children, record what was actually said and understood. Do not attribute adult-level interpretations or relationship conclusions to a child.

## 5. Chapter-by-chapter workflow

### Before planning a chapter
1. Load the latest approved character profiles and the previous chapter's exit-state sheet.
2. Load canon, timeline, relationship progression, unresolved questions and prior chapter decisions.
3. List all characters who appear, are referenced, or are affected off-page.
4. Freeze the entry state. Do not start prose while material entry-state facts are unresolved.

### During chapter planning
5. Specify each character's entry state.
6. For each scene, state who knows what at scene start, who is physically present, and what new information or contact occurs.
7. Plan each character's intended exit state and the event that causes every change.
8. If an event is not yet scheduled (e.g. first meeting), label it **UNPLANNED**. Do not improvise it in prose.
9. Record future events in the event schedule with status: UNPLANNED / PROPOSED / AUTHOR-SELECTED / SCHEDULED / COMPLETED / CANCELLED.

### Before drafting
10. Generate a chapter-specific character-state handoff for the writer.
11. Run the knowledge/contact gate and relationship progression gate.
12. Block any scene that requires a character to know, remember, feel or have experienced something not supported by their entry state or by an event explicitly planned in this chapter.

### After drafting
13. Compare the actual draft against planned state changes.
14. Record only changes that occur in the draft. Do not copy intended changes into the actual state if the scene was removed or altered.
15. Produce the next chapter's entry-state sheet from the previous chapter's actual exit state.
16. Run M10 regression checks. Any mismatch returns to M9 for revision; upstream plot changes route through M12 where required.

## 6. Mandatory gates

### Gate A — Knowledge provenance
Every new fact known by a character must answer:
- What exactly do they know?
- When did they learn it?
- Who or what told/showed them?
- Was it directly stated, inferred, overheard or misunderstood?
- What do they still not know?

If no source event exists, the character cannot act on that knowledge.

### Gate B — Meeting and interaction
A character cannot react as though they have met, spoken to, recognised, bonded with or been rejected by another character unless the relevant contact event exists in the timeline and state ledger.

**Heard about someone ≠ met them.**  
**Met someone ≠ trusted them.**  
**A child asking about someone ≠ having a relationship with that person.**

### Gate C — Relationship progression
Every meaningful movement in attraction, respect, trust, safety, emotional intimacy, dependence, conflict or repair must have:
- prior state;
- triggering action/event;
- observable response;
- resulting state;
- evidence and chapter reference.

No automatic emotional upgrades because a chapter requires a romantic beat.

### Gate D — Child and caregiver continuity
Track separately:
- child's knowledge and understanding;
- child's direct contact with each adult;
- caregiver presence and role;
- what adults have promised the child;
- what the child has actually been told;
- what remains uncertain or intentionally withheld.

Do not use a child's curiosity as proof of attachment, acceptance, consent or readiness.

### Gate E — Off-page events
Off-page events may change state only if they are explicitly established in the story plan or author instruction, have a plausible time/location, and are recorded with a source. Do not invent an unseen conversation to repair continuity.

### Gate F — No retroactive continuity
A later chapter cannot quietly make an earlier event happen. If a prior chapter needs correction, revise that chapter/version and regenerate all downstream state sheets.

## 7. State sheet template

Use one chapter record per chapter. Each character gets an entry, even if the entry is simply “no state change”.

Required fields:
- Chapter ID / version / status
- Previous chapter state source
- Timeline and location
- Character entry state
- Scene-by-scene state delta
- Character exit state
- New knowledge with provenance
- New contact / meeting events
- Relationship-state deltas
- Promises / boundaries / decisions
- Event schedule updates
- Carry-forward constraints
- Continuity blockers / author decisions
- QC result and reviewer disposition

See `PROGRESSIVE_CHARACTER_STATE_SHEET_TEMPLATE.md`.

## 8. Status and evidence labels

- **SOURCE-CANON:** supported by an author-approved chapter or canon record.
- **AUTHOR-DIRECTED:** explicit instruction from the author; not automatically a canon promotion.
- **DRAFT-OBSERVED:** occurs in a provisional draft only.
- **PLANNED:** intended future event, not yet written.
- **OPEN:** not established.
- **CONFLICT:** source materials disagree; stop and reconcile.

Never present DRAFT-OBSERVED or PLANNED information as an event that has already happened.

## 9. Story application rules — D3.0

For the D3.0 rebuild of *Janji Yang Tidak Jadi*:
- Maya is in Darjah 2; keep her reasoning, vocabulary and emotional interpretation age-appropriate.
- The D3.0 beat sheet plans an early Maya–Alya interaction in Chapter 3. This remains PLANNED until an author-reviewed draft actually depicts it.
- Do not upgrade Maya's awareness, contact, familiarity or trust beyond what the new chapter text establishes.
- A child's question, drawing, politeness or willingness to approach a cat does not automatically mean attachment, acceptance or adult-level understanding of the marriage.
- Track Alya, Irfan, Maya and each new supporting character against the D3.0 character register. Nura Hani, Danish, Puan Mariam, Rania and Aqil remain proposed until approved.
- Legacy Izzati / Nadia character states and old Chapter 11 first-meeting constraints are archived; do not carry them into D3.0.
- Every first meeting, disclosure, promise, jealousy trigger, trust repair and separation consequence must have a planned or on-page source event.

This application is a continuity safeguard. The D3.0 beat sheet is the active plan; actual chapter text determines completed state.

## 10. Acceptance tests

The layer is not considered validated until it passes at least these manual tests:

1. **Heard-not-met:** A child asks about Alya. A later scene does not treat them as acquainted.
2. **Met-not-trusted:** Two characters meet once. The next chapter does not assume trust or intimacy without evidence.
3. **No-contact carry-forward:** A character absent from a chapter retains their previous knowledge and relationship state.
4. **Knowledge source:** A character cannot refer to private information without a recorded source.
5. **Off-page event:** An unseen meeting changes state only when explicitly planned and documented.
6. **Draft divergence:** If the draft removes a planned meeting, the state ledger does not mark the meeting completed.
7. **Revision regression:** Revising an earlier chapter triggers revalidation of every downstream chapter whose entry state depends on it.
8. **Child interpretation:** A child's question or drawing is not automatically interpreted as acceptance, attachment or a promise.
9. **Relationship delta:** Every major emotional upgrade has an observable cause and evidence.
10. **Unplanned event block:** A first meeting labelled UNPLANNED cannot appear in draft without a planning decision.

## 11. Integration points

- **M3:** supplies static profiles and psychology.
- **M5:** supplies relationship dimensions and progression targets.
- **M6:** supplies timeline and causal spine.
- **M7:** creates entry/exit states, scene-level state deltas and future event schedule.
- **M9:** uses the state sheet as a mandatory preflight and handoff artifact.
- **M10:** audits knowledge, contact, timeline, relationship and child/caregiver continuity.
- **M12:** governs changes to established events or prior state; a local state correction that changes plot or canon cannot be silently patched.

## 12. Non-goals

This layer does not:
- replace the character bible;
- force every character to appear in every chapter;
- require every chapter to change every character;
- turn emotion into numerical scores;
- decide the plot or first-meeting chapter automatically;
- promote provisional prose to canon;
- prevent deliberate unreliable narration, secrets or dramatic irony, provided the ledger distinguishes what the character knows from what the reader knows.
