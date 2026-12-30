# 005 · Save and use private items

**openPass · Step 02 of 14 · Evidence reconciliation approved by Brett · 2026-12-28 · Design and specification only**

[Approved EC01–EC06](../../requirements/mobile-delivery-evidence-reconciliation.md#approved-decisions) · [Approved handoff](delivery-evidence-handoff.md) · [Readiness](delivery-evidence-readiness.md) · [Cases](../../requirements/mobile-delivery-evidence-reconciliation/cases.csv) · [Packets](../../requirements/mobile-delivery-evidence-reconciliation/packets.csv)

**Scope check** · All 83 adopted scenarios and 107 route and scenario rows matched the written plans. 46 scenarios have a selected target through Next. 37 route and scenario rows stay deferred. Evidence stays open and collection stays on hold.

## A shared rules file covers different callers

**Fictional discrepancy** · [P06-03 · Invalidate the request](../../openspec/changes/define-mobile-vault-items/specs/mobile-vault-items/spec.md#scenario-p06-03-invalidate-the-request) · US1 · SC-001

One summary for the login rules file is offered for both the changed browser origin and a changed Android requester.

**How to reconcile** · Separate the exact source, client and assertion. For P06.2 require the Autofill caller and independent counts for fill and save. A missing response leaves the effect unknown. Preserve the browser result only for its verified origin.

**Limit** · Do not transfer the browser result to FILL or VAULT. Keep 005 → 012 split by client and keep the separate 005 → 013 sign-in restriction.

| Expected plan ID | First | Through Next | Destination |
| --- | --- | --- | --- |
| `005-US1-P06-03-P06.1@WEB` | Isolate branches | Isolate branches | P06.1 |
| `005-US1-P06-03-P06.2@FILL` | Isolate branches | Isolate branches | P06.2 |
| `005-US1-P06-03-P06.3@WEB` | Isolate branches | Isolate branches | P06.3 |
| `005-US1-P06-03-P06.3@FILL` | Isolate branches | Isolate branches | P06.3 |
| `005-US1-P06-03-P06.4@WEB` | Isolate branches | Isolate branches | P06.4 |
| `005-US1-P06-03-P06.4@FILL` | Isolate branches | Isolate branches | P06.4 |

Read the complete [criterion](../../requirements/mobile-delivery-evidence/cases.csv) on line 104 and match these IDs in [lookup](../../requirements/mobile-delivery-evidence-handoff/lookup.csv). Separate each source and client even when destinations match. No attempt or outcome is recorded.

## Expected inventory

| Scope | Selected routes¹ | Plan IDs | Guard only | Conditional X01 | Task IDs |
| --- | --- | --- | --- | --- | --- |
| First | 57 | 96 | 0 | 0 | 12 |
| Through Next | 70 | 109 | 1 | 0 | 19 |

¹ Count a route once per scenario before splitting it by client. Through Next includes First.

First · `F-005-WEB` (48), `F-005-VAULT` (29), `F-005-FILL` (19). Through Next · `N-005-WEB` (61), `N-005-VAULT` (29), `N-005-FILL` (19).

- 2 groups share a scenario, client and destination across 4 different source plans. Keep all IDs. For example, compare `005-US1-P04-01-P02.10@WEB`, `005-US1-P04-01-P04.1@WEB`.

### Client attribution

| Packet | Split these path lines | Keep these tasks on the split line | Exclude these entire path lines |
| --- | --- | --- | --- |
| `F-005-VAULT` | 19 | 005/T006, 005/T008 | — |
| `F-005-FILL` | 19 | 005/T009, 005/T010 | — |
| `N-005-VAULT` | 176 | 005/T006, 005/T008 | 177, 178, 182, 183, 184, 185 |
| `N-005-FILL` | 176 | 005/T009, 005/T010 | 177, 178, 182, 183, 184, 185 |

These are additional client restrictions within the selected feature. Numbers refer to [readiness paths](../../requirements/mobile-delivery-evidence-readiness/paths.csv). Keep the existing scope exclusions and use [packets](../../requirements/mobile-delivery-evidence-reconciliation/packets.csv) for exact task assignments. No files are removed.

## Returning a discrepancy

| Compare here | First | Through Next |
| --- | --- | --- |
| 004 → 005 | F-D004-005 · Paired | N-D004-005 · Paired |
| P02.10 → P04.1 | F-RP02.10 · Paired | N-RP02.10 · Paired |
| P02.11 → P02.11 | F-RP02.11 · Paired | N-RP02.11 · Paired |

These are route-level comparisons. Check each client in [comparisons](../../requirements/mobile-delivery-evidence-reconciliation/comparisons.csv), including empty sides and additional holds. A paired route cannot establish a joint outcome by itself.

**[Rechecks](../../requirements/mobile-delivery-evidence-reconciliation/rechecks.csv)** · Added 1 · Repeat with returned inputs 1 · Same contributors 4. Trace the affected plans in both scopes before any reuse.

For `N005-T020`, include `005/T016`, `005/T017` beyond the retained predecessors. Verify the approved comparison order before carrying a result forward.

Keep [mobile items 3.1, 3.2, 3.3](../../openspec/changes/define-mobile-vault-items/tasks.md) open. Use the [existing transfer sheet](../../requirements/mobile-delivery-evidence-handoff/transfer.md) only under future authorization. Identify the disputed record, applicable version, confirmed and uncertain effects, responsible authority and next permitted lookup.

Previous [004](../004-mobile-onboarding/delivery-evidence-reconciliation.md) · Next [006](../006-mobile-organization-and-search/delivery-evidence-reconciliation.md)
