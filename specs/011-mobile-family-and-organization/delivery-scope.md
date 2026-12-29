# 011 · Manage membership, succession and recovery

**openPass · Step 08 of 14 · Scope approved by Brett · 2026-12-28 · Design and specification only**

[Scope guide](../../requirements/mobile-delivery-scope.md) · [Approved handoff](delivery-handoff.md) · [Open decisions](delivery-readiness.md#open-decisions) · [Contracts](contracts/interactions.md) · [Task list](tasks.md)

Limit Next to a household and separately accepted management succession. No household action changes Personal access or vault ownership.

**Review boundary** · Verify named participants, current roles, deadlines and the exact household. Company administrator coverage, assisted recovery and emergency release require separate proof outside this scope.

**Interruption to preserve** · Expire a pending transfer before acceptance. Keep the existing owner and reject the stale response without changing unrelated data.

<a id="proposed-scope"></a>

## Approved scope

Counts are preview and case combinations. Clients overlap. First and Next are separate sets of rows. A limit covers only a restraint, refusal or safe return. Defer keeps the original requirement outside both groups.

| Group | Behavior | Limit | Out | Clients and applicable rows |
| --- | --- | --- | --- | --- |
| First | 0 | 0 | 0 | None |
| Next | 26 | 0 | 0 | Web 26 |
| Defer | 0 | 0 | 112 | None |

[Rows](../../requirements/mobile-delivery-scope/selection.csv) · [Cases](../../requirements/mobile-delivery-scope/cases.csv) · [Task effects](../../requirements/mobile-delivery-scope/tasks.csv) · [Dependencies](../../requirements/mobile-delivery-scope/dependencies.csv) · [Returns](../../requirements/mobile-delivery-scope/returns.csv) · [File comparisons](../../requirements/mobile-delivery-scope/shared-files.csv)

Filter the selection table by case feature `011-mobile-family-and-organization`. The lists below identify source previews. A preview can occur in several groups because different actions at the same surface have different scope. Use the row ID to identify the exact decision.

## Story decisions

### [US1 · Understand what membership grants](delivery-handoff.md#us1)

Review household invitations, verified acceptance, withdrawal, removal and counts. P38.1 is shared artwork. Keep company domains, join requests, groups and admins out.

| Group | Rows | Source previews |
| --- | --- | --- |
| Next | 14 | P38.1–P38.3, P38.11–P38.12 |
| Defer | 21 | P38.4–P38.10 |

**Example** · Next · [P38-01 Invite a family member](../../openspec/changes/define-mobile-family-and-organization/specs/mobile-family-and-organization/spec.md#scenario-p38-01-invite-a-family-member) · P38.1 Beta · rule T005, view T006, flow T009, close T025. Household only. Include invitations, membership and separate acceptance of succession. No company administration or vault grant.

### [US2 · Hand over management without losing coverage](delivery-handoff.md#us2)

Select the Beta handoff with a fresh owner decision and separately verified successor. Keep one owner, with the prior household owner becoming Member only on confirmation. Defer P38-22 even on the shared transfer views.

| Group | Rows | Source previews |
| --- | --- | --- |
| Next | 12 | P38.1, P38.3, P38.11–P38.12 |
| Defer | 4 | P38.10–P38.12 |

**Example** · Next · [P38-04 Transfer ownership](../../openspec/changes/define-mobile-family-and-organization/specs/mobile-family-and-organization/spec.md#scenario-p38-04-transfer-ownership) · P38.11 Beta · rule T011, view T012, flow T014, close T025. Household only. Include invitations, membership and separate acceptance of succession. No company administration or vault grant.

### [US3 · Add independent recovery approval](delivery-handoff.md#us3)

Defer P39. Household membership and succession confer no helper authority.

| Group | Rows | Source previews |
| --- | --- | --- |
| Defer | 41 | P39.1–P39.13 |

**Example** · Defer · [P39-01 Configure helpers](../../openspec/changes/define-mobile-family-and-organization/specs/mobile-family-and-organization/spec.md#scenario-p39-01-configure-helpers) · P39.1 Future · rule T016, view T017, flow T019, close T025. Keep Future scope separate. Company management, assisted recovery and emergency viewing remain distinct.

### [US4 · Release temporary viewing only when due](delivery-handoff.md#us4)

Defer P40. No invitation or owner change starts a viewing window.

| Group | Rows | Source previews |
| --- | --- | --- |
| Defer | 46 | P40.1–P40.15 |

**Example** · Defer · [P40-01 Designate a beneficiary](../../openspec/changes/define-mobile-family-and-organization/specs/mobile-family-and-organization/spec.md#scenario-p40-01-designate-a-beneficiary) · P40.1 Future · rule T021, view T022, flow T024, close T025. Keep Future scope separate. Company management, assisted recovery and emergency viewing remain distinct.

## Dependencies

The labels compare the original producer and receiving examples across all their routes. The second comparison includes First and Next. Even a paired example still requires evidence.

| From | Examples | First | Through Next | Consequence |
| --- | --- | --- | --- | --- |
| 007 | P20-11 → P38-12 | Absent | Absent | Use household membership only. The group comparison stays open and no individual vault grant follows from joining. |
| 009 | P27-16 → P38-22 | Absent | Absent | Do not use a family handoff to settle company administrator coverage or account closure. |
| 010 | P33-08 → P39-13 | Absent | Absent | Leave assisted recovery unavailable. A household acceptance cannot stand in for a redeemed helper result. |

## Task impact

The selected rows touch the tasks below. A task can contain out-of-scope work. Include only the named branches and their safeguards. Preserve the approved task order and review any gap before implementation. A close task is a regression obligation.

| Group | Task references | Affected |
| --- | --- | --- |
| First | — | 0 |
| Next additions and repeats | T001–T006, T009–T014, T025 | 13 |
| Outside both | T007–T008, T015–T024 | 12 |

**Reconcile before use** · The nearest local tasks are comparison points. They do not replace a required input. Confirm a narrower check for each gap or hold the affected result. A missing partner cannot run in parallel.

| Scope | At | Outside scope | Nearest local tasks | File to compare or action |
| --- | --- | --- | --- | --- |
| Through Next | T009 | 010/T021, 011/T008 | 011/T005 011/T006 | 010/T014 → server.ts · 010/T010 → vault.mjs |
| Through Next | T025 | 011/T024 | 011/T014 | 010/T022 → vault-lock.mjs |

Recheck the separate incident branch changes to `shared-page.mjs` at 007/T017 and 007/T021 before 011/T009. Do not carry a result from that branch into this scope.

## Decision status

Brett approved this scope on 2026-12-28 as part of [DS01–DS06](../../requirements/mobile-delivery-scope.md#approved-decisions) for design and specification only. No person, build or delivery revision is assigned. [3.1](../../openspec/changes/define-mobile-family-and-organization/tasks.md), [3.2](../../openspec/changes/define-mobile-family-and-organization/tasks.md), [3.3](../../openspec/changes/define-mobile-family-and-organization/tasks.md) remain open. Keep the [decision template](../../requirements/mobile-delivery-handoff/record.md) blank until a separate authorized review. Implementation, product testing and release remain on hold.
