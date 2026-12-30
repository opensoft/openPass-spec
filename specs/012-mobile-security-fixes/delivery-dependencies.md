# 012 · Review and fix security findings

**openPass · Step 09 of 14 · Dependency decisions approved by Brett · 2026-12-28 · Design and specification only**

[Review guide](../../requirements/mobile-delivery-dependencies.md) · [Approved scope](delivery-scope.md) · [Full order](delivery-plan.md) · [Tasks](tasks.md) · [Checks](contracts/interactions.md)

| Review | Tasks in scope | Behavior rows | Limit rows | Decisions | File changes to compare |
| --- | --- | --- | --- | --- | --- |
| First | 8 | 0 | 7 | 4 | 3 |
| Through Next | 16 | 96 | 9 | 4 | 3 |

## First

Seven safeguard rows only. Keep alerts private and discard stale returns. Reading or dismissing an alert leaves progress unchanged.

| Decision and task | Missing input | Compare after | Approved check | Keep on hold |
| --- | --- | --- | --- | --- |
| Guard · T002 | 010/T020 | T001 | Use the current account and report revision only to reject stale public actions. Lock mid-return and leave progress unchanged. | Hold incident mutation, offline persistence and all claims of remediation. |
| Guard · T019 | T018 | T002 | Use only a minimal report reference for duplicate suppression. Retire it on lock or a superseding revision. | No incident history approval, factor repair or positive enrollment result. |
| Compare · T023 | File order only | T022 | Compare the private inbox path and 010/T014 server state with a stale alert. Expose generic text until authenticated and discard the stale return. | No corrective action or incident closure. Repeat at T006 against household state in Next. |
| Guard · T024 | 011/T025 | T023 | Verify redacted focus and private dismissal against the retained lock behavior after T023. A changed subject loses the old notice. | No household, emergency or incident result. A dismissed alert never resolves a finding. |

| Shared file | Full order | Approved comparison | Required repeat |
| --- | --- | --- | --- |
| `server.ts` | 011/T024 → 012/T006 | 010/T014 → 012/T023 | Repeat prior endpoint and permission checks. Reject an outdated session or callback. |
| `store.ts` | 010/T020 → 012/T002 | 009/T019 → 012/T002 | Re-read the item head and authority. A conflicting revision or unconfirmed write cannot publish. |
| `vault-lock.mjs` | 011/T025 → 012/T024 | 010/T022 → 012/T024 | On lock clear pending actions and private labels. Reopen only under the current identity. |

## Through Next

Repeat the prior T023 server comparison at T006 and the T024 lock check after 011/T025. For P22 use only the web subset of P06-03. Keep Android Autofill evidence separate. Submission stays with the owner.

**Repeat with the newly included inputs** · T023, T024. Keep the First exclusions unless the approved Next rows explicitly cover the action.

| Decision and task | Missing input | Compare after | Approved check | Keep on hold |
| --- | --- | --- | --- | --- |
| Narrow · T002 | 010/T020 | T001 | Use current online heads to separate site acceptance, owner save and reassessment. Lose the save receipt and query the original operation. | No offline queue. An unknown result or lost visibility earns no progress. |
| Narrow · T006 | 011/T024 | 011/T014, T004, T005 | Join T004 and T005 after the household comparison. Withdraw access to one source mid-scan and show incomplete coverage without double counting a login. | No emergency-view entitlement or clean result from partial evidence. A household role alone grants no item access. |
| Narrow · T013 | T012 | T008, T009 | Use T008 and T009 for one owner-led P22 change. Switch the origin after approval, invalidate the candidate and require a fresh site decision before separate save. | No bulk reuse, assistant or weak-password campaign. Keep uncertain acceptance and reassessment unresolved. |
| Narrow · T019 | T018 | T013 | Correlate an alert to the same incident and current report. A material correction reopens only the affected actions and preserves confirmed outcomes. | No guided enrollment or recovery-code change. Reading an alert never establishes a repair. |

