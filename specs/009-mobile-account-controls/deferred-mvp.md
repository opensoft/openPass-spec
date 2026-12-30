# 009 · What closing an account means

**openPass · Design approved by Brett · Delivery deferred · 2026-12-29**

[Joint review](../../requirements/mobile-deferred-mvp.md) · [OpenSpec design](../../openspec/changes/define-mobile-account-controls/design.md#deferred-mvp-review) · [Spec Kit requirements](spec.md#success-criteria) · [Plan](plan.md#review-sequence) · [Acceptance](acceptance.md) · [Task coverage](tasks.md#acceptance-coverage)

**Decision D1 · Keep the final decision unavailable until the account service can explain what survives closure and confirm the outcome.** Six existing safeguards on P27.11 still let a person review the consequences and leave safely. These three rows concern the irreversible decision and its result.

## Screen decisions

**P27.11 · Final review.** From Account → Profile → Delete account, show the signed-in identity and three lists. Use “Access you’ll lose”, “Records kept after closure” and “Managed elsewhere”. For each retained category show the responsible service, purpose, time or release condition, and policy revision. Use only information the service supplies. If a condition is missing, say “We can’t confirm what will be kept. Your account is still open.” Offer **Review again** and **Keep my account**. Keep the final action unavailable and put the reason next to it.

**If a later scope permits closure**, check the exact account, ownership inventory, last required administrator and accepted transfers again. Pending, declined or unconfirmed transfers do not count. An eligible encrypted export is optional. An Emergency Kit cannot reverse closure. Require a separate, initially unchecked acknowledgement of loss and retention, fresh identity verification for this review, and then **Delete this account**. Focus **Keep my account** when the final sheet opens. Cancel before sending discards proof. It leaves previously completed transfers in effect.

**After sending**, replace the decision with a status view for that one request. “We’re checking whether your account closed” offers **Check status** only for that operation. Leaving the view never cancels an accepted action. A signed-out receipt can give the approved category label and release condition without account data. Keep contents, identifiers and private records off notifications and the signed-out screen. Announce each status change once. On return to a still-open account, restore focus to the checklist.

## Acceptance by combination

Each row describes an approved design check using fictional inputs. No product results are recorded. The ID links to the adopted scenario. The two source line numbers refer to [selection](../../requirements/mobile-delivery-scope/selection.csv) and [handoff](../../requirements/mobile-delivery-handoff/scope.csv), counting the header as line 1. All rows remain deferred on every client.

| Combination and source lines | Given or when | Expected result | Refusal or interruption |
| --- | --- | --- | --- |
| [009-US3-P27-17-P27.11](../../openspec/changes/define-mobile-account-controls/specs/mobile-account-controls/spec.md#scenario-p27-17-require-a-distinct-final-decision) · 764 / 764 | Alex acknowledges review A and verifies identity. The service rechecks A before the final tap. | Only a distinct final tap under the same policy, owner coverage and live session may submit once. Back or Keep my account discards the decision. | Change the retention revision to B, lock, lose administrator coverage or fail proof. Clear acknowledgement and proof, return to the changed item and send nothing. |
| [009-US3-P27-18-P27.11](../../openspec/changes/define-mobile-account-controls/specs/mobile-account-controls/spec.md#scenario-p27-18-reconcile-the-original-decision) · 765 / 765 | The connection drops after the service receives the final decision. Alex reopens the app. | Recover the original scoped status. Block duplicate taps, retries and a second closure while it is unknown. Only definitive noncompletion permits a new review and new proof. | A different account, unmatched reply or stale status cannot settle this decision. Redact the old view and resume only in the authorized context. |
| [009-US3-P27-22-P27.11](../../openspec/changes/define-mobile-account-controls/specs/mobile-account-controls/spec.md#scenario-p27-22-distinguish-account-closure-from-purge) · 770 / 770 | The service confirms closure and retains a billing record until an open dispute ends under the displayed rule. | End account access. Say “Account closed” and “Billing records remain until the dispute ends.” Keep shared records, work identities and wallet passkeys independent. | Closure alone never establishes erasure. If disposal is unconfirmed, continue to report that limit. A later disposal result applies only to its named category. |

## Spec Kit trace

| Screen and original design | Contract | Primary story and criterion | Rule | View | Flow | Close |
| --- | --- | --- | --- | --- | --- | --- |
| [P27.11 · Final review](../../requirements/mobile-previews/34-final.png) | [FR-001](../../specs/009-mobile-account-controls/contracts/interactions.md#fr-001) | US3 · SC-003 | T019 | T018 | T020 | T021 |

Use [Deletion review](data-model.md#deletion-review) for the account, ownership snapshot, coverage gaps, retention version, acknowledgement and proof. T019 decides whether submission is allowed. T020 checks the result of that same operation. A known, disclosed retention rule can survive closure. An unresolved rule blocks the decision under SC-003. The optional transfer and export returns must both refresh the checklist.

## Review boundary

**Before widening scope** the account service must identify the applicable retention schedule, disposal authority and status channel that survives sign-out. The ownership service must confirm current coverage. No period, right to cancel after submission, or automatic disposal is assumed. Keep P27.10 and the company-specific transfer path at their existing tiers.

These refinements supplement the approved criteria. The original screen tier, selected clients, story assignments, task checkboxes and evidence status stay as recorded. A change to First or Next requires a separate decision.
