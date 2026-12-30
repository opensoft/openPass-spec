# 013 · Connect passkey and agent sign-ins

**openPass · Step 14 of 14 · Delivery handoff approved by Brett · 2026-12-28 · Design and specification only**

[Handoff guide](../../requirements/mobile-delivery-handoff.md) · [Decision record](../../requirements/mobile-delivery-handoff/record.md) · [Scope rows](../../requirements/mobile-delivery-handoff/scope.csv) · [Approved plan](delivery-plan.md) · [Approved criteria](checklists/delivery-readiness.md) · [OpenSpec reviews](../../openspec/changes/define-mobile-wallet-handoffs/tasks.md)

**Separate passkey and agent returns** · Qualify passkey sign-in and agent use independently after the seven predecessor assessments.

No owner, delivery revision, client or tier has been selected. Implementation remains on hold. Compare the story examples independently. Record all applicable cases for any later scope.

## Prepare the review

**Fictional setup** · Use an independently usable Personal vault. For X01 pair a verified wallet with a fictional requester. For X02 use a separately enrolled operation, a scoped agent grant and an independent broker decision. Make each path unavailable in turn.

**Sources to check** · X01 wallet provider and original platform caller, X02 wallet grant service and openPass broker. Compare each return only with its own live request. Neither integration authorizes the other. An unavailable service keeps that path closed while ordinary vault use remains available.

**Decide before relying on this scope** · X01 still needs compatible provider and lookup versions, immutable fixtures, caller evidence and separate consent. X02 needs current holder, chain, policy, budget and a matching broker decision for the enrolled operation.

