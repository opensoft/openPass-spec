# 007 · Share a login or a vault

**openPass · Step 04 of 14 · Evidence closure approved by Brett · 2026-12-29 · Design and specification only**

[Approved CL01–CL06](../../requirements/mobile-delivery-evidence-closure.md#approved-decisions) · [Reconciliation](delivery-evidence-reconciliation.md) · [Handoff](delivery-evidence-handoff.md) · [Case limits](../../requirements/mobile-delivery-evidence-closure/cases.csv) · [Checkpoints](../../requirements/mobile-delivery-evidence-closure/checkpoints.csv)

**Evidence open** · Collection and execution are on hold. These criteria describe future decisions. No result or reviewer has been recorded.

## Separate revocation, rotation and write availability

| Scope | Packet limits | Cases in scope | Plans | Safeguards | Conditional X01 | Local tasks |
| --- | --- | --- | --- | --- | --- | --- |
| First | Outside | 0 | 0 | 0 | 0 | 0 |
| Through Next | Selected behavior | 46 | 150 | 0 | 0 | 21 |

**First** · Outside scope. No First packet or close task applies.

Only earlier local findings and exclusions can be recorded. A link or item receipt from an earlier feature cannot establish a working share.

**Through Next** · [P20-13 · Complete rotation before resuming writes](../../openspec/changes/define-mobile-sharing/specs/mobile-sharing/spec.md#scenario-p20-13-complete-rotation-before-resuming-writes) · All routes on one or more clients · Example `007-US3-P20-13-P20.2@WEB`

After the final grant ends, check online denial, key update and write availability independently. If the person may have held the key, require confirmed protection of current items under a fresh key, access only for authorized remaining members and a fresh membership check before writes resume. For a surviving direct grant, preserve exactly the access still authorized.

**Reopen when the basis changes** · An obsolete grant, interrupted rotation or membership change invalidates the prior write decision. Keep revocation effective and writes paused where required. Reconcile the existing rotation without replaying the removal.

**Limit** · Keep membership control with the vault owner. Earlier copies remain a separate exposure. Household management cannot qualify 007 → 011.

## Evidence needed at close

Use the [planned T021 check](tasks.md) only for selected work. Unify accessibility, redaction and return behavior for received links, role receipts and rotation notices. On identity change clear pending views and ensure a sender cannot see a recipient’s inventory. Keep omitted actions outside the claim.

**007/T021 remains unchecked** · First has no closing result to reuse. Establish the selected Next comparison independently. Review the [planned check](../../requirements/mobile-delivery-evidence/checks.csv) at line 86 and the [scope-specific order](../../requirements/mobile-delivery-dependencies/order.csv) before attribution.

| Packet | Plans | Permitted scope | Vault build references needed | Additional path splits¹ |
| --- | --- | --- | --- | --- |
| `N-007-WEB` | 150 | Selected behavior | — | — |

¹ Line numbers refer to [readiness paths](../../requirements/mobile-delivery-evidence-readiness/paths.csv). Keep all [packet exclusions](../../requirements/mobile-delivery-evidence-reconciliation/packets.csv). A dash in the split column means no additional split. The original exclusions still apply.

## What remains open

| Scope | Review rows here | Excluded rows | Joint rows | Earlier plan IDs used here | Local IDs needed later | Review later at |
| --- | --- | --- | --- | --- | --- | --- |
| First | 9 | 1 | 0 | 32 | 0 | — |
| Through Next | 9 | 0 | 5 | 32 | 0 | — |

Review [comparison limits](../../requirements/mobile-delivery-evidence-reconciliation/comparisons.csv) by step 04. Excluded and joint rows are subsets of the review rows. Retain independent outcomes for empty, guarded or unmatched sides.

No selected local plan ID is cited at a later feature step. Preserve all exclusions, outgoing constraints and any dependency on earlier work.

The [OpenSpec 3.1 specification review](../../openspec/changes/define-mobile-sharing/design.md#implementation-handoff-review) is complete; [items 3.2 and 3.3](../../openspec/changes/define-mobile-sharing/tasks.md) remain open. Use [gates](../../requirements/mobile-delivery-evidence-readiness/gates.csv) for their timing, proposed reviewers and missing evidence. Keep any unresolved effect with its original authority and identify the next permitted status check.

Previous [006](../006-mobile-organization-and-search/delivery-evidence-closure.md) · Next [008](../008-mobile-data-portability/delivery-evidence-closure.md)
