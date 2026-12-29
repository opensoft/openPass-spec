# Feature Specification — Find, organize and recover items

**openPass · P11–P16 · 6 requirements · 67 scenarios**

**Handoff approved by Brett** · 2026-12-28 · Provisional feature `006-mobile-organization-and-search` · Design and specification only

**Input** · Adopted `define-mobile-organization-and-search` requirements. Collections, codes and history all refer to the same authorized items and revisions.

[Adoption](../../requirements/mobile-spec-adoption.md#p11-p16) · [OpenSpec](../../openspec/changes/define-mobile-organization-and-search/proposal.md) · [Design](../../openspec/changes/define-mobile-organization-and-search/design.md#review-before-adoption) · [Original routes](../../openspec/changes/define-mobile-organization-and-search/coverage.md) · [Dependency order](../../requirements/mobile-speckit-handoff.md#order) · [Planned checks](acceptance.md) · [Quality checklist](checklists/requirements.md)

## User Scenarios & Testing

Story priorities describe the order of review within this feature. The original release suggestions and all adopted scenarios still apply.

### User Story 1 - Find the same item in several views (Priority P1)

An owner wants to organize and search a vault without copying items or widening access.

**Why this priority** · Shortcuts and collections must stay consistent with the underlying item.

**Independent test** · File one login in overlapping collections and a saved rule, then delete the rule and change the login’s permissions.

**Acceptance scenarios** · [FR-001](acceptance.md#fr-001) · [FR-002](acceptance.md#fr-002) · [FR-006](acceptance.md#fr-006)

1. **Given** a saved rule with matching items, **when** the owner removes the rule, **then** the underlying items remain intact. [P12-10](../../openspec/changes/define-mobile-organization-and-search/specs/mobile-organization-and-search/spec.md#scenario-p12-10-delete-only-the-rule)
2. **Given** a visible shortcut, **when** the source role changes before use, **then** the stale action cannot disclose the item. [P16-07](../../openspec/changes/define-mobile-organization-and-search/specs/mobile-organization-and-search/spec.md#scenario-p16-07-run-an-eligible-shortcut)

### User Story 2 - Use the code for the right login (Priority P2)

An owner wants to verify enrollment and choose a current code without mixing accounts.

**Why this priority** · A correct code for a different account still fails the intended sign-in.

**Independent test** · Prepare two same-named accounts, reject the first enrollment code and lock one source while viewing the code list.

**Acceptance scenarios** · [FR-003](acceptance.md#fr-003) · [FR-004](acceptance.md#fr-004)

1. **Given** an unfinished enrollment, **when** the service has not accepted the first code, **then** setup stays incomplete. [P13-02](../../openspec/changes/define-mobile-organization-and-search/specs/mobile-organization-and-search/spec.md#scenario-p13-02-reject-incomplete-setup)
2. **Given** two eligible vaults, **when** one locks, **then** its code rows leave the list. [P14-03](../../openspec/changes/define-mobile-organization-and-search/specs/mobile-organization-and-search/spec.md#scenario-p14-03-lose-visibility)

### User Story 3 - Recover the right version (Priority P3)

An editor wants to restore an earlier value without losing a newer change or confusing trash with permanent deletion.

**Why this priority** · Version recovery must preserve the history needed to resolve mistakes.

**Independent test** · Choose an earlier revision and change the current revision before confirmation. Repeat with an unchanged current revision.

**Acceptance scenarios** · [FR-005](acceptance.md#fr-005)

1. **Given** a newer saved revision, **when** the editor confirms an older comparison, **then** the editor must review the new conflict. [P15-06](../../openspec/changes/define-mobile-organization-and-search/specs/mobile-organization-and-search/spec.md#scenario-p15-06-restore-without-rewriting-history)
2. **Given** an interrupted permanent deletion, **when** the owner returns, **then** the outcome remains unresolved until the original decision is checked. [P15-09](../../openspec/changes/define-mobile-organization-and-search/specs/mobile-organization-and-search/spec.md#scenario-p15-09-verify-permanent-removal)

### Edge Cases

- A vault locking during search retires suggestions and protected previews. Cancelling unlock preserves the previous permitted scope.
- A restore that would reintroduce a forbidden field must stop. A lost permanent-deletion reply shows an unresolved result until checked.

## Requirements

### Functional Requirements

Each requirement includes every condition and exception in its linked OpenSpec scenarios. The examples above illustrate a subset.

**FR-001** · [P11 Collections](../../openspec/changes/define-mobile-organization-and-search/specs/mobile-organization-and-search/spec.md#requirement-p11-collections) · [12 checks](acceptance.md#fr-001)

openPass must let an authorized owner create, personalize and manage manual collections in one unlocked vault. A collection must reference existing items by identity. Changing membership must not duplicate, delete, share or transfer the items to another vault. Standalone use must require no wallet link.

**FR-002** · [P12 Smart collections](../../openspec/changes/define-mobile-organization-and-search/specs/mobile-organization-and-search/spec.md#requirement-p12-smart-collections) · [12 checks](acceptance.md#fr-002)

openPass must let an authorized owner save a named rule over eligible items in one unlocked vault. The rule must reference existing item and collection identities and grant no access. It must work in standalone openPass without a wallet link.

**FR-003** · [P13 Two-factor setup and fill](../../openspec/changes/define-mobile-organization-and-search/specs/mobile-organization-and-search/spec.md#requirement-p13-two-factor-setup-and-fill) · [12 checks](acceptance.md#fr-003)

openPass must enable a time-based code only for the chosen login after the owner confirms that the service accepted a first code. Setup, verification code fill and recovery code storage must be separate decisions. These actions must work in the standalone vault without linking openWallet. Passkeys must remain in openWallet.

**FR-004** · [P14 Two-factor codes](../../openspec/changes/define-mobile-organization-and-search/specs/mobile-organization-and-search/spec.md#requirement-p14-two-factor-codes) · [12 checks](acceptance.md#fr-004)

openPass must offer a single searchable list of current two-factor codes for eligible logins in unlocked vaults. Every view, reveal and copy depends on the current account, vault access and saved login.

**FR-005** · [P15 History, archive and trash](../../openspec/changes/define-mobile-organization-and-search/specs/mobile-organization-and-search/spec.md#requirement-p15-history-archive-and-trash) · [10 checks](acceptance.md#fr-005)

openPass must separate revision restoration, archival, trash and irreversible deletion.

**FR-006** · [P16 Search and shortcuts](../../openspec/changes/define-mobile-organization-and-search/specs/mobile-organization-and-search/spec.md#requirement-p16-search-and-shortcuts) · [9 checks](acceptance.md#fr-006)

openPass must use one navigation model for global search, favorites, recent items and quick actions.

### Decision rules

- In the 30-second code example, pause copying in the final five seconds and explain the countdown. Revealing or copying a recovery code alone cannot mark it used. [P13-11](../../openspec/changes/define-mobile-organization-and-search/specs/mobile-organization-and-search/spec.md#scenario-p13-11-record-one-use) · [P14-07](../../openspec/changes/define-mobile-organization-and-search/specs/mobile-organization-and-search/spec.md#scenario-p14-07-handle-rollover)
- Restore under current field permissions. If unlocking a source is cancelled, return without showing protected results. [P15-06](../../openspec/changes/define-mobile-organization-and-search/specs/mobile-organization-and-search/spec.md#scenario-p15-06-restore-without-rewriting-history) · [P16-08](../../openspec/changes/define-mobile-organization-and-search/specs/mobile-organization-and-search/spec.md#scenario-p16-08-resolve-a-locked-source)
- [A04](../../requirements/mobile-speckit-convergence.md#a04) · Restore only into the original vault and item under current permissions, against the reviewed head.

### Key Entities

- **Collection** · a named set of references or a rule evaluated within a single vault.
- **Code entry** · the current code belongs to a verified login and a specific account.
- **Revision** · the saved version from which restoration, archive, trash and deletion decisions proceed.

## Success Criteria

### Measurable Outcomes

- **SC-001** · The same login keeps one identity across all views. A withdrawn grant leaves zero usable shortcuts to that item.
- **SC-002** · Zero unconfirmed enrollments count as enabled. Only current authorized accounts remain available to copy.
- **SC-003** · A confirmed restore creates exactly one new revision and preserves all earlier attribution.

## Assumptions

**Prior specifications** · [004-mobile-onboarding](../004-mobile-onboarding/spec.md) · [005-mobile-vault-items](../005-mobile-vault-items/spec.md)

Saved item identity and revision checks govern every view. Supported services confirm enrollment independently of local code generation.

P25 and P26 consume factor and recovery status. P20 controls shared permissions even when a collection still contains a reference.

**Scope** · These are target behaviors. Provider availability, platform qualification, implementation and release require separate evidence and authorization.
