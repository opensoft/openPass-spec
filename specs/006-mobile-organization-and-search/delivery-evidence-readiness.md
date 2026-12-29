# 006 · Find, organize and recover items

**openPass · Step 03 of 14 · Evidence readiness approved by Brett · 2026-12-28 · Design and specification only**

[Approved ER01–ER06](../../requirements/mobile-delivery-evidence-readiness.md#approved-decisions) · [Approved plan](delivery-evidence.md) · [Dependencies](delivery-dependencies.md) · [Open items](delivery-readiness.md#open-decisions) · [Criteria](acceptance.md)

**Collection on hold** · The written plan is traceable. A candidate, named reviewer, authorized environment, permission to collect and observed results remain outstanding.

## Scope and client checks

| Review | Targets | Behavior | Isolate branches | Guard only | Conditional X01 |
| --- | --- | --- | --- | --- | --- |
| First | 27 | 27 | 0 | 0 | 0 |
| Through Next | 92 | 92 | 0 | 0 | 0 |

| Client | First | Through Next | Additional evidence required before credit |
| --- | --- | --- | --- |
| WEB | 27 | 92 | Match browser and origin, rendered state, return focus and service outcome. Collect browser results separately. |

## Can an older revision reintroduce a prohibited field?

Use [P15-06 · Restore without rewriting history](../../openspec/changes/define-mobile-organization-and-search/specs/mobile-organization-and-search/spec.md#scenario-p15-06-restore-without-rewriting-history) as the review example. Start with `006-US3-P15-06-P15.3@WEB` in Next. Selected client and route combinations for this case · 1.

**Fictional inputs** · A prior revision alias, a current head alias, an editor role and separately versioned current field permissions. Use field categories alone.

**Insufficient evidence** · A successful authorized restore or P08-12 import refusal cannot prove that a newly prohibited field stays out of an old revision.

**Required comparison** · Require the policy refusal, a safe notice, zero exposed values, zero added revisions and unchanged history. Keep full P15-06 and the affected 005 to 006 result open. Do not promote P08-13 or expand card scope.

**Named condition** · The adopted P15-06 criterion explicitly references [P08-13](../../openspec/changes/define-mobile-vault-items/specs/mobile-vault-items/spec.md#scenario-p08-13-protect-a-preexisting-restricted-field). No P08-13 client target is selected. Keep the current restriction mandatory within P15-06. If a separate card action is necessary, it requires a new scope decision.

## Story coverage

| Story | First | Through Next | Additional review before credit |
| --- | --- | --- | --- |
| [US1](delivery-handoff.md#us1) | 18 | 30 | Compare every selected condition. Preserve exclusions within a route. |
| [US2](delivery-handoff.md#us2) | 0 | 42 | Compare every selected condition. Preserve exclusions within a route. |
| [US3](delivery-handoff.md#us3) | 9 | 20 | Withhold full restore credit pending the field restriction check above. |

Look up the plan ID and review in [targets.csv](../../requirements/mobile-delivery-evidence-readiness/targets.csv). Separate omitted, other-client and guard rows. Use the original plan for the supported branch, including its interruption and privacy limits.

## Collection boundaries

| Scope | Selected paths | Exclude from close | Mixed paths | Returned inputs | File comparisons in scope |
| --- | --- | --- | --- | --- | --- |
| First | 11 | 4 | 2 | 0 | 6 |
| Through Next | 15 | 0 | 1 | 6 | 7 |

All 15 proposed test paths are absent at the compared code pin. Before relying on 006/T021, reconcile discovery against [paths.csv](../../requirements/mobile-delivery-evidence-readiness/paths.csv). A broad selector or an aggregate pass cannot establish coverage.

| Scope | Split within file | Retain | Exclude |
| --- | --- | --- | --- |
| First | `us1-rules.test.ts` | T008 | T005, T007 |
| First | `us3-rules.test.ts` | T019 | T017 |
| Through Next | `us1-rules.test.ts` | T005, T008 | T007 |

**Independent branch comparison** · If the separate incident change enters the candidate, compare the actual contributor at 006/T009, 006/T015, 006/T020. Repeat only the applicable checks in scope. Preserve the remaining exclusions.

## Dependent results

[Joint reviews](../../requirements/mobile-delivery-evidence-readiness/links.csv) · Incoming dependencies 2 · Source returns 5. Match the review ID and client. Keep incomplete sides, safe exits and conditional results separate.

**First** · F006-T002, F006-T006, F006-T008, F006-T009, F006-T016, F006-T018, F006-T019, F006-T020. Follow [rechecks.csv](../../requirements/mobile-delivery-evidence-readiness/rechecks.csv) for original inputs, affected downstream targets and retained holds.

**Through Next** · N006-T002, N006-T008, N-repeat-F006-T006, N-repeat-F006-T009, N-repeat-F006-T016, N-repeat-F006-T018, N-repeat-F006-T019, N-repeat-F006-T020. Follow [rechecks.csv](../../requirements/mobile-delivery-evidence-readiness/rechecks.csv) for original inputs, affected downstream targets and retained holds.

**Open obligations** · 006/mobile/3.1, 006/mobile/3.2, 006/mobile/3.3. See [gates.csv](../../requirements/mobile-delivery-evidence-readiness/gates.csv) for timing and proposed reviewer roles. Approval of this design records no delivery result.

Previous [005](../005-mobile-vault-items/delivery-evidence-readiness.md) · Next feature [007](../007-mobile-sharing/delivery-evidence-readiness.md)
