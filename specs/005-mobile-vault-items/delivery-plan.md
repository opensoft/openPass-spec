# 005 · Save and use private items

**openPass · Step 2 of 14 · Delivery plan approved by Brett · 2026-12-28 · Design and specification only**

[Combined plan](../../requirements/mobile-delivery-plan.md#delivery-order) · [Approved baseline](delivery-baseline.md) · [Spec Kit plan](plan.md) · [Task order](tasks.md#dependencies-and-execution-order) · [Acceptance](acceptance.md) · [Walkthrough](quickstart.md#fictional-walkthrough)

**First outcome** · Save one login and return only the selected fields to a verified destination.

21 open tasks · 3 story increments · 83 primary scenarios · 11 original previews (7 / 4 / 0 in MVP / Beta / Future order)

## Entry

| Input from | Paired cases | Check before relying on the result |
| --- | --- | --- |
| [004](../004-mobile-onboarding/delivery-plan.md) | [M09-05](../../openspec/changes/define-mobile-onboarding/specs/mobile-vault-directory/spec.md#scenario-m09-05-unlock-or-cancel) → [P05-02](../../openspec/changes/define-mobile-vault-items/specs/mobile-vault-items/spec.md#scenario-p05-02-save-one-login) | Cancel the unlock while the save sheet is open. The draft must lose its destination and make no write. |

[Required inputs and failure responses](readiness.md#evidence-from-predecessors) · [Task references for both sides](../../requirements/mobile-delivery-planning/dependencies.csv)

Before implementation, identify the delivery owner and selected scope, record exclusions and obtain product and security review. The checks in [OpenSpec 3.1, 3.2, 3.3](../../openspec/changes/define-mobile-vault-items/tasks.md#3-prepare-a-separate-implementation-handoff) remain open. A design example may use a fictional result. The corresponding integration stays unconfirmed until the owning service supplies current evidence.

## Delivery sequence

Start US1 with [T001](tasks.md#phase-1--setup) then [T002](tasks.md#phase-2--foundational-prerequisites). Derive an explicit allowed field projection for display, save, copy, file output and fill. Recheck the revision at commit and resolve conflicts and uncertain writes by the original operation.

### US1 · Save a login and fill it once

[T003–T011](tasks.md#phase-3--user-story-1--save-a-login-and-fill-it-once-p1) · 33 primary cases · [FR-001](acceptance.md#fr-001), [FR-002](acceptance.md#fr-002), [FR-003](acceptance.md#fr-003)

Use a revision-bound draft for create and edit. Prove a website request and a signed Android application request separately before allowing either to fill.

**Exit condition SC-001** · One confirmed save creates one login. A changed destination receives zero fields from the previous approval.

**Check together** · [P05-02 · Save one login](../../openspec/changes/define-mobile-vault-items/specs/mobile-vault-items/spec.md#scenario-p05-02-save-one-login) · [P06-03 · Invalidate the request](../../openspec/changes/define-mobile-vault-items/specs/mobile-vault-items/spec.md#scenario-p06-03-invalidate-the-request)

### US2 · Keep a note’s private fields private

[T012–T015](tasks.md#phase-4--user-story-2--keep-a-notes-private-fields-private-p2) · 12 primary cases · [FR-004](acceptance.md#fr-004)

Introduce protected note fields and attachments after cancellation and masking work. Preserve the prior attachment on interruption.

**Exit condition SC-002** · Opening a note automatically reveals zero protected values and exports zero files.

**Check together** · [P07-01 · Create and read a note](../../openspec/changes/define-mobile-vault-items/specs/mobile-vault-items/spec.md#scenario-p07-01-create-and-read-a-note) · [P07-03 · Interrupt a file change](../../openspec/changes/define-mobile-vault-items/specs/mobile-vault-items/spec.md#scenario-p07-03-interrupt-a-file-change)

### US3 · Review a checkout before filling

[T016–T020](tasks.md#phase-5--user-story-3--review-a-checkout-before-filling-p3) · 38 primary cases · [FR-005](acceptance.md#fr-005), [FR-006](acceptance.md#fr-006), [FR-007](acceptance.md#fr-007)

Choose shipping, billing and payment independently. Require another review after a merchant or account switch and exclude the security code.

**Exit condition SC-003** · The merchant receives only the approved compatible fields. Zero security codes are stored or filled by the initial profile.

**Check together** · [P08-12 · Apply the restricted card profile](../../openspec/changes/define-mobile-vault-items/specs/mobile-vault-items/spec.md#scenario-p08-12-apply-the-restricted-card-profile) · [P10-13 · Keep checkout independent](../../openspec/changes/define-mobile-vault-items/specs/mobile-vault-items/spec.md#scenario-p10-13-keep-checkout-independent)

## Work order

Follow the stories in order. The minimum inputs below apply to isolated exercises only. Each pair may overlap after its prerequisite. Both tasks must finish before the next task.

| Story | Minimum inputs | After | Eligible pair | Rejoin at | Route tiers |
| --- | --- | --- | --- | --- | --- |
| US1 | Foundation only | T005 | T006 + T007 | T008 | MVP |
| US2 | US1 | T011 | T012 + T013 | T014 | Beta |
| US3 | US1 | T015 | T016 + T017 | T018 | Beta |

[Task sequence and checks](../../requirements/mobile-delivery-planning/work-order.csv) · [Original tiers and case owners](../../requirements/mobile-delivery-planning/routes.csv) · [Scope rules](../../requirements/mobile-delivery-plan.md#d03)

## Cross-feature returns

Revisit these surfaces when both sides are available. A simulated return leaves integrated acceptance open. The step numbers below identify where to perform that check.

| Route or surface | Recheck at | Required result |
| --- | --- | --- |
| [P02.10 → P04.1](../../openspec/changes/define-mobile-onboarding/coverage.md#p02) | 02 · 005 | Recheck the unlocked item and revision before opening details. |
| [P02.11 · Edit login](../../openspec/changes/define-mobile-onboarding/coverage.md#p02) | 02 · 005 | Keep the draft unavailable in 004 until 005 confirms P04-03 for the original login revision. |

## Shared changes and checks

The feature touches 26 planned source paths, including 7 shared paths. Take the last accepted revision of each shared file before the receiving task. Counts below refer to paths.

- Receive from earlier features · [004](../004-mobile-onboarding/delivery-plan.md) (4)
- Pass to later features · [013](../013-mobile-wallet-handoffs/delivery-plan.md) (1), [006](../006-mobile-organization-and-search/delivery-plan.md) (5), [012](../012-mobile-security-fixes/delivery-plan.md) (1)

[Last and first tasks by path](../../requirements/mobile-delivery-planning/shared-files.csv) · [Approved source and test files](../../requirements/mobile-delivery/paths.csv)

**Android build evidence** · [T009](tasks.md#phase-3--user-story-1--save-a-login-and-fill-it-once-p1) `clients/android` · [T011](tasks.md#phase-3--user-story-1--save-a-login-and-fill-it-once-p1) `clients/android`. Match the build to the resulting revision. Keep device evidence separate.

## Feature close

After all stories, use [T021](tasks.md#phase-6--polish-and-cross-cutting-concerns) for the combined check. From 004 choose Edit, race a saved change, then change the caller before fill. Check notes and checkout after the same lock. Recheck both autofill builds independently of vault builds.

**If interrupted** · If the destination becomes ambiguous, cancel the transfer and preserve the saved revision. Leave any separately permitted manual action available.

**Evidence to retain** · Record the approved field names, caller verdict, operation reference and resulting revision count. Include a signer change and an ambiguous form. Exclude credentials, screenshots of values and card security codes.

## Downstream use

These examples connect the receiving checks to this feature. They do not replace the full acceptance map.

| Receiver | Provide evidence for | Recheck with |
| --- | --- | --- |
| [006](../006-mobile-organization-and-search/delivery-plan.md) | [P04-08](../../openspec/changes/define-mobile-vault-items/specs/mobile-vault-items/spec.md#scenario-p04-08-handle-concurrent-or-uncertain-saves) · T006 | [P15-06](../../openspec/changes/define-mobile-organization-and-search/specs/mobile-organization-and-search/spec.md#scenario-p15-06-restore-without-rewriting-history) · T017 |
| [007](../007-mobile-sharing/delivery-plan.md) | [P04-03](../../openspec/changes/define-mobile-vault-items/specs/mobile-vault-items/spec.md#scenario-p04-03-edit-the-saved-version) · T006 | [P18-05](../../openspec/changes/define-mobile-sharing/specs/mobile-sharing/spec.md#scenario-p18-05-limit-the-shared-snapshot) · T004 |
| [008](../008-mobile-data-portability/delivery-plan.md) | [P08-12](../../openspec/changes/define-mobile-vault-items/specs/mobile-vault-items/spec.md#scenario-p08-12-apply-the-restricted-card-profile) · T016 | [P36-06](../../openspec/changes/define-mobile-data-portability/specs/mobile-data-portability/spec.md#scenario-p36-06-check-the-proposed-field-mapping) · T005 |
| [010](../010-mobile-access-continuity/delivery-plan.md) | [P07-03](../../openspec/changes/define-mobile-vault-items/specs/mobile-vault-items/spec.md#scenario-p07-03-interrupt-a-file-change) · T014 | [P34-05](../../openspec/changes/define-mobile-access-continuity/specs/mobile-access-continuity/spec.md#scenario-p34-05-review-the-phone-and-eligible-scope) · T016 |
| [012](../012-mobile-security-fixes/delivery-plan.md) | [P06-03](../../openspec/changes/define-mobile-vault-items/specs/mobile-vault-items/spec.md#scenario-p06-03-invalidate-the-request) · T009 | [P22-04](../../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#scenario-p22-04-bind-the-change-to-one-login) · T008 |
| [013](../013-mobile-wallet-handoffs/delivery-plan.md) | [P06-05](../../openspec/changes/define-mobile-vault-items/specs/mobile-vault-items/spec.md#scenario-p06-05-verify-the-android-app) · T009 | [X01-14](../../openspec/changes/define-mobile-wallet-handoffs/specs/mobile-wallet-handoffs/spec.md#scenario-x01-14-reject-a-switched-caller) · T010 |
