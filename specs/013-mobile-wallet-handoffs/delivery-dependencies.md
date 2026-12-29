# 013 · Connect passkey and agent sign-ins

**openPass · Step 14 of 14 · Dependency decisions approved by Brett · 2026-12-28 · Design and specification only**

[Review guide](../../requirements/mobile-delivery-dependencies.md) · [Approved scope](delivery-scope.md) · [Full order](delivery-plan.md) · [Tasks](tasks.md) · [Checks](contracts/interactions.md)

| Review | Tasks in scope | Behavior rows | Limit rows | Decisions | File changes to compare |
| --- | --- | --- | --- | --- | --- |
| First | 8 | 0 | 15 | 2 | 1 |
| Through Next | 13 | 31 | 15 | 2 | 1 |

## First

Only unavailable, stale and standalone exit states. Preserve password access without dispatching an agent request.

| Decision and task | Missing input | Compare after | Approved check | Keep on hold |
| --- | --- | --- | --- | --- |
| Guard · T008 | 012/T018, T007 | 012/T023, T005, T006 | Return from failed lookup to the same login or safe exit. Invalidate the reference on lock, revision change or timeout without writing a binding. | No inference of absence, registration, credential use or site authentication. |
| Guard · T022 | T021 | 012/T024, T008 | Return focus to the initiating surface on cancellation and retire stale responses. Keep eligible standalone access available. | Hold all X01 success and every X02 path. No agent operation, fallback dispatch or implied sign-out. |

| Shared file | Full order | Approved comparison | Required repeat |
| --- | --- | --- | --- |
| `vault.mjs` | 012/T018 → 013/T008 | 010/T010 → 013/T008 | Switch the selected vault or login mid-return and reject the old result without writing. |

## Through Next

T007 returns for the conditional X01 design. Compare 012/T013 and 012/T023 separately. Verify each Vault return and browser origin independently of Autofill. Require evidence for each client and the wallet provider. Hold all X02 operations.

| Decision and task | Missing input | Compare after | Approved check | Keep on hold |
| --- | --- | --- | --- | --- |
| Hold · T008 | 012/T018 | 012/T023, T007 | Model a verified X01 caller against one login and separate lookup, registration and binding choices. Expire the result within 60 seconds and reject a changed caller or head. | Hold positive use until the matching wallet connection, supported versions, provider fixtures and distinct approvals are evidenced. No factor-repair return, replacement or removal. |
| Narrow · T022 | T021 | 012/T024, T012 | Compare T012 website and app cancellation separately. Reject late wallet responses and preserve standalone exit on either client. | Do not close X01 without both sides. X02 remains wholly deferred, including any broker dispatch, repeated debit or provider sign-out claim. |

| Shared file | Full order | Approved comparison | Required repeat |
| --- | --- | --- | --- |
| `vault.mjs` | 012/T018 → 013/T008 | 012/T013 → 013/T008 | Switch the selected vault or login mid-return and reject the old result without writing. |

## Incoming dependencies

Each client name identifies a complete set of selected example rows for comparison. Require separate entry and joint results even when the case IDs agree.

| From | Producer → entry → joint case | First | Through Next | Boundary |
| --- | --- | --- | --- | --- |
| [004](../004-mobile-onboarding/delivery-dependencies.md) | M10-11 → X01-07 → X01-07 | Hold joint action | Web, Vault | In Next discard the lookup if Personal locked or the selected revision changed while away. |
| [005](../005-mobile-vault-items/delivery-dependencies.md) | P06-05 → X01-07 → X01-14 | Hold joint action | Split client evidence | In Next reject a changed caller without using a password. Verify web and Android callers independently. |
| [009](../009-mobile-account-controls/delivery-dependencies.md) | P27-08 → X01-12 → X01-12 | Safeguard only | Safeguard only | Check standalone exit only. Account-method approval supplies no link or sign-in authority. |
| openWallet 026 | W01-12 → X01-13 → X01-13 | Safeguard only | Safeguard only | Keep the unsupported-version response. Withhold positive X01 until compatible provider and lookup fixtures are independently established. |
| openWallet 027 | W04-14 → X01-06 → X02-07 | Hold joint action | Hold joint action | No agent operation is selected. A personal wallet link cannot establish workload identity or a grant. |
| openWallet 028 | W10-05 → X01-13 → X02-12 | Hold joint action | Hold joint action | No agent operation is selected. Keep policy, ancestor and hold checks independent of personal lookup. |
| openWallet 029 | W12-15 → X01-07 → X02-13 | Hold joint action | Hold joint action | No agent operation is selected. A human choice cannot grant admission or clear an outstanding provider result. |

## Return checks

The source feature owns the row. Repeat at the last named feature. On loss of authority discard the late result and preserve the last confirmed state.

| Route | Recheck at | First | Through Next | Required result |
| --- | --- | --- | --- | --- |
| W01.13 → X01.1 | 013 | Safeguard only | Isolate selected rows | Account confirmation cannot link a credential or sign in. |
| W12.9 → X02.3 | 013 | Hold joint action | Hold joint action | A private selection gives no broker authority. |
| X01.5 → P04.1 | 013 | Safeguard only | Isolate selected rows | Recheck the original scope and permission on return. Discard a stale or mismatched result. |
| X01.18 → P03.1 | 013 | Safeguard only | Safeguard only | Recheck the original scope and permission on return. Discard a stale or mismatched result. |

## Decision status

Brett approved the dependency comparisons and holds above on 2026-12-28 as part of [DR01–DR06](../../requirements/mobile-delivery-dependencies.md#approved-decisions) for design and specification only. The approved task list remains unchanged. Keep the full task open, including omitted partners, and require a separate decision for any wider action. Evidence and execution remain deferred.

[Order and inherited decisions](../../requirements/mobile-delivery-dependencies/order.csv) · [Direct decisions](../../requirements/mobile-delivery-dependencies/decisions.csv) · [Joint checks](../../requirements/mobile-delivery-dependencies/connections.csv) · [Returns](../../requirements/mobile-delivery-dependencies/returns.csv) · [Files](../../requirements/mobile-delivery-dependencies/files.csv)

Previous openWallet 029
