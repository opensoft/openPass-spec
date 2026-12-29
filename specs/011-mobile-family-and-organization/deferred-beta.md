# 011 · Ownership transfer and the last administrator

**openPass · Beta 08 · Design approved by Brett · Delivery deferred · 2026-12-29**

[Joint decisions](../../requirements/mobile-deferred-beta.md#decisions) · [OpenSpec design](../../openspec/changes/define-mobile-family-and-organization/design.md#deferred-beta-review) · [Requirements](spec.md) · [Plan](plan.md) · [Acceptance](acceptance.md) · [Tasks](tasks.md) · [Scope](delivery-scope.md)

Keep the two company cases behind the Future company roster even on Beta ownership screens. Household succession retains its distinct approved behavior.

**Predecessors** · [007](../007-mobile-sharing/delivery-baseline.md), [009](../009-mobile-account-controls/delivery-baseline.md), [010](../010-mobile-access-continuity/delivery-baseline.md)

Read the confirmed handoff and current administrator coverage separately. Return the result to 009 and D1. Preserve 007 direct grants and owner-only vault decisions, and keep 010 account recovery independent.

**What stays separate.** P38-22 uses the same transfer surfaces as eleven Next rows for the household. Keep both company reviews deferred even when a household successor is eligible. P27-16 and P38-22 must agree on the separate exit check.

## Screen index

2 deferred combinations · 1 scenarios · 2 source previews. Each review uses fictional inputs. Brett approved the suggested labels and expected outcomes for design and specification only. Every client remains outside delivery for these rows.

| Preview | Suggested label | Rows | Destination |
| --- | --- | ---: | --- |
| [P38.11 · Transfer ownership](#screen-p3811) | Check who will administer Northstar | 1 | P38.11 · openPass |
| [P38.12 · Accept ownership](#screen-p3812) | Ownership accepted · Exit still pending | 1 | P38.12 · openPass |

## How to read the checks

The combination ID links to the adopted scenario and its trigger. Apply the stated outcome on this screen only. The task order in each row is rule, view, flow, then feature close. A second criterion indicates an additional check. It adds no scenario. See the [row register](../../requirements/mobile-deferred-beta.csv) for exact source lines and return owners.

**When interrupted.** Require current company membership and owner authority at each decision plus an authorized route for unattended responsibilities. A household transfer or a pending appointment cannot establish company coverage. Return focus to the initiating control or a safe heading. Announce changes once in text, without reading protected values. On lost authority, redact the view and discard stale consent. Check the original operation before any retry.

### Screen P38.11

**Transfer ownership** · Suggested label “Check who will administer Northstar”

Without the authoritative company roster, show the missing prerequisite. Never auto-appoint a successor or transfer independent vault ownership.

| Combination and visual | Observable result for this screen | Story and checks | Tasks |
| --- | --- | --- | --- |
| [011-US2-P38-22-P38.11](../../openspec/changes/define-mobile-family-and-organization/specs/mobile-family-and-organization/spec.md#scenario-p38-22-recheck-a-departing-administrator) · [View](../../requirements/mobile-design-catalog.md#33-family-and-organization-management) | Preview active admins other than the resulting owner. Show Jamie’s eligibility as provisional and Alex’s continued responsibility until a fresh exit check. | US2 · SC-002 · [FR-001](../../specs/011-mobile-family-and-organization/contracts/interactions.md#fr-001) | T013 · T012 · T014 · T025 |

[Screen index](#screen-index)

### Screen P38.12

**Accept ownership** · Suggested label “Ownership accepted · Exit still pending”

If Taylor has no other eligible admin, keep Alex in place for voluntary exit. Never block mandatory company revocation.

| Combination and visual | Observable result for this screen | Story and checks | Tasks |
| --- | --- | --- | --- |
| [011-US2-P38-22-P38.12](../../openspec/changes/define-mobile-family-and-organization/specs/mobile-family-and-organization/spec.md#scenario-p38-22-recheck-a-departing-administrator) · [View](../../requirements/mobile-design-catalog.md#33-family-and-organization-management) | After verified acceptance, recheck Jamie at exit. If ineligible, require Taylor to confirm another admin. Enforced removal cancels pending authority immediately and routes uncovered work without exposing Personal. | US2 · SC-002 · [FR-001](../../specs/011-mobile-family-and-organization/contracts/interactions.md#fr-001) | T013 · T012 · T014 · T025 |

[Screen index](#screen-index)
