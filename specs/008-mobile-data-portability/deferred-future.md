# 008 · Encrypted schedules and private restore

**openPass · Future 05 · Design approved by Brett · Delivery deferred · 2026-12-29**

[Joint decisions](../../requirements/mobile-deferred-future.md#decisions) · [OpenSpec design](../../openspec/changes/define-mobile-data-portability/design.md#deferred-future-review) · [Requirements](spec.md) · [Plan](plan.md) · [Acceptance](acceptance.md) · [Tasks](tasks.md) · [Scope](delivery-scope.md)

Offer an opt-in schedule only where permitted. Default to off, suggest a daily local reminder and 30 days where policy allows, and label clients limited to reminders.

**Predecessors** · [004](../004-mobile-onboarding/delivery-baseline.md), [005](../005-mobile-vault-items/delivery-baseline.md), [006](../006-mobile-organization-and-search/delivery-baseline.md)

Preserve the 004 source identity, 005 material restrictions and 006 duplicate comparison. Keep automatic scheduling and pruning deferred. Follow Screen 45’s private restore route and require compatible versions.

**What stays separate.** For P37-09 on P37.12 and P37.13 retain US2, T014 and SC-002 from selection and task coverage. The acceptance table also names SC-003. Apply both checks when inspecting a historical generation and entering private restore. Do not reclassify P37.14 or the eight earlier Beta sync rows. Scheduling never authorizes readable export, silent unlock or pruning after failure.

## Screen index

33 deferred combinations · 10 scenarios · 9 source previews. Each review uses fictional inputs. Brett approved the suggested labels and expected outcomes for design and specification only. Every client remains outside delivery for these rows.

| Preview | Suggested label | Rows | Destination |
| --- | --- | ---: | --- |
| [P37.1 · Backups & sync](#screen-p371) | Backups and sync | 2 | P37.1 · openPass |
| [P37.2 · Automatic backups](#screen-p372) | Set up encrypted backups | 3 | P37.2 · openPass |
| [P37.3 · Schedule](#screen-p373) | When to back up | 4 | P37.3 · openPass |
| [P37.4 · Storage destination](#screen-p374) | Choose a backup location | 5 | P37.4 · openPass |
| [P37.5 · Retention](#screen-p375) | Review copies to keep | 4 | P37.5 · openPass |
| [P37.6 · Backup protection](#screen-p376) | Protect this backup | 3 | P37.6 · openPass |
| [P37.7 · Missed backup](#screen-p377) | Review a missed backup | 5 | P37.7 · openPass |
| [P37.12 · Backup history](#screen-p3712) | Choose a saved backup | 4 | P37.12 · openPass |
| [P37.13 · Backup details](#screen-p3713) | Inspect this generation | 3 | P37.13 · openPass |

## How to read the checks

The combination ID links to the adopted scenario and its trigger. Apply the stated outcome on this screen only. The task order in each row is rule, view, flow, then feature close. A second criterion indicates an additional check. It adds no scenario. See the [row register](../../requirements/mobile-deferred-future.csv) for exact source lines and return owners.

**When interrupted.** Retain the original good copy after every uncertain operation. Withhold removal when listing, output or verification is incomplete. Never restore authority, live data or passkeys through a backup. Return focus to the initiating control or a safe heading. Announce changes once in text, without reading protected values. On lost authority, redact the view and discard stale consent. Check the original operation before any retry.

### Screen P37.1

**Backups & sync** · Suggested label “Backups and sync”

Sync and backup get separate status lines. A reminder or a saved plan never turns the backup indicator green.

| Combination and visual | Observable result for this screen | Story and checks | Tasks |
| --- | --- | --- | --- |
| [008-US2-P37-01-P37.1](../../openspec/changes/define-mobile-data-portability/specs/mobile-data-portability/spec.md#scenario-p37-01-schedule-encrypted-backups) · [View](../../requirements/mobile-previews/45-01.png) | Lead with the last verified encrypted copy and a separate next opportunity. Offer manual backup even without a schedule. | US2 · SC-002 · [FR-002](../../specs/008-mobile-data-portability/contracts/interactions.md#fr-002) | T012 · T013 · T016 · T021 |
| [008-US2-P37-04-P37.1](../../openspec/changes/define-mobile-data-portability/specs/mobile-data-portability/spec.md#scenario-p37-04-plan-a-backup-schedule) · [View](../../requirements/mobile-previews/45-01.png) | Start scheduling off. Name the vault and zone alongside the next eligible time and any background restrictions. | US2 · SC-002 · [FR-002](../../specs/008-mobile-data-portability/contracts/interactions.md#fr-002) | T012 · T013 · T016 · T021 |

[Screen index](#screen-index)

### Screen P37.2

**Automatic backups** · Suggested label “Set up encrypted backups”

Leaving setup unsaved keeps the existing plan. If background runs are unsupported, offer a reminder and a manual action only.

| Combination and visual | Observable result for this screen | Story and checks | Tasks |
| --- | --- | --- | --- |
| [008-US2-P37-01-P37.2](../../openspec/changes/define-mobile-data-portability/specs/mobile-data-portability/spec.md#scenario-p37-01-schedule-encrypted-backups) · [View](../../requirements/mobile-previews/45-02.png) | Before enabling show frequency, protected destination, proof requirement and retention together. Mark any missing choice. | US2 · SC-002 · [FR-002](../../specs/008-mobile-data-portability/contracts/interactions.md#fr-002) | T012 · T013 · T016 · T021 |
| [008-US2-P37-04-P37.2](../../openspec/changes/define-mobile-data-portability/specs/mobile-data-portability/spec.md#scenario-p37-04-plan-a-backup-schedule) · [View](../../requirements/mobile-previews/45-02.png) | Suggest daily local reminders and 30 days where allowed. Keep verified success unchanged after saving. | US2 · SC-002 · [FR-002](../../specs/008-mobile-data-portability/contracts/interactions.md#fr-002) | T012 · T013 · T016 · T021 |
| [008-US2-P37-11-P37.2](../../openspec/changes/define-mobile-data-portability/specs/mobile-data-portability/spec.md#scenario-p37-11-coalesce-missed-backup-windows) · [View](../../requirements/mobile-previews/45-02.png) | Two missed windows create one pending opportunity. On a locked phone retain only due time and request nothing. | US2 · SC-002 · [FR-002](../../specs/008-mobile-data-portability/contracts/interactions.md#fr-002) | T012 · T013 · T016 · T021 |

[Screen index](#screen-index)

### Screen P37.3

**Schedule** · Suggested label “When to back up”

Keep due, missed and verified times legible at large text. A change of schedule never starts a run by itself.

| Combination and visual | Observable result for this screen | Story and checks | Tasks |
| --- | --- | --- | --- |
| [008-US2-P37-01-P37.3](../../openspec/changes/define-mobile-data-portability/specs/mobile-data-portability/spec.md#scenario-p37-01-schedule-encrypted-backups) · [View](../../requirements/mobile-previews/45-03.png) | Preview the next eligible window under the selected network and charging requirements. | US2 · SC-002 · [FR-002](../../specs/008-mobile-data-portability/contracts/interactions.md#fr-002) | T012 · T013 · T016 · T021 |
| [008-US2-P37-04-P37.3](../../openspec/changes/define-mobile-data-portability/specs/mobile-data-portability/spec.md#scenario-p37-04-plan-a-backup-schedule) · [View](../../requirements/mobile-previews/45-03.png) | Choose daily or weekly in the named zone. Show local time, offset and reminder-only constraints before saving. | US2 · SC-002 · [FR-002](../../specs/008-mobile-data-portability/contracts/interactions.md#fr-002) | T012 · T013 · T016 · T021 |
| [008-US2-P37-11-P37.3](../../openspec/changes/define-mobile-data-portability/specs/mobile-data-portability/spec.md#scenario-p37-11-coalesce-missed-backup-windows) · [View](../../requirements/mobile-previews/45-03.png) | Show the missed slot and one waiting opportunity. Require foreground unlock and current backup proof before using data. | US2 · SC-002 · [FR-002](../../specs/008-mobile-data-portability/contracts/interactions.md#fr-002) | T012 · T013 · T016 · T021 |
| [008-US2-P37-13-P37.3](../../openspec/changes/define-mobile-data-portability/specs/mobile-data-portability/spec.md#scenario-p37-13-handle-a-local-clock-change) · [View](../../requirements/mobile-previews/45-03.png) | Move a skipped time to the next valid opportunity. For a repeated hour show one due slot with its offset. | US2 · SC-002 · [FR-002](../../specs/008-mobile-data-portability/contracts/interactions.md#fr-002) | T012 · T013 · T016 · T021 |

[Screen index](#screen-index)

### Screen P37.4

**Storage destination** · Suggested label “Choose a backup location”

Prefer an eligible local folder. For cloud storage verify the connector, account and folder. Cancel keeps the previous location and history.

| Combination and visual | Observable result for this screen | Story and checks | Tasks |
| --- | --- | --- | --- |
| [008-US2-P37-01-P37.4](../../openspec/changes/define-mobile-data-portability/specs/mobile-data-portability/spec.md#scenario-p37-01-schedule-encrypted-backups) · [View](../../requirements/mobile-previews/45-04.png) | Show “Encrypted before upload” for a prepared target. Block any fallback to readable output. | US2 · SC-002 · [FR-002](../../specs/008-mobile-data-portability/contracts/interactions.md#fr-002) | T012 · T013 · T016 · T021 |
| [008-US2-P37-05-P37.4](../../openspec/changes/define-mobile-data-portability/specs/mobile-data-portability/spec.md#scenario-p37-05-check-destination-and-retention) · [View](../../requirements/mobile-previews/45-04.png) | Confirm write eligibility and separate protection. Keep the previous verified copy available through a destination change. | US2 · SC-002 · [FR-002](../../specs/008-mobile-data-portability/contracts/interactions.md#fr-002) | T014 · T013 · T016 · T021 |
| [008-US2-P37-11-P37.4](../../openspec/changes/define-mobile-data-portability/specs/mobile-data-portability/spec.md#scenario-p37-11-coalesce-missed-backup-windows) · [View](../../requirements/mobile-previews/45-04.png) | After unlock recheck owner, network and target before resuming the one pending opportunity. | US2 · SC-002 · [FR-002](../../specs/008-mobile-data-portability/contracts/interactions.md#fr-002) | T012 · T013 · T016 · T021 |
| [008-US2-P37-12-P37.4](../../openspec/changes/define-mobile-data-portability/specs/mobile-data-portability/spec.md#scenario-p37-12-check-retention-before-pruning) · [View](../../requirements/mobile-previews/45-04.png) | List eligible expiry candidates in this confirmed folder only. An incomplete listing permits no deletion. | US2 · SC-002 · [FR-002](../../specs/008-mobile-data-portability/contracts/interactions.md#fr-002) | T014 · T013 · T016 · T021 |
| [008-US2-P37-13-P37.4](../../openspec/changes/define-mobile-data-portability/specs/mobile-data-portability/spec.md#scenario-p37-13-handle-a-local-clock-change) · [View](../../requirements/mobile-previews/45-04.png) | Changing the target’s displayed zone changes the time label only. Preserve the due slot and retention age. | US2 · SC-002 · [FR-002](../../specs/008-mobile-data-portability/contracts/interactions.md#fr-002) | T012 · T013 · T016 · T021 |

[Screen index](#screen-index)

### Screen P37.5

**Retention** · Suggested label “Review copies to keep”

Require a complete inventory and a newly verified copy. Never remove a Keep copy, the latest good version or another destination’s files.

| Combination and visual | Observable result for this screen | Story and checks | Tasks |
| --- | --- | --- | --- |
| [008-US2-P37-01-P37.5](../../openspec/changes/define-mobile-data-portability/specs/mobile-data-portability/spec.md#scenario-p37-01-schedule-encrypted-backups) · [View](../../requirements/mobile-previews/45-05.png) | Preview how many protected generations remain under this schedule and separate failed attempts. | US2 · SC-002 · [FR-002](../../specs/008-mobile-data-portability/contracts/interactions.md#fr-002) | T012 · T013 · T016 · T021 |
| [008-US2-P37-05-P37.5](../../openspec/changes/define-mobile-data-portability/specs/mobile-data-portability/spec.md#scenario-p37-05-check-destination-and-retention) · [View](../../requirements/mobile-previews/45-05.png) | Offer 7, 30, 90 or 365 days within policy. Mark protected exceptions beside the expiry preview. | US2 · SC-002 · [FR-002](../../specs/008-mobile-data-portability/contracts/interactions.md#fr-002) | T014 · T013 · T016 · T021 |
| [008-US2-P37-12-P37.5](../../openspec/changes/define-mobile-data-portability/specs/mobile-data-portability/spec.md#scenario-p37-12-check-retention-before-pruning) · [View](../../requirements/mobile-previews/45-05.png) | Recheck every listed candidate against the approved policy and destination. If they changed, show a fresh comparison. | US2 · SC-002 · [FR-002](../../specs/008-mobile-data-portability/contracts/interactions.md#fr-002) | T014 · T013 · T016 · T021 |
| [008-US2-P37-13-P37.5](../../openspec/changes/define-mobile-data-portability/specs/mobile-data-portability/spec.md#scenario-p37-13-handle-a-local-clock-change) · [View](../../requirements/mobile-previews/45-05.png) | Calculate eligibility from actual elapsed age. Changing zones cannot bring deletion forward. | US2 · SC-002 · [FR-002](../../specs/008-mobile-data-portability/contracts/interactions.md#fr-002) | T012 · T013 · T016 · T021 |

[Screen index](#screen-index)

### Screen P37.6

**Backup protection** · Suggested label “Protect this backup”

Do not store proof beside the backup. If protection cannot be verified, keep the plan inactive and the last good copy intact.

| Combination and visual | Observable result for this screen | Story and checks | Tasks |
| --- | --- | --- | --- |
| [008-US2-P37-01-P37.6](../../openspec/changes/define-mobile-data-portability/specs/mobile-data-portability/spec.md#scenario-p37-01-schedule-encrypted-backups) · [View](../../requirements/mobile-previews/45-06.png) | Require independent protection before the encrypted copy can leave this device. | US2 · SC-002 · [FR-002](../../specs/008-mobile-data-portability/contracts/interactions.md#fr-002) | T012 · T013 · T016 · T021 |
| [008-US2-P37-05-P37.6](../../openspec/changes/define-mobile-data-portability/specs/mobile-data-portability/spec.md#scenario-p37-05-check-destination-and-retention) · [View](../../requirements/mobile-previews/45-06.png) | Show the chosen location and a separate recovery requirement. Withhold upload if write access or protection is missing. | US2 · SC-002 · [FR-002](../../specs/008-mobile-data-portability/contracts/interactions.md#fr-002) | T014 · T013 · T016 · T021 |
| [008-US2-P37-12-P37.6](../../openspec/changes/define-mobile-data-portability/specs/mobile-data-portability/spec.md#scenario-p37-12-check-retention-before-pruning) · [View](../../requirements/mobile-previews/45-06.png) | A successful write with failed verification shows “Copy unverified” and leaves every generation intact. | US2 · SC-002 · [FR-002](../../specs/008-mobile-data-portability/contracts/interactions.md#fr-002) | T014 · T013 · T016 · T021 |

[Screen index](#screen-index)

### Screen P37.7

**Missed backup** · Suggested label “Review a missed backup”

Keep failure details private until unlock. Check the original attempt before retry. Never prune on a missed or uncertain run.

| Combination and visual | Observable result for this screen | Story and checks | Tasks |
| --- | --- | --- | --- |
| [008-US2-P37-01-P37.7](../../openspec/changes/define-mobile-data-portability/specs/mobile-data-portability/spec.md#scenario-p37-01-schedule-encrypted-backups) · [View](../../requirements/mobile-previews/45-07.png) | Show the failed stage and last verified success separately from the next scheduled opportunity. | US2 · SC-002 · [FR-002](../../specs/008-mobile-data-portability/contracts/interactions.md#fr-002) | T012 · T013 · T016 · T021 |
| [008-US2-P37-06-P37.7](../../openspec/changes/define-mobile-data-portability/specs/mobile-data-portability/spec.md#scenario-p37-06-recover-a-missed-run) · [View](../../requirements/mobile-previews/45-07.png) | Offer the specific fix, such as reconnecting the selected folder, then retry that backup without inferring success from sync. | US2 · SC-002 · [FR-002](../../specs/008-mobile-data-portability/contracts/interactions.md#fr-002) | T012 · T013 · T016 · T021 |
| [008-US2-P37-11-P37.7](../../openspec/changes/define-mobile-data-portability/specs/mobile-data-portability/spec.md#scenario-p37-11-coalesce-missed-backup-windows) · [View](../../requirements/mobile-previews/45-07.png) | Collapse overdue reminders into one waiting attempt. Resuming requires unlock, proof and current eligible conditions. | US2 · SC-002 · [FR-002](../../specs/008-mobile-data-portability/contracts/interactions.md#fr-002) | T012 · T013 · T016 · T021 |
| [008-US2-P37-12-P37.7](../../openspec/changes/define-mobile-data-portability/specs/mobile-data-portability/spec.md#scenario-p37-12-check-retention-before-pruning) · [View](../../requirements/mobile-previews/45-07.png) | Leave the removal list empty after a failed upload or incomplete listing even if old copies look expired. | US2 · SC-002 · [FR-002](../../specs/008-mobile-data-portability/contracts/interactions.md#fr-002) | T014 · T013 · T016 · T021 |
| [008-US2-P37-13-P37.7](../../openspec/changes/define-mobile-data-portability/specs/mobile-data-portability/spec.md#scenario-p37-13-handle-a-local-clock-change) · [View](../../requirements/mobile-previews/45-07.png) | Show the revised local time after a clock gap. Suppress the second occurrence of an already handled slot. | US2 · SC-002 · [FR-002](../../specs/008-mobile-data-portability/contracts/interactions.md#fr-002) | T012 · T013 · T016 · T021 |

[Screen index](#screen-index)

### Screen P37.12

**Backup history** · Suggested label “Choose a saved backup”

Select by generation and source. A missing, damaged or unsupported copy stays unavailable. No history action replaces the active vault.

| Combination and visual | Observable result for this screen | Story and checks | Tasks |
| --- | --- | --- | --- |
| [008-US2-P37-09-P37.12](../../openspec/changes/define-mobile-data-portability/specs/mobile-data-portability/spec.md#scenario-p37-09-open-a-historical-backup-privately) · [View](../../requirements/mobile-previews/45-12.png) | Show source, date, verification and protection for each generation. Require its own proof before private inspection. | US2 · SC-002 + SC-003 · [FR-002](../../specs/008-mobile-data-portability/contracts/interactions.md#fr-002) | T014 · T013 · T016 · T021 |
| [008-US2-P37-12-P37.12](../../openspec/changes/define-mobile-data-portability/specs/mobile-data-portability/spec.md#scenario-p37-12-check-retention-before-pruning) · [View](../../requirements/mobile-previews/45-12.png) | Distinguish Keep and latest verified from possible removals. Do not infer permission from an expired label. | US2 · SC-002 · [FR-002](../../specs/008-mobile-data-portability/contracts/interactions.md#fr-002) | T014 · T013 · T016 · T021 |
| [008-US3-P37-03-P37.12](../../openspec/changes/define-mobile-data-portability/specs/mobile-data-portability/spec.md#scenario-p37-03-restore-a-chosen-backup) · [View](../../requirements/mobile-previews/45-12.png) | Open differences for the selected generation after proof. Keep live sessions and sharing untouched. | US3 · SC-003 · [FR-002](../../specs/008-mobile-data-portability/contracts/interactions.md#fr-002) | T018 · T019 · T020 · T021 |
| [008-US3-P37-14-P37.12](../../openspec/changes/define-mobile-data-portability/specs/mobile-data-portability/spec.md#scenario-p37-14-restore-into-a-new-private-copy) · [View](../../requirements/mobile-previews/45-12.png) | Preview included and omitted records and a new private destination with sync off before enabling confirmation. | US3 · SC-003 · [FR-002](../../specs/008-mobile-data-portability/contracts/interactions.md#fr-002) | T018 · T019 · T020 · T021 |

[Screen index](#screen-index)

### Screen P37.13

**Backup details** · Suggested label “Inspect this generation”

Bind proof to this generation. On interruption reconcile the original restore before offering another copy. Never silently choose an older backup.

| Combination and visual | Observable result for this screen | Story and checks | Tasks |
| --- | --- | --- | --- |
| [008-US2-P37-09-P37.13](../../openspec/changes/define-mobile-data-portability/specs/mobile-data-portability/spec.md#scenario-p37-09-open-a-historical-backup-privately) · [View](../../requirements/mobile-previews/45-13.png) | Repeat source, time, retention and verification. Stop at a corrupt generation without unlocking its neighbor. | US2 · SC-002 + SC-003 · [FR-002](../../specs/008-mobile-data-portability/contracts/interactions.md#fr-002) | T014 · T013 · T016 · T021 |
| [008-US3-P37-03-P37.13](../../openspec/changes/define-mobile-data-portability/specs/mobile-data-portability/spec.md#scenario-p37-03-restore-a-chosen-backup) · [View](../../requirements/mobile-previews/45-13.png) | Review selected differences and verify independent recovery proof. Confirm only the selected records into isolation. | US3 · SC-003 · [FR-002](../../specs/008-mobile-data-portability/contracts/interactions.md#fr-002) | T018 · T019 · T020 · T021 |
| [008-US3-P37-14-P37.13](../../openspec/changes/define-mobile-data-portability/specs/mobile-data-portability/spec.md#scenario-p37-14-restore-into-a-new-private-copy) · [View](../../requirements/mobile-previews/45-13.png) | Report restored and omitted totals for one new private copy. Keep sync off and omit old grants, registrations and memberships. | US3 · SC-003 · [FR-002](../../specs/008-mobile-data-portability/contracts/interactions.md#fr-002) | T018 · T019 · T020 · T021 |

[Screen index](#screen-index)
