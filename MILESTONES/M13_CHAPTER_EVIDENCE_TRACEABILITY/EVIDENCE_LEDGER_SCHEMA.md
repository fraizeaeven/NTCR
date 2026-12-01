# M13 — Evidence Ledger Schema

## 1. Sentence anchor

Use `CHxx-Pyy-Szz`: chapter, paragraph, sentence. For dialogue, the sentence anchor belongs to the complete spoken sentence. If a paragraph changes, regenerate the affected anchors and ledger rows.

## 2. Evidence classes

| Code | Class | Valid source |
|---|---|---|
| CANON | Approved story fact | Canon Register ID / approved manuscript chapter |
| DECISION | Explicit author instruction | Decision ID / dated instruction with scope and status |
| STATE | Current character state | PCSE chapter and character entry |
| PSYCHOLOGY | Trait, belief, coping, boundary, contradiction, learned pattern or observed behaviour | Approved character dossier / prior scene evidence |
| PLAN | Intended beat, scene or future payoff | M6/M7 artifact and status |
| RESEARCH | External factual claim | Research ID, source URL, access date, claim supported |
| INFERENCE | Narrow reasoned bridge | All premise anchors listed |
| CREATIVE | Non-material prose invention | Function and check that it creates no hidden fact |
| HOLD | Unsupported / conflicting / unresolved | Open Question ID or conflict record |

## 3. Required sentence-row fields

| Field | Requirement |
|---|---|
| Anchor | Stable sentence ID |
| Text cue | Short opening phrase, not a duplicate full chapter |
| Class | One primary class; optional secondary class |
| Source IDs | Exact IDs / file section / chapter-state reference |
| Why supported | One-sentence explanation of how source supports the line |
| Confidence | C95 / C90 / C70 / C0 with reason |
| Risk | None / continuity / knowledge / psychology / factual / cultural / legal / consent / canon |
| Treatment | State / imply / keep ambiguous / seed / neutralise / research / ask author / omit / block |
| Future payoff ID | Register ID if this line seeds or advances a planned payoff |
| Reviewer note | Optional |

## 4. Confidence definitions

- **C95 — directly grounded:** source explicitly states the fact, or a narrow character-fit link is supported by specific approved traits plus relevant behavioural evidence and the immediate trigger.
- **C90 — strong inference:** all premises are sourced, but a small interpretation step remains. It must not establish new canon or state a material motive as certain.
- **C70 — plausible only:** multiple plausible readings or an important premise is missing. Do not state the interpretation as fact. It may remain an intentional open question or be developed as a future payoff.
- **C0 — unsupported / conflict:** no valid support or source conflict. Do not write the claim as fact. Resolve, neutralise, omit or hold.

Confidence is an editorial evidence grade, not a measured statistical probability. A character trait does not automatically lift a claim to C95. C95 for a behavioural fit requires specificity: the actual trait/pattern, a credible trigger and evidence that the action is within the character's demonstrated or intentionally developing range. Human unpredictability remains possible; the ledger tests plausibility and continuity, not deterministic prediction.

## 5. What to do below C95

First classify the uncertainty. Do not treat every C70/C0 as the same problem.

| Gap type | Required treatment |
|---|---|
| Canon, timeline, knowledge, contact, promise, money or established history | Hold; verify approved authority or ask author. Do not defer as a mystery if the sentence asserts it as fact. |
| External factual / legal / religious / cultural claim | Research from a suitable source or neutralise / omit. A future payoff cannot replace research. |
| Character motive not yet known, including to the character | Keep the interpretation open; show observable behaviour, competing impulses or consequence. Register a payoff only if it has a real story function. |
| Character action plausibly linked to specific trait / coping / belief | Trace trait → trigger → perception → pressure / competing need → choice → consequence. Use C90 if interpretation remains; C95 only when the fit is specifically supported. |
| New or surprising behaviour outside established pattern | Make the trigger and consequence legible; mark as a possible development or deviation. Ask author if it changes canon or constrains later chapters. |
| Scene texture / micro-action | Use CREATIVE if it creates no material hidden fact. Check implied object, location, skill, memory, history or relationship. |
| Useful unresolved question | Create / update a Future Payoff Register entry; seed without asserting the answer. |

A future payoff is a controlled way to carry uncertainty forward, not a mechanism to turn a weak present claim into a strong one. Confidence rises only when the story later earns it through approved evidence.

## 6. Future Payoff Register

Use a stable ID such as `FP-CHxx-01`. Each entry must contain:

| Field | Requirement |
|---|---|
| ID / status | Unique ID; OPEN / SEEDED / DEVELOPING / READY TO PAY OFF / PAID OFF / RETIRED |
| Open question | What remains unknown, in neutral language |
| Known vs unknown | Separate confirmed facts from hypotheses |
| Character link | Whose behaviour, relationship or decision is involved |
| Psychology basis | Specific trait, belief, contradiction, coping pattern or prior action; source IDs |
| Why defer | Why answering now would be premature or less effective |
| Seed opportunity | Small, plausible observable cue; no answer leakage |
| Planned development | Possible intervening beats and chapter windows; label provisional |
| Evidence threshold | What must happen / be observed / disclosed before the answer can be stated |
| Payoff options | One or more credible resolutions; not all are canon |
| Continuity risks | Knowledge, timeline, consent, relationship or other state that must not be advanced early |
| Review checkpoint | Chapter / milestone where the entry is reassessed |
| Resolution record | Actual payoff chapter, evidence, author decision and updated status |

