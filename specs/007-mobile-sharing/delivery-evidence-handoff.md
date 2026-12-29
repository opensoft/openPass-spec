# 007 · Share a login or a vault

**openPass · Step 04 of 14 · Evidence handoff approved by Brett · 2026-12-28 · Design and specification only**

[Approved EH01–EH06](../../requirements/mobile-delivery-evidence-handoff.md#approved-decisions) · [Approved readiness](delivery-evidence-readiness.md) · [Evidence plan](delivery-evidence.md) · [First](#first) · [Through Next](#through-next) · [Review obligations](#review-obligations) · [Blank transfer sheet](../../requirements/mobile-delivery-evidence-handoff/transfer.md)

**Collection on hold** · No candidate, reviewer assignment, attempt or result. All examples describe future comparisons with fictional inputs.

## Revocation and write availability

**Request** · Ask the vault owner reviewer to distinguish removal of one grant from loss of the last grant. Request a current membership view, grant paths and separate aliases for removal and any required rotation.

**What to return** · Record denial, rotation and write availability independently. An interrupted rotation must leave revocation in force and required writes paused. Refer the existing rotation to the service without repeating removal.

**Keep separate** · Preserve separately valid access. Only the shared vault owner controls membership. Household management in 011 cannot establish a vault grant. Keep the 007 → 011 comparison excluded.

Use [packets](../../requirements/mobile-delivery-evidence-handoff/packets.csv) to find the proposed reviewer and the exact check, path and gate lines. Filter [lookup](../../requirements/mobile-delivery-evidence-handoff/lookup.csv) by the packet column for your scope. Each question below is one example. Retain every selected plan and the exclusions in [cases](../../requirements/mobile-delivery-evidence/cases.csv).

## First

**No First packet.** Keep this feature outside collection. Preserve only the applicable limitations on other features and the excluded comparisons below. Do not mark this scope passed, failed or skipped.

**Recheck here** · 9 [client comparisons](../../requirements/mobile-delivery-evidence-handoff/comparisons.csv) at step 04 for First. Excluded 1, Local only 8. Check each additional hold before interpreting coverage.

**Later reviews** · [009](../009-mobile-account-controls/delivery-evidence-handoff.md) (F-D007-009) · [011](../011-mobile-family-and-organization/delivery-evidence-handoff.md) (F-D007-011). Send only scoped references or an explicit gap. A listed route can be excluded.

**[Rechecks](../../requirements/mobile-delivery-evidence-handoff/rechecks.csv)** · 0 applicable file comparisons, 5 excluded. Keep both file revisions identifiable.

## Through Next

| Packet | Plans | New in Next | Behavior | Isolate branches | Guard only | Conditional X01 |
| --- | --- | --- | --- | --- | --- | --- |
| `N-007-WEB` | 150 | 150 | 133 | 17 | 0 | 0 |

**N-007-WEB** · [P20-13 · Complete rotation before resuming writes](../../openspec/changes/define-mobile-sharing/specs/mobile-sharing/spec.md#scenario-p20-13-complete-rotation-before-resuming-writes) · P20.9 · Behavior

`007-US3-P20-13-P20.9@WEB` · [Observation](../../requirements/mobile-delivery-evidence/observations.csv) line 532 · [Target](../../requirements/mobile-delivery-evidence-readiness/targets.csv) line 1390 · [Indirect rechecks](../../requirements/mobile-delivery-evidence-handoff/impact.csv) `N-007-I04`

After final access loss, what still prevents a write? Require the current membership, retained-item protection and rotation confirmation separately.

**Recheck here** · 9 [client comparisons](../../requirements/mobile-delivery-evidence-handoff/comparisons.csv) at step 04 for Through Next. Joint comparison 5, Separate clients 4. Check each additional hold before interpreting coverage.

**Later reviews** · [009](../009-mobile-account-controls/delivery-evidence-handoff.md) (N-D007-009) · [011](../011-mobile-family-and-organization/delivery-evidence-handoff.md) (N-D007-011). Send only scoped references or an explicit gap. A listed route can be excluded.

**[Rechecks](../../requirements/mobile-delivery-evidence-handoff/rechecks.csv)** · 5 applicable file comparisons, 0 excluded. Keep both file revisions identifiable.

## Review obligations

| Open item | When | Proposed reviewer | If missing |
| --- | --- | --- | --- |
| [3.1](../../openspec/changes/define-mobile-sharing/tasks.md) | Scope review | Product and design reviewers | Return an ambiguous comparison for clarification before credit. |
| [3.2](../../openspec/changes/define-mobile-sharing/tasks.md) | Before implementation | Delivery owner to be named | Hold implementation entry if any required decision or comparison is missing. |
| [3.3](../../openspec/changes/define-mobile-sharing/tasks.md) | Before implementation | Product and security reviewers | Neither review supplies build, physical, pilot or release evidence. |

Use [gates](../../requirements/mobile-delivery-evidence-readiness/gates.csv) for the minimum record and timing. Return unresolved effects to the original authority with the permitted next lookup. Preserve the [decision](../../requirements/mobile-delivery-handoff/record.md) and [observation](../../requirements/mobile-delivery-evidence/observation.md) templates unchanged.

Previous [006](../006-mobile-organization-and-search/delivery-evidence-handoff.md) · Next [008](../008-mobile-data-portability/delivery-evidence-handoff.md)
