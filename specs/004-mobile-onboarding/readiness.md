# 004 · Sign in and open Personal

**openPass · 1 of 14 · Readiness design approved by Brett · 2026-12-28**

[Combined decision](../../requirements/mobile-speckit-readiness.md) · [Specification](spec.md) · [Plan](plan.md) · [Tasks](tasks.md) · [Acceptance](acceptance.md) · [Review checklist](checklists/readiness.md)

**Assessment** · Independent start. The first story has a self-contained design boundary. Implementation remains deferred.

**Before integration** · The mounted code lacks the planned vault modules. Keep registration 3.14 and clock approval 3.16 distinct. Preserve open qualification 3.15 when reconciling the delivery base. The final vault activity change also needs native build evidence.

**Approved decisions** · [R01](../../requirements/mobile-speckit-readiness.md#r01) · [R02](../../requirements/mobile-speckit-readiness.md#r02) · [R05](../../requirements/mobile-speckit-readiness.md#r05) · [R06](../../requirements/mobile-speckit-readiness.md#r06)

**Approved clarifications** · [A01](../../requirements/mobile-speckit-convergence.md#a01) · [A02](../../requirements/mobile-speckit-convergence.md#a02)

**Original preview tiers** · 32 MVP · 5 Beta

## First bounded scope

Start with allowed account methods, one Personal identity and a locked directory. Use a disposable clock and two replies to the same creation. Keep Start empty usable without a wallet or import source.

Start with T001 and T002, then T003–T014 for US1. Keep T022 as the cross-cutting check after the stories. Use the approved task paths and require a reviewed change for any further revision. The first scope does not promote later tiers.

## Evidence from predecessors

No predecessor feature. Start signed out with disposable service responses and a controllable clock. No linked wallet, device enrollment or import is required.

Setup may explain later choices with fictional results. It cannot attest to a created kit, registered phone, imported row or verified account without the owning service. Preserve mandatory policy when a shortcut is unavailable.

**If a dependency fails** · Withhold unavailable shortcuts. Keep passphrase entry and Start empty available when eligible. Reconcile an existing creation before allowing a new attempt.

**Later destinations** · P01.12 → P31.1 (010) · P02.10 → P04.1 (005) · P02.13 → P31.1 (010) · P02.14 → P31.9 (010) · P02.15 → P28.1 (009) · P02.16 → P34.1 (010). Use the [return rules](../../requirements/mobile-speckit-readiness.md#forward-routes) before treating a result as authoritative.

## Story checkpoints

The two examples per story identify the independent check. The full [acceptance map](tasks.md#acceptance-coverage) remains binding. Only the named pairs have disjoint file scopes within their own story. Each pair waits for its documented predecessor and rejoins before integration.

### US1 · Reach Personal without optional services

P1 · T003–T014 · 55 primary cases · [FR-001](contracts/interactions.md#fr-001) · [FR-002](contracts/interactions.md#fr-002) · [FR-003](contracts/interactions.md#fr-003) · [FR-004](contracts/interactions.md#fr-004) · [FR-005](contracts/interactions.md#fr-005) · [FR-006](contracts/interactions.md#fr-006) · [FR-007](contracts/interactions.md#fr-007) · [FR-008](contracts/interactions.md#fr-008) · [FR-009](contracts/interactions.md#fr-009)

**Independent check** · Start signed out, confirm a fictional address and interrupt the creation reply. Compare the original vault identity after returning. [M05-04](../../openspec/changes/define-mobile-onboarding/specs/mobile-onboarding/spec.md#scenario-m05-04-lose-a-creation-response) → T009 · [M08-09](../../openspec/changes/define-mobile-onboarding/specs/mobile-onboarding/spec.md#scenario-m08-09-start-empty) → T012

**SC-001** · Repeating setup after a lost reply leaves one Personal vault and preserves its existing keys and records.

**Order** · After T005, T006 and T007 may proceed together. Finish with T014.

### US2 · Choose a vault independently of phone trust

P2 · T015–T018 · 12 primary cases · [FR-010](contracts/interactions.md#fr-010)

**Independent check** · Use a registered phone with no Personal grant. Compare the shield, row lock and available recovery choices. [M09-03](../../openspec/changes/define-mobile-onboarding/specs/mobile-vault-directory/spec.md#scenario-m09-03-read-the-remaining-time) → T016 · [M09-05](../../openspec/changes/define-mobile-onboarding/specs/mobile-vault-directory/spec.md#scenario-m09-05-unlock-or-cancel) → T016

**SC-002** · A silent check every 15 seconds adds zero time to the three-minute verification period and opens zero vaults.

**Order** · After T015, T016 and T017 may proceed together. Finish with T018.

### US3 · Resume browsing without leaking the last view

P3 · T019–T021 · 12 primary cases · [FR-011](contracts/interactions.md#fr-011)

**Independent check** · Filter a fictional vault, open an item, then lock during a pending search. Compare visible rows before and after. [M10-06](../../openspec/changes/define-mobile-onboarding/specs/mobile-vault-contents/spec.md#scenario-m10-06-combine-filters-and-return) → T019 · [M10-11](../../openspec/changes/define-mobile-onboarding/specs/mobile-vault-contents/spec.md#scenario-m10-11-lock-and-retire-the-view) → T019

**SC-003** · After any lock, zero protected rows, search terms or pending selections remain visible before a new unlock.

**Order** · After T018, T019 and T020 may proceed together. Finish with T021.

## Evidence boundary

Record a fictional creation reference, vault identity and absolute verification deadline. Compare a silent check, an explicit reverify and a late reply. No account address, kit content or live session belongs in the record.

The [quickstart](quickstart.md) defines the planned walkthrough. Associate future results with the exact revision, scenario, supported client, expected and observed disposition, and any missing evidence. Separate synthetic checks from platform and physical evidence. A pending reply remains unknown until the original owner resolves it.

### Native scope

| Task | Project | Planned command coverage |
| --- | --- | --- |
| T010 | clients/android-vault | Offline debug build named |
| T014 | clients/android-vault | Offline debug build named |
| T022 | clients/android-vault | Offline debug build named · [R02](../../requirements/mobile-speckit-readiness.md#r02) |

## File review

Compared with the local openPass code reference `c3ac81fc7463`. Present means a path exists in that snapshot. Proposed means it is absent there. Neither establishes behavior.

**34 source paths** · 23 present · 11 proposed · 16 shared across features. **14 planned test files** · 2 used by several tasks. No listed test path exists in this reference.

The final selector covers the planned filenames on paper. Preserve the individual checks and separate build requirements. No command was run against product code.

| Code-relative source | Reference | Tasks | Feature order |
| --- | --- | --- | --- |
| `src/human-vault/mobile/onboarding/setup-session.ts` | Proposed | T001 | 004 |
| `src/human-vault/mobile/onboarding/checkpoints.ts` | Proposed | T002 | 004 |
| `src/human-vault/personal-registration.ts` | Present | T002, T009 | 004 |
| `src/human-vault/mobile/onboarding/account-attempt.ts` | Proposed | T003 | 004 |
| `src/human-vault/mobile/onboarding/personal-vault.ts` | Proposed | T004 | 004 |
| `src/human-vault/mobile/onboarding/phone-and-recovery-options.ts` | Proposed | T005 | 004 |
| `src/human-vault/sign-in.ts` | Present | T006, T008 | 004 → 009 |
| `src/human-vault/mobile/onboarding/mailbox.ts` | Proposed | T006 | 004 |
| `src/human-vault/web/setup-steps.mjs` | Proposed | T007, T013 | 004 |
| `src/human-vault/sign-in-config.ts` | Present | T008 | 004 |
| `src/human-vault/web/crypto.mjs` | Present | T009 | 004 → 006 → 008 → 010 → 013 |
| `src/human-vault/account-devices.ts` | Present | T010, T016 | 004 → 009 → 010 |
| `src/human-vault/trusted-devices.ts` | Present | T010 | 004 → 009 → 010 |
| `src/human-vault/web/device-crypto.mjs` | Present | T010 | 004 → 010 |
| `clients/android-vault/src/main/java/one/opensoft/openpass/vault/DeviceKeys.java` | Present | T010 | 004 |
| `src/human-vault/recovery.ts` | Present | T011 | 004 → 010 → 011 |
| `src/human-vault/web/setup-kit.mjs` | Proposed | T011 | 004 |
| `src/human-vault/web/migration.mjs` | Present | T012 | 004 → 008 |
| `src/human-vault/web/migration-controls.mjs` | Present | T012 | 004 → 008 |
| `src/human-vault/web/vault-lock.mjs` | Present | T013, T021, T022 | 004 → 005 → 006 → 007 → 008 → 009 → 010 → 011 → 012 → 013 |
| `src/human-vault/server.ts` | Present | T014, T018, T021 | 004 → 005 → 006 → 007 → 008 → 009 → 010 → 011 → 012 → 013 |
| `src/human-vault/web/index.html` | Present | T014 | 004 |
| `src/human-vault/web/vault.mjs` | Present | T014, T018, T021, T022 | 004 → 005 → 006 → 007 → 008 → 009 → 010 → 011 → 012 → 013 |
| `src/human-vault/web/android-return.mjs` | Present | T014 | 004 → 013 |
| `clients/android-vault/src/main/java/one/opensoft/openpass/vault/SignInReturn.java` | Present | T014 | 004 |
| `src/human-vault/mobile/onboarding/directory-view.ts` | Proposed | T015 | 004 |
| `src/human-vault/directory.ts` | Present | T016 | 004 |
| `src/human-vault/web/vault-picker.mjs` | Present | T017 | 004 → 006 → 007 → 008 → 010 |
| `src/human-vault/web/device-controls.mjs` | Present | T018 | 004 |
| `src/human-vault/store.ts` | Present | T019 | 004 → 005 → 006 → 007 → 008 → 009 → 010 → 012 |
| `src/human-vault/mobile/onboarding/contents.ts` | Proposed | T019 | 004 |
| `src/human-vault/web/quick-access.mjs` | Proposed | T020 | 004 |
| `src/human-vault/web/device-status.mjs` | Present | T022 | 004 → 009 |
| `clients/android-vault/src/main/java/one/opensoft/openpass/vault/VaultActivity.java` | Present | T022 | 004 → 010 → 013 |

### Planned test ownership

| Approved test path | Tasks | Primary cases |
| --- | --- | --- |
| `tests/acceptance/mobile/onboarding/setup.test.ts` | T001 | 0 |
| `tests/acceptance/mobile/onboarding/foundation.test.ts` | T002 | 0 |
| `tests/acceptance/mobile/onboarding/us1-records.test.ts` | T003, T004, T005 | 0 |
| `tests/acceptance/mobile/onboarding/us1-rules.test.ts` | T006, T008, T009, T010, T011, T012, T013 | 55 |
| `tests/browser/mobile/onboarding/us1-view.mjs` | T007 | 0 |
| `tests/browser/mobile/onboarding/us1-flow.mjs` | T014 | 0 |
| `tests/acceptance/mobile/onboarding/us2-records.test.ts` | T015 | 0 |
| `tests/acceptance/mobile/onboarding/us2-rules.test.ts` | T016 | 12 |
| `tests/browser/mobile/onboarding/us2-view.mjs` | T017 | 0 |
| `tests/browser/mobile/onboarding/us2-flow.mjs` | T018 | 0 |
| `tests/acceptance/mobile/onboarding/us3-rules.test.ts` | T019 | 12 |
| `tests/browser/mobile/onboarding/us3-view.mjs` | T020 | 0 |
| `tests/browser/mobile/onboarding/us3-flow.mjs` | T021 | 0 |
| `tests/browser/mobile/onboarding/finish.mjs` | T022 | 0 |

A zero identifies supporting work such as a record, view or integration check. It does not waive the linked story outcome. The primary case column counts scenario assignments, not completed tests.
