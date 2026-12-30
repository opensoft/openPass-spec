# 006 · Find, organize and recover items

**openPass · Step 03 of 14 · Dependency decisions approved by Brett · 2026-12-28 · Design and specification only**

[Review guide](../../requirements/mobile-delivery-dependencies.md) · [Approved scope](delivery-scope.md) · [Full order](delivery-plan.md) · [Tasks](tasks.md) · [Checks](contracts/interactions.md)

| Review | Tasks in scope | Behavior rows | Limit rows | Decisions | File changes to compare |
| --- | --- | --- | --- | --- | --- |
| First | 12 | 27 | 0 | 8 | 3 |
| Through Next | 20 | 92 | 0 | 2 | 1 |

## First

Use authorized items for ordinary search and trash. Neither automatic membership nor history is required for a current-item lookup.

| Decision and task | Missing input | Compare after | Approved check | Keep on hold |
| --- | --- | --- | --- | --- |
| Narrow · T002 | 005/T018 | T001 | Build the visible set from current authorized logins at 005/T010. Revoke one source between pages and suppress its stale results. | Hold shared address changes and all contact joins. Require fresh visibility evidence for each source. |
| Narrow · T006 | Partner T005 | T004 | Review empty and locked states against T004 alone. Cancel an unlock and restore the allowed scope and focus. | No parallel move review or collection mutation until T005. No smart collection editor. |
| Narrow · T008 | T007 | T006 | Use current source permissions, type and filters. Invalidate a favorite after grant loss without changing recent items. | Exclude all saved predicates, automatic moves and smart-rule results. |
| Narrow · T009 | 005/T020 | T008 | Compare the login endpoint at 005/T011 with T008. Cancel unlock during a shortcut and return to the prior permitted list. | No merchant session, saved rule or checkout return. Stop on mismatched identity or version. |
| Narrow · T016 | T015 | T009 | Carry the current login ID and head from T009 into a trash receipt. Reject a stale head before changing the list. | No factor enrollment, code-list return or historical version publication. |
| Narrow · T018 | Partner T017 | T016 | Use T016 to identify one trashed item and show the consequences of permanent removal. Review the view alone. | Keep history and archive actions unavailable until their own current-head comparison. |
| Narrow · T019 | T017 | T018 | Restore from trash only to the authorized source. On a lost delete response look up the original receipt before any retry. | No historical restore. Require separate confirmation for permanent deletion and hold on drift. |
| Compare · T020 | File order only | T019 | Compare item controls at 005/T021 directly with the lifecycle return. A lost reply must leave the shortcut retired until status is known. | Revisit the earlier T015 consumer in Next. No code-list result follows from trash handling. |

| Shared file | Full order | Approved comparison | Required repeat |
| --- | --- | --- | --- |
| `server.ts` | 005/T020 → 006/T009 | 005/T011 → 006/T009 | Repeat prior endpoint and permission checks. Reject an outdated session or callback. |
| `store.ts` | 005/T018 → 006/T002 | 005/T010 → 006/T002 | Re-read the item head and authority. A conflicting revision or unconfirmed write cannot publish. |
| `item-controls.mjs` | 005/T021 → 006/T015 | 005/T021 → 006/T020 | Cancel a stale selection after lock. The retired shortcut must stay unavailable. |

## Through Next

Repeat the T005 and T006 join, T009 browser return, T015 code-list return and T017–T020 revision checks. The server comparison now points at the restricted 005/T020. Retain the original login check too.

**Repeat with the newly included inputs** · T006, T009, T016, T018, T019, T020. Keep the First exclusions unless the approved Next rows explicitly cover the action.

| Decision and task | Missing input | Compare after | Approved check | Keep on hold |
| --- | --- | --- | --- | --- |
| Narrow · T002 | 005/T018 | T001 | Use the confirmed login plus 005/T014 note revision. Interrupt attachment staging and verify no partial note or stale search result appears. | Keep address propagation and contact joins out. A restriction at 005/T020 cannot guarantee item visibility. |
| Narrow · T008 | T007 | T005, T006 | Join T005 and T006 for manual moves. Revoke one membership, then recompute authorized filters and shortcuts without affecting the other collection. | Keep smart predicates, rule editing and automatic membership out even when manual moves work. |

| Shared file | Full order | Approved comparison | Required repeat |
| --- | --- | --- | --- |
| `store.ts` | 005/T018 → 006/T002 | 005/T014 → 006/T002 | Re-read the item head and authority. A conflicting revision or unconfirmed write cannot publish. |

## Incoming dependencies

Each client name identifies a complete set of selected example rows for comparison. Require separate entry and joint results even when the case IDs agree.

| From | Producer → entry → joint case | First | Through Next | Boundary |
| --- | --- | --- | --- | --- |
| [004](../004-mobile-onboarding/delivery-dependencies.md) | M10-11 → P16-08 → P16-08 | Web | Web | Use the same lock event to retire search and the original vault view. |
| [005](../005-mobile-vault-items/delivery-dependencies.md) | P04-08 → P11-11 → P15-06 | Hold joint action | Web | First may search the current login. Leave collection moves and version restoration unproved until the Next comparison. |

**Later reviews** · [008](../008-mobile-data-portability/delivery-dependencies.md), [012](../012-mobile-security-fixes/delivery-dependencies.md). Repeat the matching checks if the original input changes.

## Return checks

The source feature owns the row. Repeat at the last named feature. On loss of authority discard the late result and preserve the last confirmed state.

| Route | Recheck at | First | Through Next | Required result |
| --- | --- | --- | --- | --- |
| P13.2 → P04.1 | 006 | Hold joint action | Web | Recheck the original scope and permission on return. Discard a stale or mismatched result. |
| P14.1 → P03.1 | 006 | Hold joint action | Web | Recheck the original scope and permission on return. Discard a stale or mismatched result. |
| P15.10 → P03.1 | 006 | Isolate selected rows | Web | Recheck the original scope and permission on return. Discard a stale or mismatched result. |
| P16.1 → P03.1 | 006 | Web | Web | Recheck the original scope and permission on return. Discard a stale or mismatched result. |
| P16.7 → P02.1 | 006 | Isolate selected rows | Isolate selected rows | Recheck the original scope and permission on return. Discard a stale or mismatched result. |

## Decision status

Brett approved the dependency comparisons and holds above on 2026-12-28 as part of [DR01–DR06](../../requirements/mobile-delivery-dependencies.md#approved-decisions) for design and specification only. The approved task list remains unchanged. Keep the full task open, including omitted partners, and require a separate decision for any wider action. Evidence and execution remain deferred.

[Order and inherited decisions](../../requirements/mobile-delivery-dependencies/order.csv) · [Direct decisions](../../requirements/mobile-delivery-dependencies/decisions.csv) · [Joint checks](../../requirements/mobile-delivery-dependencies/connections.csv) · [Returns](../../requirements/mobile-delivery-dependencies/returns.csv) · [Files](../../requirements/mobile-delivery-dependencies/files.csv)

Previous [005](../005-mobile-vault-items/delivery-dependencies.md) · Next feature [007](../007-mobile-sharing/delivery-dependencies.md)
