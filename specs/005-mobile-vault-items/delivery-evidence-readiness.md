# 005 · Save and use private items

**openPass · Step 02 of 14 · Evidence readiness approved by Brett · 2026-12-28 · Design and specification only**

[Approved ER01–ER06](../../requirements/mobile-delivery-evidence-readiness.md#approved-decisions) · [Approved plan](delivery-evidence.md) · [Dependencies](delivery-dependencies.md) · [Open items](delivery-readiness.md#open-decisions) · [Criteria](acceptance.md)

**Collection on hold** · The written plan is traceable. A candidate, named reviewer, authorized environment, permission to collect and observed results remain outstanding.

## Scope and client checks

| Review | Targets | Behavior | Isolate branches | Guard only | Conditional X01 |
| --- | --- | --- | --- | --- | --- |
| First | 96 | 74 | 22 | 0 | 0 |
| Through Next | 109 | 86 | 22 | 1 | 0 |

| Client | First | Through Next | Additional evidence required before credit |
| --- | --- | --- | --- |
| WEB | 48 | 61 | Match browser and origin, rendered state, return focus and service outcome. Collect browser results separately. |
| VAULT | 29 | 29 | 29 targets need a separate build reference. Require the matching package, signer and physical evidence for this client. |
| FILL | 19 | 19 | Planned build checks at 005/T009, 005/T011. Require the matching package, signer and physical evidence for this client. |

## Which caller is still entitled to receive the selection?

Use [P06-03 · Invalidate the request](../../openspec/changes/define-mobile-vault-items/specs/mobile-vault-items/spec.md#scenario-p06-03-invalidate-the-request) as the review example. Start with `005-US1-P06-03-P06.1@WEB` in First. Selected client and route combinations for this case · 6.

**Fictional inputs** · Independent browser origins, one changed form and a distinct fictional Android package and signer. Keep the approved login revision fixed.

**Insufficient evidence** · A screenshot of an empty field cannot prove zero fill or zero save. An Autofill receipt cannot qualify Vault.

**Required comparison** · Pair a safe restart state with separate recipient and write counts after caller change. Attribute P06.2 only to Autofill. In Next require P04-05 clipboard behavior for P07-07 and restrict P08-12 to import.

**Downstream restriction** · P08-13 remains deferred. Its field restriction still constrains [006 revision restore](../006-mobile-organization-and-search/delivery-evidence-readiness.md). Do not substitute the P08-12 import result.

## Story coverage

| Story | First | Through Next | Additional review before credit |
| --- | --- | --- | --- |
| [US1](delivery-handoff.md#us1) | 96 | 96 | 22 · require clause separation |
| [US2](delivery-handoff.md#us2) | 0 | 12 | Compare every selected condition. Preserve exclusions within a route. |
| [US3](delivery-handoff.md#us3) | 0 | 1 | 1 · require refusal or safe-return evidence |

Look up the plan ID and review in [targets.csv](../../requirements/mobile-delivery-evidence-readiness/targets.csv). Separate omitted, other-client and guard rows. Use the original plan for the supported branch, including its interruption and privacy limits.

## Collection boundaries

| Scope | Selected paths | Exclude from close | Mixed paths | Returned inputs | File comparisons in scope |
| --- | --- | --- | --- | --- | --- |
| First | 7 | 6 | 0 | 0 | 4 |
| Through Next | 13 | 0 | 1 | 1 | 4 |

All 13 proposed test paths are absent at the compared code pin. Before relying on 005/T021, reconcile discovery against [paths.csv](../../requirements/mobile-delivery-evidence-readiness/paths.csv). A broad selector or an aggregate pass cannot establish coverage.

| Scope | Split within file | Retain | Exclude |
| --- | --- | --- | --- |
| Through Next | `us3-rules.test.ts` | T016 | T018, T019 |

**Independent branch comparison** · If the separate incident change enters the candidate, compare the actual contributor at 005/T011, 005/T015, 005/T020. Repeat only the applicable checks in scope. Preserve the remaining exclusions.

## Dependent results

**Return to earlier records** · 004/P02.10, 004/P02.11. Recheck at this step against the named source product. Do not create a second result by copying the earlier receipt.

[Joint reviews](../../requirements/mobile-delivery-evidence-readiness/links.csv) · Incoming dependencies 1 · Source returns 0. Match the review ID and client. Keep incomplete sides, safe exits and conditional results separate.

**First** · F005-T021. Follow [rechecks.csv](../../requirements/mobile-delivery-evidence-readiness/rechecks.csv) for original inputs, affected downstream targets and retained holds.

**Through Next** · N005-T020, N-repeat-F005-T021. Follow [rechecks.csv](../../requirements/mobile-delivery-evidence-readiness/rechecks.csv) for original inputs, affected downstream targets and retained holds.

**Open obligations** · 005/mobile/3.1, 005/mobile/3.2, 005/mobile/3.3. See [gates.csv](../../requirements/mobile-delivery-evidence-readiness/gates.csv) for timing and proposed reviewer roles. Approval of this design records no delivery result.

Previous [004](../004-mobile-onboarding/delivery-evidence-readiness.md) · Next feature [006](../006-mobile-organization-and-search/delivery-evidence-readiness.md)
