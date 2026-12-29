# 005 · Save and use private items

**openPass · Step 02 of 14 · Delivery handoff approved by Brett · 2026-12-28 · Design and specification only**

[Handoff guide](../../requirements/mobile-delivery-handoff.md) · [Decision record](../../requirements/mobile-delivery-handoff/record.md) · [Scope rows](../../requirements/mobile-delivery-handoff/scope.csv) · [Approved plan](delivery-plan.md) · [Approved criteria](checklists/delivery-readiness.md) · [OpenSpec reviews](../../openspec/changes/define-mobile-vault-items/tasks.md)

**Masked login details, notes and checkout** · Save one login and return only the selected fields to a verified destination.

No owner, delivery revision, client or tier has been selected. Implementation remains on hold. Compare the story examples independently. Record all applicable cases for any later scope.

## Prepare the review

**Fictional setup** · Use an unlocked Personal vault, a fictional login on studio.example and a second form on shop.example. Give the same owner an explicitly permitted note attachment and a card with no security code.

**Sources to check** · Vault revision service and the requesting browser or app. Check both vault access and the original destination immediately before returning data. A different app signature or form needs a new choice even on the same phone.

**Decide before relying on this scope** · Identify the supported browser origin and form rules separately from approved app package and current signing identity. A website association cannot supply native caller evidence.

