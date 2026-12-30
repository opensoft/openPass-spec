# 011 · Manage membership, succession and recovery

**openPass · Step 08 of 14 · Evidence readiness approved by Brett · 2026-12-28 · Design and specification only**

[Approved ER01–ER06](../../requirements/mobile-delivery-evidence-readiness.md#approved-decisions) · [Approved plan](delivery-evidence.md) · [Dependencies](delivery-dependencies.md) · [Open items](delivery-readiness.md#open-decisions) · [Criteria](acceptance.md)

**Collection on hold** · The written plan is traceable. A candidate, named reviewer, authorized environment, permission to collect and observed results remain outstanding.

## Scope and client checks

| Review | Targets | Behavior | Isolate branches | Guard only | Conditional X01 |
| --- | --- | --- | --- | --- | --- |
| First | 0 | 0 | 0 | 0 | 0 |
| Through Next | 26 | 18 | 8 | 0 | 0 |

Outside First. Keep dependent results unavailable in that review. Start these comparisons only in the cumulative Next scope.

| Client | First | Through Next | Additional evidence required before credit |
| --- | --- | --- | --- |
| WEB | 0 | 26 | Match browser and origin, rendered state, return focus and service outcome. Collect browser results separately. |

## Did exactly the intended household successor accept?

Use [P38-16 · Verify the intended successor independently](../../openspec/changes/define-mobile-family-and-organization/specs/mobile-family-and-organization/spec.md#scenario-p38-16-verify-the-intended-successor-independently) as the review example. Start with `011-US2-P38-16-P38.1@WEB` in Next. Selected client and route combinations for this case · 2.

**Fictional inputs** · An active named successor, an unrelated vault grant and a second stale or expired request for the same household.

**Insufficient evidence** · The current owner’s confirmation alone cannot transfer ownership. A roster screenshot cannot reconcile two different accounts.

**Required comparison** · Require fresh, independent acceptance and one current owner with matching receipts. Compare the previous owner’s Member role and unrelated grants. Keep P38.10 company behavior and all assisted or emergency paths out.

## Story coverage

| Story | First | Through Next | Additional review before credit |
| --- | --- | --- | --- |
| [US1](delivery-handoff.md#us1) | 0 | 14 | 6 · require clause separation |
| [US2](delivery-handoff.md#us2) | 0 | 12 | 2 · require clause separation |
| [US3](delivery-handoff.md#us3) | 0 | 0 | Deferred in both reviews. No observation or success claim. |
| [US4](delivery-handoff.md#us4) | 0 | 0 | Deferred in both reviews. No observation or success claim. |

Look up the plan ID and review in [targets.csv](../../requirements/mobile-delivery-evidence-readiness/targets.csv). Separate omitted, other-client and guard rows. Use the original plan for the supported branch, including its interruption and privacy limits.

## Collection boundaries

| Scope | Selected paths | Exclude from close | Mixed paths | Returned inputs | File comparisons in scope |
| --- | --- | --- | --- | --- | --- |
| First | 0 | 0 | 0 | 0 | 0 |
| Through Next | 11 | 8 | 1 | 0 | 6 |

All 19 proposed test paths are absent at the compared code pin. Before relying on 011/T025, reconcile discovery against [paths.csv](../../requirements/mobile-delivery-evidence-readiness/paths.csv). A broad selector or an aggregate pass cannot establish coverage.

| Scope | Split within file | Retain | Exclude |
| --- | --- | --- | --- |
| Through Next | `us1-rules.test.ts` | T005 | T007, T008 |

**Independent branch comparison** · If the separate incident change enters the candidate, compare the actual contributor at 011/T009, 011/T014, 011/T019, 011/T024. Repeat only the applicable checks in scope. Preserve the remaining exclusions.

## Dependent results

[Joint reviews](../../requirements/mobile-delivery-evidence-readiness/links.csv) · Incoming dependencies 3 · Source returns 0. Match the review ID and client. Keep incomplete sides, safe exits and conditional results separate.

**Through Next** · N011-T009, N011-T025. Follow [rechecks.csv](../../requirements/mobile-delivery-evidence-readiness/rechecks.csv) for original inputs, affected downstream targets and retained holds.

**Open obligations** · 011/mobile/3.1, 011/mobile/3.2, 011/mobile/3.3. See [gates.csv](../../requirements/mobile-delivery-evidence-readiness/gates.csv) for timing and proposed reviewer roles. Approval of this design records no delivery result.

Previous [010](../010-mobile-access-continuity/delivery-evidence-readiness.md) · Next feature [012](../012-mobile-security-fixes/delivery-evidence-readiness.md)
