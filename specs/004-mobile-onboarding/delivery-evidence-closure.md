# 004 · Sign in and open Personal

**openPass · Step 01 of 14 · Evidence closure approved by Brett · 2026-12-29 · Design and specification only**

[Approved CL01–CL06](../../requirements/mobile-delivery-evidence-closure.md#approved-decisions) · [Reconciliation](delivery-evidence-reconciliation.md) · [Handoff](delivery-evidence-handoff.md) · [Case limits](../../requirements/mobile-delivery-evidence-closure/cases.csv) · [Checkpoints](../../requirements/mobile-delivery-evidence-closure/checkpoints.csv)

**Evidence open** · Collection and execution are on hold. These criteria describe future decisions. No result or reviewer has been recorded.

## Lock, late results and a returning import

| Scope | Packet limits | Cases in scope | Plans | Safeguards | Conditional X01 | Local tasks |
| --- | --- | --- | --- | --- | --- | --- |
| First | Selected behavior | 67 | 181 | 8 | 0 | 21 |
| Through Next | Selected behavior | 77 | 193 | 8 | 0 | 22 |

**First** · [M10-11 · Lock and retire the view](../../openspec/changes/define-mobile-onboarding/specs/mobile-vault-contents/spec.md#scenario-m10-11-lock-and-retire-the-view) · All routes on one or more clients · Example `004-US3-M10-11-P03.1@WEB`

Use the directory and search return on both clients. Require cleared sensitive state, rejection of late results and a return to the locked directory only while authorized. Otherwise require sign-in. Keep valid device verification independent from fresh vault unlock.

**Through Next** · [M08-07 · Reconcile an interrupted import](../../openspec/changes/define-mobile-onboarding/specs/mobile-onboarding/spec.md#scenario-m08-07-reconcile-an-interrupted-import) · All routes on one or more clients · Example `004-US1-M08-07-P01.15@WEB`

The browser gains the supported login CSV route. Reconcile its original transaction with 008 and account for every parsed row. Keep T012 off the Vault claim. A browser receipt cannot establish a device grant.

**Reopen when the basis changes** · After lock, a delayed search repopulates an accessibility label. Retain confirmed vault creation and reopen the privacy finding on that build. A lost import response goes to the original transaction before any retry.

**Limit** · Preserve the order of account, phone and vault decisions. Provider and file support remain client specific. Keep 2.4 open for authorized handoff and 2.5 for final qualification.

## Evidence needed at close

Use the [planned T022 check](tasks.md) only for selected work. Retire the active view before background callbacks. Exercise sleep, manual lock, focus return and a stale search across the directory and Quick access. Ensure protected values never reappear in the accessibility tree. Keep omitted actions outside the claim.

**004/T022 remains unchecked** · Recheck the existing close task against the current scope and inputs. Review the [planned check](../../requirements/mobile-delivery-evidence/checks.csv) at line 23 and the [scope-specific order](../../requirements/mobile-delivery-dependencies/order.csv) before attribution.

| Packet | Plans | Permitted scope | Vault build references needed | Additional path splits¹ |
| --- | --- | --- | --- | --- |
| `F-004-WEB` | 82 | Selected behavior | — | — |
| `F-004-VAULT` | 99 | Selected behavior | 0 | — |
| `N-004-WEB` | 94 | Selected behavior | — | — |
| `N-004-VAULT` | 99 | Selected behavior | 0 | 162 |

¹ Line numbers refer to [readiness paths](../../requirements/mobile-delivery-evidence-readiness/paths.csv). Keep all [packet exclusions](../../requirements/mobile-delivery-evidence-reconciliation/packets.csv). A dash in the split column means no additional split. The original exclusions still apply.

## What remains open

| Scope | Review rows here | Excluded rows | Joint rows | Earlier plan IDs used here | Local IDs needed later | Review later at |
| --- | --- | --- | --- | --- | --- | --- |
| First | 10 | 0 | 8 | 0 | 67 | [005](../005-mobile-vault-items/delivery-evidence-closure.md), [006](../006-mobile-organization-and-search/delivery-evidence-closure.md), [007](../007-mobile-sharing/delivery-evidence-closure.md), [009](../009-mobile-account-controls/delivery-evidence-closure.md), [010](../010-mobile-access-continuity/delivery-evidence-closure.md), [013](../013-mobile-wallet-handoffs/delivery-evidence-closure.md) |
| Through Next | 10 | 0 | 8 | 0 | 68 | [005](../005-mobile-vault-items/delivery-evidence-closure.md), [006](../006-mobile-organization-and-search/delivery-evidence-closure.md), [007](../007-mobile-sharing/delivery-evidence-closure.md), [008](../008-mobile-data-portability/delivery-evidence-closure.md), [009](../009-mobile-account-controls/delivery-evidence-closure.md), [010](../010-mobile-access-continuity/delivery-evidence-closure.md), [013](../013-mobile-wallet-handoffs/delivery-evidence-closure.md) |

Review [comparison limits](../../requirements/mobile-delivery-evidence-reconciliation/comparisons.csv) by step 01. Excluded and joint rows are subsets of the review rows. Retain independent outcomes for empty, guarded or unmatched sides.

**Later use** · Find `004-US2-M09-05-P02.5@WEB` in [later reviews](../../requirements/mobile-delivery-evidence-closure/later-reviews.csv) under Through Next. Compare `N-D004-005@WEB`, `N-D004-007@WEB`, `N-RP19.7@WEB`, `N-RP33.5@WEB`. A local result alone cannot close these comparisons.

[OpenSpec items 2.2, 2.3, 2.4, 2.5](../../openspec/changes/define-mobile-onboarding/tasks.md) remain open. Use [gates](../../requirements/mobile-delivery-evidence-readiness/gates.csv) for their timing, proposed reviewers and missing evidence. Keep any unresolved effect with its original authority and identify the next permitted status check.

Next [005](../005-mobile-vault-items/delivery-evidence-closure.md)
