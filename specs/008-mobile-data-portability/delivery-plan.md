# 008 · Move and back up Personal

**openPass · Step 5 of 14 · Delivery plan approved by Brett · 2026-12-28 · Design and specification only**

[Combined plan](../../requirements/mobile-delivery-plan.md#delivery-order) · [Approved baseline](delivery-baseline.md) · [Spec Kit plan](plan.md) · [Task order](tasks.md#dependencies-and-execution-order) · [Acceptance](acceptance.md) · [Walkthrough](quickstart.md#fictional-walkthrough)

**First outcome** · Account for every reviewed import row before reporting success.

21 open tasks · 3 story increments · 31 primary scenarios · 34 original previews (0 / 25 / 9 in MVP / Beta / Future order)

## Entry

| Input from | Paired cases | Check before relying on the result |
| --- | --- | --- |
| [004](../004-mobile-onboarding/delivery-plan.md) | [M08-07](../../openspec/changes/define-mobile-onboarding/specs/mobile-onboarding/spec.md#scenario-m08-07-reconcile-an-interrupted-import) → [P36-08](../../openspec/changes/define-mobile-data-portability/specs/mobile-data-portability/spec.md#scenario-p36-08-reconcile-a-partial-import) | Lose the last row reply during setup. Reopen the same review in import and compare the unresolved count without repeating a write. |
| [005](../005-mobile-vault-items/delivery-plan.md) | [P08-12](../../openspec/changes/define-mobile-vault-items/specs/mobile-vault-items/spec.md#scenario-p08-12-apply-the-restricted-card-profile) → [P36-06](../../openspec/changes/define-mobile-data-portability/specs/mobile-data-portability/spec.md#scenario-p36-06-check-the-proposed-field-mapping) | Offer a restricted payment field in a mapped input. Omit it even if the source supplied a value. |
| [006](../006-mobile-organization-and-search/delivery-plan.md) | [P15-05](../../openspec/changes/define-mobile-organization-and-search/specs/mobile-organization-and-search/spec.md#scenario-p15-05-inspect-the-selected-revision) → [P36-07](../../openspec/changes/define-mobile-data-portability/specs/mobile-data-portability/spec.md#scenario-p36-07-resolve-duplicates-deliberately) | Advance the live revision after classifying duplicates. Suppress the stale update and retain the newer record. |

[Required inputs and failure responses](readiness.md#evidence-from-predecessors) · [Task references for both sides](../../requirements/mobile-delivery-planning/dependencies.csv)

Before implementation, identify the delivery owner and selected scope, record exclusions and obtain product and security review. The checks in [OpenSpec 3.1, 3.2, 3.3](../../openspec/changes/define-mobile-data-portability/tasks.md#3-prepare-a-separate-implementation-handoff) remain open. A design example may use a fictional result. The corresponding integration stays unconfirmed until the owning service supplies current evidence.

## Delivery sequence

Start US1 with [T001](tasks.md#phase-1--setup) then [T002](tasks.md#phase-2--foundational-prerequisites). Freeze the authorized revision, field permissions, reader or writer and destination. Enforce the selected profile’s bounds, abort on changed inputs and expose unverified external output without claiming cleanup.

### US1 · Choose what actually enters Personal

[T003–T010](tasks.md#phase-3--user-story-1--choose-what-actually-enters-personal-p1) · 16 primary cases · [FR-001](acceptance.md#fr-001)

Compare import and export formats with the selected client. Resolve partial writes and return the same totals to setup and Settings.

**Exit condition SC-001** · Each reviewed row has one outcome. Added, updated, skipped, failed and unresolved counts sum to the reviewed total. Saved equals added plus updated. Completion requires zero unresolved rows. Unsupported files produce zero writes.

**Check together** · [P36-02 · Commit a reviewed selection](../../openspec/changes/define-mobile-data-portability/specs/mobile-data-portability/spec.md#scenario-p36-02-commit-a-reviewed-selection) · [P36-15 · Gate source readers by actual content](../../openspec/changes/define-mobile-data-portability/specs/mobile-data-portability/spec.md#scenario-p36-15-gate-source-readers-by-actual-content)

### US2 · Keep a verifiable backup history

[T011–T016](tasks.md#phase-4--user-story-2--keep-a-verifiable-backup-history-p2) · 11 primary cases · [FR-002](acceptance.md#fr-002)

Start with scheduling off. Coalesce missed windows and verify a new protected copy before applying retention.

**Exit condition SC-002** · Two missed windows leave one pending opportunity. Unverified output never displaces the last verified backup.

**Check together** · [P37-11 · Coalesce missed backup windows](../../openspec/changes/define-mobile-data-portability/specs/mobile-data-portability/spec.md#scenario-p37-11-coalesce-missed-backup-windows) · [P37-12 · Check retention before pruning](../../openspec/changes/define-mobile-data-portability/specs/mobile-data-portability/spec.md#scenario-p37-12-check-retention-before-pruning)

### US3 · Restore without overwriting live data

[T017–T020](tasks.md#phase-5--user-story-3--restore-without-overwriting-live-data-p3) · 4 primary cases · [FR-002](acceptance.md#fr-002)

Restore into a distinct private copy with no automatic sync. Recheck live revisions before any separate conflict decision.

**Exit condition SC-003** · One successful restore produces one private copy, zero overwritten live records and zero restored grants.

**Check together** · [P37-14 · Restore into a new private copy](../../openspec/changes/define-mobile-data-portability/specs/mobile-data-portability/spec.md#scenario-p37-14-restore-into-a-new-private-copy) · [P37-15 · Keep restored data out of automatic sync](../../openspec/changes/define-mobile-data-portability/specs/mobile-data-portability/spec.md#scenario-p37-15-keep-restored-data-out-of-automatic-sync)

## Work order

Follow the stories in order. The minimum inputs below apply to isolated exercises only. Each pair may overlap after its prerequisite. Both tasks must finish before the next task.

| Story | Minimum inputs | After | Eligible pair | Rejoin at | Route tiers |
| --- | --- | --- | --- | --- | --- |
| US1 | Foundation only | T004 | T005 + T006 | T007 | Beta |
| US2 | US1 | T011 | T012 + T013 | T014 | Beta / Future |
| US3 | US2 | T017 | T018 + T019 | T020 | Beta / Future |

[Task sequence and checks](../../requirements/mobile-delivery-planning/work-order.csv) · [Original tiers and case owners](../../requirements/mobile-delivery-planning/routes.csv) · [Scope rules](../../requirements/mobile-delivery-plan.md#d03)

## Shared changes and checks

The feature touches 26 planned source paths, including 9 shared paths. Take the last accepted revision of each shared file before the receiving task. Counts below refer to paths.

- Receive from earlier features · [007](../007-mobile-sharing/delivery-plan.md) (5), [006](../006-mobile-organization-and-search/delivery-plan.md) (1), [004](../004-mobile-onboarding/delivery-plan.md) (2)
- Pass to later features · [009](../009-mobile-account-controls/delivery-plan.md) (4), [010](../010-mobile-access-continuity/delivery-plan.md) (3)

[Last and first tasks by path](../../requirements/mobile-delivery-planning/shared-files.csv) · [Approved source and test files](../../requirements/mobile-delivery/paths.csv)

## Feature close

After all stories, use [T021](tasks.md#phase-6--polish-and-cross-cutting-concerns) for the combined check. Interrupt import, change the export destination and make the latest backup unreadable. Compare saved totals, the previous verified copy and a separate restore. Never accept an organization activity report as a Personal backup.

**If interrupted** · Withhold only the affected reader, writer or schedule. Preserve the last verified archive and do not claim an external partial file was removed without evidence.

**Evidence to retain** · Record counts per operation and row disposition, destination revision, verification state and recovered-copy identity. Exclude source rows, readable files and archive contents. Uncertain output cannot justify pruning a known-good backup.

## Downstream use

These examples connect the receiving checks to this feature. They do not replace the full acceptance map.

| Receiver | Provide evidence for | Recheck with |
| --- | --- | --- |
| [009](../009-mobile-account-controls/delivery-plan.md) | [P36-12](../../openspec/changes/define-mobile-data-portability/specs/mobile-data-portability/spec.md#scenario-p36-12-reject-a-stale-deletion-export) · T008 | [P27-24](../../openspec/changes/define-mobile-account-controls/specs/mobile-account-controls/spec.md#scenario-p27-24-decline-an-unavailable-export) · T017 |
| [010](../010-mobile-access-continuity/delivery-plan.md) | [P36-14](../../openspec/changes/define-mobile-data-portability/specs/mobile-data-portability/spec.md#scenario-p36-14-reject-the-wrong-kind-of-archive) · T009 | [P31-14](../../openspec/changes/define-mobile-access-continuity/specs/mobile-access-continuity/spec.md#scenario-p31-14-identify-the-correct-recovery-material) · T006 |
