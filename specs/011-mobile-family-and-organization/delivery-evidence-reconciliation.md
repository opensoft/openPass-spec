# 011 · Manage membership, succession and recovery

**openPass · Step 08 of 14 · Evidence reconciliation approved by Brett · 2026-12-28 · Design and specification only**

[Approved EC01–EC06](../../requirements/mobile-delivery-evidence-reconciliation.md#approved-decisions) · [Approved handoff](delivery-evidence-handoff.md) · [Readiness](delivery-evidence-readiness.md) · [Cases](../../requirements/mobile-delivery-evidence-reconciliation/cases.csv) · [Packets](../../requirements/mobile-delivery-evidence-reconciliation/packets.csv)

**Scope check** · All 49 adopted scenarios and 138 route and scenario rows matched the written plans. 13 scenarios have a selected target through Next. 112 route and scenario rows stay deferred. Evidence stays open and collection stays on hold.

## A late invitation conflicts with withdrawal

**Fictional discrepancy** · [P38-07 · Resolve the original invitation once](../../openspec/changes/define-mobile-family-and-organization/specs/mobile-family-and-organization/spec.md#scenario-p38-07-resolve-the-original-invitation-once) · US1 · SC-001

A pending invitation disappears and the household count rises, but the intended recipient opened an earlier revision after withdrawal.

**How to reconcile** · Reconcile the current household, intended actor, invitation version, deadline and effective service decision. Require verified explicit acceptance before crediting a membership addition. Tie pending and active counts to the same transition.

**Limit** · A stale or closed invitation cannot add a member. Preserve independent vault grants and recovery settings. Keep household succession separate from invitations and company administration.

| Expected plan ID | First | Through Next | Destination |
| --- | --- | --- | --- |
| `011-US1-P38-07-P38.2@WEB` | Outside | Behavior | P38.2 |
| `011-US1-P38-07-P38.3@WEB` | Outside | Behavior | P38.3 |

Read the complete [criterion](../../requirements/mobile-delivery-evidence/cases.csv) on line 440 and match these IDs in [lookup](../../requirements/mobile-delivery-evidence-handoff/lookup.csv). Separate each source and client even when destinations match. No attempt or outcome is recorded.

## Expected inventory

| Scope | Selected routes¹ | Plan IDs | Guard only | Conditional X01 | Task IDs |
| --- | --- | --- | --- | --- | --- |
| First | 0 | 0 | 0 | 0 | 0 |
| Through Next | 26 | 26 | 0 | 0 | 13 |

¹ Count a route once per scenario before splitting it by client. Through Next includes First.

First has no packet. Preserve all exclusions. Through Next · `N-011-WEB` (26).

## Returning a discrepancy

| Compare here | First | Through Next |
| --- | --- | --- |
| 007 → 011 | F-D007-011 · Absent | N-D007-011 · Absent |
| 009 → 011 | F-D009-011 · Absent | N-D009-011 · Absent |
| 010 → 011 | F-D010-011 · Absent | N-D010-011 · Absent |

These are route-level comparisons. Check each client in [comparisons](../../requirements/mobile-delivery-evidence-reconciliation/comparisons.csv), including empty sides and additional holds. A paired route cannot establish a joint outcome by itself.

**[Rechecks](../../requirements/mobile-delivery-evidence-reconciliation/rechecks.csv)** · Added 2 · New in Next 6 · Still outside 4. Trace the affected plans in both scopes before any reuse.

For `N011-T009`, include `004/T010`, `007/T019`, `008/T016`, `009/T019`, `010/T010`, `010/T014`, `011/T005`, `011/T006` beyond the retained predecessors. Verify the approved comparison order before carrying a result forward.

Keep [mobile items 3.1, 3.2, 3.3](../../openspec/changes/define-mobile-family-and-organization/tasks.md) open. Use the [existing transfer sheet](../../requirements/mobile-delivery-evidence-handoff/transfer.md) only under future authorization. Identify the disputed record, applicable version, confirmed and uncertain effects, responsible authority and next permitted lookup.

Previous [010](../010-mobile-access-continuity/delivery-evidence-reconciliation.md) · Next [012](../012-mobile-security-fixes/delivery-evidence-reconciliation.md)
