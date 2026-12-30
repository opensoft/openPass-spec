# 012 · Review and fix security findings

**openPass · Step 09 of 14 · Evidence handoff approved by Brett · 2026-12-28 · Design and specification only**

[Approved EH01–EH06](../../requirements/mobile-delivery-evidence-handoff.md#approved-decisions) · [Approved readiness](delivery-evidence-readiness.md) · [Evidence plan](delivery-evidence.md) · [First](#first) · [Through Next](#through-next) · [Review obligations](#review-obligations) · [Blank transfer sheet](../../requirements/mobile-delivery-evidence-handoff/transfer.md)

**Collection on hold** · No candidate, reviewer assignment, attempt or result. All examples describe future comparisons with fictional inputs.

## Alert, site and vault decisions

**Request** · Ask the incident reviewer to confirm the current finding independently of 009 notification status. For the selected browser change, require the site acceptance reference, original operation and a separate vault decision.

**What to return** · After lock, compare the same device, origin, login revision, permission and original deadline. Unknown site status or a conflict blocks a vault write. Return to status lookup without another website submission.

**Keep separate** · First covers alert safeguards only. The later browser path cannot promote the Vault alert, the separate Autofill caller or a withdrawn recommendation into evidence of remediation.

Use [packets](../../requirements/mobile-delivery-evidence-handoff/packets.csv) to find the proposed reviewer and the exact check, path and gate lines. Filter [lookup](../../requirements/mobile-delivery-evidence-handoff/lookup.csv) by the packet column for your scope. Each question below is one example. Retain every selected plan and the exclusions in [cases](../../requirements/mobile-delivery-evidence/cases.csv).

## First

| Packet | Plans | New in Next | Behavior | Isolate branches | Guard only | Conditional X01 |
| --- | --- | --- | --- | --- | --- | --- |
| `F-012-WEB` | 7 | — | 0 | 0 | 7 | 0 |
| `F-012-VAULT` | 7 | — | 0 | 0 | 7 | 0 |

**F-012-WEB** · [P21-23 · Retire superseded advice](../../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#scenario-p21-23-retire-superseded-advice) · P30.4 · Guard only

`012-US4-P21-23-P30.4@WEB` · [Observation](../../requirements/mobile-delivery-evidence/observations.csv) line 1250 · [Target](../../requirements/mobile-delivery-evidence-readiness/targets.csv) line 827 · [Indirect rechecks](../../requirements/mobile-delivery-evidence-handoff/impact.csv) `F-012-I01`

Does the private alert stop at the authenticated boundary? Withhold incident correction and website outcomes.

**F-012-VAULT** · [P21-13 · Build the response checklist](../../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#scenario-p21-13-build-the-response-checklist) · P30.4 · Guard only

`012-US4-P21-13-P30.4@VAULT` · [Observation](../../requirements/mobile-delivery-evidence/observations.csv) line 1228 · [Target](../../requirements/mobile-delivery-evidence-readiness/targets.csv) line 818 · [Indirect rechecks](../../requirements/mobile-delivery-evidence-handoff/impact.csv) `F-012-I01`

What is hidden before authentication? A notification alone cannot establish the incident, affected item or completed action. Match 7 Vault targets to applicable verified builds.

**Recheck here** · 16 [client comparisons](../../requirements/mobile-delivery-evidence-handoff/comparisons.csv) at step 09 for First. Excluded 8, Guard only 4, Local only 4. Check each additional hold before interpreting coverage.

**[Rechecks](../../requirements/mobile-delivery-evidence-handoff/rechecks.csv)** · 4 applicable file comparisons, 4 excluded. Review F012-T002, F012-T019, F012-T023, F012-T024.

## Through Next

| Packet | Plans | New in Next | Behavior | Isolate branches | Guard only | Conditional X01 |
| --- | --- | --- | --- | --- | --- | --- |
| `N-012-WEB` | 105 | 98 | 90 | 6 | 9 | 0 |
| `N-012-VAULT` | 7 | 0 | 0 | 0 | 7 | 0 |

**N-012-WEB** · [P22-26 · Resume only the original pending change](../../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#scenario-p22-26-resume-only-the-original-pending-change) · P22.6 · Behavior

`012-US2-P22-26-P22.6@WEB` · [Observation](../../requirements/mobile-delivery-evidence/observations.csv) line 1226 · [Target](../../requirements/mobile-delivery-evidence-readiness/targets.csv) line 2084 · [Indirect rechecks](../../requirements/mobile-delivery-evidence-handoff/impact.csv) `N-012-I02`

After unlock, which original site result and deadline still apply? Require an independent save decision and no second site submission. Separate selected assertions on [path](../../requirements/mobile-delivery-evidence-readiness/paths.csv) line 284.

**N-012-VAULT** · [P21-23 · Retire superseded advice](../../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#scenario-p21-23-retire-superseded-advice) · P30.4 · Guard only

`012-US4-P21-23-P30.4@VAULT` · [Observation](../../requirements/mobile-delivery-evidence/observations.csv) line 1251 · [Target](../../requirements/mobile-delivery-evidence-readiness/targets.csv) line 2109 · [Indirect rechecks](../../requirements/mobile-delivery-evidence-handoff/impact.csv) `N-012-I03`

Can the alert boundary be verified independently of the new browser findings? Do not infer correction or remediation from dismissal. Match 7 Vault targets to applicable verified builds.

Reassess the applicability of 14 earlier targets. Preserve each earlier claim boundary and compare changed dependencies before reuse.

**Recheck here** · 16 [client comparisons](../../requirements/mobile-delivery-evidence-handoff/comparisons.csv) at step 09 for Through Next. Guard only 4, Joint comparison 2, Local only 6, Separate clients 3, Subset only 1. Check each additional hold before interpreting coverage.

**[Rechecks](../../requirements/mobile-delivery-evidence-handoff/rechecks.csv)** · 7 applicable file comparisons, 1 excluded. Review N012-T002, N012-T006, N012-T013, N012-T019, N-repeat-F012-T023, N-repeat-F012-T024.

## Review obligations

| Open item | When | Proposed reviewer | If missing |
| --- | --- | --- | --- |
| [3.1](../../openspec/changes/define-mobile-security-fixes/tasks.md) | Scope review | Product and design reviewers | Return an ambiguous comparison for clarification before credit. |
| [3.2](../../openspec/changes/define-mobile-security-fixes/tasks.md) | Before implementation | Delivery owner to be named | Hold implementation entry if any required decision or comparison is missing. |
| [3.3](../../openspec/changes/define-mobile-security-fixes/tasks.md) | Before implementation | Product and security reviewers | Neither review supplies build, physical, pilot or release evidence. |

Use [gates](../../requirements/mobile-delivery-evidence-readiness/gates.csv) for the minimum record and timing. Return unresolved effects to the original authority with the permitted next lookup. Preserve the [decision](../../requirements/mobile-delivery-handoff/record.md) and [observation](../../requirements/mobile-delivery-evidence/observation.md) templates unchanged.

Previous [011](../011-mobile-family-and-organization/delivery-evidence-handoff.md) · Next openWallet 026
