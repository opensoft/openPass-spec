# 009 · Manage an account and its sessions

**openPass · Step 6 of 14 · Delivery baseline approved by Brett · 2026-12-28 · Design and specification only**

[Combined approval](../../requirements/mobile-delivery-baseline.md) · [Readiness](readiness.md) · [Adopted design](../../openspec/changes/define-mobile-account-controls/design.md) · [Plan](plan.md) · [Task coverage](tasks.md#acceptance-coverage)

**Predecessors** · [004](../004-mobile-onboarding/delivery-baseline.md), [007](../007-mobile-sharing/delivery-baseline.md), [008](../008-mobile-data-portability/delivery-baseline.md)

**Approved decisions** · [B01](../../requirements/mobile-delivery-baseline.md#b01) · [B03](../../requirements/mobile-delivery-baseline.md#b03) · [B06](../../requirements/mobile-delivery-baseline.md#b06)

## Bind account controls to the opening session

A02 binds admin reads and writes to the opening session. A periodic check can preserve input only for that same authorized administrator. A06 pairing is a voluntary benefit across tenants. Unpairing retires the link and benefit while preserving both vaults and existing household access. A new pairing needs a new code and consent.

On a changed session or uncertain role, clear the previous admin view and ignore late replies without signing out the replacement session. Report only the selected session outcomes. Keep a viable sign-in method and unresolved ownership obligations visible. Reading an incident alert never counts as remediation in 012.

## Comparison sources

`openPass dcdc63b7db1e` · `code c3ac81fc7463` · `spec 448bee7ec0ac`

| Role | Revision | Document and line | Rule |
| --- | --- | --- | --- |
| Spec pin | `openPass-spec@448bee7ec0` | `openspec/changes/expand-openpass-password-manager/specs/password-manager-integrations/spec.md#L245` | Keep the organization page bound to the administrator who opened it |
| Spec pin | `openPass-spec@448bee7ec0` | `openspec/changes/expand-openpass-password-manager/specs/password-manager-integrations/spec.md#L252` | Close an organization page that loses authorization |
| Spec pin | `openPass-spec@448bee7ec0` | `openspec/changes/expand-openpass-password-manager/specs/password-manager-integrations/spec.md#L118` | Unpair without changing either vault |

Line numbers refer to the recorded Git objects. The [reference table](../../requirements/mobile-delivery-baseline.md#reference-revisions) distinguishes pinned material, later proposals and separate branches.

## Acceptance impact

| Case | Review point | Contract | Story | Task |
| --- | --- | --- | --- | --- |
| [P27-25](../../openspec/changes/define-mobile-account-controls/specs/mobile-account-controls/spec.md#scenario-p27-25-keep-the-last-approved-sign-in-route) | Keep the last approved sign in route | [FR-001](contracts/interactions.md#fr-001) | US1 | [T005](tasks.md#acceptance-coverage) |
| [P29-08](../../openspec/changes/define-mobile-account-controls/specs/mobile-account-controls/spec.md#scenario-p29-08-freeze-the-sign-out-targets) | Freeze the sign-out targets | [FR-003](contracts/interactions.md#fr-003) | US2 | [T012](tasks.md#acceptance-coverage) |
| [P29-09](../../openspec/changes/define-mobile-account-controls/specs/mobile-account-controls/spec.md#scenario-p29-09-reconcile-a-partial-sign-out) | Reconcile a partial sign-out | [FR-003](contracts/interactions.md#fr-003) | US2 | [T012](tasks.md#acceptance-coverage) |
| [P30-12](../../openspec/changes/define-mobile-account-controls/specs/mobile-account-controls/spec.md#scenario-p30-12-deduplicate-private-incident-alerts) | Deduplicate private incident alerts | [FR-004](contracts/interactions.md#fr-004) | US2 | [T014](tasks.md#acceptance-coverage) |

These examples identify where the comparison matters. The [full case list](../../requirements/mobile-delivery/cases.csv) retains all 62 cases for 009-mobile-account-controls in their approved stories. All 21 tasks remain open, including the two initial tasks and the final cross-cutting check.

| Story | Scope | Tasks | Cases |
| --- | --- | --- | --- |
| US1 | Keep a viable way to sign in | T003–T010 | 29 |
| US2 | Investigate a private alert and end selected sessions | T011–T015 | 22 |
| US3 | Decide whether to close the account | T016–T020 | 11 |

## Planned files

The code pin contains 12 of 26 proposed source paths. The remaining 14 source paths and all 15 test paths are absent. Other mobile features also name 13 of these source paths. The [file list](../../requirements/mobile-delivery/paths.csv) records every task and shared path in order.

| Path | Local tasks | Feature order | Other branches |
| --- | --- | --- | --- |
| `src/human-vault/server.ts` | T010, T015, T020 | 004 → 005 → 006 → 007 → 008 → 009 → 010 → 011 → 012 → 013 | incident, upgrade, employee |
| `src/human-vault/store.ts` | T019 | 004 → 005 → 006 → 007 → 008 → 009 → 010 → 012 | incident, upgrade, employee |
| `src/human-vault/web/vault.mjs` | T010, T015, T020 | 004 → 005 → 006 → 007 → 008 → 009 → 010 → 011 → 012 → 013 | incident, upgrade, employee |

A matching path calls for comparing the eventual file contents before editing. It provides no evidence that a story has shipped or a check has run. Retain the [approved conditions](readiness.md#evidence-from-predecessors) and review any changed input before delivery.
