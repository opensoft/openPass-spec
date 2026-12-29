## Why

People reach the same login through lists, shortcuts, collections and search. Duplicating the record would make edits and deletion unreliable.

## What Changes

- Define **Collections, codes, history and search** for openPass on mobile. Resolve views to the same item identity. Keep collection membership, favorite state, archival and deletion distinct. Search defaults to its entry scope with an explicit switch to other unlocked vaults.
- Define [Screen 15](../../../requirements/mobile-design-catalog.md#15-collections) for manual collections in Personal. Cover the folder palette, selection, moves, overlapping memberships, Undo and deletion while preserving the underlying vault items.
- Define [Screen 16](../../../requirements/mobile-design-catalog.md#16-smart-collections) for saved rules within one vault. Specify All and Any, filter groups, distinct results, match explanations and safe editing and deletion.
- Define [Screen 20](../../../requirements/mobile-design-catalog.md#20-two-factor-authentication) for QR or setup key entry, service confirmation, a rotating six-digit code, destination-bound fill and saving a reviewed recovery set. Return to the existing login and keep code browsing separate.
- Define [Screen 21](../../../requirements/mobile-design-catalog.md#21-two-factor-codes) for finding, viewing and copying current codes across unlocked vaults from the existing Quick access home. Cover filtering, rollover, clipboard restrictions and immediate removal on access loss.
- Map 28 original previews to [observable acceptance criteria](specs/mobile-organization-and-search/spec.md) in the [workflow index](coverage.md). Preserve each original destination and proposed release.
- Cover [P11 Collections](coverage.md#p11), [P12 Smart collections](coverage.md#p12), [P13 Two-factor setup and fill](coverage.md#p13), [P14 Two-factor codes](coverage.md#p14), [P15 History, archive and trash](coverage.md#p15), [P16 Search and shortcuts](coverage.md#p16).
- Detail [Screen 37 History, archive and trash](design.md#screen-37-history-archive-and-trash) across [10 review states](coverage.md#p15). From an authorized item open History to compare a prior revision, or use Archive and Trash from its source vault.
- Detail [Screen 38 Search and shortcuts](design.md#screen-38-search-and-shortcuts) across [9 review states](coverage.md#p16). Start from Quick access or global Search.
- Record [group B design approval](../../../requirements/mobile-design-catalog.md#batch-review) for P15 and P16. Implementation and release require separate decisions.

## Capabilities

### New Capabilities

- `mobile-organization-and-search` covers P11–P16 in the [mobile design catalog](../../../requirements/mobile-design-catalog.md).

### Modified Capabilities

None. [Human password vault](../expand-openpass-password-manager/specs/human-password-vault/spec.md) remains the governing reference for existing behavior. Preserve standalone use without a linked wallet. openWallet retains passkey custody.

## Impact

**Speckit handoff** · [006-mobile-organization-and-search](../../../specs/006-mobile-organization-and-search/spec.md) is the approved feature specification for this change. Its [planned checks](../../../specs/006-mobile-organization-and-search/acceptance.md) cover all 67 scenarios. Brett approved this handoff on 2026-12-28 for design and specification only.

**Formally adopted · 2026-12-28** · Brett approved all 67 scenarios for [P11–P16 in the adoption record](../../../requirements/mobile-spec-adoption.md#p11-p16) without exclusions. The [authority review and future checks](design.md#review-before-adoption) separate the approved target from implementation and qualification.

This adopted specification defines target behavior for mobile clients and the handoffs in the [design](design.md). It authorizes no runtime, storage, credential, policy or deployment changes. Release labels describe the original design inventory. They do not establish availability or qualification.
