## Context

Import, restore and sync can each create duplicates or overwrite a newer version if their destinations are unclear. This proposal covers 2 workflows and 34 source previews. The [index](coverage.md) preserves the original labels and destinations. [Human password vault](../expand-openpass-password-manager/specs/human-password-vault/spec.md) supplies the existing constraints.

## Goals / Non-Goals

Give each mobile decision an entry, a visible result and a safe way back. Preserve the release boundaries in the catalog. This proposal does not activate a platform feature, issue a credential, expand a role or change a stored record.

## Decisions

Use one review of source, destination and differences before committing. Show restoration as an isolated recovered copy by default. Sync handles conflicts independently of backup history. Preserve standalone use without a linked wallet. openWallet retains passkey custody.

### Approved design paths

| Start | Decisions and outcomes in the [acceptance scenarios](specs/mobile-data-portability/spec.md) | Original release guidance |
| --- | --- | --- |
| [P36 Import and export](coverage.md#p36) | Map a migration · Commit a reviewed selection · Choose export protection · Inspect a backup | Keep mapping, duplicate detection, clear export warnings and encrypted backups together. |
| [P37 Automatic backups and sync](coverage.md#p37) | Schedule encrypted backups · Resolve concurrent edits · Restore a chosen backup | Start with supervised sync, conflict handling and manual restore. Add cloud schedules and retention later. |

### Navigation and return

Choose a source, resolve mapping and duplicates, then review exactly what will be written. After saving, return to the import receipt. Backup history opens a protected restore preview. A conflicting sync opens the two versions of one item, with a route back to the pending list.

On return, recheck the account, authority and current record before displaying protected details. An interruption never advances a decision.

- Related paths include [P01 Welcome and onboarding](../define-mobile-onboarding/coverage.md#p01), [P15 History, archive and trash](../define-mobile-organization-and-search/coverage.md#p15), [P31 Emergency Kit](../define-mobile-access-continuity/coverage.md#p31), [P34 Offline Mode](../define-mobile-access-continuity/coverage.md#p34).

### Screen 44 Import and export

**Design approved** · [18 previews](../../../requirements/mobile-design-catalog.md#44-import-and-export) · [Original destinations](coverage.md#p36) · [P36-01 through P36-11](specs/mobile-data-portability/spec.md#requirement-p36-import-and-export)

Open Import & export from Account or continue from initial setup. Choose an authorized source, review local mapping and destination, then confirm only the selected changes. Export and restore are separate decisions.

**Dependencies and limits.** P01 owns first-run setup. Screen 45 owns scheduled copies and recovery into isolation. Passkeys remain in openWallet. A preview format is a proposal for support.

| Decision | Views | Expected outcome |
| --- | --- | --- |
| [Identify a migration source](specs/mobile-data-portability/spec.md#scenario-p36-05-identify-a-migration-source) | Import & export, Migration sources, 1Password, Bitwarden, Browser passwords, CSV file | identify format and supported data before parsing locally. Reject corrupt or mismatched input, distinguish unsupported records and keep raw rows, passkeys and private paths out of logs and notifications. |
| [Check the proposed field mapping](specs/mobile-data-portability/spec.md#scenario-p36-06-check-the-proposed-field-mapping) | Field mapping, Import preview | show the destination vault, masked examples, required mappings and skipped reasons. Let the owner correct a mapping and recompute the preview without writing anything. |
| [Resolve duplicates deliberately](specs/mobile-data-portability/spec.md#scenario-p36-07-resolve-duplicates-deliberately) | Duplicate detection, Compare logins, Review changes | default ambiguous records to skip. Offer a masked comparison and individual permitted choices. Revalidate target revision and authorization before replacing a record. A changed match requires another review. |
| [Reconcile a partial import](specs/mobile-data-portability/spec.md#scenario-p36-08-reconcile-a-partial-import) | Import receipt | account for every reviewed row as added, updated, skipped, failed or unresolved. Identify safe retry targets without repeating confirmed writes. Leave source files untouched and explain external cleanup. |
| [Warn before readable export](specs/mobile-data-portability/spec.md#scenario-p36-09-warn-before-readable-export) | Export options, CSV warning | start with encrypted backup selected. Show the exact scope, file destination and plaintext exposure. Require separate consent and current authorization. Cancel creates no completed file or success receipt. |
| [Verify encrypted output](specs/mobile-data-portability/spec.md#scenario-p36-10-verify-encrypted-output) | Encrypted backup, Backup saved | require backup protection independent of the stored file. Confirm only after output completes and the artifact can be verified. A failed write keeps the last good copy and flags any incomplete output. |
| [Inspect before restoration](specs/mobile-data-portability/spec.md#scenario-p36-11-inspect-before-restoration) | Open a backup, Restore preview | validate its origin, integrity, format and recovery proof before showing authorized differences. Cancellation or invalid proof leaves live data unchanged. Require a separate decision to restore. |

### Screen 45 Automatic backups and sync

**Design approved** · [16 previews](../../../requirements/mobile-design-catalog.md#45-automatic-backups-and-sync) · [Original destinations](coverage.md#p37) · [P37-01 through P37-10](specs/mobile-data-portability/spec.md#requirement-p37-automatic-backups-and-sync)

Review the last verified backup separately from sync activity. Change a schedule, investigate a missed run or choose one historical copy. Restore to an isolated destination first.

**Dependencies and limits.** P36 owns archive inspection and P34 owns pending offline edits. Background execution, destination access and retention limits depend on the selected platform and policy.

| Decision | Views | Expected outcome |
| --- | --- | --- |
| [Plan a backup schedule](specs/mobile-data-portability/spec.md#scenario-p37-04-plan-a-backup-schedule) | Backups & sync, Automatic backups, Schedule | name the vault, time zone, next eligible run and last verified success. Display platform scheduling restrictions. Saving a schedule cannot establish that a backup ran. |
| [Check destination and retention](specs/mobile-data-portability/spec.md#scenario-p37-05-check-destination-and-retention) | Storage destination, Retention, Backup protection | confirm write access and encryption before upload. Keep protection material separate, preview which versions the policy can prune and retain a verified good copy through destination changes. |
| [Recover a missed run](specs/mobile-data-portability/spec.md#scenario-p37-06-recover-a-missed-run) | Missed backup | show why it was missed, the most recent verified copy and a targeted retry. Do not prune after a failed upload or infer current backup from successful sync. |
| [Identify the origin of a change](specs/mobile-data-portability/spec.md#scenario-p37-07-identify-the-origin-of-a-change) | Device sync, Device activity | distinguish each profile, last successful sync, pending edits and failures. Recheck authorization before accepting late device updates. A removed device cannot silently rejoin. |
| [Resolve concurrent edits](specs/mobile-data-portability/spec.md#scenario-p37-08-resolve-concurrent-edits) | Compare changes, Conflict resolved | show masked differences, sources and current revisions. Offer an explicit choice or preservation of both where permitted. Recheck revisions before confirmation and keep both candidates recoverable on cancel or conflict. |
| [Open a historical backup privately](specs/mobile-data-portability/spec.md#scenario-p37-09-open-a-historical-backup-privately) | Backup history, Backup details, Unlock backup | identify source, time, verification and retention status. Require appropriate recovery proof. A corrupt or unavailable copy cannot replace the present vault or unlock another generation. |
| [Isolate recovered content](specs/mobile-data-portability/spec.md#scenario-p37-10-isolate-recovered-content) | Restore preview, Recovered copy | create a separate recovered copy with sync off and original live data unchanged. Keep historical sessions, permissions and trust inactive. Resolve uncertain output before retrying restoration. |

### Shared interaction rules

- Use the existing destination for a reused screen. Keep the calling workflow and back destination. Returning must not repeat a decision or count as consent.
- Keep controls and explanations readable with larger text and a screen reader. Give every icon a name and every color state a text equivalent. Restore focus after a sheet closes.
- Until submission, Back or Cancel leaves confirmed state unchanged. After a lost response, look up the decision before retrying. Show unresolved work separately from success.
- On lock or identity change, dismiss protected views, clear sensitive drafts and ignore late results for the retired context. Keep receipts and notifications free of secrets.

### W2-06 Optional export before deletion

**Design approved in [wave two](../../../requirements/mobile-design-catalog.md#dependencies-for-wave-two).** Offer encrypted Personal export only where the Beta workflow is eligible. Keep deletion independently available when that export is unsupported.

Screen 34 should show “Export Personal” with the eligible destination, or explain why it is unavailable. Open Screen 44 separately. Require an unlocked Personal vault, its current passphrase, policy permission and a fresh revision check. Do not substitute a plaintext file. Offer Retry or Continue without export after an unsuccessful attempt. On return refresh the account and checklist. Require fresh deletion proof later, even when an export succeeded.

**Before qualification.** Require destination confirmation and a verifiable output receipt for the same account and snapshot. The owner must understand that deleting the account cannot retrieve an external copy.

[P36-12 Reject a stale deletion export](specs/mobile-data-portability/spec.md#scenario-p36-12-reject-a-stale-deletion-export) · [P36-13 Return from a verified export](specs/mobile-data-portability/spec.md#scenario-p36-13-return-from-a-verified-export)

### W2-08 Scheduled backups and retention

**Design approved in [wave two](../../../requirements/mobile-design-catalog.md#dependencies-for-wave-two).** Start with schedules off. Default to a daily local-time reminder and 30-day retention when enabled, with manual backup as the fallback.

Screen 45 offers daily or weekly scheduling, a visible time zone and optional charging and network conditions. Offer an eligible local folder first. Cloud destinations are conditional on a verified connector, user-selected account and scoped folder. During background lock queue only a due time, never a secret or readable payload. Run once after an authorized foreground unlock and any required backup proof. Label a reminder-only client accurately. Keep the latest verified copy and every copy marked Keep. Offer 7, 30, 90 or 365 days within the applicable policy.

**Before qualification.** Qualify each destination separately for write, verification, protected cleanup and interrupted return. A destination without safe cleanup may support manual output with a warning. A provider name in the artwork is no support claim.

[P37-11 Coalesce missed backup windows](specs/mobile-data-portability/spec.md#scenario-p37-11-coalesce-missed-backup-windows) · [P37-12 Check retention before pruning](specs/mobile-data-portability/spec.md#scenario-p37-12-check-retention-before-pruning) · [P37-13 Handle a local clock change](specs/mobile-data-portability/spec.md#scenario-p37-13-handle-a-local-clock-change)

### W2-09 Portable backup and isolated restore

**Design approved in [wave two](../../../requirements/mobile-design-catalog.md#dependencies-for-wave-two).** Use Personal backup version 1 with a separate passphrase of at least 16 characters and a private, sync-off restore destination.

A user backup contains eligible current Personal items and supported attachments with their integrity and version information. Show omissions before saving. Exclude historical grants, trust, sessions, kits, passkeys, sharing links, recovery requests, work and shared vaults. Keep the backup passphrase separate. Neither a kit nor a vault unlock substitutes for it. Screen 45 previews “Personal · Recovered” with zero overwrites. Operator database archives, password migration files and system device backups cannot enter this path.

**Before qualification.** Require a reviewed file profile, authenticated integrity and origin checks, bounded file and attachment handling, cross-client round trips and recovery from interrupted output. Preserve the independent [operator restore contract](../expand-openpass-password-manager/specs/human-password-vault/spec.md#requirement-standalone-encrypted-backup-and-controlled-recovery).

[P36-14 Reject the wrong kind of archive](specs/mobile-data-portability/spec.md#scenario-p36-14-reject-the-wrong-kind-of-archive) · [P37-14 Restore into a new private copy](specs/mobile-data-portability/spec.md#scenario-p37-14-restore-into-a-new-private-copy) · [P37-15 Keep restored data out of automatic sync](specs/mobile-data-portability/spec.md#scenario-p37-15-keep-restored-data-out-of-automatic-sync)

### W2-15 Supported files and kit recovery

**Design approved in [wave two](../../../requirements/mobile-design-catalog.md#dependencies-for-wave-two).** Use a versioned, per-client list of accepted formats. Start with local login CSV and verified kit output. Gate provider archives and typed restores separately.

Screen 08 and Screen 44 share the approved CSV profile v1. Accept UTF-8 with a header, comma separators and standard quoted fields, including escaped quotes. Map one login per row with website, username, password and optional title and notes. Permit dropping optional columns after review. Recognize browser and provider CSV by validated mappings. For 1PUX, unencrypted Bitwarden JSON or typed openPass JSON, enable only an explicitly qualified reader and matching version or field layout. Report unsupported entries individually. A kit PDF, its printed equivalent and its QR encode one recovery secret and cannot serve as a migration file or backup.

**Before qualification.** Qualify Android, Windows, Linux and non-Apple browser file pickers, PDF or print output, source profiles, size limits and representative good and rejected files separately. Retain passphrase setup and Start empty. Apple coverage stays deferred. Vendor names do not declare compatibility.

[P36-15 Gate source readers by actual content](specs/mobile-data-portability/spec.md#scenario-p36-15-gate-source-readers-by-actual-content) · [P36-16 Bound a plaintext migration](specs/mobile-data-portability/spec.md#scenario-p36-16-bound-a-plaintext-migration)

#### Eligible files and client limits

These are the approved design rules for Screens 07, 08, 28 and 44–45. Read capability for the current client and version before offering a file action. The existing [Chromium migration record](../expand-openpass-password-manager/parity-checklist.md#standalone-vault-migration-evidence) covers its own typed data and CSV cases only.

| Client or file | Approved design scope | When the check fails |
| --- | --- | --- |
| Android | Use the system picker for a selected file and a separately selected destination. Require a private save or print path for kit output. Pause on background lock and resume from a receipt. | Reselect an inaccessible source or defer. Do not read the downloads folder automatically or activate a kit on a picker callback. |
| Windows and Linux | Check each native client and browser separately. Offer foreground manual export first. Allow scheduling only with a qualified destination and current owner proof. | Offer a manual command in the vault. Keep the last verified output and disclose the incomplete file if cleanup is unknown. |
| Non-Apple browser | Use an explicit file choice. A download alone is an output attempt. A verified-backup badge requires confirmation of the artifact. | Show “Check saved copy” or allow a fresh authorized attempt after reconciling. A page refresh cannot resume a plaintext draft. |
| Apple clients | Keep existing future designs separate from the current platform set. | Do not infer native or browser support from another client. |
| Browser, 1Password, Bitwarden or generic CSV | Apply the approved login CSV v1 mapping above. A source without version metadata needs a recognized header set or explicit field mapping. | Reject an ambiguous structure. Show a correction for malformed rows. Reject unsupported encodings without guessing. |
| 1PUX, Bitwarden JSON or typed openPass JSON | Only an explicitly admitted source profile may read these. Require exact format identification, an approved version or layout and advertised byte, expansion and item limits before processing. Default to unavailable without those declarations. | Never treat an unknown vendor version as compatible. Offer a fresh login CSV export or start empty. Show unsupported records and exclusions, including restricted card fields. |
| Personal backup version 1 | Accept only the W2-09 encrypted user archive, with separate recovery proof and complete verified contents. Reject operator archives, migration JSON and kits here. | Leave the current vault intact. A version mismatch offers a compatible reader or a new backup from the original client. |
| Emergency Kit | Require the active kit ID and generation, readable code or its equivalent QR, and the owner’s independent proof. A saved or printed copy needs explicit confirmation. | Keep the current kit on failed output. Unknown activation requires checking the original ID. A phone needs fresh initial proof before 90 seconds and separate confirmation before the earlier service or ten-minute deadline. |

## Risks / Trade-offs

Loss of a provider or an unreadable backup can look like success. Show the last verified backup, missing runs and per-item results independently.

A separate screen for every entry route would duplicate policy and allow conflicting decisions. The [coverage table](coverage.md) instead keeps route-specific checks alongside the common destination. When only part of a path is available, hide unsupported actions or explain the required capability without implying completion.

## Review before adoption

[Approved Speckit handoff](../../../specs/008-mobile-data-portability/spec.md) · [Dependency order](../../../requirements/mobile-speckit-handoff.md#order) · [Handoff decision](tasks.md#speckit-handoff)

**openPass · P36–P37 · 31 scenarios · Formally adopted by Brett on 2026-12-28 without exclusions**

[Portable migration](../expand-openpass-password-manager/specs/human-password-vault/spec.md#requirement-portable-migration) and [operator recovery](../expand-openpass-password-manager/specs/human-password-vault/spec.md#requirement-standalone-encrypted-backup-and-controlled-recovery) keep their distinct scopes. Apply the [client matrix](#eligible-files-and-client-limits) to M07, M08 and P31 as well. Deletion cannot substitute a readable export or treat a file callback as verification.

Open [P36–P37 in the adoption record](../../../requirements/mobile-spec-adoption.md#p36-p37) for the approved scope and decision. Each row applies to the full linked range. The last column gives an example of evidence to collect later.

| Workflow | Adopted rule | Future check |
| --- | --- | --- |
| [P36 Import and export](coverage.md#p36) · [P36-01…P36-16](specs/mobile-data-portability/spec.md#requirement-p36-import-and-export) | Migration CSV, optional encrypted Personal backup and operator snapshots have different admission rules. M08 uses the same client-specific source list. | Exercise malformed mappings, unsupported archive versions and a changed deletion-export revision. Compare skipped counts and verified output. |
| [P37 Automatic backups and sync](coverage.md#p37) · [P37-01…P37-15](specs/mobile-data-portability/spec.md#requirement-p37-automatic-backups-and-sync) | Scheduling starts off. Successful sync proves no backup. A verified Personal restore starts in an isolated, private copy with sync off. | Miss two windows, change time zones and fail verification. Check one pending opportunity, no premature pruning and zero live overwrites. |

## Implementation handoff review · 2026-12-30

This completes the specification and authority review in task 3.1. The
[acceptance map](../../../specs/008-mobile-data-portability/acceptance.md)
contains 31 distinct P36–P37 cases, with no adopted case excluded. The
[shared interaction rules](#shared-interaction-rules) require labeled controls,
text equivalents, focus restoration, no-write cancellation, reconciliation of
unknown effects and dismissal of protected state after lock or account change.
These are design obligations, not client test results.

| Path | Accessible outcome | Cancellation and uncertain effect | Loss of authorization |
| --- | --- | --- | --- |
| P36 migration and export | P36-06 identifies each mapping error by row without speaking private values; P36-09 and P36-13 distinguish readable output, verified encrypted output and external custody in text. | P36-02 and P36-04 leave live data unchanged on Cancel; P36-08 reconciles every reviewed row after an interrupted import; P36-10 and P36-12 withhold success for an unverified or stale output. | P36-07 and P36-16 recheck target revision and owner authority; P36-12 refuses an export after source, access or destination changes. Unsupported archives never become generic CSV under P36-14 and P36-15. |
| P37 backup and sync | P37-04 names vault, time zone, next due, missed and last verified times at larger text sizes; P37-09 names the selected generation and proof state. | P37-02 and P37-08 preserve both conflicting versions on Cancel; P37-10 and P37-15 reconcile an uncertain restore before retry. P37-12 prunes nothing after failed write, verification or listing. | P37-07 rejects a removed device's late update; P37-11 waits for foreground owner authority; P37-14 keeps recovered data, grants and sessions separate from the live vault. |

The [route inventory](coverage.md) labels P36 Beta and P37 routes Beta or
Future. This review does not promote either path. The
[008 feature plan](../../../specs/008-mobile-data-portability/plan.md)
depends on 004 sign-in, 005 item authority and 006 item navigation. Current
openPass-code main [`c3ac81f`](https://github.com/opensoft/openPass-code/tree/c3ac81fc74636b75d7a1d8fee90a23eded0c23ab)
includes a browser migration reader and separate encrypted backup code. The
[draft 004 source comparison](https://github.com/opensoft/openPass-spec/pull/131)
records bounded browser CSV and typed migration JSON, while provider archives,
native file pickers and phone kit output remain unqualified. Source code and
hosted browser checks do not establish a signed Android file or backup path.

For task 3.2, assign each selected case in the acceptance map to one planned
evidence package: P36-01–08 source identification, mapping, duplicate review
and partial-import reconciliation; P36-09–16 readable export consent, encrypted
output, deletion handoff and file-format refusal; P37-01–08 schedules,
destinations, missed work and concurrent edits; P37-09–15 historical proof,
isolated restore, retention and clock changes. For each ID record the exact
client and build, source and destination, starting authority and revision,
action, observed output or refusal, interruption outcome and redacted receipt.
Keep responsive web, signed Android and release acceptance as separate
evidence. Apple testing is deferred and physical user testing waits for RC1.
openPass migration and backup formats exclude passkey material; passkey custody
stays in openWallet, and Personal remains usable without a wallet.
The delivery owner and client builds are not selected, so task 3.2 remains
open; task 3.3 still requires product and security review.
<!-- deferred-beta:start -->

## Deferred Beta review

**openPass · Beta 05 · Design approved by Brett · Delivery deferred · 2026-12-29**

**Move data without changing the live vault.** Separate file import, encrypted backup, readable migration and live synchronization. A result from one operation cannot authorize another.

Name the source format and supported version before opening a file. Show counts and omissions before importing or exporting. Keep a restored copy isolated until an explicit comparison and a separate confirmed merge.

**Dependencies.** Reuse 004 file eligibility and original-operation receipts, 005 restrictions on sensitive fields and 006 duplicate and revision checks. Keep the approved encrypted path at P36.13 independent of the deferred CSV branch.

**Before wider use.** Require a documented client reader and output matrix, verified destination completion and authoritative revision checks. Keep live sync off for a recovered copy. An interrupted export may leave a partial external file, so never promise its removal.

[Review all 24 combinations](../../../specs/008-mobile-data-portability/deferred-beta.md) · [Joint decisions](../../../requirements/mobile-deferred-beta.md#decisions) · [Source coverage](coverage.md)

The examples refine existing scenarios. They leave the selected clients, acceptance counts and implementation tasks unchanged.

<!-- deferred-beta:end -->
<!-- deferred-future:start -->

## Deferred Future review

**openPass · Future 05 · Design approved by Brett · Delivery deferred · 2026-12-29**

**Encrypted schedules and private restore.** Offer an opt-in schedule only where permitted. Default to off, suggest a daily local reminder and 30 days where policy allows, and label clients limited to reminders.

Separate time due, attempts, verified copies and successful sync. Encrypt before upload. Recheck authority and protection at use. A changed schedule authorizes no deletion. Protect the latest verified generation and every marked copy.

**Dependencies.** Preserve the 004 source identity, 005 material restrictions and 006 duplicate comparison. Keep automatic scheduling and pruning deferred. Follow Screen 45’s private restore route and require compatible versions.

**Before wider use.** Retain the original good copy after every uncertain operation. Withhold removal when listing, output or verification is incomplete. Never restore authority, live data or passkeys through a backup.

[Review all 33 combinations](../../../specs/008-mobile-data-portability/deferred-future.md) · [Joint decisions](../../../requirements/mobile-deferred-future.md#decisions) · [Source coverage](coverage.md)

The examples refine existing scenarios. They leave the selected clients, acceptance counts and implementation tasks unchanged.

<!-- deferred-future:end -->
