# 010 · Recover access and limit device exposure

**openPass · Step 07 of 14 · Evidence readiness approved by Brett · 2026-12-28 · Design and specification only**

[Approved ER01–ER06](../../requirements/mobile-delivery-evidence-readiness.md#approved-decisions) · [Approved plan](delivery-evidence.md) · [Dependencies](delivery-dependencies.md) · [Open items](delivery-readiness.md#open-decisions) · [Criteria](acceptance.md)

**Collection on hold** · The written plan is traceable. A candidate, named reviewer, authorized environment, permission to collect and observed results remain outstanding.

## Scope and client checks

| Review | Targets | Behavior | Isolate branches | Guard only | Conditional X01 |
| --- | --- | --- | --- | --- | --- |
| First | 245 | 146 | 99 | 0 | 0 |
| Through Next | 245 | 146 | 99 | 0 | 0 |

| Client | First | Through Next | Additional evidence required before credit |
| --- | --- | --- | --- |
| WEB | 120 | 120 | Match browser and origin, rendered state, return focus and service outcome. Collect browser results separately. |
| VAULT | 125 | 125 | Planned build checks at 010/T022. Require the matching package, signer and physical evidence for this client. |

## Can an insufficient recovery proof be mistaken for success?

Use [P33-10 · Distinguish a lost factor from a lost kit](../../openspec/changes/define-mobile-access-continuity/specs/mobile-access-continuity/spec.md#scenario-p33-10-distinguish-a-lost-factor-from-a-lost-kit) as the review example. Start with `010-US1-P33-10-P33.2@WEB` in First. Selected client and route combinations for this case · 13.

**Fictional inputs** · An original locked vault, a replacement device without trust and a fictional helper status presented without a required owner proof.

**Insufficient evidence** · A helper status, a provider screen or a backup must not establish recovered access. Use simulated input only and collect no helper decision.

**Required comparison** · Require safe sign-in or authorized unlock choices and no recovery effect. For uncertain kit submission apply P31-10, keep every copy and query the active kit after authorized unlock. Leave remote exposure unknown.

## Story coverage

| Story | First | Through Next | Additional review before credit |
| --- | --- | --- | --- |
| [US1](delivery-handoff.md#us1) | 193 | 193 | 83 · require clause separation |
| [US2](delivery-handoff.md#us2) | 52 | 52 | 16 · require clause separation |
| [US3](delivery-handoff.md#us3) | 0 | 0 | Deferred in both reviews. No observation or success claim. |

Look up the plan ID and review in [targets.csv](../../requirements/mobile-delivery-evidence-readiness/targets.csv). Separate omitted, other-client and guard rows. Use the original plan for the supported branch, including its interruption and privacy limits.

## Collection boundaries

| Scope | Selected paths | Exclude from close | Mixed paths | Returned inputs | File comparisons in scope |
| --- | --- | --- | --- | --- | --- |
| First | 10 | 4 | 0 | 0 | 11 |
| Through Next | 10 | 4 | 0 | 3 | 11 |

All 14 proposed test paths are absent at the compared code pin. Before relying on 010/T022, reconcile discovery against [paths.csv](../../requirements/mobile-delivery-evidence-readiness/paths.csv). A broad selector or an aggregate pass cannot establish coverage.

**Independent branch comparison** · If the separate incident change enters the candidate, compare the actual contributor at 010/T010, 010/T014, 010/T021. Repeat only the applicable checks in scope. Preserve the remaining exclusions.

## Dependent results

**Return to earlier records** · 004/P01.12, 004/P02.13, 004/P02.14, 004/P02.16. Recheck at this step against the named source product. Do not create a second result by copying the earlier receipt.

[Joint reviews](../../requirements/mobile-delivery-evidence-readiness/links.csv) · Incoming dependencies 4 · Source returns 5. Match the review ID and client. Keep incomplete sides, safe exits and conditional results separate.

**First** · F010-T001, F010-T006, F010-T010, F010-T022. Follow [rechecks.csv](../../requirements/mobile-delivery-evidence-readiness/rechecks.csv) for original inputs, affected downstream targets and retained holds.

**Through Next** · N010-T022, N-repeat-F010-T001, N-repeat-F010-T006, N-repeat-F010-T010. Follow [rechecks.csv](../../requirements/mobile-delivery-evidence-readiness/rechecks.csv) for original inputs, affected downstream targets and retained holds.

**Open obligations** · 010/mobile/3.1, 010/mobile/3.2, 010/mobile/3.3. See [gates.csv](../../requirements/mobile-delivery-evidence-readiness/gates.csv) for timing and proposed reviewer roles. Approval of this design records no delivery result.

Previous [009](../009-mobile-account-controls/delivery-evidence-readiness.md) · Next feature [011](../011-mobile-family-and-organization/delivery-evidence-readiness.md)
