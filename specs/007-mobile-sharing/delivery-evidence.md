# 007 · Share a login or a vault

**openPass · Step 04 of 14 · Evidence plan approved by Brett · 2026-12-28 · Design and specification only**

[Evidence guide](../../requirements/mobile-delivery-evidence.md) · [Approved scope](delivery-scope.md) · [Dependency decisions](delivery-dependencies.md) · [Examples](delivery-handoff.md) · [Criteria](acceptance.md) · [Tasks](tasks.md)

**Fictional setup** · Use two links to one fictional recipient, one remaining view and an owner-managed vault. An independent grant can survive loss of another path. No group edits.

**Sources to check** · Sharing service for view order, destination vault for a copy and vault owner for access changes. Resolve the original link, receipt or roster revision. A delivery receipt cannot confirm a saved copy. Do not allow another write during a required key update.

## Evidence by scope

| Review | Cases touched | Route and case rows | Behavior | Safeguards | Client observations |
| --- | --- | --- | --- | --- | --- |
| First | 0 | 0 | 0 | 0 | 0 |
| Through Next | 46 | 150 | 150 | 0 | 150 |

| Client | First | Next additions | Required distinction |
| --- | --- | --- | --- |
| WEB | 0 | 150 | Record browser and service separately. Include focus and status after the return. |

## Story observations

Counts below use original route and case rows before separating clients. Each linked example illustrates one selected row. Follow every applicable condition in [cases.csv](../../requirements/mobile-delivery-evidence/cases.csv) within the exact [client boundary](../../requirements/mobile-delivery-evidence/observations.csv). The full story title can include excluded work.

### US1 · Close exactly one shared link

**First** · — · **Next additions** · 59 behavior · [P17-10](../../openspec/changes/define-mobile-sharing/specs/mobile-sharing/spec.md#scenario-p17-10-reconcile-link-status-across-lists) on P17.4

**Record** · Compare remaining views with the same link in Sent and Expiring. Distinguish revocation from exhaustion. **Interruption** · Model two requests against the last allowed view. Record at most one delivery and no change to another link.

No recipient identifiers, live links or unrelated revocation. Review T004, T005, T006, T007, T008 for WEB only where the row matches.

### US2 · Save an allowed copy deliberately

**First** · — · **Next additions** · 30 behavior · [P19-02](../../openspec/changes/define-mobile-sharing/specs/mobile-sharing/spec.md#scenario-p19-02-save-to-a-vault) on P19.5

**Record** · Match an explicit copy choice to the selected recipient vault and current permission. **Interruption** · Lose the reply after saving. Reconcile the same receipt and count at most one destination item without consuming another view.

No ongoing grant or implicit acceptance. Review T010, T011, T012, T013 for WEB only where the row matches.

### US3 · Change a shared vault role safely

**First** · — · **Next additions** · 61 behavior · [P20-13](../../openspec/changes/define-mobile-sharing/specs/mobile-sharing/spec.md#scenario-p20-13-complete-rotation-before-resuming-writes) on P20.2

**Record** · Compare named direct roles before and after the owner’s decision. Retain an independent grant where one exists. **Interruption** · Lose the last path while rotation is outstanding. Require a write pause until the required rotation result. Reject a stale role sheet.

No group administration or item access from membership alone. Review T016, T017, T018, T019, T020 for WEB only where the row matches.

## Dependencies and returns

| From | Producer → entry → joint case | First / through Next | Required comparison |
| --- | --- | --- | --- |
| [004](../004-mobile-onboarding/delivery-evidence.md) | M09-05 → P18-08 → P19-02 | Absent / Paired | In Next require the recipient’s own verified unlock before saving any permitted copy. |
| [005](../005-mobile-vault-items/delivery-evidence.md) | P04-03 → P18-05 → P18-05 | Absent / Paired | Use the selected revision of a saved login. Do not carry a prior link decision to an edited record. |

**Return records** · P17.7 → P18.10 (007 to 007), P18.12 → P03.1 (007 to 007), P19.7 → P02.5 (007 to 007). Check both the original and stale return. The originating product holds the plan.

Use [joint.csv](../../requirements/mobile-delivery-evidence/joint.csv) for separate entry, client and authority results. A local return leaves the joint outcome open. Revisit earlier records if permissions, operation or revision change.

## Required comparisons

| Review | Tasks | Distinct TS / browser / Python paths | Direct decisions | Earlier decisions to repeat | File transitions in scope |
| --- | --- | --- | --- | --- | --- |
| First | 0 | 0 / 0 / 0 | — | — | 0 |
| Through Next | 21 | 8 / 7 / 0 | — | — | 5 |

**Independent branch** · If the separate incident revision enters a future comparison, recheck src/human-vault/server.ts at T008, T013, T020. Limit the claim to the applicable tasks and repeat affected later checks. No branch evidence is imported.

Trace each [task](../../requirements/mobile-delivery-evidence/checks.csv) to its retained predecessors and peer, including inherited restrictions. For each [recheck](../../requirements/mobile-delivery-evidence/rechecks.csv), compare the accepted input and receiving revision. Keep earlier results separate. A missing original result prevents credit for the dependent effect.

## Review status

| Open item | Timing | Proposed reviewer |
| --- | --- | --- |
| [3.1](../../openspec/changes/define-mobile-sharing/tasks.md) | Scope review | Product and design reviewers |
| [3.2](../../openspec/changes/define-mobile-sharing/tasks.md) | Before implementation | Delivery owner to be named |
| [3.3](../../openspec/changes/define-mobile-sharing/tasks.md) | Before implementation | Product and security reviewers |

Brett approved this evidence plan on 2026-12-28 under [EP01–EP06](../../requirements/mobile-delivery-evidence.md#approved-decisions) for design and specification only. Preserve every [open obligation](../../requirements/mobile-delivery-evidence/reviews.csv). No candidate, owner or product result is recorded. Keep the [observation worksheet](../../requirements/mobile-delivery-evidence/observation.md) blank.

Previous [006](../006-mobile-organization-and-search/delivery-evidence.md) · Next feature [008](../008-mobile-data-portability/delivery-evidence.md)
