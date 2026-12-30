## Why

Import, restore and sync can each create duplicates or overwrite a newer version if their destinations are unclear.

## What Changes

- Define **Migration, backups and synchronization** for openPass on mobile. Use one review of source, destination and differences before committing. Show restoration as an isolated recovered copy by default. Sync handles conflicts independently of backup history.
- Map 34 original previews to [observable acceptance criteria](specs/mobile-data-portability/spec.md) in the [workflow index](coverage.md). Preserve each original destination and proposed release.
- Cover [P36 Import and export](coverage.md#p36), [P37 Automatic backups and sync](coverage.md#p37).
- Detail [Screen 44 Import and export](design.md#screen-44-import-and-export) across [18 review states](coverage.md#p36). Open Import & export from Account or continue from initial setup.
- Detail [Screen 45 Automatic backups and sync](design.md#screen-45-automatic-backups-and-sync) across [16 review states](coverage.md#p37). Review the last verified backup separately from sync activity.
- Record [group C design approval](../../../requirements/mobile-design-catalog.md#batch-review) for P36 and P37. Implementation and release require separate decisions.
- Record design approval for [W2-06 Optional export before deletion](design.md#w2-06-optional-export-before-deletion) for P36. Offer encrypted Personal export only where the Beta workflow is eligible. Keep deletion independently available when that export is unsupported.
- Record design approval for [W2-08 Scheduled backups and retention](design.md#w2-08-scheduled-backups-and-retention) for P37. Start with schedules off. Default to a daily local-time reminder and 30-day retention when enabled, with manual backup as the fallback.
- Record design approval for [W2-09 Portable backup and isolated restore](design.md#w2-09-portable-backup-and-isolated-restore) for P36, P37. Use Personal backup version 1 with a separate passphrase of at least 16 characters and a private, sync-off restore destination.
- Record design approval for [W2-15 Supported files and kit recovery](design.md#w2-15-supported-files-and-kit-recovery) for P36. Use a versioned, per-client list of accepted formats. Start with local login CSV and verified kit output. Gate provider archives and typed restores separately.

## Capabilities

### New Capabilities

- `mobile-data-portability` covers P36–P37 in the [mobile design catalog](../../../requirements/mobile-design-catalog.md).

### Modified Capabilities

None. [Human password vault](../expand-openpass-password-manager/specs/human-password-vault/spec.md) remains the governing reference for existing behavior. Preserve standalone use without a linked wallet. openWallet retains passkey custody.

## Impact

**Speckit handoff** · [008-mobile-data-portability](../../../specs/008-mobile-data-portability/spec.md) is the approved feature specification for this change. Its [planned checks](../../../specs/008-mobile-data-portability/acceptance.md) cover all 31 scenarios. Brett approved this handoff on 2026-12-28 for design and specification only.

**Formally adopted · 2026-12-28** · Brett approved all 31 scenarios for [P36–P37 in the adoption record](../../../requirements/mobile-spec-adoption.md#p36-p37) without exclusions. The [authority review and future checks](design.md#review-before-adoption) separate the approved target from implementation and qualification.

This adopted specification defines target behavior for mobile clients and the handoffs in the [design](design.md). It authorizes no runtime, storage, credential, policy or deployment changes. Release labels describe the original design inventory. They do not establish availability or qualification.
