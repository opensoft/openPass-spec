## Purpose

Define how openPass handles migration, backups and synchronization on mobile. Import, restore and sync can each create duplicates or overwrite a newer version if their destinations are unclear.

## ADDED Requirements

### Requirement: P36 Import and export

openPass SHALL offer a local import review and clearly distinguish readable exports from encrypted backups.

#### Scenario: P36-01 Map a migration

- **WHEN** the owner selects a supported 1Password, Bitwarden, browser export or CSV source
- **THEN** openPass SHALL identify the format, map fields to the target types and flag unsupported or malformed records. Keep raw rows private and exclude passkey material from openPass.

#### Scenario: P36-02 Commit a reviewed selection

- **WHEN** the owner compares duplicates and confirms selected additions or updates
- **THEN** openPass SHALL default to skipping ambiguous conflicts, require a choice for each replacement, validate revisions and report saved, skipped and failed counts. Cancellation before confirmation writes nothing.

#### Scenario: P36-03 Choose export protection

- **WHEN** the owner requests a portable copy
- **THEN** openPass SHALL default to encrypted backup, show source and destination and require a separate exposure warning and explicit consent before a permitted plaintext CSV export. Show success only after output completes.

#### Scenario: P36-04 Inspect a backup

- **WHEN** the owner opens an archive
- **THEN** openPass SHALL verify source, integrity and recovery proof before a restore preview. A wrong key, corrupt archive or cancellation leaves the live vault unchanged.

#### Scenario: P36-05 Identify a migration source

- **WHEN** the owner selects a 1Password, Bitwarden, browser or CSV source
- **THEN** openPass SHALL identify format and supported data before parsing locally. Reject corrupt or mismatched input, distinguish unsupported records and keep raw rows, passkeys and private paths out of logs and notifications.
- **AND** The reader SHALL use the same per-client list as M08. It SHALL enable 1PUX, unencrypted Bitwarden JSON or typed openPass JSON only for declared versions or layouts with explicit file, expansion and item limits. A kit, device backup or operator snapshot is ineligible.

#### Scenario: P36-06 Check the proposed field mapping

- **WHEN** a file contains unknown columns, invalid entries or multiple types
- **THEN** openPass SHALL show the destination vault, masked examples, required mappings and skipped reasons. Let the owner correct a mapping and recompute the preview without writing anything.
- **AND** Login CSV v1 SHALL accept UTF-8 with a header, comma separators and standard quoted fields including escaped quotes. Each login requires an unambiguous website, username and password mapping. Title and notes may be omitted after review. The client SHALL report invalid rows individually without exposing their values.
- **AND** The client SHALL identify the affected row and mapping error to assistive technology without announcing the private value.

#### Scenario: P36-07 Resolve duplicates deliberately

- **WHEN** one candidate matches an existing login
- **THEN** openPass SHALL default ambiguous records to skip. Offer a masked comparison and individual permitted choices. Revalidate target revision and authorization before replacing a record. A changed match requires another review.

#### Scenario: P36-08 Reconcile a partial import

- **WHEN** the selected import completes or is interrupted
- **THEN** openPass SHALL account for every reviewed row as added, updated, skipped, failed or unresolved. Identify safe retry targets without repeating confirmed writes. Leave source files untouched and explain external cleanup.

#### Scenario: P36-09 Warn before readable export

- **WHEN** the owner selects an allowed CSV export
- **THEN** openPass SHALL start with encrypted backup selected. Show the exact scope, file destination and plaintext exposure. Require separate consent and current authorization. Cancel creates no completed file or success receipt.

#### Scenario: P36-10 Verify encrypted output

