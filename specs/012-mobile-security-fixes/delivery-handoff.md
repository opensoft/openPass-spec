# 012 · Review and fix security findings

**openPass · Step 09 of 14 · Delivery handoff approved by Brett · 2026-12-28 · Design and specification only**

[Handoff guide](../../requirements/mobile-delivery-handoff.md) · [Decision record](../../requirements/mobile-delivery-handoff/record.md) · [Scope rows](../../requirements/mobile-delivery-handoff/scope.csv) · [Approved plan](delivery-plan.md) · [Approved criteria](checklists/delivery-readiness.md) · [OpenSpec reviews](../../openspec/changes/define-mobile-security-fixes/tasks.md)

**Security dashboard, guided changes and incident history** · Show incomplete security coverage honestly and let the owner fix one login at a time.

No owner, delivery revision, client or tier has been selected. Implementation remains on hold. Compare the story examples independently. Record all applicable cases for any later scope.

## Prepare the review

**Fictional setup** · Use one fictional login in two categories, a second login with unknown coverage and a corrected report for the first. The owner alone submits changes at the site.

**Sources to check** · Current finding source, website acceptance evidence and vault save receipt. Reconcile the report revision, current authority, original site and login. Keep a website change and its vault save as two different results.

**Decide before relying on this scope** · Identify the approved source revision, private alert identity and eligibility rules. Separate the first overview from the later corrected incident, owner-submitted password change and authorized local draft.

