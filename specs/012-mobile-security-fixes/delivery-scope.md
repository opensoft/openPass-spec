# 012 · Review and fix security findings

**openPass · Step 09 of 14 · Scope approved by Brett · 2026-12-28 · Design and specification only**

[Scope guide](../../requirements/mobile-delivery-scope.md) · [Approved handoff](delivery-handoff.md) · [Open decisions](delivery-readiness.md#open-decisions) · [Contracts](contracts/interactions.md) · [Task list](tasks.md)

Protect private alerts first. Add an honest dashboard and one manually resolved compromised login in Next. The owner controls every website submission.

**Review boundary** · Require the current eligible source, revision and website outcome separately from the vault save. Exclude the independent S08 branch from qualification. No deferred code or offline check may be reported as passing.

**Interruption to preserve** · Deliver a correction followed by an older report. Preserve the original case and unaffected actions and reopen only invalidated steps.

<a id="proposed-scope"></a>

## Approved scope

Counts are preview and case combinations. Clients overlap. First and Next are separate sets of rows. A limit covers only a restraint, refusal or safe return. Defer keeps the original requirement outside both groups.

| Group | Behavior | Limit | Out | Clients and applicable rows |
| --- | --- | --- | --- | --- |
| First | 0 | 7 | 0 | Web 7 · Android vault 7 |
| Next | 96 | 2 | 0 | Web 98 |
| Defer | 0 | 0 | 216 | None |

[Rows](../../requirements/mobile-delivery-scope/selection.csv) · [Cases](../../requirements/mobile-delivery-scope/cases.csv) · [Task effects](../../requirements/mobile-delivery-scope/tasks.csv) · [Dependencies](../../requirements/mobile-delivery-scope/dependencies.csv) · [Returns](../../requirements/mobile-delivery-scope/returns.csv) · [File comparisons](../../requirements/mobile-delivery-scope/shared-files.csv)

Filter the selection table by case feature `012-mobile-security-fixes`. The lists below identify source previews. A preview can occur in several groups because different actions at the same surface have different scope. Use the row ID to identify the exact decision.

## Story decisions

### [US1 · Count the accounts needing attention](delivery-handoff.md#us1)

Add scoped totals and incomplete coverage in Next. Distinguish confirmed gaps from unknown protection. Do not infer complete coverage from one alert.

| Group | Rows | Source previews |
| --- | --- | --- |
| Next | 31 | P21.1–P21.4 |

**Example** · Next · [P21-01 Count affected accounts](../../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#scenario-p21-01-count-affected-accounts) · P21.1 Beta · rule T004, view T005, flow T006, close T024. Use scoped findings, report corrections and one owner-led compromised login change. Keep unknown results pending.

### [US2 · Replace one password at a time](delivery-handoff.md#us2)

Select owner-led P22 changes with separate site and vault decisions. Keep assistant navigation, bulk reuse review and weak-password campaigns out.

| Group | Rows | Source previews |
| --- | --- | --- |
| Next | 45 | P22.1–P22.7 |
| Defer | 109 | P22.1–P22.7 · P23.1–P23.7 · P24.1–P24.8 |

**Example** · Next · [P22-01 Complete a change](../../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#scenario-p22-01-complete-a-change) · P22.1 Beta · rule T008, view T009, flow T013, close T024. Use scoped findings, report corrections and one owner-led compromised login change. Keep unknown results pending.

### [US3 · Distinguish a protection gap from missing information](delivery-handoff.md#us3)

Defer guided two-factor and recovery-code remediation. A missing signal cannot create a finding or store an external recovery value.

| Group | Rows | Source previews |
| --- | --- | --- |
| Defer | 107 | P25.1–P25.9 · P26.1–P26.9 |

**Example** · Defer · [P25-01 Choose setup](../../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#scenario-p25-01-choose-setup) · P25.1 Beta · rule T015, view T016, flow T018, close T024. Keep bulk review and guided actions for reuse, weakness, 2FA and recovery outside this first fix.

### [US4 · Resume the same incident after a correction](delivery-handoff.md#us4)

First protects the alert and return only. Next adds the same incident and correction history, with separate unresolved steps for unselected site actions.

| Group | Rows | Source previews |
| --- | --- | --- |
| First | 7 | P30.4, P30.11 |
| Next | 22 | P21.1, P21.3–P21.4 · P22.1, P22.3 · P30.1 |

**Limits only on the indicated rows** · [P21-13](../../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#scenario-p21-13-build-the-response-checklist), [P21-15](../../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#scenario-p21-15-revoke-selected-service-sessions), [P21-16](../../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#scenario-p21-16-review-two-factor-and-recovery-settings), [P21-18](../../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#scenario-p21-18-resume-protected-mitigation), [P21-20](../../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#scenario-p21-20-trace-the-original-disclosure), [P21-22](../../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#scenario-p21-22-apply-a-material-update-once), [P21-23](../../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#scenario-p21-23-retire-superseded-advice), [P21-25](../../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#scenario-p21-25-protect-incident-history)

**Example** · First limit · [P21-13 Build the response checklist](../../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#scenario-p21-13-build-the-response-checklist) · P30.4 MVP · rule T020, view T021, flow T023, close T024. Show a private alert boundary only. No incident outcome, session action or website change from a notification.

## Dependencies

The labels compare the original producer and receiving examples across all their routes. The second comparison includes First and Next. Even a paired example still requires evidence.

| From | Examples | First | Through Next | Consequence |
| --- | --- | --- | --- | --- |
| 005 | P06-03 → P22-04 | Absent | Paired | In Next invalidate an unverified site return before displaying any proposed login update. |
| 006 | P13-02 → P25-04 | Absent | Absent | Unknown enrollment stays unknown. Leave guided remediation and its positive result open. |
| 009 | P30-12 → P21-26 | Absent | Paired | First limits public text and replay. Verify eligibility and report corrections separately in Next. |
| 010 | P34-15 → P24-11 | Absent | Absent | Do not persist a resumable offline draft. Without trusted time, retire the candidate and query the original decision. |

**Joint checks** · Verify the original route and return on compatible revisions. An additional check can belong to a different case owner on the same surface.

| Source | Destination | Last feature | Required result |
| --- | --- | --- | --- |
| P30.1 | Additional check | 012 | An inbox read can change unread status only. Recheck report eligibility and correction history in 012. |
| P30.4 | Additional check | 012 | Require authenticated review of the current site and revision before opening 012. A notification never authorizes a change. |
| P30.11 | Additional check | 012 | Expose only a generic public notice. After unlock recheck the active scope and retire stale results in 012. |

## Task impact

The selected rows touch the tasks below. A task can contain out-of-scope work. Include only the named branches and their safeguards. Preserve the approved task order and review any gap before implementation. A close task is a regression obligation.

| Group | Task references | Affected |
| --- | --- | --- |
| First | T001–T002, T019–T024 | 8 |
| Next additions and repeats | T001–T009, T013, T019–T024 | 16 |
| Outside both | T010–T012, T014–T018 | 8 |

**Reconcile before use** · The nearest local tasks are comparison points. They do not replace a required input. Confirm a narrower check for each gap or hold the affected result. A missing partner cannot run in parallel.

| Scope | At | Outside scope | Nearest local tasks | File to compare or action |
| --- | --- | --- | --- | --- |
| First | T002 | 010/T020 | 012/T001 | 009/T019 → store.ts |
| First | T019 | 012/T018 | 012/T002 | Check omitted input |
| First | T023 | File order only | 012/T022 | 010/T014 → server.ts |
| First | T024 | 011/T025 | 012/T023 | 010/T022 → vault-lock.mjs |
| Through Next | T002 | 010/T020 | 012/T001 | 009/T019 → store.ts |
| Through Next | T006 | 011/T024 | 012/T004 012/T005 | 011/T014 → server.ts · 011/T009 → vault.mjs |
| Through Next | T013 | 012/T012 | 012/T008 012/T009 | Check omitted input |
| Through Next | T019 | 012/T018 | 012/T013 | Check omitted input |

## Decision status

Brett approved this scope on 2026-12-28 as part of [DS01–DS06](../../requirements/mobile-delivery-scope.md#approved-decisions) for design and specification only. No person, build or delivery revision is assigned. [3.1](../../openspec/changes/define-mobile-security-fixes/tasks.md), [3.2](../../openspec/changes/define-mobile-security-fixes/tasks.md), [3.3](../../openspec/changes/define-mobile-security-fixes/tasks.md) remain open. Keep the [decision template](../../requirements/mobile-delivery-handoff/record.md) blank until a separate authorized review. Implementation, product testing and release remain on hold.
