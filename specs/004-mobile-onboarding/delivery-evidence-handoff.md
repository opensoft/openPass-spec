# 004 · Sign in and open Personal

**openPass · Step 01 of 14 · Evidence handoff approved by Brett · 2026-12-28 · Design and specification only**

[Approved EH01–EH06](../../requirements/mobile-delivery-evidence-handoff.md#approved-decisions) · [Approved readiness](delivery-evidence-readiness.md) · [Evidence plan](delivery-evidence.md) · [First](#first) · [Through Next](#through-next) · [Review obligations](#review-obligations) · [Blank transfer sheet](../../requirements/mobile-delivery-evidence-handoff/transfer.md)

**Collection on hold** · No candidate, reviewer assignment, attempt or result. All examples describe future comparisons with fictional inputs.

## Personal creation and import

**Request** · Ask the identity reviewer for the signed-in account and independent phone proof. Ask the vault reviewer for the creation alias, authoritative vault identity and count. Keep unlock separate.

**What to return** · If the creation reply is missing, refer the original alias to the vault service. Prevent a second creation. Compare F004-T013 with N-repeat-F004-T013 only when the supported CSV input returns. Route its unresolved rows to 008.

**Keep separate** · For P02.11 the 005 plan appears in both roles. Keep the 004 draft unavailable until the receiving feature confirms it. Keep item 2.4 open for an authorized handoff and 2.5 for final qualification.

Use [packets](../../requirements/mobile-delivery-evidence-handoff/packets.csv) to find the proposed reviewer and the exact check, path and gate lines. Filter [lookup](../../requirements/mobile-delivery-evidence-handoff/lookup.csv) by the packet column for your scope. Each question below is one example. Retain every selected plan and the exclusions in [cases](../../requirements/mobile-delivery-evidence/cases.csv).

## First

| Packet | Plans | New in Next | Behavior | Isolate branches | Guard only | Conditional X01 |
| --- | --- | --- | --- | --- | --- | --- |
| `F-004-WEB` | 82 | — | 74 | 4 | 4 | 0 |
| `F-004-VAULT` | 99 | — | 92 | 3 | 4 | 0 |

**F-004-WEB** · [M05-04 · Lose a creation response](../../openspec/changes/define-mobile-onboarding/specs/mobile-onboarding/spec.md#scenario-m05-04-lose-a-creation-response) · P01.6 · Behavior

`004-US1-M05-04-P01.6@WEB` · [Observation](../../requirements/mobile-delivery-evidence/observations.csv) line 52 · [Target](../../requirements/mobile-delivery-evidence-readiness/targets.csv) line 52 · [Indirect rechecks](../../requirements/mobile-delivery-evidence-handoff/impact.csv) `F-004-I01`

Which original creation request owns Personal after a timeout? Match the vault identity and existing items before considering any retry. Separate selected assertions on [path](../../requirements/mobile-delivery-evidence-readiness/paths.csv) line 5.

**F-004-VAULT** · [M05-04 · Lose a creation response](../../openspec/changes/define-mobile-onboarding/specs/mobile-onboarding/spec.md#scenario-m05-04-lose-a-creation-response) · P01.6 · Behavior

`004-US1-M05-04-P01.6@VAULT` · [Observation](../../requirements/mobile-delivery-evidence/observations.csv) line 53 · [Target](../../requirements/mobile-delivery-evidence-readiness/targets.csv) line 53 · [Indirect rechecks](../../requirements/mobile-delivery-evidence-handoff/impact.csv) `F-004-I01`

If another client created Personal first, can the directory and this device identify the same vault and preserve its keys and grants? Separate selected assertions on [path](../../requirements/mobile-delivery-evidence-readiness/paths.csv) line 5.

**Recheck here** · 10 [client comparisons](../../requirements/mobile-delivery-evidence-handoff/comparisons.csv) at step 01 for First. Joint comparison 8, Subset only 2. Check each additional hold before interpreting coverage.

**Later reviews** · [005](../005-mobile-vault-items/delivery-evidence-handoff.md) (F-D004-005, F-RP02.10, F-RP02.11) · [006](../006-mobile-organization-and-search/delivery-evidence-handoff.md) (F-D004-006, F-RP14.1, F-RP15.10, F-RP16.1, F-RP16.7) · [007](../007-mobile-sharing/delivery-evidence-handoff.md) (F-D004-007, F-RP18.12, F-RP19.7) · [008](../008-mobile-data-portability/delivery-evidence-handoff.md) (F-D004-008) · [009](../009-mobile-account-controls/delivery-evidence-handoff.md) (F-D004-009, F-RP02.15) · [010](../010-mobile-access-continuity/delivery-evidence-handoff.md) (F-D004-010, F-RP01.12, F-RP02.13, F-RP02.14, F-RP02.16, F-RP33.10, F-RP33.5, F-RP33.9) · [013](../013-mobile-wallet-handoffs/delivery-evidence-handoff.md) (F-D004-013, F-RX01.18). Send only scoped references or an explicit gap. A listed route can be excluded.

**[Rechecks](../../requirements/mobile-delivery-evidence-handoff/rechecks.csv)** · 0 applicable file comparisons, 0 excluded. Review F004-T013.

## Through Next

| Packet | Plans | New in Next | Behavior | Isolate branches | Guard only | Conditional X01 |
| --- | --- | --- | --- | --- | --- | --- |
| `N-004-WEB` | 94 | 12 | 86 | 4 | 4 | 0 |
| `N-004-VAULT` | 99 | 0 | 92 | 3 | 4 | 0 |

**N-004-WEB** · [M08-07 · Reconcile an interrupted import](../../openspec/changes/define-mobile-onboarding/specs/mobile-onboarding/spec.md#scenario-m08-07-reconcile-an-interrupted-import) · P01.15 · Behavior

`004-US1-M08-07-P01.15@WEB` · [Observation](../../requirements/mobile-delivery-evidence/observations.csv) line 100 · [Target](../../requirements/mobile-delivery-evidence-readiness/targets.csv) line 958 · [Indirect rechecks](../../requirements/mobile-delivery-evidence-handoff/impact.csv) `N-004-I01`

Which reviewed CSV rows are still unresolved? Match the same transaction to 008 and rule out another write for confirmed rows.

**N-004-VAULT** · [M05-04 · Lose a creation response](../../openspec/changes/define-mobile-onboarding/specs/mobile-onboarding/spec.md#scenario-m05-04-lose-a-creation-response) · P01.6 · Behavior

`004-US1-M05-04-P01.6@VAULT` · [Observation](../../requirements/mobile-delivery-evidence/observations.csv) line 53 · [Target](../../requirements/mobile-delivery-evidence-readiness/targets.csv) line 911 · [Indirect rechecks](../../requirements/mobile-delivery-evidence-handoff/impact.csv) `N-004-I01`

On the verified build, does resuming still resolve the original creation without a duplicate? Leave the new browser import out of this claim.

Reassess the applicability of 181 earlier targets. Preserve each earlier claim boundary and compare changed dependencies before reuse.

**Recheck here** · 10 [client comparisons](../../requirements/mobile-delivery-evidence-handoff/comparisons.csv) at step 01 for Through Next. Joint comparison 8, Subset only 2. Check each additional hold before interpreting coverage.

**Later reviews** · [005](../005-mobile-vault-items/delivery-evidence-handoff.md) (N-D004-005, N-RP02.10, N-RP02.11) · [006](../006-mobile-organization-and-search/delivery-evidence-handoff.md) (N-D004-006, N-RP14.1, N-RP15.10, N-RP16.1, N-RP16.7) · [007](../007-mobile-sharing/delivery-evidence-handoff.md) (N-D004-007, N-RP18.12, N-RP19.7) · [008](../008-mobile-data-portability/delivery-evidence-handoff.md) (N-D004-008) · [009](../009-mobile-account-controls/delivery-evidence-handoff.md) (N-D004-009, N-RP02.15) · [010](../010-mobile-access-continuity/delivery-evidence-handoff.md) (N-D004-010, N-RP01.12, N-RP02.13, N-RP02.14, N-RP02.16, N-RP33.10, N-RP33.5, N-RP33.9) · [013](../013-mobile-wallet-handoffs/delivery-evidence-handoff.md) (N-D004-013, N-RX01.18). Send only scoped references or an explicit gap. A listed route can be excluded.

**[Rechecks](../../requirements/mobile-delivery-evidence-handoff/rechecks.csv)** · 0 applicable file comparisons, 0 excluded. Review N-repeat-F004-T013.

## Review obligations

| Open item | When | Proposed reviewer | If missing |
| --- | --- | --- | --- |
| [2.2](../../openspec/changes/define-mobile-onboarding/tasks.md) | Before a provider support claim | Identity policy reviewer | Withhold the unsupported provider. Retain permitted standalone access. |
| [2.3](../../openspec/changes/define-mobile-onboarding/tasks.md) | Before a file capability claim | Client and file capability reviewers | Keep unavailable operations out. A protected output cannot qualify a reader. |
| [2.4](../../openspec/changes/define-mobile-onboarding/tasks.md) | At authorized handoff | Delivery owner to be named | Do not accept a different feature number or infer implementation authority. |
| [2.5](../../openspec/changes/define-mobile-onboarding/tasks.md) | Final release testing | Client qualification reviewer | Do not infer release or require release results to finish a design review. |

Use [gates](../../requirements/mobile-delivery-evidence-readiness/gates.csv) for the minimum record and timing. Return unresolved effects to the original authority with the permitted next lookup. Preserve the [decision](../../requirements/mobile-delivery-handoff/record.md) and [observation](../../requirements/mobile-delivery-evidence/observation.md) templates unchanged.

Next [005](../005-mobile-vault-items/delivery-evidence-handoff.md)
