# 013 · Connect passkey and agent sign-ins

**openPass · Step 14 of 14 · Evidence readiness approved by Brett · 2026-12-28 · Design and specification only**

[Approved ER01–ER06](../../requirements/mobile-delivery-evidence-readiness.md#approved-decisions) · [Approved plan](delivery-evidence.md) · [Dependencies](delivery-dependencies.md) · [Open items](delivery-readiness.md#open-decisions) · [Criteria](acceptance.md)

**Collection on hold** · The written plan is traceable. A candidate, named reviewer, authorized environment, permission to collect and observed results remain outstanding.

## Scope and client checks

| Review | Targets | Behavior | Isolate branches | Guard only | Conditional X01 |
| --- | --- | --- | --- | --- | --- |
| First | 29 | 0 | 0 | 29 | 0 |
| Through Next | 77 | 0 | 0 | 29 | 48 |

| Client | First | Through Next | Additional evidence required before credit |
| --- | --- | --- | --- |
| WEB | 14 | 40 | Match browser and origin, rendered state, return focus and service outcome. Collect browser results separately. |
| VAULT | 15 | 37 | Planned build checks at 013/T012. 31 targets need a separate build reference. Require the matching package, signer and physical evidence for this client. |

## Can a switched caller obtain any result?

Use [X01-14 · Reject a switched caller](../../openspec/changes/define-mobile-wallet-handoffs/specs/mobile-wallet-handoffs/spec.md#scenario-x01-14-reject-a-switched-caller) as the review example. Start with `013-US2-X01-14-X01.6@WEB` in Next. Selected client and route combinations for this case · 10.

**Fictional inputs** · An original verified browser origin and a separate Android Vault app fixture. Vary account, tenant, signer or login revision during the return.

**Insufficient evidence** · An Autofill caller check cannot establish either return. A matching wallet lookup alone cannot establish registration or sign-in.

**Required comparison** · Require rejection of the changed request with zero delivered results, repeated assertions or fallback passwords. Keep standalone exit available, preserve bindings and hold positive X01 pending the linked evidence. X02 stays out.

## Story coverage

| Story | First | Through Next | Additional review before credit |
| --- | --- | --- | --- |
| [US1](delivery-handoff.md#us1) | 29 | 59 | 29 · require refusal or safe-return evidence<br>30 · withhold positive X01 |
| [US2](delivery-handoff.md#us2) | 0 | 18 | 18 · withhold positive X01 |
| [US3](delivery-handoff.md#us3) | 0 | 0 | Deferred in both reviews. No observation or success claim. |
| [US4](delivery-handoff.md#us4) | 0 | 0 | Deferred in both reviews. No observation or success claim. |

Look up the plan ID and review in [targets.csv](../../requirements/mobile-delivery-evidence-readiness/targets.csv). Separate omitted, other-client and guard rows. Use the original plan for the supported branch, including its interruption and privacy limits.

## Collection boundaries

| Scope | Selected paths | Exclude from close | Mixed paths | Returned inputs | File comparisons in scope |
| --- | --- | --- | --- | --- | --- |
| First | 7 | 11 | 1 | 0 | 3 |
| Through Next | 11 | 7 | 0 | 0 | 7 |

All 18 proposed test paths are absent at the compared code pin. Before relying on 013/T022, reconcile discovery against [paths.csv](../../requirements/mobile-delivery-evidence-readiness/paths.csv). A broad selector or an aggregate pass cannot establish coverage.

| Scope | Split within file | Retain | Exclude |
| --- | --- | --- | --- |
| First | `us1-rules.test.ts` | T005 | T007 |

**Independent branch comparison** · If the separate incident change enters the candidate, compare the actual contributor at 013/T008, 013/T012, 013/T018, 013/T021. Repeat only the applicable checks in scope. Preserve the remaining exclusions.

## Dependent results

**Return to earlier records** · 026/W01.13, 029/W12.9. Recheck at this step against the named source product. Do not create a second result by copying the earlier receipt.

[Joint reviews](../../requirements/mobile-delivery-evidence-readiness/links.csv) · Incoming dependencies 7 · Source returns 2. Match the review ID and client. Keep incomplete sides, safe exits and conditional results separate.

**First** · F013-T008, F013-T022. Follow [rechecks.csv](../../requirements/mobile-delivery-evidence-readiness/rechecks.csv) for original inputs, affected downstream targets and retained holds.

**Through Next** · N013-T008, N013-T022. Follow [rechecks.csv](../../requirements/mobile-delivery-evidence-readiness/rechecks.csv) for original inputs, affected downstream targets and retained holds.

**Open obligations** · 013/mobile/3.1, 013/mobile/3.2, 013/mobile/3.3. See [gates.csv](../../requirements/mobile-delivery-evidence-readiness/gates.csv) for timing and proposed reviewer roles. Review all 15 separate X01 items across both products for applicability. Approval of this design records no delivery result.

Previous openWallet 029
