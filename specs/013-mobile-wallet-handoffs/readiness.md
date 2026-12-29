# 013 · Connect passkey and agent sign-ins

**openPass · 14 of 14 · Readiness design approved by Brett · 2026-12-28**

[Combined decision](../../requirements/mobile-speckit-readiness.md) · [Specification](spec.md) · [Plan](plan.md) · [Tasks](tasks.md) · [Acceptance](acceptance.md) · [Review checklist](checklists/readiness.md)

**Assessment** · Last, after both products. The stories can be reviewed using supplied predecessor evidence. Integration depends on the actual owner results below. Implementation remains deferred.

**Before integration** · W01 and W03 require actual provider and lookup contract evidence before integration. W04, W10, W11, W12 and W14 supply agent authority, containment and audit evidence. Keep each unavailable path closed independently.

**Approved decisions** · [R01](../../requirements/mobile-speckit-readiness.md#r01) · [R02](../../requirements/mobile-speckit-readiness.md#r02) · [R05](../../requirements/mobile-speckit-readiness.md#r05) · [R06](../../requirements/mobile-speckit-readiness.md#r06) · [R07](../../requirements/mobile-speckit-readiness.md#r07)

**Approved clarifications** · [A01](../../requirements/mobile-speckit-convergence.md#a01) · [A10](../../requirements/mobile-speckit-convergence.md#a10) · [A11](../../requirements/mobile-speckit-convergence.md#a11)

**Original preview tiers** · 17 MVP · 17 Beta

## First bounded scope

Start with an opted-in connection, an unlocked Personal login and an exact HTTPS site. Contrast a verified no-match with an expired or failed lookup. Keep a second, unrelated agent request for an independently enrolled item.

Start with T001 and T002, then T003–T008 for US1. Keep T022 as the cross-cutting check after the stories. Use the approved task paths and require a reviewed change for any further revision. The first scope does not promote later tiers.

## Evidence from predecessors

| Required feature | Required input and response to missing evidence |
| --- | --- |
| [004 · Sign in and open Personal](../004-mobile-onboarding/readiness.md) | Require the original signed-in owner and unlocked Personal scope. A lock retires the check and its return target. |
| [005 · Save and use private items](../005-mobile-vault-items/readiness.md) | Recheck the selected login, revision and exact verified caller. A changed destination must start a new interaction. |
| [009 · Manage an account and its sessions](../009-mobile-account-controls/readiness.md) | Read the opted-in account connection and session. An unavailable wallet leaves local login use and permitted unlinking intact. |
| openWallet 026 · Set up and recover a wallet | Use only a verified wallet endpoint and the supported provider and lookup contracts. A failed check supplies no positive or negative match. |
| openWallet 027 · Register agents and delegate work | Bind holder, composition and live ancestry to one operation. A change or missing proof stops the request. |
| openWallet 028 · Protect and contain agents | Apply active policy, holds and credential eligibility at use. A later provider timeout stays unresolved. |
| openWallet 029 · Decide and audit agent requests | Match the exact current wallet decision, holder separation, remaining budget and output limits. Return the matching broker receipt to W12 and separate outcomes to W14. |

Passkey sign-in returns only through the verified request. Broker admission requires current matching authorities, effective expiry, live chain and the same consumption decision. A human login cannot substitute for enrollment.

**If a dependency fails** · Withhold an unsupported agent action. Keep local unlink and ordinary password use independent. An unavailable wallet cannot create a fallback session or trigger silent submission.

## Story checkpoints

The two examples per story identify the independent check. The full [acceptance map](tasks.md#acceptance-coverage) remains binding. Only the named pairs have disjoint file scopes within their own story. Each pair waits for its documented predecessor and rejoins before integration.

### US1 · Check before linking a passkey

P1 · T003–T008 · 10 primary cases · [FR-001](contracts/interactions.md#fr-001)

**Independent check** · Compare a verified negative with an expired lookup. Enable the account connection without approving a login association. [X01-06](../../openspec/changes/define-mobile-wallet-handoffs/specs/mobile-wallet-handoffs/spec.md#scenario-x01-06-connect-the-chosen-accounts) → T005 · [X01-13](../../openspec/changes/define-mobile-wallet-handoffs/specs/mobile-wallet-handoffs/spec.md#scenario-x01-13-distinguish-a-lookup-failure-from-absence) → T005

**SC-001** · A lookup is usable for at most 60 seconds. It creates zero credential associations and performs zero sign-ins.

**Order** · After T004, T005 and T006 may proceed together. Finish with T008.

### US2 · Return only to the original requester

P2 · T009–T012 · 4 primary cases · [FR-001](contracts/interactions.md#fr-001)

**Independent check** · Compare a normal site request with a switched app and a cancelled handoff. Check the return to the original login. [X01-09](../../openspec/changes/define-mobile-wallet-handoffs/specs/mobile-wallet-handoffs/spec.md#scenario-x01-09-complete-a-web-sign-in) → T010 · [X01-14](../../openspec/changes/define-mobile-wallet-handoffs/specs/mobile-wallet-handoffs/spec.md#scenario-x01-14-reject-a-switched-caller) → T010

**SC-002** · A successful ceremony returns to one verified requester. No changed caller receives a result or a fallback password.

**Order** · After T009, T010 and T011 may proceed together. Finish with T012.

### US3 · Authorize a single enrolled agent operation

P3 · T013–T018 · 8 primary cases · [FR-002](contracts/interactions.md#fr-002)

**Independent check** · Provide a live wallet grant and vary the connector, destination and enrolled item. Compare with a request matching both approvals. [X02-07](../../openspec/changes/define-mobile-wallet-handoffs/specs/mobile-wallet-handoffs/spec.md#scenario-x02-07-require-both-decisions) → T017 · [X02-12](../../openspec/changes/define-mobile-wallet-handoffs/specs/mobile-wallet-handoffs/spec.md#scenario-x02-12-deny-an-incomplete-admission) → T017

**SC-003** · Both authorities must agree on every admitted operation. One approval alone permits zero dispatches.

**Order** · After T014, T015 and T016 may proceed together. Finish with T018.

### US4 · Account for a revocation in flight

P3 · T019–T021 · 5 primary cases · [FR-002](contracts/interactions.md#fr-002)

**Independent check** · Revoke just before admission, then replay the example with revocation just after admission. Withhold the provider sign-out receipt. [X02-10](../../openspec/changes/define-mobile-wallet-handoffs/specs/mobile-wallet-handoffs/spec.md#scenario-x02-10-withdraw-an-active-sign-in) → T019 · [X02-13](../../openspec/changes/define-mobile-wallet-handoffs/specs/mobile-wallet-handoffs/spec.md#scenario-x02-13-reconcile-a-revoked-operation) → T019

**SC-004** · Revocation before admission leaves zero dispatches. Revocation after admission leaves at most one bounded result and zero repeat dispatches.

**Order** · After T018, T019 and T020 may proceed together. Finish with T021.

## Evidence boundary

Record request aliases, scope match, expiry, holder count, admission, dispatch count, bounded result and separate external termination. Discard all keys, assertions, reusable references, credentials, cookies and unredacted responses.

The [quickstart](quickstart.md) defines the planned walkthrough. Associate future results with the exact revision, scenario, supported client, expected and observed disposition, and any missing evidence. Separate synthetic checks from platform and physical evidence. A pending reply remains unknown until the original owner resolves it.

### Native scope

| Task | Project | Planned command coverage |
| --- | --- | --- |
| T012 | clients/android-vault | Offline debug build named |

## File review

Compared with the local openPass code reference `c3ac81fc7463`. Present means a path exists in that snapshot. Proposed means it is absent there. Neither establishes behavior.

**26 source paths** · 16 present · 10 proposed · 7 shared across features. **18 planned test files** · 4 used by several tasks. No listed test path exists in this reference.

The final selector covers the planned filenames on paper. Preserve the individual checks and separate build requirements. No command was run against product code.

| Code-relative source | Reference | Tasks | Feature order |
| --- | --- | --- | --- |
| `src/human-vault/mobile/wallet-handoffs/connection-context.ts` | Proposed | T001 | 013 |
| `src/human-vault/mobile/wallet-handoffs/request-binding.ts` | Proposed | T002 | 013 |
| `src/human-vault/wallet-lookup.ts` | Present | T002, T005 | 013 |
| `src/policy/admit-use.ts` | Present | T002, T017 | 013 |
| `src/human-vault/mobile/wallet-handoffs/account-check.ts` | Proposed | T003 | 013 |
| `src/human-vault/mobile/wallet-handoffs/login-association.ts` | Proposed | T004 | 013 |
| `src/human-vault/web/wallet-reference.mjs` | Present | T006 | 013 |
| `src/human-vault/wallet-passkeys.ts` | Present | T007, T010 | 013 |
| `src/human-vault/web/crypto.mjs` | Present | T007 | 004 → 006 → 008 → 010 → 013 |
| `src/human-vault/web/vault.mjs` | Present | T008, T012, T018 | 004 → 005 → 006 → 007 → 008 → 009 → 010 → 011 → 012 → 013 |
| `src/human-vault/web/wallet-passkey-controls.mjs` | Present | T008, T011, T022 | 013 |
| `src/human-vault/server.ts` | Present | T008, T012, T018, T021 | 004 → 005 → 006 → 007 → 008 → 009 → 010 → 011 → 012 → 013 |
| `src/human-vault/mobile/wallet-handoffs/ceremony.ts` | Proposed | T009 | 013 |
| `src/human-vault/browser-handoff.ts` | Present | T010 | 005 → 013 |
| `src/human-vault/web/android-return.mjs` | Present | T012 | 004 → 013 |
| `clients/android-vault/src/main/java/one/opensoft/openpass/vault/VaultActivity.java` | Present | T012 | 004 → 010 → 013 |
| `src/human-vault/mobile/wallet-handoffs/broker-decision.ts` | Proposed | T013 | 013 |
| `src/human-vault/mobile/wallet-handoffs/operation-receipt.ts` | Proposed | T014 | 013 |
| `src/human-vault/mobile/wallet-handoffs/private-selection.ts` | Proposed | T015 | 013 |
| `src/human-vault/web/broker-review.mjs` | Proposed | T016, T021 | 013 |
| `src/api/agent-uses.ts` | Present | T017, T018, T021, T022 | 013 |
| `src/policy/revoke.ts` | Present | T019 | 013 |
| `src/storage/uses.ts` | Present | T019 | 013 |
| `src/storage/audit.ts` | Present | T019, T021, T022 | 013 |
| `src/human-vault/web/broker-outcome.mjs` | Proposed | T020 | 013 |
| `src/human-vault/web/vault-lock.mjs` | Present | T022 | 004 → 005 → 006 → 007 → 008 → 009 → 010 → 011 → 012 → 013 |

### Planned test ownership

| Approved test path | Tasks | Primary cases |
| --- | --- | --- |
| `tests/acceptance/mobile/wallet-handoffs/setup.test.ts` | T001 | 0 |
| `tests/acceptance/mobile/wallet-handoffs/foundation.test.ts` | T002 | 0 |
| `tests/acceptance/mobile/wallet-handoffs/us1-records.test.ts` | T003, T004 | 0 |
| `tests/acceptance/mobile/wallet-handoffs/us1-rules.test.ts` | T005, T007 | 10 |
| `tests/browser/mobile/wallet-handoffs/us1-view.mjs` | T006 | 0 |
| `tests/browser/mobile/wallet-handoffs/us1-flow.mjs` | T008 | 0 |
| `tests/acceptance/mobile/wallet-handoffs/us2-records.test.ts` | T009 | 0 |
| `tests/acceptance/mobile/wallet-handoffs/us2-rules.test.ts` | T010 | 4 |
| `tests/browser/mobile/wallet-handoffs/us2-view.mjs` | T011 | 0 |
| `tests/browser/mobile/wallet-handoffs/us2-flow.mjs` | T012 | 0 |
| `tests/acceptance/mobile/wallet-handoffs/us3-records.test.ts` | T013, T014 | 0 |
| `tests/acceptance/mobile/wallet-handoffs/us3-rules.test.ts` | T015, T017 | 8 |
| `tests/browser/mobile/wallet-handoffs/us3-view.mjs` | T016 | 0 |
| `tests/browser/mobile/wallet-handoffs/us3-flow.mjs` | T018 | 0 |
| `tests/acceptance/mobile/wallet-handoffs/us4-rules.test.ts` | T019 | 5 |
| `tests/browser/mobile/wallet-handoffs/us4-view.mjs` | T020 | 0 |
| `tests/browser/mobile/wallet-handoffs/us4-flow.mjs` | T021 | 0 |
| `tests/browser/mobile/wallet-handoffs/finish.mjs` | T022 | 0 |

A zero identifies supporting work such as a record, view or integration check. It does not waive the linked story outcome. The primary case column counts scenario assignments, not completed tests.
