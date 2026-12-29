# 011 · Manage membership, succession and recovery

**openPass · 8 of 14 · Readiness design approved by Brett · 2026-12-28**

[Combined decision](../../requirements/mobile-speckit-readiness.md) · [Specification](spec.md) · [Plan](plan.md) · [Tasks](tasks.md) · [Acceptance](acceptance.md) · [Review checklist](checklists/readiness.md)

**Assessment** · Needs 007, 009 and 010. The stories can be reviewed using supplied predecessor evidence. Integration depends on the actual owner results below. Implementation remains deferred.

**Before integration** · Use 007 for grant and rotation receipts and 010 for replacement identity. The household and transfer proposals remain Beta. Domain review, company groups and administration retain their original tier. All invitations and notices remain simulated.

**Approved decisions** · [R01](../../requirements/mobile-speckit-readiness.md#r01) · [R06](../../requirements/mobile-speckit-readiness.md#r06)

**Approved clarifications** · [A08](../../requirements/mobile-speckit-convergence.md#a08)

**Original preview tiers** · 5 Beta · 35 Future

## First bounded scope

Start with an owner, a pending invitation, a direct Editor path and an inherited Viewer path. Compare the effective grant set before and after the group change, with the current role and revision.

Start with T001 and T002, then T003–T009 for US1. Keep T025 as the cross-cutting check after the stories. Use the approved task paths and require a reviewed change for any further revision. The first scope does not promote later tiers.

## Evidence from predecessors

| Required feature | Required input and response to missing evidence |
| --- | --- |
| [007 · Share a login or a vault](../007-mobile-sharing/readiness.md) | Read all direct and inherited grants. A changed preview requires a new decision. Only the vault owner may edit the vault grant itself. |
| [009 · Manage an account and its sessions](../009-mobile-account-controls/readiness.md) | Return confirmed role and administrator coverage to voluntary exit. Missing inventory blocks exit without delaying mandatory company removal. |
| [010 · Recover access and limit device exposure](../010-mobile-access-continuity/readiness.md) | Return a one-use helper outcome for the named replacement only. Require the owner’s remaining proofs and fresh device enrollment. |

Keep the current owner until verified successor acceptance. Domain proof permits a request only. Membership, role administration, assisted recovery and beneficiary viewing each need separate authority.

**If a dependency fails** · On an uncertain decision show the last confirmed roles and block duplicates. Withhold beneficiary views on missing notice evidence. Enforce mandatory company denial independently.

## Story checkpoints

The two examples per story identify the independent check. The full [acceptance map](tasks.md#acceptance-coverage) remains binding. Only the named pairs have disjoint file scopes within their own story. Each pair waits for its documented predecessor and rejoins before integration.

### US1 · Understand what membership grants

P1 · T003–T009 · 15 primary cases · [FR-001](contracts/interactions.md#fr-001)

**Independent check** · Withdraw a household invitation. Remove Jamie Reed from a Design team that provides Viewer access alongside a direct Editor grant. [P38-07](../../openspec/changes/define-mobile-family-and-organization/specs/mobile-family-and-organization/spec.md#scenario-p38-07-resolve-the-original-invitation-once) → T005 · [P38-12](../../openspec/changes/define-mobile-family-and-organization/specs/mobile-family-and-organization/spec.md#scenario-p38-12-compare-effective-group-permissions) → T008

**SC-001** · No membership action creates implicit Personal access. Every surviving independent grant appears in the preview.

**Order** · After T004, T005 and T006 may proceed together. Finish with T009.

### US2 · Hand over management without losing coverage

P2 · T010–T014 · 7 primary cases · [FR-001](contracts/interactions.md#fr-001)

**Independent check** · Compare a verified acceptance with expiry and with a loss of administrator eligibility before the departing owner can leave. [P38-16](../../openspec/changes/define-mobile-family-and-organization/specs/mobile-family-and-organization/spec.md#scenario-p38-16-verify-the-intended-successor-independently) → T011 · [P38-22](../../openspec/changes/define-mobile-family-and-organization/specs/mobile-family-and-organization/spec.md#scenario-p38-22-recheck-a-departing-administrator) → T013

**SC-002** · The scope has one owner before and after transfer. New invitations default to seven days and transfers to 24 hours, subject to shorter limits.

**Order** · After T010, T011 and T012 may proceed together. Finish with T014.

### US3 · Add independent recovery approval

P3 · T015–T019 · 13 primary cases · [FR-002](contracts/interactions.md#fr-002)

**Independent check** · Count repeated responses by one person, then compare a complete valid set with a request missing a current proof. [P39-11](../../openspec/changes/define-mobile-family-and-organization/specs/mobile-family-and-organization/spec.md#scenario-p39-11-refuse-a-plan-without-enough-approvers) → T016 · [P39-13](../../openspec/changes/define-mobile-family-and-organization/specs/mobile-family-and-organization/spec.md#scenario-p39-13-consume-one-approved-recovery) → T018

**SC-003** · A household plan needs one designated helper and a company plan two distinct approvers unless stricter policy applies. An assisted recovery request expires within 24 hours.

**Order** · After T015, T016 and T017 may proceed together. Finish with T019.

### US4 · Release temporary viewing only when due

P3 · T020–T024 · 14 primary cases · [FR-003](contracts/interactions.md#fr-003)

**Independent check** · Use a seven-day plan, change time zone and simulate failed required notice delivery. Compare with an eligible late first view. [P40-12](../../openspec/changes/define-mobile-family-and-organization/specs/mobile-family-and-organization/spec.md#scenario-p40-12-set-both-service-deadlines) → T021 · [P40-13](../../openspec/changes/define-mobile-family-and-organization/specs/mobile-family-and-organization/spec.md#scenario-p40-13-resolve-notice-failure-or-cancellation) → T023

**SC-004** · Views are limited to the designated vaults for at most 24 hours after scheduled release. No viewing period starts from invitation acceptance.

**Order** · After T020, T021 and T022 may proceed together. Finish with T024.

## Evidence boundary

Record the same scope and one owner before and after transfer, distinct helper count, dispatch status by stage and absolute release and end times. Keep unconfirmed closure notices visible without extending access or claiming recall.

The [quickstart](quickstart.md) defines the planned walkthrough. Associate future results with the exact revision, scenario, supported client, expected and observed disposition, and any missing evidence. Separate synthetic checks from platform and physical evidence. A pending reply remains unknown until the original owner resolves it.

## File review

Compared with the local openPass code reference `c3ac81fc7463`. Present means a path exists in that snapshot. Proposed means it is absent there. Neither establishes behavior.

**31 source paths** · 14 present · 17 proposed · 10 shared across features. **19 planned test files** · 5 used by several tasks. No listed test path exists in this reference.

The final selector covers the planned filenames on paper. Preserve the individual checks and separate build requirements. No command was run against product code.

| Code-relative source | Reference | Tasks | Feature order |
| --- | --- | --- | --- |
| `src/human-vault/mobile/family-and-organization/membership-context.ts` | Proposed | T001 | 011 |
| `src/human-vault/mobile/family-and-organization/scope-review.ts` | Proposed | T002 | 011 |
| `src/human-vault/families.ts` | Present | T002, T005, T011 | 009 → 011 |
| `src/human-vault/organizations.ts` | Present | T002, T007, T008, T011 | 009 → 011 |
| `src/human-vault/mobile/family-and-organization/membership.ts` | Proposed | T003 | 011 |
| `src/human-vault/mobile/family-and-organization/administrative-review.ts` | Proposed | T004 | 011 |
| `src/human-vault/mobile/family-and-organization/family-invites.ts` | Proposed | T005 | 011 |
| `src/human-vault/web/family-page.mjs` | Present | T006, T014, T025 | 011 |
| `src/human-vault/web/organization-page.mjs` | Present | T006, T014, T025 | 011 |
| `src/human-vault/mobile/family-and-organization/domain-review.ts` | Proposed | T007 | 011 |
| `src/human-vault/shared-vaults.ts` | Present | T008 | 007 → 011 |
| `src/human-vault/server.ts` | Present | T009, T014, T019, T024 | 004 → 005 → 006 → 007 → 008 → 009 → 010 → 011 → 012 → 013 |
| `src/human-vault/web/vault.mjs` | Present | T009, T024 | 004 → 005 → 006 → 007 → 008 → 009 → 010 → 011 → 012 → 013 |
| `src/human-vault/web/shared-page.mjs` | Present | T009 | 007 → 011 |
| `src/human-vault/mobile/family-and-organization/ownership-request.ts` | Proposed | T010 | 011 |
| `src/human-vault/mobile/family-and-organization/ownership-transfer.ts` | Proposed | T011 | 011 |
| `src/human-vault/web/ownership-review.mjs` | Proposed | T012 | 011 |
| `src/human-vault/mobile/family-and-organization/ownership-results.ts` | Proposed | T013 | 011 |
| `src/human-vault/employee.ts` | Present | T013 | 011 |
| `src/human-vault/mobile/family-and-organization/assisted-recovery.ts` | Proposed | T015 | 011 |
| `src/human-vault/recovery-scope.ts` | Present | T016, T021 | 011 |
| `src/human-vault/mobile/family-and-organization/helper-roster.ts` | Proposed | T016 | 011 |
| `src/human-vault/web/managed-recovery.mjs` | Present | T017 | 011 |
| `src/human-vault/recovery-requests.ts` | Present | T018, T023 | 010 → 011 |
| `src/human-vault/recovery.ts` | Present | T018 | 004 → 010 → 011 |
| `src/human-vault/web/recovery-steps.mjs` | Proposed | T019 | 010 → 011 |
| `src/human-vault/mobile/family-and-organization/emergency-plan.ts` | Proposed | T020 | 011 |
| `src/human-vault/mobile/family-and-organization/beneficiary-plan.ts` | Proposed | T021 | 011 |
| `src/human-vault/web/emergency-plan.mjs` | Proposed | T022 | 011 |
| `src/human-vault/mobile/family-and-organization/emergency-release.ts` | Proposed | T023 | 011 |
| `src/human-vault/web/vault-lock.mjs` | Present | T024, T025 | 004 → 005 → 006 → 007 → 008 → 009 → 010 → 011 → 012 → 013 |

### Planned test ownership

| Approved test path | Tasks | Primary cases |
| --- | --- | --- |
| `tests/acceptance/mobile/family-and-organization/setup.test.ts` | T001 | 0 |
| `tests/acceptance/mobile/family-and-organization/foundation.test.ts` | T002 | 0 |
| `tests/acceptance/mobile/family-and-organization/us1-records.test.ts` | T003, T004 | 0 |
| `tests/acceptance/mobile/family-and-organization/us1-rules.test.ts` | T005, T007, T008 | 15 |
| `tests/browser/mobile/family-and-organization/us1-view.mjs` | T006 | 0 |
| `tests/browser/mobile/family-and-organization/us1-flow.mjs` | T009 | 0 |
| `tests/acceptance/mobile/family-and-organization/us2-records.test.ts` | T010 | 0 |
| `tests/acceptance/mobile/family-and-organization/us2-rules.test.ts` | T011, T013 | 7 |
| `tests/browser/mobile/family-and-organization/us2-view.mjs` | T012 | 0 |
| `tests/browser/mobile/family-and-organization/us2-flow.mjs` | T014 | 0 |
| `tests/acceptance/mobile/family-and-organization/us3-records.test.ts` | T015 | 0 |
| `tests/acceptance/mobile/family-and-organization/us3-rules.test.ts` | T016, T018 | 13 |
| `tests/browser/mobile/family-and-organization/us3-view.mjs` | T017 | 0 |
| `tests/browser/mobile/family-and-organization/us3-flow.mjs` | T019 | 0 |
| `tests/acceptance/mobile/family-and-organization/us4-records.test.ts` | T020 | 0 |
| `tests/acceptance/mobile/family-and-organization/us4-rules.test.ts` | T021, T023 | 14 |
| `tests/browser/mobile/family-and-organization/us4-view.mjs` | T022 | 0 |
| `tests/browser/mobile/family-and-organization/us4-flow.mjs` | T024 | 0 |
| `tests/browser/mobile/family-and-organization/finish.mjs` | T025 | 0 |

A zero identifies supporting work such as a record, view or integration check. It does not waive the linked story outcome. The primary case column counts scenario assignments, not completed tests.
