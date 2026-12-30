# Feature Specification — Manage an account and its sessions

**openPass · P27–P30 · 4 requirements · 62 scenarios**

**Handoff approved by Brett** · 2026-12-28 · Provisional feature `009-mobile-account-controls` · Design and specification only

**Input** · Adopted `define-mobile-account-controls` requirements. Account settings use the phone clock, sharing obligations and the optional encrypted export decision.

[Adoption](../../requirements/mobile-spec-adoption.md#p27-p30) · [OpenSpec](../../openspec/changes/define-mobile-account-controls/proposal.md) · [Design](../../openspec/changes/define-mobile-account-controls/design.md#review-before-adoption) · [Original routes](../../openspec/changes/define-mobile-account-controls/coverage.md) · [Dependency order](../../requirements/mobile-speckit-handoff.md#order) · [Planned checks](acceptance.md) · [Quality checklist](checklists/requirements.md)

## User Scenarios & Testing

Story priorities describe the order of review within this feature. The original release suggestions and all adopted scenarios still apply.

### User Story 1 - Keep a viable way to sign in (Priority P1)

An owner wants to update account security without losing the last allowed method or unlocking a vault by mistake.

**Why this priority** · Every later account decision needs a current, permitted sign-in route.

**Independent test** · Change provider requirements during editing. Lock Personal shortly before verification expires and inspect the device deadline.

**Acceptance scenarios** · [FR-001](acceptance.md#fr-001) · [FR-002](acceptance.md#fr-002)

1. **Given** a method change in progress, **when** a work provider becomes mandatory, **then** the disallowed fallback cannot replace the last verified route. [P27-25](../../openspec/changes/define-mobile-account-controls/specs/mobile-account-controls/spec.md#scenario-p27-25-keep-the-last-approved-sign-in-route)
2. **Given** 35 seconds of verification left, **when** the owner locks Personal, **then** the view clears and verification still ends at its original deadline. [P28-15](../../openspec/changes/define-mobile-account-controls/specs/mobile-account-controls/spec.md#scenario-p28-15-lock-without-resetting-verification)

### User Story 2 - Investigate a private alert and end selected sessions (Priority P2)

An owner wants to recognize an unfamiliar sign-in and act on only the sessions reviewed.

**Why this priority** · A notification may be stale or may concern another account.

**Independent test** · Resolve three selected sessions while a fourth appears. Open an old alert after switching accounts.

**Acceptance scenarios** · [FR-003](acceptance.md#fr-003) · [FR-004](acceptance.md#fr-004)

1. **Given** two confirmed sign-outs and one missing reply, **when** a fourth session appears, **then** only the third original session needs a status check. [P29-10](../../openspec/changes/define-mobile-account-controls/specs/mobile-account-controls/spec.md#scenario-p29-10-resolve-a-disconnected-sign-out)
2. **Given** a private alert from another account, **when** the owner opens it, **then** the other account’s details stay hidden. [P30-11](../../openspec/changes/define-mobile-account-controls/specs/mobile-account-controls/spec.md#scenario-p30-11-follow-a-stale-private-alert)

### User Story 3 - Decide whether to close the account (Priority P3)

A departing owner needs to see which obligations, retained records and copies survive closure.

**Why this priority** · Irreversible closure depends on current evidence from the earlier reviews.

**Independent test** · Compare an unknown retention condition with an unavailable optional export. Revisit the checklist without confirming closure.

**Acceptance scenarios** · [FR-001](acceptance.md#fr-001)

1. **Given** one retention rule with no disposal condition, **when** the owner reviews deletion, **then** the final action stays disabled. [P27-20](../../openspec/changes/define-mobile-account-controls/specs/mobile-account-controls/spec.md#scenario-p27-20-require-an-applicable-retention-schedule)
2. **Given** an unavailable encrypted export, **when** the owner returns to review, **then** deletion can be considered without a file and still requires all mandatory checks. [P27-24](../../openspec/changes/define-mobile-account-controls/specs/mobile-account-controls/spec.md#scenario-p27-24-decline-an-unavailable-export)

### Edge Cases

- If the ownership directory returns only some memberships, leave voluntary closure blocked. Mandatory company removal still proceeds independently.
- Changing the retention version invalidates acknowledgement and proof. Keep completed ownership transfers in effect.
- Optional push starts off. Denied permission or quiet hours cannot suppress required security email.

## Requirements

### Functional Requirements

Each requirement includes every condition and exception in its linked OpenSpec scenarios. The examples above illustrate a subset.

**FR-001** · [P27 Account and settings](../../openspec/changes/define-mobile-account-controls/specs/mobile-account-controls/spec.md#requirement-p27-account-and-settings) · [25 checks](acceptance.md#fr-001)

openPass must keep profile, authentication, device settings and account deletion independent of vault contents.

**FR-002** · [P28 Trusted devices](../../openspec/changes/define-mobile-account-controls/specs/mobile-account-controls/spec.md#requirement-p28-trusted-devices) · [15 checks](acceptance.md#fr-002)

openPass must separate account registration, online verification and the unlock permission for each vault.

**FR-003** · [P29 Account activity](../../openspec/changes/define-mobile-account-controls/specs/mobile-account-controls/spec.md#requirement-p29-account-activity) · [10 checks](acceptance.md#fr-003)

openPass must let the owner inspect activity and end sessions without silently removing device registrations.

**FR-004** · [P30 Notification Center](../../openspec/changes/define-mobile-account-controls/specs/mobile-account-controls/spec.md#requirement-p30-notification-center) · [12 checks](acceptance.md#fr-004)

openPass must route alerts to current, authenticated actions while protecting private information in transit and on lock screens.

### Decision rules

- Identify each retained category, responsible service, purpose and disposal condition. A changed disclosure requires fresh review and proof. [P27-14](../../openspec/changes/define-mobile-account-controls/specs/mobile-account-controls/spec.md#scenario-p27-14-inventory-consequences-before-deletion) · [P27-21](../../openspec/changes/define-mobile-account-controls/specs/mobile-account-controls/spec.md#scenario-p27-21-reopen-a-changed-disclosure)
- Distinguish registration, verification and permission for the selected vault. Ending a session leaves registration intact. [P28-08](../../openspec/changes/define-mobile-account-controls/specs/mobile-account-controls/spec.md#scenario-p28-08-show-current-verification-without-opening-a-vault) · [P29-09](../../openspec/changes/define-mobile-account-controls/specs/mobile-account-controls/spec.md#scenario-p29-09-reconcile-a-partial-sign-out)
- Start with generic public previews. Authenticate before opening a private event and check that it still belongs to this account. [P30-02](../../openspec/changes/define-mobile-account-controls/specs/mobile-account-controls/spec.md#scenario-p30-02-manage-delivery) · [P30-11](../../openspec/changes/define-mobile-account-controls/specs/mobile-account-controls/spec.md#scenario-p30-11-follow-a-stale-private-alert)
- [A07](../../requirements/mobile-speckit-convergence.md#a07) · Limit optional generic updates to one per account, incident, affected site and material revision. Mandatory notices remain independent.

### Key Entities

- **Account policy** · the verified identity, enabled sign-in methods and current provider constraints.
- **Device and session** · a phone registration, per-vault permission and active sessions can end separately.
- **Deletion review** · the scoped ownership obligations, retention version and fresh confirmation for one account.

## Success Criteria

### Measurable Outcomes

- **SC-001** · A lock or a background check adds zero seconds to device readiness. No unverified method displaces the last approved method.
- **SC-002** · Three selected sessions have three separate results. No fourth session or device registration ends through that decision.
- **SC-003** · Zero accounts close with unresolved ownership or retention obligations. Export alone never closes an account.

## Assumptions

**Prior specifications** · [004-mobile-onboarding](../004-mobile-onboarding/spec.md) · [007-mobile-sharing](../007-mobile-sharing/spec.md) · [008-mobile-data-portability](../008-mobile-data-portability/spec.md)

Current provider and retention rules come from the owning services. Screen 34 uses the same phone clock as onboarding and Trusted devices.

P38 must confirm applicable ownership obligations. P36 export is optional. P32 handles a lost registration. P21 resolves breach alerts and X01 handles wallet association. Returning from those views alone completes no account action.

**Scope** · These are target behaviors. Provider availability, platform qualification, implementation and release require separate evidence and authorization.

**Adopted decisions** · [W2-01](../../openspec/changes/define-mobile-account-controls/design.md#w2-01-one-verification-clock) · [W2-02](../../openspec/changes/define-mobile-account-controls/design.md#w2-02-deletion-and-retained-records) · [W2-03](../../openspec/changes/define-mobile-account-controls/design.md#w2-03-ownership-and-mandatory-removal) · [W2-04](../../openspec/changes/define-mobile-account-controls/design.md#w2-04-session-receipts-and-private-alerts) · [W2-06](../../openspec/changes/define-mobile-account-controls/design.md#w2-06-optional-export-before-deletion) · [W2-12](../../openspec/changes/define-mobile-account-controls/design.md#w2-12-work-sign-in-and-account-discovery) · [W2-16](../../openspec/changes/define-mobile-account-controls/design.md#w2-16-breach-reports-that-lose-their-source)
