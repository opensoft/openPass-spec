# 005 · Save and use private items

**openPass · Step 2 of 14 · Brett approved the written criteria · 2026-12-28 · Design and specification only · Implementation on hold**

[Combined approval](../../requirements/mobile-delivery-readiness.md#approved-decisions) · [Feature order](../../requirements/mobile-delivery-readiness.md#feature-order) · [Reviewer checklist](checklists/delivery-readiness.md) · [Delivery plan](delivery-plan.md) · [Approved scope](spec.md) · [OpenSpec](../../openspec/changes/define-mobile-vault-items/design.md)

**Dependent on 004.** The approved plan covers 3 stories, 21 open tasks and 83 primary cases. It leaves the exact delivery revision, responsible owner, client selection and execution decision open.

## First story

**Save a login and fill it once** · T001–T011 including setup and foundation · 33 primary cases

Use a website and a native app as separate recipients even when they share the same service name. A changed destination or signer invalidates consent before any transfer.

**Scope to settle** · Identify the supported browser origin and form rules separately from approved app package and current signing identity. A website association cannot supply native caller evidence.

| MVP only | Beta only | Future only | Multiple tiers |
| --- | --- | --- | --- |
| 33 | 0 | 0 | 0 |

These are first-story case counts by original preview tier. All first-story cases map to MVP previews. Client support still requires separate evidence. Use the [case evidence map](../../requirements/mobile-delivery-readiness/case-evidence.csv) for the exact routes and the [approved acceptance map](acceptance.md) for the full conditions.

| Criterion | Story | Primary task | Route tiers |
| --- | --- | --- | --- |
| [P06-04 · Verify the website](../../openspec/changes/define-mobile-vault-items/specs/mobile-vault-items/spec.md#scenario-p06-04-verify-the-website) | US1 | T009 | MVP |
| [P06-05 · Verify the Android app](../../openspec/changes/define-mobile-vault-items/specs/mobile-vault-items/spec.md#scenario-p06-05-verify-the-android-app) | US1 | T009 | MVP |
| [P04-08 · Handle concurrent or uncertain saves](../../openspec/changes/define-mobile-vault-items/specs/mobile-vault-items/spec.md#scenario-p04-08-handle-concurrent-or-uncertain-saves) | US1 | T006 | MVP |

## Open decisions

| Open item | When it matters | Evidence still needed |
| --- | --- | --- |
| 3.1 | Scope review | Review of trade-offs, current authority and tiers, accessible names, cancellation, interrupted results and loss of access. |
| 3.2 | Before implementation | Named owner, revision, clients, tiers, dependencies, selected cases, evidence mapping and explicit exclusions. |
| 3.3 | Before implementation | Separate recorded product and security decisions for the selected scope. Build, device and release results remain independent. |

[OpenSpec 3.1, 3.2, 3.3](../../openspec/changes/define-mobile-vault-items/tasks.md#3-prepare-a-separate-implementation-handoff) · [Proposed reviewer roles](../../requirements/mobile-delivery-readiness/open-reviews.csv). No person has been assigned by this review. These items remain open after design approval.

## Dependency evidence

| Prior example | US1 reference | Boundary at entry | Approved receiving example |
| --- | --- | --- | --- |
| 004 · [M09-05](../../openspec/changes/define-mobile-onboarding/specs/mobile-vault-directory/spec.md#scenario-m09-05-unlock-or-cancel) | [P05-02](../../openspec/changes/define-mobile-vault-items/specs/mobile-vault-items/spec.md#scenario-p05-02-save-one-login) · T008 | Cancel the unlock while the save sheet is open. The draft must lose its destination and make no write. | [P05-02](../../openspec/changes/define-mobile-vault-items/specs/mobile-vault-items/spec.md#scenario-p05-02-save-one-login) · US1 |

The receiving examples already fall within US1. Each still needs evidence from both sides at the selected revisions. [Handoffs with task references](../../requirements/mobile-delivery-readiness/handoffs.csv).

### Later returns

| Entry | Feature order | Condition still to prove |
| --- | --- | --- |
| P02.10 → P04.1 | 004 → 005 | Recheck the unlocked item and revision before opening details. |
| P02.11 | 004 → 005 | Keep the draft unavailable in 004 until 005 confirms P04-03 for the original login revision. |

## Evidence limits

| Story | Cases | Primary tasks | View | Flow | Cases spanning tiers |
| --- | --- | --- | --- | --- | --- |
| US1 | 33 | T006, T008, T009, T010 | T007 | T011 | 0 |
| US2 | 12 | T012, T014 | T013 | T015 | 0 |
| US3 | 38 | T016, T018, T019 | T017 | T020 | 0 |

The approved coverage table gives 9 tasks primary cases. The other 12 support setup, records, views, flows or the final check. Keep the view and flow observations separate from the rule result. Retain [T021](tasks.md#phase-6--polish-and-cross-cutting-concerns) after the last story.

The final selectors cover 6 planned TypeScript files and 7 browser files by name. The default package test pattern omits the browser files. Retain a distinct browser result for the affected stories.

**Native scope** · [T009](tasks.md#phase-3--user-story-1--save-a-login-and-fill-it-once-p1) `clients/android` · [T011](tasks.md#phase-3--user-story-1--save-a-login-and-fill-it-once-p1) `clients/android`. Build evidence must match each task’s resulting revision. A debug build cannot establish physical client behavior.

## Stop and resume

Return a conflict to the original masked draft for fresh review. Do not infer a successful save from a missing reply or copy site state into the vault silently.

**Minimum record** · Record the approved field names, caller verdict, operation reference and resulting revision count. Include a signer change and an ambiguous form. Exclude credentials, screenshots of values and card security codes.

[Planned task coverage](tasks.md#acceptance-coverage) · [Later qualification](quickstart.md#later-qualification) · [Approved baseline](delivery-baseline.md) · [Evidence rules](../../requirements/mobile-delivery-readiness.md#e05)
