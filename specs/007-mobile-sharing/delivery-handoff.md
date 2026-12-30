# 007 · Share a login or a vault

**openPass · Step 04 of 14 · Delivery handoff approved by Brett · 2026-12-28 · Design and specification only**

[Handoff guide](../../requirements/mobile-delivery-handoff.md) · [Decision record](../../requirements/mobile-delivery-handoff/record.md) · [Scope rows](../../requirements/mobile-delivery-handoff/scope.csv) · [Approved plan](delivery-plan.md) · [Approved criteria](checklists/delivery-readiness.md) · [OpenSpec reviews](../../openspec/changes/define-mobile-sharing/tasks.md)

**Sent links, received copies and shared membership** · Close one sharing path while leaving other links and independent grants intact.

No owner, delivery revision, client or tier has been selected. Implementation remains on hold. Compare the story examples independently. Record all applicable cases for any later scope.

## Prepare the review

**Fictional setup** · Use two links to the same fictional recipient, a share with one view left and an owner-managed vault. Compare a direct role with a separately authorized group role.

**Sources to check** · Sharing service for view order, destination vault for a copy and vault owner for access changes. Resolve the original link, receipt or roster revision. A delivery receipt cannot confirm a saved copy. Do not allow another write during a required key update.

**Decide before relying on this scope** · Specify the authority that orders view and revoke, the selected snapshot and the outcome lookup after an interrupted response. Every first-story case touches Beta, including those also cited from MVP.

