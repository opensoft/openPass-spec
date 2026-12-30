# P21–P26 implementation handoff review

This is a specification review for task 3.1. It confirms that the adopted
requirements state the controls a later implementation must preserve. It is not
evidence that a mobile client implements or passes those controls.

The [adoption record](../../../requirements/mobile-spec-adoption.md#p21-p26)
covers all 99 P21–P26 scenarios without exclusions. The [original route
inventory](../../../requirements/mobile-design-catalog.md#workflow-index)
assigns all 44 P21–P26 routes to Beta (zero MVP and zero Future). The
[design trade-offs](design.md#risks--trade-offs) require unresolved or
unverified work to remain visible and shared destinations to retain their
route-specific checks. No green status follows from a screen visit, an alert
dismissal, an owner report labelled as such, or a partial result.

| Path | Accessible names and outcomes | Safe cancellation | Interrupted or uncertain response | Loss of authorization |
| --- | --- | --- | --- | --- |
| [P21 Security overview](specs/mobile-security-fixes/spec.md#requirement-p21-security-overview) | P21-12 names scope, counts, rows and actions; P21-17 and P21-18 announce non-secret progress. | P21-15 cancels selected service-session revocation without ending sessions; P21-24 keeps notice dismissal separate from mitigation. | P21-10 reconciles a pending change; P21-22 applies a material update once; P21-27 reopens only affected work. | P21-11 removes inaccessible rows, counts and late results; P21-25 protects incident history; P21-26 holds an ineligible source. |
| [P22 Compromised passwords and optional navigation](specs/mobile-security-fixes/spec.md#requirement-p22-compromised-passwords) | P22-12 names steps, controls and recovery choices and restores focus; P22-24 announces handoffs without secrets. | P22-07 permits declining fill; P22-09 requires a separate vault approval; P22-22 permits pause or exit. | P22-02 handles site rejection; P22-03 reconciles a missing vault reply; P22-08 holds an unknown website result. P22-10 and P22-26 bind a bounded draft and receipt to the original login and operation. | P22-12 and P22-24 dismiss protected views and late assistant replies; P22-25 warns before an unresumable change. |
| [P23 Reused passwords](specs/mobile-security-fixes/spec.md#requirement-p23-reused-passwords) | P23-12 gives badges, progress and actions text equivalents and restores focus. | P23-05 leaves every saved login and progress unchanged after a cancelled or rejected change. | P23-06 retains a single-login pending result; P23-07 reconciles the original operation and rejects duplicate credit. | P23-10 recomputes only authorized, unlocked members and rejects late results. The per-login change also inherits P22 controls. |
| [P24 Weak passwords](specs/mobile-security-fixes/spec.md#requirement-p24-weak-passwords) | P24-04 labels weakness without disclosing the password; P24-10 labels controls and outcomes and restores focus. | P24-10 cancels a fill approval without a submission or save. | P24-07 resumes only the original pending update; P24-08 reruns a failed reassessment without rewriting; P24-11 retires an expired replacement. | P24-10 conceals findings and invalidates approvals on lock or permission loss. Website submission and vault update inherit P22 controls. |
| [P25 Missing two-factor protection](specs/mobile-security-fixes/spec.md#requirement-p25-missing-two-factor-protection) | P25-04 labels unknown versus confirmed gaps; P25-11 announces non-secret outcomes without reading countdown ticks. | P25-02 and P25-10 keep recovery separate from factor setup; P25-11 clears provisional secrets on cancellation. | P25-08 reconciles a pending setup; P25-11 retains only permitted non-secret pending status. | P25-11 clears stale approvals and late callbacks on lock, sign-out or permission loss. External protection stays labelled as owner-reported under P25-09. |
| [P26 Service recovery readiness](specs/mobile-security-fixes/spec.md#requirement-p26-recovery-readiness) | P26-12 names progress and outcomes without exposing codes. | P26-05 discards an unsubmitted draft; P26-09 gives no credit for an unconfirmed or cancelled outside report. | P26-08 reconciles a lost save against the original operation and current revision; P26-10 prevents repeated use credit. | P26-07 checks identity, write access, vault, login and revision; P26-12 clears exposed values and late callbacks after access loss. Service codes remain distinct from the Personal Emergency Kit. |

## Authority and release boundary

- A selected login and the current unlocked vault scope control the P21–P24
  review. The website accepts a password change; the owner separately approves
  the saved vault revision. Optional navigation receives no authentication
  secrets. A change to one reused login grants no authority over another.
- P25 distinguishes an openPass factor, an external method confirmed by the
  owner, and service recovery codes. P26 stores service codes on the selected
  login or labels an outside backup as owner-reported. Neither grants vault
  Emergency Kit recovery authority.
- The [S08 breach source and delivery policy](coverage.md#breach-response-supplement)
  is a separate dependency. Its 13 cases are outside the 99 P21–P26 mobile
  cases. No live catalog, notification channel or incident completion is
  established by this review.
- All original P21–P26 routes remain Beta. The deferred Beta review refines
  those cases; it does not promote any route to MVP or authorize implementation.

## Remaining handoff gates

The existing [feature plan](../../../specs/012-mobile-security-fixes/plan.md#review-sequence)
names 005, 006, 009 and 010 as direct predecessors. The
[acceptance map](../../../specs/012-mobile-security-fixes/acceptance.md) already
assigns a planned observation to each of the 99 scenarios. Those are planned
checks, not observed results. Before task 3.2 can close, recheck which
predecessor behavior is actually available on each selected client, name a
delivery owner, and record the selected evidence set and any exclusions.
The S08 source and delivery dependency must be reviewed separately.

Task 3.3 still needs product and security review before implementation. Later
qualification must record client, version, scenario and observed result,
including denied, interrupted and unknown outcomes. Keyboard, enlarged-text
and screen-reader checks remain product evidence, not a result of this
document review.
