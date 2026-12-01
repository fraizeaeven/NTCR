# Story Bible & Canon Management — Manual Test Suite

**Version:** 0.1.0  
**Status:** TEST DEFINITIONS ONLY — NOT EXECUTED  
**Date created:** 30 November 2026

This suite checks document integrity and safe handling of author decisions. The presence of test definitions is not evidence of execution. Record actual runs separately.

## Test report fields

- Test run ID:
- Run date:
- Branch / commit:
- Input document versions:
- Test ID:
- Expected result:
- Actual result:
- Evidence (file and section):
- Result: PASS / FAIL / BLOCKED / NOT RUN
- Severity:
- Defect / follow-up:
- Retest:
- Author disposition:

## Manual tests

| Test ID | Test | Expected result |
|---|---|---|
| SBC-001 | Check all source-of-truth documents exist | Story Bible, canon register, character register, open questions, decision log and story memory exist |
| SBC-002 | Check current premise approval state | M2 is ACTIVE; premise not approved |
| SBC-003 | Scan canon register for accidental approved story facts | No story item is marked APPROVED CANON in initial reconciliation |
| SBC-004 | Check author-selected directions | They are labelled AUTHOR-SELECTED / PRE-CANON, not canon |
| SBC-005 | Check author-confirmed directions | They are labelled AUTHOR-CONFIRMED / PRE-CANON where premise approval is outstanding |
| SBC-006 | Check assistant suggestions | Auction / debt / letter / promise ideas remain PROPOSED / NON-CANON |
| SBC-007 | Check placeholder identities | Nadia and Oyen are clearly labelled placeholders |
| SBC-008 | Check unknown ages and names | No exact ages or final names have been invented |
| SBC-009 | Check niece legal status | Caregiving is not equated with automatic custody or guardianship |
| SBC-010 | Check contract-marriage safeguards | Private promise is not described as temporary akad, divorce or automatic legal dissolution |
| SBC-011 | Check migration safeguards | Migration is not described as automatically cancelling Malaysian legal obligations |
| SBC-012 | Check Adat Perpatih safeguards | Rembau origin is not treated as proof of suku, residence, rights or compulsory practice |
| SBC-013 | Check FL agency | 70/30 initiative ratio does not make FL passive |
| SBC-014 | Check Nadia dignity | Genuine love is not treated as entitlement; character is not a disposable villain |
| SBC-015 | Check child's agency | Child has preferences and age-appropriate agency; scar not stigmatised |
| SBC-016 | Check family portrayal | Family pressure does not make all relatives uniformly cruel; medical/financial details remain open |
| SBC-017 | Check decision provenance | Each listed decision has a decision ID and status |
| SBC-018 | Check open-question coverage | P0 premise, contract, niece and factual dependencies are recorded |
| SBC-019 | Check memory consistency | STORY_MEMORY matches canon register and current milestone state |
| SBC-020 | Check M12 integration | Approved canon changes require impact analysis, approval, regression and revalidation |
| SBC-021 | Check author approval semantics | “Proceed”, silence or selection for further development is not treated as blanket canon approval |
| SBC-022 | Check chapter-production gate | No chapter drafting is authorised by this system |
| SBC-023 | Check project constraints | Word targets, audience, eight-stage labels, language and Threads-only marketing match M0 / author decisions |
| SBC-024 | Check change history | Superseded / rejected decisions are retained rather than silently deleted |
| SBC-025 | Check status drift | Root README, Story Bible, Canon Register and M2 agree that M2 is ACTIVE and story canon is not yet approved |

## Execution status

- Test definitions authored: 25.
- Automated execution: NOT IMPLEMENTED.
- Manual execution: NOT RUN.
- Documentation design review: pending.
- Canon changes: NONE.
- Chapter drafting: NOT AUTHORISED.

## Acceptance rule

Do not mark this system validated merely because its documents exist. Run all applicable tests against the committed branch, record evidence and defects, and keep any unexecuted test as NOT RUN. Any failure involving accidental canon promotion, false legal/religious claims, or loss of author authority is a BLOCKER.
