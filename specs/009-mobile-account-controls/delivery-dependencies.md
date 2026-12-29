# 009 · Manage an account and its sessions

**openPass · Step 06 of 14 · Dependency decisions approved by Brett · 2026-12-28 · Design and specification only**

[Review guide](../../requirements/mobile-delivery-dependencies.md) · [Approved scope](delivery-scope.md) · [Full order](delivery-plan.md) · [Tasks](tasks.md) · [Checks](contracts/interactions.md)

| Review | Tasks in scope | Behavior rows | Limit rows | Decisions | File changes to compare |
| --- | --- | --- | --- | --- | --- |
| First | 21 | 123 | 18 | 4 | 4 |
| Through Next | 21 | 134 | 18 | 0 | 0 |

## First

Keep account review usable while closure remains blocked. Unavailable membership or export data must remain unknown.

| Decision and task | Missing input | Compare after | Approved check | Keep on hold |
| --- | --- | --- | --- | --- |
| Narrow · T001 | 007/T021, 008/T021 | 006/T021 | Use 004 identity and the last retained vault state. Treat sharing and backup inventories as unavailable while reviewing named account methods. | Unknown ownership blocks closure. A missing inventory cannot establish that there are no obligations. |
| Narrow · T010 | 008/T020, 008/T021 | T009 | Open Trusted devices from Account after T009. Lock Personal during phone review and retain the original proof expiry. | No restored-vault selection or import callback. Reject a changed account and preserve a working sign-in. |
| Guard · T019 | 008/T018 | T017, T018 | Change disclosure or return without an export receipt. Keep the account active and require a new review. | Hold deletion, acknowledgement for commitment, retention completion and purge even if an export appears later. |
| Narrow · T021 | 008/T021 | T020 | Switch accounts in an alert or session sheet and return focus to the right account without retaining private data. | No export, transfer or organization success. Reopen only with matching evidence in the authorized scope. |

| Shared file | Full order | Approved comparison | Required repeat |
| --- | --- | --- | --- |
| `server.ts` | 008/T020 → 009/T010 | 006/T020 → 009/T010 | Repeat prior endpoint and permission checks. Reject an outdated session or callback. |
| `store.ts` | 008/T018 → 009/T019 | 006/T019 → 009/T019 | Re-read the item head and authority. A conflicting revision or unconfirmed write cannot publish. |
| `vault-lock.mjs` | 008/T021 → 009/T021 | 006/T021 → 009/T021 | On lock clear pending actions and private labels. Reopen only under the current identity. |
| `vault.mjs` | 008/T021 → 009/T010 | 006/T021 → 009/T010 | Switch the selected vault or login mid-return and reject the old result without writing. |

## Through Next

Repeat T001, T010, T019 and T021 against the sharing and restore returns. Inventory and export remain insufficient for deletion. Add only the private sharing inbox. Recheck P30 returns with 012.

**Repeat with the newly included inputs** · T001, T010, T019, T021. Keep the First exclusions unless the approved Next rows explicitly cover the action.

The retained tasks have no direct gap here. Preserve their input order and repeat the applicable checks below. Upstream restrictions still apply.

## Incoming dependencies

Each client name identifies a complete set of selected example rows for comparison. Require separate entry and joint results even when the case IDs agree.

| From | Producer → entry → joint case | First | Through Next | Boundary |
| --- | --- | --- | --- | --- |
| [004](../004-mobile-onboarding/delivery-dependencies.md) | M06-09 → P28-15 → P28-15 | Vault | Vault | A registration status check must preserve the existing vault lock and phone expiry. |
| [007](../007-mobile-sharing/delivery-dependencies.md) | P20-11 → P27-04 → P27-14 | Hold joint action | Hold joint action | Keep closure blocked. A household or direct vault grant cannot prove a missing organization path. |
| [008](../008-mobile-data-portability/delivery-dependencies.md) | P36-12 → P27-04 → P27-24 | Hold joint action | Safeguard only | Show an unavailable export safely. No chosen backup or receipt authorizes account deletion. |

**Later reviews** · [010](../010-mobile-access-continuity/delivery-dependencies.md), [011](../011-mobile-family-and-organization/delivery-dependencies.md), [012](../012-mobile-security-fixes/delivery-dependencies.md), [013](../013-mobile-wallet-handoffs/delivery-dependencies.md). Repeat the matching checks if the original input changes.

## Return checks

The source feature owns the row. Repeat at the last named feature. On loss of authority discard the late result and preserve the last confirmed state.

| Route | Recheck at | First | Through Next | Required result |
| --- | --- | --- | --- | --- |
| P02.15 → P28.1 | 009 | Vault | Vault | Read current registrations without inferring session closure. |
| P27.8 → P29.1 | 009 | Web, Vault | Web, Vault | Recheck the original scope and permission on return. Discard a stale or mismatched result. |
| P30.1 · same surface | 012 | Hold joint action | Web | An inbox read can change unread status only. Recheck report eligibility and correction history in 012. |
| P30.3 → P29.7 | 009 | Web, Vault | Web, Vault | Recheck the original scope and permission on return. Discard a stale or mismatched result. |
| P30.4 · same surface | 012 | Safeguard only | Safeguard only | Require authenticated review of the current site and revision before opening 012. A notification never authorizes a change. |
| P30.11 · same surface | 012 | Safeguard only | Safeguard only | Expose only a generic public notice. After unlock recheck the active scope and retire stale results in 012. |

## Decision status

Brett approved the dependency comparisons and holds above on 2026-12-28 as part of [DR01–DR06](../../requirements/mobile-delivery-dependencies.md#approved-decisions) for design and specification only. The approved task list remains unchanged. Keep the full task open, including omitted partners, and require a separate decision for any wider action. Evidence and execution remain deferred.

[Order and inherited decisions](../../requirements/mobile-delivery-dependencies/order.csv) · [Direct decisions](../../requirements/mobile-delivery-dependencies/decisions.csv) · [Joint checks](../../requirements/mobile-delivery-dependencies/connections.csv) · [Returns](../../requirements/mobile-delivery-dependencies/returns.csv) · [Files](../../requirements/mobile-delivery-dependencies/files.csv)

Previous [008](../008-mobile-data-portability/delivery-dependencies.md) · Next feature [010](../010-mobile-access-continuity/delivery-dependencies.md)
