# 010 · Recover access and limit device exposure

**openPass · Step 07 of 14 · Evidence reconciliation approved by Brett · 2026-12-28 · Design and specification only**

[Approved EC01–EC06](../../requirements/mobile-delivery-evidence-reconciliation.md#approved-decisions) · [Approved handoff](delivery-evidence-handoff.md) · [Readiness](delivery-evidence-readiness.md) · [Cases](../../requirements/mobile-delivery-evidence-reconciliation/cases.csv) · [Packets](../../requirements/mobile-delivery-evidence-reconciliation/packets.csv)

**Scope check** · All 64 adopted scenarios and 273 route and scenario rows matched the written plans. 34 scenarios have a selected target through Next. 148 route and scenario rows stay deferred. Evidence stays open and collection stays on hold.

## Recovery appears complete on another route

**Fictional discrepancy** · [P31-04 · Recover access](../../openspec/changes/define-mobile-access-continuity/specs/mobile-access-continuity/spec.md#scenario-p31-04-recover-access) · US1 · SC-001

P02.14 and P31.9 lead to the same place. An unlocked device is offered as proof that the replacement access was confirmed and every other device retired.

**How to reconcile** · Match each source separately to current owner authority, the original recovery operation and the confirmed credential change. Compare retained item state and retirement independently. Treat a disconnected device as unresolved until supported.

**Limit** · Keep the original passphrase unchanged on invalid proof. A missing reply calls for an authorized status lookup. Neither a helper decision nor a second submission can resolve it.

| Expected plan ID | First | Through Next | Destination |
| --- | --- | --- | --- |
| `010-US1-P31-04-P02.14@WEB` | Behavior | Behavior | P31.9 |
| `010-US1-P31-04-P02.14@VAULT` | Behavior | Behavior | P31.9 |
| `010-US1-P31-04-P31.8@WEB` | Behavior | Behavior | P31.8 |
| `010-US1-P31-04-P31.8@VAULT` | Behavior | Behavior | P31.8 |
| `010-US1-P31-04-P31.9@WEB` | Behavior | Behavior | P31.9 |
| `010-US1-P31-04-P31.9@VAULT` | Behavior | Behavior | P31.9 |
| `010-US1-P31-04-P31.10@WEB` | Behavior | Behavior | P31.10 |
| `010-US1-P31-04-P31.10@VAULT` | Behavior | Behavior | P31.10 |
| `010-US1-P31-04-P31.11@WEB` | Behavior | Behavior | P31.11 |
| `010-US1-P31-04-P31.11@VAULT` | Behavior | Behavior | P31.11 |

Read the complete [criterion](../../requirements/mobile-delivery-evidence/cases.csv) on line 374 and match these IDs in [lookup](../../requirements/mobile-delivery-evidence-handoff/lookup.csv). Separate each source and client even when destinations match. No attempt or outcome is recorded.

## Expected inventory

| Scope | Selected routes¹ | Plan IDs | Guard only | Conditional X01 | Task IDs |
| --- | --- | --- | --- | --- | --- |
| First | 125 | 245 | 0 | 0 | 15 |
| Through Next | 125 | 245 | 0 | 0 | 15 |

¹ Count a route once per scenario before splitting it by client. Through Next includes First.

First · `F-010-WEB` (120), `F-010-VAULT` (125). Through Next · `N-010-WEB` (120), `N-010-VAULT` (125).

- 4 groups share a scenario, client and destination across 8 different source plans. Keep all IDs. For example, compare `010-US1-P31-01-P02.13@WEB`, `010-US1-P31-01-P31.1@WEB`.
- Keep all 7 deferred MVP source rows outside both scopes.

## Returning a discrepancy

| Compare here | First | Through Next |
| --- | --- | --- |
| 004 → 010 | F-D004-010 · Paired | N-D004-010 · Paired |
| 005 → 010 | F-D005-010 · Absent | N-D005-010 · Absent |
| 008 → 010 | F-D008-010 · Absent | N-D008-010 · Partial |
| 009 → 010 | F-D009-010 · Partial | N-D009-010 · Partial |
| P01.12 → P31.1 | F-RP01.12 · Paired · branch only | N-RP01.12 · Paired · branch only |
| P02.13 → P31.1 | F-RP02.13 · Paired · branch only | N-RP02.13 · Paired · branch only |
| P02.14 → P31.9 | F-RP02.14 · Paired · branch only | N-RP02.14 · Paired · branch only |
| P02.16 → P34.1 | F-RP02.16 · Absent | N-RP02.16 · Absent |
| P32.9 → P29.1 | F-RP32.9 · Paired · branch only | N-RP32.9 · Paired · branch only |
| P33.5 → P02.5 | F-RP33.5 · Paired · branch only | N-RP33.5 · Paired · branch only |
| P33.6 → P31.9 | F-RP33.6 · Paired · branch only | N-RP33.6 · Paired · branch only |
| P33.9 → P02.3 | F-RP33.9 · Paired | N-RP33.9 · Paired |
| P33.10 → P02.4 | F-RP33.10 · Paired | N-RP33.10 · Paired |

These are route-level comparisons. Check each client in [comparisons](../../requirements/mobile-delivery-evidence-reconciliation/comparisons.csv), including empty sides and additional holds. A paired route cannot establish a joint outcome by itself.

**[Rechecks](../../requirements/mobile-delivery-evidence-reconciliation/rechecks.csv)** · Changed contributors 2 · Reassess 1 · Repeat with returned inputs 3 · Same contributors 9 · Still outside 3. Trace the affected plans in both scopes before any reuse.

For `F010-T001`, include `004/T009`, `004/T011`, `006/T009`, `006/T019`, `006/T020`, `006/T021` beyond the retained predecessors. Verify the approved comparison order before carrying a result forward.

Keep [mobile items 3.1, 3.2, 3.3](../../openspec/changes/define-mobile-access-continuity/tasks.md) open. Use the [existing transfer sheet](../../requirements/mobile-delivery-evidence-handoff/transfer.md) only under future authorization. Identify the disputed record, applicable version, confirmed and uncertain effects, responsible authority and next permitted lookup.

Previous [009](../009-mobile-account-controls/delivery-evidence-reconciliation.md) · Next [011](../011-mobile-family-and-organization/delivery-evidence-reconciliation.md)
