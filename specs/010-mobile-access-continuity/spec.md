# Feature Specification — Recover access and limit device exposure

**openPass · P31–P35 · 5 requirements · 64 scenarios**

**Handoff approved by Brett** · 2026-12-28 · Provisional feature `010-mobile-access-continuity` · Design and specification only

**Input** · Adopted `define-mobile-access-continuity` requirements. Recovery needs the existing account, device inventory, safe file choices and separate session outcomes.

[Adoption](../../requirements/mobile-spec-adoption.md#p31-p35) · [OpenSpec](../../openspec/changes/define-mobile-access-continuity/proposal.md) · [Design](../../openspec/changes/define-mobile-access-continuity/design.md#review-before-adoption) · [Original routes](../../openspec/changes/define-mobile-access-continuity/coverage.md) · [Dependency order](../../requirements/mobile-speckit-handoff.md#order) · [Planned checks](acceptance.md) · [Quality checklist](checklists/requirements.md)

## User Scenarios & Testing

Story priorities describe the order of review within this feature. The original release suggestions and all adopted scenarios still apply.

### User Story 1 - Recover the original vault (Priority P1)

An owner changing phones wants to know which kit still works and whether the original records are safe.

**Why this priority** · An uncertain replacement must leave the owner with a route back to the right vault.

**Independent test** · Interrupt activation and examine the active kit identifier after sign-in. Attempt recovery with helper approval but no current kit.

**Acceptance scenarios** · [FR-001](acceptance.md#fr-001) · [FR-003](acceptance.md#fr-003)

1. **Given** an unanswered activation, **when** the owner returns with authority, **then** the active identifier is checked before either copy is discarded. [P31-03](../../openspec/changes/define-mobile-access-continuity/specs/mobile-access-continuity/spec.md#scenario-p31-03-resolve-uncertainty)
2. **Given** enough helper decisions but no current kit, **when** the owner seeks recovery, **then** the missing proof is explained without claiming a restore. [P33-10](../../openspec/changes/define-mobile-access-continuity/specs/mobile-access-continuity/spec.md#scenario-p33-10-distinguish-a-lost-factor-from-a-lost-kit)

### User Story 2 - Contain the missing phone (Priority P2)

An owner wants to stop online access and understand what may still be readable offline.

**Why this priority** · A remote action must not be mistaken for confirmed erasure.

**Independent test** · Remove a disconnected phone with a prepared snapshot. Compare confirmed session results, registration and offline exposure.

**Acceptance scenarios** · [FR-002](acceptance.md#fr-002)

1. **Given** an unreachable provider, **when** the owner checks the receipt, **then** the unresolved action and targeted retry remain visible. [P32-02](../../openspec/changes/define-mobile-access-continuity/specs/mobile-access-continuity/spec.md#scenario-p32-02-report-partial-containment)
2. **Given** an offline copy, **when** online access ends, **then** the owner sees the last known cutoff or an unknown status. [P32-10](../../openspec/changes/define-mobile-access-continuity/specs/mobile-access-continuity/spec.md#scenario-p32-10-show-a-disconnected-phone-separately)

### User Story 3 - Carry only what is allowed (Priority P3)

A traveler wants approved Personal records available offline without exposing excluded material.

**Why this priority** · Offline use depends on prior enrollment and current limits for the selected phone.

**Independent test** · Advance a prepared phone through expiry. Reconnect a second prepared phone with an excluded unsent edit.

**Acceptance scenarios** · [FR-004](acceptance.md#fr-004) · [FR-005](acceptance.md#fr-005)

1. **Given** an unreliable clock on return, **when** the phone resumes, **then** the copy locks before showing a single result. [P34-15](../../openspec/changes/define-mobile-access-continuity/specs/mobile-access-continuity/spec.md#scenario-p34-15-resume-with-unreliable-time)
2. **Given** a newly excluded copy, **when** the phone reconnects, **then** sync and disclosure stop before cleanup is reported. [P35-15](../../openspec/changes/define-mobile-access-continuity/specs/mobile-access-continuity/spec.md#scenario-p35-15-receive-a-travel-exclusion-on-reconnect)

### Edge Cases

- A text copy and a QR for one kit cannot satisfy two independent proofs. Retain both old and replacement copies privately until activation is resolved.
- A found device cannot reuse a removed registration. Verify the current account before starting new enrollment.
- Ordinary offline expiry protects pending work from access. A received travel exclusion instead requires removing the excluded data and drafts.

## Requirements

### Functional Requirements

Each requirement includes every condition and exception in its linked OpenSpec scenarios. The examples above illustrate a subset.

**FR-001** · [P31 Emergency Kit](../../openspec/changes/define-mobile-access-continuity/specs/mobile-access-continuity/spec.md#requirement-p31-emergency-kit) · [14 checks](acceptance.md#fr-001)

openPass must keep the current kit usable until the owner confirms a replacement and the service atomically activates it. When the result is uncertain, openPass must reconcile the active kit ID before identifying which copy to keep.

**FR-002** · [P32 Lost device](../../openspec/changes/define-mobile-access-continuity/specs/mobile-access-continuity/spec.md#requirement-p32-lost-device) · [10 checks](acceptance.md#fr-002)

openPass must show the separate outcomes of ending sessions, removing trust and revoking vault permissions on a lost phone.

**FR-003** · [P33 Replacement phone](../../openspec/changes/define-mobile-access-continuity/specs/mobile-access-continuity/spec.md#requirement-p33-replacement-phone) · [10 checks](acceptance.md#fr-003)

openPass must separate recovery of the account and Personal from enrollment of a replacement phone.

**FR-004** · [P34 Offline Mode](../../openspec/changes/define-mobile-access-continuity/specs/mobile-access-continuity/spec.md#requirement-p34-offline-mode) · [15 checks](acceptance.md#fr-004)

openPass must limit opt-in offline access to an eligible Personal snapshot for at most 24 hours from its last authorized refresh.

**FR-005** · [P35 Travel Mode](../../openspec/changes/define-mobile-access-continuity/specs/mobile-access-continuity/spec.md#requirement-p35-travel-mode) · [15 checks](acceptance.md#fr-005)

openPass must limit access on the traveling phone to currently authorized vaults the owner marks safe for travel. It must preserve the encrypted online vaults and honor applicable managed restrictions.

### Decision rules

- Reconcile the active kit identifier before discarding a copy. A backup passphrase cannot stand in for a current kit. [P31-03](../../openspec/changes/define-mobile-access-continuity/specs/mobile-access-continuity/spec.md#scenario-p31-03-resolve-uncertainty) · [P31-14](../../openspec/changes/define-mobile-access-continuity/specs/mobile-access-continuity/spec.md#scenario-p31-14-identify-the-correct-recovery-material)
- Start offline selection empty and opt into attachments individually. Check effective travel restrictions before sending or showing any queued change. [P34-06](../../openspec/changes/define-mobile-access-continuity/specs/mobile-access-continuity/spec.md#scenario-p34-06-choose-a-private-copy-deliberately) · [P35-15](../../openspec/changes/define-mobile-access-continuity/specs/mobile-access-continuity/spec.md#scenario-p35-15-receive-a-travel-exclusion-on-reconnect)
- [A06](../../requirements/mobile-speckit-convergence.md#a06) · A received exclusion removes affected local content and drafts before disclosure or upload. A fresh online exit check cannot renew offline access. Require new offline enrollment.

### Key Entities

- **Recovery kit** · one active recovery secret and a non-secret identifier, whether represented in text or QR.
- **Phone registration** · a known device with separate sessions, optional vault permissions and any remaining offline exposure.
- **Prepared copy** · selected Personal records with a refresh deadline and travel restrictions for this phone.

## Success Criteria

### Measurable Outcomes

- **SC-001** · Exactly one kit is authoritative after reconciliation. No replacement phone is enrolled merely by recovering Personal.
- **SC-002** · Every confirmed action is distinguishable from outstanding exposure. No unconfirmed wipe is reported.
- **SC-003** · Offline access lasts at most 24 hours from the last authorized refresh or less under policy. A travel exclusion permits zero queued writes from the excluded copy.

## Assumptions

**Prior specifications** · [004-mobile-onboarding](../004-mobile-onboarding/spec.md) · [005-mobile-vault-items](../005-mobile-vault-items/spec.md) · [008-mobile-data-portability](../008-mobile-data-portability/spec.md) · [009-mobile-account-controls](../009-mobile-account-controls/spec.md)

Recovery uses current account proof and vault authority. P39 can add a required helper threshold. No missing proof can be supplied by support or by a device’s prior trusted status.

Enforce travel restrictions before rendering or sending queued work. P36 backup passphrases cannot substitute for kit proof. Qualify the client clock, storage and file output separately.

**Scope** · These are target behaviors. Provider availability, platform qualification, implementation and release require separate evidence and authorization.

**Adopted decisions** · [W2-07](../../openspec/changes/define-mobile-access-continuity/design.md#w2-07-offline-deadlines-and-backgrounding) · [W2-10](../../openspec/changes/define-mobile-access-continuity/design.md#w2-10-owner-recovery-and-helper-thresholds) · [W2-15](../../openspec/changes/define-mobile-access-continuity/design.md#w2-15-supported-files-and-kit-recovery)