| Shared file | Full order | Approved comparison | Required repeat |
| --- | --- | --- | --- |
| `server.ts` | 011/T024 → 012/T006 | 011/T014 → 012/T006 | Repeat prior endpoint and permission checks. Reject an outdated session or callback. |
| `store.ts` | 010/T020 → 012/T002 | 009/T019 → 012/T002 | Re-read the item head and authority. A conflicting revision or unconfirmed write cannot publish. |
| `vault.mjs` | 011/T024 → 012/T006 | 011/T009 → 012/T006 | Switch the selected vault or login mid-return and reject the old result without writing. |

## Incoming dependencies

Each client name identifies a complete set of selected example rows for comparison. Require separate entry and joint results even when the case IDs agree.

| From | Producer → entry → joint case | First | Through Next | Boundary |
| --- | --- | --- | --- | --- |
| [005](../005-mobile-vault-items/delivery-dependencies.md) | P06-03 → P21-04 → P22-04 | Hold joint action | Split client evidence | In Next invalidate an unverified site return before displaying any proposed login update. |
| [006](../006-mobile-organization-and-search/delivery-dependencies.md) | P13-02 → P21-08 → P25-04 | Hold joint action | Hold joint action | Unknown enrollment stays unknown. Leave guided remediation and its positive result open. |
| [009](../009-mobile-account-controls/delivery-dependencies.md) | P30-12 → P21-02 → P21-26 | Hold joint action | Web | First limits public text and replay. Verify eligibility and report corrections separately in Next. |
| [010](../010-mobile-access-continuity/delivery-dependencies.md) | P34-15 → P21-10 → P24-11 | Hold joint action | Hold joint action | Do not persist a resumable offline draft. Without trusted time, retire the candidate and query the original decision. |

## Return checks

The source feature owns the row. Repeat at the last named feature. On loss of authority discard the late result and preserve the last confirmed state.

| Route | Recheck at | First | Through Next | Required result |
| --- | --- | --- | --- | --- |
| P30.1 · same surface | 012 | Hold joint action | Web | An inbox read can change unread status only. Recheck report eligibility and correction history in 012. |
| P30.4 · same surface | 012 | Safeguard only | Safeguard only | Require authenticated review of the current site and revision before opening 012. A notification never authorizes a change. |
| P30.11 · same surface | 012 | Safeguard only | Safeguard only | Expose only a generic public notice. After unlock recheck the active scope and retire stale results in 012. |
| P22.7 → P21.1 | 012 | Hold joint action | Isolate selected rows | Recheck the original scope and permission on return. Discard a stale or mismatched result. |
| P24.8 → P21.1 | 012 | Hold joint action | Hold joint action | Recheck the original scope and permission on return. Discard a stale or mismatched result. |
| P25.6 → P13.4 | 012 | Hold joint action | Hold joint action | Recheck the original scope and permission on return. Discard a stale or mismatched result. |
| P25.9 → P21.1 | 012 | Hold joint action | Hold joint action | Recheck the original scope and permission on return. Discard a stale or mismatched result. |
| P26.9 → P21.1 | 012 | Hold joint action | Hold joint action | Recheck the original scope and permission on return. Discard a stale or mismatched result. |

## Decision status

Brett approved the dependency comparisons and holds above on 2026-12-28 as part of [DR01–DR06](../../requirements/mobile-delivery-dependencies.md#approved-decisions) for design and specification only. The approved task list remains unchanged. Keep the full task open, including omitted partners, and require a separate decision for any wider action. Evidence and execution remain deferred.

[Order and inherited decisions](../../requirements/mobile-delivery-dependencies/order.csv) · [Direct decisions](../../requirements/mobile-delivery-dependencies/decisions.csv) · [Joint checks](../../requirements/mobile-delivery-dependencies/connections.csv) · [Returns](../../requirements/mobile-delivery-dependencies/returns.csv) · [Files](../../requirements/mobile-delivery-dependencies/files.csv)

Previous [011](../011-mobile-family-and-organization/delivery-dependencies.md) · Next feature openWallet 026
