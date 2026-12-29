# 010 · Recover access and limit device exposure

**openPass · Step 07 of 14 · Evidence closure approved by Brett · 2026-12-29 · Design and specification only**

[Approved CL01–CL06](../../requirements/mobile-delivery-evidence-closure.md#approved-decisions) · [Reconciliation](delivery-evidence-reconciliation.md) · [Handoff](delivery-evidence-handoff.md) · [Case limits](../../requirements/mobile-delivery-evidence-closure/cases.csv) · [Checkpoints](../../requirements/mobile-delivery-evidence-closure/checkpoints.csv)

**Evidence open** · Collection and execution are on hold. These criteria describe future decisions. No result or reviewer has been recorded.

## Distinguish interruption before submission from unknown activation

| Scope | Packet limits | Cases in scope | Plans | Safeguards | Conditional X01 | Local tasks |
| --- | --- | --- | --- | --- | --- | --- |
| First | Selected behavior | 34 | 245 | 0 | 0 | 15 |
| Through Next | Selected behavior | 34 | 245 | 0 | 0 | 15 |

**First** · [P31-09 · Enforce the original deadlines](../../openspec/changes/define-mobile-access-continuity/specs/mobile-access-continuity/spec.md#scenario-p31-09-enforce-the-original-deadlines) · All routes on one or more clients · Example `010-US1-P31-09-P31.1@WEB`

Enforce 90 seconds from issue for initial phone proof. End setup at service expiry or ten minutes from challenge issue, whichever comes first. Count delivery and time away. Late access must clear the pending material and require fresh setup. Keep the original confirmed kit and unrelated items intact.

**Through Next** · [P31-10 · Separate interruption from an unknown result](../../openspec/changes/define-mobile-access-continuity/specs/mobile-access-continuity/spec.md#scenario-p31-10-separate-interruption-from-an-unknown-result) · All routes on one or more clients · Example `010-US1-P31-10-P31.4@WEB`

The plan IDs stay the same. Review the changed dependencies anyway. Before submission, resume only a valid setup with a copy already accessed in the session. Require renewed acknowledgment. After a missing submission reply require a locked vault, concealed material, preservation of all copies and an authorized check of the active ID after unlock. Never replay activation.

**Reopen when the basis changes** · A late reply, changed active kit or withdrawn device authority invalidates reliance on the earlier state. Preserve the last confirmed access decision and separately record any unresolved exposure on a disconnected phone.

**Limit** · Recovery still requires the owner proof. Helper decisions do not replace it. Do not infer remote erasure, offline edits, travel enforcement or physical qualification.

## Evidence needed at close

Use the [planned T022 check](tasks.md) only for selected work. Lock before background snapshots and suppress late recovery, sync and picker results. Check protected labels and suggestions after wake, time rollback, interrupted travel activation and registration withdrawal. Keep omitted actions outside the claim.

**010/T022 remains unchecked** · Reassess the earlier restriction under the updated decision. Review the [planned check](../../requirements/mobile-delivery-evidence/checks.csv) at line 150 and the [scope-specific order](../../requirements/mobile-delivery-dependencies/order.csv) before attribution.

| Packet | Plans | Permitted scope | Vault build references needed | Additional path splits¹ |
| --- | --- | --- | --- | --- |
| `F-010-WEB` | 120 | Selected behavior | — | — |
| `F-010-VAULT` | 125 | Selected behavior | 0 | — |
| `N-010-WEB` | 120 | Selected behavior | — | — |
| `N-010-VAULT` | 125 | Selected behavior | 0 | — |

¹ Line numbers refer to [readiness paths](../../requirements/mobile-delivery-evidence-readiness/paths.csv). Keep all [packet exclusions](../../requirements/mobile-delivery-evidence-reconciliation/packets.csv). A dash in the split column means no additional split. The original exclusions still apply.

## What remains open

| Scope | Review rows here | Excluded rows | Joint rows | Earlier plan IDs used here | Local IDs needed later | Review later at |
| --- | --- | --- | --- | --- | --- | --- |
| First | 23 | 1 | 16 | 40 | 4 | [011](../011-mobile-family-and-organization/delivery-evidence-closure.md) |
| Through Next | 23 | 1 | 16 | 45 | 4 | [011](../011-mobile-family-and-organization/delivery-evidence-closure.md) |

Review [comparison limits](../../requirements/mobile-delivery-evidence-reconciliation/comparisons.csv) by step 07. Excluded and joint rows are subsets of the review rows. Retain independent outcomes for empty, guarded or unmatched sides.

**Later use** · Find `010-US1-P33-08-P33.9@VAULT` in [later reviews](../../requirements/mobile-delivery-evidence-closure/later-reviews.csv) under Through Next. Compare `N-D010-011@VAULT`. A local result alone cannot close these comparisons.

**[Through Next closing decision](../../requirements/mobile-delivery-evidence-readiness/rechecks.csv)** · `N010-T022` · No travel queue, offline edit or remote erasure result. Require device evidence separately.

[OpenSpec items 3.1, 3.2, 3.3](../../openspec/changes/define-mobile-access-continuity/tasks.md) remain open. Use [gates](../../requirements/mobile-delivery-evidence-readiness/gates.csv) for their timing, proposed reviewers and missing evidence. Keep any unresolved effect with its original authority and identify the next permitted status check.

Previous [009](../009-mobile-account-controls/delivery-evidence-closure.md) · Next [011](../011-mobile-family-and-organization/delivery-evidence-closure.md)
