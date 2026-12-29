# 011 · Manage membership, succession and recovery

**openPass · Step 08 of 14 · Delivery handoff approved by Brett · 2026-12-28 · Design and specification only**

[Handoff guide](../../requirements/mobile-delivery-handoff.md) · [Decision record](../../requirements/mobile-delivery-handoff/record.md) · [Scope rows](../../requirements/mobile-delivery-handoff/scope.csv) · [Approved plan](delivery-plan.md) · [Approved criteria](checklists/delivery-readiness.md) · [OpenSpec reviews](../../openspec/changes/define-mobile-family-and-organization/tasks.md)

**Household, company, succession and two independent recovery paths** · Change membership and management rights without changing unrelated vault ownership.

No owner, delivery revision, client or tier has been selected. Implementation remains on hold. Compare the story examples independently. Record all applicable cases for any later scope.

## Prepare the review

**Fictional setup** · Use a household and Northstar as separate scopes. Give Jamie a direct Editor grant and a Design team Viewer path to Northstar studio. Use different fixtures for assisted recovery and emergency viewing.

**Sources to check** · Membership and effective grant services, succession register and the applicable recovery service. Check the exact scope, identities, independent grants, active administrators and service deadlines. A role receipt supplies no recovery authority.

**Decide before relying on this scope** · Record the exact household or company, service policy, eligible successor and active administrator minimum. Identify whether a group supplies an independent path or is required by policy.

