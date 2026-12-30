## Why

A time-limited link, an independent copy and membership of a shared vault give recipients different rights after revocation.

## What Changes

- Define **Sharing, invitations and membership** for openPass on mobile. Show the sharing method and audience before confirmation. Open invitations in the existing review flow and record each decision under the original share. Confirm revocation at the authority for that share.
- Map 46 original previews to [observable acceptance criteria](specs/mobile-sharing/spec.md) in the [workflow index](coverage.md). Preserve each original destination and proposed release.
- Cover [P17 Sharing Center](coverage.md#p17), [P18 Share one item](coverage.md#p18), [P19 Receive an item](coverage.md#p19), [P20 Shared vaults](coverage.md#p20).
- Detail [Screen 32 Shared vaults](design.md#screen-32-shared-vaults) across [48 review states](coverage.md#screen-32-shared-vaults). Separate pending invitations, accepted membership, effective permissions, confirmed removal and the vault key update. Keep group access in Future.
- Detail [Screen 39 Sharing Center](design.md#screen-39-sharing-center) across [12 review states](coverage.md#p17). Open Sharing Center and choose Shared by me, Shared with me or Pending.
- Detail [Screen 40 Share one item](design.md#screen-40-share-one-item) across [12 review states](coverage.md#p18). Start at the unlocked login or Sharing Center.
- Detail [Screen 41 Receive an item](design.md#screen-41-receive-an-item) across [12 review states](coverage.md#p19). Open the invitation with the intended account.
- Record [group B design approval](../../../requirements/mobile-design-catalog.md#batch-review) for P17, P18 and P19. Implementation and release require separate decisions.
- Record design approval for [W2-05 Shared links and independent copies](design.md#w2-05-shared-links-and-independent-copies) for P17, P18, P19. Let the service decide whether delivery, saving or revocation won. Keep the saved copy separate from the source and its link.

## Capabilities

### New Capabilities

- `mobile-sharing` covers P17–P20 in the [mobile design catalog](../../../requirements/mobile-design-catalog.md).

### Modified Capabilities

None. [Human password vault](../expand-openpass-password-manager/specs/human-password-vault/spec.md) remains the governing reference for existing behavior. Preserve standalone use without a linked wallet. openWallet retains passkey custody.

## Impact

**Speckit handoff** · [007-mobile-sharing](../../../specs/007-mobile-sharing/spec.md) is the approved feature specification for this change. Its [planned checks](../../../specs/007-mobile-sharing/acceptance.md) cover all 47 scenarios. Brett approved this handoff on 2026-12-28 for design and specification only.

**Formally adopted · 2026-12-28** · Brett approved all 47 scenarios for [P17–P20 in the adoption record](../../../requirements/mobile-spec-adoption.md#p17-p20) without exclusions. The [authority review and future checks](design.md#review-before-adoption) separate the approved target from implementation and qualification.

This adopted specification defines target behavior for mobile clients and the handoffs in the [design](design.md). It authorizes no runtime, storage, credential, policy or deployment changes. Release labels describe the original design inventory. They do not establish availability or qualification.
