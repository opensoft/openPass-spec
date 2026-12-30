# 013 · Connect passkey and agent sign-ins

**openPass · Step 14 of 14 · Delivery baseline approved by Brett · 2026-12-28 · Design and specification only**

[Combined approval](../../requirements/mobile-delivery-baseline.md) · [Readiness](readiness.md) · [Adopted design](../../openspec/changes/define-mobile-wallet-handoffs/design.md) · [Plan](plan.md) · [Task coverage](tasks.md#acceptance-coverage)

**Predecessors** · [004](../004-mobile-onboarding/delivery-baseline.md), [005](../005-mobile-vault-items/delivery-baseline.md), [009](../009-mobile-account-controls/delivery-baseline.md), openWallet 026, openWallet 027, openWallet 028, openWallet 029

**Approved decisions** · [B01](../../requirements/mobile-delivery-baseline.md#b01) · [B05](../../requirements/mobile-delivery-baseline.md#b05) · [B06](../../requirements/mobile-delivery-baseline.md#b06)

## Keep both cross-product paths independently unavailable until proved

For X01 require compatible versioned lookup fixtures on both sides. The result lasts at most 60 seconds. Distinguish a verified negative from unavailable, expired or selection required. Obtain separate wallet consent to link. Bind a ceremony to the original caller and site. A changed caller receives no result or fallback password. Standalone use remains available.

For X02 recheck wallet holder, chain, issuer, tenant, earliest expiry and holds alongside openPass approval of the exact enrolled operation. Revocation before admission prevents dispatch. After admission reconcile at most one debit and one bounded outcome without repeating dispatch. Keep downstream sign-out unconfirmed until evidence arrives. No X01 result substitutes for either authority.

## Comparison sources

`openPass dcdc63b7db1e` · `code c3ac81fc7463` · `spec 448bee7ec0ac`

The companion wallet comparison uses `openWallet 8be8a2a6af12` · `code 6fb72ed4c820` · `spec 878293fb3ed8`. Review X01 and X02 independently after the other thirteen assessments.

| Role | Revision | Document and line | Rule |
| --- | --- | --- | --- |
| Spec pin | `openPass-spec@448bee7ec0` | `openspec/changes/show-openwallet-passkey-availability/specs/openpass-login-passkey-availability/spec.md#L7` | Per-login passkey availability |
| Wallet proposal | `openWallet-spec@f32c695d6c` | `openspec/changes/add-openwallet-passkey-provider/specs/openwallet-passkey-handoff-contract/spec.md#L7` | Versioned account-bound passkey reference |
| Wallet proposal | `openWallet-spec@f32c695d6c` | `openspec/changes/add-openwallet-passkey-lookup/specs/openwallet-passkey-lookup/spec.md#L7` | Scoped wallet passkey lookup |
| Spec pin | `openPass-spec@448bee7ec0` | `openspec/specs/agent-credential-broker/spec.md#L9` | Exact agent authorization |
| Spec pin | `openWallet-spec@878293fb3e` | `openspec/specs/openxwallet/spec.md#L137` | Every exercise is key-attributed |

Line numbers refer to the recorded Git objects. The [reference table](../../requirements/mobile-delivery-baseline.md#reference-revisions) distinguishes pinned material, later proposals and separate branches.

## Acceptance impact

| Case | Review point | Contract | Story | Task |
| --- | --- | --- | --- | --- |
| [X01-06](../../openspec/changes/define-mobile-wallet-handoffs/specs/mobile-wallet-handoffs/spec.md#scenario-x01-06-connect-the-chosen-accounts) | Connect the chosen accounts | [FR-001](contracts/interactions.md#fr-001) | US1 | [T005](tasks.md#acceptance-coverage) |
| [X01-14](../../openspec/changes/define-mobile-wallet-handoffs/specs/mobile-wallet-handoffs/spec.md#scenario-x01-14-reject-a-switched-caller) | Reject a switched caller | [FR-001](contracts/interactions.md#fr-001) | US2 | [T010](tasks.md#acceptance-coverage) |
| [X02-07](../../openspec/changes/define-mobile-wallet-handoffs/specs/mobile-wallet-handoffs/spec.md#scenario-x02-07-require-both-decisions) | Require both decisions | [FR-002](contracts/interactions.md#fr-002) | US3 | [T017](tasks.md#acceptance-coverage) |
| [X02-10](../../openspec/changes/define-mobile-wallet-handoffs/specs/mobile-wallet-handoffs/spec.md#scenario-x02-10-withdraw-an-active-sign-in) | Withdraw an active sign-in | [FR-002](contracts/interactions.md#fr-002) | US4 | [T019](tasks.md#acceptance-coverage) |
| [X02-13](../../openspec/changes/define-mobile-wallet-handoffs/specs/mobile-wallet-handoffs/spec.md#scenario-x02-13-reconcile-a-revoked-operation) | Reconcile a revoked operation | [FR-002](contracts/interactions.md#fr-002) | US4 | [T019](tasks.md#acceptance-coverage) |

These examples identify where the comparison matters. The [full case list](../../requirements/mobile-delivery/cases.csv) retains all 27 cases for 013-mobile-wallet-handoffs in their approved stories. All 22 tasks remain open, including the two initial tasks and the final cross-cutting check.

| Story | Scope | Tasks | Cases |
| --- | --- | --- | --- |
| US1 | Check before linking a passkey | T003–T008 | 10 |
| US2 | Return only to the original requester | T009–T012 | 4 |
| US3 | Authorize a single enrolled agent operation | T013–T018 | 8 |
| US4 | Account for a revocation in flight | T019–T021 | 5 |

## Planned files

The code pin contains 16 of 26 proposed source paths. The remaining 10 source paths and all 18 test paths are absent. Other mobile features also name 7 of these source paths. The [file list](../../requirements/mobile-delivery/paths.csv) records every task and shared path in order.

| Path | Local tasks | Feature order | Other branches |
| --- | --- | --- | --- |
| `clients/android-vault/src/main/java/one/opensoft/openpass/vault/VaultActivity.java` | T012 | 004 → 010 → 013 | incident |
| `src/human-vault/server.ts` | T008, T012, T018, T021 | 004 → 005 → 006 → 007 → 008 → 009 → 010 → 011 → 012 → 013 | incident, upgrade, employee |
| `src/human-vault/web/crypto.mjs` | T007 | 004 → 006 → 008 → 010 → 013 | incident, upgrade, employee |
| `src/human-vault/web/vault.mjs` | T008, T012, T018 | 004 → 005 → 006 → 007 → 008 → 009 → 010 → 011 → 012 → 013 | incident, upgrade, employee |

A matching path calls for comparing the eventual file contents before editing. It provides no evidence that a story has shipped or a check has run. Retain the [approved conditions](readiness.md#evidence-from-predecessors) and review any changed input before delivery.