**Open reviews** · 3.1 product and design reviewers (scope review) · 3.2 delivery owner to be named (before implementation) · 3.3 product and security reviewers (before implementation). See [required evidence](delivery-readiness.md#open-decisions) and the [reference revisions](delivery-baseline.md).

## Receive from earlier features

Before T001, confirm the required results from 004/T022 on the selected revisions. The entry example limits what the first story can claim. Complete the receiving example at its own story even when that comes later.

| Producer | Entry check | Receiving check | Limit at entry |
| --- | --- | --- | --- |
| [004](../004-mobile-onboarding/delivery-handoff.md#us2) US2 T016 [M09-05](../../openspec/changes/define-mobile-onboarding/specs/mobile-vault-directory/spec.md#scenario-m09-05-unlock-or-cancel) | US1 T008 [P05-02](../../openspec/changes/define-mobile-vault-items/specs/mobile-vault-items/spec.md#scenario-p05-02-save-one-login) | US1 T008 [P05-02](../../openspec/changes/define-mobile-vault-items/specs/mobile-vault-items/spec.md#scenario-p05-02-save-one-login) | Cancel the unlock while the save sheet is open. The draft must lose its destination and make no write. |

[Interruption details](../../requirements/mobile-delivery-readiness/handoffs.csv) · [Required input by dependency](../../requirements/mobile-delivery-planning/dependencies.csv)

**Reconcile previous edits** · Compare these paths against the accepted revision before the named task, including edits from outside the dependency table. File order grants no access.

| First task here | Previous edit | Shared source |
| --- | --- | --- |
| T002 | 004/T019 | `src/human-vault/store.ts` |
| T011 | 004/T021 | `src/human-vault/server.ts` |
| T011 | 004/T022 | `src/human-vault/web/vault.mjs` |
| T021 | 004/T022 | `src/human-vault/web/vault-lock.mjs` |

## Story sequence

Use [the work order](../../requirements/mobile-delivery-planning/work-order.csv) for all 21 tasks. Include setup and foundation once in US1. Only the indicated tasks may overlap, after their inputs are current. Rejoin before continuing. The final check is separate.

The two examples in each story link to an adopted case, its design reference and its interaction contract. Examples may use different tiers and separate fixtures. The quoted status and focus target are approved guidance for the indicated state. Keep protected details off locked surfaces.

### US1

**Save a login and fill it once** · [T001–T011](tasks.md) · 33 cases · MVP

After T005, pair T006 with T007. Rejoin at T008. Keep separate observations for the view at T007 and the flow at T011.

1. [P05-02](../../openspec/changes/define-mobile-vault-items/specs/mobile-vault-items/spec.md#scenario-p05-02-save-one-login) · [P05.1 New login & password generator](../../requirements/mobile-design-catalog.md#12-new-login) · MVP · [FR-002](contracts/interactions.md#fr-002) · T008 — Save one reviewed login, lose the reply and resolve the original save. Show the one new revision with protected fields masked.
2. [P06-03](../../openspec/changes/define-mobile-vault-items/specs/mobile-vault-items/spec.md#scenario-p06-03-invalidate-the-request) · [P06.1 Website](../../requirements/mobile-design-catalog.md#19-login-autofill) · MVP · [FR-003](contracts/interactions.md#fr-003) · T009 — Select that login for a form and switch origins before confirming. Clear pending fields and require a new selection. Neither site receives the old choice.

**Status example** · “The destination changed. Choose a login again.” **Focus** · Current verified request heading if eligible, otherwise the safe return control.

**Exit condition SC-001** · One confirmed save creates one login. A changed destination receives zero fields from the previous approval.

### US2

**Keep a note’s private fields private** · [T012–T015](tasks.md#phase-4--user-story-2--keep-a-notes-private-fields-private-p2) · 12 cases · Beta

After T011, pair T012 with T013. Rejoin at T014. Keep separate observations for the view at T013 and the flow at T015.

1. [P07-01](../../openspec/changes/define-mobile-vault-items/specs/mobile-vault-items/spec.md#scenario-p07-01-create-and-read-a-note) · [P07.1 Secure note](../../requirements/mobile-design-catalog.md#14-secure-notes) · Beta · [FR-004](contracts/interactions.md#fr-004) · T012 — Save a titled note with two lines and a protected field. Reopen it and check line breaks while the private field stays masked.
2. [P07-03](../../openspec/changes/define-mobile-vault-items/specs/mobile-vault-items/spec.md#scenario-p07-03-interrupt-a-file-change) · [P07.1 Secure note](../../requirements/mobile-design-catalog.md#14-secure-notes) · Beta · [FR-004](contracts/interactions.md#fr-004) · T014 — Pick an attachment and lock before the picker returns. Close previews and erase the unsaved draft. A late selection cannot alter the saved note.

**Status example** · “Vault locked. Unsaved changes cleared.” **Focus** · Locked directory without the note title.

**Exit condition SC-002** · Opening a note automatically reveals zero protected values and exports zero files.

### US3

**Review a checkout before filling** · [T016–T020](tasks.md#phase-5--user-story-3--review-a-checkout-before-filling-p3) · 38 cases · Beta

After T015, pair T016 with T017. Rejoin at T018. Keep separate observations for the view at T017 and the flow at T020.

1. [P08-12](../../openspec/changes/define-mobile-vault-items/specs/mobile-vault-items/spec.md#scenario-p08-12-apply-the-restricted-card-profile) · [P08.1 Payment card](../../requirements/mobile-design-catalog.md#13-payment-cards) · Beta · [FR-005](contracts/interactions.md#fr-005) · T016 — Offer an imported card containing an unsupported security code. Explain the omission without echoing it or adding it to history.
2. [P10-13](../../openspec/changes/define-mobile-vault-items/specs/mobile-vault-items/spec.md#scenario-p10-13-keep-checkout-independent) · [P10.1 Checkout autofill](../../requirements/mobile-design-catalog.md#18-checkout-autofill) · Beta · [FR-007](contracts/interactions.md#fr-007) · T019 — At a verified checkout review only compatible fields. Change merchant before fill. Send nothing. On a fresh eligible request leave code entry and purchase to the owner.

**Status example** · “Checkout changed. Nothing was filled.” **Focus** · Destination summary or a safe exit if it can no longer be verified.

**Exit condition SC-003** · The merchant receives only the approved compatible fields. Zero security codes are stored or filled by the initial profile.

## Reconcile and pass on

For these routes, an earlier mock result leaves the joint check open. At the later step use both sides on compatible revisions.

| From | Return or additional check | Recheck at | Required result |
| --- | --- | --- | --- |
| [P02.10](../../openspec/changes/define-mobile-onboarding/coverage.md#p02) · MVP | [P04.1](../../openspec/changes/define-mobile-vault-items/coverage.md#p04) · MVP | [005](../005-mobile-vault-items/delivery-handoff.md) | Recheck the unlocked item and revision before opening details. |
| [P02.11](../../openspec/changes/define-mobile-onboarding/coverage.md#p02) · MVP | Additional acceptance | [005](../005-mobile-vault-items/delivery-handoff.md) | Keep the draft unavailable in 004 until 005 confirms P04-03 for the original login revision. |

Supply only the confirmed result to each receiver. Withhold it if stale or unresolved. The receiver must recheck its own scope.

| Result here | Receiving story | Interruption to check together |
| --- | --- | --- |
| US1 T006 [P04-08](../../openspec/changes/define-mobile-vault-items/specs/mobile-vault-items/spec.md#scenario-p04-08-handle-concurrent-or-uncertain-saves) | [006](../006-mobile-organization-and-search/delivery-handoff.md#us3) US3 T017 [P15-06](../../openspec/changes/define-mobile-organization-and-search/specs/mobile-organization-and-search/spec.md#scenario-p15-06-restore-without-rewriting-history) | Change the item after version comparison. Require a new head comparison before creating a restore revision. |
| US1 T006 [P04-03](../../openspec/changes/define-mobile-vault-items/specs/mobile-vault-items/spec.md#scenario-p04-03-edit-the-saved-version) | [007](../007-mobile-sharing/delivery-handoff.md#us1) US1 T004 [P18-05](../../openspec/changes/define-mobile-sharing/specs/mobile-sharing/spec.md#scenario-p18-05-limit-the-shared-snapshot) | Edit the login between snapshot review and issue. Require fresh selection of the eligible revision and fields. |
| US3 T016 [P08-12](../../openspec/changes/define-mobile-vault-items/specs/mobile-vault-items/spec.md#scenario-p08-12-apply-the-restricted-card-profile) | [008](../008-mobile-data-portability/delivery-handoff.md#us1) US1 T005 [P36-06](../../openspec/changes/define-mobile-data-portability/specs/mobile-data-portability/spec.md#scenario-p36-06-check-the-proposed-field-mapping) | Offer a restricted payment field in a mapped input. Omit it even if the source supplied a value. |
| US2 T014 [P07-03](../../openspec/changes/define-mobile-vault-items/specs/mobile-vault-items/spec.md#scenario-p07-03-interrupt-a-file-change) | [010](../010-mobile-access-continuity/delivery-handoff.md#us3) US3 T016 [P34-05](../../openspec/changes/define-mobile-access-continuity/specs/mobile-access-continuity/spec.md#scenario-p34-05-review-the-phone-and-eligible-scope) | Remove attachment eligibility after offline selection. Re-evaluate scope before preparing the copy. |
| US1 T009 [P06-03](../../openspec/changes/define-mobile-vault-items/specs/mobile-vault-items/spec.md#scenario-p06-03-invalidate-the-request) | [012](../012-mobile-security-fixes/delivery-handoff.md#us2) US2 T008 [P22-04](../../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#scenario-p22-04-bind-the-change-to-one-login) | Switch origin or login after selection. Clear the fill approval before any password leaves the vault. |
| US1 T009 [P06-05](../../openspec/changes/define-mobile-vault-items/specs/mobile-vault-items/spec.md#scenario-p06-05-verify-the-android-app) | [013](../013-mobile-wallet-handoffs/delivery-handoff.md#us2) US2 T010 [X01-14](../../openspec/changes/define-mobile-wallet-handoffs/specs/mobile-wallet-handoffs/spec.md#scenario-x01-14-reject-a-switched-caller) | Replace the requesting package or signer. Deliver neither a ceremony result nor a fallback password. |

Pass the last reviewed changes to [006](../006-mobile-organization-and-search/delivery-handoff.md) (5), [012](../012-mobile-security-fixes/delivery-handoff.md) (1), [013](../013-mobile-wallet-handoffs/delivery-handoff.md) (1). Match each [shared path and receiving task](../../requirements/mobile-delivery-planning/shared-files.csv) separately.

**After the last story** · [T021](delivery-plan.md#feature-close) · typecheck + Node browser and service. From 004 choose Edit, race a saved change, then change the caller before fill. Check notes and checkout after the same lock. Recheck both autofill builds independently of vault builds.

**Evidence to request** · Record the approved field names, caller verdict, operation reference and resulting revision count. Include a signer change and an ambiguous form. Exclude credentials, screenshots of values and card security codes.

[Evidence limits](delivery-readiness.md#evidence-limits) · [Full acceptance map](acceptance.md) · [Proposed interactions](contracts/interactions.md) · [Tasks](tasks.md) · [Walkthrough](quickstart.md#fictional-walkthrough)
