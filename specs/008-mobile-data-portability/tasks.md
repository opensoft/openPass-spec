---
description: "Proposed implementation tasks for 008-mobile-data-portability"
---

# Tasks — Move and back up Personal

**openPass · 008-mobile-data-portability · P36–P37 · 05 of 14**

**Task list approved by Brett** · 2026-12-28 · Design and specification only. Every checkbox is future work.

[Combined review](../../requirements/mobile-speckit-tasks.md) · [Specification](spec.md) · [Plan](plan.md) · [Research](research.md) · [Data model](data-model.md) · [Interaction contracts](contracts/interactions.md) · [Quickstart](quickstart.md) · [Acceptance](acceptance.md)

## Scope and conventions

**Prerequisites** · [004-mobile-onboarding](../004-mobile-onboarding/tasks.md) · [005-mobile-vault-items](../005-mobile-vault-items/tasks.md) · [006-mobile-organization-and-search](../006-mobile-organization-and-search/tasks.md). See [dependency evidence](research.md#evidence-and-dependencies) for handling unavailable inputs.

Target the Node 24 and TypeScript vault baseline in [Research](research.md#evidence-and-dependencies). Reconcile the named modules with the selected delivery checkout first. Use isolated fixtures for browser and service checks. A native build and simulated browser flow cannot establish physical Android behavior.

Paths in each task are relative to the future code leg. New paths and checks are proposed. Include the named behavioral checks with the change, using disposable inputs and the linked expected outcomes. A missing check, skipped case or unavailable dependency leaves the corresponding evidence open. No verification command below runs during document review.

Each task has a local ID, an optional parallel marker `[P]`, a story label where applicable and a build tier. `[O]` covers new interfaces, security or cross-module decisions. `[S]` covers bounded work under an existing contract. New interfaces and protected data handling in this set require the higher tier. Read a case range inclusively in the [acceptance map](acceptance.md). All conditions in the linked OpenSpec scenario apply.

[R06](../../requirements/mobile-speckit-readiness.md#r06) · Follow the [shared file order](../../requirements/mobile-speckit-readiness.md#file-ownership). Only the declared within-story pairs may overlap. Record each scenario and applicable branch separately with feature, task, revision, expected and observed disposition, and missing evidence. Keep blocked, skipped and unknown outcomes distinct. Use redacted disposable fixtures.

## Phase 1 — Setup

Establish the [research decisions](research.md#decisions) against the [proposed sequence](plan.md#proposed-delivery-sequence).

- [ ] T001 [O] Bind setup and later import to the same versioned capability list. Separate login readers, encrypted Personal backup, recovery material and operator archives. Refuse unsupported versions before allocating destination writes. — files: `src/human-vault/web/migration.mjs`, `src/human-vault/mobile/data-portability/file-profile.ts`, `tests/acceptance/mobile/data-portability/setup.test.ts` — verify: `node --test tests/acceptance/mobile/data-portability/setup.test.ts`

## Phase 2 — Foundational prerequisites

Complete this phase before any story.

- [ ] T002 [O] Freeze the authorized revision, field permissions, reader or writer and destination. Enforce the selected profile’s bounds, abort on changed inputs and expose unverified external output without claiming cleanup. — files: `src/human-vault/mobile/data-portability/snapshot.ts`, `src/human-vault/web/crypto.mjs`, `tests/acceptance/mobile/data-portability/foundation.test.ts` — verify: `node --test tests/acceptance/mobile/data-portability/foundation.test.ts`

**Checkpoint** · Disable only the unqualified reader, writer or schedule. Retain known-good archives and identify partial external files without claiming cleanup.

## Phase 3 — User Story 1 · Choose what actually enters Personal (P1)

**Goal** · An owner switching managers wants to review each duplicate and leave uncertain rows untouched.

**Independent test** · Compare a supported CSV containing duplicates with an unsupported archive bearing a familiar extension.

[FR-001](contracts/interactions.md#fr-001) · [SC-001](quickstart.md#1-choose-what-actually-enters-personal) · 16 primary cases

- [ ] T003 [US1] [O] Implement the Migration selection record and validate its transitions. Replace the source after confirming its mappings and check the documented outcome. Bind the following fields to [data-model.md](data-model.md#migration-selection) · [Migration selection.profile version](data-model.md#migration-selection), [Migration selection.source classification](data-model.md#migration-selection), [Migration selection.mapping](data-model.md#migration-selection), [Migration selection.reviewed rows](data-model.md#migration-selection), [Migration selection.destination revision](data-model.md#migration-selection). — files: `src/human-vault/mobile/data-portability/migration-selection.ts`, `tests/acceptance/mobile/data-portability/us1-records.test.ts` — verify: `node --test tests/acceptance/mobile/data-portability/us1-records.test.ts`
- [ ] T004 [US1] [O] Implement the Personal backup record and validate its transitions. Interrupt the destination verification after publication begins and check the documented outcome. Bind the following fields to [data-model.md](data-model.md#personal-backup) · [Personal backup.archive version](data-model.md#personal-backup), [Personal backup.snapshot](data-model.md#personal-backup), [Personal backup.destination](data-model.md#personal-backup), [Personal backup.verification outcome](data-model.md#personal-backup), [Personal backup.protection flag](data-model.md#personal-backup), [Personal backup.retention](data-model.md#personal-backup). — files: `src/human-vault/mobile/data-portability/personal-backup.ts`, `tests/acceptance/mobile/data-portability/us1-records.test.ts` — verify: `node --test tests/acceptance/mobile/data-portability/us1-records.test.ts`
- [ ] T005 [P] [US1] [O] Inspect contents locally, validate supported mappings and quoted fields, report malformed input privately and exclude restricted entries and passkey material. Never infer eligibility from an extension. [FR-001](contracts/interactions.md#fr-001) · P36-01, P36-05–P36-07, P36-15. — files: `src/human-vault/web/migration.mjs`, `src/human-vault/mobile/data-portability/source-reader.ts`, `tests/acceptance/mobile/data-portability/us1-rules.test.ts` — verify: `node --test tests/acceptance/mobile/data-portability/us1-rules.test.ts`
- [ ] T006 [P] [US1] [O] Show source classification, duplicate and replacement choices, omissions and readable-export risk. Distinguish encrypted export for account review from ordinary migration. — files: `src/human-vault/web/migration-controls.mjs`, `tests/browser/mobile/data-portability/us1-view.mjs` — verify: `node --test tests/browser/mobile/data-portability/us1-view.mjs`
- [ ] T007 [US1] [O] Commit only reviewed rows to unlocked Personal. Reconcile interrupted work by original row and operation, keep explicit duplicate decisions and distinguish added, updated, skipped, failed and unresolved rows. Count each row once. A pending row prevents completion. Resolve the same row identities and operation when switching between setup and Settings. Recheck the destination revision before retry. [FR-001](contracts/interactions.md#fr-001) · P36-02, P36-08. — files: `src/human-vault/mobile/data-portability/migration-write.ts`, `src/human-vault/store.ts`, `tests/acceptance/mobile/data-portability/us1-rules.test.ts` — verify: `node --test tests/acceptance/mobile/data-portability/us1-rules.test.ts`
- [ ] T008 [US1] [O] Separate fresh proof and exposure consent for readable CSV from the encrypted deletion export. Recheck the snapshot at publication, refuse plaintext fallback and report incomplete output. [FR-001](contracts/interactions.md#fr-001) · P36-03, P36-09–P36-10, P36-12–P36-13, P36-16. — files: `src/human-vault/mobile/data-portability/export.ts`, `src/human-vault/web/crypto.mjs`, `tests/acceptance/mobile/data-portability/us1-rules.test.ts` — verify: `node --test tests/acceptance/mobile/data-portability/us1-rules.test.ts`
- [ ] T009 [US1] [O] Inspect type, supported version, origin and integrity before restore. Route eligible Personal archives to a private preview and reject kit, migration and operator formats. [FR-001](contracts/interactions.md#fr-001) · P36-04, P36-11, P36-14. — files: `src/human-vault/mobile/data-portability/inspect-archive.ts`, `tests/acceptance/mobile/data-portability/us1-rules.test.ts` — verify: `node --test tests/acceptance/mobile/data-portability/us1-rules.test.ts`
- [ ] T010 [US1] [O] Connect setup and later import previews to the same operation. Simulate one lost row response and a changed export destination. Return a verified receipt or explicit cancellation without confirming deletion. Bind the handlers and register only required web assets. — files: `src/human-vault/web/vault.mjs`, `src/human-vault/web/migration.mjs`, `src/human-vault/server.ts`, `tests/browser/mobile/data-portability/us1-flow.mjs` — verify: `node --test tests/browser/mobile/data-portability/us1-flow.mjs`

**Checkpoint** · Each reviewed row has one outcome. Added, updated, skipped, failed and unresolved counts sum to the reviewed total. Saved equals added plus updated. Completion requires zero unresolved rows. Unsupported files produce zero writes. Compare [P36-02](../../openspec/changes/define-mobile-data-portability/specs/mobile-data-portability/spec.md#scenario-p36-02-commit-a-reviewed-selection) and [P36-15](../../openspec/changes/define-mobile-data-portability/specs/mobile-data-portability/spec.md#scenario-p36-15-gate-source-readers-by-actual-content).

## Phase 4 — User Story 2 · Keep a verifiable backup history (P2)

**Goal** · An owner wants to tell a scheduled reminder from a usable backup.

**Independent test** · Miss two windows on a locked phone. Resume with authority and simulate a destination that cannot verify the new copy.

[FR-002](contracts/interactions.md#fr-002) · [SC-002](quickstart.md#2-keep-a-verifiable-backup-history) · 11 primary cases

- [ ] T011 [US2] [O] Implement the Schedule record and validate its transitions. Cross a repeated local slot while the phone is locked and check the documented outcome. Bind the following fields to [data-model.md](data-model.md#schedule) · [Schedule.cadence](data-model.md#schedule), [Schedule.local slot](data-model.md#schedule), [Schedule.zone](data-model.md#schedule), [Schedule.conditions](data-model.md#schedule), [Schedule.last opportunity](data-model.md#schedule), [Schedule.next due](data-model.md#schedule). — files: `src/human-vault/mobile/data-portability/schedule.ts`, `tests/acceptance/mobile/data-portability/us2-records.test.ts` — verify: `node --test tests/acceptance/mobile/data-portability/us2-records.test.ts`
- [ ] T012 [P] [US2] [O] Keep scheduling opt-in. Persist due time only while locked, handle skipped or repeated local slots without duplicate work and check foreground authority before one eligible run. [FR-002](contracts/interactions.md#fr-002) · P37-01, P37-04, P37-06, P37-11, P37-13. — files: `src/human-vault/mobile/data-portability/schedule-run.ts`, `tests/acceptance/mobile/data-portability/us2-rules.test.ts` — verify: `node --test tests/acceptance/mobile/data-portability/us2-rules.test.ts`
- [ ] T013 [P] [US2] [O] Display the next local time and offset, reminder-only capability, chosen folder, protected copies, conflicting revisions and last successful verification separately. — files: `src/human-vault/web/backup-history.mjs`, `tests/browser/mobile/data-portability/us2-view.mjs` — verify: `node --test tests/browser/mobile/data-portability/us2-view.mjs`
- [ ] T014 [US2] [O] Write and verify the separately protected Personal profile independently of operator backups. List and prune only the authorized destination, protecting marked and latest verified copies. Suppress removal on incomplete evidence. [FR-002](contracts/interactions.md#fr-002) · P37-05, P37-09, P37-12. — files: `src/human-vault/mobile/data-portability/retention.ts`, `src/human-vault/mobile/data-portability/personal-archive.ts`, `tests/acceptance/mobile/data-portability/us2-rules.test.ts` — verify: `node --test tests/acceptance/mobile/data-portability/us2-rules.test.ts`
- [ ] T015 [US2] [O] Identify the origin of concurrent edits, compare both revisions and commit the reviewed resolution once. Leave the unresolved branch intact on a lost reply. Apply registration, travel and permission checks first. Remove excluded drafts before any comparison or upload. [FR-002](contracts/interactions.md#fr-002) · P37-02, P37-07–P37-08. — files: `src/human-vault/mobile/data-portability/sync-conflicts.ts`, `src/human-vault/store.ts`, `tests/acceptance/mobile/data-portability/us2-rules.test.ts` — verify: `node --test tests/acceptance/mobile/data-portability/us2-rules.test.ts`
- [ ] T016 [US2] [O] Wire the foreground-authorized run and history refresh. Miss two slots on a locked phone, fail the next listing and prove the last verified backup is preserved. Bind the handlers and register only required web assets. — files: `src/human-vault/web/vault.mjs`, `src/human-vault/web/offline-sync.mjs`, `src/human-vault/server.ts`, `tests/browser/mobile/data-portability/us2-flow.mjs` — verify: `node --test tests/browser/mobile/data-portability/us2-flow.mjs`

**Checkpoint** · Two missed windows leave one pending opportunity. Unverified output never displaces the last verified backup. Compare [P37-11](../../openspec/changes/define-mobile-data-portability/specs/mobile-data-portability/spec.md#scenario-p37-11-coalesce-missed-backup-windows) and [P37-12](../../openspec/changes/define-mobile-data-portability/specs/mobile-data-portability/spec.md#scenario-p37-12-check-retention-before-pruning).

## Phase 5 — User Story 3 · Restore without overwriting live data (P3)

**Goal** · An owner wants to recover selected items while another phone holds newer versions.

**Independent test** · Select a verified backup, restore a subset and inspect both the active vault and the new destination.

[FR-002](contracts/interactions.md#fr-002) · [SC-003](quickstart.md#3-restore-without-overwriting-live-data) · 4 primary cases

- [ ] T017 [US3] [O] Implement the Recovered copy record and validate its transitions. Replay a partially acknowledged private restore and check the documented outcome. Bind the following fields to [data-model.md](data-model.md#recovered-copy) · [Recovered copy.verified source](data-model.md#recovered-copy), [Recovered copy.selected records](data-model.md#recovered-copy), [Recovered copy.new vault ID](data-model.md#recovered-copy), [Recovered copy.sync state](data-model.md#recovered-copy). — files: `src/human-vault/mobile/data-portability/recovered-copy.ts`, `tests/acceptance/mobile/data-portability/us3-records.test.ts` — verify: `node --test tests/acceptance/mobile/data-portability/us3-records.test.ts`
- [ ] T018 [P] [US3] [O] Recheck archive proof and contents, publish a fresh private copy once and exclude historical authority and trust. On interruption reconcile the original destination before allowing another restore. [FR-002](contracts/interactions.md#fr-002) · P37-03, P37-10, P37-14–P37-15. — files: `src/human-vault/mobile/data-portability/restore-copy.ts`, `src/human-vault/store.ts`, `tests/acceptance/mobile/data-portability/us3-rules.test.ts` — verify: `node --test tests/acceptance/mobile/data-portability/us3-rules.test.ts`
- [ ] T019 [P] [US3] [O] Show included records, exclusions and the new private destination with sync disabled. Require a separate comparison before any later merge. — files: `src/human-vault/web/restore-preview.mjs`, `tests/browser/mobile/data-portability/us3-view.mjs` — verify: `node --test tests/browser/mobile/data-portability/us3-view.mjs`
- [ ] T020 [US3] [O] Return to the isolated recovered vault after a partial selection. Verify that the original vault, its grants and live sync queue stay untouched. Bind the handlers and register only required web assets. — files: `src/human-vault/web/vault.mjs`, `src/human-vault/web/vault-picker.mjs`, `src/human-vault/server.ts`, `tests/browser/mobile/data-portability/us3-flow.mjs` — verify: `node --test tests/browser/mobile/data-portability/us3-flow.mjs`

**Checkpoint** · One successful restore produces one private copy, zero overwritten live records and zero restored grants. Compare [P37-14](../../openspec/changes/define-mobile-data-portability/specs/mobile-data-portability/spec.md#scenario-p37-14-restore-into-a-new-private-copy) and [P37-15](../../openspec/changes/define-mobile-data-portability/specs/mobile-data-portability/spec.md#scenario-p37-15-keep-restored-data-out-of-automatic-sync).

## Phase 6 — Polish and cross-cutting concerns

- [ ] T021 [O] Invalidate late picker and timer callbacks. Review omissions, destination changes and accessible recovery instructions across manual import, backup and restore. Keep readable rows and private filenames out of diagnostics. — files: `src/human-vault/web/migration-controls.mjs`, `src/human-vault/web/vault-lock.mjs`, `src/human-vault/web/vault.mjs`, `tests/browser/mobile/data-portability/finish.mjs` — verify: `npm run typecheck && node --test tests/acceptance/mobile/data-portability/*.test.ts tests/browser/mobile/data-portability/*.mjs`

Use the [fictional walkthrough](quickstart.md#fictional-walkthrough) for the combined result. Keep client, version, actual observation and blocked cases separate. Record no sensitive values.

## Dependencies and execution order

Follow the phases in order for delivery. The table identifies the minimum story inputs for an isolated exercise. A fixture may supply those inputs during independent validation. Finish all stories before the last phase.

| Story | Inputs after setup | Task range | Parallel example |
| --- | --- | --- | --- |
| US1 · P1 | Foundation only | T003–T010 | After T004, pair T005 with T006. |
| US2 · P2 | US1 | T011–T016 | After T011, pair T012 with T013. |
| US3 · P3 | US2 | T017–T020 | After T017, pair T018 with T019. |

The first behavior change and the isolated view in each pair use the same approved interaction contract. Build the view with simulated responses. Join both before the next step. Keep tasks sharing a file serial, including changes from other features.

## Acceptance coverage

Each case below has one primary behavior task. The story’s integration task checks the observable result through the caller. Model and view work support the same cases.

| Task | Story | Checks | Adopted scenarios |
| --- | --- | ---: | --- |
| T005 | US1 | 5 | [P36-01](../../openspec/changes/define-mobile-data-portability/specs/mobile-data-portability/spec.md#scenario-p36-01-map-a-migration) · [P36-05](../../openspec/changes/define-mobile-data-portability/specs/mobile-data-portability/spec.md#scenario-p36-05-identify-a-migration-source) · [P36-06](../../openspec/changes/define-mobile-data-portability/specs/mobile-data-portability/spec.md#scenario-p36-06-check-the-proposed-field-mapping) · [P36-07](../../openspec/changes/define-mobile-data-portability/specs/mobile-data-portability/spec.md#scenario-p36-07-resolve-duplicates-deliberately) · [P36-15](../../openspec/changes/define-mobile-data-portability/specs/mobile-data-portability/spec.md#scenario-p36-15-gate-source-readers-by-actual-content) |
| T007 | US1 | 2 | [P36-02](../../openspec/changes/define-mobile-data-portability/specs/mobile-data-portability/spec.md#scenario-p36-02-commit-a-reviewed-selection) · [P36-08](../../openspec/changes/define-mobile-data-portability/specs/mobile-data-portability/spec.md#scenario-p36-08-reconcile-a-partial-import) |
| T008 | US1 | 6 | [P36-03](../../openspec/changes/define-mobile-data-portability/specs/mobile-data-portability/spec.md#scenario-p36-03-choose-export-protection) · [P36-09](../../openspec/changes/define-mobile-data-portability/specs/mobile-data-portability/spec.md#scenario-p36-09-warn-before-readable-export) · [P36-10](../../openspec/changes/define-mobile-data-portability/specs/mobile-data-portability/spec.md#scenario-p36-10-verify-encrypted-output) · [P36-12](../../openspec/changes/define-mobile-data-portability/specs/mobile-data-portability/spec.md#scenario-p36-12-reject-a-stale-deletion-export) · [P36-13](../../openspec/changes/define-mobile-data-portability/specs/mobile-data-portability/spec.md#scenario-p36-13-return-from-a-verified-export) · [P36-16](../../openspec/changes/define-mobile-data-portability/specs/mobile-data-portability/spec.md#scenario-p36-16-bound-a-plaintext-migration) |
| T009 | US1 | 3 | [P36-04](../../openspec/changes/define-mobile-data-portability/specs/mobile-data-portability/spec.md#scenario-p36-04-inspect-a-backup) · [P36-11](../../openspec/changes/define-mobile-data-portability/specs/mobile-data-portability/spec.md#scenario-p36-11-inspect-before-restoration) · [P36-14](../../openspec/changes/define-mobile-data-portability/specs/mobile-data-portability/spec.md#scenario-p36-14-reject-the-wrong-kind-of-archive) |
| T012 | US2 | 5 | [P37-01](../../openspec/changes/define-mobile-data-portability/specs/mobile-data-portability/spec.md#scenario-p37-01-schedule-encrypted-backups) · [P37-04](../../openspec/changes/define-mobile-data-portability/specs/mobile-data-portability/spec.md#scenario-p37-04-plan-a-backup-schedule) · [P37-06](../../openspec/changes/define-mobile-data-portability/specs/mobile-data-portability/spec.md#scenario-p37-06-recover-a-missed-run) · [P37-11](../../openspec/changes/define-mobile-data-portability/specs/mobile-data-portability/spec.md#scenario-p37-11-coalesce-missed-backup-windows) · [P37-13](../../openspec/changes/define-mobile-data-portability/specs/mobile-data-portability/spec.md#scenario-p37-13-handle-a-local-clock-change) |
| T014 | US2 | 3 | [P37-05](../../openspec/changes/define-mobile-data-portability/specs/mobile-data-portability/spec.md#scenario-p37-05-check-destination-and-retention) · [P37-09](../../openspec/changes/define-mobile-data-portability/specs/mobile-data-portability/spec.md#scenario-p37-09-open-a-historical-backup-privately) · [P37-12](../../openspec/changes/define-mobile-data-portability/specs/mobile-data-portability/spec.md#scenario-p37-12-check-retention-before-pruning) |
| T015 | US2 | 3 | [P37-02](../../openspec/changes/define-mobile-data-portability/specs/mobile-data-portability/spec.md#scenario-p37-02-resolve-concurrent-edits) · [P37-07](../../openspec/changes/define-mobile-data-portability/specs/mobile-data-portability/spec.md#scenario-p37-07-identify-the-origin-of-a-change) · [P37-08](../../openspec/changes/define-mobile-data-portability/specs/mobile-data-portability/spec.md#scenario-p37-08-resolve-concurrent-edits) |
| T018 | US3 | 4 | [P37-03](../../openspec/changes/define-mobile-data-portability/specs/mobile-data-portability/spec.md#scenario-p37-03-restore-a-chosen-backup) · [P37-10](../../openspec/changes/define-mobile-data-portability/specs/mobile-data-portability/spec.md#scenario-p37-10-isolate-recovered-content) · [P37-14](../../openspec/changes/define-mobile-data-portability/specs/mobile-data-portability/spec.md#scenario-p37-14-restore-into-a-new-private-copy) · [P37-15](../../openspec/changes/define-mobile-data-portability/specs/mobile-data-portability/spec.md#scenario-p37-15-keep-restored-data-out-of-automatic-sync) |

**Return paths** · [Recheck the 1 reused route](contracts/interactions.md#return-routes) under current permissions before accepting a returned result.

## Implementation strategy

Scheduling starts off. Where available, suggest daily local time and 30 days of retention. P27 may offer a verified encrypted export, never plaintext as a substitute. P31 owns recovery kit output.

**Suggested first increment** · After setup and foundation, finish US1 through T010 and independently demonstrate its checkpoint. Then add one story at a time and repeat the earlier checks. This order leaves the original [release tiers](../../openspec/changes/define-mobile-data-portability/coverage.md) unchanged.

1. Classify the source and bound the reader before building an in-memory preview. Check the confirmed target revision again immediately before a write.
2. Verify a manual encrypted copy and isolated restore before allowing scheduled output. Require a complete listing of the same destination before retention can remove anything.

Approval of this document covers task scope only. Implementation, product qualification and release each need separate authorization.