**Review status** · [3.1 specification review](../../openspec/changes/define-mobile-sharing/design.md#implementation-handoff-review) complete, with no product or delivery qualification · 3.2 delivery owner to be named (before implementation) · 3.3 product and security reviewers (before implementation). See [required evidence](delivery-readiness.md#open-decisions) and the [reference revisions](delivery-baseline.md).

## Receive from earlier features

Before T001, confirm the required results from 004/T022, 005/T021 on the selected revisions. The entry example limits what the first story can claim. Complete the receiving example at its own story even when that comes later.

| Producer | Entry check | Receiving check | Limit at entry |
| --- | --- | --- | --- |
| [004](../004-mobile-onboarding/delivery-handoff.md#us2) US2 T016 [M09-05](../../openspec/changes/define-mobile-onboarding/specs/mobile-vault-directory/spec.md#scenario-m09-05-unlock-or-cancel) | US1 T006 [P18-08](../../openspec/changes/define-mobile-sharing/specs/mobile-sharing/spec.md#scenario-p18-08-deliver-one-authorized-view) | US2 T012 [P19-02](../../openspec/changes/define-mobile-sharing/specs/mobile-sharing/spec.md#scenario-p19-02-save-to-a-vault) | Match the signed-in recipient at delivery. Authorizing one view gives no authority to save a copy. |
| [005](../005-mobile-vault-items/delivery-handoff.md#us1) US1 T006 [P04-03](../../openspec/changes/define-mobile-vault-items/specs/mobile-vault-items/spec.md#scenario-p04-03-edit-the-saved-version) | US1 T004 [P18-05](../../openspec/changes/define-mobile-sharing/specs/mobile-sharing/spec.md#scenario-p18-05-limit-the-shared-snapshot) | US1 T004 [P18-05](../../openspec/changes/define-mobile-sharing/specs/mobile-sharing/spec.md#scenario-p18-05-limit-the-shared-snapshot) | Edit the login between snapshot review and issue. Require fresh selection of the eligible revision and fields. |

[Interruption details](../../requirements/mobile-delivery-readiness/handoffs.csv) · [Required input by dependency](../../requirements/mobile-delivery-planning/dependencies.csv)

**Reconcile previous edits** · Compare these paths against the accepted revision before the named task, including edits from outside the dependency table. File order grants no access.

| First task here | Previous edit | Shared source |
| --- | --- | --- |
| T006 | 006/T019 | `src/human-vault/store.ts` |
| T008 | 006/T020 | `src/human-vault/server.ts` |
| T008 | 006/T021 | `src/human-vault/web/vault.mjs` |
| T013 | 006/T009 | `src/human-vault/web/vault-picker.mjs` |
| T021 | 006/T021 | `src/human-vault/web/vault-lock.mjs` |

## Story sequence

Use [the work order](../../requirements/mobile-delivery-planning/work-order.csv) for all 21 tasks. Include setup and foundation once in US1. Only the indicated tasks may overlap, after their inputs are current. Rejoin before continuing. The final check is separate.

The two examples in each story link to an adopted case, its design reference and its interaction contract. Examples may use different tiers and separate fixtures. The quoted status and focus target are approved guidance for the indicated state. Keep protected details off locked surfaces.

### US1

**Close exactly one shared link** · [T001–T008](tasks.md) · 21 cases · MVP / Beta

After T003, pair T004 with T005. Rejoin at T006 once 006/T019 also has a reviewed result. Keep separate observations for the view at T005 and the flow at T008.

1. [P17-10](../../openspec/changes/define-mobile-sharing/specs/mobile-sharing/spec.md#scenario-p17-10-reconcile-link-status-across-lists) · [P17.4 Expiring soon](../../requirements/mobile-previews/39-04.png) · Beta · [FR-001](contracts/interactions.md#fr-001) · T007 — Revoke one link and drop its reply. Show the same pending state in Sent and Expiring. Reconcile once and leave the second link alone.
2. [P18-11](../../openspec/changes/define-mobile-sharing/specs/mobile-sharing/spec.md#scenario-p18-11-order-the-last-view-against-revocation) · [P18.10 Revoke access](../../requirements/mobile-previews/40-10.png) · Beta · [FR-002](contracts/interactions.md#fr-002) · T006 — Race closure against the last view in both orders. Earlier closure releases nothing. Earlier delivery counts once. Looking up the outcome never releases a second copy.

**Status example** · “Checking status.” **Focus** · Selected link status without moving to the other link.

**Exit condition SC-001** · The last available view is delivered at most once. Revoking one link changes zero other links.

### US2

**Save an allowed copy deliberately** · [T009–T013](tasks.md#phase-4--user-story-2--save-an-allowed-copy-deliberately-p2) · 11 cases · Beta

After T009, pair T010 with T011. Rejoin at T012. Keep separate observations for the view at T011 and the flow at T013.

1. [P19-02](../../openspec/changes/define-mobile-sharing/specs/mobile-sharing/spec.md#scenario-p19-02-save-to-a-vault) · [P19.6 Save a copy](../../requirements/mobile-previews/41-06.png) · Beta · [FR-003](contracts/interactions.md#fr-003) · T012 — For a share that permits saving, choose Personal and cancel unlock. Confirm there is no write. Start again and review the destination.
2. [P19-11](../../openspec/changes/define-mobile-sharing/specs/mobile-sharing/spec.md#scenario-p19-11-settle-a-copy-at-closure) · [P19.8 Review copy](../../requirements/mobile-previews/41-08.png) · Beta · [FR-003](contracts/interactions.md#fr-003) · T012 — Lose the save reply as the link closes. Look up that save without rereading the share. Show one independent copy only after a confirmed commit.

**Status example** · “Checking whether the copy was saved.” **Focus** · Copy status, then the confirmed destination or the closed-link message.

**Exit condition SC-002** · The same receipt accounts for at most one saved item. Reconciliation consumes no additional view.

### US3

**Change a shared vault role safely** · [T014–T020](tasks.md#phase-5--user-story-3--change-a-shared-vault-role-safely-p3) · 15 cases · Beta / Future

After T015, pair T016 with T017. Rejoin at T018. Keep separate observations for the view at T017 and the flow at T020.

1. [P20-11](../../openspec/changes/define-mobile-sharing/specs/mobile-sharing/spec.md#scenario-p20-11-distinguish-direct-and-group-access) · [P20.10 Organization groups](../../requirements/mobile-design-catalog.md#32-shared-vaults) · Future · [FR-004](contracts/interactions.md#fr-004) · T018 — As the vault owner remove a direct path while a group grant survives. Preview the effective role, keep one roster row and repeat the surviving permission on the receipt.
2. [P20-13](../../openspec/changes/define-mobile-sharing/specs/mobile-sharing/spec.md#scenario-p20-13-complete-rotation-before-resuming-writes) · [P20.8 Access revoked](../../requirements/mobile-design-catalog.md#32-shared-vaults) · Beta · [FR-004](contracts/interactions.md#fr-004) · T019 — Separately remove a final path that requires rotation. Keep writes paused through partial key updates. Resume only after current membership and key distribution are confirmed.

**Status example** · “Writes paused while vault access is updated.” **Focus** · Read-only vault status and the owner’s next available action.

**Exit condition SC-003** · Zero new writes succeed during a required rotation. Surviving authorized paths remain visible in the role comparison.

## Reconcile and pass on

Supply only the confirmed result to each receiver. Withhold it if stale or unresolved. The receiver must recheck its own scope.

| Result here | Receiving story | Interruption to check together |
| --- | --- | --- |
| US3 T018 [P20-11](../../openspec/changes/define-mobile-sharing/specs/mobile-sharing/spec.md#scenario-p20-11-distinguish-direct-and-group-access) | [009](../009-mobile-account-controls/delivery-handoff.md#us3) US3 T017 [P27-14](../../openspec/changes/define-mobile-account-controls/specs/mobile-account-controls/spec.md#scenario-p27-14-inventory-consequences-before-deletion) | Keep a shared-vault obligation unresolved. Closing a share review must not clear the account’s ownership inventory. |
| US3 T018 [P20-11](../../openspec/changes/define-mobile-sharing/specs/mobile-sharing/spec.md#scenario-p20-11-distinguish-direct-and-group-access) | [011](../011-mobile-family-and-organization/delivery-handoff.md#us1) US1 T008 [P38-12](../../openspec/changes/define-mobile-family-and-organization/specs/mobile-family-and-organization/spec.md#scenario-p38-12-compare-effective-group-permissions) | Remove the optional Design team path while an eligible direct Editor grant survives. Repeat with mandatory membership and compare the effective result. |

Pass the last reviewed changes to [008](../008-mobile-data-portability/delivery-handoff.md) (5), [011](../011-mobile-family-and-organization/delivery-handoff.md) (2). Match each [shared path and receiving task](../../requirements/mobile-delivery-planning/shared-files.csv) separately.

**After the last story** · [T021](delivery-plan.md#feature-close) · typecheck + Node browser and service. Use independent sender and recipient sessions. Revoke the final path during a save retry. Confirm one delivery outcome and keep writes paused wherever rotation is outstanding.

**Evidence to request** · Retain a redacted link disposition, save outcome and effective role before and after removal. Include the paused-write interval. Never retain link secrets, vault keys or shared values.

[Evidence limits](delivery-readiness.md#evidence-limits) · [Full acceptance map](acceptance.md) · [Proposed interactions](contracts/interactions.md) · [Tasks](tasks.md) · [Walkthrough](quickstart.md#fictional-walkthrough)
