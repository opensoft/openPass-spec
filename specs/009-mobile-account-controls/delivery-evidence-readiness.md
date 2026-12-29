# 009 · Manage an account and its sessions

**openPass · Step 06 of 14 · Evidence readiness approved by Brett · 2026-12-28 · Design and specification only**

[Approved ER01–ER06](../../requirements/mobile-delivery-evidence-readiness.md#approved-decisions) · [Approved plan](delivery-evidence.md) · [Dependencies](delivery-dependencies.md) · [Open items](delivery-readiness.md#open-decisions) · [Criteria](acceptance.md)

**Collection on hold** · The written plan is traceable. A candidate, named reviewer, authorized environment, permission to collect and observed results remain outstanding.

## Scope and client checks

| Review | Targets | Behavior | Isolate branches | Guard only | Conditional X01 |
| --- | --- | --- | --- | --- | --- |
| First | 266 | 139 | 91 | 36 | 0 |
| Through Next | 277 | 154 | 87 | 36 | 0 |

| Client | First | Through Next | Additional evidence required before credit |
| --- | --- | --- | --- |
| WEB | 125 | 136 | Match browser and origin, rendered state, return focus and service outcome. Collect browser results separately. |
| VAULT | 141 | 141 | 141 targets need a separate build reference. Require the matching package, signer and physical evidence for this client. |

## Does declining export leave the account intact?

Use [P27-24 · Decline an unavailable export](../../openspec/changes/define-mobile-account-controls/specs/mobile-account-controls/spec.md#scenario-p27-24-decline-an-unavailable-export) as the review example. Start with `009-US3-P27-24-P27.9@WEB` in First. Selected client and route combinations for this case · 4.

**Fictional inputs** · A fictional account with unresolved ownership and an unavailable export destination. Use separate aliases for a session, device and account.

**Insufficient evidence** · Leaving the checklist does not prove that no deletion was accepted. A backup or inbox receipt cannot discharge ownership.

**Required comparison** · Compare the keep-account exit, unchanged account status and zero commitments. Require current obligations on re-entry. Keep the 012 incident outcome separate from a notification read.

## Story coverage

| Story | First | Through Next | Additional review before credit |
| --- | --- | --- | --- |
| [US1](delivery-handoff.md#us1) | 168 | 168 | 65 · require clause separation<br>8 · require refusal or safe-return evidence |
| [US2](delivery-handoff.md#us2) | 74 | 85 | 22 · require clause separation<br>4 · require refusal or safe-return evidence |
| [US3](delivery-handoff.md#us3) | 24 | 24 | 24 · require refusal or safe-return evidence |

Look up the plan ID and review in [targets.csv](../../requirements/mobile-delivery-evidence-readiness/targets.csv). Separate omitted, other-client and guard rows. Use the original plan for the supported branch, including its interruption and privacy limits.

## Collection boundaries

| Scope | Selected paths | Exclude from close | Mixed paths | Returned inputs | File comparisons in scope |
| --- | --- | --- | --- | --- | --- |
| First | 15 | 0 | 0 | 0 | 8 |
| Through Next | 15 | 0 | 0 | 4 | 8 |

All 15 proposed test paths are absent at the compared code pin. Before relying on 009/T021, reconcile discovery against [paths.csv](../../requirements/mobile-delivery-evidence-readiness/paths.csv). A broad selector or an aggregate pass cannot establish coverage.

**Independent branch comparison** · If the separate incident change enters the candidate, compare the actual contributor at 009/T010, 009/T015, 009/T020. Repeat only the applicable checks in scope. Preserve the remaining exclusions.

## Dependent results

**Return to earlier records** · 004/P02.15. Recheck at this step against the named source product. Do not create a second result by copying the earlier receipt.

[Joint reviews](../../requirements/mobile-delivery-evidence-readiness/links.csv) · Incoming dependencies 3 · Source returns 5. Match the review ID and client. Keep incomplete sides, safe exits and conditional results separate.

**First** · F009-T001, F009-T010, F009-T019, F009-T021. Follow [rechecks.csv](../../requirements/mobile-delivery-evidence-readiness/rechecks.csv) for original inputs, affected downstream targets and retained holds.

**Through Next** · N-repeat-F009-T001, N-repeat-F009-T010, N-repeat-F009-T019, N-repeat-F009-T021. Follow [rechecks.csv](../../requirements/mobile-delivery-evidence-readiness/rechecks.csv) for original inputs, affected downstream targets and retained holds.

**Open obligations** · 009/mobile/3.1, 009/mobile/3.2, 009/mobile/3.3. See [gates.csv](../../requirements/mobile-delivery-evidence-readiness/gates.csv) for timing and proposed reviewer roles. Approval of this design records no delivery result.

Previous [008](../008-mobile-data-portability/delivery-evidence-readiness.md) · Next feature [010](../010-mobile-access-continuity/delivery-evidence-readiness.md)
