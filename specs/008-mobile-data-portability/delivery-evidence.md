# 008 · Move and back up Personal

**openPass · Step 05 of 14 · Evidence plan approved by Brett · 2026-12-28 · Design and specification only**

[Evidence guide](../../requirements/mobile-delivery-evidence.md) · [Approved scope](delivery-scope.md) · [Dependency decisions](delivery-dependencies.md) · [Examples](delivery-handoff.md) · [Criteria](acceptance.md) · [Tasks](tasks.md)

**Fictional setup** · Prepare a fictional supported file with one new row, one ambiguous match and one approved update. Keep a second unsupported file, a verified backup and a newer live copy.

**Sources to check** · Import ledger, backup destination and restore receipt issuer. Match file identity, destination and reviewed revisions. Preserve the last verified copy and keep restore separate from sync if the original receipt is uncertain.

## Evidence by scope

| Review | Cases touched | Route and case rows | Behavior | Safeguards | Client observations |
| --- | --- | --- | --- | --- | --- |
| First | 0 | 0 | 0 | 0 | 0 |
| Through Next | 19 | 57 | 51 | 6 | 57 |

| Client | First | Next additions | Required distinction |
| --- | --- | --- | --- |
| WEB | 0 | 57 | Record browser and service separately. Include focus and status after the return. |

## Story observations

Counts below use original route and case rows before separating clients. Each linked example illustrates one selected row. Follow every applicable condition in [cases.csv](../../requirements/mobile-delivery-evidence/cases.csv) within the exact [client boundary](../../requirements/mobile-delivery-evidence/observations.csv). The full story title can include excluded work.

### US1 · Choose what actually enters Personal

**First** · — · **Next additions** · 40 behavior · [P36-02](../../openspec/changes/define-mobile-data-portability/specs/mobile-data-portability/spec.md#scenario-p36-02-commit-a-reviewed-selection) on P36.8 and 6 limit · [P36-12](../../openspec/changes/define-mobile-data-portability/specs/mobile-data-portability/spec.md#scenario-p36-12-reject-a-stale-deletion-export) on P36.13

**Record** · Compare browser CSV rows with added, updated, skipped, failed and unresolved counts. Record excluded categories and the exact destination. **Interruption** · Interrupt after a partial commit. On return reconcile the same input and account for every reviewed row once. Reject stale export context.

No vendor readers, readable export, deletion or duplicate import. Review T005, T006, T007, T008, T009, T010 for WEB only where the row matches.

### US2 · Keep a verifiable backup history

**First** · — · **Next additions** · 1 behavior · [P37-09](../../openspec/changes/define-mobile-data-portability/specs/mobile-data-portability/spec.md#scenario-p37-09-open-a-historical-backup-privately) on P37.14

**Record** · For P37-09 compare only generation alias, protected status, verification and permitted recovery proof. **Interruption** · Choose a corrupt or unavailable generation. Record zero replacement of the present vault and no unlock of another generation.

No scheduling, background run, live sync or retention change. Review T013, T014, T016 for WEB only where the row matches.

### US3 · Restore without overwriting live data

**First** · — · **Next additions** · 10 behavior · [P37-14](../../openspec/changes/define-mobile-data-portability/specs/mobile-data-portability/spec.md#scenario-p37-14-restore-into-a-new-private-copy) on P37.14

**Record** · Compare a restore receipt with one new private copy. Check the original vault, grants and synchronization state independently. **Interruption** · Lose the reply before navigating back. Query the original receipt. Require zero duplicate copies, overwritten records or inherited grants.

No live merge or restoration of authority. Review T018, T019, T020 for WEB only where the row matches.

## Dependencies and returns

| From | Producer → entry → joint case | First / through Next | Required comparison |
| --- | --- | --- | --- |
| [004](../004-mobile-onboarding/delivery-evidence.md) | M08-07 → P36-08 → P36-08 | Absent / Paired | In Next share one import receipt between setup and portability. Retain an unresolved row across interruption. |
| [005](../005-mobile-vault-items/delivery-evidence.md) | P08-12 → P36-06 → P36-06 | Absent / Limit | Use the Next exclusion for forbidden fields at mapping. Do not claim that a payment editor or checkout is selected. |
| [006](../006-mobile-organization-and-search/delivery-evidence.md) | P15-05 → P36-07 → P36-07 | Absent / Paired | Compare the original head before choosing an update. If it changed, require a fresh duplicate decision. |

**Return records** · P37.15 → P36.18 (008 to 008). Check both the original and stale return. The originating product holds the plan.

Use [joint.csv](../../requirements/mobile-delivery-evidence/joint.csv) for separate entry, client and authority results. A local return leaves the joint outcome open. Revisit earlier records if permissions, operation or revision change.

## Required comparisons

| Review | Tasks | Distinct TS / browser / Python paths | Direct decisions | Earlier decisions to repeat | File transitions in scope |
| --- | --- | --- | --- | --- | --- |
| First | 0 | 0 / 0 / 0 | — | — | 0 |
| Through Next | 19 | 8 / 7 / 0 | N008-T013, N008-T014, N008-T016 | — | 8 |

**Independent branch** · If the separate incident revision enters a future comparison, recheck src/human-vault/server.ts at T010, T016, T020. Limit the claim to the applicable tasks and repeat affected later checks. No branch evidence is imported.

Trace each [task](../../requirements/mobile-delivery-evidence/checks.csv) to its retained predecessors and peer, including inherited restrictions. For each [recheck](../../requirements/mobile-delivery-evidence/rechecks.csv), compare the accepted input and receiving revision. Keep earlier results separate. A missing original result prevents credit for the dependent effect.

## Review status

| Open item | Timing | Proposed reviewer |
| --- | --- | --- |
| [3.1](../../openspec/changes/define-mobile-data-portability/tasks.md) | Scope review | Product and design reviewers |
| [3.2](../../openspec/changes/define-mobile-data-portability/tasks.md) | Before implementation | Delivery owner to be named |
| [3.3](../../openspec/changes/define-mobile-data-portability/tasks.md) | Before implementation | Product and security reviewers |

Brett approved this evidence plan on 2026-12-28 under [EP01–EP06](../../requirements/mobile-delivery-evidence.md#approved-decisions) for design and specification only. Preserve every [open obligation](../../requirements/mobile-delivery-evidence/reviews.csv). No candidate, owner or product result is recorded. Keep the [observation worksheet](../../requirements/mobile-delivery-evidence/observation.md) blank.

Previous [007](../007-mobile-sharing/delivery-evidence.md) · Next feature [009](../009-mobile-account-controls/delivery-evidence.md)
