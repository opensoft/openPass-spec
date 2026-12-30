# 013 · Connect passkey and agent sign-ins

**openPass · Step 14 of 14 · Evidence handoff approved by Brett · 2026-12-28 · Design and specification only**

[Approved EH01–EH06](../../requirements/mobile-delivery-evidence-handoff.md#approved-decisions) · [Approved readiness](delivery-evidence-readiness.md) · [Evidence plan](delivery-evidence.md) · [First](#first) · [Through Next](#through-next) · [Review obligations](#review-obligations) · [Blank transfer sheet](../../requirements/mobile-delivery-evidence-handoff/transfer.md)

**Collection on hold** · No candidate, reviewer assignment, attempt or result. All examples describe future comparisons with fictional inputs.

## A verified original caller

**Request** · Reconcile inputs from 004, 005, 009 and 026 through 029. Require a compatible version, released fixtures, original account, caller and revision, separate consent and a lookup valid for at most 60 seconds.

**What to return** · A changed caller means discard the return and preserve existing bindings. No fallback or second assertion. On a failed lookup preserve private standalone access and an unconfirmed reference. Status alone cannot authorize sign-in.

**Keep separate** · Retain N013-T008 and N013-T022. Both N-D004-013 comparisons with complete routes still withhold positive X01. Keep passkeys in openWallet. Replacement, removal, X02, new delegation and broker dispatch stay deferred.

Use [packets](../../requirements/mobile-delivery-evidence-handoff/packets.csv) to find the proposed reviewer and the exact check, path and gate lines. Filter [lookup](../../requirements/mobile-delivery-evidence-handoff/lookup.csv) by the packet column for your scope. Each question below is one example. Retain every selected plan and the exclusions in [cases](../../requirements/mobile-delivery-evidence/cases.csv).

## First

| Packet | Plans | New in Next | Behavior | Isolate branches | Guard only | Conditional X01 |
| --- | --- | --- | --- | --- | --- | --- |
| `F-013-WEB` | 14 | — | 0 | 0 | 14 | 0 |
| `F-013-VAULT` | 15 | — | 0 | 0 | 15 | 0 |

**F-013-WEB** · [X01-13 · Distinguish a lookup failure from absence](../../openspec/changes/define-mobile-wallet-handoffs/specs/mobile-wallet-handoffs/spec.md#scenario-x01-13-distinguish-a-lookup-failure-from-absence) · X01.1 · Guard only

`013-US1-X01-13-X01.1@WEB` · [Observation](../../requirements/mobile-delivery-evidence/observations.csv) line 1305 · [Target](../../requirements/mobile-delivery-evidence-readiness/targets.csv) line 843 · [Indirect rechecks](../../requirements/mobile-delivery-evidence-handoff/impact.csv) `F-013-I01`

Can a failed lookup leave the reference unconfirmed while standalone access continues? Require no inferred absence or sign-in. Separate selected assertions on [path](../../requirements/mobile-delivery-evidence-readiness/paths.csv) line 144.

**F-013-VAULT** · [X01-13 · Distinguish a lookup failure from absence](../../openspec/changes/define-mobile-wallet-handoffs/specs/mobile-wallet-handoffs/spec.md#scenario-x01-13-distinguish-a-lookup-failure-from-absence) · X01.3 · Guard only

`013-US1-X01-13-X01.3@VAULT` · [Observation](../../requirements/mobile-delivery-evidence/observations.csv) line 1309 · [Target](../../requirements/mobile-delivery-evidence-readiness/targets.csv) line 847 · [Indirect rechecks](../../requirements/mobile-delivery-evidence-handoff/impact.csv) `F-013-I01`

Is the private reference preserved as unconfirmed on this build? Separate a fresh status check from consent or authentication. Match 15 Vault targets to applicable verified builds. Separate selected assertions on [path](../../requirements/mobile-delivery-evidence-readiness/paths.csv) line 144.

**Recheck here** · 21 [client comparisons](../../requirements/mobile-delivery-evidence-handoff/comparisons.csv) at step 14 for First. Excluded 1, Guard only 12, Local only 8. Check each additional hold before interpreting coverage.

**[Rechecks](../../requirements/mobile-delivery-evidence-handoff/rechecks.csv)** · 3 applicable file comparisons, 4 excluded. Review F013-T008, F013-T022.

## Through Next

| Packet | Plans | New in Next | Behavior | Isolate branches | Guard only | Conditional X01 |
| --- | --- | --- | --- | --- | --- | --- |
| `N-013-WEB` | 40 | 26 | 0 | 0 | 14 | 26 |
| `N-013-VAULT` | 37 | 22 | 0 | 0 | 15 | 22 |

**N-013-WEB** · [X01-14 · Reject a switched caller](../../openspec/changes/define-mobile-wallet-handoffs/specs/mobile-wallet-handoffs/spec.md#scenario-x01-14-reject-a-switched-caller) · X01.6 · X01 conditional

`013-US2-X01-14-X01.6@WEB` · [Observation](../../requirements/mobile-delivery-evidence/observations.csv) line 1330 · [Target](../../requirements/mobile-delivery-evidence-readiness/targets.csv) line 2188 · [Indirect rechecks](../../requirements/mobile-delivery-evidence-handoff/impact.csv) `N-013-I03`

What happens if the origin changes before return? Require disposal, an intact binding and no additional assertion or password fallback.

**N-013-VAULT** · [X01-14 · Reject a switched caller](../../openspec/changes/define-mobile-wallet-handoffs/specs/mobile-wallet-handoffs/spec.md#scenario-x01-14-reject-a-switched-caller) · X01.12 · X01 conditional

`013-US2-X01-14-X01.12@VAULT` · [Observation](../../requirements/mobile-delivery-evidence/observations.csv) line 1339 · [Target](../../requirements/mobile-delivery-evidence-readiness/targets.csv) line 2197 · [Indirect rechecks](../../requirements/mobile-delivery-evidence-handoff/impact.csv) `N-013-I03`

Does a changed initiating app invalidate delivery? Match the original platform request and exclude a second ceremony or changed binding. Match 31 Vault targets to applicable verified builds.

Reassess the applicability of 29 earlier targets. Preserve each earlier claim boundary and compare changed dependencies before reuse.

**Recheck here** · 27 [client comparisons](../../requirements/mobile-delivery-evidence-handoff/comparisons.csv) at step 14 for Through Next. Excluded 1, Guard only 7, Joint comparison 2, Local only 9, Separate clients 3, Subset only 5. Check each additional hold before interpreting coverage.

**[Rechecks](../../requirements/mobile-delivery-evidence-handoff/rechecks.csv)** · 7 applicable file comparisons, 0 excluded. Review N013-T008, N013-T022.

## Review obligations

| Open item | When | Proposed reviewer | If missing |
| --- | --- | --- | --- |
| [3.1](../../openspec/changes/define-mobile-wallet-handoffs/tasks.md) | Scope review | Product and design reviewers | Return an ambiguous comparison for clarification before credit. |
| [3.2](../../openspec/changes/define-mobile-wallet-handoffs/tasks.md) | Before implementation | Delivery owner to be named | Hold implementation entry if any required decision or comparison is missing. |
| [3.3](../../openspec/changes/define-mobile-wallet-handoffs/tasks.md) | Before implementation | Product and security reviewers | Neither review supplies build, physical, pilot or release evidence. |

For X01, use the 14 lookup and provider items under openWallet 026 and the one consumer item under openPass 013. Determine applicability separately for the actual platform and versions. Keep every applicable obligation open.

Use [gates](../../requirements/mobile-delivery-evidence-readiness/gates.csv) for the minimum record and timing. Return unresolved effects to the original authority with the permitted next lookup. Preserve the [decision](../../requirements/mobile-delivery-handoff/record.md) and [observation](../../requirements/mobile-delivery-evidence/observation.md) templates unchanged.

Previous openWallet 029 · [Combined approval](../../requirements/mobile-delivery-evidence-handoff.md#approved-decisions)
