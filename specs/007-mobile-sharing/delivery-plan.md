# 007 · Share a login or a vault

**openPass · Step 4 of 14 · Delivery plan approved by Brett · 2026-12-28 · Design and specification only**

[Combined plan](../../requirements/mobile-delivery-plan.md#delivery-order) · [Approved baseline](delivery-baseline.md) · [Spec Kit plan](plan.md) · [Task order](tasks.md#dependencies-and-execution-order) · [Acceptance](acceptance.md) · [Walkthrough](quickstart.md#fictional-walkthrough)

**First outcome** · Close one sharing path while leaving other links and independent grants intact.

21 open tasks · 3 story increments · 47 primary scenarios · 46 original previews (1 / 44 / 1 in MVP / Beta / Future order)

## Entry

| Input from | Paired cases | Check before relying on the result |
| --- | --- | --- |
| [004](../004-mobile-onboarding/delivery-plan.md) | [M09-05](../../openspec/changes/define-mobile-onboarding/specs/mobile-vault-directory/spec.md#scenario-m09-05-unlock-or-cancel) → [P19-02](../../openspec/changes/define-mobile-sharing/specs/mobile-sharing/spec.md#scenario-p19-02-save-to-a-vault) | Switch the signed-in recipient before saving. Refuse the old destination without spending another view. |
| [005](../005-mobile-vault-items/delivery-plan.md) | [P04-03](../../openspec/changes/define-mobile-vault-items/specs/mobile-vault-items/spec.md#scenario-p04-03-edit-the-saved-version) → [P18-05](../../openspec/changes/define-mobile-sharing/specs/mobile-sharing/spec.md#scenario-p18-05-limit-the-shared-snapshot) | Edit the login between snapshot review and issue. Require fresh selection of the eligible revision and fields. |

[Required inputs and failure responses](readiness.md#evidence-from-predecessors) · [Task references for both sides](../../requirements/mobile-delivery-planning/dependencies.csv)

Before implementation, identify the delivery owner and selected scope, record exclusions and obtain product and security review. [OpenSpec 3.1](../../openspec/changes/define-mobile-sharing/design.md#implementation-handoff-review) is a completed specification review; [3.2 and 3.3](../../openspec/changes/define-mobile-sharing/tasks.md#3-prepare-a-separate-implementation-handoff) remain open. A design example may use a fictional result. The corresponding integration stays unconfirmed until the owning service supplies current evidence.

## Delivery sequence

Start US1 with [T001](tasks.md#phase-1--setup) then [T002](tasks.md#phase-2--foundational-prerequisites). Resolve link, delivery, save and grant results by their original scope and operation. Bind status reads to the permitted party. Race two responses and reject both cross-recipient disclosure and repeated charging.

### US1 · Close exactly one shared link

[T003–T008](tasks.md#phase-3--user-story-1--close-exactly-one-shared-link-p1) · 21 primary cases · [FR-001](acceptance.md#fr-001), [FR-002](acceptance.md#fr-002)

Issue an exact snapshot, race the last view against revocation and read status without spending a view.

**Exit condition SC-001** · The last available view is delivered at most once. Revoking one link changes zero other links.

**Check together** · [P17-10 · Reconcile link status across lists](../../openspec/changes/define-mobile-sharing/specs/mobile-sharing/spec.md#scenario-p17-10-reconcile-link-status-across-lists) · [P18-11 · Order the last view against revocation](../../openspec/changes/define-mobile-sharing/specs/mobile-sharing/spec.md#scenario-p18-11-order-the-last-view-against-revocation)

### US2 · Save an allowed copy deliberately

[T009–T013](tasks.md#phase-4--user-story-2--save-an-allowed-copy-deliberately-p2) · 11 primary cases · [FR-003](acceptance.md#fr-003)

Allow a separate recipient decision to save an eligible copy. Reconcile the same delivery receipt across closure.

**Exit condition SC-002** · The same receipt accounts for at most one saved item. Reconciliation consumes no additional view.

**Check together** · [P19-02 · Save to a vault](../../openspec/changes/define-mobile-sharing/specs/mobile-sharing/spec.md#scenario-p19-02-save-to-a-vault) · [P19-11 · Settle a copy at closure](../../openspec/changes/define-mobile-sharing/specs/mobile-sharing/spec.md#scenario-p19-11-settle-a-copy-at-closure)

### US3 · Change a shared vault role safely

[T014–T020](tasks.md#phase-5--user-story-3--change-a-shared-vault-role-safely-p3) · 15 primary cases · [FR-004](acceptance.md#fr-004)

Compare direct, inherited and required policy paths. Confirm final access loss separately from key rotation and the return of write access.

**Exit condition SC-003** · Zero new writes succeed during a required rotation. Surviving authorized paths remain visible in the role comparison.

**Check together** · [P20-11 · Distinguish direct and group access](../../openspec/changes/define-mobile-sharing/specs/mobile-sharing/spec.md#scenario-p20-11-distinguish-direct-and-group-access) · [P20-13 · Complete rotation before resuming writes](../../openspec/changes/define-mobile-sharing/specs/mobile-sharing/spec.md#scenario-p20-13-complete-rotation-before-resuming-writes)

## Work order

Follow the stories in order. The minimum inputs below apply to isolated exercises only. Each pair may overlap after its prerequisite. Both tasks must finish before the next task.

| Story | Minimum inputs | After | Eligible pair | Rejoin at | Route tiers |
| --- | --- | --- | --- | --- | --- |
| US1 | Foundation only | T003 | T004 + T005 | T006 | MVP / Beta |
| US2 | US1 | T009 | T010 + T011 | T012 | Beta |
| US3 | Foundation only | T015 | T016 + T017 | T018 | Beta / Future |

[Task sequence and checks](../../requirements/mobile-delivery-planning/work-order.csv) · [Original tiers and case owners](../../requirements/mobile-delivery-planning/routes.csv) · [Scope rules](../../requirements/mobile-delivery-plan.md#d03)

## Shared changes and checks

The feature touches 22 planned source paths, including 7 shared paths. Take the last accepted revision of each shared file before the receiving task. Counts below refer to paths.

- Receive from earlier features · [006](../006-mobile-organization-and-search/delivery-plan.md) (5)
- Pass to later features · [008](../008-mobile-data-portability/delivery-plan.md) (5), [011](../011-mobile-family-and-organization/delivery-plan.md) (2)

[Last and first tasks by path](../../requirements/mobile-delivery-planning/shared-files.csv) · [Approved source and test files](../../requirements/mobile-delivery/paths.csv)

Recheck the shared page against the separate S08 inbox changes before 007 T017, after 007 T021 and before 011 T009. A read, dismissal or delayed incident result cannot bypass a grant change or rotation hold.

## Feature close

After all stories, use [T021](tasks.md#phase-6--polish-and-cross-cutting-concerns) for the combined check. Use independent sender and recipient sessions. Revoke the final path during a save retry. Confirm one delivery outcome and keep writes paused wherever rotation is outstanding.

**If interrupted** · Keep prior denials effective. Resume only the unfinished receipt or rotation step after checking membership and the current key revision.

**Evidence to retain** · Retain a redacted link disposition, save outcome and effective role before and after removal. Include the paused-write interval. Never retain link secrets, vault keys or shared values.

## Downstream use

These examples connect the receiving checks to this feature. They do not replace the full acceptance map.

| Receiver | Provide evidence for | Recheck with |
| --- | --- | --- |
| [009](../009-mobile-account-controls/delivery-plan.md) | [P20-11](../../openspec/changes/define-mobile-sharing/specs/mobile-sharing/spec.md#scenario-p20-11-distinguish-direct-and-group-access) · T018 | [P27-14](../../openspec/changes/define-mobile-account-controls/specs/mobile-account-controls/spec.md#scenario-p27-14-inventory-consequences-before-deletion) · T017 |
| [011](../011-mobile-family-and-organization/delivery-plan.md) | [P20-11](../../openspec/changes/define-mobile-sharing/specs/mobile-sharing/spec.md#scenario-p20-11-distinguish-direct-and-group-access) · T018 | [P38-12](../../openspec/changes/define-mobile-family-and-organization/specs/mobile-family-and-organization/spec.md#scenario-p38-12-compare-effective-group-permissions) · T008 |
