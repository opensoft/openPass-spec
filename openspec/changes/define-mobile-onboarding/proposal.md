## Why

The approved first nine mobile designs take a new owner from first launch to My vaults. Screen 10 carries that journey into Personal using the selected Quick access layout. The existing vault requirements describe individual operations, but leave gaps between screens, especially after a cancelled sign-in, a lost reply or an optional step skipped on a new phone.

## What Changes

- Give each screen a permanent number in the [mobile design catalog](../../../requirements/mobile-design-catalog.md), with a preview, navigation and links to its acceptance scenarios.
- Define first launch, email-first account discovery, link or code confirmation and sign-in choices. Default to passwordless email for standalone owners. Confirm organization membership through its provider.
- Distinguish account sign-in, Personal creation, optional device setup and independent vault authorization.
- Describe an optional Emergency Kit with one recovery secret in text and QR form, and review before importing passwords from a provider, browser or CSV. Starting empty remains a first-class choice.
- Record My vaults as the signed-in destination and define the Personal contents workflow for search, favorite tiles, recent items, the codes shortcut and scoped item actions.
- Trace the 37 source previews in P01–P03 through the [original workflow index](coverage.md), including the setup summary and safe return from settings or help.
- Connect the [approved Screen 10 integration](design.md#integration-review-for-screen-10) to seven reused routes and the separate account settings path. Preserve the approved layout.
- Track design approval, formal adoption and future qualification separately. Preserve the existing human vault and openWallet boundaries.
- Record [group A design approval](../../../requirements/mobile-design-catalog.md#batch-review) for Screen 10 integration (P03). Implementation and release require separate decisions.
- Record design approval for [W2-01 One verification clock](design.md#w2-01-one-verification-clock) for P01. Show three minutes of device verification with silent checks every 15 seconds. Keep vault inactivity independent.
- Record design approval for [W2-12 Work sign-in and account discovery](design.md#w2-12-work-sign-in-and-account-discovery) for P01. Confirm the email before showing a company. Require an explicit provider identity binding and current membership before opening work access.
- Record design approval for [W2-15 Supported files and kit recovery](design.md#w2-15-supported-files-and-kit-recovery) for P01. Use a versioned, per-client list of accepted formats. Start with local login CSV and verified kit output. Gate provider archives and typed restores separately.

## Capabilities

### New Capabilities

- `mobile-onboarding` covers openPass screens 01–08, their transitions, failure handling and the handoff to My vaults.
- `mobile-vault-directory` describes the My vaults screen, its independent phone and vault controls, Add vault and account navigation.
- `mobile-vault-contents` covers Screen 10, the Quick access home and full-list view inside an unlocked Personal vault.

### Modified Capabilities

None of the archived capabilities change. This proposal builds on the active [human password vault change](../expand-openpass-password-manager/specs/human-password-vault/spec.md). The two Android scenarios now share the approved W2-01 display and expiry rules.

## Impact

**Speckit handoff** · [004-mobile-onboarding](../../../specs/004-mobile-onboarding/spec.md) is the approved feature specification for this change. Its [planned checks](../../../specs/004-mobile-onboarding/acceptance.md) cover all 79 scenarios. Brett approved this handoff on 2026-12-28 for design and specification only.

**Formally adopted · 2026-12-28** · Brett approved all 79 scenarios for [P01–P03 in the adoption record](../../../requirements/mobile-spec-adoption.md#p01-p03) without exclusions. The [authority review and future checks](design.md#review-before-adoption) separate the approved target from implementation and qualification.

This change contains design records and acceptance criteria only. Future work touches the mobile client, identity and discovery services, provider returns, vault and device operations, local kit output and import adapters. It adds no application code, provider configuration, live data, migration, deployment or release approval. All previews use fictional data. No passkey custody moves into openPass.
