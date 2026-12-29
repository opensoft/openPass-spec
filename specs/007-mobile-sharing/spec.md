# Feature Specification — Share a login or a vault

**openPass · P17–P20 · 4 requirements · 47 scenarios**

**Handoff approved by Brett** · 2026-12-28 · Provisional feature `007-mobile-sharing` · Design and specification only

**Input** · Adopted `define-mobile-sharing` requirements. A link needs an existing revision. A recipient who saves a copy needs a separately unlocked destination.

[Adoption](../../requirements/mobile-spec-adoption.md#p17-p20) · [OpenSpec](../../openspec/changes/define-mobile-sharing/proposal.md) · [Design](../../openspec/changes/define-mobile-sharing/design.md#review-before-adoption) · [Original routes](../../openspec/changes/define-mobile-sharing/coverage.md) · [Dependency order](../../requirements/mobile-speckit-handoff.md#order) · [Planned checks](acceptance.md) · [Quality checklist](checklists/requirements.md)

## User Scenarios & Testing

Story priorities describe the order of review within this feature. The original release suggestions and all adopted scenarios still apply.

### User Story 1 - Close exactly one shared link (Priority P1)

A sender wants to stop future views without disturbing another link to the same person.

**Why this priority** · Someone may be opening the final view while the sender revokes it.

**Independent test** · Use two fictional links to one account. Drop the revocation reply and compare Sent, Expiring and the last view.

**Acceptance scenarios** · [FR-001](acceptance.md#fr-001) · [FR-002](acceptance.md#fr-002)

1. **Given** two active links, **when** the reply for one revocation is lost, **then** only the affected link shows an unresolved decision across lists. [P17-10](../../openspec/changes/define-mobile-sharing/specs/mobile-sharing/spec.md#scenario-p17-10-reconcile-link-status-across-lists)
2. **Given** one remaining view, **when** revocation takes effect before delivery, **then** the recipient sees no values. [P18-11](../../openspec/changes/define-mobile-sharing/specs/mobile-sharing/spec.md#scenario-p18-11-order-the-last-view-against-revocation)

### User Story 2 - Save an allowed copy deliberately (Priority P2)

A recipient wants to choose whether to view or keep a copy and where it belongs.

**Why this priority** · Viewing a login does not authorize a write into the recipient’s vault.

**Independent test** · Use a permitted share and a locked destination. Compare cancellation before saving with an interrupted confirmed save.

**Acceptance scenarios** · [FR-003](acceptance.md#fr-003)

1. **Given** a permitted copy, **when** the recipient chooses locked Personal, **then** unlock and separate confirmation precede the save. [P19-02](../../openspec/changes/define-mobile-sharing/specs/mobile-sharing/spec.md#scenario-p19-02-save-to-a-vault)
2. **Given** a save in progress, **when** the share closes and the reply is lost, **then** the recipient sees a copy only if the original save committed. [P19-11](../../openspec/changes/define-mobile-sharing/specs/mobile-sharing/spec.md#scenario-p19-11-settle-a-copy-at-closure)

### User Story 3 - Change a shared vault role safely (Priority P3)

A vault owner wants to understand which access remains before removing someone.

**Why this priority** · A single membership change can affect other key holders and ongoing edits.

**Independent test** · Compare two access paths, then remove the final path for a member who held the key. Interrupt rotation.

**Acceptance scenarios** · [FR-004](acceptance.md#fr-004)

1. **Given** a direct grant and a surviving group path, **when** the owner reviews direct removal, **then** the preview names the remaining access. [P20-11](../../openspec/changes/define-mobile-sharing/specs/mobile-sharing/spec.md#scenario-p20-11-distinguish-direct-and-group-access)
2. **Given** a former key holder, **when** rotation is incomplete, **then** access stays revoked and new writes remain paused. [P20-13](../../openspec/changes/define-mobile-sharing/specs/mobile-sharing/spec.md#scenario-p20-13-complete-rotation-before-resuming-writes)

### Edge Cases

- A forwarded link still requires the intended account. A status check cannot consume a view.
- When cancellation races acceptance, show the confirmed outcome. A completed acceptance needs a separate removal decision.
- If access is revoked but key rotation stalls, show the denial and the write pause separately.

## Requirements

### Functional Requirements

Each requirement includes every condition and exception in its linked OpenSpec scenarios. The examples above illustrate a subset.

**FR-001** · [P17 Sharing Center](../../openspec/changes/define-mobile-sharing/specs/mobile-sharing/spec.md#requirement-p17-sharing-center) · [10 checks](acceptance.md#fr-001)

openPass must distinguish sent shares, received shares and invitations in one Sharing Center.

**FR-002** · [P18 Share one item](../../openspec/changes/define-mobile-sharing/specs/mobile-sharing/spec.md#requirement-p18-share-one-item) · [11 checks](acceptance.md#fr-002)

openPass must limit a personal login link to one reviewed revision, authorized recipient, permitted fields, expiry and view budget.

**FR-003** · [P19 Receive an item](../../openspec/changes/define-mobile-sharing/specs/mobile-sharing/spec.md#requirement-p19-receive-an-item) · [11 checks](acceptance.md#fr-003)

openPass must separate recipient verification, viewing and saving an independent copy.

**FR-004** · [P20 Shared vaults](../../openspec/changes/define-mobile-sharing/specs/mobile-sharing/spec.md#requirement-p20-shared-vaults) · [15 checks](acceptance.md#fr-004)

openPass must enforce current membership and vault-specific roles on every shared-vault action.

### Decision rules

- Share only permitted fields of one active Personal login revision. The intended authenticated recipient must present the complete link and explicitly choose to use a view. [P18-05](../../openspec/changes/define-mobile-sharing/specs/mobile-sharing/spec.md#scenario-p18-05-limit-the-shared-snapshot) · [P18-08](../../openspec/changes/define-mobile-sharing/specs/mobile-sharing/spec.md#scenario-p18-08-deliver-one-authorized-view)
- Default an ordinary invitation to Viewer. Recheck guest eligibility on issue, acceptance and use. Guests can read at most one shared vault and cannot edit or manage members. [P20-05](../../openspec/changes/define-mobile-sharing/specs/mobile-sharing/spec.md#scenario-p20-05-choose-an-eligible-recipient-and-role) · [P20-06](../../openspec/changes/define-mobile-sharing/specs/mobile-sharing/spec.md#scenario-p20-06-apply-guest-limits-at-each-decision)
- [A05](../../requirements/mobile-speckit-convergence.md#a05) · A recipient may create an independent record or deliberately update an eligible existing one. Link to the destination only after a confirmed commit.

### Key Entities

- **Personal link** · a snapshot of one login revision for an eligible named recipient with a deadline and view limit.
- **Independent copy** · a confirmed creation or deliberate update in the recipient’s chosen vault.
- **Vault membership** · effective rights from direct and group grants, subject to owner control and policy.

## Success Criteria

### Measurable Outcomes

- **SC-001** · The last available view is delivered at most once. Revoking one link changes zero other links.
- **SC-002** · The same receipt accounts for at most one saved item. Reconciliation consumes no additional view.
- **SC-003** · Zero new writes succeed during a required rotation. Surviving authorized paths remain visible in the role comparison.

## Assumptions

**Prior specifications** · [004-mobile-onboarding](../004-mobile-onboarding/spec.md) · [005-mobile-vault-items](../005-mobile-vault-items/spec.md)

The personal link requires an eligible recipient in the same issuer and tenant. The human vault owns the item. Screen 32 reserves membership controls to the vault owner.

P38 supplies later group changes. Without current membership and grant evidence, withhold changes to effective access. Neither a household nor a company role alone unlocks this vault.

**Scope** · These are target behaviors. Provider availability, platform qualification, implementation and release require separate evidence and authorization.

**Adopted decisions** · [W2-05](../../openspec/changes/define-mobile-sharing/design.md#w2-05-shared-links-and-independent-copies)
