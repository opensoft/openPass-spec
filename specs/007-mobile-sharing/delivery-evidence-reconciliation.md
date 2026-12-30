# 007 · Share a login or a vault

**openPass · Step 04 of 14 · Evidence reconciliation approved by Brett · 2026-12-28 · Design and specification only**

[Approved EC01–EC06](../../requirements/mobile-delivery-evidence-reconciliation.md#approved-decisions) · [Approved handoff](delivery-evidence-handoff.md) · [Readiness](delivery-evidence-readiness.md) · [Cases](../../requirements/mobile-delivery-evidence-reconciliation/cases.csv) · [Packets](../../requirements/mobile-delivery-evidence-reconciliation/packets.csv)

**Scope check** · All 47 adopted scenarios and 155 route and scenario rows matched the written plans. 46 scenarios have a selected target through Next. 5 route and scenario rows stay deferred. Evidence stays open and collection stays on hold.

## Two lists disagree about a link

**Fictional discrepancy** · [P17-10 · Reconcile link status across lists](../../openspec/changes/define-mobile-sharing/specs/mobile-sharing/spec.md#scenario-p17-10-reconcile-link-status-across-lists) · US1 · SC-001

The reply to a revocation is lost. Sent reports completion while Expiring still offers the earlier action. Another link to the same recipient exists.

**How to reconcile** · Match the link alias, operation and revision across both lists. Keep that link in Checking status until its authoritative outcome is known. Require one history change for one confirmed effect. Leave the other link alone.

**Limit** · Do not repeat the change to make the displays agree. Preserve earlier copies as a separate exposure. A list update cannot establish a membership change or completed key rotation.

| Expected plan ID | First | Through Next | Destination |
| --- | --- | --- | --- |
| `007-US1-P17-10-P17.4@WEB` | Outside | Behavior | P17.4 |
| `007-US1-P17-10-P17.6@WEB` | Outside | Behavior | P17.6 |
| `007-US1-P17-10-P17.7@WEB` | Outside | Behavior | P18.10 |
| `007-US1-P17-10-P17.8@WEB` | Outside | Behavior | P17.8 |
| `007-US1-P17-10-P17.12@WEB` | Outside | Behavior | P17.12 |

Read the complete [criterion](../../requirements/mobile-delivery-evidence/cases.csv) on line 240 and match these IDs in [lookup](../../requirements/mobile-delivery-evidence-handoff/lookup.csv). Separate each source and client even when destinations match. No attempt or outcome is recorded.

## Expected inventory

| Scope | Selected routes¹ | Plan IDs | Guard only | Conditional X01 | Task IDs |
| --- | --- | --- | --- | --- | --- |
| First | 0 | 0 | 0 | 0 | 0 |
| Through Next | 150 | 150 | 0 | 0 | 21 |

¹ Count a route once per scenario before splitting it by client. Through Next includes First.

First has no packet. Preserve all exclusions. Through Next · `N-007-WEB` (150).

- Keep the 4 later plans that land on MVP destinations out of First. The approved scope controls entry.

## Returning a discrepancy

| Compare here | First | Through Next |
| --- | --- | --- |
| 004 → 007 | F-D004-007 · Absent | N-D004-007 · Paired |
| 005 → 007 | F-D005-007 · Absent | N-D005-007 · Paired |
| P17.7 → P18.10 | F-RP17.7 · Absent | N-RP17.7 · Paired |
| P18.12 → P03.1 | F-RP18.12 · Absent | N-RP18.12 · Paired |
| P19.7 → P02.5 | F-RP19.7 · Absent | N-RP19.7 · Paired |

These are route-level comparisons. Check each client in [comparisons](../../requirements/mobile-delivery-evidence-reconciliation/comparisons.csv), including empty sides and additional holds. A paired route cannot establish a joint outcome by itself.

**[Rechecks](../../requirements/mobile-delivery-evidence-reconciliation/rechecks.csv)** · New in Next 5. Trace the affected plans in both scopes before any reuse.

The [3.1 specification review](../../openspec/changes/define-mobile-sharing/design.md#implementation-handoff-review) is complete; keep [mobile items 3.2 and 3.3](../../openspec/changes/define-mobile-sharing/tasks.md) open. Use the [existing transfer sheet](../../requirements/mobile-delivery-evidence-handoff/transfer.md) only under future authorization. Identify the disputed record, applicable version, confirmed and uncertain effects, responsible authority and next permitted lookup.

Previous [006](../006-mobile-organization-and-search/delivery-evidence-reconciliation.md) · Next [008](../008-mobile-data-portability/delivery-evidence-reconciliation.md)
