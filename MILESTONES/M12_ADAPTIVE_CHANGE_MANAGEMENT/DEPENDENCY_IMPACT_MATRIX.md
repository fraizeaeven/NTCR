# Dependency & Impact Matrix

Use this matrix as a starting point, not a substitute for inspecting actual links and artifacts.

| Change domain | Primary milestone | Common downstream / related impacts | Required checks |
|---|---|---|---|
| Audience / commercial premise | M1, M2 | M6, M7, M11 | Market assumption validity; promise vs execution |
| Premise / central conflict | M2 | M3–M7, M9–M11 | Stakes, causality, genre promise, ending |
| Character history / motivation | M3 | M5–M7, M9–M10 | Psychology, agency, knowledge, relationships |
| Adat / Islam / law / culture | M4 | M2, M3, M5–M7, M9–M11 | Source currency, jurisdiction, specialist review |
| Romance / relationship | M5 | M3, M6–M10 | Reciprocity, consent, progression, payoff |
| Eight-stage structure / ending | M6 | M2–M5, M7–M10 | Causal chain, setup/payoff, closure |
| Chapter / scene plan | M7 | M6, M8–M10 | Chapter order, word budget, continuity |
| POV / tense / voice / language | M8 | M7, M9–M10 | Voice consistency, style calibration |
| Draft / scene / prose | M9 | M7–M8, M10, possibly M6 | Preserve author edits, local/global continuity |
| QC rule / reader retention | M10 | M6–M9, M11 | False positives, test calibration |
| Platform / rights / release | M11 | M1, M9–M10, marketing assets | Current terms, rights, readiness, author release approval |
| Milestone / schema / engine logic | M0–M12 | All affected files and tests | Backward compatibility, regression, explicit approval |

## Impact analysis steps
1. Identify exact source artifact and version.
2. Find direct references and explicit dependencies.
3. Trace downstream consequences to the next stable output.
4. Identify cross-thread and cross-character impacts.
5. Check chronology, ages, location, documents, knowledge, finances, and cause/effect.
6. Mark each affected item: MUST UPDATE / MUST REVALIDATE / REVIEW ONLY / NO IMPACT.
7. Explain why every selected item is affected; do not update milestones merely because they are later in sequence.
8. Identify unaffected protected artifacts and preserve them.

## Impact levels
- I0 NONE: no semantic or continuity effect.
- I1 LOCAL: isolated detail; no downstream artifact depends on it.
- I2 THREAD: one story thread / character / milestone family affected.
- I3 CROSS-THREAD: multiple threads or multiple milestones affected.
- I4 FOUNDATION: premise, canon, ending, legal / cultural logic, or engine constitution affected.

## Stop conditions
- Conflicting canon cannot be resolved from the request.
- Required external facts are unknown or contradictory.
- Impact cannot be bounded.
- Proposed change invalidates protected author-approved work without an approved migration plan.
- Child welfare, legal status, religious outcome, or contractual rights depend on facts not yet verified.
