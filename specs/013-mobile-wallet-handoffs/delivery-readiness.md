# 013 · Connect passkey and agent sign-ins

**openPass · Step 14 of 14 · Brett approved the written criteria · 2026-12-28 · Design and specification only · Implementation on hold**

[Combined approval](../../requirements/mobile-delivery-readiness.md#approved-decisions) · [Feature order](../../requirements/mobile-delivery-readiness.md#feature-order) · [Reviewer checklist](checklists/delivery-readiness.md) · [Delivery plan](delivery-plan.md) · [Approved scope](spec.md) · [OpenSpec](../../openspec/changes/define-mobile-wallet-handoffs/design.md)

**Dependent on 004, 005, 009, 026, 027, 028, 029.** The approved plan covers 4 stories, 22 open tasks and 27 primary cases. It leaves the exact delivery revision, responsible owner, client selection and execution decision open.

## First story

**Check before linking a passkey** · T001–T008 including setup and foundation · 10 primary cases

For lookup, distinguish a verified negative from timeout, expiry, selection required and unsupported versions. Record caller and scope without treating a match as authority to sign in.

**Scope to settle** · X01 still needs compatible provider and lookup versions, immutable fixtures, caller evidence and separate consent. X02 needs current holder, chain, policy, budget and a matching broker decision for the enrolled operation.

| MVP only | Beta only | Future only | Multiple tiers |
| --- | --- | --- | --- |
| 8 | 0 | 0 | 2 |

These are first-story case counts by original preview tier. A single tier cannot cover every original route in this first story. Use the [case evidence map](../../requirements/mobile-delivery-readiness/case-evidence.csv) for the exact routes and the [approved acceptance map](acceptance.md) for the full conditions.

| Criterion | Story | Primary task | Route tiers |
| --- | --- | --- | --- |
| [X01-13 · Distinguish a lookup failure from absence](../../openspec/changes/define-mobile-wallet-handoffs/specs/mobile-wallet-handoffs/spec.md#scenario-x01-13-distinguish-a-lookup-failure-from-absence) | US1 | T005 | MVP |
| [X01-07 · Resolve the saved login](../../openspec/changes/define-mobile-wallet-handoffs/specs/mobile-wallet-handoffs/spec.md#scenario-x01-07-resolve-the-saved-login) | US1 | T005 | MVP |
| [X02-13 · Reconcile a revoked operation](../../openspec/changes/define-mobile-wallet-handoffs/specs/mobile-wallet-handoffs/spec.md#scenario-x02-13-reconcile-a-revoked-operation) | US4 | T019 | Beta |

## Open decisions

| Open item | When it matters | Evidence still needed |
| --- | --- | --- |
| 3.1 | Scope review | Review of trade-offs, current authority and tiers, accessible names, cancellation, interrupted results and loss of access. |
| 3.2 | Before implementation | Named owner, revision, clients, tiers, dependencies, selected cases, evidence mapping and explicit exclusions. |
| 3.3 | Before implementation | Separate recorded product and security decisions for the selected scope. Build, device and release results remain independent. |

[OpenSpec 3.1, 3.2, 3.3](../../openspec/changes/define-mobile-wallet-handoffs/tasks.md#3-prepare-a-separate-implementation-handoff) · [Proposed reviewer roles](../../requirements/mobile-delivery-readiness/open-reviews.csv). No person has been assigned by this review. These items remain open after design approval.

## Dependency evidence

| Prior example | US1 reference | Boundary at entry | Approved receiving example |
| --- | --- | --- | --- |
| 004 · [M10-11](../../openspec/changes/define-mobile-onboarding/specs/mobile-vault-contents/spec.md#scenario-m10-11-lock-and-retire-the-view) | [X01-07](../../openspec/changes/define-mobile-wallet-handoffs/specs/mobile-wallet-handoffs/spec.md#scenario-x01-07-resolve-the-saved-login) · T005 | Lock Personal with a lookup outstanding. Ignore the reply and require a new authorized selection. | [X01-07](../../openspec/changes/define-mobile-wallet-handoffs/specs/mobile-wallet-handoffs/spec.md#scenario-x01-07-resolve-the-saved-login) · US1 |
| 005 · [P06-05](../../openspec/changes/define-mobile-vault-items/specs/mobile-vault-items/spec.md#scenario-p06-05-verify-the-android-app) | [X01-07](../../openspec/changes/define-mobile-wallet-handoffs/specs/mobile-wallet-handoffs/spec.md#scenario-x01-07-resolve-the-saved-login) · T005 | Bind account and relying party for lookup. An available credential cannot authenticate a changed app or caller. | [X01-14](../../openspec/changes/define-mobile-wallet-handoffs/specs/mobile-wallet-handoffs/spec.md#scenario-x01-14-reject-a-switched-caller) · US2 |
| 009 · [P27-08](../../openspec/changes/define-mobile-account-controls/specs/mobile-account-controls/spec.md#scenario-p27-08-respect-provider-and-wallet-boundaries) | [X01-12](../../openspec/changes/define-mobile-wallet-handoffs/specs/mobile-wallet-handoffs/spec.md#scenario-x01-12-continue-without-a-connection) · T005 | Withdraw the optional connection. Keep standalone sign-in and permitted local unlinking available without a provider callback. | [X01-12](../../openspec/changes/define-mobile-wallet-handoffs/specs/mobile-wallet-handoffs/spec.md#scenario-x01-12-continue-without-a-connection) · US1 |
| 026 · openWallet W01-12 | [X01-13](../../openspec/changes/define-mobile-wallet-handoffs/specs/mobile-wallet-handoffs/spec.md#scenario-x01-13-distinguish-a-lookup-failure-from-absence) · T005 | Combine an unsupported lookup version with a valid wallet account. Report unavailability and forbid both a negative inference and automatic linking. | [X01-13](../../openspec/changes/define-mobile-wallet-handoffs/specs/mobile-wallet-handoffs/spec.md#scenario-x01-13-distinguish-a-lookup-failure-from-absence) · US1 |
| 027 · openWallet W04-14 | [X01-06](../../openspec/changes/define-mobile-wallet-handoffs/specs/mobile-wallet-handoffs/spec.md#scenario-x01-06-connect-the-chosen-accounts) · T005 | A personal connection supplies no agent grant. Defer proof of the enrolled operation and composition to X02. | [X02-07](../../openspec/changes/define-mobile-wallet-handoffs/specs/mobile-wallet-handoffs/spec.md#scenario-x02-07-require-both-decisions) · US3 |
| 028 · openWallet W10-05 | [X01-13](../../openspec/changes/define-mobile-wallet-handoffs/specs/mobile-wallet-handoffs/spec.md#scenario-x01-13-distinguish-a-lookup-failure-from-absence) · T005 | A lookup outcome gives no evidence about agent containment. Require a current policy and hold decision for X02. | [X02-12](../../openspec/changes/define-mobile-wallet-handoffs/specs/mobile-wallet-handoffs/spec.md#scenario-x02-12-deny-an-incomplete-admission) · US3 |
| 029 · openWallet W12-15 | [X01-07](../../openspec/changes/define-mobile-wallet-handoffs/specs/mobile-wallet-handoffs/spec.md#scenario-x01-07-resolve-the-saved-login) · T005 | A saved login match is not an admission. Require both decisions in US3 and preserve the separate revocation check in US4. | [X02-13](../../openspec/changes/define-mobile-wallet-handoffs/specs/mobile-wallet-handoffs/spec.md#scenario-x02-13-reconcile-a-revoked-operation) · US4 |

The first-story references explain the earliest scope. Keep each later example at its assigned story. An early check cannot discharge it. [Handoffs with task references](../../requirements/mobile-delivery-readiness/handoffs.csv).

### Later returns

| Entry | Feature order | Condition still to prove |
| --- | --- | --- |
| W01.13 → X01.1 | 026 → 013 | Account confirmation cannot link a credential or sign in. |
| W12.9 → X02.3 | 029 → 013 | A private selection gives no broker authority. |

## Evidence limits

| Story | Cases | Primary tasks | View | Flow | Cases spanning tiers |
| --- | --- | --- | --- | --- | --- |
| US1 | 10 | T005, T007 | T006 | T008 | 2 |
| US2 | 4 | T010 | T011 | T012 | 0 |
| US3 | 8 | T015, T017 | T016 | T018 | 0 |
| US4 | 5 | T019 | T020 | T021 | 0 |

The approved coverage table gives 6 tasks primary cases. The other 16 support setup, records, views, flows or the final check. Keep the view and flow observations separate from the rule result. Retain [T022](tasks.md#phase-7--polish-and-cross-cutting-concerns) after the last story.

The final selectors cover 9 planned TypeScript files and 9 browser files by name. The default package test pattern omits the browser files. Retain a distinct browser result for the affected stories.

**Native scope** · [T012](tasks.md#phase-4--user-story-2--return-only-to-the-original-requester-p2) `clients/android-vault`. Build evidence must match each task’s resulting revision. A debug build cannot establish physical client behavior.

### Shared files outside direct dependencies

The following earlier features change a common file without supplying a direct product prerequisite. Reconcile the last accepted file revision before the receiving task and identify the earlier behavior needing another check.

| Path | Earlier task | Receiving task | When |
| --- | --- | --- | --- |
| `clients/android-vault/src/main/java/one/opensoft/openpass/vault/VaultActivity.java` | 010/T022 | 013/T012 | US2 |
| `src/human-vault/server.ts` | 012/T023 | 013/T008 | US1 |
| `src/human-vault/web/crypto.mjs` | 010/T006 | 013/T007 | US1 |
| `src/human-vault/web/vault-lock.mjs` | 012/T024 | 013/T022 | Close |
| `src/human-vault/web/vault.mjs` | 012/T018 | 013/T008 | US1 |

[Complete shared file order](../../requirements/mobile-delivery-planning/shared-files.csv).

### Linked decisions

The first two stories depend on the lookup contract and the provider’s own evidence. They cannot establish agent authority. For US3, match the live wallet decision to the exact broker operation. Retain the US4 finding separately if revocation or a missing receipt leaves the result unknown. See [E06](../../requirements/mobile-delivery-readiness.md#e06).

## Stop and resume

A pre-admission revocation prevents dispatch. A later revocation permits only reconciliation of the original admitted operation, with no repeated debit or dispatch. Preserve standalone password use when permitted.

**Minimum record** · Record request aliases, scope match, expiry, holder count, admission, dispatch count, bounded result and separate external termination. Discard all keys, assertions, reusable references, credentials, cookies and unredacted responses.

[Planned task coverage](tasks.md#acceptance-coverage) · [Later qualification](quickstart.md#later-qualification) · [Approved baseline](delivery-baseline.md) · [Evidence rules](../../requirements/mobile-delivery-readiness.md#e05)
