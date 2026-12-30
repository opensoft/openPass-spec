# 004 · Sign in and open Personal

**openPass · Step 01 of 14 · Delivery handoff approved by Brett · 2026-12-28 · Design and specification only**

[Handoff guide](../../requirements/mobile-delivery-handoff.md) · [Decision record](../../requirements/mobile-delivery-handoff/record.md) · [Scope rows](../../requirements/mobile-delivery-handoff/scope.csv) · [Approved plan](delivery-plan.md) · [Approved criteria](checklists/delivery-readiness.md) · [OpenSpec reviews](../../openspec/changes/define-mobile-onboarding/tasks.md)

**Personal setup, vault directory and contents** · Reach a locked Personal vault without a connected service.

No owner, delivery revision, client or tier has been selected. Implementation remains on hold. Compare the story examples independently. Record all applicable cases for any later scope.

## Prepare the review

**Fictional setup** · Start with a signed-out phone, no wallet and a new fictional owner. Keep a second fixture with an existing Personal vault and a current phone verification.

**Sources to check** · Personal creation and vault authorization service. Compare the returned vault identity and session generation with the directory before enabling a protected action. If either changes, discard the old callback.

**Decide before relying on this scope** · The approved work sign-in design still needs the deployment’s enabled provider, tenant, fallback and enrollment rules. The file matrix needs a client and version for private kit output and each import reader.

