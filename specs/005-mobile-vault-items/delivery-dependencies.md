# 005 · Save and use private items

**openPass · Step 02 of 14 · Dependency decisions approved by Brett · 2026-12-28 · Design and specification only**

[Review guide](../../requirements/mobile-delivery-dependencies.md) · [Approved scope](delivery-scope.md) · [Full order](delivery-plan.md) · [Tasks](tasks.md) · [Checks](contracts/interactions.md)

| Review | Tasks in scope | Behavior rows | Limit rows | Decisions | File changes to compare |
| --- | --- | --- | --- | --- | --- |
| First | 12 | 57 | 0 | 1 | 0 |
| Through Next | 19 | 69 | 1 | 1 | 0 |

## First

A verified login can be saved or filled once. Recheck web and Autofill callers independently on cancellation.

| Decision and task | Missing input | Compare after | Approved check | Keep on hold |
| --- | --- | --- | --- | --- |
| Narrow · T021 | T020 | T011 | Interrupt login reveal or fill after T011. Mask fields, clear only owned clipboard data and discard a late response after a caller switch. | No attachment, card or checkout result. Revisit note interruption independently in Next. |

## Through Next

T020 now precedes T021 only for the import restriction. Repeat login masking and interrupt a note attachment. A card editor or checkout remains outside both groups.

**Repeat with the newly included inputs** · T021. Keep the First exclusions unless the approved Next rows explicitly cover the action.

| Decision and task | Missing input | Compare after | Approved check | Keep on hold |
| --- | --- | --- | --- | --- |
| Guard · T020 | T019 | T016, T017 | At browser CSV mapping apply P08-12 to every field, including auxiliary text. Omit the restricted value without echoing it and report the skipped field. | Keep merchant submission, checkout, identity and card editing out. T020 contributes only a refusal to 006 and 008. |

## Incoming dependencies

Each client name identifies a complete set of selected example rows for comparison. Require separate entry and joint results even when the case IDs agree.

| From | Producer → entry → joint case | First | Through Next | Boundary |
| --- | --- | --- | --- | --- |
| [004](../004-mobile-onboarding/delivery-dependencies.md) | M09-05 → P05-02 → P05-02 | Web, Vault | Web, Vault | Require a current Personal identity and fresh unlock before saving. Cancel the capture if either changes. |

**Later reviews** · [006](../006-mobile-organization-and-search/delivery-dependencies.md), [007](../007-mobile-sharing/delivery-dependencies.md), [008](../008-mobile-data-portability/delivery-dependencies.md), [010](../010-mobile-access-continuity/delivery-dependencies.md), [012](../012-mobile-security-fixes/delivery-dependencies.md), [013](../013-mobile-wallet-handoffs/delivery-dependencies.md). Repeat the matching checks if the original input changes.

## Return checks

The source feature owns the row. Repeat at the last named feature. On loss of authority discard the late result and preserve the last confirmed state.

| Route | Recheck at | First | Through Next | Required result |
| --- | --- | --- | --- | --- |
| P02.10 → P04.1 | 005 | Web, Vault | Web, Vault | Recheck the unlocked item and revision before opening details. |
| P02.11 · same surface | 005 | Web, Vault | Web, Vault | Keep the draft unavailable in 004 until 005 confirms P04-03 for the original login revision. |

## Decision status

Brett approved the dependency comparisons and holds above on 2026-12-28 as part of [DR01–DR06](../../requirements/mobile-delivery-dependencies.md#approved-decisions) for design and specification only. The approved task list remains unchanged. Keep the full task open, including omitted partners, and require a separate decision for any wider action. Evidence and execution remain deferred.

[Order and inherited decisions](../../requirements/mobile-delivery-dependencies/order.csv) · [Direct decisions](../../requirements/mobile-delivery-dependencies/decisions.csv) · [Joint checks](../../requirements/mobile-delivery-dependencies/connections.csv) · [Returns](../../requirements/mobile-delivery-dependencies/returns.csv) · [Files](../../requirements/mobile-delivery-dependencies/files.csv)

Previous [004](../004-mobile-onboarding/delivery-dependencies.md) · Next feature [006](../006-mobile-organization-and-search/delivery-dependencies.md)
