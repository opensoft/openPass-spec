# 011 · Manage membership, succession and recovery

**openPass · Step 08 of 14 · Dependency decisions approved by Brett · 2026-12-28 · Design and specification only**

[Review guide](../../requirements/mobile-delivery-dependencies.md) · [Approved scope](delivery-scope.md) · [Full order](delivery-plan.md) · [Tasks](tasks.md) · [Checks](contracts/interactions.md)

| Review | Tasks in scope | Behavior rows | Limit rows | Decisions | File changes to compare |
| --- | --- | --- | --- | --- | --- |
| First | 0 | 0 | 0 | 0 | 0 |
| Through Next | 13 | 26 | 0 | 2 | 3 |

## First

No household action is selected. Missing ownership coverage must continue to block exit.

No local task enters this scope. Keep every downstream effect requiring this feature on hold.

## Through Next

Require an active successor for the exact household. Keep the owner until both decisions match. Cancellation, decline, expiry, stale identity or an unknown result never authorizes a second transfer. Compare both resulting roles and independent grants.

| Decision and task | Missing input | Compare after | Approved check | Keep on hold |
| --- | --- | --- | --- | --- |
| Narrow · T009 | 010/T021, T008 | T005, T006 | Enter from Account with T005 and T006. Withdraw a household invitation during acceptance and compare the current roster, keeping Personal and vault grants separate. | Exclude company joins, groups and offline queues. Recheck 007 owner-only controls and hold affected writes on loss of a final grant until required rotation. |
| Narrow · T025 | T024 | T014 | Return from T014 as each household party. Keep the owner until fresh confirmation and separately verified acceptance by the eligible successor. Reject a late acceptance after cancellation. | No company coverage, helper recovery, emergency viewing or change to unrelated vault ownership. Never treat succession as account closure. |

| Shared file | Full order | Approved comparison | Required repeat |
| --- | --- | --- | --- |
| `server.ts` | 010/T021 → 011/T009 | 010/T014 → 011/T009 | Repeat prior endpoint and permission checks. Reject an outdated session or callback. |
| `vault-lock.mjs` | 010/T022 → 011/T024 | 010/T022 → 011/T025 | On lock clear pending actions and private labels. Reopen only under the current identity. |
| `vault.mjs` | 010/T021 → 011/T009 | 010/T010 → 011/T009 | Switch the selected vault or login mid-return and reject the old result without writing. |

## Incoming dependencies

Each client name identifies a complete set of selected example rows for comparison. Require separate entry and joint results even when the case IDs agree.

| From | Producer → entry → joint case | First | Through Next | Boundary |
| --- | --- | --- | --- | --- |
| [007](../007-mobile-sharing/delivery-dependencies.md) | P20-11 → P38-12 → P38-12 | Hold joint action | Hold joint action | Use household membership only. The group comparison stays open and no individual vault grant follows from joining. |
| [009](../009-mobile-account-controls/delivery-dependencies.md) | P27-16 → P38-14 → P38-22 | Hold joint action | Hold joint action | Do not use a family handoff to settle company administrator coverage or account closure. |
| [010](../010-mobile-access-continuity/delivery-dependencies.md) | P33-08 → P38-05 → P39-13 | Hold joint action | Hold joint action | Leave assisted recovery unavailable. A household acceptance cannot stand in for a redeemed helper result. |

## Decision status

Brett approved the dependency comparisons and holds above on 2026-12-28 as part of [DR01–DR06](../../requirements/mobile-delivery-dependencies.md#approved-decisions) for design and specification only. The approved task list remains unchanged. Keep the full task open, including omitted partners, and require a separate decision for any wider action. Evidence and execution remain deferred.

[Order and inherited decisions](../../requirements/mobile-delivery-dependencies/order.csv) · [Direct decisions](../../requirements/mobile-delivery-dependencies/decisions.csv) · [Joint checks](../../requirements/mobile-delivery-dependencies/connections.csv) · [Returns](../../requirements/mobile-delivery-dependencies/returns.csv) · [Files](../../requirements/mobile-delivery-dependencies/files.csv)

Previous [010](../010-mobile-access-continuity/delivery-dependencies.md) · Next feature [012](../012-mobile-security-fixes/delivery-dependencies.md)
