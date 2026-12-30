# 012 · Review and fix security findings

**openPass · Step 9 of 14 · Delivery plan approved by Brett · 2026-12-28 · Design and specification only**

[Combined plan](../../requirements/mobile-delivery-plan.md#delivery-order) · [Approved baseline](delivery-baseline.md) · [Spec Kit plan](plan.md) · [Task order](tasks.md#dependencies-and-execution-order) · [Acceptance](acceptance.md) · [Walkthrough](quickstart.md#fictional-walkthrough)

**First outcome** · Show incomplete security coverage honestly and let the owner fix one login at a time.

24 open tasks · 4 story increments · 99 primary scenarios · 44 original previews (0 / 44 / 0 in MVP / Beta / Future order)

## Entry

| Input from | Paired cases | Check before relying on the result |
| --- | --- | --- |
| [005](../005-mobile-vault-items/delivery-plan.md) | [P06-03](../../openspec/changes/define-mobile-vault-items/specs/mobile-vault-items/spec.md#scenario-p06-03-invalidate-the-request) → [P22-04](../../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#scenario-p22-04-bind-the-change-to-one-login) | Switch origin or login after selection. Clear the fill approval before any password leaves the vault. |
| [006](../006-mobile-organization-and-search/delivery-plan.md) | [P13-02](../../openspec/changes/define-mobile-organization-and-search/specs/mobile-organization-and-search/spec.md#scenario-p13-02-reject-incomplete-setup) → [P25-04](../../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#scenario-p25-04-count-only-confirmed-gaps) | Withhold enrollment confirmation. The incomplete setup must not be counted as a verified protection state. |
| [009](../009-mobile-account-controls/delivery-plan.md) | [P30-12](../../openspec/changes/define-mobile-account-controls/specs/mobile-account-controls/spec.md#scenario-p30-12-deduplicate-private-incident-alerts) → [P21-26](../../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#scenario-p21-26-hold-a-previously-eligible-report) | Repeat an alert after the report loses eligibility. Keep one private history and suppress any new action until the source is confirmed. |
| [010](../010-mobile-access-continuity/delivery-plan.md) | [P34-15](../../openspec/changes/define-mobile-access-continuity/specs/mobile-access-continuity/spec.md#scenario-p34-15-resume-with-unreliable-time) → [P24-11](../../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#scenario-p24-11-retire-an-expired-replacement) | Make elapsed time unreliable across a restart. Retire the untrusted candidate and preserve the active login while reconciling the original save. |

[Required inputs and failure responses](readiness.md#evidence-from-predecessors) · [Task references for both sides](../../requirements/mobile-delivery-planning/dependencies.csv)

Before implementation, identify the delivery owner and selected scope, record exclusions and obtain product and security review. The checks in [OpenSpec 3.1, 3.2, 3.3](../../openspec/changes/define-mobile-security-fixes/tasks.md#3-prepare-a-separate-implementation-handoff) remain open. A design example may use a fictional result. The corresponding integration stays unconfirmed until the owning service supplies current evidence.

## Delivery sequence

Start US1 with [T001](tasks.md#phase-1--setup) then [T002](tasks.md#phase-2--foundational-prerequisites). Track progress from confirmed actions independently of current visibility or notification state. Preserve unresolved site, save and reassessment outcomes and suppress late results for retired scopes.

### US1 · Count the accounts needing attention

[T003–T006](tasks.md#phase-3--user-story-1--count-the-accounts-needing-attention-p1) · 12 primary cases · [FR-001](acceptance.md#fr-001)

Count affected logins once under the selected scope. Distinguish an incomplete check from a clean result.

**Exit condition SC-001** · Every affected login counts once in the selected scope. Incomplete checks produce zero all-clear messages.

**Check together** · [P21-01 · Count affected accounts](../../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#scenario-p21-01-count-affected-accounts) · [P21-03 · Handle incomplete checks](../../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#scenario-p21-03-handle-incomplete-checks)

### US2 · Replace one password at a time

[T007–T013](tasks.md#phase-4--user-story-2--replace-one-password-at-a-time-p2) · 49 primary cases · [FR-002](acceptance.md#fr-002), [FR-003](acceptance.md#fr-003), [FR-004](acceptance.md#fr-004)

Bind one login and destination, end assistant access and leave submission to the owner. Resume an eligible protected draft only on the originating device.

**Exit condition SC-002** · Each changed login earns at most one confirmed update. An eligible protected recovery draft lasts at most 24 hours from authorization.

**Check together** · [P22-26 · Resume only the original pending change](../../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#scenario-p22-26-resume-only-the-original-pending-change) · [P24-11 · Retire an expired replacement](../../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#scenario-p24-11-retire-an-expired-replacement)

### US3 · Distinguish a protection gap from missing information

[T014–T018](tasks.md#phase-5--user-story-3--distinguish-a-protection-gap-from-missing-information-p3) · 23 primary cases · [FR-005](acceptance.md#fr-005), [FR-006](acceptance.md#fr-006)

Keep unknown factor support separate from a confirmed gap. Record outside recovery storage without importing private values.

**Exit condition SC-003** · Unknown status contributes zero confirmed gaps. Reporting outside storage saves zero external recovery values.

**Check together** · [P25-04 · Count only confirmed gaps](../../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#scenario-p25-04-count-only-confirmed-gaps) · [P26-03 · Record external storage](../../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#scenario-p26-03-record-external-storage)

### US4 · Resume the same incident after a correction

[T019–T023](tasks.md#phase-6--user-story-4--resume-the-same-incident-after-a-correction-p3) · 15 primary cases · [FR-001](acceptance.md#fr-001)

Apply a material correction to the original incident and reopen only affected actions. Suppress actionable alerts if the source loses eligibility.

**Exit condition SC-004** · One material revision updates the same incident. Unaffected completed actions remain complete and duplicate reports add zero progress.

**Check together** · [P21-26 · Hold a previously eligible report](../../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#scenario-p21-26-hold-a-previously-eligible-report) · [P21-27 · Reopen only affected steps](../../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#scenario-p21-27-reopen-only-affected-steps)

## Work order

Follow the stories in order. The minimum inputs below apply to isolated exercises only. Each pair may overlap after its prerequisite. Both tasks must finish before the next task.

| Story | Minimum inputs | After | Eligible pair | Rejoin at | Route tiers |
| --- | --- | --- | --- | --- | --- |
| US1 | Foundation only | T003 | T004 + T005 | T006 | Beta |
| US2 | US1 | T007 | T008 + T009 | T010 | Beta |
| US3 | Foundation only | T014 | T015 + T016 | T017 | Beta |
| US4 | US1, US2, US3 | T019 | T020 + T021 | T022 | MVP / Beta |

[Task sequence and checks](../../requirements/mobile-delivery-planning/work-order.csv) · [Original tiers and case owners](../../requirements/mobile-delivery-planning/routes.csv) · [Scope rules](../../requirements/mobile-delivery-plan.md#d03)

## Cross-feature returns

Revisit these surfaces when both sides are available. A simulated return leaves integrated acceptance open. The step numbers below identify where to perform that check.

| Route or surface | Recheck at | Required result |
| --- | --- | --- |
| [P30.1 · Notification Center](../../openspec/changes/define-mobile-account-controls/coverage.md#p30) | 09 · 012 | An inbox read can change unread status only. Recheck report eligibility and correction history in 012. |
| [P30.4 · Security alert](../../openspec/changes/define-mobile-account-controls/coverage.md#p30) | 09 · 012 | Require authenticated review of the current site and revision before opening 012. A notification never authorizes a change. |
| [P30.11 · Lock screen](../../openspec/changes/define-mobile-account-controls/coverage.md#p30) | 09 · 012 | Expose only a generic public notice. After unlock recheck the active scope and retire stale results in 012. |

## Shared changes and checks

The feature touches 27 planned source paths, including 8 shared paths. Take the last accepted revision of each shared file before the receiving task. Counts below refer to paths.

- Receive from earlier features · [011](../011-mobile-family-and-organization/delivery-plan.md) (3), [010](../010-mobile-access-continuity/delivery-plan.md) (1), [006](../006-mobile-organization-and-search/delivery-plan.md) (2), [005](../005-mobile-vault-items/delivery-plan.md) (1), [009](../009-mobile-account-controls/delivery-plan.md) (1)
- Pass to later features · [013](../013-mobile-wallet-handoffs/delivery-plan.md) (3)

[Last and first tasks by path](../../requirements/mobile-delivery-planning/shared-files.csv) · [Approved source and test files](../../requirements/mobile-delivery/paths.csv)

Reconcile the private inbox from 009 with the incident record in 012. Carry the same private site and revision identity across both views. Reading a notice confers no authority to remediate it.

## Feature close

After all stories, use [T024](tasks.md#phase-7--polish-and-cross-cutting-concerns) for the combined check. Deliver the same alert through 009 twice. Change the site record while a vault save is pending and correct the report. Require one private incident and distinct site and vault outcomes. S08 automation stays separate.

**If interrupted** · Retire an expired candidate without submitting or replacing it. Reconcile any known save, preserve the active login and guide the owner to check an uncertain site outcome.

**Evidence to retain** · Record private scope and revision aliases, separate site and save states, reassessment and generic notice counts. Compare a duplicate correction and an expired candidate. Exclude candidate values, site identifiers and external recovery data.

## Separate decisions

Keep an X01 result for each verified client and provider version. Keep X02 admission, dispatch and reconciliation outcomes by operation. A missing result blocks only the affected path. Neither result authorizes a pilot or release.
