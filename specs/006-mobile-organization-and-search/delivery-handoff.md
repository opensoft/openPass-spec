# 006 · Find, organize and recover items

**openPass · Step 03 of 14 · Delivery handoff approved by Brett · 2026-12-28 · Design and specification only**

[Handoff guide](../../requirements/mobile-delivery-handoff.md) · [Decision record](../../requirements/mobile-delivery-handoff/record.md) · [Scope rows](../../requirements/mobile-delivery-handoff/scope.csv) · [Approved plan](delivery-plan.md) · [Approved criteria](checklists/delivery-readiness.md) · [OpenSpec reviews](../../openspec/changes/define-mobile-organization-and-search/tasks.md)

**Search, collections, codes and history** · Find the same authorized item across views without retaining its secret in a shortcut.

No owner, delivery revision, client or tier has been selected. Implementation remains on hold. Compare the story examples independently. Record all applicable cases for any later scope.

## Prepare the review

**Fictional setup** · Give one fictional login a collection, a smart rule and a shortcut. Keep another authorized vault visible so losing one source can be distinguished from losing all access.

**Sources to check** · Current item, role and revision services. Compare item identity, source vault, role and head revision at the moment of use. Treat a remembered row as a reference only.

**Decide before relying on this scope** · Collection edits, smart rules and ordinary search share a story but span three tiers. Identify which route families are in scope before interpreting a search result as proof for a rule.

