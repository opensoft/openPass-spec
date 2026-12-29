# 010 · Recover access and limit device exposure

**openPass · Step 07 of 14 · Delivery handoff approved by Brett · 2026-12-28 · Design and specification only**

[Handoff guide](../../requirements/mobile-delivery-handoff.md) · [Decision record](../../requirements/mobile-delivery-handoff/record.md) · [Scope rows](../../requirements/mobile-delivery-handoff/scope.csv) · [Approved plan](delivery-plan.md) · [Approved criteria](checklists/delivery-readiness.md) · [OpenSpec reviews](../../openspec/changes/define-mobile-access-continuity/tasks.md)

**Kit status, replacement, missing phone and travel** · Recover the same Personal vault and distinguish regained access from control of a missing phone.

No owner, delivery revision, client or tier has been selected. Implementation remains on hold. Compare the story examples independently. Record all applicable cases for any later scope.

## Prepare the review

**Fictional setup** · Use an original Personal vault, a replacement phone with no enrollment and a disconnected original phone. Give each a distinct alias. Keep the last online refresh separate from phone verification.

**Sources to check** · Kit activation service, registration service and current travel policy. Match the original vault and active kit. Record online loss of access, offline deadline and local cleanup separately. A replacement phone cannot attest to cleanup on the old one.

**Decide before relying on this scope** · Identify the original owner proof, authority for activation status and source of reliable elapsed time per client. Keep the last refresh limit and managed travel exclusions independent.

