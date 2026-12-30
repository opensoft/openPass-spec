# 004 · Sign in and open Personal

**openPass · Step 01 of 14 · Dependency decisions approved by Brett · 2026-12-28 · Design and specification only**

[Review guide](../../requirements/mobile-delivery-dependencies.md) · [Approved scope](delivery-scope.md) · [Full order](delivery-plan.md) · [Tasks](tasks.md) · [Checks](contracts/interactions.md)

| Review | Tasks in scope | Behavior rows | Limit rows | Decisions | File changes to compare |
| --- | --- | --- | --- | --- | --- |
| First | 21 | 95 | 4 | 1 | 0 |
| Through Next | 22 | 107 | 4 | 0 | 0 |

## First

Keep setup independent of the file picker. Empty Personal and the original lock clock remain usable when a return never arrives.

| Decision and task | Missing input | Compare after | Approved check | Keep on hold |
| --- | --- | --- | --- | --- |
| Narrow · T013 | T012 | T011 | Resume confirmed progress from T011 with no file. Reopen P01.7 or P01.16 after lock and discard abandoned input. | Keep picker skip and counts out until T012 and 008 agree on the same import receipt. |

## Through Next

T012 returns before T013. Compare the one import receipt with 008/T007. A missing acknowledgement cannot increase the item count. Repeat kit and login returns with 010 and 005.

**Repeat with the newly included inputs** · T013. Keep the First exclusions unless the approved Next rows explicitly cover the action.

The retained tasks have no direct gap here. Preserve their input order and repeat the applicable checks below. Upstream restrictions still apply.

**Later reviews** · [005](../005-mobile-vault-items/delivery-dependencies.md), [006](../006-mobile-organization-and-search/delivery-dependencies.md), [007](../007-mobile-sharing/delivery-dependencies.md), [008](../008-mobile-data-portability/delivery-dependencies.md), [009](../009-mobile-account-controls/delivery-dependencies.md), [010](../010-mobile-access-continuity/delivery-dependencies.md), [013](../013-mobile-wallet-handoffs/delivery-dependencies.md). Repeat the matching checks if the original input changes.

## Return checks

The source feature owns the row. Repeat at the last named feature. On loss of authority discard the late result and preserve the last confirmed state.

| Route | Recheck at | First | Through Next | Required result |
| --- | --- | --- | --- | --- |
| P01.8 → P02.3 | 004 | Vault | Vault | Recheck the original scope and permission on return. Discard a stale or mismatched result. |
| P01.10 → P02.4 | 004 | Vault | Vault | Recheck the original scope and permission on return. Discard a stale or mismatched result. |
| P01.12 → P31.1 | 010 | Web, Vault | Web, Vault | Keep kit setup unconfirmed until the owner returns its receipt. |
| P01.17 → P02.1 | 004 | Isolate selected rows | Isolate selected rows | Recheck the original scope and permission on return. Discard a stale or mismatched result. |
| P01.18 → P03.1 | 004 | Web, Vault | Web, Vault | Recheck the original scope and permission on return. Discard a stale or mismatched result. |
| P02.7 → P01.6 | 004 | Web, Vault | Web, Vault | Recheck the original scope and permission on return. Discard a stale or mismatched result. |
| P02.9 → P03.1 | 004 | Web, Vault | Web, Vault | Recheck the original scope and permission on return. Discard a stale or mismatched result. |
| P02.10 → P04.1 | 005 | Web, Vault | Web, Vault | Recheck the unlocked item and revision before opening details. |
| P02.11 · same surface | 005 | Web, Vault | Web, Vault | Keep the draft unavailable in 004 until 005 confirms P04-03 for the original login revision. |
| P02.13 → P31.1 | 010 | Web, Vault | Web, Vault | Keep kit setup unconfirmed until the owner returns its receipt. |
| P02.14 → P31.9 | 010 | Web, Vault | Web, Vault | Recovery still requires the owner proofs for the original vault. |
| P02.15 → P28.1 | 009 | Vault | Vault | Read current registrations without inferring session closure. |
| P02.16 → P34.1 | 010 | Hold joint action | Hold joint action | No local access before separate offline enrollment. |

## Decision status

Brett approved the dependency comparisons and holds above on 2026-12-28 as part of [DR01–DR06](../../requirements/mobile-delivery-dependencies.md#approved-decisions) for design and specification only. The approved task list remains unchanged. Keep the full task open, including omitted partners, and require a separate decision for any wider action. Evidence and execution remain deferred.

[Order and inherited decisions](../../requirements/mobile-delivery-dependencies/order.csv) · [Direct decisions](../../requirements/mobile-delivery-dependencies/decisions.csv) · [Joint checks](../../requirements/mobile-delivery-dependencies/connections.csv) · [Returns](../../requirements/mobile-delivery-dependencies/returns.csv) · [Files](../../requirements/mobile-delivery-dependencies/files.csv)

Next feature [005](../005-mobile-vault-items/delivery-dependencies.md)
