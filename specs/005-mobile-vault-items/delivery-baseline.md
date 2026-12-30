# 005 · Save and use private items

**openPass · Step 2 of 14 · Delivery baseline approved by Brett · 2026-12-28 · Design and specification only**

[Combined approval](../../requirements/mobile-delivery-baseline.md) · [Readiness](readiness.md) · [Adopted design](../../openspec/changes/define-mobile-vault-items/design.md) · [Plan](plan.md) · [Task coverage](tasks.md#acceptance-coverage)

**Predecessors** · [004](../004-mobile-onboarding/delivery-baseline.md)

**Approved decisions** · [B01](../../requirements/mobile-delivery-baseline.md#b01) · [B03](../../requirements/mobile-delivery-baseline.md#b03) · [B06](../../requirements/mobile-delivery-baseline.md#b06)

## Bind each fill to its actual destination

The Chromium toolbar and its picker are now canonical for the extension. Adopt its exact approved HTTPS origin including port and the top-level form boundary for mobile web requests. Keep the native package and current signer check independent. An extension unlock or site association cannot approve native fill. An Employee login stays in its company context.

If the form, caller, selected account or field set changes between review and fill, discard the approval and send nothing. A saved draft is distinct from a successful fill. The Android autofill project has its own build coverage, separate from the vault app in 004 and 010.

## Comparison sources

`openPass dcdc63b7db1e` · `code c3ac81fc7463` · `spec 448bee7ec0ac`

| Role | Revision | Document and line | Rule |
| --- | --- | --- | --- |
| Spec pin | `openPass-spec@448bee7ec0` | `openspec/specs/chromium-vault-interaction/spec.md#L32` | Approved-site save and update offers |
| Spec pin | `openPass-spec@448bee7ec0` | `openspec/specs/chromium-vault-interaction/spec.md#L49` | Field-side saved login picker |
| Spec pin | `openPass-spec@448bee7ec0` | `specs/003-employee-custody/spec.md#L19` | FR2 · Keep Employee online |

Line numbers refer to the recorded Git objects. The [reference table](../../requirements/mobile-delivery-baseline.md#reference-revisions) distinguishes pinned material, later proposals and separate branches.

## Acceptance impact

| Case | Review point | Contract | Story | Task |
| --- | --- | --- | --- | --- |
| [P06-04](../../openspec/changes/define-mobile-vault-items/specs/mobile-vault-items/spec.md#scenario-p06-04-verify-the-website) | Verify the website | [FR-003](contracts/interactions.md#fr-003) | US1 | [T009](tasks.md#acceptance-coverage) |
| [P06-05](../../openspec/changes/define-mobile-vault-items/specs/mobile-vault-items/spec.md#scenario-p06-05-verify-the-android-app) | Verify the Android app | [FR-003](contracts/interactions.md#fr-003) | US1 | [T009](tasks.md#acceptance-coverage) |
| [P06-11](../../openspec/changes/define-mobile-vault-items/specs/mobile-vault-items/spec.md#scenario-p06-11-disambiguate-and-reconcile-writes) | Disambiguate and reconcile writes | [FR-003](contracts/interactions.md#fr-003) | US1 | [T010](tasks.md#acceptance-coverage) |
| [P10-11](../../openspec/changes/define-mobile-vault-items/specs/mobile-vault-items/spec.md#scenario-p10-11-lose-authorization-during-review) | Lose authorization during review | [FR-007](contracts/interactions.md#fr-007) | US3 | [T019](tasks.md#acceptance-coverage) |

These examples identify where the comparison matters. The [full case list](../../requirements/mobile-delivery/cases.csv) retains all 83 cases for 005-mobile-vault-items in their approved stories. All 21 tasks remain open, including the two initial tasks and the final cross-cutting check.

| Story | Scope | Tasks | Cases |
| --- | --- | --- | --- |
| US1 | Save a login and fill it once | T003–T011 | 33 |
| US2 | Keep a note’s private fields private | T012–T015 | 12 |
| US3 | Review a checkout before filling | T016–T020 | 38 |

## Planned files

The code pin contains 13 of 26 proposed source paths. The remaining 13 source paths and all 13 test paths are absent. Other mobile features also name 7 of these source paths. The [file list](../../requirements/mobile-delivery/paths.csv) records every task and shared path in order.

| Path | Local tasks | Feature order | Other branches |
| --- | --- | --- | --- |
| `src/human-vault/server.ts` | T011, T015, T020 | 004 → 005 → 006 → 007 → 008 → 009 → 010 → 011 → 012 → 013 | incident, upgrade, employee |
| `src/human-vault/store.ts` | T002, T006, T010, T014, T018 | 004 → 005 → 006 → 007 → 008 → 009 → 010 → 012 | incident, upgrade, employee |
| `src/human-vault/web/password-generator.mjs` | T008 | 005 → 012 | upgrade |
| `src/human-vault/web/vault.mjs` | T011, T015, T020, T021 | 004 → 005 → 006 → 007 → 008 → 009 → 010 → 011 → 012 → 013 | incident, upgrade, employee |

A matching path calls for comparing the eventual file contents before editing. It provides no evidence that a story has shipped or a check has run. Retain the [approved conditions](readiness.md#evidence-from-predecessors) and review any changed input before delivery.