- **WHEN** the owner chooses a protected backup
- **THEN** openPass SHALL require backup protection independent of the stored file. Confirm only after output completes and the artifact can be verified. A failed write keeps the last good copy and flags any incomplete output.
- **AND** Personal backup version 1 SHALL require an independent backup passphrase of at least 16 characters. A kit or vault unlock alone cannot replace it.
- **AND** Before saving, the client SHALL show omissions and include only eligible current Personal items and supported attachments with version and integrity information. It SHALL exclude grants, trust, sessions, kits, passkeys, links, recovery requests, company and shared data.

#### Scenario: P36-11 Inspect before restoration

- **WHEN** the owner selects a backup from this or another device
- **THEN** openPass SHALL validate its origin, integrity, format and recovery proof before showing authorized differences. Cancellation or invalid proof leaves live data unchanged. Require a separate decision to restore.

#### Scenario: P36-12 Reject a stale deletion export

- **WHEN** Personal changes, access ends or the destination changes while creating the encrypted file
- **THEN** openPass SHALL stop publication where possible, identify any incomplete external file and withhold a success receipt. Require a fresh authorized snapshot before retry. Returning to Profile cannot confirm deletion.
- **AND** Before starting from deletion review the client SHALL require unlocked Personal, current vault passphrase proof, policy permission and a fresh revision check. It SHALL offer retry or return without export and SHALL NOT substitute plaintext.

#### Scenario: P36-13 Return from a verified export

- **WHEN** the destination confirms a readable encrypted artifact for the selected revision
- **THEN** openPass SHALL show its time, destination label, included and omitted counts and external custody warning. Return to the refreshed checklist with no passphrase, deletion proof or private path.

#### Scenario: P36-14 Reject the wrong kind of archive

- **WHEN** an owner selects an operator archive, unrecognized version, truncated attachment set or incompatible export
- **THEN** openPass SHALL withhold the content preview, identify an unsupported file or failed verification without exposing content and offer a new file choice. A valid file still requires its own backup passphrase.

#### Scenario: P36-15 Gate source readers by actual content

- **WHEN** a file extension looks correct but its provider version, structure, declared size or encryption is unsupported
- **THEN** openPass SHALL reject the incompatible input before writing, explain the exact supported alternative and return to file selection. Skip unsupported individual entries in otherwise eligible files with counts. Never relabel a provider archive as generic CSV.

#### Scenario: P36-16 Bound a plaintext migration

- **WHEN** a permitted owner chooses the unencrypted CSV option for another password manager
- **THEN** openPass SHALL require fresh vault passphrase proof and explicit exposure consent, include only reviewed current login fields and report omitted cards, private attachments, codes and passkeys. Check the revision again immediately before output.

### Requirement: P37 Automatic backups and sync

openPass SHALL show backup freshness independently of sync status and protect newer changes during restoration.

#### Scenario: P37-01 Schedule encrypted backups

- **WHEN** an owner configures frequency, cloud destination, protection and retention
- **THEN** openPass SHALL show next run and last verified success separately, encrypt before upload and retain the last good copy when a job fails. Report missed backups and avoid pruning on failed uploads.

#### Scenario: P37-02 Resolve concurrent edits

- **WHEN** two devices change the same revision
- **THEN** openPass SHALL display source devices and conflicting fields privately, let the owner choose a revision or preserve both and confirm the result before retry. Cancellation keeps both versions recoverable.

#### Scenario: P37-03 Restore a chosen backup

- **WHEN** the owner selects a dated backup and supplies its independent recovery proof
- **THEN** openPass SHALL show the verified source and differences, restore selected items into an isolated recovered copy after review and keep current data, sessions and authorizations separate. Never revive old grants.

#### Scenario: P37-04 Plan a backup schedule

- **WHEN** the owner enables or reschedules automatic backup
- **THEN** openPass SHALL name the vault, time zone, next eligible run and last verified success. Display platform scheduling restrictions. Saving a schedule cannot establish that a backup ran.
- **AND** Schedules SHALL start off. Enabling SHALL suggest a daily local reminder and 30-day retention within policy, offer daily or weekly timing and show available charging and network conditions. A reminder-only client SHALL say so and offer manual backup.
- **AND** The schedule SHALL distinguish next due, missed and verified times with readable labels that remain available at larger text sizes.

