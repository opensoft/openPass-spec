# 011 · Manage membership, succession and recovery

**openPass · Step 08 of 14 · Evidence plan approved by Brett · 2026-12-28 · Design and specification only**

[Evidence guide](../../requirements/mobile-delivery-evidence.md) · [Approved scope](delivery-scope.md) · [Dependency decisions](delivery-dependencies.md) · [Examples](delivery-handoff.md) · [Criteria](acceptance.md) · [Tasks](tasks.md)

**Fictional setup** · Use one household, a named invitee, the current owner and an eligible successor. Give the successor a separate vault grant. Include an expired transfer and a withdrawn invitation.

**Sources to check** · Compare separate roster, ownership and effective grant decisions. Membership cannot supply recovery, emergency or vault authority.

## Evidence by scope

| Review | Cases touched | Route and case rows | Behavior | Safeguards | Client observations |
| --- | --- | --- | --- | --- | --- |
| First | 0 | 0 | 0 | 0 | 0 |
| Through Next | 13 | 26 | 26 | 0 | 26 |

| Client | First | Next additions | Required distinction |
| --- | --- | --- | --- |
| WEB | 0 | 26 | Record browser and service separately. Include focus and status after the return. |

## Story observations

Counts below use original route and case rows before separating clients. Each linked example illustrates one selected row. Follow every applicable condition in [cases.csv](../../requirements/mobile-delivery-evidence/cases.csv) within the exact [client boundary](../../requirements/mobile-delivery-evidence/observations.csv). The full story title can include excluded work.

### US1 · Understand what membership grants

**First** · — · **Next additions** · 14 behavior · [P38-07](../../openspec/changes/define-mobile-family-and-organization/specs/mobile-family-and-organization/spec.md#scenario-p38-07-resolve-the-original-invitation-once) on P38.2

**Record** · Compare household roster, current role and outstanding invitations. Show member counts separately from pending invitations. **Interruption** · Cross withdrawal with acceptance. Recheck the current roster and compare independent vault access before and after removal.

No company join, group change, item access, recovery or emergency authority. Review T005, T006, T009 for WEB only where the row matches.

### US2 · Hand over management without losing coverage

**First** · — · **Next additions** · 12 behavior · [P38-16](../../openspec/changes/define-mobile-family-and-organization/specs/mobile-family-and-organization/spec.md#scenario-p38-16-verify-the-intended-successor-independently) on P38.1

**Record** · Compare the exact household and both roles before and after verified acceptance by the intended active successor. Require fresh owner confirmation. **Interruption** · Cancel, decline, expire or change eligibility before acceptance. Reconcile an uncertain reply on both sides before retry. Preserve the current owner until confirmed.

No company coverage, unrelated vault transfer or deletion clearance. Review T011, T012, T013, T014 for WEB only where the row matches.

### US3 · Add independent recovery approval

**Deferred in both scopes** · Assisted recovery remains deferred. A household invitation or transfer cannot supply a redeemed helper decision. No helper or recovery proof.

### US4 · Release temporary viewing only when due

**Deferred in both scopes** · Emergency viewing remains deferred. No acceptance or ownership decision starts an emergency window. No emergency access evidence.

## Dependencies and returns

| From | Producer → entry → joint case | First / through Next | Required comparison |
| --- | --- | --- | --- |
| [007](../007-mobile-sharing/delivery-evidence.md) | P20-11 → P38-12 → P38-12 | Absent / Absent | Use household membership only. The group comparison stays open and no individual vault grant follows from joining. |
| [009](../009-mobile-account-controls/delivery-evidence.md) | P27-16 → P38-14 → P38-22 | Absent / Absent | Do not use a family handoff to settle company administrator coverage or account closure. |
| [010](../010-mobile-access-continuity/delivery-evidence.md) | P33-08 → P38-05 → P39-13 | Absent / Absent | Leave assisted recovery unavailable. A household acceptance cannot stand in for a redeemed helper result. |

Use [joint.csv](../../requirements/mobile-delivery-evidence/joint.csv) for separate entry, client and authority results. A local return leaves the joint outcome open. Revisit earlier records if permissions, operation or revision change.

## Required comparisons

| Review | Tasks | Distinct TS / browser / Python paths | Direct decisions | Earlier decisions to repeat | File transitions in scope |
| --- | --- | --- | --- | --- | --- |
| First | 0 | 0 / 0 / 0 | — | — | 0 |
| Through Next | 13 | 6 / 5 / 0 | N011-T009, N011-T025 | — | 6 |

**Independent branch** · If the separate incident revision enters a future comparison, recheck src/human-vault/server.ts at T009, T014, T019, T024. Limit the claim to the applicable tasks and repeat affected later checks. No branch evidence is imported.

Trace each [task](../../requirements/mobile-delivery-evidence/checks.csv) to its retained predecessors and peer, including inherited restrictions. For each [recheck](../../requirements/mobile-delivery-evidence/rechecks.csv), compare the accepted input and receiving revision. Keep earlier results separate. A missing original result prevents credit for the dependent effect.

## Review status

| Open item | Timing | Proposed reviewer |
| --- | --- | --- |
| [3.1](../../openspec/changes/define-mobile-family-and-organization/tasks.md) | Scope review | Product and design reviewers |
| [3.2](../../openspec/changes/define-mobile-family-and-organization/tasks.md) | Before implementation | Delivery owner to be named |
| [3.3](../../openspec/changes/define-mobile-family-and-organization/tasks.md) | Before implementation | Product and security reviewers |

Brett approved this evidence plan on 2026-12-28 under [EP01–EP06](../../requirements/mobile-delivery-evidence.md#approved-decisions) for design and specification only. Preserve every [open obligation](../../requirements/mobile-delivery-evidence/reviews.csv). No candidate, owner or product result is recorded. Keep the [observation worksheet](../../requirements/mobile-delivery-evidence/observation.md) blank.

Previous [010](../010-mobile-access-continuity/delivery-evidence.md) · Next feature [012](../012-mobile-security-fixes/delivery-evidence.md)
