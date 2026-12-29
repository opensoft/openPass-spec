# 006 · Find, organize and recover items

**openPass · Step 3 of 14 · Brett approved the written criteria · 2026-12-28 · Design and specification only · Implementation on hold**

[Combined approval](../../requirements/mobile-delivery-readiness.md#approved-decisions) · [Feature order](../../requirements/mobile-delivery-readiness.md#feature-order) · [Reviewer checklist](checklists/delivery-readiness.md) · [Delivery plan](delivery-plan.md) · [Approved scope](spec.md) · [OpenSpec](../../openspec/changes/define-mobile-organization-and-search/design.md)

**Dependent on 004, 005.** The approved plan covers 3 stories, 21 open tasks and 67 primary cases. It leaves the exact delivery revision, responsible owner, client selection and execution decision open.

## First story

**Find the same item in several views** · T001–T009 including setup and foundation · 33 primary cases

One item may appear in several views. The evidence needs the source vault and revision so a lock or grant change cannot be hidden by an identical local identifier elsewhere.

**Scope to settle** · Collection edits, smart rules and ordinary search share a story but span three tiers. Identify which route families are in scope before interpreting a search result as proof for a rule.

| MVP only | Beta only | Future only | Multiple tiers |
| --- | --- | --- | --- |
| 9 | 12 | 12 | 0 |

These are first-story case counts by original preview tier. A single tier cannot cover every original route in this first story. Use the [case evidence map](../../requirements/mobile-delivery-readiness/case-evidence.csv) for the exact routes and the [approved acceptance map](acceptance.md) for the full conditions.

| Criterion | Story | Primary task | Route tiers |
| --- | --- | --- | --- |
| [P11-11 · Recheck access and interrupted changes](../../openspec/changes/define-mobile-organization-and-search/specs/mobile-organization-and-search/spec.md#scenario-p11-11-recheck-access-and-interrupted-changes) | US1 | T005 | Beta |
| [P16-08 · Resolve a locked source](../../openspec/changes/define-mobile-organization-and-search/specs/mobile-organization-and-search/spec.md#scenario-p16-08-resolve-a-locked-source) | US1 | T008 | MVP |
| [P15-06 · Restore without rewriting history](../../openspec/changes/define-mobile-organization-and-search/specs/mobile-organization-and-search/spec.md#scenario-p15-06-restore-without-rewriting-history) | US3 | T017 | Beta |

## Open decisions

| Open item | When it matters | Evidence still needed |
| --- | --- | --- |
| 3.1 | Scope review | Review of trade-offs, current authority and tiers, accessible names, cancellation, interrupted results and loss of access. |
| 3.2 | Before implementation | Named owner, revision, clients, tiers, dependencies, selected cases, evidence mapping and explicit exclusions. |
| 3.3 | Before implementation | Separate recorded product and security decisions for the selected scope. Build, device and release results remain independent. |

[OpenSpec 3.1, 3.2, 3.3](../../openspec/changes/define-mobile-organization-and-search/tasks.md#3-prepare-a-separate-implementation-handoff) · [Proposed reviewer roles](../../requirements/mobile-delivery-readiness/open-reviews.csv). No person has been assigned by this review. These items remain open after design approval.

## Dependency evidence

| Prior example | US1 reference | Boundary at entry | Approved receiving example |
| --- | --- | --- | --- |
| 004 · [M10-11](../../openspec/changes/define-mobile-onboarding/specs/mobile-vault-contents/spec.md#scenario-m10-11-lock-and-retire-the-view) | [P16-08](../../openspec/changes/define-mobile-organization-and-search/specs/mobile-organization-and-search/spec.md#scenario-p16-08-resolve-a-locked-source) · T008 | Lock one vault after a search has returned. Require a fresh unlock for its result and retain the other vault’s scope. | [P16-08](../../openspec/changes/define-mobile-organization-and-search/specs/mobile-organization-and-search/spec.md#scenario-p16-08-resolve-a-locked-source) · US1 |
| 005 · [P04-08](../../openspec/changes/define-mobile-vault-items/specs/mobile-vault-items/spec.md#scenario-p04-08-handle-concurrent-or-uncertain-saves) | [P11-11](../../openspec/changes/define-mobile-organization-and-search/specs/mobile-organization-and-search/spec.md#scenario-p11-11-recheck-access-and-interrupted-changes) · T005 | Apply current item eligibility before moving any reference. A confirmed move says nothing about restoration of an older version. | [P15-06](../../openspec/changes/define-mobile-organization-and-search/specs/mobile-organization-and-search/spec.md#scenario-p15-06-restore-without-rewriting-history) · US3 |

The first-story references explain the earliest scope. Keep each later example at its assigned story. An early check cannot discharge it. [Handoffs with task references](../../requirements/mobile-delivery-readiness/handoffs.csv).

## Evidence limits

| Story | Cases | Primary tasks | View | Flow | Cases spanning tiers |
| --- | --- | --- | --- | --- | --- |
| US1 | 33 | T005, T007, T008 | T006 | T009 | 0 |
| US2 | 24 | T011, T013, T014 | T012 | T015 | 4 |
| US3 | 10 | T017, T019 | T018 | T020 | 1 |

The approved coverage table gives 8 tasks primary cases. The other 13 support setup, records, views, flows or the final check. Keep the view and flow observations separate from the rule result. Retain [T021](tasks.md#phase-6--polish-and-cross-cutting-concerns) after the last story.

The final selectors cover 8 planned TypeScript files and 7 browser files by name. The default package test pattern omits the browser files. Retain a distinct browser result for the affected stories.

## Stop and resume

Keep inaccessible references out of derived views. A restored item must retain its lineage and gain a new revision. A move or filter result cannot establish restoration.

**Minimum record** · Record the source generation, count of surviving authorized references and revision lineage using fictional labels. Keep search text, recovery values and active codes out of retained evidence.

[Planned task coverage](tasks.md#acceptance-coverage) · [Later qualification](quickstart.md#later-qualification) · [Approved baseline](delivery-baseline.md) · [Evidence rules](../../requirements/mobile-delivery-readiness.md#e05)
