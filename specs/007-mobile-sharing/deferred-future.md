# 007 · One member with several access paths

**openPass · Future 04 · Design approved by Brett · Delivery deferred · 2026-12-29**

[Joint decisions](../../requirements/mobile-deferred-future.md#decisions) · [OpenSpec design](../../openspec/changes/define-mobile-sharing/design.md#deferred-future-review) · [Requirements](spec.md) · [Plan](plan.md) · [Acceptance](acceptance.md) · [Tasks](tasks.md) · [Scope](delivery-scope.md)

Show each source and the effective result before and after a change. Preserve independent rights. Viewer and Guest cannot write. Editor cannot manage members.

**Predecessors** · [004](../004-mobile-onboarding/delivery-baseline.md), [005](../005-mobile-vault-items/delivery-baseline.md)

Use the current account, vault and member identities from 004 and 005. Pass the same comparison to the company roster at 011. No group editing enters standalone Beta sharing.

**What stays separate.** Revisit this comparison at P38.8 and P38.9. Compare removing Jamie’s direct Editor grant with removing Design team Viewer. The former leaves Viewer and the latter retains Editor. Only removal of the final path can produce the full revocation result. Preserve ordinary Screen 32 owner controls.

## Screen index

5 deferred combinations · 5 scenarios · 1 source preview. Each review uses fictional inputs. Brett approved the suggested labels and expected outcomes for design and specification only. Every client remains outside delivery for these rows.

| Preview | Suggested label | Rows | Destination |
| --- | --- | ---: | --- |
| [P20.10 · Organization groups](#screen-p2010) | Compare access paths | 5 | P20.10 · openPass |

## How to read the checks

The combination ID links to the adopted scenario and its trigger. Apply the stated outcome on this screen only. The task order in each row is rule, view, flow, then feature close. A second criterion indicates an additional check. It adds no scenario. See the [row register](../../requirements/mobile-deferred-future.csv) for exact source lines and return owners.

**When interrupted.** Protect unrelated members and data. A changed grant requires another review. Permit no writes while required key replacement remains incomplete. Never imply remote erasure of copies. Return focus to the initiating control or a safe heading. Announce changes once in text, without reading protected values. On lost authority, redact the view and discard stale consent. Check the original operation before any retry.

### Screen P20.10

**Organization groups** · Suggested label “Compare access paths”

Only the vault owner can change a vault grant. Open organization membership separately. If any source is unknown, withhold confirmation and show “Access unresolved”.

| Combination and visual | Observable result for this screen | Story and checks | Tasks |
| --- | --- | --- | --- |
| [007-US3-P20-02-P20.10](../../openspec/changes/define-mobile-sharing/specs/mobile-sharing/spec.md#scenario-p20-02-review-effective-permissions) · [View](../../requirements/mobile-design-catalog.md#32-shared-vaults) | Show Jamie Reed once under Northstar studio with direct Editor and Design team Viewer. Apply stricter policy before listing permitted actions. | US3 · SC-003 · [FR-004](../../specs/007-mobile-sharing/contracts/interactions.md#fr-004) | T018 · T017 · T020 · T021 |
| [007-US3-P20-03-P20.10](../../openspec/changes/define-mobile-sharing/specs/mobile-sharing/spec.md#scenario-p20-03-remove-a-key-holder) · [View](../../requirements/mobile-design-catalog.md#32-shared-vaults) | After final removal, mark writes paused until the remaining key holders have the new key. Offer Resume rotation if distribution fails. | US3 · SC-003 · [FR-004](../../specs/007-mobile-sharing/contracts/interactions.md#fr-004) | T019 · T017 · T020 · T021 |
| [007-US3-P20-10-P20.10](../../openspec/changes/define-mobile-sharing/specs/mobile-sharing/spec.md#scenario-p20-10-review-a-direct-permission-change) · [View](../../requirements/mobile-design-catalog.md#32-shared-vaults) | Preview Editor to Viewer against the current membership revision. Once confirmed, block stale edits immediately if no other edit path survives. | US3 · SC-003 · [FR-004](../../specs/007-mobile-sharing/contracts/interactions.md#fr-004) | T018 · T017 · T020 · T021 |
| [007-US3-P20-11-P20.10](../../openspec/changes/define-mobile-sharing/specs/mobile-sharing/spec.md#scenario-p20-11-distinguish-direct-and-group-access) · [View](../../requirements/mobile-design-catalog.md#32-shared-vaults) | Removing the direct role leaves Viewer through Design team. Name the surviving source on both comparison and receipt. Reverse the example when only the group goes. | US3 · SC-003 · [FR-004](../../specs/007-mobile-sharing/contracts/interactions.md#fr-004) | T018 · T017 · T020 · T021 |
| [007-US3-P20-12-P20.10](../../openspec/changes/define-mobile-sharing/specs/mobile-sharing/spec.md#scenario-p20-12-revoke-the-last-access-path) · [View](../../requirements/mobile-design-catalog.md#32-shared-vaults) | For a true last path name member, vault, lost access, paused writes and possible retained copies. Recheck all paths at final confirmation before revoking. | US3 · SC-003 · [FR-004](../../specs/007-mobile-sharing/contracts/interactions.md#fr-004) | T019 · T017 · T020 · T021 |

[Screen index](#screen-index)
