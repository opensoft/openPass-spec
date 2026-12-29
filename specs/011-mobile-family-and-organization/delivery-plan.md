# 011 · Manage membership, succession and recovery

**openPass · Step 8 of 14 · Delivery plan approved by Brett · 2026-12-28 · Design and specification only**

[Combined plan](../../requirements/mobile-delivery-plan.md#delivery-order) · [Approved baseline](delivery-baseline.md) · [Spec Kit plan](plan.md) · [Task order](tasks.md#dependencies-and-execution-order) · [Acceptance](acceptance.md) · [Walkthrough](quickstart.md#fictional-walkthrough)

**First outcome** · Change membership and management rights without changing unrelated vault ownership.

25 open tasks · 4 story increments · 49 primary scenarios · 40 original previews (0 / 5 / 35 in MVP / Beta / Future order)

## Entry

| Input from | Paired cases | Check before relying on the result |
| --- | --- | --- |
| [007](../007-mobile-sharing/delivery-plan.md) | [P20-11](../../openspec/changes/define-mobile-sharing/specs/mobile-sharing/spec.md#scenario-p20-11-distinguish-direct-and-group-access) → [P38-12](../../openspec/changes/define-mobile-family-and-organization/specs/mobile-family-and-organization/spec.md#scenario-p38-12-compare-effective-group-permissions) | Remove the optional Design team path while an eligible direct Editor grant survives. Repeat with mandatory membership and compare the effective result. |
| [009](../009-mobile-account-controls/delivery-plan.md) | [P27-16](../../openspec/changes/define-mobile-account-controls/specs/mobile-account-controls/spec.md#scenario-p27-16-preserve-company-admin-coverage-on-exit) → [P38-22](../../openspec/changes/define-mobile-family-and-organization/specs/mobile-family-and-organization/spec.md#scenario-p38-22-recheck-a-departing-administrator) | Remove a qualifying administrator before a voluntary exit. Recheck coverage at commit and preserve the separate mandatory removal path. |
| [010](../010-mobile-access-continuity/delivery-plan.md) | [P33-08](../../openspec/changes/define-mobile-access-continuity/specs/mobile-access-continuity/spec.md#scenario-p33-08-enroll-only-by-choice) → [P39-13](../../openspec/changes/define-mobile-family-and-organization/specs/mobile-family-and-organization/spec.md#scenario-p39-13-consume-one-approved-recovery) | Redeem one authorized helper result for the named replacement. A second attempt must fail and device enrollment remains a separate choice. |

[Required inputs and failure responses](readiness.md#evidence-from-predecessors) · [Task references for both sides](../../requirements/mobile-delivery-planning/dependencies.csv)

Before implementation, identify the delivery owner and selected scope, record exclusions and obtain product and security review. The checks in [OpenSpec 3.1, 3.2, 3.3](../../openspec/changes/define-mobile-family-and-organization/tasks.md#3-prepare-a-separate-implementation-handoff) remain open. A design example may use a fictional result. The corresponding integration stays unconfirmed until the owning service supplies current evidence.

## Delivery sequence

Start US1 with [T001](tasks.md#phase-1--setup) then [T002](tasks.md#phase-2--foundational-prerequisites). Bind each decision to the exact issuer, tenant, group, subject, scope revision and service deadline. Reject stale actors and reconcile decisions without duplicating membership, helper or beneficiary rights.

### US1 · Understand what membership grants

[T003–T009](tasks.md#phase-3--user-story-1--understand-what-membership-grants-p1) · 15 primary cases · [FR-001](acceptance.md#fr-001)

Start with household invitations. Keep domain proof, join requests, groups and company administration in their Future scope. Compare surviving access with 007.

**Exit condition SC-001** · No membership action creates implicit Personal access. Every surviving independent grant appears in the preview.

**Check together** · [P38-07 · Resolve the original invitation once](../../openspec/changes/define-mobile-family-and-organization/specs/mobile-family-and-organization/spec.md#scenario-p38-07-resolve-the-original-invitation-once) · [P38-12 · Compare effective group permissions](../../openspec/changes/define-mobile-family-and-organization/specs/mobile-family-and-organization/spec.md#scenario-p38-12-compare-effective-group-permissions)

### US2 · Hand over management without losing coverage

[T010–T014](tasks.md#phase-4--user-story-2--hand-over-management-without-losing-coverage-p2) · 7 primary cases · [FR-001](acceptance.md#fr-001)

Hold the current owner until fresh successor acceptance. Confirm the resulting household Member or company Admin role and recheck remaining administrator coverage.

**Exit condition SC-002** · The scope has one owner before and after transfer. New invitations default to seven days and transfers to 24 hours, subject to shorter limits.

**Check together** · [P38-16 · Verify the intended successor independently](../../openspec/changes/define-mobile-family-and-organization/specs/mobile-family-and-organization/spec.md#scenario-p38-16-verify-the-intended-successor-independently) · [P38-22 · Recheck a departing administrator](../../openspec/changes/define-mobile-family-and-organization/specs/mobile-family-and-organization/spec.md#scenario-p38-22-recheck-a-departing-administrator)

### US3 · Add independent recovery approval

[T015–T019](tasks.md#phase-5--user-story-3--add-independent-recovery-approval-p3) · 13 primary cases · [FR-002](acceptance.md#fr-002)

Bind a helper result to the named replacement. Check distinct approvers, deadline and one-time use before returning to owner recovery.

**Exit condition SC-003** · A household plan needs one designated helper and a company plan two distinct approvers unless stricter policy applies. An assisted recovery request expires within 24 hours.

**Check together** · [P39-11 · Refuse a plan without enough approvers](../../openspec/changes/define-mobile-family-and-organization/specs/mobile-family-and-organization/spec.md#scenario-p39-11-refuse-a-plan-without-enough-approvers) · [P39-13 · Consume one approved recovery](../../openspec/changes/define-mobile-family-and-organization/specs/mobile-family-and-organization/spec.md#scenario-p39-13-consume-one-approved-recovery)

### US4 · Release temporary viewing only when due

[T020–T024](tasks.md#phase-6--user-story-4--release-temporary-viewing-only-when-due-p3) · 14 primary cases · [FR-003](acceptance.md#fr-003)

Separate emergency viewing from assisted recovery. Start a bounded viewing period only when due and stop on cancellation or expiry.

**Exit condition SC-004** · Views are limited to the designated vaults for at most 24 hours after scheduled release. No viewing period starts from invitation acceptance.

**Check together** · [P40-12 · Set both service deadlines](../../openspec/changes/define-mobile-family-and-organization/specs/mobile-family-and-organization/spec.md#scenario-p40-12-set-both-service-deadlines) · [P40-13 · Resolve notice failure or cancellation](../../openspec/changes/define-mobile-family-and-organization/specs/mobile-family-and-organization/spec.md#scenario-p40-13-resolve-notice-failure-or-cancellation)

## Work order

Follow the stories in order. The minimum inputs below apply to isolated exercises only. Each pair may overlap after its prerequisite. Both tasks must finish before the next task.

| Story | Minimum inputs | After | Eligible pair | Rejoin at | Route tiers |
| --- | --- | --- | --- | --- | --- |
| US1 | Foundation only | T004 | T005 + T006 | T007 | Beta / Future |
| US2 | US1 | T010 | T011 + T012 | T013 | Beta / Future |
| US3 | US1 | T015 | T016 + T017 | T018 | Future |
| US4 | Foundation only | T020 | T021 + T022 | T023 | Future |

[Task sequence and checks](../../requirements/mobile-delivery-planning/work-order.csv) · [Original tiers and case owners](../../requirements/mobile-delivery-planning/routes.csv) · [Scope rules](../../requirements/mobile-delivery-plan.md#d03)

## Shared changes and checks

The feature touches 31 planned source paths, including 10 shared paths. Take the last accepted revision of each shared file before the receiving task. Counts below refer to paths.

- Receive from earlier features · [009](../009-mobile-account-controls/delivery-plan.md) (2), [010](../010-mobile-access-continuity/delivery-plan.md) (6), [007](../007-mobile-sharing/delivery-plan.md) (2)
- Pass to later features · [012](../012-mobile-security-fixes/delivery-plan.md) (3)

[Last and first tasks by path](../../requirements/mobile-delivery-planning/shared-files.csv) · [Approved source and test files](../../requirements/mobile-delivery/paths.csv)

Recheck the shared page against the separate S08 inbox changes before 007 T017, after 007 T021 and before 011 T009. A read, dismissal or delayed incident result cannot bypass a grant change or rotation hold.

Reconcile the recovery view from 010 with the helper decision in 011. Keep proof for the replacement, the owner’s remaining checks and new device enrollment distinct.

## Feature close

After all stories, use [T025](tasks.md#phase-7--polish-and-cross-cutting-concerns) for the combined check. Expire a transfer while an admin changes the roster. Then compare a fresh handoff with a pending recovery and a future viewing request. Only the confirmed management change may alter roles.

**If interrupted** · Re-read both parties’ receipts and the active roster. Keep the existing owner until confirmation and prevent a stale acceptance or helper response from reopening access.

**Evidence to retain** · Record the same scope and one owner before and after transfer, distinct helper count, dispatch status by stage and absolute release and end times. Keep unconfirmed closure notices visible without extending access or claiming recall.

## Separate decisions

Keep an X01 result for each verified client and provider version. Keep X02 admission, dispatch and reconciliation outcomes by operation. A missing result blocks only the affected path. Neither result authorizes a pilot or release.
