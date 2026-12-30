# Feature Specification — Move and back up Personal

**openPass · P36–P37 · 2 requirements · 31 scenarios**

**Handoff approved by Brett** · 2026-12-28 · Provisional feature `008-mobile-data-portability` · Design and specification only

**Input** · Adopted `define-mobile-data-portability` requirements. Import, backup and conflict review depend on the destination vault, permitted fields and revision history.

[Adoption](../../requirements/mobile-spec-adoption.md#p36-p37) · [OpenSpec](../../openspec/changes/define-mobile-data-portability/proposal.md) · [Design](../../openspec/changes/define-mobile-data-portability/design.md#review-before-adoption) · [Original routes](../../openspec/changes/define-mobile-data-portability/coverage.md) · [Dependency order](../../requirements/mobile-speckit-handoff.md#order) · [Planned checks](acceptance.md) · [Quality checklist](checklists/requirements.md)

## User Scenarios & Testing

Story priorities describe the order of review within this feature. The original release suggestions and all adopted scenarios still apply.

### User Story 1 - Choose what actually enters Personal (Priority P1)

An owner switching managers wants to review each duplicate and leave uncertain rows untouched.

**Why this priority** · A misleading file name or ambiguous replacement can corrupt the current vault.

**Independent test** · Compare a supported CSV containing duplicates with an unsupported archive bearing a familiar extension.

**Acceptance scenarios** · [FR-001](acceptance.md#fr-001)

1. **Given** a duplicate with no clear match, **when** the owner confirms the reviewed selection, **then** the ambiguous replacement is skipped and reported. [P36-02](../../openspec/changes/define-mobile-data-portability/specs/mobile-data-portability/spec.md#scenario-p36-02-commit-a-reviewed-selection)
2. **Given** an unsupported file layout, **when** the owner chooses the file, **then** the client offers a supported alternative before any write. [P36-15](../../openspec/changes/define-mobile-data-portability/specs/mobile-data-portability/spec.md#scenario-p36-15-gate-source-readers-by-actual-content)

### User Story 2 - Keep a verifiable backup history (Priority P2)

An owner wants to tell a scheduled reminder from a usable backup.

**Why this priority** · A missed window or incomplete output must never look like a safe recovery point.

**Independent test** · Miss two windows on a locked phone. Resume with authority and simulate a destination that cannot verify the new copy.

**Acceptance scenarios** · [FR-002](acceptance.md#fr-002)

1. **Given** two missed windows, **when** the owner returns, **then** one pending opportunity remains alongside the last verified backup. [P37-11](../../openspec/changes/define-mobile-data-portability/specs/mobile-data-portability/spec.md#scenario-p37-11-coalesce-missed-backup-windows)
2. **Given** a failed verification, **when** the retention review runs, **then** no copies are pruned. [P37-12](../../openspec/changes/define-mobile-data-portability/specs/mobile-data-portability/spec.md#scenario-p37-12-check-retention-before-pruning)

### User Story 3 - Restore without overwriting live data (Priority P3)

An owner wants to recover selected items while another phone holds newer versions.

**Why this priority** · Restoring a file must preserve the opportunity to compare before merging.

**Independent test** · Select a verified backup, restore a subset and inspect both the active vault and the new destination.

**Acceptance scenarios** · [FR-002](acceptance.md#fr-002)

1. **Given** a verified backup, **when** the owner confirms the selected records, **then** one isolated private copy appears with sync off. [P37-14](../../openspec/changes/define-mobile-data-portability/specs/mobile-data-portability/spec.md#scenario-p37-14-restore-into-a-new-private-copy)
2. **Given** newer live records, **when** the owner opens the recovered copy, **then** an independent comparison precedes any merge. [P37-15](../../openspec/changes/define-mobile-data-portability/specs/mobile-data-portability/spec.md#scenario-p37-15-keep-restored-data-out-of-automatic-sync)

### Edge Cases

- The file name alone cannot establish eligibility. Present malformed rows privately and exclude passkeys, restricted fields and unsupported records.
- A destination change or failed verification preserves the last good backup. Keep protected copies and do no pruning on a failed listing.
- A time-zone change cannot duplicate a scheduled run or shorten retention. A missed opportunity carries no secret material.

## Requirements

### Functional Requirements

Each requirement includes every condition and exception in its linked OpenSpec scenarios. The examples above illustrate a subset.

**FR-001** · [P36 Import and export](../../openspec/changes/define-mobile-data-portability/specs/mobile-data-portability/spec.md#requirement-p36-import-and-export) · [16 checks](acceptance.md#fr-001)

openPass must offer a local import review and clearly distinguish readable exports from encrypted backups.

**FR-002** · [P37 Automatic backups and sync](../../openspec/changes/define-mobile-data-portability/specs/mobile-data-portability/spec.md#requirement-p37-automatic-backups-and-sync) · [15 checks](acceptance.md#fr-002)

openPass must show backup freshness independently of sync status and protect newer changes during restoration.

### Decision rules

- Login CSV v1 needs a clear website, username and password mapping. Readable export requires fresh vault passphrase proof and explicit consent to exposure. [P36-06](../../openspec/changes/define-mobile-data-portability/specs/mobile-data-portability/spec.md#scenario-p36-06-check-the-proposed-field-mapping) · [P36-16](../../openspec/changes/define-mobile-data-portability/specs/mobile-data-portability/spec.md#scenario-p36-16-bound-a-plaintext-migration)
- Offer permitted retention periods of 7, 30, 90 or 365 days. Preserve the latest verified copy, protected copies and prior destinations. [P37-05](../../openspec/changes/define-mobile-data-portability/specs/mobile-data-portability/spec.md#scenario-p37-05-check-destination-and-retention) · [P37-12](../../openspec/changes/define-mobile-data-portability/specs/mobile-data-portability/spec.md#scenario-p37-12-check-retention-before-pruning)
- [A02](../../requirements/mobile-speckit-convergence.md#a02) · Recognize a pending onboarding import in Settings by its original operation, reviewed row identities, destination and review version.
- [A06](../../requirements/mobile-speckit-convergence.md#a06) · Apply current registration, travel restrictions and permissions before comparing or uploading queued work. A travel exclusion overrides ordinary conflict preservation.

### Key Entities

- **Migration selection** · a recognized source and a reviewed set of field mappings, additions and replacements.
- **Personal backup** · an independently protected copy of eligible current records with a verified destination and retention decision.
- **Recovered copy** · an isolated private vault that can be compared with current data before any separate merge.

## Success Criteria

### Measurable Outcomes

- **SC-001** · Each reviewed row has one outcome. Added, updated, skipped, failed and unresolved counts sum to the reviewed total. Saved equals added plus updated. Completion requires zero unresolved rows. Unsupported files produce zero writes.
- **SC-002** · Two missed windows leave one pending opportunity. Unverified output never displaces the last verified backup.
- **SC-003** · One successful restore produces one private copy, zero overwritten live records and zero restored grants.

## Assumptions

**Prior specifications** · [004-mobile-onboarding](../004-mobile-onboarding/spec.md) · [005-mobile-vault-items](../005-mobile-vault-items/spec.md) · [006-mobile-organization-and-search](../006-mobile-organization-and-search/spec.md)

M08 and P36 share the client and format list. Personal backup version 1 requires a separate passphrase of at least 16 characters. A kit or operator archive cannot substitute.

Scheduling starts off. Where available, suggest daily local time and 30 days of retention. P27 may offer a verified encrypted export, never plaintext as a substitute. P31 owns recovery kit output.

**Scope** · These are target behaviors. Provider availability, platform qualification, implementation and release require separate evidence and authorization.

**Adopted decisions** · [W2-06](../../openspec/changes/define-mobile-data-portability/design.md#w2-06-optional-export-before-deletion) · [W2-08](../../openspec/changes/define-mobile-data-portability/design.md#w2-08-scheduled-backups-and-retention) · [W2-09](../../openspec/changes/define-mobile-data-portability/design.md#w2-09-portable-backup-and-isolated-restore) · [W2-15](../../openspec/changes/define-mobile-data-portability/design.md#w2-15-supported-files-and-kit-recovery)
