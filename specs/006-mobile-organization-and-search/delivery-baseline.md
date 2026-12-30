# 006 · Find, organize and recover items

**openPass · Step 3 of 14 · Delivery baseline approved by Brett · 2026-12-28 · Design and specification only**

[Combined approval](../../requirements/mobile-delivery-baseline.md) · [Readiness](readiness.md) · [Adopted design](../../openspec/changes/define-mobile-organization-and-search/design.md) · [Plan](plan.md) · [Task coverage](tasks.md#acceptance-coverage)

**Predecessors** · [004](../004-mobile-onboarding/delivery-baseline.md), [005](../005-mobile-vault-items/delivery-baseline.md)

**Approved decisions** · [B01](../../requirements/mobile-delivery-baseline.md#b01) · [B03](../../requirements/mobile-delivery-baseline.md#b03) · [B06](../../requirements/mobile-delivery-baseline.md#b06)

## Recheck the source before reopening or restoring

Chromium searches active Personal items. That result set supplies no cross-vault permission. Use the vault, item and revision together for collections, recents, codes and restore. Apply the A02 role recheck even to a result that was visible a moment earlier. Company history remains company-owned.

If Editor falls to Viewer, clear the write draft. On denial remove the result, revealed data and stale shortcut without selecting a different vault. The same local ID in another vault is never a substitute. Restore a still-current eligible version as a new revision with attribution intact.

## Comparison sources

`openPass dcdc63b7db1e` · `code c3ac81fc7463` · `spec 448bee7ec0ac`

| Role | Revision | Document and line | Rule |
| --- | --- | --- | --- |
| Spec pin | `openPass-spec@448bee7ec0` | `openspec/specs/chromium-vault-interaction/spec.md#L136` | Search all active Personal items |
| Spec pin | `openPass-spec@448bee7ec0` | `openspec/changes/expand-openpass-password-manager/specs/password-manager-integrations/spec.md#L259` | Apply the latest effective role to an unfinished edit |
| Spec pin | `openPass-spec@448bee7ec0` | `specs/003-employee-custody/spec.md#L18` | FR1 · Preserve identity |

Line numbers refer to the recorded Git objects. The [reference table](../../requirements/mobile-delivery-baseline.md#reference-revisions) distinguishes pinned material, later proposals and separate branches.

## Acceptance impact

| Case | Review point | Contract | Story | Task |
| --- | --- | --- | --- | --- |
| [P16-07](../../openspec/changes/define-mobile-organization-and-search/specs/mobile-organization-and-search/spec.md#scenario-p16-07-run-an-eligible-shortcut) | Run an eligible shortcut | [FR-006](contracts/interactions.md#fr-006) | US1 | [T008](tasks.md#acceptance-coverage) |
| [P16-08](../../openspec/changes/define-mobile-organization-and-search/specs/mobile-organization-and-search/spec.md#scenario-p16-08-resolve-a-locked-source) | Resolve a locked source | [FR-006](contracts/interactions.md#fr-006) | US1 | [T008](tasks.md#acceptance-coverage) |
| [P15-06](../../openspec/changes/define-mobile-organization-and-search/specs/mobile-organization-and-search/spec.md#scenario-p15-06-restore-without-rewriting-history) | Restore without rewriting history | [FR-005](contracts/interactions.md#fr-005) | US3 | [T017](tasks.md#acceptance-coverage) |
| [P15-10](../../openspec/changes/define-mobile-organization-and-search/specs/mobile-organization-and-search/spec.md#scenario-p15-10-clear-stale-shortcuts) | Clear stale shortcuts | [FR-005](contracts/interactions.md#fr-005) | US3 | [T019](tasks.md#acceptance-coverage) |

These examples identify where the comparison matters. The [full case list](../../requirements/mobile-delivery/cases.csv) retains all 67 cases for 006-mobile-organization-and-search in their approved stories. All 21 tasks remain open, including the two initial tasks and the final cross-cutting check.

| Story | Scope | Tasks | Cases |
| --- | --- | --- | --- |
| US1 | Find the same item in several views | T003–T009 | 33 |
| US2 | Use the code for the right login | T010–T015 | 24 |
| US3 | Recover the right version | T016–T020 | 10 |

## Planned files

The code pin contains 8 of 24 proposed source paths. The remaining 16 source paths and all 15 test paths are absent. Other mobile features also name 8 of these source paths. The [file list](../../requirements/mobile-delivery/paths.csv) records every task and shared path in order.

| Path | Local tasks | Feature order | Other branches |
| --- | --- | --- | --- |
| `src/human-vault/server.ts` | T009, T015, T020 | 004 → 005 → 006 → 007 → 008 → 009 → 010 → 011 → 012 → 013 | incident, upgrade, employee |
| `src/human-vault/store.ts` | T002, T005, T013, T017, T019 | 004 → 005 → 006 → 007 → 008 → 009 → 010 → 012 | incident, upgrade, employee |
| `src/human-vault/web/crypto.mjs` | T011 | 004 → 006 → 008 → 010 → 013 | incident, upgrade, employee |
| `src/human-vault/web/vault-picker.mjs` | T009 | 004 → 006 → 007 → 008 → 010 | employee |
| `src/human-vault/web/vault.mjs` | T009, T015, T020, T021 | 004 → 005 → 006 → 007 → 008 → 009 → 010 → 011 → 012 → 013 | incident, upgrade, employee |

A matching path calls for comparing the eventual file contents before editing. It provides no evidence that a story has shipped or a check has run. Retain the [approved conditions](readiness.md#evidence-from-predecessors) and review any changed input before delivery.