**Open reviews** · 3.1 product and design reviewers (scope review) · 3.2 delivery owner to be named (before implementation) · 3.3 product and security reviewers (before implementation). See [required evidence](delivery-readiness.md#open-decisions) and the [reference revisions](delivery-baseline.md).

## Receive from earlier features

Before T001, confirm the required results from 004/T022, 005/T021, 008/T021, 009/T021 on the selected revisions. The entry example limits what the first story can claim. Complete the receiving example at its own story even when that comes later.

| Producer | Entry check | Receiving check | Limit at entry |
| --- | --- | --- | --- |
| [004](../004-mobile-onboarding/delivery-handoff.md#us1) US1 T011 [M07-07](../../openspec/changes/define-mobile-onboarding/specs/mobile-onboarding/spec.md#scenario-m07-07-lose-the-activation-reply) | US1 T006 [P31-03](../../openspec/changes/define-mobile-access-continuity/specs/mobile-access-continuity/spec.md#scenario-p31-03-resolve-uncertainty) | US1 T006 [P31-03](../../openspec/changes/define-mobile-access-continuity/specs/mobile-access-continuity/spec.md#scenario-p31-03-resolve-uncertainty) | Drop the activation reply and enter recovery. Resolve which kit is current before another activation or use. |
| [005](../005-mobile-vault-items/delivery-handoff.md#us2) US2 T014 [P07-03](../../openspec/changes/define-mobile-vault-items/specs/mobile-vault-items/spec.md#scenario-p07-03-interrupt-a-file-change) | US1 T008 [P33-06](../../openspec/changes/define-mobile-access-continuity/specs/mobile-access-continuity/spec.md#scenario-p33-06-locate-the-existing-personal-vault) | US3 T016 [P34-05](../../openspec/changes/define-mobile-access-continuity/specs/mobile-access-continuity/spec.md#scenario-p34-05-review-the-phone-and-eligible-scope) | Preserve the original vault identity. Regained access supplies no proof that an attachment qualifies for offline storage. |
| [008](../008-mobile-data-portability/delivery-handoff.md#us1) US1 T009 [P36-14](../../openspec/changes/define-mobile-data-portability/specs/mobile-data-portability/spec.md#scenario-p36-14-reject-the-wrong-kind-of-archive) | US1 T006 [P31-14](../../openspec/changes/define-mobile-access-continuity/specs/mobile-access-continuity/spec.md#scenario-p31-14-identify-the-correct-recovery-material) | US1 T006 [P31-14](../../openspec/changes/define-mobile-access-continuity/specs/mobile-access-continuity/spec.md#scenario-p31-14-identify-the-correct-recovery-material) | Present a backup at kit recovery. Offer the separate restore path without accepting it as owner proof. |
| [009](../009-mobile-account-controls/delivery-handoff.md#us1) US1 T009 [P28-13](../../openspec/changes/define-mobile-account-controls/specs/mobile-account-controls/spec.md#scenario-p28-13-reconcile-uncertain-device-changes) | US1 T009 [P33-05](../../openspec/changes/define-mobile-access-continuity/specs/mobile-access-continuity/spec.md#scenario-p33-05-contain-the-previous-phone) | US2 T011 [P32-02](../../openspec/changes/define-mobile-access-continuity/specs/mobile-access-continuity/spec.md#scenario-p32-02-report-partial-containment) | Separate the recovered phone from the missing registration. Keep unconfirmed containment visible on return. |

[Interruption details](../../requirements/mobile-delivery-readiness/handoffs.csv) · [Required input by dependency](../../requirements/mobile-delivery-planning/dependencies.csv)

**Reconcile previous edits** · Compare these paths against the accepted revision before the named task, including edits from outside the dependency table. File order grants no access.

| First task here | Previous edit | Shared source |
| --- | --- | --- |
| T002 | 004/T011 | `src/human-vault/recovery.ts` |
| T006 | 008/T008 | `src/human-vault/web/crypto.mjs` |
| T009 | 009/T012 | `src/human-vault/account-devices.ts` |
| T010 | 009/T020 | `src/human-vault/server.ts` |
| T010 | 008/T020 | `src/human-vault/web/vault-picker.mjs` |
| T010 | 009/T020 | `src/human-vault/web/vault.mjs` |
| T011 | 009/T008 | `src/human-vault/trusted-devices.ts` |
| T014 | 009/T021 | `src/human-vault/web/account-devices.mjs` |
| T014 | 009/T021 | `src/human-vault/web/vault-sign-out.mjs` |
| T016 | 004/T010 | `src/human-vault/web/device-crypto.mjs` |
| T020 | 009/T019 | `src/human-vault/store.ts` |
| T020 | 008/T016 | `src/human-vault/web/offline-sync.mjs` |
| T022 | 004/T022 | `clients/android-vault/src/main/java/one/opensoft/openpass/vault/VaultActivity.java` |
| T022 | 009/T021 | `src/human-vault/web/vault-lock.mjs` |

## Story sequence

Use [the work order](../../requirements/mobile-delivery-planning/work-order.csv) for all 22 tasks. Include setup and foundation once in US1. Only the indicated tasks may overlap, after their inputs are current. Rejoin before continuing. The final check is separate.

The two examples in each story link to an adopted case, its design reference and its interaction contract. Examples may use different tiers and separate fixtures. The quoted status and focus target are approved guidance for the indicated state. Keep protected details off locked surfaces.

### US1

**Recover the original vault** · [T001–T010](tasks.md) · 24 cases · MVP

After 008/T008 and T005, pair T006 with T007. Rejoin at T008. Keep separate observations for the view at T007 and the flow at T010.

1. [P31-03](../../openspec/changes/define-mobile-access-continuity/specs/mobile-access-continuity/spec.md#scenario-p31-03-resolve-uncertainty) · [P31.7 Check activation](../../requirements/mobile-design-catalog.md#28-emergency-kit-management) · MVP · [FR-001](contracts/interactions.md#fr-001) · T006 — Interrupt kit activation. Hide secret material, preserve both private copies and resolve which identifier is active before recommending disposal.
2. [P33-10](../../openspec/changes/define-mobile-access-continuity/specs/mobile-access-continuity/spec.md#scenario-p33-10-distinguish-a-lost-factor-from-a-lost-kit) · [P33.3 No sign-in factor](../../requirements/mobile-previews/43-03.png) · MVP · [FR-003](contracts/interactions.md#fr-003) · T008 — On the replacement phone distinguish a missing sign-in factor from a missing kit. Offer the eligible recovery route and do not claim a restore or enrollment.

**Status example** · “Check which kit is active before discarding either copy.” **Focus** · Authorized kit status or provider recovery action.

**Exit condition SC-001** · Exactly one kit is authoritative after reconciliation. No replacement phone is enrolled merely by recovering Personal.

### US2

**Contain the missing phone** · [T011–T014](tasks.md#phase-4--user-story-2--contain-the-missing-phone-p2) · 10 cases · MVP / Beta

After 009/T008 and T010, pair T011 with T012. Rejoin at T013. Keep separate observations for the view at T012 and the flow at T014.

1. [P32-02](../../openspec/changes/define-mobile-access-continuity/specs/mobile-access-continuity/spec.md#scenario-p32-02-report-partial-containment) · [P32.5 Partial result](../../requirements/mobile-previews/42-05.png) · MVP · [FR-002](contracts/interactions.md#fr-002) · T011 — Confirm only part of the containment request. Show each outstanding action and limit retry to the unresolved choice.
2. [P32-10](../../openspec/changes/define-mobile-access-continuity/specs/mobile-access-continuity/spec.md#scenario-p32-10-show-a-disconnected-phone-separately) · [P32.4 Online access removed](../../requirements/mobile-previews/42-04.png) · MVP · [FR-002](contracts/interactions.md#fr-002) · T011 — Keep the missing phone offline. Show confirmed online removal alongside the last known offline cutoff or Unknown. Never infer a wipe.

**Status example** · “Online access removed. Offline status unknown.” **Focus** · Outstanding exposure summary.

**Exit condition SC-002** · Every confirmed action is distinguishable from outstanding exposure. No unconfirmed wipe is reported.

### US3

**Carry only what is allowed** · [T015–T021](tasks.md#phase-5--user-story-3--carry-only-what-is-allowed-p3) · 30 cases · Beta / Future

After 004/T010 and T015, pair T016 with T017. Rejoin at T018. Keep separate observations for the view at T017 and the flow at T021.

1. [P34-15](../../openspec/changes/define-mobile-access-continuity/specs/mobile-access-continuity/spec.md#scenario-p34-15-resume-with-unreliable-time) · [P34.4 Offline unlock](../../requirements/mobile-design-catalog.md#30-offline-mode) · Beta · [FR-004](contracts/interactions.md#fr-004) · T016 — Resume with unreliable time. Lock before showing search, rows or fill suggestions. Require online refresh even if phone verification is still valid.
2. [P35-15](../../openspec/changes/define-mobile-access-continuity/specs/mobile-access-continuity/spec.md#scenario-p35-15-receive-a-travel-exclusion-on-reconnect) · [P35.8 Access changed](../../requirements/mobile-design-catalog.md#31-travel-mode) · Future · [FR-005](contracts/interactions.md#fr-005) · T019 — Reconnect with a queued edit to a newly excluded vault. Apply the exclusion before sync, discard prohibited material and report cleanup separately.

**Status example** · “Access changed. This vault cannot sync.” **Focus** · Safe availability summary with no excluded item names.

**Exit condition SC-003** · Offline access lasts at most 24 hours from the last authorized refresh or less under policy. A travel exclusion permits zero queued writes from the excluded copy.

## Reconcile and pass on

For these routes, an earlier mock result leaves the joint check open. At the later step use both sides on compatible revisions.

| From | Return or additional check | Recheck at | Required result |
| --- | --- | --- | --- |
| [P01.12](../../openspec/changes/define-mobile-onboarding/coverage.md#p01) · MVP | [P31.1](../../openspec/changes/define-mobile-access-continuity/coverage.md#p31) · MVP | [010](../010-mobile-access-continuity/delivery-handoff.md) | Keep kit setup unconfirmed until the owner returns its receipt. |
| [P02.13](../../openspec/changes/define-mobile-onboarding/coverage.md#p02) · MVP | [P31.1](../../openspec/changes/define-mobile-access-continuity/coverage.md#p31) · MVP | [010](../010-mobile-access-continuity/delivery-handoff.md) | Keep kit setup unconfirmed until the owner returns its receipt. |
| [P02.14](../../openspec/changes/define-mobile-onboarding/coverage.md#p02) · MVP | [P31.9](../../openspec/changes/define-mobile-access-continuity/coverage.md#p31) · MVP | [010](../010-mobile-access-continuity/delivery-handoff.md) | Recovery still requires the owner proofs for the original vault. |
| [P02.16](../../openspec/changes/define-mobile-onboarding/coverage.md#p02) · Beta | [P34.1](../../openspec/changes/define-mobile-access-continuity/coverage.md#p34) · Beta | [010](../010-mobile-access-continuity/delivery-handoff.md) | No local access before separate offline enrollment. |

Supply only the confirmed result to each receiver. Withhold it if stale or unresolved. The receiver must recheck its own scope.

| Result here | Receiving story | Interruption to check together |
| --- | --- | --- |
| US1 T009 [P33-08](../../openspec/changes/define-mobile-access-continuity/specs/mobile-access-continuity/spec.md#scenario-p33-08-enroll-only-by-choice) | [011](../011-mobile-family-and-organization/delivery-handoff.md#us3) US3 T018 [P39-13](../../openspec/changes/define-mobile-family-and-organization/specs/mobile-family-and-organization/spec.md#scenario-p39-13-consume-one-approved-recovery) | Redeem one authorized helper result for the named replacement. A second attempt must fail and device enrollment remains a separate choice. |
| US3 T016 [P34-15](../../openspec/changes/define-mobile-access-continuity/specs/mobile-access-continuity/spec.md#scenario-p34-15-resume-with-unreliable-time) | [012](../012-mobile-security-fixes/delivery-handoff.md#us2) US2 T012 [P24-11](../../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#scenario-p24-11-retire-an-expired-replacement) | Make elapsed time unreliable across a restart. Retire the untrusted candidate and preserve the active login while reconciling the original save. |

Pass the last reviewed changes to [011](../011-mobile-family-and-organization/delivery-handoff.md) (6), [012](../012-mobile-security-fixes/delivery-handoff.md) (1), [013](../013-mobile-wallet-handoffs/delivery-handoff.md) (2). Match each [shared path and receiving task](../../requirements/mobile-delivery-planning/shared-files.csv) separately.

**After the last story** · [T022](delivery-plan.md#feature-close) · clients/android-vault build + typecheck + Node browser and service. Recover on a replacement phone while the old phone is unreachable. Reconnect the old phone under a travel exclusion. Observe containment, queued work and local cleanup separately. Keep Employee online.

**Evidence to request** · Record active kit identity by fictional alias, enrollment result, last authorized refresh, pending edit counts and distinct removal receipts. Keep kit values, owner proofs, device secrets and cache contents private.

[Evidence limits](delivery-readiness.md#evidence-limits) · [Full acceptance map](acceptance.md) · [Proposed interactions](contracts/interactions.md) · [Tasks](tasks.md) · [Walkthrough](quickstart.md#fictional-walkthrough)