**Open reviews** · 3.1 product and design reviewers (scope review) · 3.2 delivery owner to be named (before implementation) · 3.3 product and security reviewers (before implementation). See [required evidence](delivery-readiness.md#open-decisions) and the [reference revisions](delivery-baseline.md).

Keep [X01 prerequisites](../../requirements/mobile-delivery-readiness.md#e06) separate from X02. X01 requires compatible lookup and provider versions, current caller evidence, holder consent and a lookup lifetime of at most 60 seconds. X02 requires a current matching operation at both authorities. Retain passkeys in openWallet.

## Receive from earlier features

Before T001, confirm the required results from 004/T022, 005/T021, 009/T021, 026/T021, 027/T021, 028/T020, 029/T020 on the selected revisions. The entry example limits what the first story can claim. Complete the receiving example at its own story even when that comes later.

| Producer | Entry check | Receiving check | Limit at entry |
| --- | --- | --- | --- |
| [004](../004-mobile-onboarding/delivery-handoff.md#us3) US3 T019 [M10-11](../../openspec/changes/define-mobile-onboarding/specs/mobile-vault-contents/spec.md#scenario-m10-11-lock-and-retire-the-view) | US1 T005 [X01-07](../../openspec/changes/define-mobile-wallet-handoffs/specs/mobile-wallet-handoffs/spec.md#scenario-x01-07-resolve-the-saved-login) | US1 T005 [X01-07](../../openspec/changes/define-mobile-wallet-handoffs/specs/mobile-wallet-handoffs/spec.md#scenario-x01-07-resolve-the-saved-login) | Lock Personal with a lookup outstanding. Ignore the reply and require a new authorized selection. |
| [005](../005-mobile-vault-items/delivery-handoff.md#us1) US1 T009 [P06-05](../../openspec/changes/define-mobile-vault-items/specs/mobile-vault-items/spec.md#scenario-p06-05-verify-the-android-app) | US1 T005 [X01-07](../../openspec/changes/define-mobile-wallet-handoffs/specs/mobile-wallet-handoffs/spec.md#scenario-x01-07-resolve-the-saved-login) | US2 T010 [X01-14](../../openspec/changes/define-mobile-wallet-handoffs/specs/mobile-wallet-handoffs/spec.md#scenario-x01-14-reject-a-switched-caller) | Bind account and relying party for lookup. An available credential cannot authenticate a changed app or caller. |
| [009](../009-mobile-account-controls/delivery-handoff.md#us1) US1 T005 [P27-08](../../openspec/changes/define-mobile-account-controls/specs/mobile-account-controls/spec.md#scenario-p27-08-respect-provider-and-wallet-boundaries) | US1 T005 [X01-12](../../openspec/changes/define-mobile-wallet-handoffs/specs/mobile-wallet-handoffs/spec.md#scenario-x01-12-continue-without-a-connection) | US1 T005 [X01-12](../../openspec/changes/define-mobile-wallet-handoffs/specs/mobile-wallet-handoffs/spec.md#scenario-x01-12-continue-without-a-connection) | Withdraw the optional connection. Keep standalone sign-in and permitted local unlinking available without a provider callback. |
| openWallet 026 US1 T010 W01-12 | US1 T005 [X01-13](../../openspec/changes/define-mobile-wallet-handoffs/specs/mobile-wallet-handoffs/spec.md#scenario-x01-13-distinguish-a-lookup-failure-from-absence) | US1 T005 [X01-13](../../openspec/changes/define-mobile-wallet-handoffs/specs/mobile-wallet-handoffs/spec.md#scenario-x01-13-distinguish-a-lookup-failure-from-absence) | Combine an unsupported lookup version with a valid wallet account. Report unavailability and forbid both a negative inference and automatic linking. |
| openWallet 027 US1 T008 W04-14 | US1 T005 [X01-06](../../openspec/changes/define-mobile-wallet-handoffs/specs/mobile-wallet-handoffs/spec.md#scenario-x01-06-connect-the-chosen-accounts) | US3 T017 [X02-07](../../openspec/changes/define-mobile-wallet-handoffs/specs/mobile-wallet-handoffs/spec.md#scenario-x02-07-require-both-decisions) | A personal connection supplies no agent grant. Defer proof of the enrolled operation and composition to X02. |
| openWallet 028 US1 T007 W10-05 | US1 T005 [X01-13](../../openspec/changes/define-mobile-wallet-handoffs/specs/mobile-wallet-handoffs/spec.md#scenario-x01-13-distinguish-a-lookup-failure-from-absence) | US3 T017 [X02-12](../../openspec/changes/define-mobile-wallet-handoffs/specs/mobile-wallet-handoffs/spec.md#scenario-x02-12-deny-an-incomplete-admission) | A lookup outcome gives no evidence about agent containment. Require a current policy and hold decision for X02. |
| openWallet 029 US1 T009 W12-15 | US1 T005 [X01-07](../../openspec/changes/define-mobile-wallet-handoffs/specs/mobile-wallet-handoffs/spec.md#scenario-x01-07-resolve-the-saved-login) | US4 T019 [X02-13](../../openspec/changes/define-mobile-wallet-handoffs/specs/mobile-wallet-handoffs/spec.md#scenario-x02-13-reconcile-a-revoked-operation) | A saved login match is not an admission. Require both decisions in US3 and preserve the separate revocation check in US4. |

[Interruption details](../../requirements/mobile-delivery-readiness/handoffs.csv) · [Required input by dependency](../../requirements/mobile-delivery-planning/dependencies.csv)

**Reconcile previous edits** · Compare these paths against the accepted revision before the named task, including edits from outside the dependency table. File order grants no access.

| First task here | Previous edit | Shared source |
| --- | --- | --- |
| T007 | 010/T006 | `src/human-vault/web/crypto.mjs` |
| T008 | 012/T023 | `src/human-vault/server.ts` |
| T008 | 012/T018 | `src/human-vault/web/vault.mjs` |
| T010 | 005/T020 | `src/human-vault/browser-handoff.ts` |
| T012 | 010/T022 | `clients/android-vault/src/main/java/one/opensoft/openpass/vault/VaultActivity.java` |
| T012 | 004/T014 | `src/human-vault/web/android-return.mjs` |
| T022 | 012/T024 | `src/human-vault/web/vault-lock.mjs` |

## Story sequence

Use [the work order](../../requirements/mobile-delivery-planning/work-order.csv) for all 22 tasks. Include setup and foundation once in US1. Only the indicated tasks may overlap, after their inputs are current. Rejoin before continuing. The final check is separate.

The two examples in each story link to an adopted case, its design reference and its interaction contract. Examples may use different tiers and separate fixtures. The quoted status and focus target are approved guidance for the indicated state. Keep protected details off locked surfaces.

### US1

**Check before linking a passkey** · [T001–T008](tasks.md) · 10 cases · MVP / Beta

After T004, pair T005 with T006. Rejoin at T007 once 010/T006 also has a reviewed result. Keep separate observations for the view at T006 and the flow at T008.

1. [X01-06](../../openspec/changes/define-mobile-wallet-handoffs/specs/mobile-wallet-handoffs/spec.md#scenario-x01-06-connect-the-chosen-accounts) · [X01.2 Approve the link](../../requirements/mobile-previews/48-02.png) · MVP · [FR-001](contracts/interactions.md#fr-001) · T005 — Review both accounts, device and check-only scope. Interrupt the wallet return and verify it again. Keep provider settings separate and save no association.
2. [X01-13](../../openspec/changes/define-mobile-wallet-handoffs/specs/mobile-wallet-handoffs/spec.md#scenario-x01-13-distinguish-a-lookup-failure-from-absence) · [X01.17 Wallet unavailable](../../requirements/mobile-previews/48-17.png) · MVP · [FR-001](contracts/interactions.md#fr-001) · T005 — Let a previously linked lookup fail or age out. Remove the current indication, keep the encrypted reference unconfirmed and offer a fresh check without claiming absence.

**Status example** · “Passkey availability unknown. Check in openWallet.” **Focus** · Availability status and the separate check action.

**Exit condition SC-001** · A lookup is usable for at most 60 seconds. It creates zero credential associations and performs zero sign-ins.

### US2

**Return only to the original requester** · [T009–T012](tasks.md#phase-4--user-story-2--return-only-to-the-original-requester-p2) · 4 cases · MVP

After 005/T020 and T009, pair T010 with T011. Rejoin at T012 once 004/T014 and 010/T022 also have a reviewed result. Keep separate observations for the view at T011 and the flow at T012.

1. [X01-09](../../openspec/changes/define-mobile-wallet-handoffs/specs/mobile-wallet-handoffs/spec.md#scenario-x01-09-complete-a-web-sign-in) · [X01.11 Confirm sign-in](../../requirements/mobile-previews/48-11.png) · MVP · [FR-001](contracts/interactions.md#fr-001) · T010 — Choose an account for the verified website, confirm in the wallet and return only the protocol response to the same platform request.
2. [X01-14](../../openspec/changes/define-mobile-wallet-handoffs/specs/mobile-wallet-handoffs/spec.md#scenario-x01-14-reject-a-switched-caller) · [X01.12 App sign-in](../../requirements/mobile-previews/48-12.png) · MVP · [FR-001](contracts/interactions.md#fr-001) · T010 — Switch the verified caller before a second return. Discard the result and preserve previous bindings. No fallback password, duplicate response or automatic retry.

**Status example** · “The requester changed. Start sign-in again.” **Focus** · Safe return control outside the retired request.

**Exit condition SC-002** · A successful ceremony returns to one verified requester. No changed caller receives a result or a fallback password.

### US3

**Authorize a single enrolled agent operation** · [T013–T018](tasks.md#phase-5--user-story-3--authorize-a-single-enrolled-agent-operation-p3) · 8 cases · Beta

After T014, pair T015 with T016. Rejoin at T017. Keep separate observations for the view at T016 and the flow at T018.

1. [X02-07](../../openspec/changes/define-mobile-wallet-handoffs/specs/mobile-wallet-handoffs/spec.md#scenario-x02-07-require-both-decisions) · [X02.7 Approve sign-in](../../requirements/mobile-previews/49-07.png) · Beta · [FR-002](contracts/interactions.md#fr-002) · T017 — Compare holder, composition, grant chain, policy, use limit and independent broker decision for exactly the same enrolled operation. Require both at admission.
2. [X02-12](../../openspec/changes/define-mobile-wallet-handoffs/specs/mobile-wallet-handoffs/spec.md#scenario-x02-12-deny-an-incomplete-admission) · [X02.12 Website mismatch](../../requirements/mobile-previews/49-12.png) · Beta · [FR-002](contracts/interactions.md#fr-002) · T017 — Mismatch the destination or withhold one decision. Stop before credential retrieval or provider contact. Keep the human picker hidden from the agent.

**Status example** · “Request blocked. The required approvals do not match.” **Focus** · Safe refusal summary for the reviewer.

**Exit condition SC-003** · Both authorities must agree on every admitted operation. One approval alone permits zero dispatches.

### US4

**Account for a revocation in flight** · [T019–T021](tasks.md#phase-6--user-story-4--account-for-a-revocation-in-flight-p3) · 5 cases · Beta

After T018, pair T019 with T020. Rejoin at T021. Keep separate observations for the view at T020 and the flow at T021.

1. [X02-10](../../openspec/changes/define-mobile-wallet-handoffs/specs/mobile-wallet-handoffs/spec.md#scenario-x02-10-withdraw-an-active-sign-in) · [X02.14 Revocation receipt](../../requirements/mobile-previews/49-14.png) · Beta · [FR-002](contracts/interactions.md#fr-002) · T019 — Revoke before admission. Stop pending retries, show the effective end time and track provider sign-out independently. No operation is dispatched.
2. [X02-13](../../openspec/changes/define-mobile-wallet-handoffs/specs/mobile-wallet-handoffs/spec.md#scenario-x02-13-reconcile-a-revoked-operation) · [X02.10 Activity](../../requirements/mobile-previews/49-10.png) · Beta · [FR-002](contracts/interactions.md#fr-002) · T019 — Revoke just after admission. Look up the original bounded result once and reject all new attempts. Keep provider follow-up visible without repeating dispatch or debit.

**Status example** · “New access stopped. Provider sign-out is unconfirmed.” **Focus** · Revocation receipt and outstanding follow-up.

**Exit condition SC-004** · Revocation before admission leaves zero dispatches. Revocation after admission leaves at most one bounded result and zero repeat dispatches.

## Reconcile and pass on

For these routes, an earlier mock result leaves the joint check open. At the later step use both sides on compatible revisions.

| From | Return or additional check | Recheck at | Required result |
| --- | --- | --- | --- |
| openWallet W01.13 · MVP | [X01.1](../../openspec/changes/define-mobile-wallet-handoffs/coverage.md#x01) · MVP | [013](../013-mobile-wallet-handoffs/delivery-handoff.md) | Account confirmation cannot link a credential or sign in. |
| openWallet W12.9 · Beta | [X02.3](../../openspec/changes/define-mobile-wallet-handoffs/coverage.md#x02) · Beta | [013](../013-mobile-wallet-handoffs/delivery-handoff.md) | A private selection gives no broker authority. |

End the sequence with independent decisions for X01 and X02. Return only a verified platform response to the original requester or the enrolled operation’s bounded result. Keep incomplete sign-out visible and never repeat a dispatch to settle uncertainty.

**After the last story** · [T022](delivery-plan.md#feature-close) · typecheck + Node browser and service. With X01 unavailable, evaluate X02 solely on its own proofs. Reverse the outage and repeat. Then switch the caller and revoke immediately around admission. A successful path must never supply missing evidence for the other.

**Evidence to request** · Record request aliases, scope match, expiry, holder count, admission, dispatch count, bounded result and separate external termination. Discard all keys, assertions, reusable references, credentials, cookies and unredacted responses.

[Evidence limits](delivery-readiness.md#evidence-limits) · [Full acceptance map](acceptance.md) · [Proposed interactions](contracts/interactions.md) · [Tasks](tasks.md) · [Walkthrough](quickstart.md#fictional-walkthrough)
