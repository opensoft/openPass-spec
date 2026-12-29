# 005 · Save and use private items

**openPass · Step 02 of 14 · Evidence closure approved by Brett · 2026-12-29 · Design and specification only**

[Approved CL01–CL06](../../requirements/mobile-delivery-evidence-closure.md#approved-decisions) · [Reconciliation](delivery-evidence-reconciliation.md) · [Handoff](delivery-evidence-handoff.md) · [Case limits](../../requirements/mobile-delivery-evidence-closure/cases.csv) · [Checkpoints](../../requirements/mobile-delivery-evidence-closure/checkpoints.csv)

**Evidence open** · Collection and execution are on hold. These criteria describe future decisions. No result or reviewer has been recorded.

## Separate a saved item from delivery to a caller

| Scope | Packet limits | Cases in scope | Plans | Safeguards | Conditional X01 | Local tasks |
| --- | --- | --- | --- | --- | --- | --- |
| First | Selected behavior | 33 | 96 | 0 | 0 | 12 |
| Through Next | Selected behavior | 46 | 109 | 1 | 0 | 19 |

**First** · [P06-03 · Invalidate the request](../../openspec/changes/define-mobile-vault-items/specs/mobile-vault-items/spec.md#scenario-p06-03-invalidate-the-request) · Split clients · Example `005-US1-P06-03-P06.1@WEB`

After a caller changes, require discarded pending values, zero service writes and zero deliveries to the recipient. After lock, require fresh selection. Keep P06.1 in the browser and P06.2 in Autofill. A saved login cannot stand in for a fill.

**Through Next** · [P07-07 · Copy only the requested text](../../openspec/changes/define-mobile-vault-items/specs/mobile-vault-items/spec.md#scenario-p07-07-copy-only-the-requested-text) · All routes on one or more clients · Example `005-US2-P07-07-P07.1@WEB`

For a selected note range require permission at copy time, an exact selection and the P04-05 clipboard check. A stale selection cannot fall back to the whole note. Keep P08-12 to import safeguards.

**Reopen when the basis changes** · A new app signer or page origin invalidates the old approval. A clipboard replacement must survive the older timer. Reopen only the affected recipient, save and clipboard claims, including relevant returns to 012 or 013.

**Limit** · Keep checkout, card changes and identity workflows outside scope. The existing P08-13 restriction remains relevant to 006 without authorizing a card operation.

## Evidence needed at close

Use the [planned T021 check](tasks.md) only for selected work. Apply timed masking, safe clipboard ownership and cancellation to every field type. Interrupt a reveal and attachment picker with lock, then verify history, screen-reader output and returned focus contain no protected value. Keep omitted actions outside the claim.

**005/T021 remains unchecked** · Compare the original limits with the returning inputs. Keep both revisions visible. Review the [planned check](../../requirements/mobile-delivery-evidence/checks.csv) at line 44 and the [scope-specific order](../../requirements/mobile-delivery-dependencies/order.csv) before attribution.

| Packet | Plans | Permitted scope | Vault build references needed | Additional path splits¹ |
| --- | --- | --- | --- | --- |
| `F-005-WEB` | 48 | Selected behavior | — | — |
| `F-005-VAULT` | 29 | Selected behavior | 29 | 19 |
| `F-005-FILL` | 19 | Selected behavior | — | 19 |
| `N-005-WEB` | 61 | Selected behavior | — | — |
| `N-005-VAULT` | 29 | Selected behavior | 29 | 176 |
| `N-005-FILL` | 19 | Selected behavior | — | 176 |

¹ Line numbers refer to [readiness paths](../../requirements/mobile-delivery-evidence-readiness/paths.csv). Keep all [packet exclusions](../../requirements/mobile-delivery-evidence-reconciliation/packets.csv). A dash in the split column means no additional split. The original exclusions still apply.

## What remains open

| Scope | Review rows here | Excluded rows | Joint rows | Earlier plan IDs used here | Local IDs needed later | Review later at |
| --- | --- | --- | --- | --- | --- | --- |
| First | 6 | 0 | 6 | 8 | 31 | [006](../006-mobile-organization-and-search/delivery-evidence-closure.md), [007](../007-mobile-sharing/delivery-evidence-closure.md), [012](../012-mobile-security-fixes/delivery-evidence-closure.md), [013](../013-mobile-wallet-handoffs/delivery-evidence-closure.md) |
| Through Next | 6 | 0 | 6 | 8 | 33 | [006](../006-mobile-organization-and-search/delivery-evidence-closure.md), [007](../007-mobile-sharing/delivery-evidence-closure.md), [008](../008-mobile-data-portability/delivery-evidence-closure.md), [010](../010-mobile-access-continuity/delivery-evidence-closure.md), [012](../012-mobile-security-fixes/delivery-evidence-closure.md), [013](../013-mobile-wallet-handoffs/delivery-evidence-closure.md) |

Review [comparison limits](../../requirements/mobile-delivery-evidence-reconciliation/comparisons.csv) by step 02. Excluded and joint rows are subsets of the review rows. Retain independent outcomes for empty, guarded or unmatched sides.

**Later use** · Find `005-US1-P04-03-P04.1@WEB` in [later reviews](../../requirements/mobile-delivery-evidence-closure/later-reviews.csv) under Through Next. Compare `N-RP13.2@WEB`, `N-D005-007@WEB`, `N-RX01.5@WEB`. A local result alone cannot close these comparisons.

**[Through Next closing decision](../../requirements/mobile-delivery-evidence-readiness/rechecks.csv)** · `N-repeat-F005-T021` · Retain First exclusions unless a named Next action covers the effect. Compare the First receipt with a fresh observation.

[OpenSpec items 3.1, 3.2, 3.3](../../openspec/changes/define-mobile-vault-items/tasks.md) remain open. Use [gates](../../requirements/mobile-delivery-evidence-readiness/gates.csv) for their timing, proposed reviewers and missing evidence. Keep any unresolved effect with its original authority and identify the next permitted status check.

Previous [004](../004-mobile-onboarding/delivery-evidence-closure.md) · Next [006](../006-mobile-organization-and-search/delivery-evidence-closure.md)
