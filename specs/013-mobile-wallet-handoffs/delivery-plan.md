# 013 · Connect passkey and agent sign-ins

**openPass · Step 14 of 14 · Delivery plan approved by Brett · 2026-12-28 · Design and specification only**

[Combined plan](../../requirements/mobile-delivery-plan.md#delivery-order) · [Approved baseline](delivery-baseline.md) · [Spec Kit plan](plan.md) · [Task order](tasks.md#dependencies-and-execution-order) · [Acceptance](acceptance.md) · [Walkthrough](quickstart.md#fictional-walkthrough)

**First outcome** · Qualify passkey sign-in and agent use independently after the seven predecessor assessments.

22 open tasks · 4 story increments · 27 primary scenarios · 34 original previews (17 / 17 / 0 in MVP / Beta / Future order)

## Entry

| Input from | Paired cases | Check before relying on the result |
| --- | --- | --- |
| [004](../004-mobile-onboarding/delivery-plan.md) | [M10-11](../../openspec/changes/define-mobile-onboarding/specs/mobile-vault-contents/spec.md#scenario-m10-11-lock-and-retire-the-view) → [X01-07](../../openspec/changes/define-mobile-wallet-handoffs/specs/mobile-wallet-handoffs/spec.md#scenario-x01-07-resolve-the-saved-login) | Lock Personal with a lookup outstanding. Ignore the reply and require a new authorized selection. |
| [005](../005-mobile-vault-items/delivery-plan.md) | [P06-05](../../openspec/changes/define-mobile-vault-items/specs/mobile-vault-items/spec.md#scenario-p06-05-verify-the-android-app) → [X01-14](../../openspec/changes/define-mobile-wallet-handoffs/specs/mobile-wallet-handoffs/spec.md#scenario-x01-14-reject-a-switched-caller) | Replace the requesting package or signer. Deliver neither a ceremony result nor a fallback password. |
| [009](../009-mobile-account-controls/delivery-plan.md) | [P27-08](../../openspec/changes/define-mobile-account-controls/specs/mobile-account-controls/spec.md#scenario-p27-08-respect-provider-and-wallet-boundaries) → [X01-12](../../openspec/changes/define-mobile-wallet-handoffs/specs/mobile-wallet-handoffs/spec.md#scenario-x01-12-continue-without-a-connection) | Withdraw the optional connection. Keep standalone sign-in and permitted local unlinking available without a provider callback. |
| openWallet 026 | openWallet W01-12 → [X01-13](../../openspec/changes/define-mobile-wallet-handoffs/specs/mobile-wallet-handoffs/spec.md#scenario-x01-13-distinguish-a-lookup-failure-from-absence) | Combine an unsupported lookup version with a valid wallet account. Report unavailability and forbid both a negative inference and automatic linking. |
| openWallet 027 | openWallet W04-14 → [X02-07](../../openspec/changes/define-mobile-wallet-handoffs/specs/mobile-wallet-handoffs/spec.md#scenario-x02-07-require-both-decisions) | Present wallet approval alone. Require the independent broker decision for the identical enrolled operation before dispatch. |
| openWallet 028 | openWallet W10-05 → [X02-12](../../openspec/changes/define-mobile-wallet-handoffs/specs/mobile-wallet-handoffs/spec.md#scenario-x02-12-deny-an-incomplete-admission) | Apply a hold immediately before admission. Deny the request without retrieving a credential or dispatching work. |
| openWallet 029 | openWallet W12-15 → [X02-13](../../openspec/changes/define-mobile-wallet-handoffs/specs/mobile-wallet-handoffs/spec.md#scenario-x02-13-reconcile-a-revoked-operation) | Lose the provider response after one admission and then revoke. Match the original broker receipt and reconcile once without dispatching again. |

[Required inputs and failure responses](readiness.md#evidence-from-predecessors) · [Task references for both sides](../../requirements/mobile-delivery-planning/dependencies.csv)

Read W cases in openWallet. Use 004, 005, 009 and 026 for the X01 connection and ceremony. For X02 also require current holder and chain evidence from 027, policy and holds from 028, and the matching decision from 029. Neither integration can attest to the other.

Before implementation, identify the delivery owner and selected scope, record exclusions and obtain product and security review. The checks in [OpenSpec 3.1, 3.2, 3.3](../../openspec/changes/define-mobile-wallet-handoffs/tasks.md#3-prepare-a-separate-implementation-handoff) remain open. A design example may use a fictional result. The corresponding integration stays unconfirmed until the owning service supplies current evidence.

## Delivery sequence

Start US1 with [T001](tasks.md#phase-1--setup) then [T002](tasks.md#phase-2--foundational-prerequisites). Isolate personal view generations from broker request identities. Bind each callback to one original purpose. Refuse cross-channel evidence, stale decisions and any unsupported operation before retrieval or dispatch.

### US1 · Check before linking a passkey

[T003–T008](tasks.md#phase-3--user-story-1--check-before-linking-a-passkey-p1) · 10 primary cases · [FR-001](acceptance.md#fr-001)

Use a versioned check-only connection. Separate verified absence, expiry, selection, unsupported versions and unavailability. A lookup alone cannot link or sign in.

**Exit condition SC-001** · A lookup is usable for at most 60 seconds. It creates zero credential associations and performs zero sign-ins.

**Check together** · [X01-06 · Connect the chosen accounts](../../openspec/changes/define-mobile-wallet-handoffs/specs/mobile-wallet-handoffs/spec.md#scenario-x01-06-connect-the-chosen-accounts) · [X01-13 · Distinguish a lookup failure from absence](../../openspec/changes/define-mobile-wallet-handoffs/specs/mobile-wallet-handoffs/spec.md#scenario-x01-13-distinguish-a-lookup-failure-from-absence)

### US2 · Return only to the original requester

[T009–T012](tasks.md#phase-4--user-story-2--return-only-to-the-original-requester-p2) · 4 primary cases · [FR-001](acceptance.md#fr-001)

Verify the returning site or app against the original caller and obtain separate consent. Keep eligible standalone password use available after cancellation.

**Exit condition SC-002** · A successful ceremony returns to one verified requester. No changed caller receives a result or a fallback password.

**Check together** · [X01-09 · Complete a web sign-in](../../openspec/changes/define-mobile-wallet-handoffs/specs/mobile-wallet-handoffs/spec.md#scenario-x01-09-complete-a-web-sign-in) · [X01-14 · Reject a switched caller](../../openspec/changes/define-mobile-wallet-handoffs/specs/mobile-wallet-handoffs/spec.md#scenario-x01-14-reject-a-switched-caller)

### US3 · Authorize a single enrolled agent operation

[T013–T018](tasks.md#phase-5--user-story-3--authorize-a-single-enrolled-agent-operation-p3) · 8 primary cases · [FR-002](acceptance.md#fr-002)

Require current wallet authority and a matching openPass admission for one enrolled operation. Refuse substituted scope, changed composition and expired evidence.

**Exit condition SC-003** · Both authorities must agree on every admitted operation. One approval alone permits zero dispatches.

**Check together** · [X02-07 · Require both decisions](../../openspec/changes/define-mobile-wallet-handoffs/specs/mobile-wallet-handoffs/spec.md#scenario-x02-07-require-both-decisions) · [X02-12 · Deny an incomplete admission](../../openspec/changes/define-mobile-wallet-handoffs/specs/mobile-wallet-handoffs/spec.md#scenario-x02-12-deny-an-incomplete-admission)

### US4 · Account for a revocation in flight

[T019–T021](tasks.md#phase-6--user-story-4--account-for-a-revocation-in-flight-p3) · 5 primary cases · [FR-002](acceptance.md#fr-002)

Order revocation against admission. Reconcile the one bounded result without a second debit or dispatch and keep provider sign-out independent.

**Exit condition SC-004** · Revocation before admission leaves zero dispatches. Revocation after admission leaves at most one bounded result and zero repeat dispatches.

**Check together** · [X02-10 · Withdraw an active sign-in](../../openspec/changes/define-mobile-wallet-handoffs/specs/mobile-wallet-handoffs/spec.md#scenario-x02-10-withdraw-an-active-sign-in) · [X02-13 · Reconcile a revoked operation](../../openspec/changes/define-mobile-wallet-handoffs/specs/mobile-wallet-handoffs/spec.md#scenario-x02-13-reconcile-a-revoked-operation)

## Work order

Follow the stories in order. The minimum inputs below apply to isolated exercises only. Each pair may overlap after its prerequisite. Both tasks must finish before the next task.

| Story | Minimum inputs | After | Eligible pair | Rejoin at | Route tiers |
| --- | --- | --- | --- | --- | --- |
| US1 | Foundation only | T004 | T005 + T006 | T007 | MVP / Beta |
| US2 | US1 | T009 | T010 + T011 | T012 | MVP |
| US3 | Foundation only | T014 | T015 + T016 | T017 | Beta |
| US4 | US3 | T018 | T019 + T020 | T021 | Beta |

[Task sequence and checks](../../requirements/mobile-delivery-planning/work-order.csv) · [Original tiers and case owners](../../requirements/mobile-delivery-planning/routes.csv) · [Scope rules](../../requirements/mobile-delivery-plan.md#d03)

## Cross-feature returns

Revisit these surfaces when both sides are available. A simulated return leaves integrated acceptance open. The step numbers below identify where to perform that check.

| Route or surface | Recheck at | Required result |
| --- | --- | --- |
| openWallet W01.13 → X01.1 | 14 · 013 | Account confirmation cannot link a credential or sign in. |
| openWallet W12.9 → X02.3 | 14 · 013 | A private selection gives no broker authority. |

## Shared changes and checks

The feature touches 26 planned source paths, including 7 shared paths. Take the last accepted revision of each shared file before the receiving task. Counts below refer to paths.

- Receive from earlier features · [010](../010-mobile-access-continuity/delivery-plan.md) (2), [005](../005-mobile-vault-items/delivery-plan.md) (1), [012](../012-mobile-security-fixes/delivery-plan.md) (3), [004](../004-mobile-onboarding/delivery-plan.md) (1)
- Pass to later features · None

[Last and first tasks by path](../../requirements/mobile-delivery-planning/shared-files.csv) · [Approved source and test files](../../requirements/mobile-delivery/paths.csv)

**Android build evidence** · [T012](tasks.md#phase-4--user-story-2--return-only-to-the-original-requester-p2) `clients/android-vault`. Match the build to the resulting revision. Keep device evidence separate.

## Feature close

After all stories, use [T022](tasks.md#phase-7--polish-and-cross-cutting-concerns) for the combined check. With X01 unavailable, evaluate X02 solely on its own proofs. Reverse the outage and repeat. Then switch the caller and revoke immediately around admission. A successful path must never supply missing evidence for the other.

**If interrupted** · Close only the affected integration. Discard late personal results, reconcile an admitted operation by identity and retain local unlinking and standalone access where permitted.

**Evidence to retain** · Record request aliases, scope match, expiry, holder count, admission, dispatch count, bounded result and separate external termination. Discard all keys, assertions, reusable references, credentials, cookies and unredacted responses.

## Separate decisions

Keep an X01 result for each verified client and provider version. Keep X02 admission, dispatch and reconciliation outcomes by operation. A missing result blocks only the affected path. Neither result authorizes a pilot or release.
