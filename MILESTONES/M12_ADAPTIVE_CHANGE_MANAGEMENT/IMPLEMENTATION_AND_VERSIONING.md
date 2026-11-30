# Implementation, Versioning & Rollback Protocol

## Baseline preservation
Before implementation:
- Record current branch, commit, tree, and relevant file versions.
- Preserve exact approved text / canon state.
- Create a change manifest with file path, current version, proposed action, and reason.
- Never overwrite an approved artifact without retaining its prior version or recoverable history.

## Change-set discipline
- One CRR per logically coherent request; split unrelated requests.
- Keep changes minimal and scoped to the approved proposal.
- Do not bundle style cleanup, renaming, or unrelated refactors.
- Update canonical source first, then derived artifacts in dependency order.
- Label proposals and tests clearly; do not write proposed facts into canon files.
- Preserve author-edited prose; targeted edits must not regenerate untouched passages.
- For code / schema / engine changes, document compatibility and migration.

## Version labels
- BASELINE: last author-approved state.
- PROPOSED: candidate change not approved.
- APPROVED: exact scope authorised.
- IMPLEMENTED: approved changes applied, not yet validated.
- VALIDATED: regression and downstream checks passed.
- AUTHOR_ACCEPTED: author accepts final result.
- REJECTED / SUPERSEDED / ROLLED_BACK: terminal decision states.

## Rollback
Rollback is required when:
- An unapproved detail entered canon.
- A regression invalidates an approved invariant.
- Research disproves a premise used by the change.
- Implementation exceeded the approved scope.
- Downstream consistency cannot be restored safely.

Rollback steps:
1. Stop further dependent edits.
2. Restore the last known approved baseline or revert the specific commit.
3. Preserve the failed change and test report for audit.
4. Record cause and affected artifacts.
5. Re-run tests on the restored baseline.
6. Request a revised proposal; do not silently retry with a different interpretation.

## Partial approval
If author approves only part of a proposal:
- Implement only the exact approved subset.
- Keep unapproved items PROPOSED or DEFERRED.
- Recompute impact for the approved subset.
- Do not infer approval of linked decisions unless explicitly included.
