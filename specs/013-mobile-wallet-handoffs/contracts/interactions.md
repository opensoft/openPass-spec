# Interaction contracts — Connect passkey and agent sign-ins

**openPass · X01–X02** · [Plan](../plan.md) · [Records](../data-model.md) · [Validation](../quickstart.md) · [Original routes](../../../openspec/changes/define-mobile-wallet-handoffs/coverage.md)

## Shared boundary

These are proposed user and service interactions. Existing governed names, versions and authority checks still apply. Do not treat these descriptions as transport schemas.

Leave standalone password use available by explicit choice. A wallet match cannot sign in, and a wallet decision alone cannot admit an agent. Refuse mismatches before credential retrieval or upstream contact.

Bind an action to the current actor, scope, selected object, applicable version and originating view. Before a protected effect, check permission and freshness again. A changed context invalidates the review. A lost reply offers a status check against the same operation. Retire a dismissed view before accepting any return.

## FR-001

[X01 Passkey sign-in](../../../openspec/changes/define-mobile-wallet-handoffs/specs/mobile-wallet-handoffs/spec.md#requirement-x01-passkey-sign-in) · [14 planned cases](../acceptance.md#fr-001)

**Request** · Choose an eligible Personal login and explicitly check, link or sign in.

**Permitted result** · Distinguish available, no-match, selection-required, reference-unavailable, locked and unavailable. Offer wallet-side selection, separate linking consent and a one-use return to the verified requester.

**Refusal or interruption** · Clear stale status. Offer private unlink or a new check. On cancellation restore focus without submission. Retirement requires verified distinct replacement use and separate wallet approval.

**Dependency cases** · [X01-13](../../../openspec/changes/define-mobile-wallet-handoffs/specs/mobile-wallet-handoffs/spec.md#scenario-x01-13-distinguish-a-lookup-failure-from-absence) · [X01-14](../../../openspec/changes/define-mobile-wallet-handoffs/specs/mobile-wallet-handoffs/spec.md#scenario-x01-14-reject-a-switched-caller)

[A01](../../../requirements/mobile-speckit-convergence.md#a01) · Clear the status after at most 60 seconds or on context change. Treat failure as unknown. Only openWallet can confirm the binding, approve a separate reference or answer a fresh verified platform request.

[R07](../../../requirements/mobile-speckit-readiness.md#r07) · The lookup needs a versioned contract and matching wallet and consumer fixtures. Linking and a fresh ceremony each require their own consent and applicable platform evidence. Keep unsupported paths unavailable without blocking standalone vault access. Private passkey material stays in openWallet.

## FR-002

[X02 Agent sign-in via openPass](../../../openspec/changes/define-mobile-wallet-handoffs/specs/mobile-wallet-handoffs/spec.md#requirement-x02-agent-sign-in-via-openpass) · [13 planned cases](../acceptance.md#fr-002)

**Request** · Inspect a scoped wallet request and privately review an eligible enrolled operation.

**Permitted result** · Verify both decisions, record admission and return only the permitted bounded result. Keep the picker, reusable credentials and private sessions away from the agent.

**Refusal or interruption** · Deny an unconfigured connector or stale request. Reconcile admitted work once. Distinguish a closed task from an unconfirmed provider sign-out.

**Dependency cases** · [X02-12](../../../openspec/changes/define-mobile-wallet-handoffs/specs/mobile-wallet-handoffs/spec.md#scenario-x02-12-deny-an-incomplete-admission) · [X02-13](../../../openspec/changes/define-mobile-wallet-handoffs/specs/mobile-wallet-handoffs/spec.md#scenario-x02-13-reconcile-a-revoked-operation)

[A10](../../../requirements/mobile-speckit-convergence.md#a10) · Use one operation identity. A missing decision or earlier hold blocks dispatch. Reconcile an admitted result once without replay or unconfirmed sign-out claims.

[A11](../../../requirements/mobile-speckit-convergence.md#a11) · Deny absent, mismatched or expired evidence before credential retrieval. Bind the admission record to the verified decision without recording secrets.

[R07](../../../requirements/mobile-speckit-readiness.md#r07) · For each fixed enrolled operation, require the current holder, live chain, one authoritative shared-use decision and independent broker authorization. Match issuer, tenant and earliest expiry. Bind the receipt to durable admission and the original operation. Never replay an unknown result or treat unconfirmed external closure as success.

## Return routes

Keep the caller and its selected record separate from the destination. Verify the result on return. Cancelling creates no new authority.

| From | Existing destination | Review before accepting a result |
| --- | --- | --- |
| [X01.5 Saved login](../../../openspec/changes/define-mobile-wallet-handoffs/coverage.md#x01) | [P04.1 Full details](../../../openspec/changes/define-mobile-vault-items/coverage.md#p04) | [X01-01](../../../openspec/changes/define-mobile-wallet-handoffs/specs/mobile-wallet-handoffs/spec.md#scenario-x01-01-link-deliberately) · [X01-07](../../../openspec/changes/define-mobile-wallet-handoffs/specs/mobile-wallet-handoffs/spec.md#scenario-x01-07-resolve-the-saved-login) · [X01-13](../../../openspec/changes/define-mobile-wallet-handoffs/specs/mobile-wallet-handoffs/spec.md#scenario-x01-13-distinguish-a-lookup-failure-from-absence) |
| [X01.18 Quick access](../../../openspec/changes/define-mobile-wallet-handoffs/coverage.md#x01) | [P03.1 Quick access](../../../openspec/changes/define-mobile-onboarding/coverage.md#p03) | [X01-05](../../../openspec/changes/define-mobile-wallet-handoffs/specs/mobile-wallet-handoffs/spec.md#scenario-x01-05-continue-independently) · [X01-12](../../../openspec/changes/define-mobile-wallet-handoffs/specs/mobile-wallet-handoffs/spec.md#scenario-x01-12-continue-without-a-connection) · [X01-13](../../../openspec/changes/define-mobile-wallet-handoffs/specs/mobile-wallet-handoffs/spec.md#scenario-x01-13-distinguish-a-lookup-failure-from-absence) |
