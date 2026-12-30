---
description: "Proposed implementation tasks for 013-mobile-wallet-handoffs"
---

# Tasks — Connect passkey and agent sign-ins

**openPass · 013-mobile-wallet-handoffs · X01–X02 · 14 of 14**

**Task list approved by Brett** · 2026-12-28 · Design and specification only. Every checkbox is future work.

[Combined review](../../requirements/mobile-speckit-tasks.md) · [Specification](spec.md) · [Plan](plan.md) · [Research](research.md) · [Data model](data-model.md) · [Interaction contracts](contracts/interactions.md) · [Quickstart](quickstart.md) · [Acceptance](acceptance.md)

## Scope and conventions

**Prerequisites** · [004-mobile-onboarding](../004-mobile-onboarding/tasks.md) · [005-mobile-vault-items](../005-mobile-vault-items/tasks.md) · [009-mobile-account-controls](../009-mobile-account-controls/tasks.md) · openWallet `026-mobile-wallet-workflows` · openWallet `027-mobile-agent-management` · openWallet `028-mobile-agent-protection` · openWallet `029-mobile-agent-oversight`. See [dependency evidence](research.md#evidence-and-dependencies) for handling unavailable inputs.

Target the Node 24 and TypeScript vault baseline in [Research](research.md#evidence-and-dependencies). Reconcile the named modules with the selected delivery checkout first. Use isolated fixtures for browser and service checks. A native build and simulated browser flow cannot establish physical Android behavior.

Paths in each task are relative to the future code leg. New paths and checks are proposed. Include the named behavioral checks with the change, using disposable inputs and the linked expected outcomes. A missing check, skipped case or unavailable dependency leaves the corresponding evidence open. No verification command below runs during document review.

Each task has a local ID, an optional parallel marker `[P]`, a story label where applicable and a build tier. `[O]` covers new interfaces, security or cross-module decisions. `[S]` covers bounded work under an existing contract. New interfaces and protected data handling in this set require the higher tier. Read a case range inclusively in the [acceptance map](acceptance.md). All conditions in the linked OpenSpec scenario apply.

[R06](../../requirements/mobile-speckit-readiness.md#r06) · Follow the [shared file order](../../requirements/mobile-speckit-readiness.md#file-ownership). Only the declared within-story pairs may overlap. Record each scenario and applicable branch separately with feature, task, revision, expected and observed disposition, and missing evidence. Keep blocked, skipped and unknown outcomes distinct. Use redacted disposable fixtures.

## Phase 1 — Setup

Establish the [research decisions](research.md#decisions) against the [proposed sequence](plan.md#proposed-delivery-sequence).

- [ ] T001 [O] Create distinct personal lookup, platform ceremony and enrolled broker entry points. Resolve owner, connection and supported versions separately. Simulate missing integrations and prove ordinary password use remains independent. — files: `src/human-vault/mobile/wallet-handoffs/connection-context.ts`, `tests/acceptance/mobile/wallet-handoffs/setup.test.ts` — verify: `node --test tests/acceptance/mobile/wallet-handoffs/setup.test.ts`

## Phase 2 — Foundational prerequisites

Complete this phase before any story.

- [ ] T002 [O] Isolate personal view generations from broker request identities. Bind each callback to one original purpose. Refuse cross-channel evidence, stale decisions and any unsupported operation before retrieval or dispatch. — files: `src/human-vault/mobile/wallet-handoffs/request-binding.ts`, `src/human-vault/wallet-lookup.ts`, `src/policy/admit-use.ts`, `tests/acceptance/mobile/wallet-handoffs/foundation.test.ts` — verify: `node --test tests/acceptance/mobile/wallet-handoffs/foundation.test.ts`

**Checkpoint** · Withhold an unsupported agent action. Keep local unlink and ordinary password use independent. An unavailable wallet cannot create a fallback session or trigger silent submission.

## Phase 3 — User Story 1 · Check before linking a passkey (P1)

**Goal** · A login owner wants to see whether a matching passkey exists before deciding to link anything.

**Independent test** · Compare a verified negative with an expired lookup. Enable the account connection without approving a login association.

[FR-001](contracts/interactions.md#fr-001) · [SC-001](quickstart.md#1-check-before-linking-a-passkey) · 10 primary cases

- [ ] T003 [US1] [O] Implement the Account check record and validate its transitions. Resolve an expired lookup against a different active revision and check the documented outcome. Bind the following fields to [data-model.md](data-model.md#account-check) · [Account check.local view generation](data-model.md#account-check), [Account check.login revision](data-model.md#account-check), [Account check.account](data-model.md#account-check), [Account check.connection](data-model.md#account-check), [Account check.HTTPS origin](data-model.md#account-check), [Account check.correlation ID](data-model.md#account-check), [Account check.deadline](data-model.md#account-check). — files: `src/human-vault/mobile/wallet-handoffs/account-check.ts`, `tests/acceptance/mobile/wallet-handoffs/us1-records.test.ts` — verify: `node --test tests/acceptance/mobile/wallet-handoffs/us1-records.test.ts`
- [ ] T004 [US1] [O] Implement the Login association record and validate its transitions. Remove an association while the wallet is disconnected and check the documented outcome. Bind the following fields to [data-model.md](data-model.md#login-association) · [Login association.encrypted login metadata](data-model.md#login-association), [Login association.permitted labels](data-model.md#login-association), [Login association.check-only binding](data-model.md#login-association), [Login association.separately authorized opaque reference](data-model.md#login-association). — files: `src/human-vault/mobile/wallet-handoffs/login-association.ts`, `tests/acceptance/mobile/wallet-handoffs/us1-records.test.ts` — verify: `node --test tests/acceptance/mobile/wallet-handoffs/us1-records.test.ts`
- [ ] T005 [P] [US1] [O] Use the enrolled connection for one current HTTPS origin and an opaque binding when permitted. Limit requests to supported lookup fields, invalidate the transient result at expiry or context change and never infer absence from failure. Require opt-in and an unlocked Personal login. Keep account onboarding separate. Clear status within 60 seconds. [FR-001](contracts/interactions.md#fr-001) · X01-05–X01-07, X01-12–X01-13. — files: `src/human-vault/wallet-lookup.ts`, `tests/acceptance/mobile/wallet-handoffs/us1-rules.test.ts` — verify: `node --test tests/acceptance/mobile/wallet-handoffs/us1-rules.test.ts`
- [ ] T006 [P] [US1] [O] Distinguish an unconfirmed saved reference from a live match, verified absence, selection required, unavailable reference, locked wallet and failed lookup. Keep local unlink and manual password choice separate. — files: `src/human-vault/web/wallet-reference.mjs`, `tests/browser/mobile/wallet-handoffs/us1-view.mjs` — verify: `node --test tests/browser/mobile/wallet-handoffs/us1-view.mjs`
- [ ] T007 [US1] [O] Require site registration and distinct wallet consent before saving the approved encrypted reference. Separate unlink, site deregistration and wallet retirement. Verify distinct replacement use before retiring an existing credential. [FR-001](contracts/interactions.md#fr-001) · X01-01–X01-02, X01-04, X01-08, X01-11. — files: `src/human-vault/wallet-passkeys.ts`, `src/human-vault/web/crypto.mjs`, `tests/acceptance/mobile/wallet-handoffs/us1-rules.test.ts` — verify: `node --test tests/acceptance/mobile/wallet-handoffs/us1-rules.test.ts`
- [ ] T008 [US1] [O] Return from account confirmation, registration and linking to one selected login. Verify that check-only consent writes no credential association and that a failed lookup preserves the unconfirmed record. Bind the handlers and register only required web assets. — files: `src/human-vault/web/vault.mjs`, `src/human-vault/web/wallet-passkey-controls.mjs`, `src/human-vault/server.ts`, `tests/browser/mobile/wallet-handoffs/us1-flow.mjs` — verify: `node --test tests/browser/mobile/wallet-handoffs/us1-flow.mjs`

**Checkpoint** · A lookup is usable for at most 60 seconds. It creates zero credential associations and performs zero sign-ins. Compare [X01-06](../../openspec/changes/define-mobile-wallet-handoffs/specs/mobile-wallet-handoffs/spec.md#scenario-x01-06-connect-the-chosen-accounts) and [X01-13](../../openspec/changes/define-mobile-wallet-handoffs/specs/mobile-wallet-handoffs/spec.md#scenario-x01-13-distinguish-a-lookup-failure-from-absence).

## Phase 4 — User Story 2 · Return only to the original requester (P2)

**Goal** · A holder wants a wallet-confirmed sign-in to reach only the intended site or app.

**Independent test** · Compare a normal site request with a switched app and a cancelled handoff. Check the return to the original login.

[FR-001](contracts/interactions.md#fr-001) · [SC-002](quickstart.md#2-return-only-to-the-original-requester) · 4 primary cases

- [ ] T009 [US2] [O] Implement the Ceremony record and validate its transitions. Repeat a platform response after a caller switch and check the documented outcome. Bind the following fields to [data-model.md](data-model.md#ceremony) · [Ceremony.verified platform requester](data-model.md#ceremony), [Ceremony.relying party](data-model.md#ceremony), [Ceremony.account](data-model.md#ceremony), [Ceremony.tenant](data-model.md#ceremony), [Ceremony.request reference](data-model.md#ceremony), [Ceremony.current view](data-model.md#ceremony). — files: `src/human-vault/mobile/wallet-handoffs/ceremony.ts`, `tests/acceptance/mobile/wallet-handoffs/us2-records.test.ts` — verify: `node --test tests/acceptance/mobile/wallet-handoffs/us2-records.test.ts`
- [ ] T010 [P] [US2] [O] Compare the account, tenant, relying party, caller and current platform challenge after wallet confirmation. Return only one protocol response through the verified channel. Reject a replay or switched request. [FR-001](contracts/interactions.md#fr-001) · X01-03, X01-09–X01-10, X01-14. — files: `src/human-vault/browser-handoff.ts`, `src/human-vault/wallet-passkeys.ts`, `tests/acceptance/mobile/wallet-handoffs/us2-rules.test.ts` — verify: `node --test tests/acceptance/mobile/wallet-handoffs/us2-rules.test.ts`
- [ ] T011 [P] [US2] [O] Show an accessible account choice for this request and convey the verified relying party. Offer cancellation and an explicit independent password route without autosubmission. — files: `src/human-vault/web/wallet-passkey-controls.mjs`, `tests/browser/mobile/wallet-handoffs/us2-view.mjs` — verify: `node --test tests/browser/mobile/wallet-handoffs/us2-view.mjs`
- [ ] T012 [US2] [O] Connect the browser and verified app return paths. Switch caller, login revision or lock state while the wallet is open and prove that neither the stale nor replacement caller receives a result. Bind the handlers and register only required web assets. — files: `src/human-vault/web/vault.mjs`, `src/human-vault/web/android-return.mjs`, `clients/android-vault/src/main/java/one/opensoft/openpass/vault/VaultActivity.java`, `src/human-vault/server.ts`, `tests/browser/mobile/wallet-handoffs/us2-flow.mjs` — verify: `gradle --offline -p clients/android-vault assembleDebug && node --test tests/browser/mobile/wallet-handoffs/us2-flow.mjs`

**Checkpoint** · A successful ceremony returns to one verified requester. No changed caller receives a result or a fallback password. Compare [X01-09](../../openspec/changes/define-mobile-wallet-handoffs/specs/mobile-wallet-handoffs/spec.md#scenario-x01-09-complete-a-web-sign-in) and [X01-14](../../openspec/changes/define-mobile-wallet-handoffs/specs/mobile-wallet-handoffs/spec.md#scenario-x01-14-reject-a-switched-caller).

## Phase 5 — User Story 3 · Authorize a single enrolled agent operation (P3)

**Goal** · A reviewer wants to see exactly what the agent can do and what will be returned before an operation starts.

**Independent test** · Provide a live wallet grant and vary the connector, destination and enrolled item. Compare with a request matching both approvals.

[FR-002](contracts/interactions.md#fr-002) · [SC-003](quickstart.md#3-authorize-a-single-enrolled-agent-operation) · 8 primary cases

- [ ] T013 [US3] [O] Implement the Broker decision record and validate its transitions. Compare a changed connector against both approvals and check the documented outcome. Bind the following fields to [data-model.md](data-model.md#broker-decision) · [Broker decision.request](data-model.md#broker-decision), [Broker decision.issuer](data-model.md#broker-decision), [Broker decision.tenant](data-model.md#broker-decision), [Broker decision.effective expiry](data-model.md#broker-decision), [Broker decision.holder](data-model.md#broker-decision), [Broker decision.composition](data-model.md#broker-decision), [Broker decision.audience](data-model.md#broker-decision), [Broker decision.ancestors](data-model.md#broker-decision), [Broker decision.task](data-model.md#broker-decision), [Broker decision.enrolled item](data-model.md#broker-decision), [Broker decision.connector](data-model.md#broker-decision), [Broker decision.operation](data-model.md#broker-decision), [Broker decision.destination](data-model.md#broker-decision), [Broker decision.limits](data-model.md#broker-decision), [Broker decision.allowed result](data-model.md#broker-decision). — files: `src/human-vault/mobile/wallet-handoffs/broker-decision.ts`, `tests/acceptance/mobile/wallet-handoffs/us3-records.test.ts` — verify: `node --test tests/acceptance/mobile/wallet-handoffs/us3-records.test.ts`
- [ ] T014 [US3] [O] Implement the Operation receipt record and validate its transitions. Resolve an admitted result after revocation and check the documented outcome. Bind the following fields to [data-model.md](data-model.md#operation-receipt) · [Operation receipt.admission ID](data-model.md#operation-receipt), [Operation receipt.original actor and grant](data-model.md#operation-receipt), [Operation receipt.decision time](data-model.md#operation-receipt), [Operation receipt.dispatch status](data-model.md#operation-receipt), [Operation receipt.bounded result](data-model.md#operation-receipt), [Operation receipt.closure evidence](data-model.md#operation-receipt). — files: `src/human-vault/mobile/wallet-handoffs/operation-receipt.ts`, `tests/acceptance/mobile/wallet-handoffs/us3-records.test.ts` — verify: `node --test tests/acceptance/mobile/wallet-handoffs/us3-records.test.ts`
- [ ] T015 [P] [US3] [O] Check human selection rights against the originating review. Return only the matching selection reference and refuse to convert a human login, sample report or browser session into enrollment. [FR-002](contracts/interactions.md#fr-002) · X02-01, X02-05–X02-06. — files: `src/human-vault/mobile/wallet-handoffs/private-selection.ts`, `tests/acceptance/mobile/wallet-handoffs/us3-rules.test.ts` — verify: `node --test tests/acceptance/mobile/wallet-handoffs/us3-rules.test.ts`
- [ ] T016 [P] [US3] [O] Show the verified agent, service origin, exact task and eligible login choices privately to the reviewer. Suppress picker data in the agent return and explain when separate enrollment is absent. — files: `src/human-vault/web/broker-review.mjs`, `tests/browser/mobile/wallet-handoffs/us3-view.mjs` — verify: `node --test tests/browser/mobile/wallet-handoffs/us3-view.mjs`
- [ ] T017 [US3] [O] Match current holder, composition, audience, ancestry, task, enrollment, connector, operation, destination, limits and output across both decisions. Require attributable durable admission before one fixed action. Add no connector or browser control. Compare issuer, tenant and earliest effective expiry at admission. Require the same authoritative consumption decision and independently check broker limits without a second debit. Reject missing, changed or expired evidence before retrieval. [FR-002](contracts/interactions.md#fr-002) · X02-02–X02-03, X02-07, X02-09, X02-12. — files: `src/policy/admit-use.ts`, `src/api/agent-uses.ts`, `tests/acceptance/mobile/wallet-handoffs/us3-rules.test.ts` — verify: `node --test tests/acceptance/mobile/wallet-handoffs/us3-rules.test.ts`
- [ ] T018 [US3] [O] Join W12 to one scoped openPass decision. Use disposable enrolled and unenrolled fixtures and change the destination before admission. Zero credential retrievals or dispatches may occur on an incomplete match. Bind the handlers and register only required web assets. — files: `src/human-vault/server.ts`, `src/api/agent-uses.ts`, `src/human-vault/web/vault.mjs`, `tests/browser/mobile/wallet-handoffs/us3-flow.mjs` — verify: `node --test tests/browser/mobile/wallet-handoffs/us3-flow.mjs`

**Checkpoint** · Both authorities must agree on every admitted operation. One approval alone permits zero dispatches. Compare [X02-07](../../openspec/changes/define-mobile-wallet-handoffs/specs/mobile-wallet-handoffs/spec.md#scenario-x02-07-require-both-decisions) and [X02-12](../../openspec/changes/define-mobile-wallet-handoffs/specs/mobile-wallet-handoffs/spec.md#scenario-x02-12-deny-an-incomplete-admission).

## Phase 6 — User Story 4 · Account for a revocation in flight (P3)

**Goal** · An owner wants later access stopped without repeating an already admitted operation.

**Independent test** · Revoke just before admission, then replay the example with revocation just after admission. Withhold the provider sign-out receipt.

[FR-002](contracts/interactions.md#fr-002) · [SC-004](quickstart.md#4-account-for-a-revocation-in-flight) · 5 primary cases

- [ ] T019 [P] [US4] [O] Order revocation against admission, stop further use and reconcile the original result once within the approved output limit. Distinguish managed task closure, pending external termination and confirmed sign-out. Link the sanitized receipt to the verified decision and reconcile without replay or a second debit. [FR-002](contracts/interactions.md#fr-002) · X02-04, X02-08, X02-10–X02-11, X02-13. — files: `src/policy/revoke.ts`, `src/storage/uses.ts`, `src/storage/audit.ts`, `tests/acceptance/mobile/wallet-handoffs/us4-rules.test.ts` — verify: `node --test tests/acceptance/mobile/wallet-handoffs/us4-rules.test.ts`
- [ ] T020 [P] [US4] [O] Render admitted, refused, unresolved, completed and termination states with separate timestamps. Describe residual exposure without promising recall. Keep a later sign-in behind fresh approval. — files: `src/human-vault/web/broker-outcome.mjs`, `tests/browser/mobile/wallet-handoffs/us4-view.mjs` — verify: `node --test tests/browser/mobile/wallet-handoffs/us4-view.mjs`
- [ ] T021 [US4] [O] Return the bounded disposition to W12 and W14. Revoke just before and just after admission and withhold sign-out evidence. Confirm no repeated dispatch and no false closure on either side. Bind the handlers and register only required web assets. — files: `src/api/agent-uses.ts`, `src/storage/audit.ts`, `src/human-vault/web/broker-review.mjs`, `src/human-vault/server.ts`, `tests/browser/mobile/wallet-handoffs/us4-flow.mjs` — verify: `node --test tests/browser/mobile/wallet-handoffs/us4-flow.mjs`

**Checkpoint** · Revocation before admission leaves zero dispatches. Revocation after admission leaves at most one bounded result and zero repeat dispatches. Compare [X02-10](../../openspec/changes/define-mobile-wallet-handoffs/specs/mobile-wallet-handoffs/spec.md#scenario-x02-10-withdraw-an-active-sign-in) and [X02-13](../../openspec/changes/define-mobile-wallet-handoffs/specs/mobile-wallet-handoffs/spec.md#scenario-x02-13-reconcile-a-revoked-operation).

## Phase 7 — Polish and cross-cutting concerns

- [ ] T022 [O] Check cancellation, account switching, expiry and late receipts across both product boundaries. Restore the initiating focus without exposing login choices, credentials or unconfirmed results to the agent, logs or public views. — files: `src/human-vault/web/wallet-passkey-controls.mjs`, `src/human-vault/web/vault-lock.mjs`, `src/api/agent-uses.ts`, `src/storage/audit.ts`, `tests/browser/mobile/wallet-handoffs/finish.mjs` — verify: `npm run typecheck && node --test tests/acceptance/mobile/wallet-handoffs/*.test.ts tests/browser/mobile/wallet-handoffs/*.mjs`

Use the [fictional walkthrough](quickstart.md#fictional-walkthrough) for the combined result. Keep client, version, actual observation and blocked cases separate. Record no sensitive values.

## Dependencies and execution order

Follow the phases in order for delivery. The table identifies the minimum story inputs for an isolated exercise. A fixture may supply those inputs during independent validation. Finish all stories before the last phase.

| Story | Inputs after setup | Task range | Parallel example |
| --- | --- | --- | --- |
| US1 · P1 | Foundation only | T003–T008 | After T004, pair T005 with T006. |
| US2 · P2 | US1 | T009–T012 | After T009, pair T010 with T011. |
| US3 · P3 | Foundation only | T013–T018 | After T014, pair T015 with T016. |
| US4 · P3 | US3 | T019–T021 | After T018, pair T019 with T020. |

The first behavior change and the isolated view in each pair use the same approved interaction contract. Build the view with simulated responses. Join both before the next step. Keep tasks sharing a file serial, including changes from other features.

## Acceptance coverage

Each case below has one primary behavior task. The story’s integration task checks the observable result through the caller. Model and view work support the same cases.

| Task | Story | Checks | Adopted scenarios |
| --- | --- | ---: | --- |
| T005 | US1 | 5 | [X01-05](../../openspec/changes/define-mobile-wallet-handoffs/specs/mobile-wallet-handoffs/spec.md#scenario-x01-05-continue-independently) · [X01-06](../../openspec/changes/define-mobile-wallet-handoffs/specs/mobile-wallet-handoffs/spec.md#scenario-x01-06-connect-the-chosen-accounts) · [X01-07](../../openspec/changes/define-mobile-wallet-handoffs/specs/mobile-wallet-handoffs/spec.md#scenario-x01-07-resolve-the-saved-login) · [X01-12](../../openspec/changes/define-mobile-wallet-handoffs/specs/mobile-wallet-handoffs/spec.md#scenario-x01-12-continue-without-a-connection) · [X01-13](../../openspec/changes/define-mobile-wallet-handoffs/specs/mobile-wallet-handoffs/spec.md#scenario-x01-13-distinguish-a-lookup-failure-from-absence) |
| T007 | US1 | 5 | [X01-01](../../openspec/changes/define-mobile-wallet-handoffs/specs/mobile-wallet-handoffs/spec.md#scenario-x01-01-link-deliberately) · [X01-02](../../openspec/changes/define-mobile-wallet-handoffs/specs/mobile-wallet-handoffs/spec.md#scenario-x01-02-create-at-the-site) · [X01-04](../../openspec/changes/define-mobile-wallet-handoffs/specs/mobile-wallet-handoffs/spec.md#scenario-x01-04-replace-or-remove) · [X01-08](../../openspec/changes/define-mobile-wallet-handoffs/specs/mobile-wallet-handoffs/spec.md#scenario-x01-08-finish-registration-before-linking) · [X01-11](../../openspec/changes/define-mobile-wallet-handoffs/specs/mobile-wallet-handoffs/spec.md#scenario-x01-11-protect-access-during-replacement) |
| T010 | US2 | 4 | [X01-03](../../openspec/changes/define-mobile-wallet-handoffs/specs/mobile-wallet-handoffs/spec.md#scenario-x01-03-sign-in-to-a-site-or-app) · [X01-09](../../openspec/changes/define-mobile-wallet-handoffs/specs/mobile-wallet-handoffs/spec.md#scenario-x01-09-complete-a-web-sign-in) · [X01-10](../../openspec/changes/define-mobile-wallet-handoffs/specs/mobile-wallet-handoffs/spec.md#scenario-x01-10-return-to-the-verified-app) · [X01-14](../../openspec/changes/define-mobile-wallet-handoffs/specs/mobile-wallet-handoffs/spec.md#scenario-x01-14-reject-a-switched-caller) |
| T015 | US3 | 3 | [X02-01](../../openspec/changes/define-mobile-wallet-handoffs/specs/mobile-wallet-handoffs/spec.md#scenario-x02-01-select-an-eligible-login) · [X02-05](../../openspec/changes/define-mobile-wallet-handoffs/specs/mobile-wallet-handoffs/spec.md#scenario-x02-05-select-an-eligible-login-privately) · [X02-06](../../openspec/changes/define-mobile-wallet-handoffs/specs/mobile-wallet-handoffs/spec.md#scenario-x02-06-explain-the-agent-result) |
| T017 | US3 | 5 | [X02-02](../../openspec/changes/define-mobile-wallet-handoffs/specs/mobile-wallet-handoffs/spec.md#scenario-x02-02-approve-a-bounded-action) · [X02-03](../../openspec/changes/define-mobile-wallet-handoffs/specs/mobile-wallet-handoffs/spec.md#scenario-x02-03-refuse-credential-disclosure) · [X02-07](../../openspec/changes/define-mobile-wallet-handoffs/specs/mobile-wallet-handoffs/spec.md#scenario-x02-07-require-both-decisions) · [X02-09](../../openspec/changes/define-mobile-wallet-handoffs/specs/mobile-wallet-handoffs/spec.md#scenario-x02-09-stop-a-changed-request) · [X02-12](../../openspec/changes/define-mobile-wallet-handoffs/specs/mobile-wallet-handoffs/spec.md#scenario-x02-12-deny-an-incomplete-admission) |
| T019 | US4 | 5 | [X02-04](../../openspec/changes/define-mobile-wallet-handoffs/specs/mobile-wallet-handoffs/spec.md#scenario-x02-04-end-agent-use) · [X02-08](../../openspec/changes/define-mobile-wallet-handoffs/specs/mobile-wallet-handoffs/spec.md#scenario-x02-08-observe-managed-use) · [X02-10](../../openspec/changes/define-mobile-wallet-handoffs/specs/mobile-wallet-handoffs/spec.md#scenario-x02-10-withdraw-an-active-sign-in) · [X02-11](../../openspec/changes/define-mobile-wallet-handoffs/specs/mobile-wallet-handoffs/spec.md#scenario-x02-11-close-the-task) · [X02-13](../../openspec/changes/define-mobile-wallet-handoffs/specs/mobile-wallet-handoffs/spec.md#scenario-x02-13-reconcile-a-revoked-operation) |

**Return paths** · [Recheck the 2 reused routes](contracts/interactions.md#return-routes) under current permissions before accepting a returned result.

## Implementation strategy

X02 depends on a current wallet holder and chain, W04 and W12 decisions, W10 containment and W14 evidence. The independent broker admits only its explicitly enabled operation. Neither path grants the other’s authority.

**Suggested first increment** · After setup and foundation, finish US1 through T008 and independently demonstrate its checkpoint. Then add one story at a time and repeat the earlier checks. This order leaves the original [release tiers](../../openspec/changes/define-mobile-wallet-handoffs/coverage.md) unchanged.

1. Enable X01 only for an opted-in authenticated connection. Compare the exact origin, account, relying party and selected revision before separate lookup, link and platform ceremony decisions.
2. For X02 verify both exact approvals against current enrollment before retrieval. Persist admission before dispatch. Correlate one bounded response with the original task even if authority later ends.

Approval of this document covers task scope only. Implementation, product qualification and release each need separate authorization.
