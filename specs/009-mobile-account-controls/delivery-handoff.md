# 009 · Manage an account and its sessions

**openPass · Step 06 of 14 · Delivery handoff approved by Brett · 2026-12-28 · Design and specification only**

[Handoff guide](../../requirements/mobile-delivery-handoff.md) · [Decision record](../../requirements/mobile-delivery-handoff/record.md) · [Scope rows](../../requirements/mobile-delivery-handoff/scope.csv) · [Approved plan](delivery-plan.md) · [Approved criteria](checklists/delivery-readiness.md) · [OpenSpec reviews](../../openspec/changes/define-mobile-account-controls/tasks.md)

**Sign-in methods, activity and closure** · Keep a viable sign-in route while separating account sessions from phone permissions.

No owner, delivery revision, client or tier has been selected. Implementation remains on hold. Compare the story examples independently. Record all applicable cases for any later scope.

## Prepare the review

**Fictional setup** · Use one approved method, three selected sessions, an unselected fourth and an account that still carries an ownership duty. Keep phone registration separate.

**Sources to check** · Account policy, current session list and ownership and retention services. Match the account before showing any private result. Keep ownership and retention unresolved until each source returns a current decision.

**Decide before relying on this scope** · Identify the policy source for permitted sign-in methods, which service can attest current ownership and retention, and how the optional encrypted snapshot is identified. Unavailable ownership evidence blocks closure.

