## Why

Owners need to know which access survives a lost device, a trip or a period without connectivity.

## What Changes

- Define **Recovery, offline access and travel** for openPass on mobile. Distinguish account proof from vault decryption. Offer established recovery methods and require an online authorization check before restoring ordinary access. Display local expiry separately.
- Map 54 original previews to [observable acceptance criteria](specs/mobile-access-continuity/spec.md) in the [workflow index](coverage.md). Preserve each original destination and proposed release.
- Cover [P31 Emergency Kit](coverage.md#p31), [P32 Lost device](coverage.md#p32), [P33 Replacement phone](coverage.md#p33), [P34 Offline Mode](coverage.md#p34), [P35 Travel Mode](coverage.md#p35).
- Detail [Screen 28 Emergency Kit management](design.md#screen-28-emergency-kit-management) across [48 review states](coverage.md#screen-28-emergency-kit-management). Reuse first-run setup, distinguish a private copy from activation and give a signed-in owner a recovery route from locked Personal.
- Refine [Screen 30 Offline Mode](design.md#screen-30-offline-mode) across [54 review states](coverage.md#screen-30-offline-mode). Separate selection, the offline deadline, local edits, online authorization, conflict resolution and refresh.
- Detail [Screen 31 Travel Mode](design.md#screen-31-travel-mode) across [42 review states](coverage.md#screen-31-travel-mode). Separate travel-safe selections, managed restrictions, cleanup on this phone and a locked return based on current access.
- Detail [Screen 42 Lost device](design.md#screen-42-lost-device) across [12 review states](coverage.md#p32). From another authorized device select the missing phone under Trusted devices, review the consequences and confirm containment.
- Detail [Screen 43 Replacement phone](design.md#screen-43-replacement-phone) across [12 review states](coverage.md#p33). Start with Lost my only device.
- Record [group C design approval](../../../requirements/mobile-design-catalog.md#batch-review) for P32 and P33. Implementation and release require separate decisions.
- Record design approval for [W2-07 Offline deadlines and backgrounding](design.md#w2-07-offline-deadlines-and-backgrounding) for P34, P35, P32. Limit offline use to a prepared Personal copy for at most 24 hours after its last authorized refresh. Lock on backgrounding and recheck before rendering.
- Record design approval for [W2-10 Owner recovery and helper thresholds](design.md#w2-10-owner-recovery-and-helper-thresholds) for P33. Keep standalone kit recovery available. For an enrolled assisted plan, require one designated household helper or two distinct designated organization approvers within 24 hours.
- Record design approval for [W2-15 Supported files and kit recovery](design.md#w2-15-supported-files-and-kit-recovery) for P31. Use a versioned, per-client list of accepted formats. Start with local login CSV and verified kit output. Gate provider archives and typed restores separately.

## Capabilities

### New Capabilities

- `mobile-access-continuity` covers P31–P35 in the [mobile design catalog](../../../requirements/mobile-design-catalog.md).

### Modified Capabilities

None. [Human password vault](../expand-openpass-password-manager/specs/human-password-vault/spec.md) remains the governing reference for existing behavior. Preserve standalone use without a linked wallet. openWallet retains passkey custody.

## Impact

**Speckit handoff** · [010-mobile-access-continuity](../../../specs/010-mobile-access-continuity/spec.md) is the approved feature specification for this change. Its [planned checks](../../../specs/010-mobile-access-continuity/acceptance.md) cover all 64 scenarios. Brett approved this handoff on 2026-12-28 for design and specification only.

**Formally adopted · 2026-12-28** · Brett approved all 64 scenarios for [P31–P35 in the adoption record](../../../requirements/mobile-spec-adoption.md#p31-p35) without exclusions. The [authority review and future checks](design.md#review-before-adoption) separate the approved target from implementation and qualification.

This adopted specification defines target behavior for mobile clients and the handoffs in the [design](design.md). It authorizes no runtime, storage, credential, policy or deployment changes. Release labels describe the original design inventory. They do not establish availability or qualification.
