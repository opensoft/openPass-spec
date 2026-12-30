# 011 · Manage membership, succession and recovery

**openPass · Step 8 of 14 · Brett approved the written criteria · 2026-12-28 · Design and specification only · Implementation on hold**

[Combined approval](../../requirements/mobile-delivery-readiness.md#approved-decisions) · [Feature order](../../requirements/mobile-delivery-readiness.md#feature-order) · [Reviewer checklist](checklists/delivery-readiness.md) · [Delivery plan](delivery-plan.md) · [Approved scope](spec.md) · [OpenSpec](../../openspec/changes/define-mobile-family-and-organization/design.md)

**Dependent on 007, 009, 010.** The approved plan covers 4 stories, 25 open tasks and 49 primary cases. It leaves the exact delivery revision, responsible owner, client selection and execution decision open.

## First story

**Understand what membership grants** · T001–T009 including setup and foundation · 15 primary cases

Separate acceptance of a household invitation from company membership, vault grants and succession. Losing an optional Viewer path may leave an eligible direct Editor grant intact.

**Scope to settle** · Record the exact household or company, service policy, eligible successor and active administrator minimum. Identify whether a group supplies an independent path or is required by policy.

| MVP only | Beta only | Future only | Multiple tiers |
| --- | --- | --- | --- |
| 0 | 5 | 8 | 2 |

These are first-story case counts by original preview tier. A single tier cannot cover every original route in this first story. Use the [case evidence map](../../requirements/mobile-delivery-readiness/case-evidence.csv) for the exact routes and the [approved acceptance map](acceptance.md) for the full conditions.

| Criterion | Story | Primary task | Route tiers |
| --- | --- | --- | --- |
| [P38-07 · Resolve the original invitation once](../../openspec/changes/define-mobile-family-and-organization/specs/mobile-family-and-organization/spec.md#scenario-p38-07-resolve-the-original-invitation-once) | US1 | T005 | Beta |
| [P38-12 · Compare effective group permissions](../../openspec/changes/define-mobile-family-and-organization/specs/mobile-family-and-organization/spec.md#scenario-p38-12-compare-effective-group-permissions) | US1 | T008 | Future |
| [P38-16 · Verify the intended successor independently](../../openspec/changes/define-mobile-family-and-organization/specs/mobile-family-and-organization/spec.md#scenario-p38-16-verify-the-intended-successor-independently) | US2 | T011 | Beta, Future |

## Open decisions

| Open item | When it matters | Evidence still needed |
| --- | --- | --- |
| 3.1 | Scope review | Review of trade-offs, current authority and tiers, accessible names, cancellation, interrupted results and loss of access. |
| 3.2 | Before implementation | Named owner, revision, clients, tiers, dependencies, selected cases, evidence mapping and explicit exclusions. |
| 3.3 | Before implementation | Separate recorded product and security decisions for the selected scope. Build, device and release results remain independent. |

[OpenSpec 3.1, 3.2, 3.3](../../openspec/changes/define-mobile-family-and-organization/tasks.md#3-prepare-a-separate-implementation-handoff) · [Proposed reviewer roles](../../requirements/mobile-delivery-readiness/open-reviews.csv). No person has been assigned by this review. These items remain open after design approval.

## Dependency evidence

| Prior example | US1 reference | Boundary at entry | Approved receiving example |
| --- | --- | --- | --- |
| 007 · [P20-11](../../openspec/changes/define-mobile-sharing/specs/mobile-sharing/spec.md#scenario-p20-11-distinguish-direct-and-group-access) | [P38-12](../../openspec/changes/define-mobile-family-and-organization/specs/mobile-family-and-organization/spec.md#scenario-p38-12-compare-effective-group-permissions) · T008 | Remove the optional Design team path while an eligible direct Editor grant survives. Repeat with mandatory membership and compare the effective result. | [P38-12](../../openspec/changes/define-mobile-family-and-organization/specs/mobile-family-and-organization/spec.md#scenario-p38-12-compare-effective-group-permissions) · US1 |
| 009 · [P27-16](../../openspec/changes/define-mobile-account-controls/specs/mobile-account-controls/spec.md#scenario-p27-16-preserve-company-admin-coverage-on-exit) | [P38-14](../../openspec/changes/define-mobile-family-and-organization/specs/mobile-family-and-organization/spec.md#scenario-p38-14-protect-admin-duties-and-minimum-coverage) · T008 | Require the current roster and the administrator minimum before changing duties. Recheck separately at voluntary exit. | [P38-22](../../openspec/changes/define-mobile-family-and-organization/specs/mobile-family-and-organization/spec.md#scenario-p38-22-recheck-a-departing-administrator) · US2 |
| 010 · [P33-08](../../openspec/changes/define-mobile-access-continuity/specs/mobile-access-continuity/spec.md#scenario-p33-08-enroll-only-by-choice) | [P38-05](../../openspec/changes/define-mobile-family-and-organization/specs/mobile-family-and-organization/spec.md#scenario-p38-05-open-the-current-directory) · T005 | A directory entry identifies a role only. Withhold helper authority pending replacement-specific proof in recovery. | [P39-13](../../openspec/changes/define-mobile-family-and-organization/specs/mobile-family-and-organization/spec.md#scenario-p39-13-consume-one-approved-recovery) · US3 |

The first-story references explain the earliest scope. Keep each later example at its assigned story. An early check cannot discharge it. [Handoffs with task references](../../requirements/mobile-delivery-readiness/handoffs.csv).

## Evidence limits

| Story | Cases | Primary tasks | View | Flow | Cases spanning tiers |
| --- | --- | --- | --- | --- | --- |
| US1 | 15 | T005, T007, T008 | T006 | T009 | 2 |
| US2 | 7 | T011, T013 | T012 | T014 | 2 |
| US3 | 13 | T016, T018 | T017 | T019 | 0 |
| US4 | 14 | T021, T023 | T022 | T024 | 0 |

The approved coverage table gives 9 tasks primary cases. The other 16 support setup, records, views, flows or the final check. Keep the view and flow observations separate from the rule result. Retain [T025](tasks.md#phase-7--polish-and-cross-cutting-concerns) after the last story.

The final selectors cover 10 planned TypeScript files and 9 browser files by name. The default package test pattern omits the browser files. Retain a distinct browser result for the affected stories.

## Stop and resume

The current owner remains until fresh verified acceptance. The outgoing household owner becomes a Member and the outgoing company owner an ordinary Admin. Preserve separate custody, recovery and emergency permissions.

**Minimum record** · Record the same scope and one owner before and after transfer, distinct helper count, dispatch status by stage and absolute release and end times. Keep unconfirmed closure notices visible without extending access or claiming recall.

[Planned task coverage](tasks.md#acceptance-coverage) · [Later qualification](quickstart.md#later-qualification) · [Approved baseline](delivery-baseline.md) · [Evidence rules](../../requirements/mobile-delivery-readiness.md#e05)
