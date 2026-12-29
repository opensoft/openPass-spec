# 011 · Manage membership, succession and recovery

**openPass · Step 08 of 14 · Evidence closure approved by Brett · 2026-12-29 · Design and specification only**

[Approved CL01–CL06](../../requirements/mobile-delivery-evidence-closure.md#approved-decisions) · [Reconciliation](delivery-evidence-reconciliation.md) · [Handoff](delivery-evidence-handoff.md) · [Case limits](../../requirements/mobile-delivery-evidence-closure/cases.csv) · [Checkpoints](../../requirements/mobile-delivery-evidence-closure/checkpoints.csv)

**Evidence open** · Collection and execution are on hold. These criteria describe future decisions. No result or reviewer has been recorded.

## Close succession only when both roles agree

| Scope | Packet limits | Cases in scope | Plans | Safeguards | Conditional X01 | Local tasks |
| --- | --- | --- | --- | --- | --- | --- |
| First | Outside | 0 | 0 | 0 | 0 | 0 |
| Through Next | Selected behavior | 13 | 26 | 0 | 0 | 13 |

**First** · Outside scope. No First packet or close task applies.

Keep the existing owner and recovery limits visible in earlier features. No household change can be credited to this scope.

**Through Next** · [P38-16 · Verify the intended successor independently](../../openspec/changes/define-mobile-family-and-organization/specs/mobile-family-and-organization/spec.md#scenario-p38-16-verify-the-intended-successor-independently) · Selected branches · Example `011-US2-P38-16-P38.1@WEB`

Match the exact household, owner, active successor, version, policy and deadline. Require fresh owner confirmation and separately verified successor acceptance. Recheck both identities, eligibility and terms at acceptance. Compare one confirmed transition, one Owner, the former owner as Member and matching receipts for both parties.

**Reopen when the basis changes** · If a successor loses eligibility, a deadline passes or replies conflict, preserve the last confirmed ownership and reconcile the same request. Pending, cancelled, declined, expired or stale requests cannot supply a confirmed transfer.

**Limit** · Keep vault ownership, direct grants, keys, recovery and unrelated households unchanged. Company controls, assisted recovery and emergency access remain separate.

## Evidence needed at close

Use the [planned T025 check](tasks.md) only for selected work. Check keyboard traversal, role announcements, back navigation and redaction across both parties’ views. Verify that management never reveals Personal and that a closed helper or beneficiary request cannot reopen protected data. Keep omitted actions outside the claim.

**011/T025 remains unchecked** · First has no closing result to reuse. Establish the selected Next comparison independently. Review the [planned check](../../requirements/mobile-delivery-evidence/checks.csv) at line 175 and the [scope-specific order](../../requirements/mobile-delivery-dependencies/order.csv) before attribution.

| Packet | Plans | Permitted scope | Vault build references needed | Additional path splits¹ |
| --- | --- | --- | --- | --- |
| `N-011-WEB` | 26 | Selected behavior | — | — |

¹ Line numbers refer to [readiness paths](../../requirements/mobile-delivery-evidence-readiness/paths.csv). Keep all [packet exclusions](../../requirements/mobile-delivery-evidence-reconciliation/packets.csv). A dash in the split column means no additional split. The original exclusions still apply.

## What remains open

| Scope | Review rows here | Excluded rows | Joint rows | Earlier plan IDs used here | Local IDs needed later | Review later at |
| --- | --- | --- | --- | --- | --- | --- |
| First | 5 | 1 | 0 | 6 | 0 | — |
| Through Next | 5 | 1 | 0 | 6 | 0 | — |

Review [comparison limits](../../requirements/mobile-delivery-evidence-reconciliation/comparisons.csv) by step 08. Excluded and joint rows are subsets of the review rows. Retain independent outcomes for empty, guarded or unmatched sides.

No selected local plan ID is cited at a later feature step. Preserve all exclusions, outgoing constraints and any dependency on earlier work.

**[Through Next closing decision](../../requirements/mobile-delivery-evidence-readiness/rechecks.csv)** · `N011-T025` · No company coverage, helper recovery, emergency viewing or change to unrelated vault ownership. Never treat succession as account closure.

[OpenSpec items 3.1, 3.2, 3.3](../../openspec/changes/define-mobile-family-and-organization/tasks.md) remain open. Use [gates](../../requirements/mobile-delivery-evidence-readiness/gates.csv) for their timing, proposed reviewers and missing evidence. Keep any unresolved effect with its original authority and identify the next permitted status check.

Previous [010](../010-mobile-access-continuity/delivery-evidence-closure.md) · Next [012](../012-mobile-security-fixes/delivery-evidence-closure.md)
