# 010 · Recover access and limit device exposure

**openPass · Step 07 of 14 · Dependency decisions approved by Brett · 2026-12-28 · Design and specification only**

[Review guide](../../requirements/mobile-delivery-dependencies.md) · [Approved scope](delivery-scope.md) · [Full order](delivery-plan.md) · [Tasks](tasks.md) · [Checks](contracts/interactions.md)

| Review | Tasks in scope | Behavior rows | Limit rows | Decisions | File changes to compare |
| --- | --- | --- | --- | --- | --- |
| First | 15 | 125 | 0 | 4 | 2 |
| Through Next | 15 | 125 | 0 | 1 | 0 |

## First

Model current kit proof and scoped device containment independently. A lost acknowledgement freezes disposal or retry.

| Decision and task | Missing input | Compare after | Approved check | Keep on hold |
| --- | --- | --- | --- | --- |
| Narrow · T001 | 008/T021 | 009/T021 | Separate current account proof, kit identity and device registration after 009/T021. Treat a backup handoff as unavailable. | No recovery from a backup receipt. Never infer authority from old phone trust. |
| Narrow · T006 | 008/T008 | T005 | Compare private text and QR output for one kit against 004/T009 and T005. Preserve the old kit after a failed output or expiry. | No export or print claim. Two forms of one kit cannot satisfy independent proofs. |
| Narrow · T010 | 008/T020 | T009 | On a lost activation reply re-read the same Personal and active kit ID. Preserve unrelated vaults and require separate phone registration. | No restored copy or inherited grant. Hold disposal guidance until current activation is confirmed. |
| Narrow · T022 | T021 | T014 | After T014 lock on background and reject a late phone or recovery return. Show online revocation and unknown offline exposure separately. | Do not claim cache cleanup, offline edits, travel enforcement or physical Android acceptance. |

| Shared file | Full order | Approved comparison | Required repeat |
| --- | --- | --- | --- |
| `crypto.mjs` | 008/T008 → 010/T006 | 004/T009 → 010/T006 | Compare the protected operation and owner proof separately. Reject the wrong artifact or expired proof. |
| `vault-picker.mjs` | 008/T020 → 010/T010 | 006/T009 → 010/T010 | Reject a stale destination and keep unrelated vaults unchanged. |

## Through Next

Repeat T001, T006 and T010 with 008 present. Distinguish private kit proof from inspection of an encrypted backup. Keep disconnected exposure unknown even after account revocation.

**Repeat with the newly included inputs** · T001, T006, T010. Keep the First exclusions unless the approved Next rows explicitly cover the action.

| Decision and task | Missing input | Compare after | Approved check | Keep on hold |
| --- | --- | --- | --- | --- |
| Narrow · T022 | T021 | T014 | Repeat lock and late-response checks after the manual backup and isolated restore paths. Retain the current kit and registration boundary on either return. | No travel queue, offline edit or remote erasure result. Require device evidence separately. |

## Incoming dependencies

Each client name identifies a complete set of selected example rows for comparison. Require separate entry and joint results even when the case IDs agree.

| From | Producer → entry → joint case | First | Through Next | Boundary |
| --- | --- | --- | --- | --- |
| [004](../004-mobile-onboarding/delivery-dependencies.md) | M07-07 → P31-03 → P31-03 | Web, Vault | Web, Vault | Require the current kit identifier before activation or disposal. Keep both copies private while uncertain. |
| [005](../005-mobile-vault-items/delivery-dependencies.md) | P07-03 → P33-06 → P34-05 | Hold joint action | Hold joint action | Offline note recovery stays out. Keep the lock and discard behavior for a late file return. |
| [008](../008-mobile-data-portability/delivery-dependencies.md) | P36-14 → P31-14 → P31-14 | Hold joint action | Isolate selected rows | First may reject a fictional wrong proof. Check a real protected artifact only under later authority. Printing remains excluded. |
| [009](../009-mobile-account-controls/delivery-dependencies.md) | P28-13 → P33-05 → P32-02 | Isolate selected rows | Isolate selected rows | Separate session revocation from offline status. Keep a disconnected phone’s exposure unknown without proof. |

**Later reviews** · [011](../011-mobile-family-and-organization/delivery-dependencies.md), [012](../012-mobile-security-fixes/delivery-dependencies.md). Repeat the matching checks if the original input changes.

## Return checks

The source feature owns the row. Repeat at the last named feature. On loss of authority discard the late result and preserve the last confirmed state.

| Route | Recheck at | First | Through Next | Required result |
| --- | --- | --- | --- | --- |
| P01.12 → P31.1 | 010 | Web, Vault | Web, Vault | Keep kit setup unconfirmed until the owner returns its receipt. |
| P02.13 → P31.1 | 010 | Web, Vault | Web, Vault | Keep kit setup unconfirmed until the owner returns its receipt. |
| P02.14 → P31.9 | 010 | Web, Vault | Web, Vault | Recovery still requires the owner proofs for the original vault. |
| P02.16 → P34.1 | 010 | Hold joint action | Hold joint action | No local access before separate offline enrollment. |
| P32.9 → P29.1 | 010 | Web, Vault | Web, Vault | Recheck the original scope and permission on return. Discard a stale or mismatched result. |
| P33.5 → P02.5 | 010 | Web, Vault | Web, Vault | Recheck the original scope and permission on return. Discard a stale or mismatched result. |
| P33.6 → P31.9 | 010 | Web, Vault | Web, Vault | Recheck the original scope and permission on return. Discard a stale or mismatched result. |
| P33.9 → P02.3 | 010 | Vault | Vault | Recheck the original scope and permission on return. Discard a stale or mismatched result. |
| P33.10 → P02.4 | 010 | Vault | Vault | Recheck the original scope and permission on return. Discard a stale or mismatched result. |

## Decision status

Brett approved the dependency comparisons and holds above on 2026-12-28 as part of [DR01–DR06](../../requirements/mobile-delivery-dependencies.md#approved-decisions) for design and specification only. The approved task list remains unchanged. Keep the full task open, including omitted partners, and require a separate decision for any wider action. Evidence and execution remain deferred.

[Order and inherited decisions](../../requirements/mobile-delivery-dependencies/order.csv) · [Direct decisions](../../requirements/mobile-delivery-dependencies/decisions.csv) · [Joint checks](../../requirements/mobile-delivery-dependencies/connections.csv) · [Returns](../../requirements/mobile-delivery-dependencies/returns.csv) · [Files](../../requirements/mobile-delivery-dependencies/files.csv)

Previous [009](../009-mobile-account-controls/delivery-dependencies.md) · Next feature [011](../011-mobile-family-and-organization/delivery-dependencies.md)
