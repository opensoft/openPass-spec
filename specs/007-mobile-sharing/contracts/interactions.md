# Interaction contracts — Share a login or a vault

**openPass · P17–P20** · [Plan](../plan.md) · [Records](../data-model.md) · [Validation](../quickstart.md) · [Original routes](../../../openspec/changes/define-mobile-sharing/coverage.md)

## Shared boundary

These are proposed user and service interactions. Existing governed names, versions and authority checks still apply. Do not treat these descriptions as transport schemas.

Never charge a view for status. Require a named eligible recipient and the complete link for delivery. Only the vault owner may change vault grants.

Bind an action to the current actor, scope, selected object, applicable version and originating view. Before a protected effect, check permission and freshness again. A changed context invalidates the review. A lost reply offers a status check against the same operation. Retire a dismissed view before accepting any return.

## FR-001

[P17 Sharing Center](../../../openspec/changes/define-mobile-sharing/specs/mobile-sharing/spec.md#requirement-p17-sharing-center) · [10 planned cases](../acceptance.md#fr-001)

**Request** · Open a sent or expiring link and request closure.

**Permitted result** · Report one authoritative link state across all views.

**Refusal or interruption** · On timeout show Checking delivery or the unresolved closure without disclosing recipient inventory.

**Dependency cases** · [P17-10](../../../openspec/changes/define-mobile-sharing/specs/mobile-sharing/spec.md#scenario-p17-10-reconcile-link-status-across-lists)

## FR-002

[P18 Share one item](../../../openspec/changes/define-mobile-sharing/specs/mobile-sharing/spec.md#requirement-p18-share-one-item) · [11 planned cases](../acceptance.md#fr-002)

**Request** · Review a named same-issuer and same-tenant recipient and bounded snapshot.

**Permitted result** · Issue only the reviewed scope and record the service deadline.

**Refusal or interruption** · Refuse a stale item, ineligible recipient or unsupported field.

**Dependency cases** · [P18-11](../../../openspec/changes/define-mobile-sharing/specs/mobile-sharing/spec.md#scenario-p18-11-order-the-last-view-against-revocation)

## FR-003

[P19 Receive an item](../../../openspec/changes/define-mobile-sharing/specs/mobile-sharing/spec.md#requirement-p19-receive-an-item) · [11 planned cases](../acceptance.md#fr-003)

**Request** · Authenticate the intended recipient and explicitly spend a view.

**Permitted result** · Deliver once and offer a separate save where permitted.

**Refusal or interruption** · If closure won, reveal nothing. Resolve an interrupted save without reopening the link.

**Dependency cases** · [P19-11](../../../openspec/changes/define-mobile-sharing/specs/mobile-sharing/spec.md#scenario-p19-11-settle-a-copy-at-closure)

[A05](../../../requirements/mobile-speckit-convergence.md#a05) · Bind the chosen vault, save operation and any selected item and reviewed revision. Distinguish created, updated, skipped and unresolved results. Never infer an update from a matching label.

## FR-004

[P20 Shared vaults](../../../openspec/changes/define-mobile-sharing/specs/mobile-sharing/spec.md#requirement-p20-shared-vaults) · [15 planned cases](../acceptance.md#fr-004)

**Request** · Review owner-controlled invitations, roles or removal.

**Permitted result** · Default ordinary invites to Viewer. Limit a guest to reading one shared vault. Show surviving rights and key status.

**Refusal or interruption** · Recompute a changed preview. Retry interrupted rotation without repeating removal.

## Return routes

Keep the caller and its selected record separate from the destination. Verify the result on return. Cancelling creates no new authority.

| From | Existing destination | Review before accepting a result |
| --- | --- | --- |
| [P17.7 Revoke access](../../../openspec/changes/define-mobile-sharing/coverage.md#p17) | [P18.10 Revoke access](../../../openspec/changes/define-mobile-sharing/coverage.md#p18) | [P17-02](../../../openspec/changes/define-mobile-sharing/specs/mobile-sharing/spec.md#scenario-p17-02-revoke-from-the-center) · [P17-06](../../../openspec/changes/define-mobile-sharing/specs/mobile-sharing/spec.md#scenario-p17-06-revoke-only-the-selected-link) · [P17-10](../../../openspec/changes/define-mobile-sharing/specs/mobile-sharing/spec.md#scenario-p17-10-reconcile-link-status-across-lists) |
| [P18.12 Quick access](../../../openspec/changes/define-mobile-sharing/coverage.md#p18) | [P03.1 Quick access](../../../openspec/changes/define-mobile-onboarding/coverage.md#p03) | [P18-04](../../../openspec/changes/define-mobile-sharing/specs/mobile-sharing/spec.md#scenario-p18-04-end-access) · [P18-10](../../../openspec/changes/define-mobile-sharing/specs/mobile-sharing/spec.md#scenario-p18-10-confirm-the-end-of-access) |
| [P19.7 Unlock Personal](../../../openspec/changes/define-mobile-sharing/coverage.md#p19) | [P02.5 Unlock Personal](../../../openspec/changes/define-mobile-onboarding/coverage.md#p02) | [P19-02](../../../openspec/changes/define-mobile-sharing/specs/mobile-sharing/spec.md#scenario-p19-02-save-to-a-vault) · [P19-07](../../../openspec/changes/define-mobile-sharing/specs/mobile-sharing/spec.md#scenario-p19-07-unlock-a-destination-separately) |