**Open reviews** · 3.1 product and design reviewers (scope review) · 3.2 delivery owner to be named (before implementation) · 3.3 product and security reviewers (before implementation). See [required evidence](delivery-readiness.md#open-decisions) and the [reference revisions](delivery-baseline.md).

## Receive from earlier features

Before T001, confirm the required results from 007/T021, 009/T021, 010/T022 on the selected revisions. The entry example limits what the first story can claim. Complete the receiving example at its own story even when that comes later.

| Producer | Entry check | Receiving check | Limit at entry |
| --- | --- | --- | --- |
| [007](../007-mobile-sharing/delivery-handoff.md#us3) US3 T018 [P20-11](../../openspec/changes/define-mobile-sharing/specs/mobile-sharing/spec.md#scenario-p20-11-distinguish-direct-and-group-access) | US1 T008 [P38-12](../../openspec/changes/define-mobile-family-and-organization/specs/mobile-family-and-organization/spec.md#scenario-p38-12-compare-effective-group-permissions) | US1 T008 [P38-12](../../openspec/changes/define-mobile-family-and-organization/specs/mobile-family-and-organization/spec.md#scenario-p38-12-compare-effective-group-permissions) | Remove the optional Design team path while an eligible direct Editor grant survives. Repeat with mandatory membership and compare the effective result. |
| [009](../009-mobile-account-controls/delivery-handoff.md#us3) US3 T017 [P27-16](../../openspec/changes/define-mobile-account-controls/specs/mobile-account-controls/spec.md#scenario-p27-16-preserve-company-admin-coverage-on-exit) | US1 T008 [P38-14](../../openspec/changes/define-mobile-family-and-organization/specs/mobile-family-and-organization/spec.md#scenario-p38-14-protect-admin-duties-and-minimum-coverage) | US2 T013 [P38-22](../../openspec/changes/define-mobile-family-and-organization/specs/mobile-family-and-organization/spec.md#scenario-p38-22-recheck-a-departing-administrator) | Require the current roster and the administrator minimum before changing duties. Recheck separately at voluntary exit. |
| [010](../010-mobile-access-continuity/delivery-handoff.md#us1) US1 T009 [P33-08](../../openspec/changes/define-mobile-access-continuity/specs/mobile-access-continuity/spec.md#scenario-p33-08-enroll-only-by-choice) | US1 T005 [P38-05](../../openspec/changes/define-mobile-family-and-organization/specs/mobile-family-and-organization/spec.md#scenario-p38-05-open-the-current-directory) | US3 T018 [P39-13](../../openspec/changes/define-mobile-family-and-organization/specs/mobile-family-and-organization/spec.md#scenario-p39-13-consume-one-approved-recovery) | A directory entry identifies a role only. Withhold helper authority pending replacement-specific proof in recovery. |

[Interruption details](../../requirements/mobile-delivery-readiness/handoffs.csv) · [Required input by dependency](../../requirements/mobile-delivery-planning/dependencies.csv)

**Reconcile previous edits** · Compare these paths against the accepted revision before the named task, including edits from outside the dependency table. File order grants no access.

| First task here | Previous edit | Shared source |
| --- | --- | --- |
| T002 | 009/T017 | `src/human-vault/families.ts` |
| T002 | 009/T017 | `src/human-vault/organizations.ts` |
| T008 | 007/T019 | `src/human-vault/shared-vaults.ts` |
| T009 | 010/T021 | `src/human-vault/server.ts` |
| T009 | 007/T021 | `src/human-vault/web/shared-page.mjs` |
| T009 | 010/T021 | `src/human-vault/web/vault.mjs` |
| T018 | 010/T008 | `src/human-vault/recovery-requests.ts` |
| T018 | 010/T008 | `src/human-vault/recovery.ts` |
| T019 | 010/T007 | `src/human-vault/web/recovery-steps.mjs` |
| T024 | 010/T022 | `src/human-vault/web/vault-lock.mjs` |

## Story sequence

Use [the work order](../../requirements/mobile-delivery-planning/work-order.csv) for all 25 tasks. Include setup and foundation once in US1. Only the indicated tasks may overlap, after their inputs are current. Rejoin before continuing. The final check is separate.

The two examples in each story link to an adopted case, its design reference and its interaction contract. Examples may use different tiers and separate fixtures. The quoted status and focus target are approved guidance for the indicated state. Keep protected details off locked surfaces.

### US1

**Understand what membership grants** · [T001–T009](tasks.md) · 15 cases · Beta / Future

After T004, pair T005 with T006. Rejoin at T007. Keep separate observations for the view at T006 and the flow at T009.

1. [P38-07](../../openspec/changes/define-mobile-family-and-organization/specs/mobile-family-and-organization/spec.md#scenario-p38-07-resolve-the-original-invitation-once) · [P38.2 Household members](../../requirements/mobile-design-catalog.md#33-family-and-organization-management) · Beta · [FR-001](contracts/interactions.md#fr-001) · T005 — Resolve one pending household invite twice for the verified recipient. Only explicit acceptance updates both counts once. Personal stays private.
2. [P38-12](../../openspec/changes/define-mobile-family-and-organization/specs/mobile-family-and-organization/spec.md#scenario-p38-12-compare-effective-group-permissions) · [P38.9 Manage group](../../requirements/mobile-design-catalog.md#33-family-and-organization-management) · Future · [FR-001](contracts/interactions.md#fr-001) · T008 — At Northstar remove Jamie from Design team. Preview loss of the group Viewer path, retain direct Editor and repeat review if the roster changes.

**Status example** · “Group access removed. Direct Editor access remains.” **Focus** · Effective permissions for the affected vault.

**Exit condition SC-001** · No membership action creates implicit Personal access. Every surviving independent grant appears in the preview.

### US2

**Hand over management without losing coverage** · [T010–T014](tasks.md#phase-4--user-story-2--hand-over-management-without-losing-coverage-p2) · 7 cases · Beta / Future

After T010, pair T011 with T012. Rejoin at T013. Keep separate observations for the view at T012 and the flow at T014.

1. [P38-16](../../openspec/changes/define-mobile-family-and-organization/specs/mobile-family-and-organization/spec.md#scenario-p38-16-verify-the-intended-successor-independently) · [P38.12 Accept ownership](../../requirements/mobile-design-catalog.md#33-family-and-organization-management) · Beta · [FR-001](contracts/interactions.md#fr-001) · T011 — Verify Taylor independently before acceptance. Retain the old owner until confirmation. Show one owner on both receipts. The prior household owner becomes Member or the prior company owner becomes Admin.
2. [P38-22](../../openspec/changes/define-mobile-family-and-organization/specs/mobile-family-and-organization/spec.md#scenario-p38-22-recheck-a-departing-administrator) · [P38.10 Administrators](../../requirements/mobile-design-catalog.md#33-family-and-organization-management) · Future · [FR-001](contracts/interactions.md#fr-001) · T013 — After a company transfer let an expected administrator lose eligibility. Recount active admins excluding the owner. Block voluntary departure if it leaves a gap.

**Status example** · “Another active administrator is needed before you can leave.” **Focus** · Administrator coverage summary.

**Exit condition SC-002** · The scope has one owner before and after transfer. New invitations default to seven days and transfers to 24 hours, subject to shorter limits.

### US3

**Add independent recovery approval** · [T015–T019](tasks.md#phase-5--user-story-3--add-independent-recovery-approval-p3) · 13 cases · Future

After T015, pair T016 with T017. Rejoin at T018 once 010/T008 also has a reviewed result. Keep separate observations for the view at T017 and the flow at T019.

1. [P39-11](../../openspec/changes/define-mobile-family-and-organization/specs/mobile-family-and-organization/spec.md#scenario-p39-11-refuse-a-plan-without-enough-approvers) · [P39.5 Assign administrators](../../requirements/mobile-previews/46-05.png) · Future · [FR-002](contracts/interactions.md#fr-002) · T016 — Count one approver twice in a company plan that requires two. Keep the current plan and show the remaining shortfall.
2. [P39-13](../../openspec/changes/define-mobile-family-and-organization/specs/mobile-family-and-organization/spec.md#scenario-p39-13-consume-one-approved-recovery) · [P39.10 Ready to restore](../../requirements/mobile-previews/46-10.png) · Future · [FR-002](contracts/interactions.md#fr-002) · T018 — With distinct eligible approvals recheck the same replacement and active kit, then consume once. Only the owner can see restored records. Enrollment stays separate.

**Status example** · “One more eligible approver is needed.” **Focus** · Eligible approver count and the assignment action.

**Exit condition SC-003** · A household plan needs one designated helper and a company plan two distinct approvers unless stricter policy applies. An assisted recovery request expires within 24 hours.

### US4

**Release temporary viewing only when due** · [T020–T024](tasks.md#phase-6--user-story-4--release-temporary-viewing-only-when-due-p3) · 14 cases · Future

After T020, pair T021 with T022. Rejoin at T023. Keep separate observations for the view at T022 and the flow at T024.

1. [P40-12](../../openspec/changes/define-mobile-family-and-organization/specs/mobile-family-and-organization/spec.md#scenario-p40-12-set-both-service-deadlines) · [P40.9 Waiting for access](../../requirements/mobile-previews/47-09.png) · Future · [FR-003](contracts/interactions.md#fr-003) · T021 — Use a confirmed emergency request with the 168-hour wait. Show both local dates with offsets and the following 24-hour window. A late open adds no time.
2. [P40-13](../../openspec/changes/define-mobile-family-and-organization/specs/mobile-family-and-organization/spec.md#scenario-p40-13-resolve-notice-failure-or-cancellation) · [P40.12 Cancel request](../../requirements/mobile-previews/47-12.png) · Future · [FR-003](contracts/interactions.md#fr-003) · T023 — Race owner cancellation against release. Withhold access until ordering is known. Earlier cancellation wins. After release offer revocation. Missing mandatory dispatch closes the attempt.

**Status example** · “Checking whether access was cancelled before release.” **Focus** · Request status with both deadlines.

**Exit condition SC-004** · Views are limited to the designated vaults for at most 24 hours after scheduled release. No viewing period starts from invitation acceptance.

## Reconcile and pass on

Pass the last reviewed changes to [012](../012-mobile-security-fixes/delivery-handoff.md) (3). Match each [shared path and receiving task](../../requirements/mobile-delivery-planning/shared-files.csv) separately.

**After the last story** · [T025](delivery-plan.md#feature-close) · typecheck + Node browser and service. Expire a transfer while an admin changes the roster. Then compare a fresh handoff with a pending recovery and a future viewing request. Only the confirmed management change may alter roles.

**Evidence to request** · Record the same scope and one owner before and after transfer, distinct helper count, dispatch status by stage and absolute release and end times. Keep unconfirmed closure notices visible without extending access or claiming recall.

[Evidence limits](delivery-readiness.md#evidence-limits) · [Full acceptance map](acceptance.md) · [Proposed interactions](contracts/interactions.md) · [Tasks](tasks.md) · [Walkthrough](quickstart.md#fictional-walkthrough)
