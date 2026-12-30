# 004 · Sign in and open Personal

**openPass · Step 01 of 14 · Evidence reconciliation approved by Brett · 2026-12-28 · Design and specification only**

[Approved EC01–EC06](../../requirements/mobile-delivery-evidence-reconciliation.md#approved-decisions) · [Approved handoff](delivery-evidence-handoff.md) · [Readiness](delivery-evidence-readiness.md) · [Cases](../../requirements/mobile-delivery-evidence-reconciliation/cases.csv) · [Packets](../../requirements/mobile-delivery-evidence-reconciliation/packets.csv)

**Scope check** · All 79 adopted scenarios and 117 route and scenario rows matched the written plans. 77 scenarios have a selected target through Next. 6 route and scenario rows stay deferred. Evidence stays open and collection stays on hold.

## Two routes, one destination

**Fictional discrepancy** · [M05-03 · Create and continue](../../openspec/changes/define-mobile-onboarding/specs/mobile-onboarding/spec.md#scenario-m05-03-create-and-continue) · US1 · SC-001

The browser packet lists the P01.6 start twice. Its total is correct, but the P02.7 return to P01.6 has no reference.

**How to reconcile** · Flag the repeated entry and the missing return separately. Require the return context and one authoritative Personal identity. An unlocked home screen cannot establish the source route or a second creation.

**Limit** · Keep phone unlock and kit activation separate. Reconcile F004-T013 with the returning import input before carrying its earlier restriction into Next.

| Expected plan ID | First | Through Next | Destination |
| --- | --- | --- | --- |
| `004-US1-M05-03-P01.6@WEB` | Behavior | Behavior | P01.6 |
| `004-US1-M05-03-P01.6@VAULT` | Behavior | Behavior | P01.6 |
| `004-US1-M05-03-P02.7@WEB` | Behavior | Behavior | P01.6 |
| `004-US1-M05-03-P02.7@VAULT` | Behavior | Behavior | P01.6 |

Read the complete [criterion](../../requirements/mobile-delivery-evidence/cases.csv) on line 23 and match these IDs in [lookup](../../requirements/mobile-delivery-evidence-handoff/lookup.csv). Separate each source and client even when destinations match. No attempt or outcome is recorded.

## Expected inventory

| Scope | Selected routes¹ | Plan IDs | Guard only | Conditional X01 | Task IDs |
| --- | --- | --- | --- | --- | --- |
| First | 99 | 181 | 8 | 0 | 21 |
| Through Next | 111 | 193 | 8 | 0 | 22 |

¹ Count a route once per scenario before splitting it by client. Through Next includes First.

First · `F-004-WEB` (82), `F-004-VAULT` (99). Through Next · `N-004-WEB` (94), `N-004-VAULT` (99).

- 12 groups share a scenario, client and destination across 28 different source plans. Keep all IDs. For example, compare `004-US1-M05-03-P01.6@WEB`, `004-US1-M05-03-P02.7@WEB`.
- Keep the 2 later plans that land on MVP destinations out of First. The approved scope controls entry.

### Client attribution

| Packet | Split these path lines | Keep these tasks on the split line | Exclude these entire path lines |
| --- | --- | --- | --- |
| `N-004-VAULT` | 162 | 004/T006, 004/T008, 004/T009, 004/T010, 004/T011, 004/T013 | — |

These are additional client restrictions within the selected feature. Numbers refer to [readiness paths](../../requirements/mobile-delivery-evidence-readiness/paths.csv). Keep the existing scope exclusions and use [packets](../../requirements/mobile-delivery-evidence-reconciliation/packets.csv) for exact task assignments. No files are removed.

## Returning a discrepancy

| Compare here | First | Through Next |
| --- | --- | --- |
| P01.8 → P02.3 | F-RP01.8 · Paired | N-RP01.8 · Paired |
| P01.10 → P02.4 | F-RP01.10 · Paired | N-RP01.10 · Paired |
| P01.17 → P02.1 | F-RP01.17 · Partial | N-RP01.17 · Partial |
| P01.18 → P03.1 | F-RP01.18 · Paired | N-RP01.18 · Paired |
| P02.7 → P01.6 | F-RP02.7 · Paired · branch only | N-RP02.7 · Paired · branch only |
| P02.9 → P03.1 | F-RP02.9 · Paired | N-RP02.9 · Paired |

These are route-level comparisons. Check each client in [comparisons](../../requirements/mobile-delivery-evidence-reconciliation/comparisons.csv), including empty sides and additional holds. A paired route cannot establish a joint outcome by itself.

**[Rechecks](../../requirements/mobile-delivery-evidence-reconciliation/rechecks.csv)** · Repeat with returned inputs 1. Trace the affected plans in both scopes before any reuse.

For `F004-T013`, include `004/T011` beyond the retained predecessors. Verify the approved comparison order before carrying a result forward.

Keep [mobile items 2.2, 2.3, 2.4, 2.5](../../openspec/changes/define-mobile-onboarding/tasks.md) open. Use the [existing transfer sheet](../../requirements/mobile-delivery-evidence-handoff/transfer.md) only under future authorization. Identify the disputed record, applicable version, confirmed and uncertain effects, responsible authority and next permitted lookup.

Next [005](../005-mobile-vault-items/delivery-evidence-reconciliation.md)
