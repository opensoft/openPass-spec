# 010 · Recover access and limit device exposure

**openPass · Step 7 of 14 · Brett approved the written criteria · 2026-12-28 · Design and specification only · Implementation on hold**

[Combined approval](../../requirements/mobile-delivery-readiness.md#approved-decisions) · [Feature order](../../requirements/mobile-delivery-readiness.md#feature-order) · [Reviewer checklist](checklists/delivery-readiness.md) · [Delivery plan](delivery-plan.md) · [Approved scope](spec.md) · [OpenSpec](../../openspec/changes/define-mobile-access-continuity/design.md)

**Dependent on 004, 005, 008, 009.** The approved plan covers 3 stories, 22 open tasks and 64 primary cases. It leaves the exact delivery revision, responsible owner, client selection and execution decision open.

## First story

**Recover the original vault** · T001–T010 including setup and foundation · 24 primary cases

Reconcile which kit is active before trying another recovery. Recovering the original Personal vault and containing the previous registration require separate receipts.

**Scope to settle** · Identify the original owner proof, authority for activation status and source of reliable elapsed time per client. Keep the last refresh limit and managed travel exclusions independent.

| MVP only | Beta only | Future only | Multiple tiers |
| --- | --- | --- | --- |
| 24 | 0 | 0 | 0 |

These are first-story case counts by original preview tier. All first-story cases map to MVP previews. Client support still requires separate evidence. Use the [case evidence map](../../requirements/mobile-delivery-readiness/case-evidence.csv) for the exact routes and the [approved acceptance map](acceptance.md) for the full conditions.

| Criterion | Story | Primary task | Route tiers |
| --- | --- | --- | --- |
| [P31-03 · Resolve uncertainty](../../openspec/changes/define-mobile-access-continuity/specs/mobile-access-continuity/spec.md#scenario-p31-03-resolve-uncertainty) | US1 | T006 | MVP |
| [P33-05 · Contain the previous phone](../../openspec/changes/define-mobile-access-continuity/specs/mobile-access-continuity/spec.md#scenario-p33-05-contain-the-previous-phone) | US1 | T009 | MVP |
| [P35-15 · Receive a travel exclusion on reconnect](../../openspec/changes/define-mobile-access-continuity/specs/mobile-access-continuity/spec.md#scenario-p35-15-receive-a-travel-exclusion-on-reconnect) | US3 | T019 | Future |

## Open decisions

| Open item | When it matters | Evidence still needed |
| --- | --- | --- |
| 3.1 | Scope review | Review of trade-offs, current authority and tiers, accessible names, cancellation, interrupted results and loss of access. |
| 3.2 | Before implementation | Named owner, revision, clients, tiers, dependencies, selected cases, evidence mapping and explicit exclusions. |
| 3.3 | Before implementation | Separate recorded product and security decisions for the selected scope. Build, device and release results remain independent. |

[OpenSpec 3.1, 3.2, 3.3](../../openspec/changes/define-mobile-access-continuity/tasks.md#3-prepare-a-separate-implementation-handoff) · [Proposed reviewer roles](../../requirements/mobile-delivery-readiness/open-reviews.csv). No person has been assigned by this review. These items remain open after design approval.

## Dependency evidence

| Prior example | US1 reference | Boundary at entry | Approved receiving example |
| --- | --- | --- | --- |
| 004 · [M07-07](../../openspec/changes/define-mobile-onboarding/specs/mobile-onboarding/spec.md#scenario-m07-07-lose-the-activation-reply) | [P31-03](../../openspec/changes/define-mobile-access-continuity/specs/mobile-access-continuity/spec.md#scenario-p31-03-resolve-uncertainty) · T006 | Drop the activation reply and enter recovery. Resolve which kit is current before another activation or use. | [P31-03](../../openspec/changes/define-mobile-access-continuity/specs/mobile-access-continuity/spec.md#scenario-p31-03-resolve-uncertainty) · US1 |
| 005 · [P07-03](../../openspec/changes/define-mobile-vault-items/specs/mobile-vault-items/spec.md#scenario-p07-03-interrupt-a-file-change) | [P33-06](../../openspec/changes/define-mobile-access-continuity/specs/mobile-access-continuity/spec.md#scenario-p33-06-locate-the-existing-personal-vault) · T008 | Preserve the original vault identity. Regained access supplies no proof that an attachment qualifies for offline storage. | [P34-05](../../openspec/changes/define-mobile-access-continuity/specs/mobile-access-continuity/spec.md#scenario-p34-05-review-the-phone-and-eligible-scope) · US3 |
| 008 · [P36-14](../../openspec/changes/define-mobile-data-portability/specs/mobile-data-portability/spec.md#scenario-p36-14-reject-the-wrong-kind-of-archive) | [P31-14](../../openspec/changes/define-mobile-access-continuity/specs/mobile-access-continuity/spec.md#scenario-p31-14-identify-the-correct-recovery-material) · T006 | Present a backup at kit recovery. Offer the separate restore path without accepting it as owner proof. | [P31-14](../../openspec/changes/define-mobile-access-continuity/specs/mobile-access-continuity/spec.md#scenario-p31-14-identify-the-correct-recovery-material) · US1 |
| 009 · [P28-13](../../openspec/changes/define-mobile-account-controls/specs/mobile-account-controls/spec.md#scenario-p28-13-reconcile-uncertain-device-changes) | [P33-05](../../openspec/changes/define-mobile-access-continuity/specs/mobile-access-continuity/spec.md#scenario-p33-05-contain-the-previous-phone) · T009 | Separate the recovered phone from the missing registration. Keep unconfirmed containment visible on return. | [P32-02](../../openspec/changes/define-mobile-access-continuity/specs/mobile-access-continuity/spec.md#scenario-p32-02-report-partial-containment) · US2 |

The first-story references explain the earliest scope. Keep each later example at its assigned story. An early check cannot discharge it. [Handoffs with task references](../../requirements/mobile-delivery-readiness/handoffs.csv).

### Later returns

| Entry | Feature order | Condition still to prove |
| --- | --- | --- |
| P01.12 → P31.1 | 004 → 010 | Keep kit setup unconfirmed until the owner returns its receipt. |
| P02.13 → P31.1 | 004 → 010 | Keep kit setup unconfirmed until the owner returns its receipt. |
| P02.14 → P31.9 | 004 → 010 | Recovery still requires the owner proofs for the original vault. |
| P02.16 → P34.1 | 004 → 010 | No local access before separate offline enrollment. |

## Evidence limits

| Story | Cases | Primary tasks | View | Flow | Cases spanning tiers |
| --- | --- | --- | --- | --- | --- |
| US1 | 24 | T006, T008, T009 | T007 | T010 | 0 |
| US2 | 10 | T011, T013 | T012 | T014 | 3 |
| US3 | 30 | T016, T018, T019, T020 | T017 | T021 | 0 |

The approved coverage table gives 9 tasks primary cases. The other 13 support setup, records, views, flows or the final check. Keep the view and flow observations separate from the rule result. Retain [T022](tasks.md#phase-6--polish-and-cross-cutting-concerns) after the last story.

The final selectors cover 7 planned TypeScript files and 7 browser files by name. The default package test pattern omits the browser files. Retain a distinct browser result for the affected stories.

**Native scope** · [T022](tasks.md#phase-6--polish-and-cross-cutting-concerns) `clients/android-vault`. Build evidence must match each task’s resulting revision. A debug build cannot establish physical client behavior.

## Stop and resume

If the original proof or time is unavailable, keep the copy locked. Never report a wipe from a request. Withhold queued writes until eligibility is known and preserve the stricter travel rule.

**Minimum record** · Record active kit identity by fictional alias, enrollment result, last authorized refresh, pending edit counts and distinct removal receipts. Keep kit values, owner proofs, device secrets and cache contents private.

[Planned task coverage](tasks.md#acceptance-coverage) · [Later qualification](quickstart.md#later-qualification) · [Approved baseline](delivery-baseline.md) · [Evidence rules](../../requirements/mobile-delivery-readiness.md#e05)
