# 004 · Sign in and open Personal

**openPass · Step 1 of 14 · Delivery baseline approved by Brett · 2026-12-28 · Design and specification only**

[Combined approval](../../requirements/mobile-delivery-baseline.md) · [Readiness](readiness.md) · [Adopted design](../../openspec/changes/define-mobile-onboarding/design.md) · [Plan](plan.md) · [Task coverage](tasks.md#acceptance-coverage)

**Predecessors** · Independent start

**Approved decisions** · [B01](../../requirements/mobile-delivery-baseline.md#b01) · [B02](../../requirements/mobile-delivery-baseline.md#b02) · [B04](../../requirements/mobile-delivery-baseline.md#b04) · [B06](../../requirements/mobile-delivery-baseline.md#b06)

## Keep admission, device verification and vault unlock separate

A03 returns a failed Android sign-in to the initiating app. A matched browser attempt can restart there. Neither failure issues a new session or return code. A04 invalidates a pre-activation attempt even if the account is later reactivated. A06 adds an explicit same-origin registration route on the enabled primary provider. Retries resolve to the same Personal tenant. Ordinary sign-in, email discovery and registration alone confer no vault authority.

At 144 seconds the warning starts. A silent check that arrives after 180 seconds cannot revive readiness. Lock drops decrypted content immediately and preserves only a still-current deadline. Only a successful deliberate Reverify before expiry can restart it. Keep the original creation identity on a lost reply and allow Start empty without a wallet.

## Comparison sources

`openPass dcdc63b7db1e` · `code c3ac81fc7463` · `spec 448bee7ec0ac`

| Role | Revision | Document and line | Rule |
| --- | --- | --- | --- |
| Spec pin | `openPass-spec@448bee7ec0` | `openspec/changes/expand-openpass-password-manager/specs/password-manager-integrations/spec.md#L173` | Retry sign-in from the initiating client |
| Spec pin | `openPass-spec@448bee7ec0` | `openspec/changes/expand-openpass-password-manager/specs/password-manager-integrations/spec.md#L144` | Finish a pending sign-in across a directory change |
| Spec pin | `openPass-spec@448bee7ec0` | `openspec/changes/expand-openpass-password-manager/specs/password-manager-integrations/spec.md#L102` | Register an isolated Personal account through the primary provider |
| Spec pin | `openPass-spec@448bee7ec0` | `openspec/changes/expand-openpass-password-manager/specs/human-password-vault/spec.md#L417` | Verify while Personal stays locked |

Line numbers refer to the recorded Git objects. The [reference table](../../requirements/mobile-delivery-baseline.md#reference-revisions) distinguishes pinned material, later proposals and separate branches.

## Acceptance impact

| Case | Review point | Contract | Story | Task |
| --- | --- | --- | --- | --- |
| [M04-05](../../openspec/changes/define-mobile-onboarding/specs/mobile-onboarding/spec.md#scenario-m04-05-handle-provider-failure) | Handle provider failure | [FR-004](contracts/interactions.md#fr-004) | US1 | [T008](tasks.md#acceptance-coverage) |
| [M05-04](../../openspec/changes/define-mobile-onboarding/specs/mobile-onboarding/spec.md#scenario-m05-04-lose-a-creation-response) | Lose a creation response | [FR-005](contracts/interactions.md#fr-005) | US1 | [T009](tasks.md#acceptance-coverage) |
| [M06-06](../../openspec/changes/define-mobile-onboarding/specs/mobile-onboarding/spec.md#scenario-m06-06-separate-the-display-and-authorization-clocks) | Separate the display and authorization clocks | [FR-006](contracts/interactions.md#fr-006) | US1 | [T010](tasks.md#acceptance-coverage) |
| [M06-07](../../openspec/changes/define-mobile-onboarding/specs/mobile-onboarding/spec.md#scenario-m06-07-lock-independently-of-verification) | Lock independently of verification | [FR-006](contracts/interactions.md#fr-006) | US1 | [T010](tasks.md#acceptance-coverage) |
| [M06-09](../../openspec/changes/define-mobile-onboarding/specs/mobile-onboarding/spec.md#scenario-m06-09-expire-a-verification-during-a-silent-check) | Expire a verification during a silent check | [FR-006](contracts/interactions.md#fr-006) | US1 | [T010](tasks.md#acceptance-coverage) |

These examples identify where the comparison matters. The [full case list](../../requirements/mobile-delivery/cases.csv) retains all 79 cases for 004-mobile-onboarding in their approved stories. All 22 tasks remain open, including the two initial tasks and the final cross-cutting check.

| Story | Scope | Tasks | Cases |
| --- | --- | --- | --- |
| US1 | Reach Personal without optional services | T003–T014 | 55 |
| US2 | Choose a vault independently of phone trust | T015–T018 | 12 |
| US3 | Resume browsing without leaking the last view | T019–T021 | 12 |

## Planned files

The code pin contains 23 of 34 proposed source paths. The remaining 11 source paths and all 14 test paths are absent. Other mobile features also name 16 of these source paths. The [file list](../../requirements/mobile-delivery/paths.csv) records every task and shared path in order.

| Path | Local tasks | Feature order | Other branches |
| --- | --- | --- | --- |
| `clients/android-vault/src/main/java/one/opensoft/openpass/vault/VaultActivity.java` | T022 | 004 → 010 → 013 | incident |
| `src/human-vault/server.ts` | T014, T018, T021 | 004 → 005 → 006 → 007 → 008 → 009 → 010 → 011 → 012 → 013 | incident, upgrade, employee |
| `src/human-vault/store.ts` | T019 | 004 → 005 → 006 → 007 → 008 → 009 → 010 → 012 | incident, upgrade, employee |
| `src/human-vault/web/crypto.mjs` | T009 | 004 → 006 → 008 → 010 → 013 | incident, upgrade, employee |
| `src/human-vault/web/index.html` | T014 | 004 | incident, upgrade |
| `src/human-vault/web/vault-picker.mjs` | T017 | 004 → 006 → 007 → 008 → 010 | employee |
| `src/human-vault/web/vault.mjs` | T014, T018, T021, T022 | 004 → 005 → 006 → 007 → 008 → 009 → 010 → 011 → 012 → 013 | incident, upgrade, employee |

A matching path calls for comparing the eventual file contents before editing. It provides no evidence that a story has shipped or a check has run. Retain the [approved conditions](readiness.md#evidence-from-predecessors) and review any changed input before delivery.
