# 012 · Review and fix security findings

**openPass · Step 09 of 14 · Evidence readiness approved by Brett · 2026-12-28 · Design and specification only**

[Approved ER01–ER06](../../requirements/mobile-delivery-evidence-readiness.md#approved-decisions) · [Approved plan](delivery-evidence.md) · [Dependencies](delivery-dependencies.md) · [Open items](delivery-readiness.md#open-decisions) · [Criteria](acceptance.md)

**Collection on hold** · The written plan is traceable. A candidate, named reviewer, authorized environment, permission to collect and observed results remain outstanding.

## Scope and client checks

| Review | Targets | Behavior | Isolate branches | Guard only | Conditional X01 |
| --- | --- | --- | --- | --- | --- |
| First | 14 | 0 | 0 | 14 | 0 |
| Through Next | 112 | 90 | 6 | 16 | 0 |

| Client | First | Through Next | Additional evidence required before credit |
| --- | --- | --- | --- |
| WEB | 7 | 105 | Match browser and origin, rendered state, return focus and service outcome. Collect browser results separately. |
| VAULT | 7 | 7 | 7 targets need a separate build reference. Require the matching package, signer and physical evidence for this client. |

## Which step remains unresolved after site submission?

Use [P22-26 · Resume only the original pending change](../../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#scenario-p22-26-resume-only-the-original-pending-change) as the review example. Start with `012-US2-P22-26-P22.3@WEB` in Next. Selected client and route combinations for this case · 2.

**Fictional inputs** · One login, its original browser origin, candidate deadline and separate aliases for site acceptance, vault save and reassessment.

**Insufficient evidence** · An alert dismissal or a successful site change cannot prove the vault changed. A browser result cannot establish a native return.

**Required comparison** · Require the unchanged original context and separate owner choice before any save. Keep an unknown save outstanding and compare only affected steps. Never include the candidate in evidence.

## Story coverage

| Story | First | Through Next | Additional review before credit |
| --- | --- | --- | --- |
| [US1](delivery-handoff.md#us1) | 0 | 31 | Compare every selected condition. Preserve exclusions within a route. |
| [US2](delivery-handoff.md#us2) | 0 | 45 | Compare every selected condition. Preserve exclusions within a route. |
| [US3](delivery-handoff.md#us3) | 0 | 0 | Deferred in both reviews. No observation or success claim. |
| [US4](delivery-handoff.md#us4) | 14 | 36 | 6 · require clause separation<br>16 · require refusal or safe-return evidence |

Look up the plan ID and review in [targets.csv](../../requirements/mobile-delivery-evidence-readiness/targets.csv). Separate omitted, other-client and guard rows. Use the original plan for the supported branch, including its interruption and privacy limits.

## Collection boundaries

| Scope | Selected paths | Exclude from close | Mixed paths | Returned inputs | File comparisons in scope |
| --- | --- | --- | --- | --- | --- |
| First | 7 | 12 | 0 | 0 | 4 |
| Through Next | 15 | 4 | 1 | 2 | 7 |

All 19 proposed test paths are absent at the compared code pin. Before relying on 012/T024, reconcile discovery against [paths.csv](../../requirements/mobile-delivery-evidence-readiness/paths.csv). A broad selector or an aggregate pass cannot establish coverage.

| Scope | Split within file | Retain | Exclude |
| --- | --- | --- | --- |
| Through Next | `us2-rules.test.ts` | T008 | T010, T011, T012 |

**Independent branch comparison** · If the separate incident change enters the candidate, compare the actual contributor at 012/T006, 012/T013, 012/T018, 012/T023. Repeat only the applicable checks in scope. Preserve the remaining exclusions.

## Dependent results

**Return to earlier records** · 009/P30.1, 009/P30.4, 009/P30.11. Recheck at this step against the named source product. Do not create a second result by copying the earlier receipt.

[Joint reviews](../../requirements/mobile-delivery-evidence-readiness/links.csv) · Incoming dependencies 4 · Source returns 5. Match the review ID and client. Keep incomplete sides, safe exits and conditional results separate.

**First** · F012-T002, F012-T019, F012-T023, F012-T024. Follow [rechecks.csv](../../requirements/mobile-delivery-evidence-readiness/rechecks.csv) for original inputs, affected downstream targets and retained holds.

**Through Next** · N012-T002, N012-T006, N012-T013, N012-T019, N-repeat-F012-T023, N-repeat-F012-T024. Follow [rechecks.csv](../../requirements/mobile-delivery-evidence-readiness/rechecks.csv) for original inputs, affected downstream targets and retained holds.

**Open obligations** · 012/mobile/3.1, 012/mobile/3.2, 012/mobile/3.3. See [gates.csv](../../requirements/mobile-delivery-evidence-readiness/gates.csv) for timing and proposed reviewer roles. Approval of this design records no delivery result.

Previous [011](../011-mobile-family-and-organization/delivery-evidence-readiness.md) · Next feature openWallet 026
