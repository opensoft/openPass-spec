# 007 · Share a login or a vault

**openPass · Step 04 of 14 · Scope approved by Brett · 2026-12-28 · Design and specification only**

[Scope guide](../../requirements/mobile-delivery-scope.md) · [Approved handoff](delivery-handoff.md) · [Open decisions](delivery-readiness.md#open-decisions) · [Contracts](contracts/interactions.md) · [Task list](tasks.md)

Review the link lifecycle end to end in Next. An isolated shortcut on the original home surface cannot deliver sharing safely.

**Review boundary** · Require authoritative view ordering, separate destination receipts, current owner rights and access to updated keys before writes resume. Compare the separate S08 page change before any file integration.

**Interruption to preserve** · Race the final view against closure. Resolve the original result once and never debit another view for checking status.

<a id="proposed-scope"></a>

## Approved scope

Counts are preview and case combinations. Clients overlap. First and Next are separate sets of rows. A limit covers only a restraint, refusal or safe return. Defer keeps the original requirement outside both groups.

| Group | Behavior | Limit | Out | Clients and applicable rows |
| --- | --- | --- | --- | --- |
| First | 0 | 0 | 0 | None |
| Next | 150 | 0 | 0 | Web 150 |
| Defer | 0 | 0 | 5 | None |

[Rows](../../requirements/mobile-delivery-scope/selection.csv) · [Cases](../../requirements/mobile-delivery-scope/cases.csv) · [Task effects](../../requirements/mobile-delivery-scope/tasks.csv) · [Dependencies](../../requirements/mobile-delivery-scope/dependencies.csv) · [Returns](../../requirements/mobile-delivery-scope/returns.csv) · [File comparisons](../../requirements/mobile-delivery-scope/shared-files.csv)

Filter the selection table by case feature `007-mobile-sharing`. The lists below identify source previews. A preview can occur in several groups because different actions at the same surface have different scope. Use the row ID to identify the exact decision.

## Story decisions

### [US1 · Close exactly one shared link](delivery-handoff.md#us1)

Move the two P18.12 return checks with their Beta link controls. Require consistent status in Sent and Expiring and leave unrelated links alone.

| Group | Rows | Source previews |
| --- | --- | --- |
| Next | 59 | P17.1–P17.12 · P18.1–P18.12 |

**Example** · Next · [P17-01 Find expiring access](../../openspec/changes/define-mobile-sharing/specs/mobile-sharing/spec.md#scenario-p17-01-find-expiring-access) · P17.1 Beta · rule T007, view T005, flow T008, close T021. Review links and permitted independent copies together. Quick access alone provides no share authority.

### [US2 · Save an allowed copy deliberately](delivery-handoff.md#us2)

Allow a deliberate independent copy only with current share permission and an unlocked destination. Reconcile a lost reply without rereading a closed link.

| Group | Rows | Source previews |
| --- | --- | --- |
| Next | 30 | P19.1–P19.12 |

**Example** · Next · [P19-01 Review before viewing](../../openspec/changes/define-mobile-sharing/specs/mobile-sharing/spec.md#scenario-p19-01-review-before-viewing) · P19.1 Beta · rule T010, view T011, flow T013, close T021. Review links and permitted independent copies together. Quick access alone provides no share authority.

### [US3 · Change a shared vault role safely](delivery-handoff.md#us3)

Include direct owner-managed roles and mandatory write pauses. Preserve any existing independent paths. Defer P20.10 group administration and its positive group proof.

| Group | Rows | Source previews |
| --- | --- | --- |
| Next | 61 | P20.1–P20.9 |
| Defer | 5 | P20.10 |

**Example** · Next · [P20-01 Create and invite](../../openspec/changes/define-mobile-sharing/specs/mobile-sharing/spec.md#scenario-p20-01-create-and-invite) · P20.1 Beta · rule T016, view T017, flow T020, close T021. Use owner-managed direct membership. Preserve other grants and keep required rotation pauses.

## Dependencies

The labels compare the original producer and receiving examples across all their routes. The second comparison includes First and Next. Even a paired example still requires evidence.

| From | Examples | First | Through Next | Consequence |
| --- | --- | --- | --- | --- |
| 004 | M09-05 → P19-02 | Absent | Paired | In Next require the recipient’s own verified unlock before saving any permitted copy. |
| 005 | P04-03 → P18-05 | Absent | Paired | Use the selected revision of a saved login. Do not carry a prior link decision to an edited record. |

**Later consumers** · 009 via P20-11, 011 via P20-11. Only a matching confirmed result can satisfy the receiving check.

## Task impact

The selected rows touch the tasks below. A task can contain out-of-scope work. Include only the named branches and their safeguards. Preserve the approved task order and review any gap before implementation. A close task is a regression obligation.

| Group | Task references | Affected |
| --- | --- | --- |
| First | — | 0 |
| Next additions and repeats | T001–T021 | 21 |
| Outside both | — | 0 |

Recheck the separate incident branch changes to `shared-page.mjs` at 007/T017 and 007/T021 before 011/T009. Do not carry a result from that branch into this scope.

## Decision status

Brett approved this scope on 2026-12-28 as part of [DS01–DS06](../../requirements/mobile-delivery-scope.md#approved-decisions) for design and specification only. No person, build or delivery revision is assigned. [3.1](../../openspec/changes/define-mobile-sharing/design.md#implementation-handoff-review) now records a specification-only review; [3.2 and 3.3](../../openspec/changes/define-mobile-sharing/tasks.md) remain open. Keep the [decision template](../../requirements/mobile-delivery-handoff/record.md) blank until a separate authorized review. Implementation, product testing and release remain on hold.
