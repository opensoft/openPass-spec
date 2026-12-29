# 007 · Share a login or a vault

**openPass · Step 04 of 14 · Dependency decisions approved by Brett · 2026-12-28 · Design and specification only**

[Review guide](../../requirements/mobile-delivery-dependencies.md) · [Approved scope](delivery-scope.md) · [Full order](delivery-plan.md) · [Tasks](tasks.md) · [Checks](contracts/interactions.md)

| Review | Tasks in scope | Behavior rows | Limit rows | Decisions | File changes to compare |
| --- | --- | --- | --- | --- | --- |
| First | 0 | 0 | 0 | 0 | 0 |
| Through Next | 21 | 150 | 0 | 0 | 0 |

## First

No sharing task is selected. Leave link, copy and role receipts unavailable. Account review in 009 must tolerate a missing inventory.

No local task enters this scope. Keep every downstream effect requiring this feature on hold.

## Through Next

Review direct roles only. On group-path loss preserve a direct grant. On final loss hold writes until required rotation. Recheck T017 and T021 before 011/T009. A household invitation grants no vault role.

The retained tasks have no direct gap here. Preserve their input order and repeat the applicable checks below. Upstream restrictions still apply.

## Incoming dependencies

Each client name identifies a complete set of selected example rows for comparison. Require separate entry and joint results even when the case IDs agree.

| From | Producer → entry → joint case | First | Through Next | Boundary |
| --- | --- | --- | --- | --- |
| [004](../004-mobile-onboarding/delivery-dependencies.md) | M09-05 → P18-08 → P19-02 | Hold joint action | Web | In Next require the recipient’s own verified unlock before saving any permitted copy. |
| [005](../005-mobile-vault-items/delivery-dependencies.md) | P04-03 → P18-05 → P18-05 | Hold joint action | Web | Use the selected revision of a saved login. Do not carry a prior link decision to an edited record. |

**Later reviews** · [009](../009-mobile-account-controls/delivery-dependencies.md), [011](../011-mobile-family-and-organization/delivery-dependencies.md). Repeat the matching checks if the original input changes.

## Return checks

The source feature owns the row. Repeat at the last named feature. On loss of authority discard the late result and preserve the last confirmed state.

| Route | Recheck at | First | Through Next | Required result |
| --- | --- | --- | --- | --- |
| P17.7 → P18.10 | 007 | Hold joint action | Web | Recheck the original scope and permission on return. Discard a stale or mismatched result. |
| P18.12 → P03.1 | 007 | Hold joint action | Web | Recheck the original scope and permission on return. Discard a stale or mismatched result. |
| P19.7 → P02.5 | 007 | Hold joint action | Web | Recheck the original scope and permission on return. Discard a stale or mismatched result. |

## Decision status

Brett approved the dependency comparisons and holds above on 2026-12-28 as part of [DR01–DR06](../../requirements/mobile-delivery-dependencies.md#approved-decisions) for design and specification only. The approved task list remains unchanged. Keep the full task open, including omitted partners, and require a separate decision for any wider action. Evidence and execution remain deferred.

[Order and inherited decisions](../../requirements/mobile-delivery-dependencies/order.csv) · [Direct decisions](../../requirements/mobile-delivery-dependencies/decisions.csv) · [Joint checks](../../requirements/mobile-delivery-dependencies/connections.csv) · [Returns](../../requirements/mobile-delivery-dependencies/returns.csv) · [Files](../../requirements/mobile-delivery-dependencies/files.csv)

Previous [006](../006-mobile-organization-and-search/delivery-dependencies.md) · Next feature [008](../008-mobile-data-portability/delivery-dependencies.md)
