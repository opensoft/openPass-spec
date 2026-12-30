# 006 · Find, organize and recover items

**openPass · Step 03 of 14 · Evidence closure approved by Brett · 2026-12-29 · Design and specification only**

[Approved CL01–CL06](../../requirements/mobile-delivery-evidence-closure.md#approved-decisions) · [Reconciliation](delivery-evidence-reconciliation.md) · [Handoff](delivery-evidence-handoff.md) · [Case limits](../../requirements/mobile-delivery-evidence-closure/cases.csv) · [Checkpoints](../../requirements/mobile-delivery-evidence-closure/checkpoints.csv)

**Evidence open** · Collection and execution are on hold. These criteria describe future decisions. No result or reviewer has been recorded.

## Separate a permitted restore from the restricted-field refusal

| Scope | Packet limits | Cases in scope | Plans | Safeguards | Conditional X01 | Local tasks |
| --- | --- | --- | --- | --- | --- | --- |
| First | Selected behavior | 14 | 27 | 0 | 0 | 12 |
| Through Next | Selected behavior | 55 | 92 | 0 | 0 | 20 |

**First** · [P16-08 · Resolve a locked source](../../openspec/changes/define-mobile-organization-and-search/specs/mobile-organization-and-search/spec.md#scenario-p16-08-resolve-a-locked-source) · All routes on one or more clients · Example `006-US1-P16-08-P16.7@WEB`

Require an authorized vault switch before showing protected search results. Check cancellation without switching and loss of access with the old query and previews cleared.

**Through Next** · [P15-06 · Restore without rewriting history](../../openspec/changes/define-mobile-organization-and-search/specs/mobile-organization-and-search/spec.md#scenario-p15-06-restore-without-rewriting-history) · Restore hold · Example `006-US3-P15-06-P15.3@WEB`

Require the selected revision, reviewed current head and current field restrictions. An authorized success records one revision with earlier attribution intact. A forbidden revision must cause no reveal, write or history change.

**Reopen when the basis changes** · A newer head or policy revision invalidates the comparison. Reopen the affected history decision and N-D005-006@WEB. Require an independent refusal under current policy before considering full credit.

**Limit** · Keep P08-13 deferred. A P08-12 import result cannot substitute. A separate card action needs a scope decision. Keep smart predicates, automatic membership and contact joins out.

## Evidence needed at close

Use the [planned T021 check](tasks.md) only for selected work. Keep filter focus and accessible time feedback coherent across the three stories. Revoke an item while a shortcut, history sheet and code search are outstanding and clear their protected content. Keep omitted actions outside the claim.

**006/T021 remains unchecked** · Recheck the existing close task against the current scope and inputs. Review the [planned check](../../requirements/mobile-delivery-evidence/checks.csv) at line 65 and the [scope-specific order](../../requirements/mobile-delivery-dependencies/order.csv) before attribution.

| Packet | Plans | Permitted scope | Vault build references needed | Additional path splits¹ |
| --- | --- | --- | --- | --- |
| `F-006-WEB` | 27 | Selected behavior | — | — |
| `N-006-WEB` | 92 | Selected behavior | — | — |

¹ Line numbers refer to [readiness paths](../../requirements/mobile-delivery-evidence-readiness/paths.csv). Keep all [packet exclusions](../../requirements/mobile-delivery-evidence-reconciliation/packets.csv). A dash in the split column means no additional split. The original exclusions still apply.

## What remains open

| Scope | Review rows here | Excluded rows | Joint rows | Earlier plan IDs used here | Local IDs needed later | Review later at |
| --- | --- | --- | --- | --- | --- | --- |
| First | 14 | 0 | 2 | 54 | 0 | — |
| Through Next | 14 | 0 | 6 | 54 | 8 | [008](../008-mobile-data-portability/delivery-evidence-closure.md), [012](../012-mobile-security-fixes/delivery-evidence-closure.md) |

Review [comparison limits](../../requirements/mobile-delivery-evidence-reconciliation/comparisons.csv) by step 03. Excluded and joint rows are subsets of the review rows. Retain independent outcomes for empty, guarded or unmatched sides.

**Later use** · Find `006-US2-P13-02-P13.1@WEB` in [later reviews](../../requirements/mobile-delivery-evidence-closure/later-reviews.csv) under Through Next. Compare `N-D006-012@WEB`. A local result alone cannot close these comparisons.

**Joint holds** · `N-D005-006@WEB`. Keep these claims open even where the routes match.

[OpenSpec items 3.1, 3.2, 3.3](../../openspec/changes/define-mobile-organization-and-search/tasks.md) remain open. Use [gates](../../requirements/mobile-delivery-evidence-readiness/gates.csv) for their timing, proposed reviewers and missing evidence. Keep any unresolved effect with its original authority and identify the next permitted status check.

Previous [005](../005-mobile-vault-items/delivery-evidence-closure.md) · Next [007](../007-mobile-sharing/delivery-evidence-closure.md)
