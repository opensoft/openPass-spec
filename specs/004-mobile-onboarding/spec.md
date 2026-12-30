# Feature Specification — Sign in and open Personal

**openPass · P01–P03 · 11 requirements · 79 scenarios**

**Handoff approved by Brett** · 2026-12-28 · Provisional feature `004-mobile-onboarding` · Design and specification only

**Input** · Adopted `define-mobile-onboarding` requirements. Start with an account and the correct locked vault. Phone setup, recovery preparation and import are separate choices.

[Adoption](../../requirements/mobile-spec-adoption.md#p01-p03) · [OpenSpec](../../openspec/changes/define-mobile-onboarding/proposal.md) · [Design](../../openspec/changes/define-mobile-onboarding/design.md#review-before-adoption) · [Original routes](../../openspec/changes/define-mobile-onboarding/coverage.md) · [Dependency order](../../requirements/mobile-speckit-handoff.md#order) · [Planned checks](acceptance.md) · [Quality checklist](checklists/requirements.md)

## User Scenarios & Testing

Story priorities describe the order of review within this feature. The original release suggestions and all adopted scenarios still apply.

### User Story 1 - Reach Personal without optional services (Priority P1)

A first-time owner wants a private vault even without a linked wallet, supported phone or import file.

**Why this priority** · Everything else needs a known owner and exactly one Personal vault.

**Independent test** · Start signed out, confirm a fictional address and interrupt the creation reply. Compare the original vault identity after returning.

**Acceptance scenarios** · [FR-001](acceptance.md#fr-001) · [FR-002](acceptance.md#fr-002) · [FR-003](acceptance.md#fr-003) · [FR-004](acceptance.md#fr-004) · [FR-005](acceptance.md#fr-005) · [FR-006](acceptance.md#fr-006) · [FR-007](acceptance.md#fr-007) · [FR-008](acceptance.md#fr-008) · [FR-009](acceptance.md#fr-009)

1. **Given** a lost creation reply, **when** the owner tries again, **then** the existing vault is resolved before another write. [M05-04](../../openspec/changes/define-mobile-onboarding/specs/mobile-onboarding/spec.md#scenario-m05-04-lose-a-creation-response)
2. **Given** a new Personal vault, **when** the owner chooses to start empty, **then** the vault shows zero items without opening a picker. [M08-09](../../openspec/changes/define-mobile-onboarding/specs/mobile-onboarding/spec.md#scenario-m08-09-start-empty)

### User Story 2 - Choose a vault independently of phone trust (Priority P2)

A returning owner wants to see which vaults are locked and decide how to open Personal.

**Why this priority** · A verified phone must never look like an opened vault.

**Independent test** · Use a registered phone with no Personal grant. Compare the shield, row lock and available recovery choices.

**Acceptance scenarios** · [FR-010](acceptance.md#fr-010)

1. **Given** a verified phone, **when** the final 36 seconds begin, **then** the directory warns in text and keeps the original deadline. [M09-03](../../openspec/changes/define-mobile-onboarding/specs/mobile-vault-directory/spec.md#scenario-m09-03-read-the-remaining-time)
2. **Given** a locked Personal vault without an eligible device shortcut, **when** the owner selects the lock, **then** the passphrase route remains available. [M09-05](../../openspec/changes/define-mobile-onboarding/specs/mobile-vault-directory/spec.md#scenario-m09-05-unlock-or-cancel)

### User Story 3 - Resume browsing without leaking the last view (Priority P3)

An owner wants to return from an item or search and see only the current vault’s authorized contents.

**Why this priority** · Quick access is the return point for downstream item actions.

**Independent test** · Filter a fictional vault, open an item, then lock during a pending search. Compare visible rows before and after.

**Acceptance scenarios** · [FR-011](acceptance.md#fr-011)

1. **Given** a type filter and search term, **when** the owner adds a collection, **then** every result satisfies all three restrictions. [M10-06](../../openspec/changes/define-mobile-onboarding/specs/mobile-vault-contents/spec.md#scenario-m10-06-combine-filters-and-return)
2. **Given** a pending search, **when** Personal locks, **then** the query, results and actions disappear and late matches stay hidden. [M10-11](../../openspec/changes/define-mobile-onboarding/specs/mobile-vault-contents/spec.md#scenario-m10-11-lock-and-retire-the-view)

### Edge Cases

- A new address invalidates the previous confirmation attempt. A matching company domain can suggest a permitted join request only after verification.
- A check returning after the three-minute deadline cannot restore readiness. Five minutes of vault inactivity or a shorter policy limit controls locking separately.
- An unsupported import remains unavailable. An unreadable kit copy cannot replace the active one.

## Requirements

### Functional Requirements

Each requirement includes every condition and exception in its linked OpenSpec scenarios. The examples above illustrate a subset.

**FR-001** · [P01 · 01 Welcome](../../openspec/changes/define-mobile-onboarding/specs/mobile-onboarding/spec.md#requirement-01-welcome) · [3 checks](acceptance.md#fr-001)

The mobile client must offer a simple first launch with Create account, Sign in and Recover access. Standalone onboarding must work when openWallet is absent or unavailable.

**FR-002** · [P01 · 02 Create account](../../openspec/changes/define-mobile-onboarding/specs/mobile-onboarding/spec.md#requirement-02-create-account) · [4 checks](acceptance.md#fr-002)

The client must collect an email first, discover an applicable organization automatically and request address confirmation before revealing organization-specific information.

**FR-003** · [P01 · 03 Confirm your email](../../openspec/changes/define-mobile-onboarding/specs/mobile-onboarding/spec.md#requirement-03-confirm-your-email) · [5 checks](acceptance.md#fr-003)

The service must accept a link or a six-digit code for the same outstanding address-confirmation attempt. Both proofs must be single-use, time-limited and bound to that purpose. The service must limit retries and resends.

**FR-004** · [P01 · 04 Set up your sign-in method](../../openspec/changes/define-mobile-onboarding/specs/mobile-onboarding/spec.md#requirement-04-set-up-your-sign-in-method) · [7 checks](acceptance.md#fr-004)

For a confirmed standalone account the client must default to passwordless email and offer an account password or an optional openWallet passkey where available. It must enforce required organizational sign-in and distinguish account sign-in from vault unlock.

**FR-005** · [P01 · 05 Create your Personal vault](../../openspec/changes/define-mobile-onboarding/specs/mobile-onboarding/spec.md#requirement-05-create-your-personal-vault) · [4 checks](acceptance.md#fr-005)

An authenticated owner must be able to create exactly one Personal vault with a separate passphrase. openPass must keep plaintext passphrases, suggestions and unwrapped keys local.

**FR-006** · [P01 · 06 Set up this phone](../../openspec/changes/define-mobile-onboarding/specs/mobile-onboarding/spec.md#requirement-06-set-up-this-phone) · [10 checks](acceptance.md#fr-006)

Phone setup must be optional. The client must distinguish local qualification, account registration, current verification and a separate Personal unlock permission. Each must have an accessible status and a clear next action.

**FR-007** · [P01 · 07 Set up your Emergency Kit](../../openspec/changes/define-mobile-onboarding/specs/mobile-onboarding/spec.md#requirement-07-set-up-your-emergency-kit) · [9 checks](acceptance.md#fr-007)

The owner must be able to defer setup or prepare, save or print, confirm and activate one kit for Personal. Text and QR must encode the same recovery secret. The non-secret kit ID must distinguish copies without authorizing recovery.

**FR-008** · [P01 · 08 Import your passwords](../../openspec/changes/define-mobile-onboarding/specs/mobile-onboarding/spec.md#requirement-08-import-your-passwords) · [10 checks](acceptance.md#fr-008)

The owner must be able to start empty or review authorized password imports for unlocked Personal without connecting an external account. openPass must exclude passkey secrets and keep normal imports usable without openWallet.

**FR-009** · [P01 · Cross-screen continuity and accessibility](../../openspec/changes/define-mobile-onboarding/specs/mobile-onboarding/spec.md#requirement-cross-screen-continuity-and-accessibility) · [3 checks](acceptance.md#fr-009)

The client must preserve confirmed progress without saving secret inputs in navigation state. It must keep the flow usable with touch, the keyboard and a screen reader.

**FR-010** · [P02 · 09 My vaults](../../openspec/changes/define-mobile-onboarding/specs/mobile-vault-directory/spec.md#requirement-09-my-vaults) · [12 checks](acceptance.md#fr-010)

The mobile client must display the signed-in owner's authorized directory, an account device shield, a distinct lock control for each available vault, **Add vault** and the account menu. An owner must be able to open Personal with a passphrase without enabling device unlock or linking openWallet.

**FR-011** · [P03 · 10 Personal vault contents](../../openspec/changes/define-mobile-onboarding/specs/mobile-vault-contents/spec.md#requirement-10-personal-vault-contents) · [12 checks](acceptance.md#fr-011)

The mobile client must open Personal in Quick access after an authorized unlock or explicit entry into the open vault. Quick access, filtered results and the full list must be views of the same authorized items. The owner must be able to browse Personal without openWallet.

### Decision rules

- Before mailbox confirmation, keep discovery neutral. A company match cannot grant membership. Confirm the work identity and membership for the same request. [M02-04](../../openspec/changes/define-mobile-onboarding/specs/mobile-onboarding/spec.md#scenario-m02-04-delay-organization-disclosure) · [M04-07](../../openspec/changes/define-mobile-onboarding/specs/mobile-onboarding/spec.md#scenario-m04-07-require-a-bound-work-identity)
- For kit setup, reject initial phone proof at 90 seconds or later. Stop activation at the earlier service deadline or ten minutes from issue. Missing private output leaves the current kit intact. [M07-05](../../openspec/changes/define-mobile-onboarding/specs/mobile-onboarding/spec.md#scenario-m07-05-check-deadlines-before-submitting-proof) · [M07-09](../../openspec/changes/define-mobile-onboarding/specs/mobile-onboarding/spec.md#scenario-m07-09-handle-missing-private-output)
- Resume from confirmed progress only. Preserve reading order and restore focus to the initiating control when a sheet closes. [MX-01](../../openspec/changes/define-mobile-onboarding/specs/mobile-onboarding/spec.md#scenario-mx-01-resume-after-interruption) · [MX-02](../../openspec/changes/define-mobile-onboarding/specs/mobile-onboarding/spec.md#scenario-mx-02-use-accessible-controls)
- [A01](../../requirements/mobile-speckit-convergence.md#a01) · Offer the optional account ceremony before a vault exists. Bind it to the same provider, attempt and subject. An unlocked saved login is never a prerequisite for account sign-in.
- [A02](../../requirements/mobile-speckit-convergence.md#a02) · Setup and Settings share one import operation for the same reviewed destination and rows. Keep Start empty available when the reader is unavailable.

- [R01](../../requirements/mobile-speckit-readiness.md#r01) · After a provider error in the browser, direct the owner to close the tab and retry Sign in from openPass. A successful retry leaves Personal locked and gives the external browser no new vault session. Preserve the three-minute device deadline, the warning at 36 seconds remaining and silent 15-second checks that add no time.

### Key Entities

- **Account attempt** · the current address, confirmation purpose and chosen sign-in policy.
- **Personal vault** · the single vault identity belonging to the signed-in owner, with its own lock state.
- **Phone and recovery options** · registration, current verification, a vault-specific unlock grant and the active kit each have separate status.

## Success Criteria

### Measurable Outcomes

- **SC-001** · Repeating setup after a lost reply leaves one Personal vault and preserves its existing keys and records.
- **SC-002** · A silent check every 15 seconds adds zero time to the three-minute verification period and opens zero vaults.
- **SC-003** · After any lock, zero protected rows, search terms or pending selections remain visible before a new unlock.

## Assumptions

This feature can be specified independently of other mobile changes.

The human vault and configured identity provider remain authoritative. Work access requires a current membership and a matching provider return.

Use P28 for later phone management, P31 for kit replacement and P36 for the per-client file list. Until those paths are available, preserve authorized standalone entry and the option to skip.

**Scope** · These are target behaviors. Provider availability, platform qualification, implementation and release require separate evidence and authorization.

**Adopted decisions** · [W2-01](../../openspec/changes/define-mobile-onboarding/design.md#w2-01-one-verification-clock) · [W2-12](../../openspec/changes/define-mobile-onboarding/design.md#w2-12-work-sign-in-and-account-discovery) · [W2-15](../../openspec/changes/define-mobile-onboarding/design.md#w2-15-supported-files-and-kit-recovery)