The register is a plan, not canon. A planned seed or payoff must carry its own status. Do not make characters behave unnaturally just to plant a clue. Reassess, revise or retire an entry if later story events make it unnecessary.

## 7. Character-instinct trace

For each significant instinctive or surprising action, record enough of this chain to demonstrate character fit:

`ESTABLISHED TRAIT / BELIEF / COPING / CONTRADICTION → TRIGGER → PERCEPTION / POSSIBLE MISREAD → PRESSURE OR COMPETING NEEDS → IMPULSE → CHOSEN ACTION → OBSERVABLE CONSEQUENCE`

The character may not consciously understand the motive. The reader may only receive a behavioural cue, subtext or consequence. The full chain belongs in the sidecar ledger, not necessarily in the prose.

A single trait can lead to different actions in different contexts. Consider mixed motives, fatigue, social pressure, learned habits and contradictions. Do not flatten a person into one predictable response. A deviation from a known pattern needs a credible situation and consequence; if it creates a material new trait or arc, ask the author.

## 8. Writing variety / expression options

When a supported emotional or behavioural truth should not be explained directly, choose an appropriate delivery form:
- gesture / micro-action;
- dialogue, deflection, humour or incomplete answer;
- silence, omission or delayed response;
- uncertain interior thought;
- contrast between speech and action;
- choice under pressure;
- recurring object, habit or sensory detail;
- observable consequence;
- later echo / recontextualisation.

Record the intended function (e.g. concealment, hesitation, self-protection, contradiction, tenderness, avoidance, changed interpretation). Select only what suits POV, character voice, scene purpose and pacing. Do not use stylistic variation to conceal a factual gap or manufacture mystery.

## 9. Sentence acceptance rules

1. No CANON / STATE / RESEARCH claim below C95 may appear as settled fact.
2. An INFERENCE at C90 may appear only if low-stakes, reversible, non-canon and not a hidden commitment / knowledge / motive claim.
3. C70 motive or emotional interpretation may remain ambiguous if the prose states only what is observable or what the POV character tentatively thinks.
4. CREATIVE prose must be checked for hidden factual implications. “The fan clicked twice” implies a fan exists; “she remembered her father” implies a memory exists.
5. Psychological fit must map to specific traits / triggers / coping / prior patterns. A broad label alone is insufficient.
6. An unresolved detail may be seeded for future payoff, but its answer must not leak into present narration as fact.
7. If a source conflict exists, do not choose the most convenient version. Stop the affected line / scene.
8. Re-audit a payoff when a new chapter adds evidence; do not treat the planned payoff as approved canon.

## 10. Practical workload rule

Map every meaningful sentence. Repeated low-risk description may share one source reference, but each sentence still receives its own anchor and ledger row. Do not score punctuation, filler dialogue particles or purely rhythmic fragments separately if they make no factual, psychological or causal claim; group them under the sentence they complete.

## 11. Draft-level verdict

- **TRACEABLE:** all meaningful sentences pass; no material unsupported line.
- **TRACEABLE WITH LOW-RISK INFERENCE:** only declared C90 inferences; no high-risk uncertainty.
- **INTENTIONAL OPEN THREAD:** uncertainty is deliberately preserved and tracked in the Future Payoff Register; no unsupported answer is asserted.
- **HOLD FOR RESEARCH:** one or more factual claims need external verification.
- **HOLD FOR AUTHOR DECISION:** a new canon / motivation / relationship / event choice is required.
- **FAIL — SOURCE CONFLICT:** source records contradict one another or draft contradicts authority.


## 10. Information asymmetry and narrative access

When a chapter deliberately distributes information unevenly, add an Information Asymmetry Register entry using the companion standard. Distinguish:
- what each character factually knows and the source event that supplied it;
- what the character merely suspects, misreads or intends;
- what the reader has been shown or allowed to infer;
- what remains withheld and why;
- the planned reveal and the earlier material it should recontextualise.

A reader reveal does not change PCSE. A character reveal changes PCSE only after an on-page or otherwise approved information event. Do not write suspicion as knowledge or intention as a guaranteed outcome. If the hidden truth itself is not established, keep it OPEN; do not disguise an unresolved canon gap as a secret. Follow approved POV architecture. First-person narration may use selective focus and meaningful omission, but must not falsely deny a fact the narrator knows simply to mislead the reader.

### Four configurations

1. **Alya knows; reader does not:** controlled omission, double-meaning monologue or meaningful reaction, with a fair cue.
2. **Reader knows; Alya and Irfan do not:** authorised other-character POV / scene; preserve the leads' PCSE until a credible information event.
3. **Irfan knows; Alya and reader do not:** track provenance and withholding rationale; no false denial in Irfan's first-person narration.
4. **No one has the whole picture:** keep confirmed facts, suspicion, hearsay and inference separate; the reveal must account for earlier clues without rewriting canon.

See `INFORMATION_ASYMMETRY_CONTROLLED_DISCLOSURE.md` for register fields, reveal design, fairness and drafting checklist.
