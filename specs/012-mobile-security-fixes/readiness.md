# 012 · Review and fix security findings

**openPass · 9 of 14 · Readiness design approved by Brett · 2026-12-28**

[Combined decision](../../requirements/mobile-speckit-readiness.md) · [Specification](spec.md) · [Plan](plan.md) · [Tasks](tasks.md) · [Acceptance](acceptance.md) · [Review checklist](checklists/readiness.md)

**Assessment** · Needs 005, 006, 009 and 010. The stories can be reviewed using supplied predecessor evidence. Integration depends on the actual owner results below. Implementation remains deferred.

**Before integration** · Only the originating device may retain an eligible pending change. A candidate expiry must leave the existing login, kit and recovery codes untouched. A notification or assistant cannot perform a site submission.

**Approved decisions** · [R01](../../requirements/mobile-speckit-readiness.md#r01) · [R06](../../requirements/mobile-speckit-readiness.md#r06)

**Approved clarifications** · [A07](../../requirements/mobile-speckit-convergence.md#a07) · [A09](../../requirements/mobile-speckit-convergence.md#a09)

**Original preview tiers** · 44 Beta

## First bounded scope

Use two findings against the same login, an incomplete scan and a corrected incident affecting several logins. Keep the count of distinct current risks separate from completed work.

Start with T001 and T002, then T003–T006 for US1. Keep T024 as the cross-cutting check after the stories. Use the approved task paths and require a reviewed change for any further revision. The first scope does not promote later tiers.

## Evidence from predecessors

| Required feature | Required input and response to missing evidence |
| --- | --- |
| [005 · Save and use private items](../005-mobile-vault-items/readiness.md) | Check exact login, site and current revision. A changed record blocks saving pending a fresh comparison. |
| [006 · Find, organize and recover items](../006-mobile-organization-and-search/readiness.md) | Read confirmed factor enrollment and recovery status. Unknown support cannot establish a missing factor. |
| [009 · Manage an account and its sessions](../009-mobile-account-controls/readiness.md) | Resolve one private incident for the signed-in account. A stale or public alert cannot authorize a change. |
| [010 · Recover access and limit device exposure](../010-mobile-access-continuity/readiness.md) | Check original device, protected storage and reliable time. If unavailable, explain the limitation before the user leaves and offer manual care or cancellation. |

Use 009 as the optional notice delivery owner. A material correction may reopen affected work only. Site acceptance, an authorized vault revision and reassessment are distinct outcomes.

**If a dependency fails** · Hold unsupported recommendations and preserve confirmed results. If protected resumption is unavailable, warn before leaving for the site and offer manual care.

## Story checkpoints

The two examples per story identify the independent check. The full [acceptance map](tasks.md#acceptance-coverage) remains binding. Only the named pairs have disjoint file scopes within their own story. Each pair waits for its documented predecessor and rejoins before integration.

### US1 · Count the accounts needing attention

P1 · T003–T006 · 12 primary cases · [FR-001](contracts/interactions.md#fr-001)

**Independent check** · Use overlapping findings and a second vault whose check cannot finish. Compare scope and count with the last successful review. [P21-01](../../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#scenario-p21-01-count-affected-accounts) → T004 · [P21-03](../../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#scenario-p21-03-handle-incomplete-checks) → T004

**SC-001** · Every affected login counts once in the selected scope. Incomplete checks produce zero all-clear messages.

**Order** · After T003, T004 and T005 may proceed together. Finish with T006.

### US2 · Replace one password at a time

P2 · T007–T013 · 49 primary cases · [FR-002](contracts/interactions.md#fr-002) · [FR-003](contracts/interactions.md#fr-003) · [FR-004](contracts/interactions.md#fr-004)

**Independent check** · Lose the site reply, return on the same phone, then compare expiry against a confirmed update awaiting reassessment. [P22-26](../../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#scenario-p22-26-resume-only-the-original-pending-change) → T008 · [P24-11](../../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#scenario-p24-11-retire-an-expired-replacement) → T012

**SC-002** · Each changed login earns at most one confirmed update. An eligible protected recovery draft lasts at most 24 hours from authorization.

**Order** · After T007, T008 and T009 may proceed together. Finish with T013.

### US3 · Distinguish a protection gap from missing information

P3 · T014–T018 · 23 primary cases · [FR-005](contracts/interactions.md#fr-005) · [FR-006](contracts/interactions.md#fr-006)

**Independent check** · Compare a known gap, an unknown service status and recovery codes reported as held outside the vault. [P25-04](../../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#scenario-p25-04-count-only-confirmed-gaps) → T015 · [P26-03](../../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#scenario-p26-03-record-external-storage) → T017

**SC-003** · Unknown status contributes zero confirmed gaps. Reporting outside storage saves zero external recovery values.

**Order** · After T014, T015 and T016 may proceed together. Finish with T018.

### US4 · Resume the same incident after a correction

P3 · T019–T023 · 15 primary cases · [FR-001](contracts/interactions.md#fr-001)

**Independent check** · Hold a report after a complete refresh. Replay an old revision, then add one new affected step. [P21-26](../../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#scenario-p21-26-hold-a-previously-eligible-report) → T022 · [P21-27](../../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#scenario-p21-27-reopen-only-affected-steps) → T022

**SC-004** · One material revision updates the same incident. Unaffected completed actions remain complete and duplicate reports add zero progress.

**Order** · After T019, T020 and T021 may proceed together. Finish with T023.

## Evidence boundary

Record private scope and revision aliases, separate site and save states, reassessment and generic notice counts. Compare a duplicate correction and an expired candidate. Exclude candidate values, site identifiers and external recovery data.

The [quickstart](quickstart.md) defines the planned walkthrough. Associate future results with the exact revision, scenario, supported client, expected and observed disposition, and any missing evidence. Separate synthetic checks from platform and physical evidence. A pending reply remains unknown until the original owner resolves it.

## File review

Compared with the local openPass code reference `c3ac81fc7463`. Present means a path exists in that snapshot. Proposed means it is absent there. Neither establishes behavior.

**27 source paths** · 8 present · 19 proposed · 8 shared across features. **19 planned test files** · 3 used by several tasks. No listed test path exists in this reference.

The final selector covers the planned filenames on paper. Preserve the individual checks and separate build requirements. No command was run against product code.

| Code-relative source | Reference | Tasks | Feature order |
| --- | --- | --- | --- |
| `src/human-vault/mobile/security-fixes/finding-scope.ts` | Proposed | T001 | 012 |
| `src/human-vault/mobile/security-fixes/progress.ts` | Proposed | T002 | 012 |
| `src/human-vault/store.ts` | Present | T002 | 004 → 005 → 006 → 007 → 008 → 009 → 010 → 012 |
| `src/human-vault/mobile/security-fixes/finding.ts` | Proposed | T003 | 012 |
| `src/human-vault/mobile/security-fixes/security-summary.ts` | Proposed | T004 | 012 |
| `src/human-vault/web/credential-health.mjs` | Present | T005, T013, T018, T023, T024 | 012 |
| `src/human-vault/web/vault.mjs` | Present | T006, T013, T018 | 004 → 005 → 006 → 007 → 008 → 009 → 010 → 011 → 012 → 013 |
| `src/human-vault/server.ts` | Present | T006, T013, T018, T023 | 004 → 005 → 006 → 007 → 008 → 009 → 010 → 011 → 012 → 013 |
| `src/human-vault/mobile/security-fixes/replacement.ts` | Proposed | T007 | 012 |
| `src/human-vault/mobile/security-fixes/change-receipt.ts` | Proposed | T008 | 012 |
| `src/human-vault/web/password-generator.mjs` | Present | T008 | 005 → 012 |
| `src/human-vault/web/item-controls.mjs` | Present | T008 | 005 → 006 → 012 |
| `src/human-vault/web/password-change.mjs` | Proposed | T009 | 012 |
| `src/human-vault/web/navigation-assistant.mjs` | Proposed | T010 | 012 |
| `src/human-vault/mobile/security-fixes/reuse-review.ts` | Proposed | T011 | 012 |
| `src/human-vault/mobile/security-fixes/strength-review.ts` | Proposed | T012 | 012 |
| `src/human-vault/mobile/security-fixes/protection-assessment.ts` | Proposed | T014 | 012 |
| `src/human-vault/mobile/security-fixes/factor-status.ts` | Proposed | T015 | 012 |
| `src/human-vault/web/protection-review.mjs` | Proposed | T016 | 012 |
| `src/human-vault/mobile/security-fixes/code-readiness.ts` | Proposed | T017 | 012 |
| `src/human-vault/web/totp.mjs` | Present | T018 | 006 → 012 |
| `src/human-vault/mobile/security-fixes/incident.ts` | Proposed | T019 | 012 |
| `src/human-vault/mobile/security-fixes/incident-actions.ts` | Proposed | T020 | 012 |
| `src/human-vault/web/incident-review.mjs` | Proposed | T021 | 012 |
| `src/human-vault/mobile/security-fixes/incident-source.ts` | Proposed | T022 | 012 |
| `src/human-vault/web/private-inbox.mjs` | Proposed | T023, T024 | 009 → 012 |
| `src/human-vault/web/vault-lock.mjs` | Present | T024 | 004 → 005 → 006 → 007 → 008 → 009 → 010 → 011 → 012 → 013 |

### Planned test ownership

| Approved test path | Tasks | Primary cases |
| --- | --- | --- |
| `tests/acceptance/mobile/security-fixes/setup.test.ts` | T001 | 0 |
| `tests/acceptance/mobile/security-fixes/foundation.test.ts` | T002 | 0 |
| `tests/acceptance/mobile/security-fixes/us1-records.test.ts` | T003 | 0 |
| `tests/acceptance/mobile/security-fixes/us1-rules.test.ts` | T004 | 12 |
| `tests/browser/mobile/security-fixes/us1-view.mjs` | T005 | 0 |
| `tests/browser/mobile/security-fixes/us1-flow.mjs` | T006 | 0 |
| `tests/acceptance/mobile/security-fixes/us2-records.test.ts` | T007 | 0 |
| `tests/acceptance/mobile/security-fixes/us2-rules.test.ts` | T008, T010, T011, T012 | 49 |
| `tests/browser/mobile/security-fixes/us2-view.mjs` | T009 | 0 |
| `tests/browser/mobile/security-fixes/us2-flow.mjs` | T013 | 0 |
| `tests/acceptance/mobile/security-fixes/us3-records.test.ts` | T014 | 0 |
| `tests/acceptance/mobile/security-fixes/us3-rules.test.ts` | T015, T017 | 23 |
| `tests/browser/mobile/security-fixes/us3-view.mjs` | T016 | 0 |
| `tests/browser/mobile/security-fixes/us3-flow.mjs` | T018 | 0 |
| `tests/acceptance/mobile/security-fixes/us4-records.test.ts` | T019 | 0 |
| `tests/acceptance/mobile/security-fixes/us4-rules.test.ts` | T020, T022 | 15 |
| `tests/browser/mobile/security-fixes/us4-view.mjs` | T021 | 0 |
| `tests/browser/mobile/security-fixes/us4-flow.mjs` | T023 | 0 |
| `tests/browser/mobile/security-fixes/finish.mjs` | T024 | 0 |

A zero identifies supporting work such as a record, view or integration check. It does not waive the linked story outcome. The primary case column counts scenario assignments, not completed tests.
