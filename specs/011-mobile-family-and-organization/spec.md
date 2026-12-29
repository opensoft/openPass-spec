# Feature Specification — Manage membership, succession and recovery

**openPass · P38–P40 · 3 requirements · 49 scenarios**

**Handoff approved by Brett** · 2026-12-28 · Provisional feature `011-mobile-family-and-organization` · Design and specification only

**Input** · Adopted `define-mobile-family-and-organization` requirements. Group changes use effective vault grants. Voluntary exit uses current roles. Assisted recovery adds checks to owner recovery.

[Adoption](../../requirements/mobile-spec-adoption.md#p38-p40) · [OpenSpec](../../openspec/changes/define-mobile-family-and-organization/proposal.md) · [Design](../../openspec/changes/define-mobile-family-and-organization/design.md#review-before-adoption) · [Original routes](../../openspec/changes/define-mobile-family-and-organization/coverage.md) · [Dependency order](../../requirements/mobile-speckit-handoff.md#order) · [Planned checks](acceptance.md) · [Quality checklist](checklists/requirements.md)

## User Scenarios & Testing

Story priorities describe the order of review within this feature. The original release suggestions and all adopted scenarios still apply.

### User Story 1 - Understand what membership grants (Priority P1)

A household owner or company manager wants to invite a named person and see the exact permissions a group change affects.

**Why this priority** · A directory entry alone cannot justify reading vault contents.

**Independent test** · Withdraw a household invitation. Remove Jamie Reed from a Design team that provides Viewer access alongside a direct Editor grant.

**Acceptance scenarios** · [FR-001](acceptance.md#fr-001)

1. **Given** a withdrawn invitation, **when** a late acceptance arrives, **then** the invitation cannot create membership. [P38-07](../../openspec/changes/define-mobile-family-and-organization/specs/mobile-family-and-organization/spec.md#scenario-p38-07-resolve-the-original-invitation-once)
2. **Given** a separate direct Editor grant, **when** the manager previews team removal, **then** the group path disappears from the preview and Editor remains. [P38-12](../../openspec/changes/define-mobile-family-and-organization/specs/mobile-family-and-organization/spec.md#scenario-p38-12-compare-effective-group-permissions)

### User Story 2 - Hand over management without losing coverage (Priority P2)

An owner wants to transfer the exact household or company to an eligible active successor and see what both people retain.

**Why this priority** · Voluntary exit must wait for confirmed succession and adequate administrator coverage.

**Independent test** · Compare a verified acceptance with expiry and with a loss of administrator eligibility before the departing owner can leave.

**Acceptance scenarios** · [FR-001](acceptance.md#fr-001)

1. **Given** an eligible successor, **when** the recipient independently confirms with fresh proof, **then** both management roles change together after revalidation. [P38-16](../../openspec/changes/define-mobile-family-and-organization/specs/mobile-family-and-organization/spec.md#scenario-p38-16-verify-the-intended-successor-independently)
2. **Given** an accepted company transfer, **when** the remaining admin loses eligibility, **then** voluntary departure waits for confirmed coverage. [P38-22](../../openspec/changes/define-mobile-family-and-organization/specs/mobile-family-and-organization/spec.md#scenario-p38-22-recheck-a-departing-administrator)

### User Story 3 - Add independent recovery approval (Priority P3)

An enrolled owner needs help restoring Personal while retaining sole access to its contents.

**Why this priority** · A helper decision adds a condition without replacing the owner’s proofs.

**Independent test** · Count repeated responses by one person, then compare a complete valid set with a request missing a current proof.

**Acceptance scenarios** · [FR-002](acceptance.md#fr-002)

1. **Given** a two-person plan, **when** only one distinct eligible approver is available, **then** activation is refused without weakening the prior plan. [P39-11](../../openspec/changes/define-mobile-family-and-organization/specs/mobile-family-and-organization/spec.md#scenario-p39-11-refuse-a-plan-without-enough-approvers)
2. **Given** all required independent decisions and owner proofs, **when** the owner completes recovery, **then** the same request is consumed once and helpers see no items. [P39-13](../../openspec/changes/define-mobile-family-and-organization/specs/mobile-family-and-organization/spec.md#scenario-p39-13-consume-one-approved-recovery)

### User Story 4 - Release temporary viewing only when due (Priority P3)

An owner wants a verified beneficiary to see selected private vaults after a waiting period, with a chance to cancel.

**Why this priority** · The beneficiary has a different purpose and deadline from a recovery helper.

**Independent test** · Use a seven-day plan, change time zone and simulate failed required notice delivery. Compare with an eligible late first view.

**Acceptance scenarios** · [FR-003](acceptance.md#fr-003)

1. **Given** a seven-day wait, **when** the local time zone changes, **then** the 168-hour wait and subsequent viewing deadline stay fixed. [P40-12](../../openspec/changes/define-mobile-family-and-organization/specs/mobile-family-and-organization/spec.md#scenario-p40-12-set-both-service-deadlines)
2. **Given** a failed required dispatch, **when** the release decision is checked, **then** the request closes without disclosure. [P40-13](../../openspec/changes/define-mobile-family-and-organization/specs/mobile-family-and-organization/spec.md#scenario-p40-13-resolve-notice-failure-or-cancellation)

### Edge Cases

- A company domain match permits discovery only under the current policy. It cannot sign anyone in, enroll them, grant vault access or enable Super Admin recovery.
- An expired, cancelled, stale or declined transfer changes no roles. An outgoing household owner becomes a Member and an outgoing company owner becomes an ordinary Admin only on confirmed handoff.
- Mandatory removal takes effect even if voluntary departure would leave insufficient admin coverage. Preserve company custody and deny the removed identity immediately.

## Requirements

### Functional Requirements

Each requirement includes every condition and exception in its linked OpenSpec scenarios. The examples above illustrate a subset.

**FR-001** · [P38 Family and organizations](../../openspec/changes/define-mobile-family-and-organization/specs/mobile-family-and-organization/spec.md#requirement-p38-family-and-organizations) · [22 checks](acceptance.md#fr-001)

openPass must distinguish household and organizational membership from vault access and administrative authority.

**FR-002** · [P39 Assisted recovery](../../openspec/changes/define-mobile-family-and-organization/specs/mobile-family-and-organization/spec.md#requirement-p39-assisted-recovery) · [13 checks](acceptance.md#fr-002)

openPass must require an eligible independent recovery approval alongside the owner's active kit and vault-key proof.

**FR-003** · [P40 Emergency Access](../../openspec/changes/define-mobile-family-and-organization/specs/mobile-family-and-organization/spec.md#requirement-p40-emergency-access) · [14 checks](acceptance.md#fr-003)

openPass must limit beneficiary access to explicitly eligible vaults and a reviewed waiting policy.

### Decision rules

- Only an active organizer of the same household or active admin of the same company is eligible. Require fresh owner confirmation and separate verification and acceptance by that successor. [P38-15](../../openspec/changes/define-mobile-family-and-organization/specs/mobile-family-and-organization/spec.md#scenario-p38-15-confirm-an-ownership-request) · [P38-16](../../openspec/changes/define-mobile-family-and-organization/specs/mobile-family-and-organization/spec.md#scenario-p38-16-verify-the-intended-successor-independently)
- Keep standalone kit recovery available outside an assisted plan. Count each eligible helper once, exclude the requester and close the attempt on denial. [P39-01](../../openspec/changes/define-mobile-family-and-organization/specs/mobile-family-and-organization/spec.md#scenario-p39-01-configure-helpers) · [P39-12](../../openspec/changes/define-mobile-family-and-organization/specs/mobile-family-and-organization/spec.md#scenario-p39-12-resolve-the-helper-window-once)
- Disclose that selected vaults include current and future items. Default to seven days and offer permitted waits of 3, 7, 14 or 30 days. Required inbox and verified-email notices cover the request, 24 hours and one hour before release, and release or closure. [P40-05](../../openspec/changes/define-mobile-family-and-organization/specs/mobile-family-and-organization/spec.md#scenario-p40-05-identify-a-beneficiary-and-scope) · [P40-06](../../openspec/changes/define-mobile-family-and-organization/specs/mobile-family-and-organization/spec.md#scenario-p40-06-check-waiting-and-alert-policy) · [P40-08](../../openspec/changes/define-mobile-family-and-organization/specs/mobile-family-and-organization/spec.md#scenario-p40-08-start-a-single-waiting-period)
- [A08](../../requirements/mobile-speckit-convergence.md#a08) · Require confirmed dispatch on both mandatory channels through release. After release, a missing closure receipt cannot delay revocation or extend viewing.

### Key Entities

- **Membership** · a verified person in a particular household or company, with explicit management roles and separate vault grants.
- **Ownership request** · the current owner, exact scope, named successor, resulting roles and service deadline.
- **Assisted recovery** · a designated independent group of helpers for one owner and recovery attempt.
- **Emergency plan** · a verified beneficiary, selected private vaults, waiting period, required notices and viewing deadline.

## Success Criteria

### Measurable Outcomes

- **SC-001** · No membership action creates implicit Personal access. Every surviving independent grant appears in the preview.
- **SC-002** · The scope has one owner before and after transfer. New invitations default to seven days and transfers to 24 hours, subject to shorter limits.
- **SC-003** · A household plan needs one designated helper and a company plan two distinct approvers unless stricter policy applies. An assisted recovery request expires within 24 hours.
- **SC-004** · Views are limited to the designated vaults for at most 24 hours after scheduled release. No viewing period starts from invitation acceptance.

## Assumptions

**Prior specifications** · [007-mobile-sharing](../007-mobile-sharing/spec.md) · [009-mobile-account-controls](../009-mobile-account-controls/spec.md) · [010-mobile-access-continuity](../010-mobile-access-continuity/spec.md)

P20 keeps shared-vault controls with the vault owner. Routine administration and household membership confer no access to Personal, helper authority or beneficiary rights.

Return confirmed role and coverage results to P27. Return helper decisions to P33 only for the named replacement. P40 never substitutes for either return. A service supporting one approval cannot satisfy a two-person plan.

**Scope** · These are target behaviors. Provider availability, platform qualification, implementation and release require separate evidence and authorization.

**Adopted decisions** · [W2-03](../../openspec/changes/define-mobile-family-and-organization/design.md#w2-03-ownership-and-mandatory-removal) · [W2-10](../../openspec/changes/define-mobile-family-and-organization/design.md#w2-10-owner-recovery-and-helper-thresholds) · [W2-11](../../openspec/changes/define-mobile-family-and-organization/design.md#w2-11-emergency-waiting-and-access-windows)
