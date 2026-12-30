# 007 · Share a login or a vault

**openPass · Step 4 of 14 · Brett approved the written criteria · 2026-12-28 · Design and specification only · Implementation on hold**

[Combined approval](../../requirements/mobile-delivery-readiness.md#approved-decisions) · [Feature order](../../requirements/mobile-delivery-readiness.md#feature-order) · [Reviewer checklist](checklists/delivery-readiness.md) · [Delivery plan](delivery-plan.md) · [Approved scope](spec.md) · [OpenSpec](../../openspec/changes/define-mobile-sharing/design.md)

**Dependent on 004, 005.** The approved plan covers 3 stories, 21 open tasks and 47 primary cases. It leaves the exact delivery revision, responsible owner, client selection and execution decision open.

## First story

**Close exactly one shared link** · T001–T008 including setup and foundation · 21 primary cases

Order the last authorized view against revocation and account for it once. Follow the effect through the sender and recipient without exposing either party’s unrelated items.

**Scope to settle** · Specify the authority that orders view and revoke, the selected snapshot and the outcome lookup after an interrupted response. Every first-story case touches Beta, including those also cited from MVP.

| MVP only | Beta only | Future only | Multiple tiers |
| --- | --- | --- | --- |
| 0 | 19 | 0 | 2 |

These are first-story case counts by original preview tier. A single tier cannot cover every original route in this first story. Use the [case evidence map](../../requirements/mobile-delivery-readiness/case-evidence.csv) for the exact routes and the [approved acceptance map](acceptance.md) for the full conditions.

| Criterion | Story | Primary task | Route tiers |
| --- | --- | --- | --- |
| [P18-08 · Deliver one authorized view](../../openspec/changes/define-mobile-sharing/specs/mobile-sharing/spec.md#scenario-p18-08-deliver-one-authorized-view) | US1 | T006 | Beta |
| [P18-11 · Order the last view against revocation](../../openspec/changes/define-mobile-sharing/specs/mobile-sharing/spec.md#scenario-p18-11-order-the-last-view-against-revocation) | US1 | T006 | Beta |
| [P20-13 · Complete rotation before resuming writes](../../openspec/changes/define-mobile-sharing/specs/mobile-sharing/spec.md#scenario-p20-13-complete-rotation-before-resuming-writes) | US3 | T019 | Beta |

## Open decisions

| Open item | When it matters | Evidence still needed |
| --- | --- | --- |
| 3.1 | Specification review complete | [P17–P20 authority, tiers and interaction review](../../openspec/changes/define-mobile-sharing/design.md#implementation-handoff-review). No delivery or qualification result. |
| 3.2 | Before implementation | Named owner, revision, clients, tiers, dependencies, selected cases, evidence mapping and explicit exclusions. |
| 3.3 | Before implementation | Separate recorded product and security decisions for the selected scope. Build, device and release results remain independent. |

[OpenSpec 3.1–3.3](../../openspec/changes/define-mobile-sharing/tasks.md#3-prepare-a-separate-implementation-handoff) · [Proposed reviewer roles](../../requirements/mobile-delivery-readiness/open-reviews.csv). Task 3.1 now records a specification-only review; 3.2 and 3.3 remain open. No delivery owner has been assigned by this review.

## Dependency evidence

| Prior example | US1 reference | Boundary at entry | Approved receiving example |
| --- | --- | --- | --- |
| 004 · [M09-05](../../openspec/changes/define-mobile-onboarding/specs/mobile-vault-directory/spec.md#scenario-m09-05-unlock-or-cancel) | [P18-08](../../openspec/changes/define-mobile-sharing/specs/mobile-sharing/spec.md#scenario-p18-08-deliver-one-authorized-view) · T006 | Match the signed-in recipient at delivery. Authorizing one view gives no authority to save a copy. | [P19-02](../../openspec/changes/define-mobile-sharing/specs/mobile-sharing/spec.md#scenario-p19-02-save-to-a-vault) · US2 |
| 005 · [P04-03](../../openspec/changes/define-mobile-vault-items/specs/mobile-vault-items/spec.md#scenario-p04-03-edit-the-saved-version) | [P18-05](../../openspec/changes/define-mobile-sharing/specs/mobile-sharing/spec.md#scenario-p18-05-limit-the-shared-snapshot) · T004 | Edit the login between snapshot review and issue. Require fresh selection of the eligible revision and fields. | [P18-05](../../openspec/changes/define-mobile-sharing/specs/mobile-sharing/spec.md#scenario-p18-05-limit-the-shared-snapshot) · US1 |

The first-story references explain the earliest scope. Keep each later example at its assigned story. An early check cannot discharge it. [Handoffs with task references](../../requirements/mobile-delivery-readiness/handoffs.csv).

## Evidence limits

| Story | Cases | Primary tasks | View | Flow | Cases spanning tiers |
| --- | --- | --- | --- | --- | --- |
| US1 | 21 | T004, T006, T007 | T005 | T008 | 2 |
| US2 | 11 | T010, T012 | T011 | T013 | 0 |
| US3 | 15 | T016, T018, T019 | T017 | T020 | 4 |

The approved coverage table gives 8 tasks primary cases. The other 13 support setup, records, views, flows or the final check. Keep the view and flow observations separate from the rule result. Retain [T021](tasks.md#phase-6--polish-and-cross-cutting-concerns) after the last story.

The final selectors cover 8 planned TypeScript files and 7 browser files by name. The default package test pattern omits the browser files. Retain a distinct browser result for the affected stories.

### Shared files outside direct dependencies

The following earlier features change a common file without supplying a direct product prerequisite. Reconcile the last accepted file revision before the receiving task and identify the earlier behavior needing another check.

| Path | Earlier task | Receiving task | When |
| --- | --- | --- | --- |
| `src/human-vault/server.ts` | 006/T020 | 007/T008 | US1 |
| `src/human-vault/store.ts` | 006/T019 | 007/T006 | US1 |
| `src/human-vault/web/vault-lock.mjs` | 006/T021 | 007/T021 | Close |
| `src/human-vault/web/vault-picker.mjs` | 006/T009 | 007/T013 | US2 |
| `src/human-vault/web/vault.mjs` | 006/T021 | 007/T008 | US1 |

[Complete shared file order](../../requirements/mobile-delivery-planning/shared-files.csv).

## Stop and resume

A lost response cannot spend another view. Keep a surviving direct grant separate from mandatory group policy. After final loss, preserve the write pause until required rotation is confirmed.

**Minimum record** · Retain a redacted link disposition, save outcome and effective role before and after removal. Include the paused-write interval. Never retain link secrets, vault keys or shared values.

[Planned task coverage](tasks.md#acceptance-coverage) · [Later qualification](quickstart.md#later-qualification) · [Approved baseline](delivery-baseline.md) · [Evidence rules](../../requirements/mobile-delivery-readiness.md#e05)