**Open reviews** · 3.1 product and design reviewers (scope review) · 3.2 delivery owner to be named (before implementation) · 3.3 product and security reviewers (before implementation). See [required evidence](delivery-readiness.md#open-decisions) and the [reference revisions](delivery-baseline.md).

## Receive from earlier features

Before T001, confirm the required results from 004/T022, 007/T021, 008/T021 on the selected revisions. The entry example limits what the first story can claim. Complete the receiving example at its own story even when that comes later.

| Producer | Entry check | Receiving check | Limit at entry |
| --- | --- | --- | --- |
| [004](../004-mobile-onboarding/delivery-handoff.md#us1) US1 T010 [M06-09](../../openspec/changes/define-mobile-onboarding/specs/mobile-onboarding/spec.md#scenario-m06-09-expire-a-verification-during-a-silent-check) | US1 T008 [P28-15](../../openspec/changes/define-mobile-account-controls/specs/mobile-account-controls/spec.md#scenario-p28-15-lock-without-resetting-verification) | US1 T008 [P28-15](../../openspec/changes/define-mobile-account-controls/specs/mobile-account-controls/spec.md#scenario-p28-15-lock-without-resetting-verification) | Let the timer expire during a silent check. Return to Settings after lock and verify the same expired status. |
| [007](../007-mobile-sharing/delivery-handoff.md#us3) US3 T018 [P20-11](../../openspec/changes/define-mobile-sharing/specs/mobile-sharing/spec.md#scenario-p20-11-distinguish-direct-and-group-access) | US1 T005 [P27-04](../../openspec/changes/define-mobile-account-controls/specs/mobile-account-controls/spec.md#scenario-p27-04-open-the-signed-in-account) | US3 T017 [P27-14](../../openspec/changes/define-mobile-account-controls/specs/mobile-account-controls/spec.md#scenario-p27-14-inventory-consequences-before-deletion) | Limit Settings to the active identity. Inventory and resolution of shared obligations stay outside this first decision. |
| [008](../008-mobile-data-portability/delivery-handoff.md#us1) US1 T008 [P36-12](../../openspec/changes/define-mobile-data-portability/specs/mobile-data-portability/spec.md#scenario-p36-12-reject-a-stale-deletion-export) | US1 T005 [P27-04](../../openspec/changes/define-mobile-account-controls/specs/mobile-account-controls/spec.md#scenario-p27-04-open-the-signed-in-account) | US3 T017 [P27-24](../../openspec/changes/define-mobile-account-controls/specs/mobile-account-controls/spec.md#scenario-p27-24-decline-an-unavailable-export) | Opening Settings requires no export. Keep deletion and acceptance of a snapshot receipt outside this increment. |

[Interruption details](../../requirements/mobile-delivery-readiness/handoffs.csv) · [Required input by dependency](../../requirements/mobile-delivery-planning/dependencies.csv)

**Reconcile previous edits** · Compare these paths against the accepted revision before the named task, including edits from outside the dependency table. File order grants no access.

| First task here | Previous edit | Shared source |
| --- | --- | --- |
| T002 | 004/T016 | `src/human-vault/account-devices.ts` |
| T005 | 004/T008 | `src/human-vault/sign-in.ts` |
| T008 | 004/T010 | `src/human-vault/trusted-devices.ts` |
| T010 | 008/T020 | `src/human-vault/server.ts` |
| T010 | 004/T022 | `src/human-vault/web/device-status.mjs` |
| T010 | 008/T021 | `src/human-vault/web/vault.mjs` |
| T019 | 008/T018 | `src/human-vault/store.ts` |
| T021 | 008/T021 | `src/human-vault/web/vault-lock.mjs` |

## Story sequence

Use [the work order](../../requirements/mobile-delivery-planning/work-order.csv) for all 21 tasks. Include setup and foundation once in US1. Only the indicated tasks may overlap, after their inputs are current. Rejoin before continuing. The final check is separate.

The two examples in each story link to an adopted case, its design reference and its interaction contract. Examples may use different tiers and separate fixtures. The quoted status and focus target are approved guidance for the indicated state. Keep protected details off locked surfaces.

### US1

**Keep a viable way to sign in** · [T001–T010](tasks.md) · 29 cases · MVP / Beta

After 004/T008 and T004, pair T005 with T006. Rejoin at T007. Keep separate observations for the view at T006 and the flow at T010.

1. [P27-25](../../openspec/changes/define-mobile-account-controls/specs/mobile-account-controls/spec.md#scenario-p27-25-keep-the-last-approved-sign-in-route) · [P27.3 Sign-in methods](../../requirements/mobile-design-catalog.md#34-account-and-settings) · MVP · [FR-001](contracts/interactions.md#fr-001) · T005 — Propose an unverified replacement while policy changes. Keep the prior method, reject a disallowed fallback and show how to verify an eligible alternative.
2. [P28-15](../../openspec/changes/define-mobile-account-controls/specs/mobile-account-controls/spec.md#scenario-p28-15-lock-without-resetting-verification) · [P28.4 Device details](../../requirements/mobile-design-catalog.md#29-trusted-devices) · MVP · [FR-002](contracts/interactions.md#fr-002) · T008 — Lock during a silent phone check. Keep the original warning and deadline on success. On failure clear readiness. Neither outcome unlocks a vault.

**Status example** · “Your previous sign-in method is still in place.” **Focus** · Existing method row or the locked directory after lock.

**Exit condition SC-001** · A lock or a background check adds zero seconds to device readiness. No unverified method displaces the last approved method.

### US2

**Investigate a private alert and end selected sessions** · [T011–T015](tasks.md#phase-4--user-story-2--investigate-a-private-alert-and-end-selected-sessions-p2) · 22 cases · MVP / Beta

After T011, pair T012 with T013. Rejoin at T014. Keep separate observations for the view at T013 and the flow at T015.

1. [P29-10](../../openspec/changes/define-mobile-account-controls/specs/mobile-account-controls/spec.md#scenario-p29-10-resolve-a-disconnected-sign-out) · [P29.11 After sign-out](../../requirements/mobile-previews/35-11.png) · MVP · [FR-003](contracts/interactions.md#fr-003) · T012 — End two of three selected sessions. Drop the third reply as a fourth session appears. Check only the third. Keep registrations intact.
2. [P30-11](../../openspec/changes/define-mobile-account-controls/specs/mobile-account-controls/spec.md#scenario-p30-11-follow-a-stale-private-alert) · [P30.3 Unrecognized sign-in](../../requirements/mobile-previews/36-03.png) · MVP · [FR-004](contracts/interactions.md#fr-004) · T014 — Open an old sign-in alert under a different account. Authenticate before disclosure, hide unrelated details and resolve the current state without repeating the earlier action.

**Status example** · “Two sessions ended. Checking one more.” **Focus** · Pending session status, or the account chooser on mismatch.

**Exit condition SC-002** · Three selected sessions have three separate results. No fourth session or device registration ends through that decision.

### US3

**Decide whether to close the account** · [T016–T020](tasks.md#phase-5--user-story-3--decide-whether-to-close-the-account-p3) · 11 cases · MVP / Beta

After T016, pair T017 with T018. Rejoin at T019 once 008/T018 also has a reviewed result. Keep separate observations for the view at T018 and the flow at T020.

1. [P27-20](../../openspec/changes/define-mobile-account-controls/specs/mobile-account-controls/spec.md#scenario-p27-20-require-an-applicable-retention-schedule) · [P27.9 Deletion checklist](../../requirements/mobile-design-catalog.md#34-account-and-settings) · MVP · [FR-001](contracts/interactions.md#fr-001) · T019 — Remove the retention decision while reviewing deletion. Identify the missing category, block final confirmation and offer refresh or exit.
2. [P27-24](../../openspec/changes/define-mobile-account-controls/specs/mobile-account-controls/spec.md#scenario-p27-24-decline-an-unavailable-export) · [P27.11 Final review](../../requirements/mobile-design-catalog.md#34-account-and-settings) · MVP · [FR-001](contracts/interactions.md#fr-001) · T017 — Decline an unavailable encrypted export. Explain that no verified backup was made and return to review only by explicit choice. Recheck every obligation.

**Status example** · “Deletion is on hold until retention can be checked.” **Focus** · Unresolved checklist entry.

**Exit condition SC-003** · Zero accounts close with unresolved ownership or retention obligations. Export alone never closes an account.

## Reconcile and pass on

For these routes, an earlier mock result leaves the joint check open. At the later step use both sides on compatible revisions.

| From | Return or additional check | Recheck at | Required result |
| --- | --- | --- | --- |
| [P02.15](../../openspec/changes/define-mobile-onboarding/coverage.md#p02) · MVP | [P28.1](../../openspec/changes/define-mobile-account-controls/coverage.md#p28) · MVP | [009](../009-mobile-account-controls/delivery-handoff.md) | Read current registrations without inferring session closure. |
| [P30.1](../../openspec/changes/define-mobile-account-controls/coverage.md#p30) · Beta | Additional acceptance | [012](../012-mobile-security-fixes/delivery-handoff.md) | An inbox read can change unread status only. Recheck report eligibility and correction history in 012. |
| [P30.4](../../openspec/changes/define-mobile-account-controls/coverage.md#p30) · MVP | Additional acceptance | [012](../012-mobile-security-fixes/delivery-handoff.md) | Require authenticated review of the current site and revision before opening 012. A notification never authorizes a change. |
| [P30.11](../../openspec/changes/define-mobile-account-controls/coverage.md#p30) · MVP | Additional acceptance | [012](../012-mobile-security-fixes/delivery-handoff.md) | Expose only a generic public notice. After unlock recheck the active scope and retire stale results in 012. |

Supply only the confirmed result to each receiver. Withhold it if stale or unresolved. The receiver must recheck its own scope.

| Result here | Receiving story | Interruption to check together |
| --- | --- | --- |
| US1 T009 [P28-13](../../openspec/changes/define-mobile-account-controls/specs/mobile-account-controls/spec.md#scenario-p28-13-reconcile-uncertain-device-changes) | [010](../010-mobile-access-continuity/delivery-handoff.md#us2) US2 T011 [P32-02](../../openspec/changes/define-mobile-access-continuity/specs/mobile-access-continuity/spec.md#scenario-p32-02-report-partial-containment) | End a session while registration withdrawal is unconfirmed. Display two distinct outcomes and keep the latter outstanding. |
| US3 T017 [P27-16](../../openspec/changes/define-mobile-account-controls/specs/mobile-account-controls/spec.md#scenario-p27-16-preserve-company-admin-coverage-on-exit) | [011](../011-mobile-family-and-organization/delivery-handoff.md#us2) US2 T013 [P38-22](../../openspec/changes/define-mobile-family-and-organization/specs/mobile-family-and-organization/spec.md#scenario-p38-22-recheck-a-departing-administrator) | Remove a qualifying administrator before a voluntary exit. Recheck coverage at commit and preserve the separate mandatory removal path. |
| US2 T014 [P30-12](../../openspec/changes/define-mobile-account-controls/specs/mobile-account-controls/spec.md#scenario-p30-12-deduplicate-private-incident-alerts) | [012](../012-mobile-security-fixes/delivery-handoff.md#us4) US4 T022 [P21-26](../../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#scenario-p21-26-hold-a-previously-eligible-report) | Repeat an alert after the report loses eligibility. Keep one private history and suppress any new action until the source is confirmed. |
| US1 T005 [P27-08](../../openspec/changes/define-mobile-account-controls/specs/mobile-account-controls/spec.md#scenario-p27-08-respect-provider-and-wallet-boundaries) | [013](../013-mobile-wallet-handoffs/delivery-handoff.md#us1) US1 T005 [X01-12](../../openspec/changes/define-mobile-wallet-handoffs/specs/mobile-wallet-handoffs/spec.md#scenario-x01-12-continue-without-a-connection) | Withdraw the optional connection. Keep standalone sign-in and permitted local unlinking available without a provider callback. |

Pass the last reviewed changes to [010](../010-mobile-access-continuity/delivery-handoff.md) (8), [011](../011-mobile-family-and-organization/delivery-handoff.md) (2), [012](../012-mobile-security-fixes/delivery-handoff.md) (1). Match each [shared path and receiving task](../../requirements/mobile-delivery-planning/shared-files.csv) separately.

**After the last story** · [T021](delivery-plan.md#feature-close) · typecheck + Node browser and service. Change account during an alert, lose one sign-out receipt and revisit closure. The replacement session must remain intact. Defer proof of changed ownership to 011 and incident resolution to 012.

**Evidence to request** · Record per-session outcomes, remaining method count, account blockers and generic delivery counts by opaque site. Preserve an unknown fourth session independently. Retain no site, email address or login in public evidence.

[Evidence limits](delivery-readiness.md#evidence-limits) · [Full acceptance map](acceptance.md) · [Proposed interactions](contracts/interactions.md) · [Tasks](tasks.md) · [Walkthrough](quickstart.md#fictional-walkthrough)
