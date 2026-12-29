# 008 · Move and back up Personal

**openPass · Step 05 of 14 · Evidence readiness approved by Brett · 2026-12-28 · Design and specification only**

[Approved ER01–ER06](../../requirements/mobile-delivery-evidence-readiness.md#approved-decisions) · [Approved plan](delivery-evidence.md) · [Dependencies](delivery-dependencies.md) · [Open items](delivery-readiness.md#open-decisions) · [Criteria](acceptance.md)

**Collection on hold** · The written plan is traceable. A candidate, named reviewer, authorized environment, permission to collect and observed results remain outstanding.

## Scope and client checks

| Review | Targets | Behavior | Isolate branches | Guard only | Conditional X01 |
| --- | --- | --- | --- | --- | --- |
| First | 0 | 0 | 0 | 0 | 0 |
| Through Next | 57 | 23 | 28 | 6 | 0 |

Outside First. Keep dependent results unavailable in that review. Start these comparisons only in the cumulative Next scope.

| Client | First | Through Next | Additional evidence required before credit |
| --- | --- | --- | --- |
| WEB | 0 | 57 | Match browser and origin, rendered state, return focus and service outcome. Collect browser results separately. |

## Can a partial import be reconciled without replay?

Use [P36-08 · Reconcile a partial import](../../openspec/changes/define-mobile-data-portability/specs/mobile-data-portability/spec.md#scenario-p36-08-reconcile-a-partial-import) as the review example. Start with `008-US1-P36-08-P36.12@WEB` in Next. Selected client and route combinations for this case · 1.

**Fictional inputs** · A fictional browser CSV with five distinguishable row aliases, including a duplicate, one excluded field and a deliberately missing response.

**Insufficient evidence** · A success banner or a matching item count can hide a repeated write or an unresolved row.

**Required comparison** · Tie reviewed rows to added, updated, skipped, failed and unresolved counts. Require an original receipt before retry and no source change. Inspect P37-09 separately without scheduling or sync.

## Story coverage

| Story | First | Through Next | Additional review before credit |
| --- | --- | --- | --- |
| [US1](delivery-handoff.md#us1) | 0 | 46 | 19 · require clause separation<br>6 · require refusal or safe-return evidence |
| [US2](delivery-handoff.md#us2) | 0 | 1 | 1 · require clause separation |
| [US3](delivery-handoff.md#us3) | 0 | 10 | 8 · require clause separation |

Look up the plan ID and review in [targets.csv](../../requirements/mobile-delivery-evidence-readiness/targets.csv). Separate omitted, other-client and guard rows. Use the original plan for the supported branch, including its interruption and privacy limits.

## Collection boundaries

| Scope | Selected paths | Exclude from close | Mixed paths | Returned inputs | File comparisons in scope |
| --- | --- | --- | --- | --- | --- |
| First | 0 | 0 | 0 | 0 | 0 |
| Through Next | 15 | 0 | 1 | 0 | 8 |

All 15 proposed test paths are absent at the compared code pin. Before relying on 008/T021, reconcile discovery against [paths.csv](../../requirements/mobile-delivery-evidence-readiness/paths.csv). A broad selector or an aggregate pass cannot establish coverage.

| Scope | Split within file | Retain | Exclude |
| --- | --- | --- | --- |
| Through Next | `us2-rules.test.ts` | T014 | T012, T015 |

**Independent branch comparison** · If the separate incident change enters the candidate, compare the actual contributor at 008/T010, 008/T016, 008/T020. Repeat only the applicable checks in scope. Preserve the remaining exclusions.

## Dependent results

[Joint reviews](../../requirements/mobile-delivery-evidence-readiness/links.csv) · Incoming dependencies 3 · Source returns 1. Match the review ID and client. Keep incomplete sides, safe exits and conditional results separate.

**Through Next** · N008-T013, N008-T014, N008-T016. Follow [rechecks.csv](../../requirements/mobile-delivery-evidence-readiness/rechecks.csv) for original inputs, affected downstream targets and retained holds.

**Open obligations** · 008/mobile/3.1, 008/mobile/3.2, 008/mobile/3.3. See [gates.csv](../../requirements/mobile-delivery-evidence-readiness/gates.csv) for timing and proposed reviewer roles. Approval of this design records no delivery result.

Previous [007](../007-mobile-sharing/delivery-evidence-readiness.md) · Next feature [009](../009-mobile-account-controls/delivery-evidence-readiness.md)
