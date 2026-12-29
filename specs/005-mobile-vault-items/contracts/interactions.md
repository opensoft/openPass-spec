# Interaction contracts — Save and use private items

**openPass · P04–P10** · [Plan](../plan.md) · [Records](../data-model.md) · [Validation](../quickstart.md) · [Original routes](../../../openspec/changes/define-mobile-vault-items/coverage.md)

## Shared boundary

These are proposed user and service interactions. Existing governed names, versions and authority checks still apply. Do not treat these descriptions as transport schemas.

Recheck field eligibility and the verified caller immediately before delivery. A changed destination gets no previously approved value.

Bind an action to the current actor, scope, selected object, applicable version and originating view. Before a protected effect, check permission and freshness again. A changed context invalidates the review. A lost reply offers a status check against the same operation. Retire a dismissed view before accepting any return.

## FR-001

[P04 Saved login](../../../openspec/changes/define-mobile-vault-items/specs/mobile-vault-items/spec.md#requirement-p04-saved-login) · [10 planned cases](../acceptance.md#fr-001)

**Request** · Select a login revision and choose Reveal or Copy.

**Permitted result** · Expose only the requested permitted field for the bounded interval.

**Refusal or interruption** · Mask on lock. Leave a newer clipboard value alone.

## FR-002

[P05 New login and generator](../../../openspec/changes/define-mobile-vault-items/specs/mobile-vault-items/spec.md#requirement-p05-new-login-and-generator) · [11 planned cases](../acceptance.md#fr-002)

**Request** · Review a new login or generated candidate.

**Permitted result** · Save once after duplicate and revision checks.

**Refusal or interruption** · Discard uncommitted values and reconcile uncertain writes by reference.

## FR-003

[P06 Login autofill](../../../openspec/changes/define-mobile-vault-items/specs/mobile-vault-items/spec.md#requirement-p06-login-autofill) · [12 planned cases](../acceptance.md#fr-003)

**Request** · Choose an account for a verified browser or Android caller.

**Permitted result** · Fill only matching credentials for the unchanged request.

**Refusal or interruption** · Refuse unknown apps, origin changes and stale selections.

[A03](../../../requirements/mobile-speckit-convergence.md#a03) · Verify before disclosing matches and again before use. A transfer also needs live authorization, a valid expiry, its passphrase and a one-time system handoff. Any save requires independent write permission.

## FR-004

[P07 Secure notes](../../../openspec/changes/define-mobile-vault-items/specs/mobile-vault-items/spec.md#requirement-p07-secure-notes) · [12 planned cases](../acceptance.md#fr-004)

**Request** · Open a note with a protected field and attachment.

**Permitted result** · Expose the field or open the attachment only on its own permitted action.

**Refusal or interruption** · Failed replacement keeps the last confirmed attachment.

## FR-005

[P08 Payment cards](../../../openspec/changes/define-mobile-vault-items/specs/mobile-vault-items/spec.md#requirement-p08-payment-cards) · [13 planned cases](../acceptance.md#fr-005)

**Request** · Edit a policy-eligible card.

**Permitted result** · Save permitted details and mask the number. Keep code entry at the merchant.

**Refusal or interruption** · Block restricted values in reveal, copy, history and export.

**Dependency cases** · [P08-12](../../../openspec/changes/define-mobile-vault-items/specs/mobile-vault-items/spec.md#scenario-p08-12-apply-the-restricted-card-profile) · [P08-13](../../../openspec/changes/define-mobile-vault-items/specs/mobile-vault-items/spec.md#scenario-p08-13-protect-a-preexisting-restricted-field)

[A04](../../../requirements/mobile-speckit-convergence.md#a04) · Deny a restore that cannot establish the original vault and item or would disclose a restricted legacy value.

## FR-006

[P09 Identity and addresses](../../../openspec/changes/define-mobile-vault-items/specs/mobile-vault-items/spec.md#requirement-p09-identity-and-addresses) · [12 planned cases](../acceptance.md#fr-006)

**Request** · Select an identity and linked address.

**Permitted result** · Preview affected records before updating a shared address.

**Refusal or interruption** · Rebuild the preview when the reference set changes.

## FR-007

[P10 Checkout autofill](../../../openspec/changes/define-mobile-vault-items/specs/mobile-vault-items/spec.md#requirement-p10-checkout-autofill) · [13 planned cases](../acceptance.md#fr-007)

**Request** · Review billing, shipping and payment choices.

**Permitted result** · Send compatible approved fields once to the selected merchant.

**Refusal or interruption** · Cancel on a changed destination. No purchase or code entry follows automatically.

**Dependency cases** · [P10-13](../../../openspec/changes/define-mobile-vault-items/specs/mobile-vault-items/spec.md#scenario-p10-13-keep-checkout-independent)

## Return routes

This group owns its original destinations. For optional onward paths, follow the [feature assumptions](../spec.md#assumptions). On return re-read the original scope before showing an effect.