#### Scenario: P37-05 Check destination and retention

- **WHEN** the owner chooses storage, protection and pruning limits
- **THEN** openPass SHALL confirm write access and encryption before upload. Keep protection material separate, preview which versions the policy can prune and retain a verified good copy through destination changes.
- **AND** The client SHALL offer an eligible local folder first. Cloud storage requires a verified connector and an explicitly chosen account and folder. It SHALL offer policy-permitted retention of 7, 30, 90 or 365 days and preserve the latest verified copy and every copy marked Keep.

#### Scenario: P37-06 Recover a missed run

- **WHEN** a scheduled attempt fails or the destination is unreachable
- **THEN** openPass SHALL show why it was missed, the most recent verified copy and a targeted retry. Do not prune after a failed upload or infer current backup from successful sync.

#### Scenario: P37-07 Identify the origin of a change

- **WHEN** the owner reviews device activity
- **THEN** openPass SHALL distinguish each profile, last successful sync, pending edits and failures. Recheck authorization before accepting late device updates. A removed device cannot silently rejoin.

#### Scenario: P37-08 Resolve concurrent edits

- **WHEN** two devices changed the same record
- **THEN** openPass SHALL show masked differences, sources and current revisions. Offer an explicit choice or preservation of both where permitted. Recheck revisions before confirmation and keep both candidates recoverable on cancel or conflict.

#### Scenario: P37-09 Open a historical backup privately

- **WHEN** the owner chooses a specific saved generation
- **THEN** openPass SHALL identify source, time, verification and retention status. Require appropriate recovery proof. A corrupt or unavailable copy cannot replace the present vault or unlock another generation.

#### Scenario: P37-10 Isolate recovered content

- **WHEN** the owner confirms selected items from the P36.18 Restore preview
- **THEN** openPass SHALL create a separate recovered copy with sync off and original live data unchanged. Keep historical sessions, permissions and trust inactive. Resolve uncertain output before retrying restoration.

#### Scenario: P37-11 Coalesce missed backup windows

- **WHEN** two scheduled windows pass while Personal is locked or the system suppresses background work
- **THEN** openPass SHALL show the missed time and last verified backup, queue one pending opportunity and wait for current owner authority and eligible conditions. Never prompt through a lock screen, unlock silently or report success for a reminder.
- **AND** While locked the schedule SHALL queue only the due time. A pending backup SHALL wait for foreground unlock and applicable backup proof before accessing the selected data.

#### Scenario: P37-12 Check retention before pruning

- **WHEN** a new copy verifies after a destination or retention change
- **THEN** openPass SHALL preview only eligible expired copies in the confirmed account and folder. Honor protected copies, restrict removal to the reviewed policy and preserve earlier destinations. When a write, verification or listing fails, prune nothing.

#### Scenario: P37-13 Handle a local clock change

- **WHEN** a scheduled local time is skipped or occurs twice during a time-zone transition
- **THEN** openPass SHALL display the next eligible local time and offset, treat a skipped slot as due at the next valid opportunity and run at most once for a repeated slot. Never shorten retention by changing the displayed zone.

#### Scenario: P37-14 Restore into a new private copy

- **WHEN** the owner verifies a compatible backup and approves a selected set of records
- **THEN** openPass SHALL create one isolated private destination with sync off, report omitted and restored records and keep all live data and authorizations unchanged. Do not inherit endpoint registrations or reactivate removed memberships.

#### Scenario: P37-15 Keep restored data out of automatic sync

- **WHEN** the owner opens a recovered copy while another phone has newer revisions
- **THEN** openPass SHALL leave scheduled backups and the original sync target unchanged. Require an explicit separate comparison and current authorization before any merge. Resolve uncertain restore completion by the original receipt.
