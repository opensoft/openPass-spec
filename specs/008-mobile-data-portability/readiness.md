# 008 · Move and back up Personal

**openPass · 5 of 14 · Readiness design approved by Brett · 2026-12-28**

[Combined decision](../../requirements/mobile-speckit-readiness.md) · [Specification](spec.md) · [Plan](plan.md) · [Tasks](tasks.md) · [Acceptance](acceptance.md) · [Review checklist](checklists/readiness.md)

**Assessment** · Needs 004–006. The stories can be reviewed using supplied predecessor evidence. Integration depends on the actual owner results below. Implementation remains deferred.

**Before integration** · Use the same reviewed total in setup and Settings. P36-08, SC-001 and T007 require unresolved rows to stay visible until reconciled.

**Approved decisions** · [R01](../../requirements/mobile-speckit-readiness.md#r01) · [R04](../../requirements/mobile-speckit-readiness.md#r04) · [R06](../../requirements/mobile-speckit-readiness.md#r06)

**Approved clarifications** · [A02](../../requirements/mobile-speckit-convergence.md#a02) · [A06](../../requirements/mobile-speckit-convergence.md#a06)

**Original preview tiers** · 25 Beta · 9 Future

## First bounded scope

Resume the same import from setup and Settings. Use one committed row, one interrupted row, an ambiguous duplicate and an unsupported source. Keep the destination identity and review version fixed until a new review.

Start with T001 and T002, then T003–T010 for US1. Keep T021 as the cross-cutting check after the stories. Use the approved task paths and require a reviewed change for any further revision. The first scope does not promote later tiers.

## Evidence from predecessors

| Required feature | Required input and response to missing evidence |
| --- | --- |
| [004 · Sign in and open Personal](../004-mobile-onboarding/readiness.md) | Use the same Personal identity, unlock and format list as setup. Unsupported clients keep Start empty and manual alternatives. |
| [005 · Save and use private items](../005-mobile-vault-items/readiness.md) | Recompute allowed fields per reviewed record. Suppress restricted fields and reject a stale edit before writing. |
| [006 · Find, organize and recover items](../006-mobile-organization-and-search/readiness.md) | Compare live revisions when classifying duplicates. Do not restore history or merge a conflicting revision silently. |

Separate import, readable export, protected backup and recovery. A recovered vault is isolated from live data and grants. A later travel exclusion supersedes ordinary conflict review.

**If a dependency fails** · Disable only the unqualified reader, writer or schedule. Retain known-good archives and identify partial external files without claiming cleanup.

## Story checkpoints

The two examples per story identify the independent check. The full [acceptance map](tasks.md#acceptance-coverage) remains binding. Only the named pairs have disjoint file scopes within their own story. Each pair waits for its documented predecessor and rejoins before integration.

### US1 · Choose what actually enters Personal

P1 · T003–T010 · 16 primary cases · [FR-001](contracts/interactions.md#fr-001)

**Independent check** · Compare a supported CSV containing duplicates with an unsupported archive bearing a familiar extension. [P36-02](../../openspec/changes/define-mobile-data-portability/specs/mobile-data-portability/spec.md#scenario-p36-02-commit-a-reviewed-selection) → T007 · [P36-15](../../openspec/changes/define-mobile-data-portability/specs/mobile-data-portability/spec.md#scenario-p36-15-gate-source-readers-by-actual-content) → T005

**SC-001** · Each reviewed row has one outcome. Added, updated, skipped, failed and unresolved counts sum to the reviewed total. Saved equals added plus updated. Completion requires zero unresolved rows. Unsupported files produce zero writes.

**Order** · After T004, T005 and T006 may proceed together. Finish with T010.

### US2 · Keep a verifiable backup history

P2 · T011–T016 · 11 primary cases · [FR-002](contracts/interactions.md#fr-002)

**Independent check** · Miss two windows on a locked phone. Resume with authority and simulate a destination that cannot verify the new copy. [P37-11](../../openspec/changes/define-mobile-data-portability/specs/mobile-data-portability/spec.md#scenario-p37-11-coalesce-missed-backup-windows) → T012 · [P37-12](../../openspec/changes/define-mobile-data-portability/specs/mobile-data-portability/spec.md#scenario-p37-12-check-retention-before-pruning) → T014

**SC-002** · Two missed windows leave one pending opportunity. Unverified output never displaces the last verified backup.

**Order** · After T011, T012 and T013 may proceed together. Finish with T016.

### US3 · Restore without overwriting live data

P3 · T017–T020 · 4 primary cases · [FR-002](contracts/interactions.md#fr-002)

**Independent check** · Select a verified backup, restore a subset and inspect both the active vault and the new destination. [P37-14](../../openspec/changes/define-mobile-data-portability/specs/mobile-data-portability/spec.md#scenario-p37-14-restore-into-a-new-private-copy) → T018 · [P37-15](../../openspec/changes/define-mobile-data-portability/specs/mobile-data-portability/spec.md#scenario-p37-15-keep-restored-data-out-of-automatic-sync) → T018

**SC-003** · One successful restore produces one private copy, zero overwritten live records and zero restored grants.

**Order** · After T017, T018 and T019 may proceed together. Finish with T020.

## Evidence boundary

Record counts per operation and row disposition, destination revision, verification state and recovered-copy identity. Exclude source rows, readable files and archive contents. Uncertain output cannot justify pruning a known-good backup.

The [quickstart](quickstart.md) defines the planned walkthrough. Associate future results with the exact revision, scenario, supported client, expected and observed disposition, and any missing evidence. Separate synthetic checks from platform and physical evidence. A pending reply remains unknown until the original owner resolves it.

## File review

Compared with the local openPass code reference `c3ac81fc7463`. Present means a path exists in that snapshot. Proposed means it is absent there. Neither establishes behavior.

**26 source paths** · 9 present · 17 proposed · 9 shared across features. **15 planned test files** · 3 used by several tasks. No listed test path exists in this reference.

The final selector covers the planned filenames on paper. Preserve the individual checks and separate build requirements. No command was run against product code.

| Code-relative source | Reference | Tasks | Feature order |
| --- | --- | --- | --- |
| `src/human-vault/web/migration.mjs` | Present | T001, T005, T010 | 004 → 008 |
| `src/human-vault/mobile/data-portability/file-profile.ts` | Proposed | T001 | 008 |
| `src/human-vault/mobile/data-portability/snapshot.ts` | Proposed | T002 | 008 |
| `src/human-vault/web/crypto.mjs` | Present | T002, T008 | 004 → 006 → 008 → 010 → 013 |
| `src/human-vault/mobile/data-portability/migration-selection.ts` | Proposed | T003 | 008 |
| `src/human-vault/mobile/data-portability/personal-backup.ts` | Proposed | T004 | 008 |
| `src/human-vault/mobile/data-portability/source-reader.ts` | Proposed | T005 | 008 |
| `src/human-vault/web/migration-controls.mjs` | Present | T006, T021 | 004 → 008 |
| `src/human-vault/mobile/data-portability/migration-write.ts` | Proposed | T007 | 008 |
| `src/human-vault/store.ts` | Present | T007, T015, T018 | 004 → 005 → 006 → 007 → 008 → 009 → 010 → 012 |
| `src/human-vault/mobile/data-portability/export.ts` | Proposed | T008 | 008 |
| `src/human-vault/mobile/data-portability/inspect-archive.ts` | Proposed | T009 | 008 |
| `src/human-vault/web/vault.mjs` | Present | T010, T016, T020, T021 | 004 → 005 → 006 → 007 → 008 → 009 → 010 → 011 → 012 → 013 |
| `src/human-vault/server.ts` | Present | T010, T016, T020 | 004 → 005 → 006 → 007 → 008 → 009 → 010 → 011 → 012 → 013 |
| `src/human-vault/mobile/data-portability/schedule.ts` | Proposed | T011 | 008 |
| `src/human-vault/mobile/data-portability/schedule-run.ts` | Proposed | T012 | 008 |
| `src/human-vault/web/backup-history.mjs` | Proposed | T013 | 008 |
| `src/human-vault/mobile/data-portability/retention.ts` | Proposed | T014 | 008 |
| `src/human-vault/mobile/data-portability/personal-archive.ts` | Proposed | T014 | 008 |
| `src/human-vault/mobile/data-portability/sync-conflicts.ts` | Proposed | T015 | 008 |
| `src/human-vault/web/offline-sync.mjs` | Present | T016 | 008 → 010 |
| `src/human-vault/mobile/data-portability/recovered-copy.ts` | Proposed | T017 | 008 |
| `src/human-vault/mobile/data-portability/restore-copy.ts` | Proposed | T018 | 008 |
| `src/human-vault/web/restore-preview.mjs` | Proposed | T019 | 008 |
| `src/human-vault/web/vault-picker.mjs` | Present | T020 | 004 → 006 → 007 → 008 → 010 |
| `src/human-vault/web/vault-lock.mjs` | Present | T021 | 004 → 005 → 006 → 007 → 008 → 009 → 010 → 011 → 012 → 013 |

### Planned test ownership

| Approved test path | Tasks | Primary cases |
| --- | --- | --- |
| `tests/acceptance/mobile/data-portability/setup.test.ts` | T001 | 0 |
| `tests/acceptance/mobile/data-portability/foundation.test.ts` | T002 | 0 |
| `tests/acceptance/mobile/data-portability/us1-records.test.ts` | T003, T004 | 0 |
| `tests/acceptance/mobile/data-portability/us1-rules.test.ts` | T005, T007, T008, T009 | 16 |
| `tests/browser/mobile/data-portability/us1-view.mjs` | T006 | 0 |
| `tests/browser/mobile/data-portability/us1-flow.mjs` | T010 | 0 |
| `tests/acceptance/mobile/data-portability/us2-records.test.ts` | T011 | 0 |
| `tests/acceptance/mobile/data-portability/us2-rules.test.ts` | T012, T014, T015 | 11 |
| `tests/browser/mobile/data-portability/us2-view.mjs` | T013 | 0 |
| `tests/browser/mobile/data-portability/us2-flow.mjs` | T016 | 0 |
| `tests/acceptance/mobile/data-portability/us3-records.test.ts` | T017 | 0 |
| `tests/acceptance/mobile/data-portability/us3-rules.test.ts` | T018 | 4 |
| `tests/browser/mobile/data-portability/us3-view.mjs` | T019 | 0 |
| `tests/browser/mobile/data-portability/us3-flow.mjs` | T020 | 0 |
| `tests/browser/mobile/data-portability/finish.mjs` | T021 | 0 |

A zero identifies supporting work such as a record, view or integration check. It does not waive the linked story outcome. The primary case column counts scenario assignments, not completed tests.
