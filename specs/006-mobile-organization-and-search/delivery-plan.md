# 006 · Find, organize and recover items

**openPass · Step 3 of 14 · Delivery plan approved by Brett · 2026-12-28 · Design and specification only**

[Combined plan](../../requirements/mobile-delivery-plan.md#delivery-order) · [Approved baseline](delivery-baseline.md) · [Spec Kit plan](plan.md) · [Task order](tasks.md#dependencies-and-execution-order) · [Acceptance](acceptance.md) · [Walkthrough](quickstart.md#fictional-walkthrough)

**First outcome** · Find the same authorized item across views without retaining its secret in a shortcut.

21 open tasks · 3 story increments · 67 primary scenarios · 28 original previews (15 / 12 / 1 in MVP / Beta / Future order)

## Entry

| Input from | Paired cases | Check before relying on the result |
| --- | --- | --- |
| [004](../004-mobile-onboarding/delivery-plan.md) | [M10-11](../../openspec/changes/define-mobile-onboarding/specs/mobile-vault-contents/spec.md#scenario-m10-11-lock-and-retire-the-view) → [P16-08](../../openspec/changes/define-mobile-organization-and-search/specs/mobile-organization-and-search/spec.md#scenario-p16-08-resolve-a-locked-source) | Lock one vault after a search has returned. Require a fresh unlock for its result and retain the other vault’s scope. |
| [005](../005-mobile-vault-items/delivery-plan.md) | [P04-08](../../openspec/changes/define-mobile-vault-items/specs/mobile-vault-items/spec.md#scenario-p04-08-handle-concurrent-or-uncertain-saves) → [P15-06](../../openspec/changes/define-mobile-organization-and-search/specs/mobile-organization-and-search/spec.md#scenario-p15-06-restore-without-rewriting-history) | Change the item after version comparison. Require a new head comparison before creating a restore revision. |

[Required inputs and failure responses](readiness.md#evidence-from-predecessors) · [Task references for both sides](../../requirements/mobile-delivery-planning/dependencies.csv)

Before implementation, identify the delivery owner and selected scope, record exclusions and obtain product and security review. The checks in [OpenSpec 3.1, 3.2, 3.3](../../openspec/changes/define-mobile-organization-and-search/tasks.md#3-prepare-a-separate-implementation-handoff) remain open. A design example may use a fictional result. The corresponding integration stays unconfirmed until the owning service supplies current evidence.

## Delivery sequence

Start US1 with [T001](tasks.md#phase-1--setup) then [T002](tasks.md#phase-2--foundational-prerequisites). Compute the allowed item set per source before combining views. Retire disabled references on lock, grant loss and archive. Prove an obsolete query cannot repopulate any list.

### US1 · Find the same item in several views

[T003–T009](tasks.md#phase-3--user-story-1--find-the-same-item-in-several-views-p1) · 33 primary cases · [FR-001](acceptance.md#fr-001), [FR-002](acceptance.md#fr-002), [FR-006](acceptance.md#fr-006)

Resolve a collection, saved rule and recent result to one live item. Exercise loss of access before opening it.

**Exit condition SC-001** · The same login keeps one identity across all views. A withdrawn grant leaves zero usable shortcuts to that item.

**Check together** · [P12-10 · Delete only the rule](../../openspec/changes/define-mobile-organization-and-search/specs/mobile-organization-and-search/spec.md#scenario-p12-10-delete-only-the-rule) · [P16-07 · Run an eligible shortcut](../../openspec/changes/define-mobile-organization-and-search/specs/mobile-organization-and-search/spec.md#scenario-p16-07-run-an-eligible-shortcut)

### US2 · Use the code for the right login

[T010–T015](tasks.md#phase-4--user-story-2--use-the-code-for-the-right-login-p2) · 24 primary cases · [FR-003](acceptance.md#fr-003), [FR-004](acceptance.md#fr-004)

Require confirmed factor enrollment for this exact login. Keep code visibility, copying and actual use separate.

**Exit condition SC-002** · Zero unconfirmed enrollments count as enabled. Only current authorized accounts remain available to copy.

**Check together** · [P13-02 · Reject incomplete setup](../../openspec/changes/define-mobile-organization-and-search/specs/mobile-organization-and-search/spec.md#scenario-p13-02-reject-incomplete-setup) · [P14-03 · Lose visibility](../../openspec/changes/define-mobile-organization-and-search/specs/mobile-organization-and-search/spec.md#scenario-p14-03-lose-visibility)

### US3 · Recover the right version

[T016–T020](tasks.md#phase-5--user-story-3--recover-the-right-version-p3) · 10 primary cases · [FR-005](acceptance.md#fr-005)

Restore against the selected head as a new revision. Refresh saved views after archive, trash or permanent deletion.

**Exit condition SC-003** · A confirmed restore creates exactly one new revision and preserves all earlier attribution.

**Check together** · [P15-06 · Restore without rewriting history](../../openspec/changes/define-mobile-organization-and-search/specs/mobile-organization-and-search/spec.md#scenario-p15-06-restore-without-rewriting-history) · [P15-09 · Verify permanent removal](../../openspec/changes/define-mobile-organization-and-search/specs/mobile-organization-and-search/spec.md#scenario-p15-09-verify-permanent-removal)

## Work order

Follow the stories in order. The minimum inputs below apply to isolated exercises only. Each pair may overlap after its prerequisite. Both tasks must finish before the next task.

| Story | Minimum inputs | After | Eligible pair | Rejoin at | Route tiers |
| --- | --- | --- | --- | --- | --- |
| US1 | Foundation only | T004 | T005 + T006 | T007 | MVP / Beta / Future |
| US2 | Foundation only | T010 | T011 + T012 | T013 | MVP / Beta |
| US3 | US1 | T016 | T017 + T018 | T019 | MVP / Beta |

[Task sequence and checks](../../requirements/mobile-delivery-planning/work-order.csv) · [Original tiers and case owners](../../requirements/mobile-delivery-planning/routes.csv) · [Scope rules](../../requirements/mobile-delivery-plan.md#d03)

## Shared changes and checks

The feature touches 24 planned source paths, including 8 shared paths. Take the last accepted revision of each shared file before the receiving task. Counts below refer to paths.

- Receive from earlier features · [005](../005-mobile-vault-items/delivery-plan.md) (5), [004](../004-mobile-onboarding/delivery-plan.md) (2)
- Pass to later features · [007](../007-mobile-sharing/delivery-plan.md) (5), [008](../008-mobile-data-portability/delivery-plan.md) (1), [012](../012-mobile-security-fixes/delivery-plan.md) (2)

[Last and first tasks by path](../../requirements/mobile-delivery-planning/shared-files.csv) · [Approved source and test files](../../requirements/mobile-delivery/paths.csv)

## Feature close

After all stories, use [T021](tasks.md#phase-6--polish-and-cross-cutting-concerns) for the combined check. Remove the source grant while a saved result, code search and history panel are visible. Verify all three retire that source and keep unaffected items in their own vault.

**If interrupted** · Rebuild views only from current authorized records. Resolve a destructive action by its original status before offering another attempt.

**Evidence to retain** · Record the source generation, count of surviving authorized references and revision lineage using fictional labels. Keep search text, recovery values and active codes out of retained evidence.

## Downstream use

These examples connect the receiving checks to this feature. They do not replace the full acceptance map.

| Receiver | Provide evidence for | Recheck with |
| --- | --- | --- |
| [008](../008-mobile-data-portability/delivery-plan.md) | [P15-05](../../openspec/changes/define-mobile-organization-and-search/specs/mobile-organization-and-search/spec.md#scenario-p15-05-inspect-the-selected-revision) · T017 | [P36-07](../../openspec/changes/define-mobile-data-portability/specs/mobile-data-portability/spec.md#scenario-p36-07-resolve-duplicates-deliberately) · T005 |
| [012](../012-mobile-security-fixes/delivery-plan.md) | [P13-02](../../openspec/changes/define-mobile-organization-and-search/specs/mobile-organization-and-search/spec.md#scenario-p13-02-reject-incomplete-setup) · T011 | [P25-04](../../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#scenario-p25-04-count-only-confirmed-gaps) · T015 |
