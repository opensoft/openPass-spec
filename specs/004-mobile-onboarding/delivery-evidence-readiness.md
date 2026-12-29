# 004 · Sign in and open Personal

**openPass · Step 01 of 14 · Evidence readiness approved by Brett · 2026-12-28 · Design and specification only**

[Approved ER01–ER06](../../requirements/mobile-delivery-evidence-readiness.md#approved-decisions) · [Approved plan](delivery-evidence.md) · [Dependencies](delivery-dependencies.md) · [Open items](delivery-readiness.md#open-decisions) · [Criteria](acceptance.md)

**Collection on hold** · The written plan is traceable. A candidate, named reviewer, authorized environment, permission to collect and observed results remain outstanding.

## Scope and client checks

| Review | Targets | Behavior | Isolate branches | Guard only | Conditional X01 |
| --- | --- | --- | --- | --- | --- |
| First | 181 | 166 | 7 | 8 | 0 |
| Through Next | 193 | 178 | 7 | 8 | 0 |

| Client | First | Through Next | Additional evidence required before credit |
| --- | --- | --- | --- |
| WEB | 82 | 94 | Match browser and origin, rendered state, return focus and service outcome. Collect browser results separately. |
| VAULT | 99 | 99 | Planned build checks at 004/T010, 004/T014, 004/T022. Require the matching package, signer and physical evidence for this client. |

## Can setup distinguish a retry from a second vault?

Use [M05-04 · Lose a creation response](../../openspec/changes/define-mobile-onboarding/specs/mobile-onboarding/spec.md#scenario-m05-04-lose-a-creation-response) as the review example. Start with `004-US1-M05-04-P01.6@WEB` in First. Selected client and route combinations for this case · 2.

**Fictional inputs** · A fictional owner, a pending creation alias, a separate directory view and independent phone and vault clocks.

**Insufficient evidence** · A return to the home screen alone cannot show which vault was created. A silent phone refresh must never unlock Personal.

**Required comparison** · Reconcile the original alias against the authoritative vault identity and count. Preserve prior items and use a fresh attempt alias for the status check. Revisit import only in Next.

## Story coverage

| Story | First | Through Next | Additional review before credit |
| --- | --- | --- | --- |
| [US1](delivery-handoff.md#us1) | 100 | 112 | 1 · require clause separation<br>6 · require refusal or safe-return evidence |
| [US2](delivery-handoff.md#us2) | 37 | 37 | 6 · require clause separation<br>2 · require refusal or safe-return evidence |
| [US3](delivery-handoff.md#us3) | 44 | 44 | Compare every selected condition. Preserve exclusions within a route. |

Look up the plan ID and review in [targets.csv](../../requirements/mobile-delivery-evidence-readiness/targets.csv). Separate omitted, other-client and guard rows. Use the original plan for the supported branch, including its interruption and privacy limits.

## Collection boundaries

| Scope | Selected paths | Exclude from close | Mixed paths | Returned inputs | File comparisons in scope |
| --- | --- | --- | --- | --- | --- |
| First | 14 | 0 | 1 | 0 | 0 |
| Through Next | 14 | 0 | 0 | 1 | 0 |

All 14 proposed test paths are absent at the compared code pin. Before relying on 004/T022, reconcile discovery against [paths.csv](../../requirements/mobile-delivery-evidence-readiness/paths.csv). A broad selector or an aggregate pass cannot establish coverage.

| Scope | Split within file | Retain | Exclude |
| --- | --- | --- | --- |
| First | `us1-rules.test.ts` | T006, T008, T009, T010, T011, T013 | T012 |

**Independent branch comparison** · If the separate incident change enters the candidate, compare the actual contributor at 004/T014, 004/T018, 004/T021. Repeat only the applicable checks in scope. Preserve the remaining exclusions.

## Dependent results

[Joint reviews](../../requirements/mobile-delivery-evidence-readiness/links.csv) · Incoming dependencies 0 · Source returns 13. Match the review ID and client. Keep incomplete sides, safe exits and conditional results separate.

**First** · F004-T013. Follow [rechecks.csv](../../requirements/mobile-delivery-evidence-readiness/rechecks.csv) for original inputs, affected downstream targets and retained holds.

**Through Next** · N-repeat-F004-T013. Follow [rechecks.csv](../../requirements/mobile-delivery-evidence-readiness/rechecks.csv) for original inputs, affected downstream targets and retained holds.

**Open obligations** · 004/mobile/2.2, 004/mobile/2.3, 004/mobile/2.4, 004/mobile/2.5. See [gates.csv](../../requirements/mobile-delivery-evidence-readiness/gates.csv) for timing and proposed reviewer roles. Approval of this design records no delivery result.

Next feature [005](../005-mobile-vault-items/delivery-evidence-readiness.md)
