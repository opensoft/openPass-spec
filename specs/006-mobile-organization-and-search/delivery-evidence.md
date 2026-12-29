# 006 · Find, organize and recover items

**openPass · Step 03 of 14 · Evidence plan approved by Brett · 2026-12-28 · Design and specification only**

[Evidence guide](../../requirements/mobile-delivery-evidence.md) · [Approved scope](delivery-scope.md) · [Dependency decisions](delivery-dependencies.md) · [Examples](delivery-handoff.md) · [Criteria](acceptance.md) · [Tasks](tasks.md)

**Fictional setup** · Use one authorized login shortcut and an independent source. Add a manual collection and a historical revision only in Next.

**Sources to check** · Current item, role and revision services. Compare item identity, source vault, role and head revision at the moment of use. Treat a remembered row as a reference only.

## Evidence by scope

| Review | Cases touched | Route and case rows | Behavior | Safeguards | Client observations |
| --- | --- | --- | --- | --- | --- |
| First | 14 | 27 | 27 | 0 | 27 |
| Through Next | 55 | 92 | 92 | 0 | 92 |

| Client | First | Next additions | Required distinction |
| --- | --- | --- | --- |
| WEB | 27 | 65 | Record browser and service separately. Include focus and status after the return. |

## Story observations

Counts below use original route and case rows before separating clients. Each linked example illustrates one selected row. Follow every applicable condition in [cases.csv](../../requirements/mobile-delivery-evidence/cases.csv) within the exact [client boundary](../../requirements/mobile-delivery-evidence/observations.csv). The full story title can include excluded work.

### US1 · Find the same item in several views

**First** · 18 behavior · [P16-07](../../openspec/changes/define-mobile-organization-and-search/specs/mobile-organization-and-search/spec.md#scenario-p16-07-run-an-eligible-shortcut) on P16.6 · **Next additions** · 12 behavior · [P11-01](../../openspec/changes/define-mobile-organization-and-search/specs/mobile-organization-and-search/spec.md#scenario-p11-01-create-and-edit) on P11.1

**Record** · Compare results and shortcuts for the same authorized item. In Next, compare manual collection membership before and after a move. **Interruption** · Withdraw one source grant between pages. Retire its result and preserve the other source. Recheck a stale undo against the current head.

No smart rules or inferred permission to move. Review T005, T006, T008, T009 for WEB only where the row matches.

### US2 · Use the code for the right login

**First** · — · **Next additions** · 42 behavior · [P13-02](../../openspec/changes/define-mobile-organization-and-search/specs/mobile-organization-and-search/spec.md#scenario-p13-02-reject-incomplete-setup) on P13.1

**Record** · Compare the chosen login and service with confirmed enrollment. Distinguish a current code from a pending pairing. **Interruption** · Cross a time window or switch similar accounts before use. Verify the prior selection cannot be delivered and no pending pairing counts as enabled.

Exclude seeds, codes and recovery material from all records. Review T011, T012, T013, T014, T015 for WEB only where the row matches.

### US3 · Recover the right version

**First** · 9 behavior · [P15-09](../../openspec/changes/define-mobile-organization-and-search/specs/mobile-organization-and-search/spec.md#scenario-p15-09-verify-permanent-removal) on P15.8 · **Next additions** · 11 behavior · [P15-06](../../openspec/changes/define-mobile-organization-and-search/specs/mobile-organization-and-search/spec.md#scenario-p15-06-restore-without-rewriting-history) on P15.3

**Record** · First compare the trash receipt and authorized destination. In Next require a new revision for a confirmed historical restore and preserved attribution. **Interruption** · Advance the head before confirmation or lose a deletion reply. Require a fresh comparison or original status lookup. Record no duplicate effect.

Keep permanent deletion independent of ordinary restore. Review T017, T018, T019, T020 for WEB only where the row matches.

## Dependencies and returns

| From | Producer → entry → joint case | First / through Next | Required comparison |
| --- | --- | --- | --- |
| [004](../004-mobile-onboarding/delivery-evidence.md) | M10-11 → P16-08 → P16-08 | Paired / Paired | Use the same lock event to retire search and the original vault view. |
| [005](../005-mobile-vault-items/delivery-evidence.md) | P04-08 → P11-11 → P15-06 | Absent / Paired | First may search the current login. Leave collection moves and version restoration unproved until the Next comparison. |

**Return records** · P13.2 → P04.1 (006 to 006), P14.1 → P03.1 (006 to 006), P15.10 → P03.1 (006 to 006), P16.1 → P03.1 (006 to 006), P16.7 → P02.1 (006 to 006). Check both the original and stale return. The originating product holds the plan.

Use [joint.csv](../../requirements/mobile-delivery-evidence/joint.csv) for separate entry, client and authority results. A local return leaves the joint outcome open. Revisit earlier records if permissions, operation or revision change.

## Required comparisons

| Review | Tasks | Distinct TS / browser / Python paths | Direct decisions | Earlier decisions to repeat | File transitions in scope |
| --- | --- | --- | --- | --- | --- |
| First | 12 | 6 / 5 / 0 | F006-T002, F006-T006, F006-T008, F006-T009, F006-T016, F006-T018, F006-T019, F006-T020 | — | 6 |
| Through Next | 20 | 8 / 7 / 0 | N006-T002, N006-T008 | T006, T009, T016, T018, T019, T020 | 7 |

**Independent branch** · If the separate incident revision enters a future comparison, recheck src/human-vault/server.ts at T009, T015, T020. Limit the claim to the applicable tasks and repeat affected later checks. No branch evidence is imported.

Trace each [task](../../requirements/mobile-delivery-evidence/checks.csv) to its retained predecessors and peer, including inherited restrictions. For each [recheck](../../requirements/mobile-delivery-evidence/rechecks.csv), compare the accepted input and receiving revision. Keep earlier results separate. A missing original result prevents credit for the dependent effect.

## Review status

| Open item | Timing | Proposed reviewer |
| --- | --- | --- |
| [3.1](../../openspec/changes/define-mobile-organization-and-search/tasks.md) | Scope review | Product and design reviewers |
| [3.2](../../openspec/changes/define-mobile-organization-and-search/tasks.md) | Before implementation | Delivery owner to be named |
| [3.3](../../openspec/changes/define-mobile-organization-and-search/tasks.md) | Before implementation | Product and security reviewers |

Brett approved this evidence plan on 2026-12-28 under [EP01–EP06](../../requirements/mobile-delivery-evidence.md#approved-decisions) for design and specification only. Preserve every [open obligation](../../requirements/mobile-delivery-evidence/reviews.csv). No candidate, owner or product result is recorded. Keep the [observation worksheet](../../requirements/mobile-delivery-evidence/observation.md) blank.

Previous [005](../005-mobile-vault-items/delivery-evidence.md) · Next feature [007](../007-mobile-sharing/delivery-evidence.md)
