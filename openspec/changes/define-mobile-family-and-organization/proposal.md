## Why

A membership, a recovery approval and a beneficiary designation are easy to confuse. None should silently confer the other two.

## What Changes

- Define **Family, organizations and emergency access** for openPass on mobile. Display issuer, group and role before a decision. Separate membership invitations, co-approval of recovery and delayed beneficiary access into independent records.
- Map 40 original previews to [observable acceptance criteria](specs/mobile-family-and-organization/spec.md) in the [workflow index](coverage.md). Preserve each original destination and proposed release.
- Cover [P38 Family and organizations](coverage.md#p38), [P39 Assisted recovery](coverage.md#p39), [P40 Emergency Access](coverage.md#p40).
- Detail [Screen 33 Family and organization management](design.md#screen-33-family-and-organization-management) in [75 connected review states](coverage.md#screen-33-family-and-organization-management). The five Beta destinations cover the hub, household and ownership handoff. The seven Future destinations cover the company, domain proof, membership requests, groups and admins.
- Extend P38-01 through P38-04 with P38-05 through P38-20. Distinguish a membership decision from vault permissions, the two parties’ roles from ownership of their data, and a pending handoff from a confirmed change. Leave P39 and P40 independent.
- Record approval of the Screen 33 design and [ownership policy](design.md#screen-33-family-and-organization-management). The [account deletion checklist](../define-mobile-account-controls/design.md#screen-34-account-and-settings) reuses the same transfer and administrator rules. Release scope and implementation remain separate.
- Detail [Screen 46 Assisted recovery](design.md#screen-46-assisted-recovery) across [13 review states](coverage.md#p39). Open Recovery plans to configure helpers or request support from a replacement phone.
- Detail [Screen 47 Emergency Access](design.md#screen-47-emergency-access) across [15 review states](coverage.md#p40). Invite a verified beneficiary to an explicit set of eligible vaults.
- Record [group C design approval](../../../requirements/mobile-design-catalog.md#batch-review) for P39 and P40. Implementation and release require separate decisions.
- Record design approval for [W2-03 Ownership and mandatory removal](design.md#w2-03-ownership-and-mandatory-removal) for P38. Require a current ownership inventory for voluntary exit. Keep immediate company removal available independently of any transfer.
- Record design approval for [W2-10 Owner recovery and helper thresholds](design.md#w2-10-owner-recovery-and-helper-thresholds) for P39. Keep standalone kit recovery available. For an enrolled assisted plan, require one designated household helper or two distinct designated organization approvers within 24 hours.
- Record design approval for [W2-11 Emergency waiting and access windows](design.md#w2-11-emergency-waiting-and-access-windows) for P40. Default to a seven-day wait followed by at most 24 hours of view-only access to explicitly selected private vaults.

## Capabilities

### New Capabilities

- `mobile-family-and-organization` covers P38–P40 in the [mobile design catalog](../../../requirements/mobile-design-catalog.md).

### Modified Capabilities

None. [Human password vault](../expand-openpass-password-manager/specs/human-password-vault/spec.md) remains the governing reference for existing behavior. Preserve standalone use without a linked wallet. openWallet retains passkey custody.

## Impact

**Speckit handoff** · [011-mobile-family-and-organization](../../../specs/011-mobile-family-and-organization/spec.md) is the approved feature specification for this change. Its [planned checks](../../../specs/011-mobile-family-and-organization/acceptance.md) cover all 49 scenarios. Brett approved this handoff on 2026-12-28 for design and specification only.

**Formally adopted · 2026-12-28** · Brett approved all 49 scenarios for [P38–P40 in the adoption record](../../../requirements/mobile-spec-adoption.md#p38-p40) without exclusions. The [authority review and future checks](design.md#review-before-adoption) separate the approved target from implementation and qualification.

This adopted specification defines target behavior for mobile clients and the handoffs in the [design](design.md). It authorizes no runtime, storage, credential, policy or deployment changes. Release labels describe the original design inventory. They do not establish availability or qualification.
