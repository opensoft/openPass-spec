## Why

Opening a saved item, using it on a site and saving an edit have different disclosure risks. Keep each action tied to the selected vault, item revision and destination.

## What Changes

- Define **Items and autofill** for openPass on mobile. Use Full details as the default. The quick sheet offers shortcuts to the same actions. Confirm a proposed write once with its destination visible. Never auto-submit a filled form.
- Specify [Screen 11](../../../requirements/mobile-design-catalog.md#11-saved-login) with a masked login, separate reveal and copy actions and a private editor. Preserve the current revision when the user cancels or another device has already saved changes.
- Add [Screen 12](../../../requirements/mobile-design-catalog.md#12-new-login), sharing a generator between new and existing logins. Separate candidate preview, insertion and saving. Require review of duplicate accounts.
- Define [Screen 13](../../../requirements/mobile-design-catalog.md#13-payment-cards) for adding, viewing and editing a payment card. Cover individual field actions, policy restrictions and a billing choice scoped to the card. Keep checkout separate.
- Define [Screen 14](../../../requirements/mobile-design-catalog.md#14-secure-notes) for adding, viewing and editing secure notes. Keep protected fields separate from body copies and require explicit file selection, review and export.
- Define [Screen 17](../../../requirements/mobile-design-catalog.md#17-identity-and-addresses) for creating and viewing a saved profile, linking Physical, Billing and Shipping and reviewing edits to reused addresses. Keep checkout approval and verified credentials separate.
- Define [Screen 18](../../../requirements/mobile-design-catalog.md#18-checkout-autofill) for choosing an identity, shipping address, card and billing address, reviewing fields and approving one fill for a specific checkout. Keep saved records unchanged and order submission with the merchant.
- Define [Screen 19](../../../requirements/mobile-design-catalog.md#19-login-autofill) for choosing a matching website or Android login and confirming one fill. Keep manual sign-in, saving a new login and updating one selected password separate. Block unverified or stale requests.
- Map 11 original previews to [observable acceptance criteria](specs/mobile-vault-items/spec.md) in the [workflow index](coverage.md). Preserve each original destination and proposed release.
- Cover [P04 Saved login](coverage.md#p04), [P05 New login and generator](coverage.md#p05), [P06 Login autofill](coverage.md#p06), [P07 Secure notes](coverage.md#p07), [P08 Payment cards](coverage.md#p08), [P09 Identity and addresses](coverage.md#p09), [P10 Checkout autofill](coverage.md#p10).
- Record design approval for [W2-13 Card storage and checkout](design.md#w2-13-card-storage-and-checkout) for P08, P10. Do not save card security codes in the initial mobile profile. Permit card details only in an authorized vault with an explicit storage policy.

## Capabilities

### New Capabilities

- `mobile-vault-items` covers P04–P10 in the [mobile design catalog](../../../requirements/mobile-design-catalog.md).

### Modified Capabilities

None. [Human password vault](../expand-openpass-password-manager/specs/human-password-vault/spec.md) remains the governing reference for existing behavior. Preserve standalone use without a linked wallet. openWallet retains passkey custody.

## Impact

**Speckit handoff** · [005-mobile-vault-items](../../../specs/005-mobile-vault-items/spec.md) is the approved feature specification for this change. Its [planned checks](../../../specs/005-mobile-vault-items/acceptance.md) cover all 83 scenarios. Brett approved this handoff on 2026-12-28 for design and specification only.

**Formally adopted · 2026-12-28** · Brett approved all 83 scenarios for [P04–P10 in the adoption record](../../../requirements/mobile-spec-adoption.md#p04-p10) without exclusions. The [authority review and future checks](design.md#review-before-adoption) separate the approved target from implementation and qualification.

This adopted specification defines target behavior for mobile clients and the handoffs in the [design](design.md). It authorizes no runtime, storage, credential, policy or deployment changes. Release labels describe the original design inventory. They do not establish availability or qualification.
