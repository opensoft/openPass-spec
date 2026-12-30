## Why

Owners need to know which product approves an action, which holds the credential and what happens if one is unavailable.

## What Changes

- Define **Linked passkey and agent sign-in** for openPass on mobile. openPass owns the saved login, opaque reference and broker experience. openWallet owns passkey material, holder verification and grant decisions. Correlate each return to the initiating request and site.
- Map 34 original previews to [observable acceptance criteria](specs/mobile-wallet-handoffs/spec.md) in the [workflow index](coverage.md). Preserve each original destination and proposed release.
- Cover [X01 Passkey sign-in](coverage.md#x01), [X02 Agent sign-in via openPass](coverage.md#x02).
- Detail [Screen 48 Passkey sign-in](design.md#screen-48-passkey-sign-in) across [18 review states](coverage.md#x01). Start at a saved login or a verified site or app request.
- Detail [Screen 49 Agent sign-in via openPass](design.md#screen-49-agent-sign-in-via-openpass) across [16 review states](coverage.md#x02). Follow an agent request from openWallet into the private openPass login picker.
- Record [group F design approval](../../../requirements/mobile-design-catalog.md#batch-review) for X01 and X02. Implementation and release require separate decisions.
- Record design approval for [W2-23 Verified passkey handoff](design.md#w2-23-verified-passkey-handoff) for X01. Keep lookup, linking and sign-in separate. Offer a passkey only for the verified caller, account and relying party with a compatible provider.
- Record design approval for [W2-24 Independent agent sign-in decisions](design.md#w2-24-independent-agent-sign-in-decisions) for X02. Allow one enrolled broker operation only when the wallet grant and an independent openPass decision still match. Keep the sign-in unavailable otherwise.

## Capabilities

### New Capabilities

- `mobile-wallet-handoffs` covers X01–X02 in the [mobile design catalog](../../../requirements/mobile-design-catalog.md).

### Modified Capabilities

None. [Human password vault](../expand-openpass-password-manager/specs/human-password-vault/spec.md) remains the governing reference for existing behavior. Preserve the [passkey provider contract](../show-openwallet-passkey-availability/proposal.md) and keep all private passkey material in openWallet.

## Impact

**Speckit handoff** · [013-mobile-wallet-handoffs](../../../specs/013-mobile-wallet-handoffs/spec.md) is the approved feature specification for this change. Its [planned checks](../../../specs/013-mobile-wallet-handoffs/acceptance.md) cover all 27 scenarios. Brett approved this handoff on 2026-12-28 for design and specification only.

**Formally adopted · 2026-12-28** · Brett approved all 27 scenarios for [X01–X02 in the adoption record](../../../requirements/mobile-spec-adoption.md#x01-x02) without exclusions. The [authority review and future checks](design.md#review-before-adoption) separate the approved target from implementation and qualification.

This adopted specification defines target behavior for mobile clients and the handoffs in the [design](design.md). It authorizes no runtime, storage, credential, policy or deployment changes. Release labels describe the original design inventory. They do not establish availability or qualification.