**Open reviews** · 3.1 product and design reviewers (scope review) · 3.2 delivery owner to be named (before implementation) · 3.3 product and security reviewers (before implementation). See [required evidence](delivery-readiness.md#open-decisions) and the [reference revisions](delivery-baseline.md).

## Receive from earlier features

Before T001, confirm the required results from 004/T022, 005/T021 on the selected revisions. The entry example limits what the first story can claim. Complete the receiving example at its own story even when that comes later.

| Producer | Entry check | Receiving check | Limit at entry |
| --- | --- | --- | --- |
| [004](../004-mobile-onboarding/delivery-handoff.md#us3) US3 T019 [M10-11](../../openspec/changes/define-mobile-onboarding/specs/mobile-vault-contents/spec.md#scenario-m10-11-lock-and-retire-the-view) | US1 T008 [P16-08](../../openspec/changes/define-mobile-organization-and-search/specs/mobile-organization-and-search/spec.md#scenario-p16-08-resolve-a-locked-source) | US1 T008 [P16-08](../../openspec/changes/define-mobile-organization-and-search/specs/mobile-organization-and-search/spec.md#scenario-p16-08-resolve-a-locked-source) | Lock one vault after a search has returned. Require a fresh unlock for its result and retain the other vault’s scope. |
| [005](../005-mobile-vault-items/delivery-handoff.md#us1) US1 T006 [P04-08](../../openspec/changes/define-mobile-vault-items/specs/mobile-vault-items/spec.md#scenario-p04-08-handle-concurrent-or-uncertain-saves) | US1 T005 [P11-11](../../openspec/changes/define-mobile-organization-and-search/specs/mobile-organization-and-search/spec.md#scenario-p11-11-recheck-access-and-interrupted-changes) | US3 T017 [P15-06](../../openspec/changes/define-mobile-organization-and-search/specs/mobile-organization-and-search/spec.md#scenario-p15-06-restore-without-rewriting-history) | Apply current item eligibility before moving any reference. A confirmed move says nothing about restoration of an older version. |

[Interruption details](../../requirements/mobile-delivery-readiness/handoffs.csv) · [Required input by dependency](../../requirements/mobile-delivery-planning/dependencies.csv)

**Reconcile previous edits** · Compare these paths against the accepted revision before the named task, including edits from outside the dependency table. File order grants no access.

| First task here | Previous edit | Shared source |
| --- | --- | --- |
| T002 | 005/T018 | `src/human-vault/store.ts` |
| T009 | 005/T020 | `src/human-vault/server.ts` |
| T009 | 004/T017 | `src/human-vault/web/vault-picker.mjs` |
| T009 | 005/T021 | `src/human-vault/web/vault.mjs` |
| T011 | 004/T009 | `src/human-vault/web/crypto.mjs` |
| T015 | 005/T021 | `src/human-vault/web/item-controls.mjs` |
| T021 | 005/T021 | `src/human-vault/web/vault-lock.mjs` |

## Story sequence

Use [the work order](../../requirements/mobile-delivery-planning/work-order.csv) for all 21 tasks. Include setup and foundation once in US1. Only the indicated tasks may overlap, after their inputs are current. Rejoin before continuing. The final check is separate.

The two examples in each story link to an adopted case, its design reference and its interaction contract. Examples may use different tiers and separate fixtures. The quoted status and focus target are approved guidance for the indicated state. Keep protected details off locked surfaces.

### US1

**Find the same item in several views** · [T001–T009](tasks.md) · 33 cases · MVP / Beta / Future

After T004, pair T005 with T006. Rejoin at T007. Keep separate observations for the view at T006 and the flow at T009.

1. [P12-10](../../openspec/changes/define-mobile-organization-and-search/specs/mobile-organization-and-search/spec.md#scenario-p12-10-delete-only-the-rule) · [P12.1 Smart collections](../../requirements/mobile-design-catalog.md#16-smart-collections) · Future · [FR-002](contracts/interactions.md#fr-002) · T007 — Confirm deletion of just the smart rule. Find the same item in its manual collection and confirm its identity did not change.
2. [P16-07](../../openspec/changes/define-mobile-organization-and-search/specs/mobile-organization-and-search/spec.md#scenario-p16-07-run-an-eligible-shortcut) · [P16.6 Quick actions](../../requirements/mobile-previews/38-06.png) · MVP · [FR-006](contracts/interactions.md#fr-006) · T008 — Open a shortcut, withdraw the source role and attempt the action. Cancel it and ignore late results from the retired view.

**Status example** · “This shortcut is no longer available.” **Focus** · Next authorized result or the protected landing view.

**Exit condition SC-001** · The same login keeps one identity across all views. A withdrawn grant leaves zero usable shortcuts to that item.

### US2

**Use the code for the right login** · [T010–T015](tasks.md#phase-4--user-story-2--use-the-code-for-the-right-login-p2) · 24 cases · MVP / Beta

After 004/T009 and T010, pair T011 with T012. Rejoin at T013. Keep separate observations for the view at T012 and the flow at T015.

1. [P13-02](../../openspec/changes/define-mobile-organization-and-search/specs/mobile-organization-and-search/spec.md#scenario-p13-02-reject-incomplete-setup) · [P13.1 Set up 2FA](../../requirements/mobile-design-catalog.md#20-two-factor-authentication) · Beta · [FR-003](contracts/interactions.md#fr-003) · T011 — Reject the first setup code. Retry only within the same authorized attempt. Leave before confirmation and keep the previous configuration.
2. [P14-03](../../openspec/changes/define-mobile-organization-and-search/specs/mobile-organization-and-search/spec.md#scenario-p14-03-lose-visibility) · [P14.2 All codes](../../requirements/mobile-design-catalog.md#21-two-factor-codes) · Beta · [FR-004](contracts/interactions.md#fr-004) · T014 — While a code copy is pending, lock its source. Remove its row, count and feedback. Repeat with the last source and clear the query as well.

**Status example** · “Code access changed.” **Focus** · Remaining authorized results, or the locked view.

**Exit condition SC-002** · Zero unconfirmed enrollments count as enabled. Only current authorized accounts remain available to copy.

### US3

**Recover the right version** · [T016–T020](tasks.md#phase-5--user-story-3--recover-the-right-version-p3) · 10 cases · MVP / Beta

After T016, pair T017 with T018. Rejoin at T019. Keep separate observations for the view at T018 and the flow at T020.

1. [P15-06](../../openspec/changes/define-mobile-organization-and-search/specs/mobile-organization-and-search/spec.md#scenario-p15-06-restore-without-rewriting-history) · [P15.3 Restore a version](../../requirements/mobile-previews/37-03.png) · Beta · [FR-005](contracts/interactions.md#fr-005) · T017 — Compare an older revision with the current one. Advance the head before confirmation, demand a fresh comparison, then restore once without rewriting history.
2. [P15-09](../../openspec/changes/define-mobile-organization-and-search/specs/mobile-organization-and-search/spec.md#scenario-p15-09-verify-permanent-removal) · [P15.8 Delete permanently](../../requirements/mobile-previews/37-08.png) · MVP · [FR-005](contracts/interactions.md#fr-005) · T019 — In a separate trash fixture lose the permanent removal reply. Check the original decision. A confirmed removal gets a redacted receipt and no undo.

**Status example** · “Checking removal status.” **Focus** · Surviving item or list, never the removed value.

**Exit condition SC-003** · A confirmed restore creates exactly one new revision and preserves all earlier attribution.

## Reconcile and pass on

Supply only the confirmed result to each receiver. Withhold it if stale or unresolved. The receiver must recheck its own scope.

| Result here | Receiving story | Interruption to check together |
| --- | --- | --- |
| US3 T017 [P15-05](../../openspec/changes/define-mobile-organization-and-search/specs/mobile-organization-and-search/spec.md#scenario-p15-05-inspect-the-selected-revision) | [008](../008-mobile-data-portability/delivery-handoff.md#us1) US1 T005 [P36-07](../../openspec/changes/define-mobile-data-portability/specs/mobile-data-portability/spec.md#scenario-p36-07-resolve-duplicates-deliberately) | Advance the live revision after classifying duplicates. Suppress the stale update and retain the newer record. |
| US2 T011 [P13-02](../../openspec/changes/define-mobile-organization-and-search/specs/mobile-organization-and-search/spec.md#scenario-p13-02-reject-incomplete-setup) | [012](../012-mobile-security-fixes/delivery-handoff.md#us3) US3 T015 [P25-04](../../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#scenario-p25-04-count-only-confirmed-gaps) | Withhold enrollment confirmation. The incomplete setup must not be counted as a verified protection state. |

Pass the last reviewed changes to [007](../007-mobile-sharing/delivery-handoff.md) (5), [008](../008-mobile-data-portability/delivery-handoff.md) (1), [012](../012-mobile-security-fixes/delivery-handoff.md) (2). Match each [shared path and receiving task](../../requirements/mobile-delivery-planning/shared-files.csv) separately.

**After the last story** · [T021](delivery-plan.md#feature-close) · typecheck + Node browser and service. Remove the source grant while a saved result, code search and history panel are visible. Verify all three retire that source and keep unaffected items in their own vault.

**Evidence to request** · Record the source generation, count of surviving authorized references and revision lineage using fictional labels. Keep search text, recovery values and active codes out of retained evidence.

[Evidence limits](delivery-readiness.md#evidence-limits) · [Full acceptance map](acceptance.md) · [Proposed interactions](contracts/interactions.md) · [Tasks](tasks.md) · [Walkthrough](quickstart.md#fictional-walkthrough)
