# Feature Specification — Connect passkey and agent sign-ins

**openPass · X01–X02 · 2 requirements · 27 scenarios**

**Handoff approved by Brett** · 2026-12-28 · Provisional feature `013-mobile-wallet-handoffs` · Design and specification only

**Input** · Adopted `define-mobile-wallet-handoffs` requirements. The passkey path needs the holder and selected login. The agent path also needs a live grant, policy, reviewer and independent broker decision.

[Adoption](../../requirements/mobile-spec-adoption.md#x01-x02) · [OpenSpec](../../openspec/changes/define-mobile-wallet-handoffs/proposal.md) · [Design](../../openspec/changes/define-mobile-wallet-handoffs/design.md#review-before-adoption) · [Original routes](../../openspec/changes/define-mobile-wallet-handoffs/coverage.md) · [Dependency order](../../requirements/mobile-speckit-handoff.md#order) · [Planned checks](acceptance.md) · [Quality checklist](checklists/requirements.md)

## User Scenarios & Testing

Story priorities describe the order of review within this feature. The original release suggestions and all adopted scenarios still apply.

### User Story 1 - Check before linking a passkey (Priority P1)

A login owner wants to see whether a matching passkey exists before deciding to link anything.

**Why this priority** · An availability check is the lowest-authority step and must remain optional.

**Independent test** · Compare a verified negative with an expired lookup. Enable the account connection without approving a login association.

**Acceptance scenarios** · [FR-001](acceptance.md#fr-001)

1. **Given** an approved account connection, **when** the owner declines a credential link, **then** the login receives no credential reference. [X01-06](../../openspec/changes/define-mobile-wallet-handoffs/specs/mobile-wallet-handoffs/spec.md#scenario-x01-06-connect-the-chosen-accounts)
2. **Given** a previously matching lookup, **when** the result expires, **then** the indication clears without claiming there is no passkey. [X01-13](../../openspec/changes/define-mobile-wallet-handoffs/specs/mobile-wallet-handoffs/spec.md#scenario-x01-13-distinguish-a-lookup-failure-from-absence)

### User Story 2 - Return only to the original requester (Priority P2)

A holder wants a wallet-confirmed sign-in to reach only the intended site or app.

**Why this priority** · A previously checked account still needs a separately verified current request.

**Independent test** · Compare a normal site request with a switched app and a cancelled handoff. Check the return to the original login.

**Acceptance scenarios** · [FR-001](acceptance.md#fr-001)

1. **Given** several eligible accounts, **when** the holder chooses one and confirms, **then** only the verified requester receives the current protocol response. [X01-09](../../openspec/changes/define-mobile-wallet-handoffs/specs/mobile-wallet-handoffs/spec.md#scenario-x01-09-complete-a-web-sign-in)
2. **Given** a changed caller, **when** the ceremony returns, **then** the result is discarded without submitting a password. [X01-14](../../openspec/changes/define-mobile-wallet-handoffs/specs/mobile-wallet-handoffs/spec.md#scenario-x01-14-reject-a-switched-caller)

### User Story 3 - Authorize a single enrolled agent operation (Priority P3)

A reviewer wants to see exactly what the agent can do and what will be returned before an operation starts.

**Why this priority** · This path has two separate authorities and can remain unavailable while human sign-in works.

**Independent test** · Provide a live wallet grant and vary the connector, destination and enrolled item. Compare with a request matching both approvals.

**Acceptance scenarios** · [FR-002](acceptance.md#fr-002)

1. **Given** two apparent approvals, **when** the acting holder or destination changes, **then** the broker refuses the changed operation. [X02-07](../../openspec/changes/define-mobile-wallet-handoffs/specs/mobile-wallet-handoffs/spec.md#scenario-x02-07-require-both-decisions)
2. **Given** a valid wallet decision, **when** the item lacks broker enrollment, **then** no credential is retrieved and no upstream contact occurs. [X02-12](../../openspec/changes/define-mobile-wallet-handoffs/specs/mobile-wallet-handoffs/spec.md#scenario-x02-12-deny-an-incomplete-admission)

### User Story 4 - Account for a revocation in flight (Priority P3)

An owner wants later access stopped without repeating an already admitted operation.

**Why this priority** · Stopping new work and confirming the provider’s outcome are different decisions.

**Independent test** · Revoke just before admission, then replay the example with revocation just after admission. Withhold the provider sign-out receipt.

**Acceptance scenarios** · [FR-002](acceptance.md#fr-002)

1. **Given** an active task, **when** the owner revokes it, **then** future actions stop and outstanding provider sign-out stays visible. [X02-10](../../openspec/changes/define-mobile-wallet-handoffs/specs/mobile-wallet-handoffs/spec.md#scenario-x02-10-withdraw-an-active-sign-in)
2. **Given** one dispatch already admitted, **when** revocation arrives before its reply, **then** the original result is reconciled within its limits and never dispatched again. [X02-13](../../openspec/changes/define-mobile-wallet-handoffs/specs/mobile-wallet-handoffs/spec.md#scenario-x02-13-reconcile-a-revoked-operation)

### Edge Cases

- A verified negative differs from an expired result or an unavailable wallet. Local unlinking deletes neither a wallet key nor a site registration.
- After a cancelled passkey request, allow an explicit new password choice without automatic submission. A changed caller or login revision invalidates a returning result.
- A sample report cannot add a connector. A selected human login, wallet approval or browser session cannot replace enrolled broker authority.

## Requirements

### Functional Requirements

Each requirement includes every condition and exception in its linked OpenSpec scenarios. The examples above illustrate a subset.

**FR-001** · [X01 Passkey sign-in](../../openspec/changes/define-mobile-wallet-handoffs/specs/mobile-wallet-handoffs/spec.md#requirement-x01-passkey-sign-in) · [14 checks](acceptance.md#fr-001)

openPass must offer an optional openWallet handoff while preserving standalone password use and wallet custody.

**FR-002** · [X02 Agent sign-in via openPass](../../openspec/changes/define-mobile-wallet-handoffs/specs/mobile-wallet-handoffs/spec.md#requirement-x02-agent-sign-in-via-openpass) · [13 checks](acceptance.md#fr-002)

openPass must limit each agent sign-in to an independently authorized broker action without exposing vault credentials.

### Decision rules

- A check-only account binding is separate from a saved credential reference. Confirm the exact site, relying party and account again before acting on a match. [X01-06](../../openspec/changes/define-mobile-wallet-handoffs/specs/mobile-wallet-handoffs/spec.md#scenario-x01-06-connect-the-chosen-accounts) · [X01-13](../../openspec/changes/define-mobile-wallet-handoffs/specs/mobile-wallet-handoffs/spec.md#scenario-x01-13-distinguish-a-lookup-failure-from-absence) · [X01-14](../../openspec/changes/define-mobile-wallet-handoffs/specs/mobile-wallet-handoffs/spec.md#scenario-x01-14-reject-a-switched-caller)
- Match both decisions to the same holder, workload composition, audience, task, enrolled item, fixed connector, operation, destination, limits and permitted output. A missing match stops the request before credential retrieval. [X02-07](../../openspec/changes/define-mobile-wallet-handoffs/specs/mobile-wallet-handoffs/spec.md#scenario-x02-07-require-both-decisions) · [X02-12](../../openspec/changes/define-mobile-wallet-handoffs/specs/mobile-wallet-handoffs/spec.md#scenario-x02-12-deny-an-incomplete-admission)
- [A01](../../requirements/mobile-speckit-convergence.md#a01) · Saved-login lookup requires opt-in and the current unlocked Personal login. Account onboarding uses a separate ceremony. A lookup cannot link or sign in.
- [A10](../../requirements/mobile-speckit-convergence.md#a10) · Before durable admission, require the matching authoritative shared-use decision and apply independent broker limits. Never debit the same ancestor allowance again.
- [A11](../../requirements/mobile-speckit-convergence.md#a11) · Compare issuer, tenant and the earliest applicable expiry across both current decisions. A personal ceremony supplies no broker authority.

### Key Entities

- **Account check** · one authorized login and verified site, a bounded status and its validity.
- **Login association** · the approved encrypted opaque reference and permitted labels for a single login. The key remains in openWallet.
- **Broker decision** · the verified issuer and tenant, earliest effective expiry, exact enrolled item, acting holder, composition, task, destination, operation, remaining budget and permitted response.
- **Operation receipt** · the original admission, outcome and any outstanding external closure.

## Success Criteria

### Measurable Outcomes

- **SC-001** · A lookup is usable for at most 60 seconds. It creates zero credential associations and performs zero sign-ins.
- **SC-002** · A successful ceremony returns to one verified requester. No changed caller receives a result or a fallback password.
- **SC-003** · Both authorities must agree on every admitted operation. One approval alone permits zero dispatches.
- **SC-004** · Revocation before admission leaves zero dispatches. Revocation after admission leaves at most one bounded result and zero repeat dispatches.

## Assumptions

**Prior specifications** · [004-mobile-onboarding](../004-mobile-onboarding/spec.md) · [005-mobile-vault-items](../005-mobile-vault-items/spec.md) · [009-mobile-account-controls](../009-mobile-account-controls/spec.md) · openWallet `026-mobile-wallet-workflows` · openWallet `027-mobile-agent-management` · openWallet `028-mobile-agent-protection` · openWallet `029-mobile-agent-oversight`

X01 depends on P03–P04, P27, W01 and W03. The caller and relying party must support the ceremony. Failure leaves standalone openPass and local unlinking available.

X02 depends on a current wallet holder and chain, W04 and W12 decisions, W10 containment and W14 evidence. The independent broker admits only its explicitly enabled operation. Neither path grants the other’s authority.

**Scope** · These are target behaviors. Provider availability, platform qualification, implementation and release require separate evidence and authorization.

**Adopted decisions** · [W2-23](../../openspec/changes/define-mobile-wallet-handoffs/design.md#w2-23-verified-passkey-handoff) · [W2-24](../../openspec/changes/define-mobile-wallet-handoffs/design.md#w2-24-independent-agent-sign-in-decisions)
