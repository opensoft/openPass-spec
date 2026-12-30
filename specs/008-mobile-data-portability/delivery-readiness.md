# 008 · Move and back up Personal

**openPass · Step 5 of 14 · Brett approved the written criteria · 2026-12-28 · Design and specification only · Implementation on hold**

[Combined approval](../../requirements/mobile-delivery-readiness.md#approved-decisions) · [Feature order](../../requirements/mobile-delivery-readiness.md#feature-order) · [Reviewer checklist](checklists/delivery-readiness.md) · [Delivery plan](delivery-plan.md) · [Approved scope](spec.md) · [OpenSpec](../../openspec/changes/define-mobile-data-portability/design.md)

**Dependent on 004, 005, 006.** The approved plan covers 3 stories, 21 open tasks and 31 primary cases. It leaves the exact delivery revision, responsible owner, client selection and execution decision open.

## First story

**Choose what actually enters Personal** · T001–T010 including setup and foundation · 16 primary cases

Return the same reviewed total to setup and Settings. Count saved rows as added plus updated. Unresolved rows prevent completion, even when every other row is accounted for.

**Scope to settle** · Specify reader and writer formats per client, artifact verification and the boundary between a readable export and a protected backup. A file choice or download is insufficient evidence of a verified copy.

| MVP only | Beta only | Future only | Multiple tiers |
| --- | --- | --- | --- |
| 0 | 16 | 0 | 0 |

These are first-story case counts by original preview tier. All first-story cases map to Beta previews. Client support still requires separate evidence. Use the [case evidence map](../../requirements/mobile-delivery-readiness/case-evidence.csv) for the exact routes and the [approved acceptance map](acceptance.md) for the full conditions.

| Criterion | Story | Primary task | Route tiers |
| --- | --- | --- | --- |
| [P36-08 · Reconcile a partial import](../../openspec/changes/define-mobile-data-portability/specs/mobile-data-portability/spec.md#scenario-p36-08-reconcile-a-partial-import) | US1 | T007 | Beta |
| [P36-10 · Verify encrypted output](../../openspec/changes/define-mobile-data-portability/specs/mobile-data-portability/spec.md#scenario-p36-10-verify-encrypted-output) | US1 | T008 | Beta |
| [P37-14 · Restore into a new private copy](../../openspec/changes/define-mobile-data-portability/specs/mobile-data-portability/spec.md#scenario-p37-14-restore-into-a-new-private-copy) | US3 | T018 | Beta, Future |

## Open decisions

| Open item | When it matters | Evidence still needed |
| --- | --- | --- |
| 3.1 | Scope review | Review of trade-offs, current authority and tiers, accessible names, cancellation, interrupted results and loss of access. |
| 3.2 | Before implementation | Named owner, revision, clients, tiers, dependencies, selected cases, evidence mapping and explicit exclusions. |
| 3.3 | Before implementation | Separate recorded product and security decisions for the selected scope. Build, device and release results remain independent. |

[OpenSpec 3.1, 3.2, 3.3](../../openspec/changes/define-mobile-data-portability/tasks.md#3-prepare-a-separate-implementation-handoff) · [Proposed reviewer roles](../../requirements/mobile-delivery-readiness/open-reviews.csv). No person has been assigned by this review. These items remain open after design approval.

## Dependency evidence

| Prior example | US1 reference | Boundary at entry | Approved receiving example |
| --- | --- | --- | --- |
| 004 · [M08-07](../../openspec/changes/define-mobile-onboarding/specs/mobile-onboarding/spec.md#scenario-m08-07-reconcile-an-interrupted-import) | [P36-08](../../openspec/changes/define-mobile-data-portability/specs/mobile-data-portability/spec.md#scenario-p36-08-reconcile-a-partial-import) · T007 | Lose the last row reply during setup. Reopen the same review in import and compare the unresolved count without repeating a write. | [P36-08](../../openspec/changes/define-mobile-data-portability/specs/mobile-data-portability/spec.md#scenario-p36-08-reconcile-a-partial-import) · US1 |
| 005 · [P08-12](../../openspec/changes/define-mobile-vault-items/specs/mobile-vault-items/spec.md#scenario-p08-12-apply-the-restricted-card-profile) | [P36-06](../../openspec/changes/define-mobile-data-portability/specs/mobile-data-portability/spec.md#scenario-p36-06-check-the-proposed-field-mapping) · T005 | Offer a restricted payment field in a mapped input. Omit it even if the source supplied a value. | [P36-06](../../openspec/changes/define-mobile-data-portability/specs/mobile-data-portability/spec.md#scenario-p36-06-check-the-proposed-field-mapping) · US1 |
| 006 · [P15-05](../../openspec/changes/define-mobile-organization-and-search/specs/mobile-organization-and-search/spec.md#scenario-p15-05-inspect-the-selected-revision) | [P36-07](../../openspec/changes/define-mobile-data-portability/specs/mobile-data-portability/spec.md#scenario-p36-07-resolve-duplicates-deliberately) · T005 | Advance the live revision after classifying duplicates. Suppress the stale update and retain the newer record. | [P36-07](../../openspec/changes/define-mobile-data-portability/specs/mobile-data-portability/spec.md#scenario-p36-07-resolve-duplicates-deliberately) · US1 |

The receiving examples already fall within US1. Each still needs evidence from both sides at the selected revisions. [Handoffs with task references](../../requirements/mobile-delivery-readiness/handoffs.csv).

## Evidence limits

| Story | Cases | Primary tasks | View | Flow | Cases spanning tiers |
| --- | --- | --- | --- | --- | --- |
| US1 | 16 | T005, T007, T008, T009 | T006 | T010 | 0 |
| US2 | 11 | T012, T014, T015 | T013 | T016 | 1 |
| US3 | 4 | T018 | T019 | T020 | 2 |

The approved coverage table gives 8 tasks primary cases. The other 13 support setup, records, views, flows or the final check. Keep the view and flow observations separate from the rule result. Retain [T021](tasks.md#phase-6--polish-and-cross-cutting-concerns) after the last story.

The final selectors cover 8 planned TypeScript files and 7 browser files by name. The default package test pattern omits the browser files. Retain a distinct browser result for the affected stories.

### Shared files outside direct dependencies

The following earlier features change a common file without supplying a direct product prerequisite. Reconcile the last accepted file revision before the receiving task and identify the earlier behavior needing another check.

| Path | Earlier task | Receiving task | When |
| --- | --- | --- | --- |
| `src/human-vault/server.ts` | 007/T020 | 008/T010 | US1 |
| `src/human-vault/store.ts` | 007/T012 | 008/T007 | US1 |
| `src/human-vault/web/vault-lock.mjs` | 007/T021 | 008/T021 | Close |
| `src/human-vault/web/vault-picker.mjs` | 007/T020 | 008/T020 | US3 |
| `src/human-vault/web/vault.mjs` | 007/T020 | 008/T010 | US1 |

[Complete shared file order](../../requirements/mobile-delivery-planning/shared-files.csv).

## Stop and resume

Keep a partial external file visibly unconfirmed and retain the last verified backup. A restored copy inherits no live sync or grants. A backup passphrase never serves as kit proof.

**Minimum record** · Record counts per operation and row disposition, destination revision, verification state and recovered-copy identity. Exclude source rows, readable files and archive contents. Uncertain output cannot justify pruning a known-good backup.

[Planned task coverage](tasks.md#acceptance-coverage) · [Later qualification](quickstart.md#later-qualification) · [Approved baseline](delivery-baseline.md) · [Evidence rules](../../requirements/mobile-delivery-readiness.md#e05)
