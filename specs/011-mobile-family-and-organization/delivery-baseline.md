# 011 · Manage membership, succession and recovery

**openPass · Step 8 of 14 · Delivery baseline approved by Brett · 2026-12-28 · Design and specification only**

[Combined approval](../../requirements/mobile-delivery-baseline.md) · [Readiness](readiness.md) · [Adopted design](../../openspec/changes/define-mobile-family-and-organization/design.md) · [Plan](plan.md) · [Task coverage](tasks.md#acceptance-coverage)

**Predecessors** · [007](../007-mobile-sharing/delivery-baseline.md), [009](../009-mobile-account-controls/delivery-baseline.md), [010](../010-mobile-access-continuity/delivery-baseline.md)

**Approved decisions** · [B01](../../requirements/mobile-delivery-baseline.md#b01) · [B03](../../requirements/mobile-delivery-baseline.md#b03) · [B06](../../requirements/mobile-delivery-baseline.md#b06)

## Preserve management succession without changing custody

A verified domain can suggest a request after sign-in. Neither a matching email nor A06 pairing enrolls the person. Removing Jamie Reed from Design team ends the optional Viewer path. The independent eligible Editor grant to Northstar studio survives. If membership is mandatory, show the restricted result from 007 instead. Ordinary administration and feature 003 Super Admin recovery remain separate.

Keep one owner until independently verified successor acceptance. The outgoing owner becomes a household Member or ordinary company Admin. On expiry or conflicting membership, keep the original roles. Preserve item grants and vault ownership. Household or company handoff gives no assisted recovery approval or emergency viewing entitlement.

## Comparison sources

`openPass dcdc63b7db1e` · `code c3ac81fc7463` · `spec 448bee7ec0ac`

| Role | Revision | Document and line | Rule |
| --- | --- | --- | --- |
| Spec pin | `openPass-spec@448bee7ec0` | `openspec/changes/expand-openpass-password-manager/specs/password-manager-integrations/spec.md#L231` | Apply group restrictions to direct grants |
| Spec pin | `openPass-spec@448bee7ec0` | `openspec/changes/expand-openpass-password-manager/specs/password-manager-integrations/spec.md#L93` | Pair work and personal accounts without an administrator mapping |
| Spec pin | `openPass-spec@448bee7ec0` | `specs/003-employee-custody/spec.md#L10` | US2 · Recovery |
| Spec pin | `openPass-spec@448bee7ec0` | `specs/003-employee-custody/spec.md#L13` | US3 · Transfer and departure |

Line numbers refer to the recorded Git objects. The [reference table](../../requirements/mobile-delivery-baseline.md#reference-revisions) distinguishes pinned material, later proposals and separate branches.

## Acceptance impact

| Case | Review point | Contract | Story | Task |
| --- | --- | --- | --- | --- |
| [P38-10](../../openspec/changes/define-mobile-family-and-organization/specs/mobile-family-and-organization/spec.md#scenario-p38-10-offer-optional-discovery-after-sign-in) | Offer optional discovery after sign-in | [FR-001](contracts/interactions.md#fr-001) | US1 | [T007](tasks.md#acceptance-coverage) |
| [P38-12](../../openspec/changes/define-mobile-family-and-organization/specs/mobile-family-and-organization/spec.md#scenario-p38-12-compare-effective-group-permissions) | Compare effective group permissions | [FR-001](contracts/interactions.md#fr-001) | US1 | [T008](tasks.md#acceptance-coverage) |
| [P38-13](../../openspec/changes/define-mobile-family-and-organization/specs/mobile-family-and-organization/spec.md#scenario-p38-13-remove-the-final-group-path) | Remove the final group path | [FR-001](contracts/interactions.md#fr-001) | US1 | [T008](tasks.md#acceptance-coverage) |
| [P38-16](../../openspec/changes/define-mobile-family-and-organization/specs/mobile-family-and-organization/spec.md#scenario-p38-16-verify-the-intended-successor-independently) | Verify the intended successor independently | [FR-001](contracts/interactions.md#fr-001) | US2 | [T011](tasks.md#acceptance-coverage) |
| [P39-11](../../openspec/changes/define-mobile-family-and-organization/specs/mobile-family-and-organization/spec.md#scenario-p39-11-refuse-a-plan-without-enough-approvers) | Refuse a plan without enough approvers | [FR-002](contracts/interactions.md#fr-002) | US3 | [T016](tasks.md#acceptance-coverage) |
| [P40-12](../../openspec/changes/define-mobile-family-and-organization/specs/mobile-family-and-organization/spec.md#scenario-p40-12-set-both-service-deadlines) | Set both service deadlines | [FR-003](contracts/interactions.md#fr-003) | US4 | [T021](tasks.md#acceptance-coverage) |

These examples identify where the comparison matters. The [full case list](../../requirements/mobile-delivery/cases.csv) retains all 49 cases for 011-mobile-family-and-organization in their approved stories. All 25 tasks remain open, including the two initial tasks and the final cross-cutting check.

| Story | Scope | Tasks | Cases |
| --- | --- | --- | --- |
| US1 | Understand what membership grants | T003–T009 | 15 |
| US2 | Hand over management without losing coverage | T010–T014 | 7 |
| US3 | Add independent recovery approval | T015–T019 | 13 |
| US4 | Release temporary viewing only when due | T020–T024 | 14 |

## Planned files

The code pin contains 14 of 31 proposed source paths. The remaining 17 source paths and all 19 test paths are absent. Other mobile features also name 10 of these source paths. The [file list](../../requirements/mobile-delivery/paths.csv) records every task and shared path in order.

| Path | Local tasks | Feature order | Other branches |
| --- | --- | --- | --- |
| `src/human-vault/employee.ts` | T013 | 011 | incident, employee |
| `src/human-vault/server.ts` | T009, T014, T019, T024 | 004 → 005 → 006 → 007 → 008 → 009 → 010 → 011 → 012 → 013 | incident, upgrade, employee |
| `src/human-vault/shared-vaults.ts` | T008 | 007 → 011 | incident |
| `src/human-vault/web/shared-page.mjs` | T009 | 007 → 011 | incident, employee |
| `src/human-vault/web/vault.mjs` | T009, T024 | 004 → 005 → 006 → 007 → 008 → 009 → 010 → 011 → 012 → 013 | incident, upgrade, employee |

A matching path calls for comparing the eventual file contents before editing. It provides no evidence that a story has shipped or a check has run. Retain the [approved conditions](readiness.md#evidence-from-predecessors) and review any changed input before delivery.
