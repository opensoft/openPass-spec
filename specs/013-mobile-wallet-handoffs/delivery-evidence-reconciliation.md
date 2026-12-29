# 013 · Connect passkey and agent sign-ins

**openPass · Step 14 of 14 · Evidence reconciliation approved by Brett · 2026-12-28 · Design and specification only**

[Approved EC01–EC06](../../requirements/mobile-delivery-evidence-reconciliation.md#approved-decisions) · [Approved handoff](delivery-evidence-handoff.md) · [Readiness](delivery-evidence-readiness.md) · [Cases](../../requirements/mobile-delivery-evidence-reconciliation/cases.csv) · [Packets](../../requirements/mobile-delivery-evidence-reconciliation/packets.csv)

**Scope check** · All 27 adopted scenarios and 100 route and scenario rows matched the written plans. 12 scenarios have a selected target through Next. 54 route and scenario rows stay deferred. Evidence stays open and collection stays on hold.

## A recent lookup is offered as sign-in proof

**Fictional discrepancy** · [X01-09 · Complete a web sign-in](../../openspec/changes/define-mobile-wallet-handoffs/specs/mobile-wallet-handoffs/spec.md#scenario-x01-09-complete-a-web-sign-in) · US2 · SC-002

A status reference is less than a minute old but the initiating origin, account or request changed before return.

**How to reconcile** · Reject the stale association. Compare the original requester, tenant, login revision, separate account choice and wallet confirmation. A status lookup cannot prove a ceremony. After cancellation require safe focus return without an assertion.

**Limit** · Keep positive X01 withheld on both clients. Retain the two N-D004-013 holds, the split 005 input and the provider and consumer checks. Keep passkeys in openWallet, standalone access in openPass and all X02 work deferred.

| Expected plan ID | First | Through Next | Destination |
| --- | --- | --- | --- |
| `013-US2-X01-09-X01.9@WEB` | Outside | X01 conditional | X01.9 |
| `013-US2-X01-09-X01.10@WEB` | Outside | X01 conditional | X01.10 |
| `013-US2-X01-09-X01.11@WEB` | Outside | X01 conditional | X01.11 |

Read the complete [criterion](../../requirements/mobile-delivery-evidence/cases.csv) on line 594 and match these IDs in [lookup](../../requirements/mobile-delivery-evidence-handoff/lookup.csv). Separate each source and client even when destinations match. No attempt or outcome is recorded.

## Expected inventory

| Scope | Selected routes¹ | Plan IDs | Guard only | Conditional X01 | Task IDs |
| --- | --- | --- | --- | --- | --- |
| First | 15 | 29 | 29 | 0 | 8 |
| Through Next | 46 | 77 | 29 | 48 | 13 |

¹ Count a route once per scenario before splitting it by client. Through Next includes First.

First · `F-013-WEB` (14), `F-013-VAULT` (15). Through Next · `N-013-WEB` (40), `N-013-VAULT` (37).

- Keep the 48 later plans that land on MVP destinations out of First. The approved scope controls entry.
- Keep all 4 deferred MVP source rows outside both scopes.

## Returning a discrepancy

| Compare here | First | Through Next |
| --- | --- | --- |
| 004 → 013 | F-D004-013 · Absent | N-D004-013 · Paired · held |
| 005 → 013 | F-D005-013 · Absent | N-D005-013 · Paired · split clients |
| 009 → 013 | F-D009-013 · Limit | N-D009-013 · Limit |
| 026 → 013 | F-D026-013 · Limit | N-D026-013 · Limit |
| 027 → 013 | F-D027-013 · Absent | N-D027-013 · Absent |
| 028 → 013 | F-D028-013 · Absent | N-D028-013 · Absent |
| 029 → 013 | F-D029-013 · Absent | N-D029-013 · Absent |
| X01.5 → P04.1 | F-RX01.5 · Limit | N-RX01.5 · Partial |
| X01.18 → P03.1 | F-RX01.18 · Limit | N-RX01.18 · Limit |
| W01.13 → X01.1 | F-RW01.13 · Limit | N-RW01.13 · Partial |
| W12.9 → X02.3 | F-RW12.9 · Absent | N-RW12.9 · Absent |

These are route-level comparisons. Check each client in [comparisons](../../requirements/mobile-delivery-evidence-reconciliation/comparisons.csv), including empty sides and additional holds. A paired route cannot establish a joint outcome by itself.

**[Rechecks](../../requirements/mobile-delivery-evidence-reconciliation/rechecks.csv)** · Changed contributors 1 · New in Next 4 · Reassess 2 · Same contributors 2. Trace the affected plans in both scopes before any reuse.

For `F013-T008`, include `004/T009`, `004/T010`, `004/T011`, `004/T022`, `005/T008`, `005/T021`, `006/T009`, `006/T019`, `006/T020`, `006/T021`, `009/T017`, `009/T019`, `009/T021`, `010/T006`, `010/T007`, `010/T008`, `010/T010`, `010/T014`, `010/T022`, `012/T002`, `013/T005`, `013/T006` beyond the retained predecessors. Verify the approved comparison order before carrying a result forward.

Keep [mobile items 3.1, 3.2, 3.3](../../openspec/changes/define-mobile-wallet-handoffs/tasks.md) open. Reconcile the 14 openWallet lookup and provider items separately from the openPass consumer item. Use the [existing transfer sheet](../../requirements/mobile-delivery-evidence-handoff/transfer.md) only under future authorization. Identify the disputed record, applicable version, confirmed and uncertain effects, responsible authority and next permitted lookup.

Previous openWallet 029 · [Combined approval](../../requirements/mobile-delivery-evidence-reconciliation.md#approved-decisions)
