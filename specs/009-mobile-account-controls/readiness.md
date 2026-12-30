# 009 · Manage an account and its sessions

**openPass · 6 of 14 · Readiness design approved by Brett · 2026-12-28**

[Combined decision](../../requirements/mobile-speckit-readiness.md) · [Specification](spec.md) · [Plan](plan.md) · [Tasks](tasks.md) · [Acceptance](acceptance.md) · [Review checklist](checklists/readiness.md)

**Assessment** · Needs 004, 007 and 008. The stories can be reviewed using supplied predecessor evidence. Integration depends on the actual owner results below. Implementation remains deferred.

**Before integration** · This feature first introduces the proposed private inbox module. Agree its site-level update identity with 012. Keep mandatory email independent of optional generic updates and separate alert reads from remediation.

**Approved decisions** · [R01](../../requirements/mobile-speckit-readiness.md#r01) · [R05](../../requirements/mobile-speckit-readiness.md#r05) · [R06](../../requirements/mobile-speckit-readiness.md#r06)

**Approved clarifications** · [A07](../../requirements/mobile-speckit-convergence.md#a07)

**Original preview tiers** · 33 MVP · 12 Beta

## First bounded scope

Begin with a last viable method, a verified device clock and three independently selected sessions. Preserve the difference between a registration, a session and a vault grant.

Start with T001 and T002, then T003–T010 for US1. Keep T021 as the cross-cutting check after the stories. Use the approved task paths and require a reviewed change for any further revision. The first scope does not promote later tiers.

## Evidence from predecessors

| Required feature | Required input and response to missing evidence |
| --- | --- |
| [004 · Sign in and open Personal](../004-mobile-onboarding/readiness.md) | Reuse the account identity and non-renewing phone deadline. Require fresh verification if either cannot be established. |
| [007 · Share a login or a vault](../007-mobile-sharing/readiness.md) | Read ownership and current shared-vault obligations. Keep unresolved ownership visible until the responsible service confirms a change. |
| [008 · Move and back up Personal](../008-mobile-data-portability/readiness.md) | Accept an optional verified encrypted export result for the current snapshot only. If unavailable allow explicit return without export. |

Return a scoped account connection to 013 and one private incident identity to 012. Keep account exit blocked on unresolved ownership while 011 is unavailable. Optional export does not authorize closure.

**If a dependency fails** · Offer Keep my account on missing evidence. Do not reverse confirmed transfers or ended sessions. Continue mandatory notifications independently.

## Story checkpoints

The two examples per story identify the independent check. The full [acceptance map](tasks.md#acceptance-coverage) remains binding. Only the named pairs have disjoint file scopes within their own story. Each pair waits for its documented predecessor and rejoins before integration.

### US1 · Keep a viable way to sign in

P1 · T003–T010 · 29 primary cases · [FR-001](contracts/interactions.md#fr-001) · [FR-002](contracts/interactions.md#fr-002)

**Independent check** · Change provider requirements during editing. Lock Personal shortly before verification expires and inspect the device deadline. [P27-25](../../openspec/changes/define-mobile-account-controls/specs/mobile-account-controls/spec.md#scenario-p27-25-keep-the-last-approved-sign-in-route) → T005 · [P28-15](../../openspec/changes/define-mobile-account-controls/specs/mobile-account-controls/spec.md#scenario-p28-15-lock-without-resetting-verification) → T008

**SC-001** · A lock or a background check adds zero seconds to device readiness. No unverified method displaces the last approved method.

**Order** · After T004, T005 and T006 may proceed together. Finish with T010.

### US2 · Investigate a private alert and end selected sessions

P2 · T011–T015 · 22 primary cases · [FR-003](contracts/interactions.md#fr-003) · [FR-004](contracts/interactions.md#fr-004)

**Independent check** · Resolve three selected sessions while a fourth appears. Open an old alert after switching accounts. [P29-10](../../openspec/changes/define-mobile-account-controls/specs/mobile-account-controls/spec.md#scenario-p29-10-resolve-a-disconnected-sign-out) → T012 · [P30-11](../../openspec/changes/define-mobile-account-controls/specs/mobile-account-controls/spec.md#scenario-p30-11-follow-a-stale-private-alert) → T014

**SC-002** · Three selected sessions have three separate results. No fourth session or device registration ends through that decision.

**Order** · After T011, T012 and T013 may proceed together. Finish with T015.

### US3 · Decide whether to close the account

P3 · T016–T020 · 11 primary cases · [FR-001](contracts/interactions.md#fr-001)

**Independent check** · Compare an unknown retention condition with an unavailable optional export. Revisit the checklist without confirming closure. [P27-20](../../openspec/changes/define-mobile-account-controls/specs/mobile-account-controls/spec.md#scenario-p27-20-require-an-applicable-retention-schedule) → T019 · [P27-24](../../openspec/changes/define-mobile-account-controls/specs/mobile-account-controls/spec.md#scenario-p27-24-decline-an-unavailable-export) → T017

**SC-003** · Zero accounts close with unresolved ownership or retention obligations. Export alone never closes an account.

**Order** · After T016, T017 and T018 may proceed together. Finish with T020.

## Evidence boundary

Record per-session outcomes, remaining method count, account blockers and generic delivery counts by opaque site. Preserve an unknown fourth session independently. Retain no site, email address or login in public evidence.

The [quickstart](quickstart.md) defines the planned walkthrough. Associate future results with the exact revision, scenario, supported client, expected and observed disposition, and any missing evidence. Separate synthetic checks from platform and physical evidence. A pending reply remains unknown until the original owner resolves it.

## File review

Compared with the local openPass code reference `c3ac81fc7463`. Present means a path exists in that snapshot. Proposed means it is absent there. Neither establishes behavior.

**26 source paths** · 12 present · 14 proposed · 13 shared across features. **15 planned test files** · 4 used by several tasks. No listed test path exists in this reference.

The final selector covers the planned filenames on paper. Preserve the individual checks and separate build requirements. No command was run against product code.

| Code-relative source | Reference | Tasks | Feature order |
| --- | --- | --- | --- |
| `src/human-vault/mobile/account-controls/account-context.ts` | Proposed | T001 | 009 |
| `src/human-vault/mobile/account-controls/review-version.ts` | Proposed | T002 | 009 |
| `src/human-vault/account-devices.ts` | Present | T002, T005, T008, T009, T012 | 004 → 009 → 010 |
| `src/human-vault/mobile/account-controls/account-policy.ts` | Proposed | T003 | 009 |
| `src/human-vault/mobile/account-controls/device-and-session.ts` | Proposed | T004 | 009 |
| `src/human-vault/sign-in.ts` | Present | T005 | 004 → 009 |
| `src/human-vault/web/account-devices.mjs` | Present | T006, T021 | 009 → 010 |
| `src/human-vault/mobile/account-controls/account-preferences.ts` | Proposed | T007 | 009 |
| `src/human-vault/trusted-devices.ts` | Present | T008 | 004 → 009 → 010 |
| `src/human-vault/mobile/account-controls/device-results.ts` | Proposed | T009 | 009 |
| `src/human-vault/server.ts` | Present | T010, T015, T020 | 004 → 005 → 006 → 007 → 008 → 009 → 010 → 011 → 012 → 013 |
| `src/human-vault/web/vault.mjs` | Present | T010, T015, T020 | 004 → 005 → 006 → 007 → 008 → 009 → 010 → 011 → 012 → 013 |
| `src/human-vault/web/device-status.mjs` | Present | T010 | 004 → 009 |
| `src/human-vault/mobile/account-controls/private-alert.ts` | Proposed | T011 | 009 |
| `src/human-vault/mobile/account-controls/activity.ts` | Proposed | T012 | 009 |
| `src/human-vault/web/private-inbox.mjs` | Proposed | T013 | 009 → 012 |
| `src/human-vault/mobile/account-controls/private-events.ts` | Proposed | T014 | 009 |
| `src/human-vault/web/vault-sign-out.mjs` | Present | T015, T020, T021 | 009 → 010 |
| `src/human-vault/mobile/account-controls/deletion-review.ts` | Proposed | T016 | 009 |
| `src/human-vault/mobile/account-controls/exit-inventory.ts` | Proposed | T017 | 009 |
| `src/human-vault/families.ts` | Present | T017 | 009 → 011 |
| `src/human-vault/organizations.ts` | Present | T017 | 009 → 011 |
| `src/human-vault/web/close-account.mjs` | Proposed | T018 | 009 |
| `src/human-vault/mobile/account-controls/close-account.ts` | Proposed | T019 | 009 |
| `src/human-vault/store.ts` | Present | T019 | 004 → 005 → 006 → 007 → 008 → 009 → 010 → 012 |
| `src/human-vault/web/vault-lock.mjs` | Present | T021 | 004 → 005 → 006 → 007 → 008 → 009 → 010 → 011 → 012 → 013 |

### Planned test ownership

| Approved test path | Tasks | Primary cases |
| --- | --- | --- |
| `tests/acceptance/mobile/account-controls/setup.test.ts` | T001 | 0 |
| `tests/acceptance/mobile/account-controls/foundation.test.ts` | T002 | 0 |
| `tests/acceptance/mobile/account-controls/us1-records.test.ts` | T003, T004 | 0 |
| `tests/acceptance/mobile/account-controls/us1-rules.test.ts` | T005, T007, T008, T009 | 29 |
| `tests/browser/mobile/account-controls/us1-view.mjs` | T006 | 0 |
| `tests/browser/mobile/account-controls/us1-flow.mjs` | T010 | 0 |
| `tests/acceptance/mobile/account-controls/us2-records.test.ts` | T011 | 0 |
| `tests/acceptance/mobile/account-controls/us2-rules.test.ts` | T012, T014 | 22 |
| `tests/browser/mobile/account-controls/us2-view.mjs` | T013 | 0 |
| `tests/browser/mobile/account-controls/us2-flow.mjs` | T015 | 0 |
| `tests/acceptance/mobile/account-controls/us3-records.test.ts` | T016 | 0 |
| `tests/acceptance/mobile/account-controls/us3-rules.test.ts` | T017, T019 | 11 |
| `tests/browser/mobile/account-controls/us3-view.mjs` | T018 | 0 |
| `tests/browser/mobile/account-controls/us3-flow.mjs` | T020 | 0 |
| `tests/browser/mobile/account-controls/finish.mjs` | T021 | 0 |

A zero identifies supporting work such as a record, view or integration check. It does not waive the linked story outcome. The primary case column counts scenario assignments, not completed tests.
