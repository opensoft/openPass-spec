# 012 · Review and fix security findings

**openPass · Step 09 of 14 · Evidence closure approved by Brett · 2026-12-29 · Design and specification only**

[Approved CL01–CL06](../../requirements/mobile-delivery-evidence-closure.md#approved-decisions) · [Reconciliation](delivery-evidence-reconciliation.md) · [Handoff](delivery-evidence-handoff.md) · [Case limits](../../requirements/mobile-delivery-evidence-closure/cases.csv) · [Checkpoints](../../requirements/mobile-delivery-evidence-closure/checkpoints.csv)

**Evidence open** · Collection and execution are on hold. These criteria describe future decisions. No result or reviewer has been recorded.

## Separate an alert safeguard from resolution of a finding

| Scope | Packet limits | Cases in scope | Plans | Safeguards | Conditional X01 | Local tasks |
| --- | --- | --- | --- | --- | --- | --- |
| First | Guard only | 7 | 14 | 14 | 0 | 8 |
| Through Next | Selected behavior | 41 | 112 | 16 | 0 | 16 |

**First** · [P21-23 · Retire superseded advice](../../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#scenario-p21-23-retire-superseded-advice) · Guard only · Example `012-US4-P21-23-P30.4@WEB`

Both clients are limited to private alert safeguards. Require authentication and the current source before exposing protected details. Dismissal gives no credit for incident resolution.

**Through Next** · [P22-26 · Resume only the original pending change](../../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#scenario-p22-26-resume-only-the-original-pending-change) · All routes on one or more clients · Example `012-US2-P22-26-P22.3@WEB`

Only the browser adds the selected response flow. Match the original deadline, site acceptance, device, origin, item revision and authority before a separate vault decision. A status conflict blocks a write. Keep Vault at the safeguard boundary.

**Reopen when the basis changes** · If a finding is corrected, retire obsolete advice without credit for a completed action. Preserve confirmed work. A changed login or uncertain site response reopens the affected result without a second submission.

**Limit** · Do not promote the separate Autofill caller, partial scans, bulk changes or session claims. A generic alert never establishes a website or vault change.

## Evidence needed at close

Use the [planned T024 check](tasks.md) only for selected work. Exercise private notifications, focus return, assistive descriptions and interrupted reviews across a withdrawn grant. Exclude replacement values, recovery material and protected prompts from public messages, history and assistant context. Keep omitted actions outside the claim.

**012/T024 remains unchecked** · Compare the original limits with the returning inputs. Keep both revisions visible. Review the [planned check](../../requirements/mobile-delivery-evidence/checks.csv) at line 199 and the [scope-specific order](../../requirements/mobile-delivery-dependencies/order.csv) before attribution.

| Packet | Plans | Permitted scope | Vault build references needed | Additional path splits¹ |
| --- | --- | --- | --- | --- |
| `F-012-WEB` | 7 | Guard only | — | — |
| `F-012-VAULT` | 7 | Guard only | 7 | — |
| `N-012-WEB` | 105 | Selected behavior | — | — |
| `N-012-VAULT` | 7 | Guard only | 7 | — |

¹ Line numbers refer to [readiness paths](../../requirements/mobile-delivery-evidence-readiness/paths.csv). Keep all [packet exclusions](../../requirements/mobile-delivery-evidence-reconciliation/packets.csv). A dash in the split column means no additional split. The original exclusions still apply.

## What remains open

| Scope | Review rows here | Excluded rows | Joint rows | Earlier plan IDs used here | Local IDs needed later | Review later at |
| --- | --- | --- | --- | --- | --- | --- |
| First | 16 | 8 | 0 | 20 | 0 | — |
| Through Next | 16 | 0 | 2 | 29 | 0 | — |

Review [comparison limits](../../requirements/mobile-delivery-evidence-reconciliation/comparisons.csv) by step 09. Excluded and joint rows are subsets of the review rows. Retain independent outcomes for empty, guarded or unmatched sides.

No selected local plan ID is cited at a later feature step. Preserve all exclusions, outgoing constraints and any dependency on earlier work.

**[Through Next closing decision](../../requirements/mobile-delivery-evidence-readiness/rechecks.csv)** · `N-repeat-F012-T024` · Retain First exclusions unless a named Next action covers the effect. Compare the First receipt with a fresh observation.

[OpenSpec items 3.1, 3.2, 3.3](../../openspec/changes/define-mobile-security-fixes/tasks.md) remain open. Use [gates](../../requirements/mobile-delivery-evidence-readiness/gates.csv) for their timing, proposed reviewers and missing evidence. Keep any unresolved effect with its original authority and identify the next permitted status check.

Previous [011](../011-mobile-family-and-organization/delivery-evidence-closure.md) · Next openWallet 026
