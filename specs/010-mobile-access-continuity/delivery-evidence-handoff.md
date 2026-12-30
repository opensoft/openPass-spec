# 010 · Recover access and limit device exposure

**openPass · Step 07 of 14 · Evidence handoff approved by Brett · 2026-12-28 · Design and specification only**

[Approved EH01–EH06](../../requirements/mobile-delivery-evidence-handoff.md#approved-decisions) · [Approved readiness](delivery-evidence-readiness.md) · [Evidence plan](delivery-evidence.md) · [First](#first) · [Through Next](#through-next) · [Review obligations](#review-obligations) · [Blank transfer sheet](../../requirements/mobile-delivery-evidence-handoff/transfer.md)

**Collection on hold** · No candidate, reviewer assignment, attempt or result. All examples describe future comparisons with fictional inputs.

## Recovery proof and a lost response

**Request** · Have the recovery reviewer identify the current owner proof, active kit alias and original deadline. Distinguish interruption before submission from an unknown result after submission.

**What to return** · For a lost submission, keep all copies, conceal pending details and refer the original active ID for an authorized online check after unlock. Do not replay activation, extend a deadline or substitute helper decisions.

**Keep separate** · Keep the P31-09 and P31-10 comparison together. Report residual exposure separately. Preserve missing ownership proof across the 011 boundary and keep assisted recovery outside the household transfer.

Use [packets](../../requirements/mobile-delivery-evidence-handoff/packets.csv) to find the proposed reviewer and the exact check, path and gate lines. Filter [lookup](../../requirements/mobile-delivery-evidence-handoff/lookup.csv) by the packet column for your scope. Each question below is one example. Retain every selected plan and the exclusions in [cases](../../requirements/mobile-delivery-evidence/cases.csv).

## First

| Packet | Plans | New in Next | Behavior | Isolate branches | Guard only | Conditional X01 |
| --- | --- | --- | --- | --- | --- | --- |
| `F-010-WEB` | 120 | — | 66 | 54 | 0 | 0 |
| `F-010-VAULT` | 125 | — | 80 | 45 | 0 | 0 |

**F-010-WEB** · [P33-10 · Distinguish a lost factor from a lost kit](../../openspec/changes/define-mobile-access-continuity/specs/mobile-access-continuity/spec.md#scenario-p33-10-distinguish-a-lost-factor-from-a-lost-kit) · P33.2 · Isolate branches

`010-US1-P33-10-P33.2@WEB` · [Observation](../../requirements/mobile-delivery-evidence/observations.csv) line 1060 · [Target](../../requirements/mobile-delivery-evidence-readiness/targets.csv) line 752 · [Indirect rechecks](../../requirements/mobile-delivery-evidence-handoff/impact.csv) `F-010-I02`

With helper decisions but missing owner proof, which existing route remains available? Require zero restore and no support override.

**F-010-VAULT** · [P31-10 · Separate interruption from an unknown result](../../openspec/changes/define-mobile-access-continuity/specs/mobile-access-continuity/spec.md#scenario-p31-10-separate-interruption-from-an-unknown-result) · P31.5 · Behavior

`010-US1-P31-10-P31.5@VAULT` · [Observation](../../requirements/mobile-delivery-evidence/observations.csv) line 971 · [Target](../../requirements/mobile-delivery-evidence-readiness/targets.csv) line 663 · [Indirect rechecks](../../requirements/mobile-delivery-evidence-handoff/impact.csv) `F-010-I01`

After interruption, can the device conceal the code and require unlock and a renewed acknowledgment without changing the current kit?

**Recheck here** · 23 [client comparisons](../../requirements/mobile-delivery-evidence-handoff/comparisons.csv) at step 07 for First. Excluded 1, Joint comparison 16, Local only 4, Subset only 2. Check each additional hold before interpreting coverage.

**Later reviews** · [011](../011-mobile-family-and-organization/delivery-evidence-handoff.md) (F-D010-011) · [012](../012-mobile-security-fixes/delivery-evidence-handoff.md) (F-D010-012). Send only scoped references or an explicit gap. A listed route can be excluded.

**[Rechecks](../../requirements/mobile-delivery-evidence-handoff/rechecks.csv)** · 11 applicable file comparisons, 3 excluded. Review F010-T001, F010-T006, F010-T010, F010-T022.

## Through Next

| Packet | Plans | New in Next | Behavior | Isolate branches | Guard only | Conditional X01 |
| --- | --- | --- | --- | --- | --- | --- |
| `N-010-WEB` | 120 | 0 | 66 | 54 | 0 | 0 |
| `N-010-VAULT` | 125 | 0 | 80 | 45 | 0 | 0 |

**N-010-WEB** · [P31-09 · Enforce the original deadlines](../../openspec/changes/define-mobile-access-continuity/specs/mobile-access-continuity/spec.md#scenario-p31-09-enforce-the-original-deadlines) · P31.4 · Behavior

`010-US1-P31-09-P31.4@WEB` · [Observation](../../requirements/mobile-delivery-evidence/observations.csv) line 958 · [Target](../../requirements/mobile-delivery-evidence-readiness/targets.csv) line 1816 · [Indirect rechecks](../../requirements/mobile-delivery-evidence-handoff/impact.csv) `N-010-I01`

Can time away extend setup? Compare the original deadline and P31-10 status before permitting any later attempt. Review P31-10 on this client.

**N-010-VAULT** · [P33-10 · Distinguish a lost factor from a lost kit](../../openspec/changes/define-mobile-access-continuity/specs/mobile-access-continuity/spec.md#scenario-p33-10-distinguish-a-lost-factor-from-a-lost-kit) · P33.9 → P02.3 · Behavior

`010-US1-P33-10-P33.9@VAULT` · [Observation](../../requirements/mobile-delivery-evidence/observations.csv) line 1072 · [Target](../../requirements/mobile-delivery-evidence-readiness/targets.csv) line 1930 · [Indirect rechecks](../../requirements/mobile-delivery-evidence-handoff/impact.csv) `N-010-I02`

Can this device explain the missing proof without treating helper approvals as recovery? Keep an existing unlock separate from restoration.

Reassess the applicability of 245 earlier targets. Preserve each earlier claim boundary and compare changed dependencies before reuse.

**Recheck here** · 23 [client comparisons](../../requirements/mobile-delivery-evidence-handoff/comparisons.csv) at step 07 for Through Next. Excluded 1, Joint comparison 16, Local only 2, Subset only 4. Check each additional hold before interpreting coverage.

**Later reviews** · [011](../011-mobile-family-and-organization/delivery-evidence-handoff.md) (N-D010-011) · [012](../012-mobile-security-fixes/delivery-evidence-handoff.md) (N-D010-012). Send only scoped references or an explicit gap. A listed route can be excluded.

**[Rechecks](../../requirements/mobile-delivery-evidence-handoff/rechecks.csv)** · 11 applicable file comparisons, 3 excluded. Review N010-T022, N-repeat-F010-T001, N-repeat-F010-T006, N-repeat-F010-T010.

## Review obligations

| Open item | When | Proposed reviewer | If missing |
| --- | --- | --- | --- |
| [3.1](../../openspec/changes/define-mobile-access-continuity/tasks.md) | Scope review | Product and design reviewers | Return an ambiguous comparison for clarification before credit. |
| [3.2](../../openspec/changes/define-mobile-access-continuity/tasks.md) | Before implementation | Delivery owner to be named | Hold implementation entry if any required decision or comparison is missing. |
| [3.3](../../openspec/changes/define-mobile-access-continuity/tasks.md) | Before implementation | Product and security reviewers | Neither review supplies build, physical, pilot or release evidence. |

Use [gates](../../requirements/mobile-delivery-evidence-readiness/gates.csv) for the minimum record and timing. Return unresolved effects to the original authority with the permitted next lookup. Preserve the [decision](../../requirements/mobile-delivery-handoff/record.md) and [observation](../../requirements/mobile-delivery-evidence/observation.md) templates unchanged.

Previous [009](../009-mobile-account-controls/delivery-evidence-handoff.md) · Next [011](../011-mobile-family-and-organization/delivery-evidence-handoff.md)
