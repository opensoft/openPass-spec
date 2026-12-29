# 006 · Find, organize and recover items

**openPass · Step 03 of 14 · Evidence reconciliation approved by Brett · 2026-12-28 · Design and specification only**

[Approved EC01–EC06](../../requirements/mobile-delivery-evidence-reconciliation.md#approved-decisions) · [Approved handoff](delivery-evidence-handoff.md) · [Readiness](delivery-evidence-readiness.md) · [Cases](../../requirements/mobile-delivery-evidence-reconciliation/cases.csv) · [Packets](../../requirements/mobile-delivery-evidence-reconciliation/packets.csv)

**Scope check** · All 67 adopted scenarios and 104 route and scenario rows matched the written plans. 55 scenarios have a selected target through Next. 12 route and scenario rows stay deferred. Evidence stays open and collection stays on hold.

## An old revision conflicts with current policy

**Fictional discrepancy** · [P15-06 · Restore without rewriting history](../../openspec/changes/define-mobile-organization-and-search/specs/mobile-organization-and-search/spec.md#scenario-p15-06-restore-without-rewriting-history) · US3 · SC-003

The packet contains a successful restore and an import refusal. Neither addresses a field that became prohibited after the selected revision.

**How to reconcile** · Require a separate current-policy refusal with categories only, zero disclosure, zero writes and unchanged history. Return a changed head for fresh review. Retain the successful authorized branch separately.

**Limit** · Withhold full P15-06 and N-D005-006@WEB. P08-12 is an import check. Keep P08-13 deferred and require a new scope decision before any separate card operation.

| Expected plan ID | First | Through Next | Destination |
| --- | --- | --- | --- |
| `006-US3-P15-06-P15.3@WEB` | Outside | Behavior | P15.3 |

Read the complete [criterion](../../requirements/mobile-delivery-evidence/cases.csv) on line 226 and match these IDs in [lookup](../../requirements/mobile-delivery-evidence-handoff/lookup.csv). Separate each source and client even when destinations match. No attempt or outcome is recorded.

## Expected inventory

| Scope | Selected routes¹ | Plan IDs | Guard only | Conditional X01 | Task IDs |
| --- | --- | --- | --- | --- | --- |
| First | 27 | 27 | 0 | 0 | 12 |
| Through Next | 92 | 92 | 0 | 0 | 20 |

¹ Count a route once per scenario before splitting it by client. Through Next includes First.

First · `F-006-WEB` (27). Through Next · `N-006-WEB` (92).

- Keep the 11 later plans that land on MVP destinations out of First. The approved scope controls entry.

## Returning a discrepancy

| Compare here | First | Through Next |
| --- | --- | --- |
| 004 → 006 | F-D004-006 · Paired | N-D004-006 · Paired |
| 005 → 006 | F-D005-006 · Absent | N-D005-006 · Paired · held |
| P13.2 → P04.1 | F-RP13.2 · Absent | N-RP13.2 · Paired |
| P14.1 → P03.1 | F-RP14.1 · Absent | N-RP14.1 · Paired |
| P15.10 → P03.1 | F-RP15.10 · Partial | N-RP15.10 · Paired |
| P16.1 → P03.1 | F-RP16.1 · Paired | N-RP16.1 · Paired |
| P16.7 → P02.1 | F-RP16.7 · Partial | N-RP16.7 · Partial |

These are route-level comparisons. Check each client in [comparisons](../../requirements/mobile-delivery-evidence-reconciliation/comparisons.csv), including empty sides and additional holds. A paired route cannot establish a joint outcome by itself.

**[Rechecks](../../requirements/mobile-delivery-evidence-reconciliation/rechecks.csv)** · Changed contributors 3 · New in Next 1 · Reassess 2 · Repeat with returned inputs 6 · Same contributors 3. Trace the affected plans in both scopes before any reuse.

For `F006-T002`, include `005/T010`, `005/T011` beyond the retained predecessors. Verify the approved comparison order before carrying a result forward.

Keep [mobile items 3.1, 3.2, 3.3](../../openspec/changes/define-mobile-organization-and-search/tasks.md) open. Use the [existing transfer sheet](../../requirements/mobile-delivery-evidence-handoff/transfer.md) only under future authorization. Identify the disputed record, applicable version, confirmed and uncertain effects, responsible authority and next permitted lookup.

Previous [005](../005-mobile-vault-items/delivery-evidence-reconciliation.md) · Next [007](../007-mobile-sharing/delivery-evidence-reconciliation.md)
