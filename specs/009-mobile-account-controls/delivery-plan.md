# 009 · Manage an account and its sessions

**openPass · Step 6 of 14 · Delivery plan approved by Brett · 2026-12-28 · Design and specification only**

[Combined plan](../../requirements/mobile-delivery-plan.md#delivery-order) · [Approved baseline](delivery-baseline.md) · [Spec Kit plan](plan.md) · [Task order](tasks.md#dependencies-and-execution-order) · [Acceptance](acceptance.md) · [Walkthrough](quickstart.md#fictional-walkthrough)

**First outcome** · Keep a viable sign-in route while separating account sessions from phone permissions.

21 open tasks · 3 story increments · 62 primary scenarios · 45 original previews (33 / 12 / 0 in MVP / Beta / Future order)

## Entry

| Input from | Paired cases | Check before relying on the result |
| --- | --- | --- |
| [004](../004-mobile-onboarding/delivery-plan.md) | [M06-09](../../openspec/changes/define-mobile-onboarding/specs/mobile-onboarding/spec.md#scenario-m06-09-expire-a-verification-during-a-silent-check) → [P28-15](../../openspec/changes/define-mobile-account-controls/specs/mobile-account-controls/spec.md#scenario-p28-15-lock-without-resetting-verification) | Let the timer expire during a silent check. Return to Settings after lock and verify the same expired status. |
| [007](../007-mobile-sharing/delivery-plan.md) | [P20-11](../../openspec/changes/define-mobile-sharing/specs/mobile-sharing/spec.md#scenario-p20-11-distinguish-direct-and-group-access) → [P27-14](../../openspec/changes/define-mobile-account-controls/specs/mobile-account-controls/spec.md#scenario-p27-14-inventory-consequences-before-deletion) | Keep a shared-vault obligation unresolved. Closing a share review must not clear the account’s ownership inventory. |
| [008](../008-mobile-data-portability/delivery-plan.md) | [P36-12](../../openspec/changes/define-mobile-data-portability/specs/mobile-data-portability/spec.md#scenario-p36-12-reject-a-stale-deletion-export) → [P27-24](../../openspec/changes/define-mobile-account-controls/specs/mobile-account-controls/spec.md#scenario-p27-24-decline-an-unavailable-export) | Return an encrypted export for an older snapshot. Reject the receipt and preserve the explicit choice to proceed without it where eligible. |

[Required inputs and failure responses](readiness.md#evidence-from-predecessors) · [Task references for both sides](../../requirements/mobile-delivery-planning/dependencies.csv)

Before implementation, identify the delivery owner and selected scope, record exclusions and obtain product and security review. The checks in [OpenSpec 3.1, 3.2, 3.3](../../openspec/changes/define-mobile-account-controls/tasks.md#3-prepare-a-separate-implementation-handoff) remain open. A design example may use a fictional result. The corresponding integration stays unconfirmed until the owning service supplies current evidence.

## Delivery sequence

Start US1 with [T001](tasks.md#phase-1--setup) then [T002](tasks.md#phase-2--foundational-prerequisites). Pin the relevant subject, policy version, selected resources and validity to each sensitive decision. Recheck them before an effect and resolve lost replies against the original selection.

### US1 · Keep a viable way to sign in

[T003–T010](tasks.md#phase-3--user-story-1--keep-a-viable-way-to-sign-in-p1) · 29 primary cases · [FR-001](acceptance.md#fr-001), [FR-002](acceptance.md#fr-002)

Replace a method only after proving the new route. Reuse the existing verification deadline and display phone registration separately.

**Exit condition SC-001** · A lock or a background check adds zero seconds to device readiness. No unverified method displaces the last approved method.

**Check together** · [P27-25 · Keep the last approved sign in route](../../openspec/changes/define-mobile-account-controls/specs/mobile-account-controls/spec.md#scenario-p27-25-keep-the-last-approved-sign-in-route) · [P28-15 · Lock without resetting verification](../../openspec/changes/define-mobile-account-controls/specs/mobile-account-controls/spec.md#scenario-p28-15-lock-without-resetting-verification)

### US2 · Investigate a private alert and end selected sessions

[T011–T015](tasks.md#phase-4--user-story-2--investigate-a-private-alert-and-end-selected-sessions-p2) · 22 primary cases · [FR-003](acceptance.md#fr-003), [FR-004](acceptance.md#fr-004)

Resolve a private alert and end the frozen set of sessions. Preserve a separate result per selection and keep mandatory delivery independent of optional push.

**Exit condition SC-002** · Three selected sessions have three separate results. No fourth session or device registration ends through that decision.

**Check together** · [P29-10 · Resolve a disconnected sign out](../../openspec/changes/define-mobile-account-controls/specs/mobile-account-controls/spec.md#scenario-p29-10-resolve-a-disconnected-sign-out) · [P30-11 · Follow a stale private alert](../../openspec/changes/define-mobile-account-controls/specs/mobile-account-controls/spec.md#scenario-p30-11-follow-a-stale-private-alert)

### US3 · Decide whether to close the account

[T016–T020](tasks.md#phase-5--user-story-3--decide-whether-to-close-the-account-p3) · 11 primary cases · [FR-001](acceptance.md#fr-001)

Recheck ownership, retention and export scope before closing. Offer an explicit path without an optional export while preserving every required obligation.

**Exit condition SC-003** · Zero accounts close with unresolved ownership or retention obligations. Export alone never closes an account.

**Check together** · [P27-20 · Require an applicable retention schedule](../../openspec/changes/define-mobile-account-controls/specs/mobile-account-controls/spec.md#scenario-p27-20-require-an-applicable-retention-schedule) · [P27-24 · Decline an unavailable export](../../openspec/changes/define-mobile-account-controls/specs/mobile-account-controls/spec.md#scenario-p27-24-decline-an-unavailable-export)

## Work order

Follow the stories in order. The minimum inputs below apply to isolated exercises only. Each pair may overlap after its prerequisite. Both tasks must finish before the next task.

| Story | Minimum inputs | After | Eligible pair | Rejoin at | Route tiers |
| --- | --- | --- | --- | --- | --- |
| US1 | Foundation only | T004 | T005 + T006 | T007 | MVP / Beta |
| US2 | US1 | T011 | T012 + T013 | T014 | MVP / Beta |
| US3 | US1 | T016 | T017 + T018 | T019 | MVP / Beta |

[Task sequence and checks](../../requirements/mobile-delivery-planning/work-order.csv) · [Original tiers and case owners](../../requirements/mobile-delivery-planning/routes.csv) · [Scope rules](../../requirements/mobile-delivery-plan.md#d03)

## Cross-feature returns

Revisit these surfaces when both sides are available. A simulated return leaves integrated acceptance open. The step numbers below identify where to perform that check.

| Route or surface | Recheck at | Required result |
| --- | --- | --- |
| [P02.15 → P28.1](../../openspec/changes/define-mobile-onboarding/coverage.md#p02) | 06 · 009 | Read current registrations without inferring session closure. |
| [P30.1 · Notification Center](../../openspec/changes/define-mobile-account-controls/coverage.md#p30) | 09 · 012 | An inbox read can change unread status only. Recheck report eligibility and correction history in 012. |
| [P30.4 · Security alert](../../openspec/changes/define-mobile-account-controls/coverage.md#p30) | 09 · 012 | Require authenticated review of the current site and revision before opening 012. A notification never authorizes a change. |
| [P30.11 · Lock screen](../../openspec/changes/define-mobile-account-controls/coverage.md#p30) | 09 · 012 | Expose only a generic public notice. After unlock recheck the active scope and retire stale results in 012. |

## Shared changes and checks

The feature touches 26 planned source paths, including 13 shared paths. Take the last accepted revision of each shared file before the receiving task. Counts below refer to paths.

- Receive from earlier features · [004](../004-mobile-onboarding/delivery-plan.md) (4), [008](../008-mobile-data-portability/delivery-plan.md) (4)
- Pass to later features · [010](../010-mobile-access-continuity/delivery-plan.md) (8), [011](../011-mobile-family-and-organization/delivery-plan.md) (2), [012](../012-mobile-security-fixes/delivery-plan.md) (1)

[Last and first tasks by path](../../requirements/mobile-delivery-planning/shared-files.csv) · [Approved source and test files](../../requirements/mobile-delivery/paths.csv)

Reconcile the private inbox from 009 with the incident record in 012. Carry the same private site and revision identity across both views. Reading a notice confers no authority to remediate it.

## Feature close

After all stories, use [T021](tasks.md#phase-6--polish-and-cross-cutting-concerns) for the combined check. Change account during an alert, lose one sign-out receipt and revisit closure. The replacement session must remain intact. Defer proof of changed ownership to 011 and incident resolution to 012.

**If interrupted** · Clear the obsolete action sheet and query only the original operation. Keep closure unavailable while ownership, coverage or a mandatory policy remains unknown.

**Evidence to retain** · Record per-session outcomes, remaining method count, account blockers and generic delivery counts by opaque site. Preserve an unknown fourth session independently. Retain no site, email address or login in public evidence.

## Downstream use

These examples connect the receiving checks to this feature. They do not replace the full acceptance map.

| Receiver | Provide evidence for | Recheck with |
| --- | --- | --- |
| [010](../010-mobile-access-continuity/delivery-plan.md) | [P28-13](../../openspec/changes/define-mobile-account-controls/specs/mobile-account-controls/spec.md#scenario-p28-13-reconcile-uncertain-device-changes) · T009 | [P32-02](../../openspec/changes/define-mobile-access-continuity/specs/mobile-access-continuity/spec.md#scenario-p32-02-report-partial-containment) · T011 |
| [011](../011-mobile-family-and-organization/delivery-plan.md) | [P27-16](../../openspec/changes/define-mobile-account-controls/specs/mobile-account-controls/spec.md#scenario-p27-16-preserve-company-admin-coverage-on-exit) · T017 | [P38-22](../../openspec/changes/define-mobile-family-and-organization/specs/mobile-family-and-organization/spec.md#scenario-p38-22-recheck-a-departing-administrator) · T013 |
| [012](../012-mobile-security-fixes/delivery-plan.md) | [P30-12](../../openspec/changes/define-mobile-account-controls/specs/mobile-account-controls/spec.md#scenario-p30-12-deduplicate-private-incident-alerts) · T014 | [P21-26](../../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#scenario-p21-26-hold-a-previously-eligible-report) · T022 |
| [013](../013-mobile-wallet-handoffs/delivery-plan.md) | [P27-08](../../openspec/changes/define-mobile-account-controls/specs/mobile-account-controls/spec.md#scenario-p27-08-respect-provider-and-wallet-boundaries) · T005 | [X01-12](../../openspec/changes/define-mobile-wallet-handoffs/specs/mobile-wallet-handoffs/spec.md#scenario-x01-12-continue-without-a-connection) · T005 |
