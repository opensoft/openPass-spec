# 008 · Move and back up Personal

**openPass · Step 05 of 14 · Delivery handoff approved by Brett · 2026-12-28 · Design and specification only**

[Handoff guide](../../requirements/mobile-delivery-handoff.md) · [Decision record](../../requirements/mobile-delivery-handoff/record.md) · [Scope rows](../../requirements/mobile-delivery-handoff/scope.csv) · [Approved plan](delivery-plan.md) · [Approved criteria](checklists/delivery-readiness.md) · [OpenSpec reviews](../../openspec/changes/define-mobile-data-portability/tasks.md)

**Import preview, backup history and isolated restore** · Account for every reviewed import row before reporting success.

No owner, delivery revision, client or tier has been selected. Implementation remains on hold. Compare the story examples independently. Record all applicable cases for any later scope.

## Prepare the review

**Fictional setup** · Prepare a fictional supported file with one new row, one ambiguous match and one approved update. Keep a second unsupported file, a verified backup and a newer live copy.

**Sources to check** · Import ledger, backup destination and restore receipt issuer. Match file identity, destination and reviewed revisions. Preserve the last verified copy and keep restore separate from sync if the original receipt is uncertain.

**Decide before relying on this scope** · Specify reader and writer formats per client, artifact verification and the boundary between a readable export and a protected backup. A file choice or download is insufficient evidence of a verified copy.