**Open reviews** · 3.1 product and design reviewers (scope review) · 3.2 delivery owner to be named (before implementation) · 3.3 product and security reviewers (before implementation). See [required evidence](delivery-readiness.md#open-decisions) and the [reference revisions](delivery-baseline.md).

## Receive from earlier features

Before T001, confirm the required results from 005/T021, 006/T021, 009/T021, 010/T022 on the selected revisions. The entry example limits what the first story can claim. Complete the receiving example at its own story even when that comes later.

| Producer | Entry check | Receiving check | Limit at entry |
| --- | --- | --- | --- |
| [005](../005-mobile-vault-items/delivery-handoff.md#us1) US1 T009 [P06-03](../../openspec/changes/define-mobile-vault-items/specs/mobile-vault-items/spec.md#scenario-p06-03-invalidate-the-request) | US1 T004 [P21-04](../../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#scenario-p21-04-choose-a-vault-scope) | US2 T008 [P22-04](../../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#scenario-p22-04-bind-the-change-to-one-login) | Count only current permitted logins. Re-resolve the exact login and site before offering a change in the next story. |
| [006](../006-mobile-organization-and-search/delivery-handoff.md#us2) US2 T011 [P13-02](../../openspec/changes/define-mobile-organization-and-search/specs/mobile-organization-and-search/spec.md#scenario-p13-02-reject-incomplete-setup) | US1 T004 [P21-08](../../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#scenario-p21-08-separate-missing-and-unknown-protection) | US3 T015 [P25-04](../../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#scenario-p25-04-count-only-confirmed-gaps) | Keep missing evidence distinct from confirmed lack of protection. Do not turn uncertainty into a gap. |
| [009](../009-mobile-account-controls/delivery-handoff.md#us2) US2 T014 [P30-12](../../openspec/changes/define-mobile-account-controls/specs/mobile-account-controls/spec.md#scenario-p30-12-deduplicate-private-incident-alerts) | US1 T004 [P21-02](../../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#scenario-p21-02-inspect-a-finding) | US4 T022 [P21-26](../../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#scenario-p21-26-hold-a-previously-eligible-report) | An alert can locate a finding but cannot authorize a fix. Recheck the named account and source vault. |
| [010](../010-mobile-access-continuity/delivery-handoff.md#us3) US3 T016 [P34-15](../../openspec/changes/define-mobile-access-continuity/specs/mobile-access-continuity/spec.md#scenario-p34-15-resume-with-unreliable-time) | US1 T004 [P21-10](../../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#scenario-p21-10-reconcile-a-change) | US2 T012 [P24-11](../../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#scenario-p24-11-retire-an-expired-replacement) | Count only confirmed progress. Do not promise a resumable replacement from a finding or a previous device session. |

[Interruption details](../../requirements/mobile-delivery-readiness/handoffs.csv) · [Required input by dependency](../../requirements/mobile-delivery-planning/dependencies.csv)

**Reconcile previous edits** · Compare these paths against the accepted revision before the named task, including edits from outside the dependency table. File order grants no access.

| First task here | Previous edit | Shared source |
| --- | --- | --- |
| T002 | 010/T020 | `src/human-vault/store.ts` |
| T006 | 011/T024 | `src/human-vault/server.ts` |
| T006 | 011/T024 | `src/human-vault/web/vault.mjs` |
| T008 | 006/T020 | `src/human-vault/web/item-controls.mjs` |
| T008 | 005/T008 | `src/human-vault/web/password-generator.mjs` |
| T018 | 006/T021 | `src/human-vault/web/totp.mjs` |
| T023 | 009/T013 | `src/human-vault/web/private-inbox.mjs` |
| T024 | 011/T025 | `src/human-vault/web/vault-lock.mjs` |

## Story sequence

Use [the work order](../../requirements/mobile-delivery-planning/work-order.csv) for all 24 tasks. Include setup and foundation once in US1. Only the indicated tasks may overlap, after their inputs are current. Rejoin before continuing. The final check is separate.

The two examples in each story link to an adopted case, its design reference and its interaction contract. Examples may use different tiers and separate fixtures. The quoted status and focus target are approved guidance for the indicated state. Keep protected details off locked surfaces.

### US1

**Count the accounts needing attention** · [T001–T006](tasks.md) · 12 cases · Beta

After T003, pair T004 with T005. Rejoin at T006 once 011/T024 also has a reviewed result. Keep separate observations for the view at T005 and the flow at T006.

1. [P21-01](../../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#scenario-p21-01-count-affected-accounts) · [P21.1 Dashboard](../../requirements/mobile-design-catalog.md#22-security-dashboard) · Beta · [FR-001](contracts/interactions.md#fr-001) · T004 — Count a login in two eligible categories and once in the affected total. Show the selected scope and check time.
2. [P21-03](../../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#scenario-p21-03-handle-incomplete-checks) · [P21.4 Two-factor status](../../requirements/mobile-design-catalog.md#22-security-dashboard) · Beta · [FR-001](contracts/interactions.md#fr-001) · T004 — Interrupt the refresh. Distinguish previous findings from current coverage and offer retry. Unknown or missing coverage can never produce an all-clear.

**Status example** · “Some checks are incomplete.” **Focus** · Coverage summary and retry.

**Exit condition SC-001** · Every affected login counts once in the selected scope. Incomplete checks produce zero all-clear messages.

### US2

**Replace one password at a time** · [T007–T013](tasks.md#phase-4--user-story-2--replace-one-password-at-a-time-p2) · 49 cases · Beta

After 005/T008 and 006/T020 and T007, pair T008 with T009. Rejoin at T010. Keep separate observations for the view at T009 and the flow at T013.

1. [P22-26](../../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#scenario-p22-26-resume-only-the-original-pending-change) · [P22.6 Save interrupted](../../requirements/mobile-design-catalog.md#23-fix-a-compromised-password) · Beta · [FR-002](contracts/interactions.md#fr-002) · T008 — Lose a vault save reply after owner submission at the site. Check only the original operation and revision before offering a separate vault decision.
2. [P24-11](../../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#scenario-p24-11-retire-an-expired-replacement) · [P24.5 Save pending](../../requirements/mobile-design-catalog.md#25-fix-weak-passwords) · Beta · [FR-004](contracts/interactions.md#fr-004) · T012 — Expire an authorized private draft with no confirmed save. Retire it, offer a site check and leave progress open. Do not submit, generate or save again.

**Status example** · “Save unconfirmed. Check this account at the site.” **Focus** · Recovery options without a password preview.

**Exit condition SC-002** · Each changed login earns at most one confirmed update. An eligible protected recovery draft lasts at most 24 hours from authorization.

### US3

**Distinguish a protection gap from missing information** · [T014–T018](tasks.md#phase-5--user-story-3--distinguish-a-protection-gap-from-missing-information-p3) · 23 cases · Beta

After T014, pair T015 with T016. Rejoin at T017. Keep separate observations for the view at T016 and the flow at T018.

1. [P25-04](../../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#scenario-p25-04-count-only-confirmed-gaps) · [P25.1 Missing 2FA](../../requirements/mobile-design-catalog.md#26-fix-missing-2fa) · Beta · [FR-005](contracts/interactions.md#fr-005) · T015 — Compare confirmed off, unknown and unsupported two-factor states. Count only the eligible confirmed gap.
2. [P26-03](../../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#scenario-p26-03-record-external-storage) · [P26.7 Saved elsewhere](../../requirements/mobile-design-catalog.md#27-recovery-readiness) · Beta · [FR-006](contracts/interactions.md#fr-006) · T017 — Report codes saved elsewhere. Keep self-report distinct from a saved set and do not request the location or values.

**Status example** · “Marked as stored elsewhere.” **Focus** · Account progress row.

**Exit condition SC-003** · Unknown status contributes zero confirmed gaps. Reporting outside storage saves zero external recovery values.

### US4

**Resume the same incident after a correction** · [T019–T023](tasks.md#phase-6--user-story-4--resume-the-same-incident-after-a-correction-p3) · 15 cases · MVP / Beta

After T019, pair T020 with T021. Rejoin at T022. Keep separate observations for the view at T021 and the flow at T023.

1. [P21-26](../../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#scenario-p21-26-hold-a-previously-eligible-report) · [P21.3 Login review](../../requirements/mobile-design-catalog.md#24b-breach-monitoring-and-alerts) · Beta · [FR-001](contracts/interactions.md#fr-001) · T022 — Withdraw a report’s eligibility during refresh. Keep its history and completed work, show incomplete coverage and pause new actionable alerts.
2. [P21-27](../../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#scenario-p21-27-reopen-only-affected-steps) · [P21.1 Dashboard](../../requirements/mobile-design-catalog.md#24b-breach-monitoring-and-alerts) · Beta · [FR-001](contracts/interactions.md#fr-001) · T022 — Deliver a correction and then the stale original. Keep one incident and reopen only affected steps. Preserve an unresolved save under the same receipt.

**Status example** · “Report updated. Review the affected steps.” **Focus** · First changed step after the incident summary.

**Exit condition SC-004** · One material revision updates the same incident. Unaffected completed actions remain complete and duplicate reports add zero progress.

## Reconcile and pass on

For these routes, an earlier mock result leaves the joint check open. At the later step use both sides on compatible revisions.

| From | Return or additional check | Recheck at | Required result |
| --- | --- | --- | --- |
| [P30.1](../../openspec/changes/define-mobile-account-controls/coverage.md#p30) · Beta | Additional acceptance | [012](../012-mobile-security-fixes/delivery-handoff.md) | An inbox read can change unread status only. Recheck report eligibility and correction history in 012. |
| [P30.4](../../openspec/changes/define-mobile-account-controls/coverage.md#p30) · MVP | Additional acceptance | [012](../012-mobile-security-fixes/delivery-handoff.md) | Require authenticated review of the current site and revision before opening 012. A notification never authorizes a change. |
| [P30.11](../../openspec/changes/define-mobile-account-controls/coverage.md#p30) · MVP | Additional acceptance | [012](../012-mobile-security-fixes/delivery-handoff.md) | Expose only a generic public notice. After unlock recheck the active scope and retire stale results in 012. |

Pass the last reviewed changes to [013](../013-mobile-wallet-handoffs/delivery-handoff.md) (3). Match each [shared path and receiving task](../../requirements/mobile-delivery-planning/shared-files.csv) separately.

**After the last story** · [T024](delivery-plan.md#feature-close) · typecheck + Node browser and service. Deliver the same alert through 009 twice. Change the site record while a vault save is pending and correct the report. Require one private incident and distinct site and vault outcomes. S08 automation stays separate.

**Evidence to request** · Record private scope and revision aliases, separate site and save states, reassessment and generic notice counts. Compare a duplicate correction and an expired candidate. Exclude candidate values, site identifiers and external recovery data.

[Evidence limits](delivery-readiness.md#evidence-limits) · [Full acceptance map](acceptance.md) · [Proposed interactions](contracts/interactions.md) · [Tasks](tasks.md) · [Walkthrough](quickstart.md#fictional-walkthrough)
