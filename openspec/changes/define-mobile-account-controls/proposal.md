## Why

Signing in, trusting a phone, opening a vault and acknowledging an alert have different consequences.

## What Changes

- Define **Account, devices, sessions and alerts** for openPass on mobile. Show the current account and target device on each sensitive action. Route alerts to an authenticated details screen. Treat account sign-out, permission removal and device removal as distinct actions.
- Map 45 original previews to [observable acceptance criteria](specs/mobile-account-controls/spec.md) in the [workflow index](coverage.md). Preserve each original destination and proposed release.
- Cover [P27 Account and settings](coverage.md#p27), [P28 Trusted devices](coverage.md#p28), [P29 Account activity](coverage.md#p29), [P30 Notification Center](coverage.md#p30).
- Refine [Screen 29 Trusted devices](design.md#screen-29-trusted-devices) in [54 review states](coverage.md#screen-29-trusted-devices). Reuse optional phone setup and the My vaults shield. Show separate outcomes for session sign-out, withdrawal of one permission and account device removal.
- Refine [Screen 34 Account and Settings](design.md#screen-34-account-and-settings) across [78 states](coverage.md#screen-34-account-and-settings). Require verified account changes, private delivery, independent phone permissions, the existing session list and a deletion review that preserves approved ownership and administrator coverage.
- Detail [Screen 35 Account activity](design.md#screen-35-account-activity) across [12 review states](coverage.md#p29). Open Security → Active sessions from Screen 34 or follow a sign-in alert from Notification Center.
- Detail [Screen 36 Notification Center](design.md#screen-36-notification-center) across [12 review states](coverage.md#p30). Open the bell or a private notification.
- Record [group A design approval](../../../requirements/mobile-design-catalog.md#batch-review) for P27, P29 and P30. Implementation and release require separate decisions.
- Record design approval for [W2-01 One verification clock](design.md#w2-01-one-verification-clock) for P28. Show three minutes of device verification with silent checks every 15 seconds. Keep vault inactivity independent.
- Record design approval for [W2-02 Deletion and retained records](design.md#w2-02-deletion-and-retained-records) for P27. Require a current, account-specific retention summary before final deletion. Separate loss of access from removal of retained records.
- Record design approval for [W2-03 Ownership and mandatory removal](design.md#w2-03-ownership-and-mandatory-removal) for P27. Require a current ownership inventory for voluntary exit. Keep immediate company removal available independently of any transfer.
- Record design approval for [W2-04 Session receipts and private alerts](design.md#w2-04-session-receipts-and-private-alerts) for P29, P30. Use confirmed service results for each session. Keep required security notices available when optional notifications are disabled.
- Record design approval for [W2-06 Optional export before deletion](design.md#w2-06-optional-export-before-deletion) for P27. Offer encrypted Personal export only where the Beta workflow is eligible. Keep deletion independently available when that export is unsupported.
- Record design approval for [W2-12 Work sign-in and account discovery](design.md#w2-12-work-sign-in-and-account-discovery) for P27. Confirm the email before showing a company. Require an explicit provider identity binding and current membership before opening work access.
- Record design approval for [W2-16 Breach reports that lose their source](design.md#w2-16-breach-reports-that-lose-their-source) for P30. Require a current eligible report before an actionable breach alert. Preserve prior work when the source loses eligibility.

## Capabilities

### New Capabilities

- `mobile-account-controls` covers P27–P30 in the [mobile design catalog](../../../requirements/mobile-design-catalog.md).

### Modified Capabilities

None. [Human password vault](../expand-openpass-password-manager/specs/human-password-vault/spec.md) remains the governing reference for existing behavior. Preserve standalone use without a linked wallet. openWallet retains passkey custody.

## Impact

**Speckit handoff** · [009-mobile-account-controls](../../../specs/009-mobile-account-controls/spec.md) is the approved feature specification for this change. Its [planned checks](../../../specs/009-mobile-account-controls/acceptance.md) cover all 62 scenarios. Brett approved this handoff on 2026-12-28 for design and specification only.

**Formally adopted · 2026-12-28** · Brett approved all 62 scenarios for [P27–P30 in the adoption record](../../../requirements/mobile-spec-adoption.md#p27-p30) without exclusions. The [authority review and future checks](design.md#review-before-adoption) separate the approved target from implementation and qualification.

This adopted specification defines target behavior for mobile clients and the handoffs in the [design](design.md). It authorizes no runtime, storage, credential, policy or deployment changes. Release labels describe the original design inventory. They do not establish availability or qualification.