**Open reviews** · 2.2 identity policy reviewer (before a provider support claim) · 2.3 client and file capability reviewers (before a file capability claim) · 2.4 delivery owner to be named (at authorized handoff) · 2.5 client qualification reviewer (final release testing). See [required evidence](delivery-readiness.md#open-decisions) and the [reference revisions](delivery-baseline.md).

**Independent start** · Personal setup must work with openWallet unavailable. Do not rely on editing, sharing, recovery activation or a future provider result.

## Story sequence

Use [the work order](../../requirements/mobile-delivery-planning/work-order.csv) for all 22 tasks. Include setup and foundation once in US1. Only the indicated tasks may overlap, after their inputs are current. Rejoin before continuing. The final check is separate.

The two examples in each story link to an adopted case, its design reference and its interaction contract. Examples may use different tiers and separate fixtures. The quoted status and focus target are approved guidance for the indicated state. Keep protected details off locked surfaces.

### US1

**Reach Personal without optional services** · [T001–T014](tasks.md) · 55 cases · MVP / Beta

After T005, pair T006 with T007. Rejoin at T008. Keep separate observations for the view at T007 and the flow at T014.

1. [M05-04](../../openspec/changes/define-mobile-onboarding/specs/mobile-onboarding/spec.md#scenario-m05-04-lose-a-creation-response) · [P01.6 Set up Personal](../../requirements/mobile-design-catalog.md#05-create-your-personal-vault) · MVP · [FR-005](contracts/interactions.md#fr-005) · T009 — Drop the response to creating Personal. Resume on a second client and match the original vault before offering another write.
2. [M08-09](../../openspec/changes/define-mobile-onboarding/specs/mobile-onboarding/spec.md#scenario-m08-09-start-empty) · [P01.14 Import passwords](../../requirements/mobile-design-catalog.md#08-import-your-passwords) · Beta · [FR-008](contracts/interactions.md#fr-008) · T012 — On a new, empty vault choose Start with an empty vault. Skip file selection, show zero items and offer Add a login. Existing records in the first fixture must survive.

**Status example** · “Checking whether Personal was created.” **Focus** · Setup status, then the next available setup action.

**Exit condition SC-001** · Repeating setup after a lost reply leaves one Personal vault and preserves its existing keys and records.

### US2

**Choose a vault independently of phone trust** · [T015–T018](tasks.md#phase-4--user-story-2--choose-a-vault-independently-of-phone-trust-p2) · 12 cases · MVP / Beta

After T015, pair T016 with T017. Rejoin at T018. Keep separate observations for the view at T017 and the flow at T018.

1. [M09-03](../../openspec/changes/define-mobile-onboarding/specs/mobile-vault-directory/spec.md#scenario-m09-03-read-the-remaining-time) · [P02.4 Register phone](../../requirements/mobile-design-catalog.md#09-my-vaults) · MVP · [FR-010](contracts/interactions.md#fr-010) · T016 — Let the three-minute phone check enter its final 36 seconds. Show remaining time in text through a silent check without adding time.
2. [M09-05](../../openspec/changes/define-mobile-onboarding/specs/mobile-vault-directory/spec.md#scenario-m09-05-unlock-or-cancel) · [P02.5 Unlock Personal](../../requirements/mobile-design-catalog.md#09-my-vaults) · MVP · [FR-010](contracts/interactions.md#fr-010) · T016 — Cancel the unlock prompt with verification still valid. Keep the lock closed, discard the proof and let the independent timer continue.

**Status example** · “Personal is still locked.” **Focus** · Locked Personal row.

**Exit condition SC-002** · A silent check every 15 seconds adds zero time to the three-minute verification period and opens zero vaults.

### US3

**Resume browsing without leaking the last view** · [T019–T021](tasks.md#phase-5--user-story-3--resume-browsing-without-leaking-the-last-view-p3) · 12 cases · MVP

After T018, pair T019 with T020. Rejoin at T021. Keep separate observations for the view at T020 and the flow at T021.

1. [M10-06](../../openspec/changes/define-mobile-onboarding/specs/mobile-vault-contents/spec.md#scenario-m10-06-combine-filters-and-return) · [P03.2 Full list](../../requirements/mobile-design-catalog.md#10-personal-vault-contents) · MVP · [FR-011](contracts/interactions.md#fr-011) · T019 — Apply a query and two filters. Remove one filter, confirm the other still applies, then return to Quick access to clear both query and filters.
2. [M10-11](../../openspec/changes/define-mobile-onboarding/specs/mobile-vault-contents/spec.md#scenario-m10-11-lock-and-retire-the-view) · [P03.1 Quick access](../../requirements/mobile-design-catalog.md#10-personal-vault-contents) · MVP · [FR-011](contracts/interactions.md#fr-011) · T019 — Start another search, lock and deliver the reply late. Clear text, counts and selection. Reject the response even if the same login is unlocked later.

**Status example** · “Vault locked.” **Focus** · Locked directory, or sign-in if authorization ended.

**Exit condition SC-003** · After any lock, zero protected rows, search terms or pending selections remain visible before a new unlock.

## Reconcile and pass on

For these routes, an earlier mock result leaves the joint check open. At the later step use both sides on compatible revisions.

| From | Return or additional check | Recheck at | Required result |
| --- | --- | --- | --- |
| [P01.12](../../openspec/changes/define-mobile-onboarding/coverage.md#p01) · MVP | [P31.1](../../openspec/changes/define-mobile-access-continuity/coverage.md#p31) · MVP | [010](../010-mobile-access-continuity/delivery-handoff.md) | Keep kit setup unconfirmed until the owner returns its receipt. |
| [P02.10](../../openspec/changes/define-mobile-onboarding/coverage.md#p02) · MVP | [P04.1](../../openspec/changes/define-mobile-vault-items/coverage.md#p04) · MVP | [005](../005-mobile-vault-items/delivery-handoff.md) | Recheck the unlocked item and revision before opening details. |
| [P02.11](../../openspec/changes/define-mobile-onboarding/coverage.md#p02) · MVP | Additional acceptance | [005](../005-mobile-vault-items/delivery-handoff.md) | Keep the draft unavailable in 004 until 005 confirms P04-03 for the original login revision. |
| [P02.13](../../openspec/changes/define-mobile-onboarding/coverage.md#p02) · MVP | [P31.1](../../openspec/changes/define-mobile-access-continuity/coverage.md#p31) · MVP | [010](../010-mobile-access-continuity/delivery-handoff.md) | Keep kit setup unconfirmed until the owner returns its receipt. |
| [P02.14](../../openspec/changes/define-mobile-onboarding/coverage.md#p02) · MVP | [P31.9](../../openspec/changes/define-mobile-access-continuity/coverage.md#p31) · MVP | [010](../010-mobile-access-continuity/delivery-handoff.md) | Recovery still requires the owner proofs for the original vault. |
| [P02.15](../../openspec/changes/define-mobile-onboarding/coverage.md#p02) · MVP | [P28.1](../../openspec/changes/define-mobile-account-controls/coverage.md#p28) · MVP | [009](../009-mobile-account-controls/delivery-handoff.md) | Read current registrations without inferring session closure. |
| [P02.16](../../openspec/changes/define-mobile-onboarding/coverage.md#p02) · Beta | [P34.1](../../openspec/changes/define-mobile-access-continuity/coverage.md#p34) · Beta | [010](../010-mobile-access-continuity/delivery-handoff.md) | No local access before separate offline enrollment. |

Supply only the confirmed result to each receiver. Withhold it if stale or unresolved. The receiver must recheck its own scope.

| Result here | Receiving story | Interruption to check together |
| --- | --- | --- |
| US2 T016 [M09-05](../../openspec/changes/define-mobile-onboarding/specs/mobile-vault-directory/spec.md#scenario-m09-05-unlock-or-cancel) | [005](../005-mobile-vault-items/delivery-handoff.md#us1) US1 T008 [P05-02](../../openspec/changes/define-mobile-vault-items/specs/mobile-vault-items/spec.md#scenario-p05-02-save-one-login) | Cancel the unlock while the save sheet is open. The draft must lose its destination and make no write. |
| US3 T019 [M10-11](../../openspec/changes/define-mobile-onboarding/specs/mobile-vault-contents/spec.md#scenario-m10-11-lock-and-retire-the-view) | [006](../006-mobile-organization-and-search/delivery-handoff.md#us1) US1 T008 [P16-08](../../openspec/changes/define-mobile-organization-and-search/specs/mobile-organization-and-search/spec.md#scenario-p16-08-resolve-a-locked-source) | Lock one vault after a search has returned. Require a fresh unlock for its result and retain the other vault’s scope. |
| US2 T016 [M09-05](../../openspec/changes/define-mobile-onboarding/specs/mobile-vault-directory/spec.md#scenario-m09-05-unlock-or-cancel) | [007](../007-mobile-sharing/delivery-handoff.md#us2) US2 T012 [P19-02](../../openspec/changes/define-mobile-sharing/specs/mobile-sharing/spec.md#scenario-p19-02-save-to-a-vault) | Switch the signed-in recipient before saving. Refuse the old destination without spending another view. |
| US1 T012 [M08-07](../../openspec/changes/define-mobile-onboarding/specs/mobile-onboarding/spec.md#scenario-m08-07-reconcile-an-interrupted-import) | [008](../008-mobile-data-portability/delivery-handoff.md#us1) US1 T007 [P36-08](../../openspec/changes/define-mobile-data-portability/specs/mobile-data-portability/spec.md#scenario-p36-08-reconcile-a-partial-import) | Lose the last row reply during setup. Reopen the same review in import and compare the unresolved count without repeating a write. |
| US1 T010 [M06-09](../../openspec/changes/define-mobile-onboarding/specs/mobile-onboarding/spec.md#scenario-m06-09-expire-a-verification-during-a-silent-check) | [009](../009-mobile-account-controls/delivery-handoff.md#us1) US1 T008 [P28-15](../../openspec/changes/define-mobile-account-controls/specs/mobile-account-controls/spec.md#scenario-p28-15-lock-without-resetting-verification) | Let the timer expire during a silent check. Return to Settings after lock and verify the same expired status. |
| US1 T011 [M07-07](../../openspec/changes/define-mobile-onboarding/specs/mobile-onboarding/spec.md#scenario-m07-07-lose-the-activation-reply) | [010](../010-mobile-access-continuity/delivery-handoff.md#us1) US1 T006 [P31-03](../../openspec/changes/define-mobile-access-continuity/specs/mobile-access-continuity/spec.md#scenario-p31-03-resolve-uncertainty) | Drop the activation reply and enter recovery. Resolve which kit is current before another activation or use. |
| US3 T019 [M10-11](../../openspec/changes/define-mobile-onboarding/specs/mobile-vault-contents/spec.md#scenario-m10-11-lock-and-retire-the-view) | [013](../013-mobile-wallet-handoffs/delivery-handoff.md#us1) US1 T005 [X01-07](../../openspec/changes/define-mobile-wallet-handoffs/specs/mobile-wallet-handoffs/spec.md#scenario-x01-07-resolve-the-saved-login) | Lock Personal with a lookup outstanding. Ignore the reply and require a new authorized selection. |

Pass the last reviewed changes to [005](../005-mobile-vault-items/delivery-handoff.md) (4), [006](../006-mobile-organization-and-search/delivery-handoff.md) (2), [008](../008-mobile-data-portability/delivery-handoff.md) (2), [009](../009-mobile-account-controls/delivery-handoff.md) (4), [010](../010-mobile-access-continuity/delivery-handoff.md) (3), [013](../013-mobile-wallet-handoffs/delivery-handoff.md) (1). Match each [shared path and receiving task](../../requirements/mobile-delivery-planning/shared-files.csv) separately.

**After the last story** · [T022](delivery-plan.md#feature-close) · clients/android-vault build + typecheck + Node browser and service. Start empty, unlock, then lock with a search outstanding at the verification deadline. Compare the directory, protected view and accessible labels after wake. Hold editing for 005 and real kit and offline receipts for 010.

**Evidence to request** · Record a fictional creation reference, vault identity and absolute verification deadline. Compare a silent check, an explicit reverify and a late reply. No account address, kit content or live session belongs in the record.

[Evidence limits](delivery-readiness.md#evidence-limits) · [Full acceptance map](acceptance.md) · [Proposed interactions](contracts/interactions.md) · [Tasks](tasks.md) · [Walkthrough](quickstart.md#fictional-walkthrough)
