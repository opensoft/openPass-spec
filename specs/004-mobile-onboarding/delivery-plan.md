# 004 · Sign in and open Personal

**openPass · Step 1 of 14 · Delivery plan approved by Brett · 2026-12-28 · Design and specification only**

[Combined plan](../../requirements/mobile-delivery-plan.md#delivery-order) · [Approved baseline](delivery-baseline.md) · [Spec Kit plan](plan.md) · [Task order](tasks.md#dependencies-and-execution-order) · [Acceptance](acceptance.md) · [Walkthrough](quickstart.md#fictional-walkthrough)

**First outcome** · Reach a locked Personal vault without a connected service.

22 open tasks · 3 story increments · 79 primary scenarios · 37 original previews (32 / 5 / 0 in MVP / Beta / Future order)

## Entry

Start with a fictional account, an interrupted creation response and a controlled clock. Keep the wallet disconnected. Verify the enabled provider policy before relying on a sign-in method.

Keep identity policy, file compatibility, feature selection and final client evidence separate. The checks in [OpenSpec 2.2, 2.3, 2.4, 2.5](../../openspec/changes/define-mobile-onboarding/tasks.md#2-reconcile-and-hand-off-before-implementation) remain open. A design example may use a fictional result. The corresponding integration stays unconfirmed until the owning service supplies current evidence.

## Delivery sequence

Start US1 with [T001](tasks.md#phase-1--setup) then [T002](tasks.md#phase-2--foundational-prerequisites). Bind each checkpoint to the current subject and attempt. Simulate two simultaneous creation replies and a superseded email to prove the original Personal identity survives and late callbacks cannot advance setup.

### US1 · Reach Personal without optional services

[T003–T014](tasks.md#phase-3--user-story-1--reach-personal-without-optional-services-p1) · 55 primary cases · [FR-001](acceptance.md#fr-001), [FR-002](acceptance.md#fr-002), [FR-003](acceptance.md#fr-003), [FR-004](acceptance.md#fr-004), [FR-005](acceptance.md#fr-005), [FR-006](acceptance.md#fr-006), [FR-007](acceptance.md#fr-007), [FR-008](acceptance.md#fr-008), [FR-009](acceptance.md#fr-009)

Retry a failed provider return in the initiating client, reconcile creation once and leave an empty vault usable. Leave kit, import and device setup resumable when optional.

**Exit condition SC-001** · Repeating setup after a lost reply leaves one Personal vault and preserves its existing keys and records.

**Check together** · [M05-04 · Lose a creation response](../../openspec/changes/define-mobile-onboarding/specs/mobile-onboarding/spec.md#scenario-m05-04-lose-a-creation-response) · [M08-09 · Start empty](../../openspec/changes/define-mobile-onboarding/specs/mobile-onboarding/spec.md#scenario-m08-09-start-empty)

### US2 · Choose a vault independently of phone trust

[T015–T018](tasks.md#phase-4--user-story-2--choose-a-vault-independently-of-phone-trust-p2) · 12 primary cases · [FR-010](acceptance.md#fr-010)

Compare a signed-in phone with and without vault permission. Wire the ring to its original deadline and keep unlock independent.

**Exit condition SC-002** · A silent check every 15 seconds adds zero time to the three-minute verification period and opens zero vaults.

**Check together** · [M09-03 · Read the remaining time](../../openspec/changes/define-mobile-onboarding/specs/mobile-vault-directory/spec.md#scenario-m09-03-read-the-remaining-time) · [M09-05 · Unlock or cancel](../../openspec/changes/define-mobile-onboarding/specs/mobile-vault-directory/spec.md#scenario-m09-05-unlock-or-cancel)

### US3 · Resume browsing without leaking the last view

[T019–T021](tasks.md#phase-5--user-story-3--resume-browsing-without-leaking-the-last-view-p3) · 12 primary cases · [FR-011](acceptance.md#fr-011)

Reopen a filtered list after navigating away. Lock it during a delayed reply and discard the old result before the view returns.

**Exit condition SC-003** · After any lock, zero protected rows, search terms or pending selections remain visible before a new unlock.

**Check together** · [M10-06 · Combine filters and return](../../openspec/changes/define-mobile-onboarding/specs/mobile-vault-contents/spec.md#scenario-m10-06-combine-filters-and-return) · [M10-11 · Lock and retire the view](../../openspec/changes/define-mobile-onboarding/specs/mobile-vault-contents/spec.md#scenario-m10-11-lock-and-retire-the-view)

## Work order

Follow the stories in order. The minimum inputs below apply to isolated exercises only. Each pair may overlap after its prerequisite. Both tasks must finish before the next task.

| Story | Minimum inputs | After | Eligible pair | Rejoin at | Route tiers |
| --- | --- | --- | --- | --- | --- |
| US1 | Foundation only | T005 | T006 + T007 | T008 | MVP / Beta |
| US2 | US1 | T015 | T016 + T017 | T018 | MVP / Beta |
| US3 | US2 | T018 | T019 + T020 | T021 | MVP |

[Task sequence and checks](../../requirements/mobile-delivery-planning/work-order.csv) · [Original tiers and case owners](../../requirements/mobile-delivery-planning/routes.csv) · [Scope rules](../../requirements/mobile-delivery-plan.md#d03)

## Cross-feature returns

Revisit these surfaces when both sides are available. A simulated return leaves integrated acceptance open. The step numbers below identify where to perform that check.

| Route or surface | Recheck at | Required result |
| --- | --- | --- |
| [P01.12 → P31.1](../../openspec/changes/define-mobile-onboarding/coverage.md#p01) | 07 · 010 | Keep kit setup unconfirmed until the owner returns its receipt. |
| [P02.10 → P04.1](../../openspec/changes/define-mobile-onboarding/coverage.md#p02) | 02 · 005 | Recheck the unlocked item and revision before opening details. |
| [P02.11 · Edit login](../../openspec/changes/define-mobile-onboarding/coverage.md#p02) | 02 · 005 | Keep the draft unavailable in 004 until 005 confirms P04-03 for the original login revision. |
| [P02.13 → P31.1](../../openspec/changes/define-mobile-onboarding/coverage.md#p02) | 07 · 010 | Keep kit setup unconfirmed until the owner returns its receipt. |
| [P02.14 → P31.9](../../openspec/changes/define-mobile-onboarding/coverage.md#p02) | 07 · 010 | Recovery still requires the owner proofs for the original vault. |
| [P02.15 → P28.1](../../openspec/changes/define-mobile-onboarding/coverage.md#p02) | 06 · 009 | Read current registrations without inferring session closure. |
| [P02.16 → P34.1](../../openspec/changes/define-mobile-onboarding/coverage.md#p02) | 07 · 010 | No local access before separate offline enrollment. |

## Shared changes and checks

The feature touches 34 planned source paths, including 16 shared paths. Take the last accepted revision of each shared file before the receiving task. Counts below refer to paths.

- Receive from earlier features · None
- Pass to later features · [010](../010-mobile-access-continuity/delivery-plan.md) (3), [009](../009-mobile-account-controls/delivery-plan.md) (4), [005](../005-mobile-vault-items/delivery-plan.md) (4), [013](../013-mobile-wallet-handoffs/delivery-plan.md) (1), [006](../006-mobile-organization-and-search/delivery-plan.md) (2), [008](../008-mobile-data-portability/delivery-plan.md) (2)

[Last and first tasks by path](../../requirements/mobile-delivery-planning/shared-files.csv) · [Approved source and test files](../../requirements/mobile-delivery/paths.csv)

**Android build evidence** · [T010](tasks.md#phase-3--user-story-1--reach-personal-without-optional-services-p1) `clients/android-vault` · [T014](tasks.md#phase-3--user-story-1--reach-personal-without-optional-services-p1) `clients/android-vault` · [T022](tasks.md#phase-6--polish-and-cross-cutting-concerns) `clients/android-vault`. Match the build to the resulting revision. Keep device evidence separate.

## Feature close

After all stories, use [T022](tasks.md#phase-6--polish-and-cross-cutting-concerns) for the combined check. Start empty, unlock, then lock with a search outstanding at the verification deadline. Compare the directory, protected view and accessible labels after wake. Hold editing for 005 and real kit and offline receipts for 010.

**If interrupted** · If an account callback or creation result is uncertain, keep the original attempt and offer status recovery. Never create a second Personal identity to repair a timeout.

**Evidence to retain** · Record a fictional creation reference, vault identity and absolute verification deadline. Compare a silent check, an explicit reverify and a late reply. No account address, kit content or live session belongs in the record.

## Downstream use

These examples connect the receiving checks to this feature. They do not replace the full acceptance map.

| Receiver | Provide evidence for | Recheck with |
| --- | --- | --- |
| [005](../005-mobile-vault-items/delivery-plan.md) | [M09-05](../../openspec/changes/define-mobile-onboarding/specs/mobile-vault-directory/spec.md#scenario-m09-05-unlock-or-cancel) · T016 | [P05-02](../../openspec/changes/define-mobile-vault-items/specs/mobile-vault-items/spec.md#scenario-p05-02-save-one-login) · T008 |
| [006](../006-mobile-organization-and-search/delivery-plan.md) | [M10-11](../../openspec/changes/define-mobile-onboarding/specs/mobile-vault-contents/spec.md#scenario-m10-11-lock-and-retire-the-view) · T019 | [P16-08](../../openspec/changes/define-mobile-organization-and-search/specs/mobile-organization-and-search/spec.md#scenario-p16-08-resolve-a-locked-source) · T008 |
| [007](../007-mobile-sharing/delivery-plan.md) | [M09-05](../../openspec/changes/define-mobile-onboarding/specs/mobile-vault-directory/spec.md#scenario-m09-05-unlock-or-cancel) · T016 | [P19-02](../../openspec/changes/define-mobile-sharing/specs/mobile-sharing/spec.md#scenario-p19-02-save-to-a-vault) · T012 |
| [008](../008-mobile-data-portability/delivery-plan.md) | [M08-07](../../openspec/changes/define-mobile-onboarding/specs/mobile-onboarding/spec.md#scenario-m08-07-reconcile-an-interrupted-import) · T012 | [P36-08](../../openspec/changes/define-mobile-data-portability/specs/mobile-data-portability/spec.md#scenario-p36-08-reconcile-a-partial-import) · T007 |
| [009](../009-mobile-account-controls/delivery-plan.md) | [M06-09](../../openspec/changes/define-mobile-onboarding/specs/mobile-onboarding/spec.md#scenario-m06-09-expire-a-verification-during-a-silent-check) · T010 | [P28-15](../../openspec/changes/define-mobile-account-controls/specs/mobile-account-controls/spec.md#scenario-p28-15-lock-without-resetting-verification) · T008 |
| [010](../010-mobile-access-continuity/delivery-plan.md) | [M07-07](../../openspec/changes/define-mobile-onboarding/specs/mobile-onboarding/spec.md#scenario-m07-07-lose-the-activation-reply) · T011 | [P31-03](../../openspec/changes/define-mobile-access-continuity/specs/mobile-access-continuity/spec.md#scenario-p31-03-resolve-uncertainty) · T006 |
| [013](../013-mobile-wallet-handoffs/delivery-plan.md) | [M10-11](../../openspec/changes/define-mobile-onboarding/specs/mobile-vault-contents/spec.md#scenario-m10-11-lock-and-retire-the-view) · T019 | [X01-07](../../openspec/changes/define-mobile-wallet-handoffs/specs/mobile-wallet-handoffs/spec.md#scenario-x01-07-resolve-the-saved-login) · T005 |
