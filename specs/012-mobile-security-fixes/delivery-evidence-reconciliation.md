# 012 · Review and fix security findings

**openPass · Step 09 of 14 · Evidence reconciliation approved by Brett · 2026-12-28 · Design and specification only**

[Approved EC01–EC06](../../requirements/mobile-delivery-evidence-reconciliation.md#approved-decisions) · [Approved handoff](delivery-evidence-handoff.md) · [Readiness](delivery-evidence-readiness.md) · [Cases](../../requirements/mobile-delivery-evidence-reconciliation/cases.csv) · [Packets](../../requirements/mobile-delivery-evidence-reconciliation/packets.csv)

**Scope check** · All 99 adopted scenarios and 321 route and scenario rows matched the written plans. 41 scenarios have a selected target through Next. 216 route and scenario rows stay deferred. Evidence stays open and collection stays on hold.

## A corrected count looks like new work

**Fictional discrepancy** · [P21-23 · Retire superseded advice](../../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#scenario-p21-23-retire-superseded-advice) · US4 · SC-004

Two of three becomes two of two because unstarted advice was withdrawn. A notification dismissal is offered as completion of the third action.

**How to reconcile** · Preserve the original finding and the dated revision. Count only the two confirmed changes. Retire the unstarted recommendation without completion credit. Keep independent work open.

**Limit** · P30.4 stays a guard on both clients. The added P21.1 browser branch cannot establish Vault remediation. If all advice is withdrawn, preserve the retraction without claiming success.

| Expected plan ID | First | Through Next | Destination |
| --- | --- | --- | --- |
| `012-US4-P21-23-P30.4@WEB` | Guard only | Guard only | P30.4 |
| `012-US4-P21-23-P30.4@VAULT` | Guard only | Guard only | P30.4 |
| `012-US4-P21-23-P21.1@WEB` | Outside | Isolate branches | P21.1 |

Read the complete [criterion](../../requirements/mobile-delivery-evidence/cases.csv) on line 578 and match these IDs in [lookup](../../requirements/mobile-delivery-evidence-handoff/lookup.csv). Separate each source and client even when destinations match. No attempt or outcome is recorded.

## Expected inventory

| Scope | Selected routes¹ | Plan IDs | Guard only | Conditional X01 | Task IDs |
| --- | --- | --- | --- | --- | --- |
| First | 7 | 14 | 14 | 0 | 8 |
| Through Next | 105 | 112 | 16 | 0 | 16 |

¹ Count a route once per scenario before splitting it by client. Through Next includes First.

First · `F-012-WEB` (7), `F-012-VAULT` (7). Through Next · `N-012-WEB` (105), `N-012-VAULT` (7).

- Separate guard and behavior outcomes for `P21-13@WEB`, `P21-18@WEB`, `P21-20@WEB`, `P21-22@WEB`, `P21-23@WEB`, `P21-25@WEB`. A safeguard cannot stand in for a successful action.

### Client attribution

| Packet | Split these path lines | Keep these tasks on the split line | Exclude these entire path lines |
| --- | --- | --- | --- |
| `N-012-VAULT` | — | — | 281, 282, 283, 284, 290, 291, 292, 293 |

These are additional client restrictions within the selected feature. Numbers refer to [readiness paths](../../requirements/mobile-delivery-evidence-readiness/paths.csv). Keep the existing scope exclusions and use [packets](../../requirements/mobile-delivery-evidence-reconciliation/packets.csv) for exact task assignments. No files are removed.

## Returning a discrepancy

| Compare here | First | Through Next |
| --- | --- | --- |
| 005 → 012 | F-D005-012 · Absent | N-D005-012 · Paired · split clients |
| 006 → 012 | F-D006-012 · Absent | N-D006-012 · Absent |
| 009 → 012 | F-D009-012 · Absent | N-D009-012 · Paired |
| 010 → 012 | F-D010-012 · Absent | N-D010-012 · Absent |
| P30.1 → P30.1 | F-RP30.1 · Absent | N-RP30.1 · Paired |
| P30.4 → P30.4 | F-RP30.4 · Limit | N-RP30.4 · Limit |
| P30.11 → P30.11 | F-RP30.11 · Limit | N-RP30.11 · Limit |
| P22.7 → P21.1 | F-RP22.7 · Absent | N-RP22.7 · Partial |
| P24.8 → P21.1 | F-RP24.8 · Absent | N-RP24.8 · Absent |
| P25.6 → P13.4 | F-RP25.6 · Absent | N-RP25.6 · Absent |
| P25.9 → P21.1 | F-RP25.9 · Absent | N-RP25.9 · Absent |
| P26.9 → P21.1 | F-RP26.9 · Absent | N-RP26.9 · Absent |

These are route-level comparisons. Check each client in [comparisons](../../requirements/mobile-delivery-evidence-reconciliation/comparisons.csv), including empty sides and additional holds. A paired route cannot establish a joint outcome by itself.

**[Rechecks](../../requirements/mobile-delivery-evidence-reconciliation/rechecks.csv)** · Added 2 · Changed contributors 2 · New in Next 3 · Reassess 2 · Repeat with returned inputs 2 · Same contributors 2 · Still outside 1. Trace the affected plans in both scopes before any reuse.

For `F012-T002`, include `004/T009`, `004/T010`, `004/T011`, `004/T022`, `005/T021`, `006/T009`, `006/T019`, `006/T020`, `006/T021`, `009/T019`, `010/T014` beyond the retained predecessors. Verify the approved comparison order before carrying a result forward.

Keep [mobile items 3.1, 3.2, 3.3](../../openspec/changes/define-mobile-security-fixes/tasks.md) open. Use the [existing transfer sheet](../../requirements/mobile-delivery-evidence-handoff/transfer.md) only under future authorization. Identify the disputed record, applicable version, confirmed and uncertain effects, responsible authority and next permitted lookup.

Previous [011](../011-mobile-family-and-organization/delivery-evidence-reconciliation.md) · Next openWallet 026
