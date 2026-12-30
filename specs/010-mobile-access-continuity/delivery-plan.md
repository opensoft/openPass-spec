# 010 · Recover access and limit device exposure

**openPass · Step 7 of 14 · Delivery plan approved by Brett · 2026-12-28 · Design and specification only**

[Combined plan](../../requirements/mobile-delivery-plan.md#delivery-order) · [Approved baseline](delivery-baseline.md) · [Spec Kit plan](plan.md) · [Task order](tasks.md#dependencies-and-execution-order) · [Acceptance](acceptance.md) · [Walkthrough](quickstart.md#fictional-walkthrough)

**First outcome** · Recover the same Personal vault and distinguish regained access from control of a missing phone.

22 open tasks · 3 story increments · 64 primary scenarios · 54 original previews (34 / 11 / 9 in MVP / Beta / Future order)

## Entry

| Input from | Paired cases | Check before relying on the result |
| --- | --- | --- |
| [004](../004-mobile-onboarding/delivery-plan.md) | [M07-07](../../openspec/changes/define-mobile-onboarding/specs/mobile-onboarding/spec.md#scenario-m07-07-lose-the-activation-reply) → [P31-03](../../openspec/changes/define-mobile-access-continuity/specs/mobile-access-continuity/spec.md#scenario-p31-03-resolve-uncertainty) | Drop the activation reply and enter recovery. Resolve which kit is current before another activation or use. |
| [005](../005-mobile-vault-items/delivery-plan.md) | [P07-03](../../openspec/changes/define-mobile-vault-items/specs/mobile-vault-items/spec.md#scenario-p07-03-interrupt-a-file-change) → [P34-05](../../openspec/changes/define-mobile-access-continuity/specs/mobile-access-continuity/spec.md#scenario-p34-05-review-the-phone-and-eligible-scope) | Remove attachment eligibility after offline selection. Re-evaluate scope before preparing the copy. |
| [008](../008-mobile-data-portability/delivery-plan.md) | [P36-14](../../openspec/changes/define-mobile-data-portability/specs/mobile-data-portability/spec.md#scenario-p36-14-reject-the-wrong-kind-of-archive) → [P31-14](../../openspec/changes/define-mobile-access-continuity/specs/mobile-access-continuity/spec.md#scenario-p31-14-identify-the-correct-recovery-material) | Present a backup at kit recovery. Offer the separate restore path without accepting it as owner proof. |
| [009](../009-mobile-account-controls/delivery-plan.md) | [P28-13](../../openspec/changes/define-mobile-account-controls/specs/mobile-account-controls/spec.md#scenario-p28-13-reconcile-uncertain-device-changes) → [P32-02](../../openspec/changes/define-mobile-access-continuity/specs/mobile-access-continuity/spec.md#scenario-p32-02-report-partial-containment) | End a session while registration withdrawal is unconfirmed. Display two distinct outcomes and keep the latter outstanding. |

[Required inputs and failure responses](readiness.md#evidence-from-predecessors) · [Task references for both sides](../../requirements/mobile-delivery-planning/dependencies.csv)

Before implementation, identify the delivery owner and selected scope, record exclusions and obtain product and security review. The checks in [OpenSpec 3.1, 3.2, 3.3](../../openspec/changes/define-mobile-access-continuity/tasks.md#3-prepare-a-separate-implementation-handoff) remain open. A design example may use a fictional result. The corresponding integration stays unconfirmed until the owning service supplies current evidence.

## Delivery sequence

Start US1 with [T001](tasks.md#phase-1--setup) then [T002](tasks.md#phase-2--foundational-prerequisites). Resolve original vault and attempt identity before accepting proof or pending work. Apply a received exclusion ahead of rendering or upload. Refuse uncertain time or stale authority without extending permissions.

### US1 · Recover the original vault

[T003–T010](tasks.md#phase-3--user-story-1--recover-the-original-vault-p1) · 24 primary cases · [FR-001](acceptance.md#fr-001), [FR-003](acceptance.md#fr-003)

Recognize the active kit, reconcile an interrupted change and require a separate choice for replacement enrollment.

**Exit condition SC-001** · Exactly one kit is authoritative after reconciliation. No replacement phone is enrolled merely by recovering Personal.

**Check together** · [P31-03 · Resolve uncertainty](../../openspec/changes/define-mobile-access-continuity/specs/mobile-access-continuity/spec.md#scenario-p31-03-resolve-uncertainty) · [P33-10 · Distinguish a lost factor from a lost kit](../../openspec/changes/define-mobile-access-continuity/specs/mobile-access-continuity/spec.md#scenario-p33-10-distinguish-a-lost-factor-from-a-lost-kit)

### US2 · Contain the missing phone

[T011–T014](tasks.md#phase-4--user-story-2--contain-the-missing-phone-p2) · 10 primary cases · [FR-002](acceptance.md#fr-002)

Select one missing registration, compare local access withdrawal with remote session outcomes and keep residual exposure visible.

**Exit condition SC-002** · Every confirmed action is distinguishable from outstanding exposure. No unconfirmed wipe is reported.

**Check together** · [P32-02 · Report partial containment](../../openspec/changes/define-mobile-access-continuity/specs/mobile-access-continuity/spec.md#scenario-p32-02-report-partial-containment) · [P32-10 · Show a disconnected phone separately](../../openspec/changes/define-mobile-access-continuity/specs/mobile-access-continuity/spec.md#scenario-p32-10-show-a-disconnected-phone-separately)

### US3 · Carry only what is allowed

[T015–T021](tasks.md#phase-5--user-story-3--carry-only-what-is-allowed-p3) · 30 primary cases · [FR-004](acceptance.md#fr-004), [FR-005](acceptance.md#fr-005)

Enforce the shorter offline deadline and travel policy before rendering or sending. Resolve each queued change only after fresh eligibility checks.

**Exit condition SC-003** · Offline access lasts at most 24 hours from the last authorized refresh or less under policy. A travel exclusion permits zero queued writes from the excluded copy.

**Check together** · [P34-15 · Resume with unreliable time](../../openspec/changes/define-mobile-access-continuity/specs/mobile-access-continuity/spec.md#scenario-p34-15-resume-with-unreliable-time) · [P35-15 · Receive a travel exclusion on reconnect](../../openspec/changes/define-mobile-access-continuity/specs/mobile-access-continuity/spec.md#scenario-p35-15-receive-a-travel-exclusion-on-reconnect)

## Work order

Follow the stories in order. The minimum inputs below apply to isolated exercises only. Each pair may overlap after its prerequisite. Both tasks must finish before the next task.

| Story | Minimum inputs | After | Eligible pair | Rejoin at | Route tiers |
| --- | --- | --- | --- | --- | --- |
| US1 | Foundation only | T005 | T006 + T007 | T008 | MVP |
| US2 | Foundation only | T010 | T011 + T012 | T013 | MVP / Beta |
| US3 | US2 | T015 | T016 + T017 | T018 | Beta / Future |

[Task sequence and checks](../../requirements/mobile-delivery-planning/work-order.csv) · [Original tiers and case owners](../../requirements/mobile-delivery-planning/routes.csv) · [Scope rules](../../requirements/mobile-delivery-plan.md#d03)

## Cross-feature returns

Revisit these surfaces when both sides are available. A simulated return leaves integrated acceptance open. The step numbers below identify where to perform that check.

| Route or surface | Recheck at | Required result |
| --- | --- | --- |
| [P01.12 → P31.1](../../openspec/changes/define-mobile-onboarding/coverage.md#p01) | 07 · 010 | Keep kit setup unconfirmed until the owner returns its receipt. |
| [P02.13 → P31.1](../../openspec/changes/define-mobile-onboarding/coverage.md#p02) | 07 · 010 | Keep kit setup unconfirmed until the owner returns its receipt. |
| [P02.14 → P31.9](../../openspec/changes/define-mobile-onboarding/coverage.md#p02) | 07 · 010 | Recovery still requires the owner proofs for the original vault. |
| [P02.16 → P34.1](../../openspec/changes/define-mobile-onboarding/coverage.md#p02) | 07 · 010 | No local access before separate offline enrollment. |

## Shared changes and checks

The feature touches 30 planned source paths, including 16 shared paths. Take the last accepted revision of each shared file before the receiving task. Counts below refer to paths.

- Receive from earlier features · [004](../004-mobile-onboarding/delivery-plan.md) (3), [009](../009-mobile-account-controls/delivery-plan.md) (8), [008](../008-mobile-data-portability/delivery-plan.md) (3)
- Pass to later features · [013](../013-mobile-wallet-handoffs/delivery-plan.md) (2), [011](../011-mobile-family-and-organization/delivery-plan.md) (6), [012](../012-mobile-security-fixes/delivery-plan.md) (1)

[Last and first tasks by path](../../requirements/mobile-delivery-planning/shared-files.csv) · [Approved source and test files](../../requirements/mobile-delivery/paths.csv)

Reconcile the recovery view from 010 with the helper decision in 011. Keep proof for the replacement, the owner’s remaining checks and new device enrollment distinct.

**Android build evidence** · [T022](tasks.md#phase-6--polish-and-cross-cutting-concerns) `clients/android-vault`. Match the build to the resulting revision. Keep device evidence separate.

## Feature close

After all stories, use [T022](tasks.md#phase-6--polish-and-cross-cutting-concerns) for the combined check. Recover on a replacement phone while the old phone is unreachable. Reconnect the old phone under a travel exclusion. Observe containment, queued work and local cleanup separately. Keep Employee online.

**If interrupted** · Lock on unreliable time. Keep only eligible encrypted pending work, obtain current policy online and never report an unconfirmed wipe.

**Evidence to retain** · Record active kit identity by fictional alias, enrollment result, last authorized refresh, pending edit counts and distinct removal receipts. Keep kit values, owner proofs, device secrets and cache contents private.

## Downstream use

These examples connect the receiving checks to this feature. They do not replace the full acceptance map.

| Receiver | Provide evidence for | Recheck with |
| --- | --- | --- |
| [011](../011-mobile-family-and-organization/delivery-plan.md) | [P33-08](../../openspec/changes/define-mobile-access-continuity/specs/mobile-access-continuity/spec.md#scenario-p33-08-enroll-only-by-choice) · T009 | [P39-13](../../openspec/changes/define-mobile-family-and-organization/specs/mobile-family-and-organization/spec.md#scenario-p39-13-consume-one-approved-recovery) · T018 |
| [012](../012-mobile-security-fixes/delivery-plan.md) | [P34-15](../../openspec/changes/define-mobile-access-continuity/specs/mobile-access-continuity/spec.md#scenario-p34-15-resume-with-unreliable-time) · T016 | [P24-11](../../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#scenario-p24-11-retire-an-expired-replacement) · T012 |
