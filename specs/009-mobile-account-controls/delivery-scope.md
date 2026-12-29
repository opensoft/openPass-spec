# 009 · Manage an account and its sessions

**openPass · Step 06 of 14 · Scope approved by Brett · 2026-12-28 · Design and specification only**

[Scope guide](../../requirements/mobile-delivery-scope.md) · [Approved handoff](delivery-handoff.md) · [Open decisions](delivery-readiness.md#open-decisions) · [Contracts](contracts/interactions.md) · [Task list](tasks.md)

Let an owner keep a viable sign-in, inspect device permissions and close selected sessions. Account deletion remains unavailable.

**Review boundary** · Require current policy and separate registration and session results. Ownership checks, retention and any optional protected export stay open. Do not infer 007 or 008 completion from this account screen.

**Interruption to preserve** · Lose one of three sign-out replies as a fourth session appears. Check only the unresolved session and leave device registrations unchanged.

<a id="proposed-scope"></a>

## Approved scope

Counts are preview and case combinations. Clients overlap. First and Next are separate sets of rows. A limit covers only a restraint, refusal or safe return. Defer keeps the original requirement outside both groups.

| Group | Behavior | Limit | Out | Clients and applicable rows |
| --- | --- | --- | --- | --- |
| First | 123 | 18 | 0 | Web 125 · Android vault 141 |
| Next | 11 | 0 | 0 | Web 11 |
| Defer | 0 | 0 | 25 | None |

[Rows](../../requirements/mobile-delivery-scope/selection.csv) · [Cases](../../requirements/mobile-delivery-scope/cases.csv) · [Task effects](../../requirements/mobile-delivery-scope/tasks.csv) · [Dependencies](../../requirements/mobile-delivery-scope/dependencies.csv) · [Returns](../../requirements/mobile-delivery-scope/returns.csv) · [File comparisons](../../requirements/mobile-delivery-scope/shared-files.csv)

Filter the selection table by case feature `009-mobile-account-controls`. The lists below identify source previews. A preview can occur in several groups because different actions at the same surface have different scope. Use the row ID to identify the exact decision.

## Story decisions

### [US1 · Keep a viable way to sign in](delivery-handoff.md#us1)

Review profile and methods without displacing the last verified route. Keep provider and wallet boundaries. Defer offline detail and optional delivery changes.

| Group | Rows | Source previews |
| --- | --- | --- |
| First | 92 | P27.1–P27.9, P27.11 · P29.1 · P02.15 · P28.1–P28.9 |
| Defer | 5 | P27.10 · P28.10 |

**Limits only on the indicated rows** · [P27-08](../../openspec/changes/define-mobile-account-controls/specs/mobile-account-controls/spec.md#scenario-p27-08-respect-provider-and-wallet-boundaries), [P27-11](../../openspec/changes/define-mobile-account-controls/specs/mobile-account-controls/spec.md#scenario-p27-11-preview-delivery-preferences), [P27-19](../../openspec/changes/define-mobile-account-controls/specs/mobile-account-controls/spec.md#scenario-p27-19-keep-settings-private-and-accessible)

**Example** · First · [P27-01 Update sign-in methods](../../openspec/changes/define-mobile-account-controls/specs/mobile-account-controls/spec.md#scenario-p27-01-update-sign-in-methods) · P27.1 MVP · rule T005, view T006, flow T010, close T021. Review the current account, registrations and individual sessions. Recheck each private alert in the correct scope.

### [US2 · Investigate a private alert and end selected sessions](delivery-handoff.md#us2)

First covers selected sign-outs and authenticated alerts, including generic lock-screen text. Next adds the private sharing inbox. Keep location and delivery tuning out.

| Group | Rows | Source previews |
| --- | --- | --- |
| First | 37 | P29.1–P29.2, P29.4, P29.6–P29.12 · P30.2–P30.4, P30.11 |
| Next | 11 | P30.1, P30.5–P30.7, P30.12 |
| Defer | 13 | P29.3, P29.5 · P30.8–P30.10 |

**Limits only on the indicated rows** · [P30-02](../../openspec/changes/define-mobile-account-controls/specs/mobile-account-controls/spec.md#scenario-p30-02-manage-delivery), [P30-09](../../openspec/changes/define-mobile-account-controls/specs/mobile-account-controls/spec.md#scenario-p30-09-preview-quiet-delivery)

**Example** · First · [P29-01 Identify a session](../../openspec/changes/define-mobile-account-controls/specs/mobile-account-controls/spec.md#scenario-p29-01-identify-a-session) · P29.1 MVP · rule T012, view T013, flow T015, close T021. Review the current account, registrations and individual sessions. Recheck each private alert in the correct scope.

### [US3 · Decide whether to close the account](delivery-handoff.md#us3)

Limit review to consequences, missing information and exit. No transfer for deletion, final commitment, purge or assertion of a verified export.

| Group | Rows | Source previews |
| --- | --- | --- |
| First | 12 | P27.9, P27.11 |
| Defer | 7 | P27.10–P27.11 |

**Limits only on the indicated rows** · [P27-03](../../openspec/changes/define-mobile-account-controls/specs/mobile-account-controls/spec.md#scenario-p27-03-review-account-deletion), [P27-14](../../openspec/changes/define-mobile-account-controls/specs/mobile-account-controls/spec.md#scenario-p27-14-inventory-consequences-before-deletion), [P27-16](../../openspec/changes/define-mobile-account-controls/specs/mobile-account-controls/spec.md#scenario-p27-16-preserve-company-admin-coverage-on-exit), [P27-20](../../openspec/changes/define-mobile-account-controls/specs/mobile-account-controls/spec.md#scenario-p27-20-require-an-applicable-retention-schedule), [P27-21](../../openspec/changes/define-mobile-account-controls/specs/mobile-account-controls/spec.md#scenario-p27-21-reopen-a-changed-disclosure), [P27-23](../../openspec/changes/define-mobile-account-controls/specs/mobile-account-controls/spec.md#scenario-p27-23-handle-an-unavailable-ownership-check), [P27-24](../../openspec/changes/define-mobile-account-controls/specs/mobile-account-controls/spec.md#scenario-p27-24-decline-an-unavailable-export)

**Example** · First limit · [P27-03 Review account deletion](../../openspec/changes/define-mobile-account-controls/specs/mobile-account-controls/spec.md#scenario-p27-03-review-account-deletion) · P27.9 MVP · rule T017, view T018, flow T020, close T021. Inventory only. Missing ownership or retention proof blocks closure. No deletion or export submission.

## Dependencies

The labels compare the original producer and receiving examples across all their routes. The second comparison includes First and Next. Even a paired example still requires evidence.

| From | Examples | First | Through Next | Consequence |
| --- | --- | --- | --- | --- |
| 004 | M06-09 → P28-15 | Paired | Paired | A registration status check must preserve the existing vault lock and phone expiry. |
| 007 | P20-11 → P27-14 | Absent | Absent | Keep closure blocked. A household or direct vault grant cannot prove a missing organization path. |
| 008 | P36-12 → P27-24 | Absent | Limit | Show an unavailable export safely. No chosen backup or receipt authorizes account deletion. |

**Later consumers** · 010 via P28-13, 011 via P27-16, 012 via P30-12, 013 via P27-08. Only a matching confirmed result can satisfy the receiving check.

**Joint checks** · Verify the original route and return on compatible revisions. An additional check can belong to a different case owner on the same surface.

| Source | Destination | Last feature | Required result |
| --- | --- | --- | --- |
| P02.15 | P28.1 | 009 | Read current registrations without inferring session closure. |
| P30.1 | Additional check | 012 | An inbox read can change unread status only. Recheck report eligibility and correction history in 012. |
| P30.4 | Additional check | 012 | Require authenticated review of the current site and revision before opening 012. A notification never authorizes a change. |
| P30.11 | Additional check | 012 | Expose only a generic public notice. After unlock recheck the active scope and retire stale results in 012. |

## Task impact

The selected rows touch the tasks below. A task can contain out-of-scope work. Include only the named branches and their safeguards. Preserve the approved task order and review any gap before implementation. A close task is a regression obligation.

| Group | Task references | Affected |
| --- | --- | --- |
| First | T001–T021 | 21 |
| Next additions and repeats | T001–T002, T011, T013–T015, T021 | 7 |
| Outside both | — | 0 |

**Reconcile before use** · The nearest local tasks are comparison points. They do not replace a required input. Confirm a narrower check for each gap or hold the affected result. A missing partner cannot run in parallel.

| Scope | At | Outside scope | Nearest local tasks | File to compare or action |
| --- | --- | --- | --- | --- |
| First | T001 | 007/T021, 008/T021 | Entry | Check omitted input |
| First | T010 | 008/T020, 008/T021 | 009/T009 | 006/T020 → server.ts · 006/T021 → vault.mjs |
| First | T019 | 008/T018 | 009/T017 009/T018 | 006/T019 → store.ts |
| First | T021 | 008/T021 | 009/T020 | 006/T021 → vault-lock.mjs |

## Decision status

Brett approved this scope on 2026-12-28 as part of [DS01–DS06](../../requirements/mobile-delivery-scope.md#approved-decisions) for design and specification only. No person, build or delivery revision is assigned. [3.1](../../openspec/changes/define-mobile-account-controls/tasks.md), [3.2](../../openspec/changes/define-mobile-account-controls/tasks.md), [3.3](../../openspec/changes/define-mobile-account-controls/tasks.md) remain open. Keep the [decision template](../../requirements/mobile-delivery-handoff/record.md) blank until a separate authorized review. Implementation, product testing and release remain on hold.
