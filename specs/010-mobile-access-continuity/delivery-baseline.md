# 010 · Recover access and limit device exposure

**openPass · Step 7 of 14 · Delivery baseline approved by Brett · 2026-12-28 · Design and specification only**

[Combined approval](../../requirements/mobile-delivery-baseline.md) · [Readiness](readiness.md) · [Adopted design](../../openspec/changes/define-mobile-access-continuity/design.md) · [Plan](plan.md) · [Task coverage](tasks.md#acceptance-coverage)

**Predecessors** · [004](../004-mobile-onboarding/delivery-baseline.md), [005](../005-mobile-vault-items/delivery-baseline.md), [008](../008-mobile-data-portability/delivery-baseline.md), [009](../009-mobile-account-controls/delivery-baseline.md)

**Approved decisions** · [B01](../../requirements/mobile-delivery-baseline.md#b01) · [B03](../../requirements/mobile-delivery-baseline.md#b03) · [B06](../../requirements/mobile-delivery-baseline.md#b06)

## Apply the tightest current travel and recovery limits

The managed travel switch and the user’s travel choice have independent owners. A Personal offline allowance cannot override a managed exclusion. Feature 003 keeps Employee online with company custody. A Personal kit, helper response or enrolled phone cannot stand in for that authority.

At reconnect check current restrictions before sending queued work. Excluded records stay unavailable even with time left on the offline copy. The original limit is 24 hours from the last authorized refresh or less under policy. Confirm kit activation and device enrollment separately. Never report a remote wipe on request alone.

## Comparison sources

`openPass dcdc63b7db1e` · `code c3ac81fc7463` · `spec 448bee7ec0ac`

| Role | Revision | Document and line | Rule |
| --- | --- | --- | --- |
| Spec pin | `openPass-spec@448bee7ec0` | `openspec/changes/expand-openpass-password-manager/specs/password-manager-integrations/spec.md#L300` | Activate or release managed travel |
| Spec pin | `openPass-spec@448bee7ec0` | `specs/003-employee-custody/spec.md#L19` | FR2 · Keep Employee online |
| Spec pin | `openPass-spec@448bee7ec0` | `openspec/changes/expand-openpass-password-manager/specs/human-password-vault/spec.md#L593` | Exclude and restore a personal vault |

Line numbers refer to the recorded Git objects. The [reference table](../../requirements/mobile-delivery-baseline.md#reference-revisions) distinguishes pinned material, later proposals and separate branches.

## Acceptance impact

| Case | Review point | Contract | Story | Task |
| --- | --- | --- | --- | --- |
| [P31-12](../../openspec/changes/define-mobile-access-continuity/specs/mobile-access-continuity/spec.md#scenario-p31-12-review-and-commit-recovery-once) | Review and commit recovery once | [FR-001](contracts/interactions.md#fr-001) | US1 | [T008](tasks.md#acceptance-coverage) |
| [P34-11](../../openspec/changes/define-mobile-access-continuity/specs/mobile-access-continuity/spec.md#scenario-p34-11-recheck-access-before-sending) | Recheck access before sending | [FR-004](contracts/interactions.md#fr-004) | US3 | [T020](tasks.md#acceptance-coverage) |
| [P35-05](../../openspec/changes/define-mobile-access-continuity/specs/mobile-access-continuity/spec.md#scenario-p35-05-respect-managed-restrictions) | Respect managed restrictions | [FR-005](contracts/interactions.md#fr-005) | US3 | [T018](tasks.md#acceptance-coverage) |
| [P35-15](../../openspec/changes/define-mobile-access-continuity/specs/mobile-access-continuity/spec.md#scenario-p35-15-receive-a-travel-exclusion-on-reconnect) | Receive a travel exclusion on reconnect | [FR-005](contracts/interactions.md#fr-005) | US3 | [T019](tasks.md#acceptance-coverage) |

These examples identify where the comparison matters. The [full case list](../../requirements/mobile-delivery/cases.csv) retains all 64 cases for 010-mobile-access-continuity in their approved stories. All 22 tasks remain open, including the two initial tasks and the final cross-cutting check.

| Story | Scope | Tasks | Cases |
| --- | --- | --- | --- |
| US1 | Recover the original vault | T003–T010 | 24 |
| US2 | Contain the missing phone | T011–T014 | 10 |
| US3 | Carry only what is allowed | T015–T021 | 30 |

## Planned files

The code pin contains 20 of 30 proposed source paths. The remaining 10 source paths and all 14 test paths are absent. Other mobile features also name 16 of these source paths. The [file list](../../requirements/mobile-delivery/paths.csv) records every task and shared path in order.

| Path | Local tasks | Feature order | Other branches |
| --- | --- | --- | --- |
| `clients/android-vault/src/main/java/one/opensoft/openpass/vault/VaultActivity.java` | T022 | 004 → 010 → 013 | incident |
| `src/human-vault/server.ts` | T010, T014, T021 | 004 → 005 → 006 → 007 → 008 → 009 → 010 → 011 → 012 → 013 | incident, upgrade, employee |
| `src/human-vault/store.ts` | T020 | 004 → 005 → 006 → 007 → 008 → 009 → 010 → 012 | incident, upgrade, employee |
| `src/human-vault/web/crypto.mjs` | T006 | 004 → 006 → 008 → 010 → 013 | incident, upgrade, employee |
| `src/human-vault/web/offline-worker.js` | T021, T022 | 010 | incident |
| `src/human-vault/web/vault-picker.mjs` | T010 | 004 → 006 → 007 → 008 → 010 | employee |
| `src/human-vault/web/vault.mjs` | T010, T021 | 004 → 005 → 006 → 007 → 008 → 009 → 010 → 011 → 012 → 013 | incident, upgrade, employee |

A matching path calls for comparing the eventual file contents before editing. It provides no evidence that a story has shipped or a check has run. Retain the [approved conditions](readiness.md#evidence-from-predecessors) and review any changed input before delivery.
