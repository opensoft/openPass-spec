# 007 · Share a login or a vault

**openPass · Step 4 of 14 · Delivery baseline approved by Brett · 2026-12-28 · Design and specification only**

[Combined approval](../../requirements/mobile-delivery-baseline.md) · [Readiness](readiness.md) · [Adopted design](../../openspec/changes/define-mobile-sharing/design.md) · [Plan](plan.md) · [Task coverage](tasks.md#acceptance-coverage)

**Predecessors** · [004](../004-mobile-onboarding/delivery-baseline.md), [005](../005-mobile-vault-items/delivery-baseline.md)

**Approved decisions** · [B01](../../requirements/mobile-delivery-baseline.md#b01) · [B03](../../requirements/mobile-delivery-baseline.md#b03) · [B06](../../requirements/mobile-delivery-baseline.md#b06)

## Distinguish a grant from a mandatory policy condition

The vault owner controls grants. A group can supply an independent path or be a required condition on a managed vault. Evaluate each path under current membership and policy first. Apply the more restrictive role to a direct grant under a mandatory limit. A separate eligible direct Editor grant survives loss of an optional Viewer path.

Compare grant and policy revisions again on confirmation. If the last eligible path disappears, deny online access immediately, clear working state on notice and withhold affected writes until required rotation is confirmed. An independent saved copy and an expiring shared link retain separate outcomes. Pass these same results to 011.

## Comparison sources

`openPass dcdc63b7db1e` · `code c3ac81fc7463` · `spec 448bee7ec0ac`

| Role | Revision | Document and line | Rule |
| --- | --- | --- | --- |
| Spec pin | `openPass-spec@448bee7ec0` | `openspec/changes/expand-openpass-password-manager/specs/password-manager-integrations/spec.md#L231` | Apply group restrictions to direct grants |
| Spec pin | `openPass-spec@448bee7ec0` | `openspec/changes/expand-openpass-password-manager/specs/password-manager-integrations/spec.md#L259` | Apply the latest effective role to an unfinished edit |
| Spec pin | `openPass-spec@448bee7ec0` | `specs/003-employee-custody/spec.md#L20` | FR3 · Separate ordinary grants |

Line numbers refer to the recorded Git objects. The [reference table](../../requirements/mobile-delivery-baseline.md#reference-revisions) distinguishes pinned material, later proposals and separate branches.

## Acceptance impact

| Case | Review point | Contract | Story | Task |
| --- | --- | --- | --- | --- |
| [P18-11](../../openspec/changes/define-mobile-sharing/specs/mobile-sharing/spec.md#scenario-p18-11-order-the-last-view-against-revocation) | Order the last view against revocation | [FR-002](contracts/interactions.md#fr-002) | US1 | [T006](tasks.md#acceptance-coverage) |
| [P19-09](../../openspec/changes/define-mobile-sharing/specs/mobile-sharing/spec.md#scenario-p19-09-confirm-the-independent-copy) | Confirm the independent copy | [FR-003](contracts/interactions.md#fr-003) | US2 | [T012](tasks.md#acceptance-coverage) |
| [P20-11](../../openspec/changes/define-mobile-sharing/specs/mobile-sharing/spec.md#scenario-p20-11-distinguish-direct-and-group-access) | Distinguish direct and group access | [FR-004](contracts/interactions.md#fr-004) | US3 | [T018](tasks.md#acceptance-coverage) |
| [P20-12](../../openspec/changes/define-mobile-sharing/specs/mobile-sharing/spec.md#scenario-p20-12-revoke-the-last-access-path) | Revoke the last access path | [FR-004](contracts/interactions.md#fr-004) | US3 | [T019](tasks.md#acceptance-coverage) |
| [P20-13](../../openspec/changes/define-mobile-sharing/specs/mobile-sharing/spec.md#scenario-p20-13-complete-rotation-before-resuming-writes) | Complete rotation before resuming writes | [FR-004](contracts/interactions.md#fr-004) | US3 | [T019](tasks.md#acceptance-coverage) |

These examples identify where the comparison matters. The [full case list](../../requirements/mobile-delivery/cases.csv) retains all 47 cases for 007-mobile-sharing in their approved stories. All 21 tasks remain open, including the two initial tasks and the final cross-cutting check.

| Story | Scope | Tasks | Cases |
| --- | --- | --- | --- |
| US1 | Close exactly one shared link | T003–T008 | 21 |
| US2 | Save an allowed copy deliberately | T009–T013 | 11 |
| US3 | Change a shared vault role safely | T014–T020 | 15 |

## Planned files

The code pin contains 11 of 22 proposed source paths. The remaining 11 source paths and all 15 test paths are absent. Other mobile features also name 7 of these source paths. The [file list](../../requirements/mobile-delivery/paths.csv) records every task and shared path in order.

| Path | Local tasks | Feature order | Other branches |
| --- | --- | --- | --- |
| `src/human-vault/server.ts` | T008, T013, T020 | 004 → 005 → 006 → 007 → 008 → 009 → 010 → 011 → 012 → 013 | incident, upgrade, employee |
| `src/human-vault/shared-vaults.ts` | T016, T018, T019 | 007 → 011 | incident |
| `src/human-vault/store.ts` | T006, T012 | 004 → 005 → 006 → 007 → 008 → 009 → 010 → 012 | incident, upgrade, employee |
| `src/human-vault/web/shared-page.mjs` | T017, T021 | 007 → 011 | incident, employee |
| `src/human-vault/web/vault-picker.mjs` | T013, T020 | 004 → 006 → 007 → 008 → 010 | employee |
| `src/human-vault/web/vault.mjs` | T008, T020 | 004 → 005 → 006 → 007 → 008 → 009 → 010 → 011 → 012 → 013 | incident, upgrade, employee |

A matching path calls for comparing the eventual file contents before editing. It provides no evidence that a story has shipped or a check has run. Retain the [approved conditions](readiness.md#evidence-from-predecessors) and review any changed input before delivery.
