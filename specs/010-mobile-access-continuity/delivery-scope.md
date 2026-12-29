# 010 · Recover access and limit device exposure

**openPass · Step 07 of 14 · Scope approved by Brett · 2026-12-28 · Design and specification only**

[Scope guide](../../requirements/mobile-delivery-scope.md) · [Approved handoff](delivery-handoff.md) · [Open decisions](delivery-readiness.md#open-decisions) · [Contracts](contracts/interactions.md) · [Task list](tasks.md)

Recover the original Personal vault and contain a missing phone. Keep replacement registration separate from successful recovery.

**Review boundary** · Require active kit identity, current owner proof and a supported private file path. Unavailable output must allow deferral. Require the 008 comparison before claiming integrated backup rejection.

**Interruption to preserve** · Drop activation confirmation. Keep both copies private until the active identity is known. Never report an unconfirmed wipe.

<a id="proposed-scope"></a>

## Approved scope

Counts are preview and case combinations. Clients overlap. First and Next are separate sets of rows. A limit covers only a restraint, refusal or safe return. Defer keeps the original requirement outside both groups.

| Group | Behavior | Limit | Out | Clients and applicable rows |
| --- | --- | --- | --- | --- |
| First | 125 | 0 | 0 | Web 120 · Android vault 125 |
| Next | 0 | 0 | 0 | None |
| Defer | 0 | 0 | 148 | None |

[Rows](../../requirements/mobile-delivery-scope/selection.csv) · [Cases](../../requirements/mobile-delivery-scope/cases.csv) · [Task effects](../../requirements/mobile-delivery-scope/tasks.csv) · [Dependencies](../../requirements/mobile-delivery-scope/dependencies.csv) · [Returns](../../requirements/mobile-delivery-scope/returns.csv) · [File comparisons](../../requirements/mobile-delivery-scope/shared-files.csv)

Filter the selection table by case feature `010-mobile-access-continuity`. The lists below identify source previews. A preview can occur in several groups because different actions at the same surface have different scope. Use the row ID to identify the exact decision.

## Story decisions

### [US1 · Recover the original vault](delivery-handoff.md#us1)

Select private save, confirmation, recovery and replacement. Defer the print-preview route. A backup or an old representation cannot substitute for current owner proof.

| Group | Rows | Source previews |
| --- | --- | --- |
| First | 99 | P02.13–P02.14 · P31.1–P31.2, P31.4–P31.11 · P33.1–P33.12 |
| Defer | 7 | P31.3 |

**Example** · First · [P31-01 Prepare a private copy](../../openspec/changes/define-mobile-access-continuity/specs/mobile-access-continuity/spec.md#scenario-p31-01-prepare-a-private-copy) · P02.13 MVP · rule T006, view T007, flow T010, close T022. Use a verified private kit file, original owner proof and distinct replacement enrollment. Report residual exposure separately.

### [US2 · Contain the missing phone](delivery-handoff.md#us2)

Show online revocation and unknown offline exposure separately. A replacement phone still needs a new registration and vault permission.

| Group | Rows | Source previews |
| --- | --- | --- |
| First | 26 | P32.1–P32.6, P32.8–P32.12 |
| Defer | 3 | P32.7 |

**Example** · First · [P32-01 Contain the selected phone](../../openspec/changes/define-mobile-access-continuity/specs/mobile-access-continuity/spec.md#scenario-p32-01-contain-the-selected-phone) · P32.1 MVP · rule T011, view T012, flow T014, close T022. Use a verified private kit file, original owner proof and distinct replacement enrollment. Report residual exposure separately.

### [US3 · Carry only what is allowed](delivery-handoff.md#us3)

Defer enrolled offline edits, caches and managed travel. Preserve the existing expiry and cleanup obligations for any historical copy.

| Group | Rows | Source previews |
| --- | --- | --- |
| Defer | 138 | P02.16 · P34.1–P34.10 · P35.1–P35.9 |

**Example** · Defer · [P34-01 Prepare this phone](../../openspec/changes/define-mobile-access-continuity/specs/mobile-access-continuity/spec.md#scenario-p34-01-prepare-this-phone) · P02.16 Beta · rule T016, view T017, flow T021, close T022. Hold offline enrollment and offline edits until the elapsed-time and cleanup evidence is available.

## Dependencies

The labels compare the original producer and receiving examples across all their routes. The second comparison includes First and Next. Even a paired example still requires evidence.

| From | Examples | First | Through Next | Consequence |
| --- | --- | --- | --- | --- |
| 004 | M07-07 → P31-03 | Paired | Paired | Require the current kit identifier before activation or disposal. Keep both copies private while uncertain. |
| 005 | P07-03 → P34-05 | Absent | Absent | Offline note recovery stays out. Keep the lock and discard behavior for a late file return. |
| 008 | P36-14 → P31-14 | Absent | Partial | First may reject a fictional wrong proof. Check a real protected artifact only under later authority. Printing remains excluded. |
| 009 | P28-13 → P32-02 | Partial | Partial | Separate session revocation from offline status. Keep a disconnected phone’s exposure unknown without proof. |

**Later consumers** · 011 via P33-08, 012 via P34-15. Only a matching confirmed result can satisfy the receiving check.

**Joint checks** · Verify the original route and return on compatible revisions. An additional check can belong to a different case owner on the same surface.

| Source | Destination | Last feature | Required result |
| --- | --- | --- | --- |
| P01.12 | P31.1 | 010 | Keep kit setup unconfirmed until the owner returns its receipt. |
| P02.13 | P31.1 | 010 | Keep kit setup unconfirmed until the owner returns its receipt. |
| P02.14 | P31.9 | 010 | Recovery still requires the owner proofs for the original vault. |
| P02.16 | P34.1 | 010 | No local access before separate offline enrollment. |

## Task impact

The selected rows touch the tasks below. A task can contain out-of-scope work. Include only the named branches and their safeguards. Preserve the approved task order and review any gap before implementation. A close task is a regression obligation.

| Group | Task references | Affected |
| --- | --- | --- |
| First | T001–T014, T022 | 15 |
| Next additions and repeats | — | 0 |
| Outside both | T015–T021 | 7 |

**Reconcile before use** · The nearest local tasks are comparison points. They do not replace a required input. Confirm a narrower check for each gap or hold the affected result. A missing partner cannot run in parallel.

| Scope | At | Outside scope | Nearest local tasks | File to compare or action |
| --- | --- | --- | --- | --- |
| First | T001 | 008/T021 | Entry | Check omitted input |
| First | T006 | 008/T008 | 010/T005 | 004/T009 → crypto.mjs |
| First | T010 | 008/T020 | 010/T009 | 006/T009 → vault-picker.mjs |
| First | T022 | 010/T021 | 010/T014 | Check omitted input |
| Through Next | T022 | 010/T021 | 010/T014 | Check omitted input |

**Android evidence** · T022 clients/android-vault. Match each selected revision separately. Keep browser, signer and device results independent.

## Decision status

Brett approved this scope on 2026-12-28 as part of [DS01–DS06](../../requirements/mobile-delivery-scope.md#approved-decisions) for design and specification only. No person, build or delivery revision is assigned. [3.1](../../openspec/changes/define-mobile-access-continuity/tasks.md), [3.2](../../openspec/changes/define-mobile-access-continuity/tasks.md), [3.3](../../openspec/changes/define-mobile-access-continuity/tasks.md) remain open. Keep the [decision template](../../requirements/mobile-delivery-handoff/record.md) blank until a separate authorized review. Implementation, product testing and release remain on hold.
