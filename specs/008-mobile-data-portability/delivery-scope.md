# 008 · Move and back up Personal

**openPass · Step 05 of 14 · Scope approved by Brett · 2026-12-28 · Design and specification only**

[Scope guide](../../requirements/mobile-delivery-scope.md) · [Approved handoff](delivery-handoff.md) · [Open decisions](delivery-readiness.md#open-decisions) · [Contracts](contracts/interactions.md) · [Task list](tasks.md)

Select the smallest useful portability package in Next. A local browser login CSV reader and a verified protected backup address separate user needs.

**Review boundary** · Name eligible reader and writer versions before claiming compatibility. Keep the card-code exclusion from 005, duplicate comparison from 006 and row reconciliation from 004. No readable export authority.

**Interruption to preserve** · Assign an outcome to every row, keep unresolved counts visible and preserve the last verified copy when output cannot be confirmed.

<a id="proposed-scope"></a>

## Approved scope

Counts are preview and case combinations. Clients overlap. First and Next are separate sets of rows. A limit covers only a restraint, refusal or safe return. Defer keeps the original requirement outside both groups.

| Group | Behavior | Limit | Out | Clients and applicable rows |
| --- | --- | --- | --- | --- |
| First | 0 | 0 | 0 | None |
| Next | 51 | 6 | 0 | Web 57 |
| Defer | 0 | 0 | 57 | None |

[Rows](../../requirements/mobile-delivery-scope/selection.csv) · [Cases](../../requirements/mobile-delivery-scope/cases.csv) · [Task effects](../../requirements/mobile-delivery-scope/tasks.csv) · [Dependencies](../../requirements/mobile-delivery-scope/dependencies.csv) · [Returns](../../requirements/mobile-delivery-scope/returns.csv) · [File comparisons](../../requirements/mobile-delivery-scope/shared-files.csv)

Filter the selection table by case feature `008-mobile-data-portability`. The lists below identify source previews. A preview can occur in several groups because different actions at the same surface have different scope. Use the row ID to identify the exact decision.

## Story decisions

### [US1 · Choose what actually enters Personal](delivery-handoff.md#us1)

Read supported browser login CSV only. Validate actual contents, omit restricted data and count skipped rows. Include manual encrypted backup and inspection. No vendor archive or plaintext export.

| Group | Rows | Source previews |
| --- | --- | --- |
| Next | 46 | P36.1–P36.2, P36.5–P36.13, P36.15–P36.18 |
| Defer | 12 | P36.3–P36.4, P36.13–P36.14 |

**Limits only on the indicated rows** · [P36-12](../../openspec/changes/define-mobile-data-portability/specs/mobile-data-portability/spec.md#scenario-p36-12-reject-a-stale-deletion-export), [P36-13](../../openspec/changes/define-mobile-data-portability/specs/mobile-data-portability/spec.md#scenario-p36-13-return-from-a-verified-export)

**Example** · Next · [P36-01 Map a migration](../../openspec/changes/define-mobile-data-portability/specs/mobile-data-portability/spec.md#scenario-p36-01-map-a-migration) · P36.1 Beta · rule T005, view T006, flow T010, close T021. Narrow the reader to supported browser login CSV. Reject unsupported content and reconcile all reviewed rows.

### [US2 · Keep a verifiable backup history](delivery-handoff.md#us2)

Keep manual verification and restore safeguards on the selected surfaces. Defer automatic schedules, retention, live device sync and merging.

| Group | Rows | Source previews |
| --- | --- | --- |
| Next | 1 | P37.14 |
| Defer | 37 | P37.1–P37.13 |

**Example** · Next · [P37-09 Open a historical backup privately](../../openspec/changes/define-mobile-data-portability/specs/mobile-data-portability/spec.md#scenario-p37-09-open-a-historical-backup-privately) · P37.14 Beta · rule T014, view T013, flow T016, close T021. Select manual protected backup and private restore with sync off. Require separate verification of the artifact.

### [US3 · Restore without overwriting live data](delivery-handoff.md#us3)

Restore to an isolated private copy with sync off. Reconcile the original receipt before any retry and restore no memberships.

| Group | Rows | Source previews |
| --- | --- | --- |
| Next | 10 | P37.14–P37.16 |
| Defer | 8 | P37.8–P37.13 |

**Example** · Next · [P37-03 Restore a chosen backup](../../openspec/changes/define-mobile-data-portability/specs/mobile-data-portability/spec.md#scenario-p37-03-restore-a-chosen-backup) · P37.14 Beta · rule T018, view T019, flow T020, close T021. Select manual protected backup and private restore with sync off. Require separate verification of the artifact.

## Dependencies

The labels compare the original producer and receiving examples across all their routes. The second comparison includes First and Next. Even a paired example still requires evidence.

| From | Examples | First | Through Next | Consequence |
| --- | --- | --- | --- | --- |
| 004 | M08-07 → P36-08 | Absent | Paired | In Next share one import receipt between setup and portability. Retain an unresolved row across interruption. |
| 005 | P08-12 → P36-06 | Absent | Limit | Use the Next exclusion for forbidden fields at mapping. Do not claim that a payment editor or checkout is selected. |
| 006 | P15-05 → P36-07 | Absent | Paired | Compare the original head before choosing an update. If it changed, require a fresh duplicate decision. |

**Later consumers** · 009 via P36-12, 010 via P36-14. Only a matching confirmed result can satisfy the receiving check.

## Task impact

The selected rows touch the tasks below. A task can contain out-of-scope work. Include only the named branches and their safeguards. Preserve the approved task order and review any gap before implementation. A close task is a regression obligation.

| Group | Task references | Affected |
| --- | --- | --- |
| First | — | 0 |
| Next additions and repeats | T001–T011, T013–T014, T016–T021 | 19 |
| Outside both | T012, T015 | 2 |

**Reconcile before use** · The nearest local tasks are comparison points. They do not replace a required input. Confirm a narrower check for each gap or hold the affected result. A missing partner cannot run in parallel.

| Scope | At | Outside scope | Nearest local tasks | File to compare or action |
| --- | --- | --- | --- | --- |
| Through Next | T013 | 008/T012 | 008/T011 | Check omitted input |
| Through Next | T014 | 008/T012 | 008/T011 008/T013 | Check omitted input |
| Through Next | T016 | 008/T015 | 008/T014 | Check omitted input |

## Decision status

Brett approved this scope on 2026-12-28 as part of [DS01–DS06](../../requirements/mobile-delivery-scope.md#approved-decisions) for design and specification only. No person, build or delivery revision is assigned. [3.1](../../openspec/changes/define-mobile-data-portability/tasks.md), [3.2](../../openspec/changes/define-mobile-data-portability/tasks.md), [3.3](../../openspec/changes/define-mobile-data-portability/tasks.md) remain open. Keep the [decision template](../../requirements/mobile-delivery-handoff/record.md) blank until a separate authorized review. Implementation, product testing and release remain on hold.
