# 008 · Move and back up Personal

**openPass · Step 05 of 14 · Evidence reconciliation approved by Brett · 2026-12-28 · Design and specification only**

[Approved EC01–EC06](../../requirements/mobile-delivery-evidence-reconciliation.md#approved-decisions) · [Approved handoff](delivery-evidence-handoff.md) · [Readiness](delivery-evidence-readiness.md) · [Cases](../../requirements/mobile-delivery-evidence-reconciliation/cases.csv) · [Packets](../../requirements/mobile-delivery-evidence-reconciliation/packets.csv)

**Scope check** · All 31 adopted scenarios and 114 route and scenario rows matched the written plans. 19 scenarios have a selected target through Next. 57 route and scenario rows stay deferred. Evidence stays open and collection stays on hold.

## The sum is right but a row is missing

**Fictional discrepancy** · [P36-08 · Reconcile a partial import](../../openspec/changes/define-mobile-data-portability/specs/mobile-data-portability/spec.md#scenario-p36-08-reconcile-a-partial-import) · US1 · SC-001

A five-row summary counts one confirmed alias twice and omits another. The displayed total is five.

**How to reconcile** · Compare row identities with the original reviewed CSV transaction. Track added, updated, skipped, failed and unresolved separately. Count each reviewed row once. Refer the missing row for status lookup without resubmitting the file.

**Limit** · Keep the source untouched. Match the original 004 import before retrying eligible rows. A reconciled count cannot establish backup readability, automatic scheduling or deletion eligibility.

| Expected plan ID | First | Through Next | Destination |
| --- | --- | --- | --- |
| `008-US1-P36-08-P36.12@WEB` | Outside | Behavior | P36.12 |

Read the complete [criterion](../../requirements/mobile-delivery-evidence/cases.csv) on line 285 and match these IDs in [lookup](../../requirements/mobile-delivery-evidence-handoff/lookup.csv). Separate each source and client even when destinations match. No attempt or outcome is recorded.

## Expected inventory

| Scope | Selected routes¹ | Plan IDs | Guard only | Conditional X01 | Task IDs |
| --- | --- | --- | --- | --- | --- |
| First | 0 | 0 | 0 | 0 | 0 |
| Through Next | 57 | 57 | 6 | 0 | 19 |

¹ Count a route once per scenario before splitting it by client. Through Next includes First.

First has no packet. Preserve all exclusions. Through Next · `N-008-WEB` (57).

## Returning a discrepancy

| Compare here | First | Through Next |
| --- | --- | --- |
| 004 → 008 | F-D004-008 · Absent | N-D004-008 · Paired |
| 005 → 008 | F-D005-008 · Absent | N-D005-008 · Limit |
| 006 → 008 | F-D006-008 · Absent | N-D006-008 · Paired |
| P37.15 → P36.18 | F-RP37.15 · Absent | N-RP37.15 · Paired · branch only |

These are route-level comparisons. Check each client in [comparisons](../../requirements/mobile-delivery-evidence-reconciliation/comparisons.csv), including empty sides and additional holds. A paired route cannot establish a joint outcome by itself.

**[Rechecks](../../requirements/mobile-delivery-evidence-reconciliation/rechecks.csv)** · Added 3 · New in Next 8. Trace the affected plans in both scopes before any reuse.

For `N008-T014`, include `008/T011` beyond the retained predecessors. Verify the approved comparison order before carrying a result forward.

Keep [mobile items 3.1, 3.2, 3.3](../../openspec/changes/define-mobile-data-portability/tasks.md) open. Use the [existing transfer sheet](../../requirements/mobile-delivery-evidence-handoff/transfer.md) only under future authorization. Identify the disputed record, applicable version, confirmed and uncertain effects, responsible authority and next permitted lookup.

Previous [007](../007-mobile-sharing/delivery-evidence-reconciliation.md) · Next [009](../009-mobile-account-controls/delivery-evidence-reconciliation.md)