**Open reviews** · 3.1 product and design reviewers (scope review) · 3.2 delivery owner to be named (before implementation) · 3.3 product and security reviewers (before implementation). See [required evidence](delivery-readiness.md#open-decisions) and the [reference revisions](delivery-baseline.md).

## Receive from earlier features

Before T001, confirm the required results from 004/T012, 004/T022, 005/T021, 006/T021 on the selected revisions. The entry example limits what the first story can claim. Complete the receiving example at its own story even when that comes later.

| Producer | Entry check | Receiving check | Limit at entry |
| --- | --- | --- | --- |
| [004](../004-mobile-onboarding/delivery-handoff.md#us1) US1 T012 [M08-07](../../openspec/changes/define-mobile-onboarding/specs/mobile-onboarding/spec.md#scenario-m08-07-reconcile-an-interrupted-import) | US1 T007 [P36-08](../../openspec/changes/define-mobile-data-portability/specs/mobile-data-portability/spec.md#scenario-p36-08-reconcile-a-partial-import) | US1 T007 [P36-08](../../openspec/changes/define-mobile-data-portability/specs/mobile-data-portability/spec.md#scenario-p36-08-reconcile-a-partial-import) | Lose the last row reply during setup. Reopen the same review in import and compare the unresolved count without repeating a write. |
| [005](../005-mobile-vault-items/delivery-handoff.md#us3) US3 T016 [P08-12](../../openspec/changes/define-mobile-vault-items/specs/mobile-vault-items/spec.md#scenario-p08-12-apply-the-restricted-card-profile) | US1 T005 [P36-06](../../openspec/changes/define-mobile-data-portability/specs/mobile-data-portability/spec.md#scenario-p36-06-check-the-proposed-field-mapping) | US1 T005 [P36-06](../../openspec/changes/define-mobile-data-portability/specs/mobile-data-portability/spec.md#scenario-p36-06-check-the-proposed-field-mapping) | Offer a restricted payment field in a mapped input. Omit it even if the source supplied a value. |
| [006](../006-mobile-organization-and-search/delivery-handoff.md#us3) US3 T017 [P15-05](../../openspec/changes/define-mobile-organization-and-search/specs/mobile-organization-and-search/spec.md#scenario-p15-05-inspect-the-selected-revision) | US1 T005 [P36-07](../../openspec/changes/define-mobile-data-portability/specs/mobile-data-portability/spec.md#scenario-p36-07-resolve-duplicates-deliberately) | US1 T005 [P36-07](../../openspec/changes/define-mobile-data-portability/specs/mobile-data-portability/spec.md#scenario-p36-07-resolve-duplicates-deliberately) | Advance the live revision after classifying duplicates. Suppress the stale update and retain the newer record. |

[Interruption details](../../requirements/mobile-delivery-readiness/handoffs.csv) · [Required input by dependency](../../requirements/mobile-delivery-planning/dependencies.csv)

**Reconcile previous edits** · Compare these paths against the accepted revision before the named task, including edits from outside the dependency table. File order grants no access.

| First task here | Previous edit | Shared source |
| --- | --- | --- |
| T001 | 004/T012 | `src/human-vault/web/migration.mjs` |
| T002 | 006/T011 | `src/human-vault/web/crypto.mjs` |
| T006 | 004/T012 | `src/human-vault/web/migration-controls.mjs` |
| T007 | 007/T012 | `src/human-vault/store.ts` |
| T010 | 007/T020 | `src/human-vault/server.ts` |
| T010 | 007/T020 | `src/human-vault/web/vault.mjs` |
| T020 | 007/T020 | `src/human-vault/web/vault-picker.mjs` |
| T021 | 007/T021 | `src/human-vault/web/vault-lock.mjs` |

## Story sequence

Use [the work order](../../requirements/mobile-delivery-planning/work-order.csv) for all 21 tasks. Include setup and foundation once in US1. Only the indicated tasks may overlap, after their inputs are current. Rejoin before continuing. The final check is separate.

The two examples in each story link to an adopted case, its design reference and its interaction contract. Examples may use different tiers and separate fixtures. The quoted status and focus target are approved guidance for the indicated state. Keep protected details off locked surfaces.

### US1

**Choose what actually enters Personal** · [T001–T010](tasks.md) · 16 cases · Beta

After 004/T012 and T004, pair T005 with T006. Rejoin at T007 once 007/T012 also has a reviewed result. Keep separate observations for the view at T006 and the flow at T010.

1. [P36-02](../../openspec/changes/define-mobile-data-portability/specs/mobile-data-portability/spec.md#scenario-p36-02-commit-a-reviewed-selection) · [P36.9 Duplicate detection](../../requirements/mobile-previews/44-09.png) · Beta · [FR-001](contracts/interactions.md#fr-001) · T007 — Confirm only the addition and reviewed update. For a successful three-row run expect two saved, one skipped and no unresolved rows. A lost result keeps completion pending.
2. [P36-15](../../openspec/changes/define-mobile-data-portability/specs/mobile-data-portability/spec.md#scenario-p36-15-gate-source-readers-by-actual-content) · [P36.2 Migration sources](../../requirements/mobile-previews/44-02.png) · Beta · [FR-001](contracts/interactions.md#fr-001) · T005 — Choose a file with a plausible suffix but unsupported contents. Return to selection with an eligible alternative and zero writes from that file.

**Status example** · “This file format is unsupported. Choose another file.” **Focus** · File chooser after the explanation.

**Exit condition SC-001** · Each reviewed row has one outcome. Added, updated, skipped, failed and unresolved counts sum to the reviewed total. Saved equals added plus updated. Completion requires zero unresolved rows. Unsupported files produce zero writes.

### US2

**Keep a verifiable backup history** · [T011–T016](tasks.md#phase-4--user-story-2--keep-a-verifiable-backup-history-p2) · 11 cases · Beta / Future

After T011, pair T012 with T013. Rejoin at T014. Keep separate observations for the view at T013 and the flow at T016.

1. [P37-11](../../openspec/changes/define-mobile-data-portability/specs/mobile-data-portability/spec.md#scenario-p37-11-coalesce-missed-backup-windows) · [P37.4 Storage destination](../../requirements/mobile-previews/45-04.png) · Future · [FR-002](contracts/interactions.md#fr-002) · T012 — Miss two scheduled windows while locked. Show the missed time after unlock and retain one opportunity, without treating the reminder as a backup.
2. [P37-12](../../openspec/changes/define-mobile-data-portability/specs/mobile-data-portability/spec.md#scenario-p37-12-check-retention-before-pruning) · [P37.5 Retention](../../requirements/mobile-previews/45-05.png) · Future · [FR-002](contracts/interactions.md#fr-002) · T014 — Change folders and fail the new listing after a write. Keep protected and earlier copies, show the last verified backup and remove nothing.

**Status example** · “Could not check which backups to keep. No copies removed.” **Focus** · Backup history and last verified copy.

**Exit condition SC-002** · Two missed windows leave one pending opportunity. Unverified output never displaces the last verified backup.

### US3

**Restore without overwriting live data** · [T017–T020](tasks.md#phase-5--user-story-3--restore-without-overwriting-live-data-p3) · 4 cases · Beta / Future

After T017, pair T018 with T019. Rejoin at T020 once 007/T020 also has a reviewed result. Keep separate observations for the view at T019 and the flow at T020.

1. [P37-14](../../openspec/changes/define-mobile-data-portability/specs/mobile-data-portability/spec.md#scenario-p37-14-restore-into-a-new-private-copy) · [P37.14 Unlock backup](../../requirements/mobile-previews/45-14.png) · Beta · [FR-002](contracts/interactions.md#fr-002) · T018 — Restore selected records into a private copy with sync off. Compare omitted records and confirm no membership, live record or registration changed.
2. [P37-15](../../openspec/changes/define-mobile-data-portability/specs/mobile-data-portability/spec.md#scenario-p37-15-keep-restored-data-out-of-automatic-sync) · [P37.15 Restore preview](../../requirements/mobile-previews/45-15.png) · Beta · [FR-002](contracts/interactions.md#fr-002) · T018 — Open that copy as newer live records arrive. Keep the original sync destination and schedule. Require a separate authorized comparison for any merge.

**Status example** · “Restored to a private copy. Sync is off.” **Focus** · New copy summary, with comparison separate from opening.

**Exit condition SC-003** · One successful restore produces one private copy, zero overwritten live records and zero restored grants.

## Reconcile and pass on

Supply only the confirmed result to each receiver. Withhold it if stale or unresolved. The receiver must recheck its own scope.

| Result here | Receiving story | Interruption to check together |
| --- | --- | --- |
| US1 T008 [P36-12](../../openspec/changes/define-mobile-data-portability/specs/mobile-data-portability/spec.md#scenario-p36-12-reject-a-stale-deletion-export) | [009](../009-mobile-account-controls/delivery-handoff.md#us3) US3 T017 [P27-24](../../openspec/changes/define-mobile-account-controls/specs/mobile-account-controls/spec.md#scenario-p27-24-decline-an-unavailable-export) | Return an encrypted export for an older snapshot. Reject the receipt and preserve the explicit choice to proceed without it where eligible. |
| US1 T009 [P36-14](../../openspec/changes/define-mobile-data-portability/specs/mobile-data-portability/spec.md#scenario-p36-14-reject-the-wrong-kind-of-archive) | [010](../010-mobile-access-continuity/delivery-handoff.md#us1) US1 T006 [P31-14](../../openspec/changes/define-mobile-access-continuity/specs/mobile-access-continuity/spec.md#scenario-p31-14-identify-the-correct-recovery-material) | Present a backup at kit recovery. Offer the separate restore path without accepting it as owner proof. |

Pass the last reviewed changes to [009](../009-mobile-account-controls/delivery-handoff.md) (4), [010](../010-mobile-access-continuity/delivery-handoff.md) (3). Match each [shared path and receiving task](../../requirements/mobile-delivery-planning/shared-files.csv) separately.

**After the last story** · [T021](delivery-plan.md#feature-close) · typecheck + Node browser and service. Interrupt import, change the export destination and make the latest backup unreadable. Compare saved totals, the previous verified copy and a separate restore. Never accept an organization activity report as a Personal backup.

**Evidence to request** · Record counts per operation and row disposition, destination revision, verification state and recovered-copy identity. Exclude source rows, readable files and archive contents. Uncertain output cannot justify pruning a known-good backup.

[Evidence limits](delivery-readiness.md#evidence-limits) · [Full acceptance map](acceptance.md) · [Proposed interactions](contracts/interactions.md) · [Tasks](tasks.md) · [Walkthrough](quickstart.md#fictional-walkthrough)
