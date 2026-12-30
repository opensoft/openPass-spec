# 013 · Connect passkey and agent sign-ins

**openPass · Step 14 of 14 · Evidence closure approved by Brett · 2026-12-29 · Design and specification only**

[Approved CL01–CL06](../../requirements/mobile-delivery-evidence-closure.md#approved-decisions) · [Reconciliation](delivery-evidence-reconciliation.md) · [Handoff](delivery-evidence-handoff.md) · [Case limits](../../requirements/mobile-delivery-evidence-closure/cases.csv) · [Checkpoints](../../requirements/mobile-delivery-evidence-closure/checkpoints.csv)

**Evidence open** · Collection and execution are on hold. These criteria describe future decisions. No result or reviewer has been recorded.

## Keep the joint sign-in claim open at the final checkpoint

| Scope | Packet limits | Cases in scope | Plans | Safeguards | Conditional X01 | Local tasks |
| --- | --- | --- | --- | --- | --- | --- |
| First | Guard only | 3 | 29 | 29 | 0 | 8 |
| Through Next | Guards and conditional X01 | 12 | 77 | 29 | 48 | 13 |

**First** · [X01-13 · Distinguish a lookup failure from absence](../../openspec/changes/define-mobile-wallet-handoffs/specs/mobile-wallet-handoffs/spec.md#scenario-x01-13-distinguish-a-lookup-failure-from-absence) · Guard only · Example `013-US1-X01-13-X01.1@WEB`

Both clients are limited to safe unavailability and stale status. Keep a private reference unconfirmed and standalone vault access available. Lack of a reply cannot establish credential absence.

**Through Next** · [X01-14 · Reject a switched caller](../../openspec/changes/define-mobile-wallet-handoffs/specs/mobile-wallet-handoffs/spec.md#scenario-x01-14-reject-a-switched-caller) · Conditional X01 · Example `013-US2-X01-14-X01.6@WEB`

Keep all 48 positive X01 targets conditional. Require matching versions, released fixtures, verified requester and account, separate consent and a lookup valid for at most 60 seconds. Compare the original request with the actual platform return.

**Reopen when the basis changes** · A changed caller, account, tenant, origin or revision invalidates the association. Require disposal of the late result, preserved bindings and no second assertion or fallback. Revisit both N-D004-013 rows without transferring Autofill proof.

**Limit** · Keep N013-T008 and N013-T022 in force. Verify all seven incoming dependencies separately. Hold replacement, removal and every X02 operation. The final task cannot authorize release or settle external effects.

## Evidence needed at close

Use the [planned T022 check](tasks.md) only for selected work. Check cancellation, account switching, expiry and late receipts across both product boundaries. Restore the initiating focus without exposing login choices, credentials or unconfirmed results to the agent, logs or public views. Keep omitted actions outside the claim.

**013/T022 remains unchecked** · Reassess the earlier restriction under the updated decision. Review the [planned check](../../requirements/mobile-delivery-evidence/checks.csv) at line 221 and the [scope-specific order](../../requirements/mobile-delivery-dependencies/order.csv) before attribution.

| Packet | Plans | Permitted scope | Vault build references needed | Additional path splits¹ |
| --- | --- | --- | --- | --- |
| `F-013-WEB` | 14 | Guard only | — | — |
| `F-013-VAULT` | 15 | Guard only | 15 | — |
| `N-013-WEB` | 40 | Guards and conditional X01 | — | — |
| `N-013-VAULT` | 37 | Guards and conditional X01 | 31 | — |

¹ Line numbers refer to [readiness paths](../../requirements/mobile-delivery-evidence-readiness/paths.csv). Keep all [packet exclusions](../../requirements/mobile-delivery-evidence-reconciliation/packets.csv). A dash in the split column means no additional split. The original exclusions still apply.

## What remains open

| Scope | Review rows here | Excluded rows | Joint rows | Earlier plan IDs used here | Local IDs needed later | Review later at |
| --- | --- | --- | --- | --- | --- | --- |
| First | 21 | 1 | 0 | 61 | 0 | — |
| Through Next | 27 | 1 | 2 | 63 | 0 | — |

Review [comparison limits](../../requirements/mobile-delivery-evidence-reconciliation/comparisons.csv) by step 14. Excluded and joint rows are subsets of the review rows. Retain independent outcomes for empty, guarded or unmatched sides.

No selected local plan ID is cited at a later feature step. Preserve all exclusions, outgoing constraints and any dependency on earlier work.

**Joint holds** · `N-D004-013@WEB`, `N-D004-013@VAULT`. Keep these claims open even where the routes match.

**[Through Next closing decision](../../requirements/mobile-delivery-evidence-readiness/rechecks.csv)** · `N013-T022` · Do not close X01 without both sides. X02 remains wholly deferred, including any broker dispatch, repeated debit or provider sign-out claim.

[OpenSpec items 3.1, 3.2, 3.3](../../openspec/changes/define-mobile-wallet-handoffs/tasks.md) remain open. Use [gates](../../requirements/mobile-delivery-evidence-readiness/gates.csv) for their timing, proposed reviewers and missing evidence. Review all 15 separate X01 items for applicability across 026 and 013. Keep any unresolved effect with its original authority and identify the next permitted status check.

Previous openWallet 029 · [Combined approval](../../requirements/mobile-delivery-evidence-closure.md#approved-decisions)
