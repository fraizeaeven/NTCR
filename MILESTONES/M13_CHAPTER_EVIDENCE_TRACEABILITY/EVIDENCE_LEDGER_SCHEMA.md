# M13 — Evidence Ledger Schema

## 1. Sentence anchor

Use `CHxx-Pyy-Szz`: chapter, paragraph, sentence. For dialogue, the sentence anchor belongs to the complete spoken sentence. If a paragraph changes, regenerate the affected anchors and ledger rows.

## 2. Evidence classes

| Code | Class | Valid source |
|---|---|---|
| CANON | Approved story fact | Canon Register ID / approved manuscript chapter |
| DECISION | Explicit author instruction | Decision ID / dated instruction with scope |
| STATE | Current character state | PCSE chapter and character entry |
| PSYCHOLOGY | Trait, belief, coping, boundary, learned pattern | Approved character dossier / observed prior action |
| PLAN | Intended beat or scene | M6/M7 artifact and status |
| RESEARCH | External factual claim | Research ID, source URL, access date, claim supported |
| INFERENCE | Narrow reasoned bridge | All premise anchors listed |
| CREATIVE | Non-material prose invention | Function and check that it creates no hidden fact |
| HOLD | Unsupported / conflicting / unresolved | Open Question ID or conflict record |

## 3. Required row fields

| Field | Requirement |
|---|---|
| Anchor | Stable sentence ID |
| Text cue | Short opening phrase, not a duplicate full chapter |
| Class | One primary class; optional secondary class |
| Source IDs | Exact IDs / file section / chapter-state reference |
| Why supported | One-sentence explanation of how source supports the line |
| Confidence | C95 / C90 / C70 / C0 with reason |
| Risk | None / continuity / knowledge / psychology / factual / cultural / legal / consent / canon |
| Action | Keep / neutralise / research / ask author / revise / block |
| Reviewer note | Optional |

## 4. Confidence definitions

- **C95 — direct / unambiguous:** source explicitly states the fact or the narrow character-fit link is supported by specific approved traits and prior evidence.
- **C90 — strong inference:** all premises are sourced, but a small interpretation step remains. Must not establish new canon or a material motive as fact.
- **C70 — plausible only:** multiple plausible readings or an important premise is missing. Do not state as fact.
- **C0 — unsupported / conflict:** no valid support or source conflict. Do not write as fact.

Confidence is an editorial evidence grade, not a measured statistical probability.

## 5. Sentence acceptance rules

1. No CANON / STATE / RESEARCH claim below C95 may appear as settled fact.
2. An INFERENCE at C90 may appear only if low-stakes, reversible, non-canon and not a hidden commitment / knowledge / motive claim.
3. CREATIVE prose must be checked for hidden factual implications. “The fan clicked twice” implies a fan exists; “she remembered her father” implies a memory exists.
4. A psychological action may be instinctive, but its fit must map to specific trait / trigger / coping / prior pattern evidence. If the action contradicts a known pattern, the deviation needs a sourced trigger and visible consequence or author approval.
5. An unresolved fact can be omitted, kept neutral, left as a placeholder outside prose, researched or referred to the author.
6. If a source conflict exists, do not choose the most convenient version. Stop the affected line / scene.

## 6. Practical workload rule

Map every meaningful sentence. Repeated low-risk description may share one source reference, but each sentence still receives its own anchor and ledger row. Do not spend time scoring punctuation, filler dialogue particles or purely rhythmic fragments separately if they do not make a factual, psychological or causal claim; group them under the sentence they complete.

## 7. Draft-level verdict

- **TRACEABLE:** all meaningful sentences pass; no material unsupported line.
- **TRACEABLE WITH LOW-RISK INFERENCE:** only declared C90 inferences; no high-risk uncertainty.
- **HOLD FOR RESEARCH:** one or more factual claims need external verification.
- **HOLD FOR AUTHOR DECISION:** a new canon / motivation / relationship / event choice is required.
- **FAIL — SOURCE CONFLICT:** source records contradict one another or draft contradicts authority.
