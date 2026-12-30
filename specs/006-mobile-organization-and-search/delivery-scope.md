# 006 · Find, organize and recover items

**openPass · Step 03 of 14 · Scope approved by Brett · 2026-12-28 · Design and specification only**

[Scope guide](../../requirements/mobile-delivery-scope.md) · [Approved handoff](delivery-handoff.md) · [Open decisions](delivery-readiness.md#open-decisions) · [Contracts](contracts/interactions.md) · [Task list](tasks.md)

Make saved logins findable and recoverable without retaining a secret in a shortcut. Keep destructive choices separate from opening a result.

**Review boundary** · Recheck item authority, stable identity and the current revision. Search does not establish permission to move an item, reveal a code or restore history.

**Interruption to preserve** · Remove the source grant while a result is open. Retire the result and require a fresh comparison if the head changed.

<a id="proposed-scope"></a>

## Approved scope

Counts are preview and case combinations. Clients overlap. First and Next are separate sets of rows. A limit covers only a restraint, refusal or safe return. Defer keeps the original requirement outside both groups.

| Group | Behavior | Limit | Out | Clients and applicable rows |
| --- | --- | --- | --- | --- |
| First | 27 | 0 | 0 | Web 27 |
| Next | 65 | 0 | 0 | Web 65 |
| Defer | 0 | 0 | 12 | None |

[Rows](../../requirements/mobile-delivery-scope/selection.csv) · [Cases](../../requirements/mobile-delivery-scope/cases.csv) · [Task effects](../../requirements/mobile-delivery-scope/tasks.csv) · [Dependencies](../../requirements/mobile-delivery-scope/dependencies.csv) · [Returns](../../requirements/mobile-delivery-scope/returns.csv) · [File comparisons](../../requirements/mobile-delivery-scope/shared-files.csv)

Filter the selection table by case feature `006-mobile-organization-and-search`. The lists below identify source previews. A preview can occur in several groups because different actions at the same surface have different scope. Use the row ID to identify the exact decision.

## Story decisions

### [US1 · Find the same item in several views](delivery-handoff.md#us1)

First covers ordinary search and eligible shortcuts. Add manual collection moves in Next. Future smart rules stay out.

| Group | Rows | Source previews |
| --- | --- | --- |
| First | 18 | P16.1–P16.9 |
| Next | 12 | P11.1 |
| Defer | 12 | P12.1 |

**Example** · First · [P16-01 Choose scope](../../openspec/changes/define-mobile-organization-and-search/specs/mobile-organization-and-search/spec.md#scenario-p16-01-choose-scope) · P16.1 MVP · rule T008, view T006, flow T009, close T021. Search current items, recheck shortcuts and clear results on loss of access.

### [US2 · Use the code for the right login](delivery-handoff.md#us2)

Bring the P14.1 shortcut forward only with the Next code list. Require confirmed enrollment before counting a code. No inferred support from the MVP home surface.

| Group | Rows | Source previews |
| --- | --- | --- |
| Next | 42 | P13.1–P13.4 · P14.1–P14.3 |

**Example** · Next · [P13-01 Pair the right account](../../openspec/changes/define-mobile-organization-and-search/specs/mobile-organization-and-search/spec.md#scenario-p13-01-pair-the-right-account) · P13.1 Beta · rule T011, view T012, flow T015, close T021. Add confirmed codes and recovery material together. The home shortcut alone cannot enable code use.

### [US3 · Recover the right version](delivery-handoff.md#us3)

First covers trash, restoration from trash and a separate permanent removal receipt. Next adds archive and revision recovery. A quick return cannot authorize a restore.

| Group | Rows | Source previews |
| --- | --- | --- |
| First | 9 | P15.6–P15.10 |
| Next | 11 | P15.1–P15.5, P15.10 |

**Example** · First · [P15-03 Recover from trash](../../openspec/changes/define-mobile-organization-and-search/specs/mobile-organization-and-search/spec.md#scenario-p15-03-recover-from-trash) · P15.6 MVP · rule T019, view T018, flow T020, close T021. Use trash and restore to the authorized source. Permanent removal needs a separate confirmed receipt.

## Dependencies

The labels compare the original producer and receiving examples across all their routes. The second comparison includes First and Next. Even a paired example still requires evidence.

| From | Examples | First | Through Next | Consequence |
| --- | --- | --- | --- | --- |
| 004 | M10-11 → P16-08 | Paired | Paired | Use the same lock event to retire search and the original vault view. |
| 005 | P04-08 → P15-06 | Absent | Paired | First may search the current login. Leave collection moves and version restoration unproved until the Next comparison. |

**Later consumers** · 008 via P15-05, 012 via P13-02. Only a matching confirmed result can satisfy the receiving check.

## Task impact

The selected rows touch the tasks below. A task can contain out-of-scope work. Include only the named branches and their safeguards. Preserve the approved task order and review any gap before implementation. A close task is a regression obligation.

| Group | Task references | Affected |
| --- | --- | --- |
| First | T001–T004, T006, T008–T009, T016, T018–T021 | 12 |
| Next additions and repeats | T001–T006, T009–T021 | 19 |
| Outside both | T007 | 1 |

**Reconcile before use** · The nearest local tasks are comparison points. They do not replace a required input. Confirm a narrower check for each gap or hold the affected result. A missing partner cannot run in parallel.

| Scope | At | Outside scope | Nearest local tasks | File to compare or action |
| --- | --- | --- | --- | --- |
| First | T002 | 005/T018 | 006/T001 | 005/T010 → store.ts |
| First | T006 | 006/T005 | 006/T004 | Check omitted input |
| First | T008 | 006/T007 | 006/T004 006/T006 | Check omitted input |
| First | T009 | 005/T020 | 006/T008 | 005/T011 → server.ts |
| First | T016 | 006/T015 | 006/T009 | Check omitted input |
| First | T018 | 006/T017 | 006/T016 | Check omitted input |
| First | T019 | 006/T017 | 006/T016 006/T018 | Check omitted input |
| First | T020 | File order only | 006/T019 | 005/T021 → item-controls.mjs |
| Through Next | T002 | 005/T018 | 006/T001 | 005/T014 → store.ts |
| Through Next | T008 | 006/T007 | 006/T005 006/T006 | Check omitted input |

## Decision status

Brett approved this scope on 2026-12-28 as part of [DS01–DS06](../../requirements/mobile-delivery-scope.md#approved-decisions) for design and specification only. No person, build or delivery revision is assigned. [3.1](../../openspec/changes/define-mobile-organization-and-search/tasks.md), [3.2](../../openspec/changes/define-mobile-organization-and-search/tasks.md), [3.3](../../openspec/changes/define-mobile-organization-and-search/tasks.md) remain open. Keep the [decision template](../../requirements/mobile-delivery-handoff/record.md) blank until a separate authorized review. Implementation, product testing and release remain on hold.
