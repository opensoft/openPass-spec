# 010 · Recover access and limit device exposure

**openPass · Step 07 of 14 · Evidence plan approved by Brett · 2026-12-28 · Design and specification only**

[Evidence guide](../../requirements/mobile-delivery-evidence.md) · [Approved scope](delivery-scope.md) · [Dependency decisions](delivery-dependencies.md) · [Examples](delivery-handoff.md) · [Criteria](acceptance.md) · [Tasks](tasks.md)

**Fictional setup** · Use an original Personal vault, a replacement phone with no enrollment and a disconnected original phone. Give each a distinct alias. Keep the last online refresh separate from phone verification.

**Sources to check** · Compare the active kit and original vault with separate registration and containment decisions. A replacement phone cannot confirm cleanup on a disconnected one.

## Evidence by scope

| Review | Cases touched | Route and case rows | Behavior | Safeguards | Client observations |
| --- | --- | --- | --- | --- | --- |
| First | 34 | 125 | 245 | 0 | 245 |
| Through Next | 34 | 125 | 245 | 0 | 245 |

| Client | First | Next additions | Required distinction |
| --- | --- | --- | --- |
| WEB | 120 | 0 | Record browser and service separately. Include focus and status after the return. |
| VAULT | 125 | 0 | Require a matching Vault build and separate device evidence. |

## Story observations

Counts below use original route and case rows before separating clients. Each linked example illustrates one selected row. Follow every applicable condition in [cases.csv](../../requirements/mobile-delivery-evidence/cases.csv) within the exact [client boundary](../../requirements/mobile-delivery-evidence/observations.csv). The full story title can include excluded work.

### US1 · Recover the original vault

**First** · 99 behavior · [P31-03](../../openspec/changes/define-mobile-access-continuity/specs/mobile-access-continuity/spec.md#scenario-p31-03-resolve-uncertainty) on P31.5 · **Next additions** · —

**Record** · Compare the original Personal identity and active kit alias independently of phone registration. Inspect private output status only. **Interruption** · Lose an activation reply. Do not dispose of the working copy until current status is known. Recovery alone must enroll zero new phones.

No kit data, print route or recovery from a backup receipt. Review T006, T007, T008, T009, T010 for VAULT, WEB only where the row matches.

### US2 · Contain the missing phone

**First** · 26 behavior · [P32-02](../../openspec/changes/define-mobile-access-continuity/specs/mobile-access-continuity/spec.md#scenario-p32-02-report-partial-containment) on P32.5 · **Next additions** · —

**Record** · Separate online revocation receipts from remaining offline exposure for one named phone. **Interruption** · Disconnect the phone during containment. Keep remote effects unknown and show unaffected sessions separately.

No inferred wipe, expired copy or global sign-out. Review T011, T012, T013, T014 for VAULT, WEB only where the row matches.

### US3 · Carry only what is allowed

**Deferred in both scopes** · Offline enrollment, edits and travel enforcement remain deferred. Keep historic exposure unknown when reviewing online revocation. No offline result can be inferred. No access or cleanup claim from deferred routes.

## Dependencies and returns

| From | Producer → entry → joint case | First / through Next | Required comparison |
| --- | --- | --- | --- |
| [004](../004-mobile-onboarding/delivery-evidence.md) | M07-07 → P31-03 → P31-03 | Paired / Paired | Require the current kit identifier before activation or disposal. Keep both copies private while uncertain. |
| [005](../005-mobile-vault-items/delivery-evidence.md) | P07-03 → P33-06 → P34-05 | Absent / Absent | Offline note recovery stays out. Keep the lock and discard behavior for a late file return. |
| [008](../008-mobile-data-portability/delivery-evidence.md) | P36-14 → P31-14 → P31-14 | Absent / Partial | First may reject a fictional wrong proof. Check a real protected artifact only under later authority. Printing remains excluded. |
| [009](../009-mobile-account-controls/delivery-evidence.md) | P28-13 → P33-05 → P32-02 | Partial / Partial | Separate session revocation from offline status. Keep a disconnected phone’s exposure unknown without proof. |

**Return records** · P01.12 → P31.1 (004 to 010), P02.13 → P31.1 (004 to 010), P02.14 → P31.9 (004 to 010), P02.16 → P34.1 (004 to 010), P32.9 → P29.1 (010 to 010), P33.5 → P02.5 (010 to 010), P33.6 → P31.9 (010 to 010), P33.9 → P02.3 (010 to 010), P33.10 → P02.4 (010 to 010). Check both the original and stale return. The originating product holds the plan.

Use [joint.csv](../../requirements/mobile-delivery-evidence/joint.csv) for separate entry, client and authority results. A local return leaves the joint outcome open. Revisit earlier records if permissions, operation or revision change.

## Required comparisons

| Review | Tasks | Distinct TS / browser / Python paths | Direct decisions | Earlier decisions to repeat | File transitions in scope |
| --- | --- | --- | --- | --- | --- |
| First | 15 | 5 / 5 / 0 | F010-T001, F010-T006, F010-T010, F010-T022 | — | 11 |
| Through Next | 15 | 5 / 5 / 0 | N010-T022 | T001, T006, T010 | 11 |

**Independent branch** · If the separate incident revision enters a future comparison, recheck src/human-vault/server.ts at T010, T014, T021. Limit the claim to the applicable tasks and repeat affected later checks. No branch evidence is imported.

Trace each [task](../../requirements/mobile-delivery-evidence/checks.csv) to its retained predecessors and peer, including inherited restrictions. For each [recheck](../../requirements/mobile-delivery-evidence/rechecks.csv), compare the accepted input and receiving revision. Keep earlier results separate. A missing original result prevents credit for the dependent effect.

## Review status

| Open item | Timing | Proposed reviewer |
| --- | --- | --- |
| [3.1](../../openspec/changes/define-mobile-access-continuity/tasks.md) | Scope review | Product and design reviewers |
| [3.2](../../openspec/changes/define-mobile-access-continuity/tasks.md) | Before implementation | Delivery owner to be named |
| [3.3](../../openspec/changes/define-mobile-access-continuity/tasks.md) | Before implementation | Product and security reviewers |

Brett approved this evidence plan on 2026-12-28 under [EP01–EP06](../../requirements/mobile-delivery-evidence.md#approved-decisions) for design and specification only. Preserve every [open obligation](../../requirements/mobile-delivery-evidence/reviews.csv). No candidate, owner or product result is recorded. Keep the [observation worksheet](../../requirements/mobile-delivery-evidence/observation.md) blank.

Previous [009](../009-mobile-account-controls/delivery-evidence.md) · Next feature [011](../011-mobile-family-and-organization/delivery-evidence.md)
