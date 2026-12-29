# 009 · Manage an account and its sessions

**openPass · Step 6 of 14 · Brett approved the written criteria · 2026-12-28 · Design and specification only · Implementation on hold**

[Combined approval](../../requirements/mobile-delivery-readiness.md#approved-decisions) · [Feature order](../../requirements/mobile-delivery-readiness.md#feature-order) · [Reviewer checklist](checklists/delivery-readiness.md) · [Delivery plan](delivery-plan.md) · [Approved scope](spec.md) · [OpenSpec](../../openspec/changes/define-mobile-account-controls/design.md)

**Dependent on 004, 007, 008.** The approved plan covers 3 stories, 21 open tasks and 62 primary cases. It leaves the exact delivery revision, responsible owner, client selection and execution decision open.

## First story

**Keep a viable way to sign in** · T001–T010 including setup and foundation · 29 primary cases

Keep the last approved sign-in route while changing methods and keep verification time independent of the vault lock. A session, registration and per-vault permission require distinct evidence.

**Scope to settle** · Identify the policy source for permitted sign-in methods, which service can attest current ownership and retention, and how the optional encrypted snapshot is identified. Unavailable ownership evidence blocks closure.

| MVP only | Beta only | Future only | Multiple tiers |
| --- | --- | --- | --- |
| 24 | 0 | 0 | 5 |

These are first-story case counts by original preview tier. A single tier cannot cover every original route in this first story. Use the [case evidence map](../../requirements/mobile-delivery-readiness/case-evidence.csv) for the exact routes and the [approved acceptance map](acceptance.md) for the full conditions.

| Criterion | Story | Primary task | Route tiers |
| --- | --- | --- | --- |
| [P27-25 · Keep the last approved sign in route](../../openspec/changes/define-mobile-account-controls/specs/mobile-account-controls/spec.md#scenario-p27-25-keep-the-last-approved-sign-in-route) | US1 | T005 | MVP |
| [P28-15 · Lock without resetting verification](../../openspec/changes/define-mobile-account-controls/specs/mobile-account-controls/spec.md#scenario-p28-15-lock-without-resetting-verification) | US1 | T008 | MVP |
| [P27-23 · Handle an unavailable ownership check](../../openspec/changes/define-mobile-account-controls/specs/mobile-account-controls/spec.md#scenario-p27-23-handle-an-unavailable-ownership-check) | US3 | T017 | MVP, Beta |

## Open decisions

| Open item | When it matters | Evidence still needed |
| --- | --- | --- |
| 3.1 | Scope review | Review of trade-offs, current authority and tiers, accessible names, cancellation, interrupted results and loss of access. |
| 3.2 | Before implementation | Named owner, revision, clients, tiers, dependencies, selected cases, evidence mapping and explicit exclusions. |
| 3.3 | Before implementation | Separate recorded product and security decisions for the selected scope. Build, device and release results remain independent. |

[OpenSpec 3.1, 3.2, 3.3](../../openspec/changes/define-mobile-account-controls/tasks.md#3-prepare-a-separate-implementation-handoff) · [Proposed reviewer roles](../../requirements/mobile-delivery-readiness/open-reviews.csv). No person has been assigned by this review. These items remain open after design approval.

## Dependency evidence

| Prior example | US1 reference | Boundary at entry | Approved receiving example |
| --- | --- | --- | --- |
| 004 · [M06-09](../../openspec/changes/define-mobile-onboarding/specs/mobile-onboarding/spec.md#scenario-m06-09-expire-a-verification-during-a-silent-check) | [P28-15](../../openspec/changes/define-mobile-account-controls/specs/mobile-account-controls/spec.md#scenario-p28-15-lock-without-resetting-verification) · T008 | Let the timer expire during a silent check. Return to Settings after lock and verify the same expired status. | [P28-15](../../openspec/changes/define-mobile-account-controls/specs/mobile-account-controls/spec.md#scenario-p28-15-lock-without-resetting-verification) · US1 |
| 007 · [P20-11](../../openspec/changes/define-mobile-sharing/specs/mobile-sharing/spec.md#scenario-p20-11-distinguish-direct-and-group-access) | [P27-04](../../openspec/changes/define-mobile-account-controls/specs/mobile-account-controls/spec.md#scenario-p27-04-open-the-signed-in-account) · T005 | Limit Settings to the active identity. Inventory and resolution of shared obligations stay outside this first decision. | [P27-14](../../openspec/changes/define-mobile-account-controls/specs/mobile-account-controls/spec.md#scenario-p27-14-inventory-consequences-before-deletion) · US3 |
| 008 · [P36-12](../../openspec/changes/define-mobile-data-portability/specs/mobile-data-portability/spec.md#scenario-p36-12-reject-a-stale-deletion-export) | [P27-04](../../openspec/changes/define-mobile-account-controls/specs/mobile-account-controls/spec.md#scenario-p27-04-open-the-signed-in-account) · T005 | Opening Settings requires no export. Keep deletion and acceptance of a snapshot receipt outside this increment. | [P27-24](../../openspec/changes/define-mobile-account-controls/specs/mobile-account-controls/spec.md#scenario-p27-24-decline-an-unavailable-export) · US3 |

The first-story references explain the earliest scope. Keep each later example at its assigned story. An early check cannot discharge it. [Handoffs with task references](../../requirements/mobile-delivery-readiness/handoffs.csv).

### Later returns

| Entry | Feature order | Condition still to prove |
| --- | --- | --- |
| P02.15 → P28.1 | 004 → 009 | Read current registrations without inferring session closure. |
| P30.1 | 009 → 012 | An inbox read can change unread status only. Recheck report eligibility and correction history in 012. |
| P30.4 | 009 → 012 | Require authenticated review of the current site and revision before opening 012. A notification never authorizes a change. |
| P30.11 | 009 → 012 | Expose only a generic public notice. After unlock recheck the active scope and retire stale results in 012. |

## Evidence limits

| Story | Cases | Primary tasks | View | Flow | Cases spanning tiers |
| --- | --- | --- | --- | --- | --- |
| US1 | 29 | T005, T007, T008, T009 | T006 | T010 | 5 |
| US2 | 22 | T012, T014 | T013 | T015 | 7 |
| US3 | 11 | T017, T019 | T018 | T020 | 3 |

The approved coverage table gives 8 tasks primary cases. The other 13 support setup, records, views, flows or the final check. Keep the view and flow observations separate from the rule result. Retain [T021](tasks.md#phase-6--polish-and-cross-cutting-concerns) after the last story.

The final selectors cover 8 planned TypeScript files and 7 browser files by name. The default package test pattern omits the browser files. Retain a distinct browser result for the affected stories.

## Stop and resume

Preserve the active session on an unrelated account switch. A read notice cannot complete remediation. Keep unconfirmed sign-outs and outstanding ownership visible.

**Minimum record** · Record per-session outcomes, remaining method count, account blockers and generic delivery counts by opaque site. Preserve an unknown fourth session independently. Retain no site, email address or login in public evidence.

[Planned task coverage](tasks.md#acceptance-coverage) · [Later qualification](quickstart.md#later-qualification) · [Approved baseline](delivery-baseline.md) · [Evidence rules](../../requirements/mobile-delivery-readiness.md#e05)
