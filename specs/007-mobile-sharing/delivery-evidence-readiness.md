# 007 · Share a login or a vault

**openPass · Step 04 of 14 · Evidence readiness approved by Brett · 2026-12-28 · Design and specification only**

[Approved ER01–ER06](../../requirements/mobile-delivery-evidence-readiness.md#approved-decisions) · [Approved plan](delivery-evidence.md) · [Dependencies](delivery-dependencies.md) · [Open items](delivery-readiness.md#open-decisions) · [Criteria](acceptance.md)

**Collection on hold** · The written plan is traceable. A candidate, named reviewer, authorized environment, permission to collect and observed results remain outstanding.

## Scope and client checks

| Review | Targets | Behavior | Isolate branches | Guard only | Conditional X01 |
| --- | --- | --- | --- | --- | --- |
| First | 0 | 0 | 0 | 0 | 0 |
| Through Next | 150 | 133 | 17 | 0 | 0 |

Outside First. Keep dependent results unavailable in that review. Start these comparisons only in the cumulative Next scope.

| Client | First | Through Next | Additional evidence required before credit |
| --- | --- | --- | --- |
| WEB | 0 | 150 | Match browser and origin, rendered state, return focus and service outcome. Collect browser results separately. |

## Can a removed member still affect writes during rotation?

Use [P20-13 · Complete rotation before resuming writes](../../openspec/changes/define-mobile-sharing/specs/mobile-sharing/spec.md#scenario-p20-13-complete-rotation-before-resuming-writes) as the review example. Start with `007-US3-P20-13-P20.2@WEB` in Next. Selected client and route combinations for this case · 4.

**Fictional inputs** · A vault owner, one independent surviving grant and a separate final-path loss. Give removal and required rotation different operation aliases.

**Insufficient evidence** · Online denial alone cannot prove completion of the key update. A paused interface cannot establish that the service refused writes.

**Required comparison** · Compare current authority, the pause, the retained membership and the confirmed rotation result before any permitted write. A retry must not repeat removal. Keep prior copies distinct from current access.

## Story coverage

| Story | First | Through Next | Additional review before credit |
| --- | --- | --- | --- |
| [US1](delivery-handoff.md#us1) | 0 | 59 | Compare every selected condition. Preserve exclusions within a route. |
| [US2](delivery-handoff.md#us2) | 0 | 30 | Compare every selected condition. Preserve exclusions within a route. |
| [US3](delivery-handoff.md#us3) | 0 | 61 | 17 · require clause separation |

Look up the plan ID and review in [targets.csv](../../requirements/mobile-delivery-evidence-readiness/targets.csv). Separate omitted, other-client and guard rows. Use the original plan for the supported branch, including its interruption and privacy limits.

## Collection boundaries

| Scope | Selected paths | Exclude from close | Mixed paths | Returned inputs | File comparisons in scope |
| --- | --- | --- | --- | --- | --- |
| First | 0 | 0 | 0 | 0 | 0 |
| Through Next | 15 | 0 | 0 | 0 | 5 |

All 15 proposed test paths are absent at the compared code pin. Before relying on 007/T021, reconcile discovery against [paths.csv](../../requirements/mobile-delivery-evidence-readiness/paths.csv). A broad selector or an aggregate pass cannot establish coverage.

**Independent branch comparison** · If the separate incident change enters the candidate, compare the actual contributor at 007/T008, 007/T013, 007/T020. Repeat only the applicable checks in scope. Preserve the remaining exclusions.

## Dependent results

[Joint reviews](../../requirements/mobile-delivery-evidence-readiness/links.csv) · Incoming dependencies 2 · Source returns 3. Match the review ID and client. Keep incomplete sides, safe exits and conditional results separate.

**Open obligations** · 007/mobile/3.2 and 007/mobile/3.3. The [3.1 specification review](../../openspec/changes/define-mobile-sharing/design.md#implementation-handoff-review) records no delivery result. See [gates.csv](../../requirements/mobile-delivery-evidence-readiness/gates.csv) for timing and proposed reviewer roles.

Previous [006](../006-mobile-organization-and-search/delivery-evidence-readiness.md) · Next feature [008](../008-mobile-data-portability/delivery-evidence-readiness.md)
