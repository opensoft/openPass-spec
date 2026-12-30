# 010 · Recover access and limit device exposure

**openPass · 7 of 14 · Readiness design approved by Brett · 2026-12-28**

[Combined decision](../../requirements/mobile-speckit-readiness.md) · [Specification](spec.md) · [Plan](plan.md) · [Tasks](tasks.md) · [Acceptance](acceptance.md) · [Review checklist](checklists/readiness.md)

**Assessment** · Needs 004, 005, 008 and 009. The stories can be reviewed using supplied predecessor evidence. Integration depends on the actual owner results below. Implementation remains deferred.

**Before integration** · This feature introduces the recovery view shared with 011. A helper result is an input to owner recovery only. Require the vault Android build after the final activity change and separate later device evidence.

**Approved decisions** · [R01](../../requirements/mobile-speckit-readiness.md#r01) · [R02](../../requirements/mobile-speckit-readiness.md#r02) · [R05](../../requirements/mobile-speckit-readiness.md#r05) · [R06](../../requirements/mobile-speckit-readiness.md#r06)

**Approved clarifications** · [A06](../../requirements/mobile-speckit-convergence.md#a06)

**Original preview tiers** · 34 MVP · 11 Beta · 9 Future

## First bounded scope

Start with an interrupted kit replacement and a second phone without authority. Establish which kit is current before any discard. Separate vault recovery from enrollment of a device.

Start with T001 and T002, then T003–T010 for US1. Keep T022 as the cross-cutting check after the stories. Use the approved task paths and require a reviewed change for any further revision. The first scope does not promote later tiers.

## Evidence from predecessors

| Required feature | Required input and response to missing evidence |
| --- | --- |
| [004 · Sign in and open Personal](../004-mobile-onboarding/readiness.md) | Verify account, active Personal identity and kit setup checkpoint. Prior device verification supplies no missing owner proof. |
| [005 · Save and use private items](../005-mobile-vault-items/readiness.md) | Apply item and attachment eligibility to the selected snapshot. Do not infer permission from a cached field. |
| [008 · Move and back up Personal](../008-mobile-data-portability/readiness.md) | Identify file purpose before recovery. Redirect a backup to isolated restore. A backup passphrase never satisfies kit proof. |
| [009 · Manage an account and its sessions](../009-mobile-account-controls/readiness.md) | Read registration and session receipts separately. Show unknown remote effects and require explicit new enrollment. |

Apply device removal, travel scope and eligibility before any preview or sync. Preserve permitted edits during ordinary expiry and remove excluded material on receipt. A verified online exit does not renew offline access.

**If a dependency fails** · Fall back to online-only access when clock or storage is unreliable. Preserve eligible encrypted work on expiry without restoring excluded records.

## Story checkpoints

The two examples per story identify the independent check. The full [acceptance map](tasks.md#acceptance-coverage) remains binding. Only the named pairs have disjoint file scopes within their own story. Each pair waits for its documented predecessor and rejoins before integration.

### US1 · Recover the original vault

P1 · T003–T010 · 24 primary cases · [FR-001](contracts/interactions.md#fr-001) · [FR-003](contracts/interactions.md#fr-003)

**Independent check** · Interrupt activation and examine the active kit identifier after sign-in. Attempt recovery with helper approval but no current kit. [P31-03](../../openspec/changes/define-mobile-access-continuity/specs/mobile-access-continuity/spec.md#scenario-p31-03-resolve-uncertainty) → T006 · [P33-10](../../openspec/changes/define-mobile-access-continuity/specs/mobile-access-continuity/spec.md#scenario-p33-10-distinguish-a-lost-factor-from-a-lost-kit) → T008

**SC-001** · Exactly one kit is authoritative after reconciliation. No replacement phone is enrolled merely by recovering Personal.

**Order** · After T005, T006 and T007 may proceed together. Finish with T010.

### US2 · Contain the missing phone

P2 · T011–T014 · 10 primary cases · [FR-002](contracts/interactions.md#fr-002)

**Independent check** · Remove a disconnected phone with a prepared snapshot. Compare confirmed session results, registration and offline exposure. [P32-02](../../openspec/changes/define-mobile-access-continuity/specs/mobile-access-continuity/spec.md#scenario-p32-02-report-partial-containment) → T011 · [P32-10](../../openspec/changes/define-mobile-access-continuity/specs/mobile-access-continuity/spec.md#scenario-p32-10-show-a-disconnected-phone-separately) → T011

**SC-002** · Every confirmed action is distinguishable from outstanding exposure. No unconfirmed wipe is reported.

**Order** · After T010, T011 and T012 may proceed together. Finish with T014.

### US3 · Carry only what is allowed

P3 · T015–T021 · 30 primary cases · [FR-004](contracts/interactions.md#fr-004) · [FR-005](contracts/interactions.md#fr-005)

**Independent check** · Advance a prepared phone through expiry. Reconnect a second prepared phone with an excluded unsent edit. [P34-15](../../openspec/changes/define-mobile-access-continuity/specs/mobile-access-continuity/spec.md#scenario-p34-15-resume-with-unreliable-time) → T016 · [P35-15](../../openspec/changes/define-mobile-access-continuity/specs/mobile-access-continuity/spec.md#scenario-p35-15-receive-a-travel-exclusion-on-reconnect) → T019

**SC-003** · Offline access lasts at most 24 hours from the last authorized refresh or less under policy. A travel exclusion permits zero queued writes from the excluded copy.

**Order** · After T015, T016 and T017 may proceed together. Finish with T021.

## Evidence boundary

Record active kit identity by fictional alias, enrollment result, last authorized refresh, pending edit counts and distinct removal receipts. Keep kit values, owner proofs, device secrets and cache contents private.

The [quickstart](quickstart.md) defines the planned walkthrough. Associate future results with the exact revision, scenario, supported client, expected and observed disposition, and any missing evidence. Separate synthetic checks from platform and physical evidence. A pending reply remains unknown until the original owner resolves it.

### Native scope

| Task | Project | Planned command coverage |
| --- | --- | --- |
| T022 | clients/android-vault | Offline debug build named · [R02](../../requirements/mobile-speckit-readiness.md#r02) |

## File review

Compared with the local openPass code reference `c3ac81fc7463`. Present means a path exists in that snapshot. Proposed means it is absent there. Neither establishes behavior.

**30 source paths** · 20 present · 10 proposed · 16 shared across features. **14 planned test files** · 4 used by several tasks. No listed test path exists in this reference.

The final selector covers the planned filenames on paper. Preserve the individual checks and separate build requirements. No command was run against product code.

| Code-relative source | Reference | Tasks | Feature order |
| --- | --- | --- | --- |
| `src/human-vault/mobile/access-continuity/continuity-context.ts` | Proposed | T001 | 010 |
| `src/human-vault/mobile/access-continuity/resume-policy.ts` | Proposed | T002 | 010 |
| `src/human-vault/recovery.ts` | Present | T002, T006, T008 | 004 → 010 → 011 |
| `src/human-vault/mobile/access-continuity/recovery-kit.ts` | Proposed | T003 | 010 |
| `src/human-vault/mobile/access-continuity/phone-registration.ts` | Proposed | T004 | 010 |
| `src/human-vault/mobile/access-continuity/recovery-attempt.ts` | Proposed | T005 | 010 |
| `src/human-vault/web/crypto.mjs` | Present | T006 | 004 → 006 → 008 → 010 → 013 |
| `src/human-vault/web/recovery-steps.mjs` | Proposed | T007 | 010 → 011 |
| `src/human-vault/recovery-requests.ts` | Present | T008 | 010 → 011 |
| `src/human-vault/account-devices.ts` | Present | T009, T011 | 004 → 009 → 010 |
| `src/human-vault/mobile/access-continuity/replacement.ts` | Proposed | T009 | 010 |
| `src/human-vault/server.ts` | Present | T010, T014, T021 | 004 → 005 → 006 → 007 → 008 → 009 → 010 → 011 → 012 → 013 |
| `src/human-vault/web/vault.mjs` | Present | T010, T021 | 004 → 005 → 006 → 007 → 008 → 009 → 010 → 011 → 012 → 013 |
| `src/human-vault/web/vault-picker.mjs` | Present | T010 | 004 → 006 → 007 → 008 → 010 |
| `src/human-vault/trusted-devices.ts` | Present | T011 | 004 → 009 → 010 |
| `src/human-vault/web/lost-phone.mjs` | Proposed | T012 | 010 |
| `src/human-vault/mobile/access-continuity/containment-results.ts` | Proposed | T013 | 010 |
| `src/human-vault/web/account-devices.mjs` | Present | T014 | 009 → 010 |
| `src/human-vault/web/vault-sign-out.mjs` | Present | T014 | 009 → 010 |
| `src/human-vault/mobile/access-continuity/prepared-copy.ts` | Proposed | T015 | 010 |
| `src/human-vault/web/offline-cache.mjs` | Present | T016, T019 | 010 |
| `src/human-vault/web/device-crypto.mjs` | Present | T016 | 004 → 010 |
| `src/human-vault/web/offline-page.mjs` | Present | T017, T022 | 010 |
| `src/human-vault/web/travel-controls.mjs` | Present | T017, T018 | 010 |
| `src/human-vault/travel.ts` | Present | T018, T019 | 010 |
| `src/human-vault/web/offline-sync.mjs` | Present | T020 | 008 → 010 |
| `src/human-vault/store.ts` | Present | T020 | 004 → 005 → 006 → 007 → 008 → 009 → 010 → 012 |
| `src/human-vault/web/offline-worker.js` | Present | T021, T022 | 010 |
| `src/human-vault/web/vault-lock.mjs` | Present | T022 | 004 → 005 → 006 → 007 → 008 → 009 → 010 → 011 → 012 → 013 |
| `clients/android-vault/src/main/java/one/opensoft/openpass/vault/VaultActivity.java` | Present | T022 | 004 → 010 → 013 |

### Planned test ownership

| Approved test path | Tasks | Primary cases |
| --- | --- | --- |
| `tests/acceptance/mobile/access-continuity/setup.test.ts` | T001 | 0 |
| `tests/acceptance/mobile/access-continuity/foundation.test.ts` | T002 | 0 |
| `tests/acceptance/mobile/access-continuity/us1-records.test.ts` | T003, T004, T005 | 0 |
| `tests/acceptance/mobile/access-continuity/us1-rules.test.ts` | T006, T008, T009 | 24 |
| `tests/browser/mobile/access-continuity/us1-view.mjs` | T007 | 0 |
| `tests/browser/mobile/access-continuity/us1-flow.mjs` | T010 | 0 |
| `tests/acceptance/mobile/access-continuity/us2-rules.test.ts` | T011, T013 | 10 |
| `tests/browser/mobile/access-continuity/us2-view.mjs` | T012 | 0 |
| `tests/browser/mobile/access-continuity/us2-flow.mjs` | T014 | 0 |
| `tests/acceptance/mobile/access-continuity/us3-records.test.ts` | T015 | 0 |
| `tests/acceptance/mobile/access-continuity/us3-rules.test.ts` | T016, T018, T019, T020 | 30 |
| `tests/browser/mobile/access-continuity/us3-view.mjs` | T017 | 0 |
| `tests/browser/mobile/access-continuity/us3-flow.mjs` | T021 | 0 |
| `tests/browser/mobile/access-continuity/finish.mjs` | T022 | 0 |

A zero identifies supporting work such as a record, view or integration check. It does not waive the linked story outcome. The primary case column counts scenario assignments, not completed tests.
