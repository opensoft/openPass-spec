# 008 · Move and back up Personal

**openPass · Step 5 of 14 · Delivery baseline approved by Brett · 2026-12-28 · Design and specification only**

[Combined approval](../../requirements/mobile-delivery-baseline.md) · [Readiness](readiness.md) · [Adopted design](../../openspec/changes/define-mobile-data-portability/design.md) · [Plan](plan.md) · [Task coverage](tasks.md#acceptance-coverage)

**Predecessors** · [004](../004-mobile-onboarding/delivery-baseline.md), [005](../005-mobile-vault-items/delivery-baseline.md), [006](../006-mobile-organization-and-search/delivery-baseline.md)

**Approved decisions** · [B01](../../requirements/mobile-delivery-baseline.md#b01) · [B03](../../requirements/mobile-delivery-baseline.md#b03) · [B06](../../requirements/mobile-delivery-baseline.md#b06)

## Keep Personal backup separate from company reporting

A05 exports limited counts for a completed UTC day to a private subscriber destination. It supplies neither a Personal backup nor a restore receipt. A deployment restore can preserve a protected registration binding. Restoring a user backup in P37 creates a separate private copy with no inherited account, device or sharing authority.

A missing import reply stays unresolved in setup and Settings. Added plus updated is the saved count. Include skipped, failed and unresolved rows in the reviewed total. Only zero unresolved rows permit completion. Coalesce missed backup windows and keep the last verified backup until the replacement is checked.

## Comparison sources

`openPass dcdc63b7db1e` · `code c3ac81fc7463` · `spec 448bee7ec0ac`

| Role | Revision | Document and line | Rule |
| --- | --- | --- | --- |
| Spec pin | `openPass-spec@448bee7ec0` | `openspec/changes/expand-openpass-password-manager/specs/password-manager-integrations/spec.md#L61` | Export a completed day of scoped activity |
| Spec pin | `openPass-spec@448bee7ec0` | `openspec/changes/expand-openpass-password-manager/specs/password-manager-integrations/spec.md#L69` | Schedule a scoped daily export on Linux |
| Spec pin | `openPass-spec@448bee7ec0` | `openspec/changes/expand-openpass-password-manager/specs/human-password-vault/spec.md#L681` | Restore without account or vault device authority |

Line numbers refer to the recorded Git objects. The [reference table](../../requirements/mobile-delivery-baseline.md#reference-revisions) distinguishes pinned material, later proposals and separate branches.

## Acceptance impact

| Case | Review point | Contract | Story | Task |
| --- | --- | --- | --- | --- |
| [P36-08](../../openspec/changes/define-mobile-data-portability/specs/mobile-data-portability/spec.md#scenario-p36-08-reconcile-a-partial-import) | Reconcile a partial import | [FR-001](contracts/interactions.md#fr-001) | US1 | [T007](tasks.md#acceptance-coverage) |
| [P37-11](../../openspec/changes/define-mobile-data-portability/specs/mobile-data-portability/spec.md#scenario-p37-11-coalesce-missed-backup-windows) | Coalesce missed backup windows | [FR-002](contracts/interactions.md#fr-002) | US2 | [T012](tasks.md#acceptance-coverage) |
| [P37-14](../../openspec/changes/define-mobile-data-portability/specs/mobile-data-portability/spec.md#scenario-p37-14-restore-into-a-new-private-copy) | Restore into a new private copy | [FR-002](contracts/interactions.md#fr-002) | US3 | [T018](tasks.md#acceptance-coverage) |
| [P37-15](../../openspec/changes/define-mobile-data-portability/specs/mobile-data-portability/spec.md#scenario-p37-15-keep-restored-data-out-of-automatic-sync) | Keep restored data out of automatic sync | [FR-002](contracts/interactions.md#fr-002) | US3 | [T018](tasks.md#acceptance-coverage) |

These examples identify where the comparison matters. The [full case list](../../requirements/mobile-delivery/cases.csv) retains all 31 cases for 008-mobile-data-portability in their approved stories. All 21 tasks remain open, including the two initial tasks and the final cross-cutting check.

| Story | Scope | Tasks | Cases |
| --- | --- | --- | --- |
| US1 | Choose what actually enters Personal | T003–T010 | 16 |
| US2 | Keep a verifiable backup history | T011–T016 | 11 |
| US3 | Restore without overwriting live data | T017–T020 | 4 |

## Planned files

The code pin contains 9 of 26 proposed source paths. The remaining 17 source paths and all 15 test paths are absent. Other mobile features also name 9 of these source paths. The [file list](../../requirements/mobile-delivery/paths.csv) records every task and shared path in order.

| Path | Local tasks | Feature order | Other branches |
| --- | --- | --- | --- |
| `src/human-vault/server.ts` | T010, T016, T020 | 004 → 005 → 006 → 007 → 008 → 009 → 010 → 011 → 012 → 013 | incident, upgrade, employee |
| `src/human-vault/store.ts` | T007, T015, T018 | 004 → 005 → 006 → 007 → 008 → 009 → 010 → 012 | incident, upgrade, employee |
| `src/human-vault/web/crypto.mjs` | T002, T008 | 004 → 006 → 008 → 010 → 013 | incident, upgrade, employee |
| `src/human-vault/web/vault-picker.mjs` | T020 | 004 → 006 → 007 → 008 → 010 | employee |
| `src/human-vault/web/vault.mjs` | T010, T016, T020, T021 | 004 → 005 → 006 → 007 → 008 → 009 → 010 → 011 → 012 → 013 | incident, upgrade, employee |

A matching path calls for comparing the eventual file contents before editing. It provides no evidence that a story has shipped or a check has run. Retain the [approved conditions](readiness.md#evidence-from-predecessors) and review any changed input before delivery.
