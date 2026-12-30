## 1. Map the mobile designs

- [x] 1.1 Match the 34 [source previews](coverage.md) to their destinations and release suggestions. Check each ID against the design inventory.
- [x] 1.2 Define [31 acceptance scenarios](specs/mobile-data-portability/spec.md) with stable identifiers and observable outcomes. Link each preview to at least one scenario and each scenario to a preview.
- [x] 1.3 Map [Screen 44 Import and export](design.md#screen-44-import-and-export) to 18 original previews and P36-01 through P36-11.
- [x] 1.4 Map [Screen 45 Automatic backups and sync](design.md#screen-45-automatic-backups-and-sync) to 16 original previews and P37-01 through P37-10.

## 2. Review each workflow

- [x] 2.1 Record group C design approval for [Screen 44 Import and export](design.md#screen-44-import-and-export) with [acceptance criteria](specs/mobile-data-portability/spec.md#requirement-p36-import-and-export). The design covers “Identify a migration source” and “Inspect before restoration”.
- [x] 2.2 Record group C design approval for [Screen 45 Automatic backups and sync](design.md#screen-45-automatic-backups-and-sync) with [acceptance criteria](specs/mobile-data-portability/spec.md#requirement-p37-automatic-backups-and-sync). The design covers “Plan a backup schedule” and “Isolate recovered content”.

## Formal specification decision

- [x] Reconcile P36–P37 with the [governing requirements and future checks](design.md#review-before-adoption). Trace all 31 scenarios to the [original routes](coverage.md).
- [x] Record Brett’s formal approval for [P36–P37 in the adoption record](../../../requirements/mobile-spec-adoption.md#p36-p37) on 2026-12-28. All 31 scenarios adopted without exclusions. Scope limited to design and specification.

## Speckit handoff

- [x] Prepare the design-only feature draft [008-mobile-data-portability](../../../specs/008-mobile-data-portability/spec.md) for P36–P37 and link all [31 planned checks](../../../specs/008-mobile-data-portability/acceptance.md) to adopted cases. Review the [specification checklist](../../../specs/008-mobile-data-portability/checklists/requirements.md).
- [x] Record Brett’s approval of the [combined handoff](../../../requirements/mobile-speckit-handoff.md#evidence-and-decision) on 2026-12-28 for `008-mobile-data-portability` without exclusions. Approval covers design and specification only.

## 3. Prepare a separate implementation handoff

- [x] 3.1 Review the [design trade-offs](design.md#risks--trade-offs), the current authority boundary and the release labels. Confirm accessible names, safe cancellation, interrupted responses and loss of authorization in each affected path. See the [P36–P37 implementation handoff review](design.md#implementation-handoff-review--2026-12-30); client and release evidence remain separate.
- [ ] 3.2 Before implementation, recheck the approved scope against current dependencies, name the delivery owner and map every selected scenario to its planned evidence. Keep any exclusions visible.
- [ ] 3.3 Obtain product and security review before starting implementation. Keep build, device and release evidence separate from the specification decision.

## Wave two decisions

- [x] Record design approval for [W2-06 Optional export before deletion](design.md#w2-06-optional-export-before-deletion) with acceptance criteria [P36-12](specs/mobile-data-portability/spec.md#scenario-p36-12-reject-a-stale-deletion-export), [P36-13](specs/mobile-data-portability/spec.md#scenario-p36-13-return-from-a-verified-export).

- [x] Record design approval for [W2-08 Scheduled backups and retention](design.md#w2-08-scheduled-backups-and-retention) with acceptance criteria [P37-11](specs/mobile-data-portability/spec.md#scenario-p37-11-coalesce-missed-backup-windows), [P37-12](specs/mobile-data-portability/spec.md#scenario-p37-12-check-retention-before-pruning), [P37-13](specs/mobile-data-portability/spec.md#scenario-p37-13-handle-a-local-clock-change).

- [x] Record design approval for [W2-09 Portable backup and isolated restore](design.md#w2-09-portable-backup-and-isolated-restore) with acceptance criteria [P36-14](specs/mobile-data-portability/spec.md#scenario-p36-14-reject-the-wrong-kind-of-archive), [P37-14](specs/mobile-data-portability/spec.md#scenario-p37-14-restore-into-a-new-private-copy), [P37-15](specs/mobile-data-portability/spec.md#scenario-p37-15-keep-restored-data-out-of-automatic-sync).

- [x] Record design approval for [W2-15 Supported files and kit recovery](design.md#w2-15-supported-files-and-kit-recovery) with acceptance criteria [P36-15](specs/mobile-data-portability/spec.md#scenario-p36-15-gate-source-readers-by-actual-content), [P36-16](specs/mobile-data-portability/spec.md#scenario-p36-16-bound-a-plaintext-migration).
