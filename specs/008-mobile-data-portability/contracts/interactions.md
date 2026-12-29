# Interaction contracts — Move and back up Personal

**openPass · P36–P37** · [Plan](../plan.md) · [Records](../data-model.md) · [Validation](../quickstart.md) · [Original routes](../../../openspec/changes/define-mobile-data-portability/coverage.md)

## Shared boundary

These are proposed user and service interactions. Existing governed names, versions and authority checks still apply. Do not treat these descriptions as transport schemas.

Bind output to the current Personal revision and destination. Withhold a receipt on an incomplete write. Never substitute readable output for an unavailable encrypted export.

Bind an action to the current actor, scope, selected object, applicable version and originating view. Before a protected effect, check permission and freshness again. A changed context invalidates the review. A lost reply offers a status check against the same operation. Retire a dismissed view before accepting any return.

## FR-001

[P36 Import and export](../../../openspec/changes/define-mobile-data-portability/specs/mobile-data-portability/spec.md#requirement-p36-import-and-export) · [16 planned cases](../acceptance.md#fr-001)

**Request** · Choose migration, readable export or encrypted output after checking client support.

**Permitted result** · Report disjoint added, updated, skipped, failed and unresolved counts for the same reviewed set. Never count a saved subtotal as additional rows. Withhold completion while any row remains unresolved. Readable CSV needs fresh passphrase proof, explicit exposure consent and current reviewed fields only.

**Refusal or interruption** · Reject invalid sources before writes. Report omissions and incomplete external files. A deletion export cannot close the account.

**Dependency cases** · [P36-12](../../../openspec/changes/define-mobile-data-portability/specs/mobile-data-portability/spec.md#scenario-p36-12-reject-a-stale-deletion-export) · [P36-13](../../../openspec/changes/define-mobile-data-portability/specs/mobile-data-portability/spec.md#scenario-p36-13-return-from-a-verified-export) · [P36-14](../../../openspec/changes/define-mobile-data-portability/specs/mobile-data-portability/spec.md#scenario-p36-14-reject-the-wrong-kind-of-archive) · [P36-15](../../../openspec/changes/define-mobile-data-portability/specs/mobile-data-portability/spec.md#scenario-p36-15-gate-source-readers-by-actual-content) · [P36-16](../../../openspec/changes/define-mobile-data-portability/specs/mobile-data-portability/spec.md#scenario-p36-16-bound-a-plaintext-migration)

[A02](../../../requirements/mobile-speckit-convergence.md#a02) · Resolve original row results before retry. Retain confirmed results and request another review for any changed destination revision.

## FR-002

[P37 Automatic backups and sync](../../../openspec/changes/define-mobile-data-portability/specs/mobile-data-portability/spec.md#requirement-p37-automatic-backups-and-sync) · [15 planned cases](../acceptance.md#fr-002)

**Request** · Select a qualified destination, cadence or restore source.

**Permitted result** · Verify the output before retention. Offer permitted 7, 30, 90 or 365 day periods. Restore into Personal · Recovered.

**Refusal or interruption** · Preserve previous copies on failed output or listing. Never prune former destinations or resume sync on restore.

**Dependency cases** · [P37-11](../../../openspec/changes/define-mobile-data-portability/specs/mobile-data-portability/spec.md#scenario-p37-11-coalesce-missed-backup-windows) · [P37-12](../../../openspec/changes/define-mobile-data-portability/specs/mobile-data-portability/spec.md#scenario-p37-12-check-retention-before-pruning) · [P37-13](../../../openspec/changes/define-mobile-data-portability/specs/mobile-data-portability/spec.md#scenario-p37-13-handle-a-local-clock-change) · [P37-14](../../../openspec/changes/define-mobile-data-portability/specs/mobile-data-portability/spec.md#scenario-p37-14-restore-into-a-new-private-copy) · [P37-15](../../../openspec/changes/define-mobile-data-portability/specs/mobile-data-portability/spec.md#scenario-p37-15-keep-restored-data-out-of-automatic-sync)

[A06](../../../requirements/mobile-speckit-convergence.md#a06) · Remove excluded drafts on receipt before offering conflict review. Only permitted encrypted work survives ordinary expiry.

## Return routes

Keep the caller and its selected record separate from the destination. Verify the result on return. Cancelling creates no new authority.

| From | Existing destination | Review before accepting a result |
| --- | --- | --- |
| [P37.15 Restore preview](../../../openspec/changes/define-mobile-data-portability/coverage.md#p37) | [P36.18 Restore preview](../../../openspec/changes/define-mobile-data-portability/coverage.md#p36) | [P37-03](../../../openspec/changes/define-mobile-data-portability/specs/mobile-data-portability/spec.md#scenario-p37-03-restore-a-chosen-backup) · [P37-10](../../../openspec/changes/define-mobile-data-portability/specs/mobile-data-portability/spec.md#scenario-p37-10-isolate-recovered-content) · [P37-14](../../../openspec/changes/define-mobile-data-portability/specs/mobile-data-portability/spec.md#scenario-p37-14-restore-into-a-new-private-copy) · [P37-15](../../../openspec/changes/define-mobile-data-portability/specs/mobile-data-portability/spec.md#scenario-p37-15-keep-restored-data-out-of-automatic-sync) |
