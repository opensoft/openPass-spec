# Feature Specification — Save and use private items

**openPass · P04–P10 · 7 requirements · 83 scenarios**

**Handoff approved by Brett** · 2026-12-28 · Provisional feature `005-mobile-vault-items` · Design and specification only

**Input** · Adopted `define-mobile-vault-items` requirements. An unlocked vault supplies item identity, field permissions and the return path from a saved login.

[Adoption](../../requirements/mobile-spec-adoption.md#p04-p10) · [OpenSpec](../../openspec/changes/define-mobile-vault-items/proposal.md) · [Design](../../openspec/changes/define-mobile-vault-items/design.md#review-before-adoption) · [Original routes](../../openspec/changes/define-mobile-vault-items/coverage.md) · [Dependency order](../../requirements/mobile-speckit-handoff.md#order) · [Planned checks](acceptance.md) · [Quality checklist](checklists/requirements.md)

## User Scenarios & Testing

Story priorities describe the order of review within this feature. The original release suggestions and all adopted scenarios still apply.

### User Story 1 - Save a login and fill it once (Priority P1)

An owner wants to create or edit a password and choose exactly where to use it.

**Why this priority** · The saved login is the source for sharing and later security fixes.

**Independent test** · Generate a candidate, discard it, save a different login and change the requesting destination after selection.

**Acceptance scenarios** · [FR-001](acceptance.md#fr-001) · [FR-002](acceptance.md#fr-002) · [FR-003](acceptance.md#fr-003)

1. **Given** a reviewed draft in an unlocked vault, **when** the owner confirms saving, **then** one login is saved to that vault. [P05-02](../../openspec/changes/define-mobile-vault-items/specs/mobile-vault-items/spec.md#scenario-p05-02-save-one-login)
2. **Given** a pending fill, **when** the verified destination changes, **then** the old selection releases nothing. [P06-03](../../openspec/changes/define-mobile-vault-items/specs/mobile-vault-items/spec.md#scenario-p06-03-invalidate-the-request)

### User Story 2 - Keep a note’s private fields private (Priority P2)

A note author wants to read ordinary text without exposing a protected value or exporting an attachment.

**Why this priority** · Opening a note is more common than disclosing its sensitive parts.

**Independent test** · Open a note containing a protected field and a file. Interrupt replacement and inspect the last confirmed revision.

**Acceptance scenarios** · [FR-004](acceptance.md#fr-004)

1. **Given** a saved note, **when** the author opens it, **then** protected fields remain hidden until separately requested. [P07-01](../../openspec/changes/define-mobile-vault-items/specs/mobile-vault-items/spec.md#scenario-p07-01-create-and-read-a-note)
2. **Given** a pending attachment selection, **when** the vault locks during preview, **then** the preview closes and a late selection cannot publish a file. [P07-03](../../openspec/changes/define-mobile-vault-items/specs/mobile-vault-items/spec.md#scenario-p07-03-interrupt-a-file-change)

### User Story 3 - Review a checkout before filling (Priority P3)

A shopper wants separate billing and shipping choices and a precise list of fields sent to the merchant.

**Why this priority** · Checkout combines several records and needs its own approval.

**Independent test** · Use a linked billing address and an alternative shipping address. Include a merchant request for the card security code.

**Acceptance scenarios** · [FR-005](acceptance.md#fr-005) · [FR-006](acceptance.md#fr-006) · [FR-007](acceptance.md#fr-007)

1. **Given** an imported security code, **when** the initial card profile reviews the record, **then** the value is excluded from drafts and saved output. [P08-12](../../openspec/changes/define-mobile-vault-items/specs/mobile-vault-items/spec.md#scenario-p08-12-apply-the-restricted-card-profile)
2. **Given** a merchant requesting a security code, **when** the shopper selects the card, **then** code entry stays with the shopper and filling places no order. [P10-13](../../openspec/changes/define-mobile-vault-items/specs/mobile-vault-items/spec.md#scenario-p10-13-keep-checkout-independent)

### Edge Cases

- If another edit wins, compare against the new revision before saving again. A lost reply requires a lookup of the original write.
- On a field-policy change, clear disallowed input and block copying or exporting a restricted legacy field. Never silently erase the underlying record.

## Requirements

### Functional Requirements

Each requirement includes every condition and exception in its linked OpenSpec scenarios. The examples above illustrate a subset.

**FR-001** · [P04 Saved login](../../openspec/changes/define-mobile-vault-items/specs/mobile-vault-items/spec.md#requirement-p04-saved-login) · [10 checks](acceptance.md#fr-001)

openPass must open a selected login in **Full details** with the password hidden. Reveal, copy and edit must be separate actions, each subject to current field permissions and the selected item's identity, vault and revision. A standalone owner must be able to use them without openWallet.

**FR-002** · [P05 New login and generator](../../openspec/changes/define-mobile-vault-items/specs/mobile-vault-items/spec.md#requirement-p05-new-login-and-generator) · [11 checks](acceptance.md#fr-002)

openPass must let an authorized owner create a standalone login in a selected, unlocked vault with a manually entered or generated password. The same generator must serve the Screen 11 editor. A candidate, an unsaved draft and a confirmed item must have distinct states. Passkey custody remains in openWallet.

**FR-003** · [P06 Login autofill](../../openspec/changes/define-mobile-vault-items/specs/mobile-vault-items/spec.md#requirement-p06-login-autofill) · [12 checks](acceptance.md#fr-003)

openPass must bind each mobile fill, save or update to the authorized vault, chosen login or new account, approved website or Android app and current request. A completed fill must grant no permission to sign in or write to the vault. Standalone password use must remain available without a wallet. Passkey custody must remain in openWallet.

**FR-004** · [P07 Secure notes](../../openspec/changes/define-mobile-vault-items/specs/mobile-vault-items/spec.md#requirement-p07-secure-notes) · [12 checks](acceptance.md#fr-004)

openPass must let an authorized owner create, read and revise a secure note in an unlocked vault, keep private values separate from ordinary note text and control disclosure of each field and attachment independently. The flow must work without linking openWallet.

**FR-005** · [P08 Payment cards](../../openspec/changes/define-mobile-vault-items/specs/mobile-vault-items/spec.md#requirement-p08-payment-cards) · [13 checks](acceptance.md#fr-005)

openPass must let an authorized owner add, inspect and edit a payment card in an unlocked vault, link its billing address and use individual fields without starting a payment or granting checkout consent. The flow must work without linking openWallet.

**FR-006** · [P09 Identity and addresses](../../openspec/changes/define-mobile-vault-items/specs/mobile-vault-items/spec.md#requirement-p09-identity-and-addresses) · [12 checks](acceptance.md#fr-006)

openPass must let an authorized owner save an identity with optional, independent Physical, Billing and Shipping address links inside one unlocked vault. A saved identity must be a user-entered profile usable in standalone openPass. Verified credentials and passkeys must remain in openWallet.

**FR-007** · [P10 Checkout autofill](../../openspec/changes/define-mobile-vault-items/specs/mobile-vault-items/spec.md#requirement-p10-checkout-autofill) · [13 checks](acceptance.md#fr-007)

openPass must let an authorized person review and confirm one checkout fill from one unlocked vault. The review must identify the actual destination, selected identity, shipping and billing addresses, masked payment source and included fields. Standalone openPass must support this flow without a linked wallet. Verified credentials and passkeys must remain in openWallet.

### Decision rules

- End a reveal within 20 seconds. The 30-second clipboard example applies only when the platform can clear the unchanged copy. Respect a shorter policy and leave a newer clipboard value alone. [P04-04](../../openspec/changes/define-mobile-vault-items/specs/mobile-vault-items/spec.md#scenario-p04-04-limit-a-reveal) · [P04-05](../../openspec/changes/define-mobile-vault-items/specs/mobile-vault-items/spec.md#scenario-p04-05-respect-clipboard-ownership)
- Preview every affected use before changing a shared address. Stop checkout if the destination changes during review. [P09-02](../../openspec/changes/define-mobile-vault-items/specs/mobile-vault-items/spec.md#scenario-p09-02-change-a-shared-address) · [P10-02](../../openspec/changes/define-mobile-vault-items/specs/mobile-vault-items/spec.md#scenario-p10-02-stop-on-destination-changes)
- [A03](../../requirements/mobile-speckit-convergence.md#a03) · Reject both fill and capture if Android package, signer, form or account proof changes. A one-use imported transfer grants no vault write.
- [A04](../../requirements/mobile-speckit-convergence.md#a04) · A saved revision belongs to one vault and item together. Current field restrictions still apply when restoring a historical version.

### Key Entities

- **Saved item** · a login, note, identity or card belongs to a particular vault and revision.
- **Draft** · a proposed value or generated candidate awaiting an explicit save.
- **Fill request** · the verified caller, destination, selected account and permitted fields for one interaction.

## Success Criteria

### Measurable Outcomes

- **SC-001** · One confirmed save creates one login. A changed destination receives zero fields from the previous approval.
- **SC-002** · Opening a note automatically reveals zero protected values and exports zero files.
- **SC-003** · The merchant receives only the approved compatible fields. Zero security codes are stored or filled by the initial profile.

## Assumptions

**Prior specifications** · [004-mobile-onboarding](../004-mobile-onboarding/spec.md)

The vault supplies field permissions. A browser origin and an Android caller need their own verification. A desktop observation cannot qualify mobile fill.

P13 handles one-time codes separately. Optional passkey checks belong to X01. Missing wallet support leaves ordinary login actions available.

**Scope** · These are target behaviors. Provider availability, platform qualification, implementation and release require separate evidence and authorization.

**Adopted decisions** · [W2-13](../../openspec/changes/define-mobile-vault-items/design.md#w2-13-card-storage-and-checkout)
