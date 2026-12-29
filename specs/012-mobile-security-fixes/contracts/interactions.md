# Interaction contracts — Review and fix security findings

**openPass · P21–P26** · [Plan](../plan.md) · [Records](../data-model.md) · [Validation](../quickstart.md) · [Original routes](../../../openspec/changes/define-mobile-security-fixes/coverage.md)

## Shared boundary

These are proposed user and service interactions. Existing governed names, versions and authority checks still apply. Do not treat these descriptions as transport schemas.

The owner controls sign-in, challenges, website submission and vault save. The assistant receives no candidate or protected input. A dismissed alert supplies no mitigation evidence.

Bind an action to the current actor, scope, selected object, applicable version and originating view. Before a protected effect, check permission and freshness again. A changed context invalidates the review. A lost reply offers a status check against the same operation. Retire a dismissed view before accepting any return.

## FR-001

[P21 Security overview](../../../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#requirement-p21-security-overview) · [27 planned cases](../acceptance.md#fr-001)

**Request** · Review reasons and incident evidence for accessible logins.

**Permitted result** · Show distinct totals, scope gaps and last successful check.

**Refusal or interruption** · On source loss hold dependent advice and retain completed work. A partial scan cannot prove removal.

**Dependency cases** · [P21-26](../../../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#scenario-p21-26-hold-a-previously-eligible-report) · [P21-27](../../../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#scenario-p21-27-reopen-only-affected-steps)

[A07](../../../requirements/mobile-speckit-convergence.md#a07) · Provide only an opaque site reference for delivery. Multiple logins at that site share the same update limit.

## FR-002

[P22 Compromised passwords](../../../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#requirement-p22-compromised-passwords) · [26 planned cases](../acceptance.md#fr-002)

**Request** · Choose one compromised login and review its site.

**Permitted result** · Confirm site acceptance before a distinct save decision, then reassess.

**Refusal or interruption** · Resume only the bound operation after unlock. Unresolved status or revision conflict blocks writes.

**Dependency cases** · [P22-25](../../../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#scenario-p22-25-warn-before-an-unresumable-change) · [P22-26](../../../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#scenario-p22-26-resume-only-the-original-pending-change)

[A09](../../../requirements/mobile-speckit-convergence.md#a09) · On expiry discard only the candidate on the originating device. Resolve any prior save without repeating a site submission.

## FR-003

[P23 Reused passwords](../../../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#requirement-p23-reused-passwords) · [12 planned cases](../acceptance.md#fr-003)

**Request** · Open a reused group and select one affected login.

**Permitted result** · Keep the initial checklist separate from the current matching population.

**Refusal or interruption** · Losing access reduces visible scope without crediting a fix.

## FR-004

[P24 Weak passwords](../../../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#requirement-p24-weak-passwords) · [11 planned cases](../acceptance.md#fr-004)

**Request** · Review a weak login and compatible replacement.

**Permitted result** · Count only a saved change that passes reassessment.

**Refusal or interruption** · Expiry offers site verification or recovery without automatic resubmission.

**Dependency cases** · [P24-11](../../../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#scenario-p24-11-retire-an-expired-replacement)

[A09](../../../requirements/mobile-speckit-convergence.md#a09) · Never resubmit or substitute a candidate on expiry. A progress claim requires site acceptance, a distinct authorized save and reassessment.

## FR-005

[P25 Missing two-factor protection](../../../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#requirement-p25-missing-two-factor-protection) · [11 planned cases](../acceptance.md#fr-005)

**Request** · Check a service’s factor status.

**Permitted result** · Separate enrollment, supported gaps and unknown evidence.

**Refusal or interruption** · Never count a rejected enrollment or unknown status as confirmed protection.

## FR-006

[P26 Recovery readiness](../../../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#requirement-p26-recovery-readiness) · [12 planned cases](../acceptance.md#fr-006)

**Request** · Review unused recovery options for an eligible account.

**Permitted result** · Distinguish local evidence and a current external confirmation.

**Refusal or interruption** · Opening or copying a code does not mark it used. Keep absent support separate.

## Return routes

Keep the caller and its selected record separate from the destination. Verify the result on return. Cancelling creates no new authority.

| From | Existing destination | Review before accepting a result |
| --- | --- | --- |
| [P22.7 From dashboard](../../../openspec/changes/define-mobile-security-fixes/coverage.md#p22) | [P21.1 Dashboard](../../../openspec/changes/define-mobile-security-fixes/coverage.md#p21) | [P22-01](../../../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#scenario-p22-01-complete-a-change) · [P22-03](../../../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#scenario-p22-03-recover-from-interruption) · [P22-04](../../../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#scenario-p22-04-bind-the-change-to-one-login) · [P22-10](../../../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#scenario-p22-10-protect-pending-work) · [P22-11](../../../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#scenario-p22-11-recheck-and-refresh-the-dashboard) · [P22-12](../../../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#scenario-p22-12-keep-the-workflow-private-and-accessible) · [P22-13](../../../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#scenario-p22-13-choose-assisted-navigation) · [P22-18](../../../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#scenario-p22-18-limit-menu-assistance) · [P22-22](../../../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#scenario-p22-22-pause-skip-and-resume) · [P22-24](../../../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#scenario-p22-24-end-access-and-announce-handoffs) |
| [P24.8 From dashboard](../../../openspec/changes/define-mobile-security-fixes/coverage.md#p24) | [P21.1 Dashboard](../../../openspec/changes/define-mobile-security-fixes/coverage.md#p21) | [P24-01](../../../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#scenario-p24-01-choose-a-stronger-replacement) · [P24-03](../../../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#scenario-p24-03-confirm-progress) · [P24-08](../../../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#scenario-p24-08-reassess-the-saved-revision) · [P24-09](../../../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#scenario-p24-09-track-the-selected-review) |
| [P25.6 Recovery codes](../../../openspec/changes/define-mobile-security-fixes/coverage.md#p25) | [P13.4 Recovery codes](../../../openspec/changes/define-mobile-organization-and-search/coverage.md#p13) | [P25-02](../../../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#scenario-p25-02-verify-and-protect-recovery) · [P25-04](../../../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#scenario-p25-04-count-only-confirmed-gaps) · [P25-08](../../../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#scenario-p25-08-reconcile-a-pending-setup) · [P25-09](../../../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#scenario-p25-09-keep-an-external-method-separate) · [P25-10](../../../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#scenario-p25-10-track-recovery-separately) · [P25-11](../../../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#scenario-p25-11-protect-progress-and-resume-safely) |
| [P25.9 From dashboard](../../../openspec/changes/define-mobile-security-fixes/coverage.md#p25) | [P21.1 Dashboard](../../../openspec/changes/define-mobile-security-fixes/coverage.md#p21) | [P25-01](../../../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#scenario-p25-01-choose-setup) · [P25-03](../../../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#scenario-p25-03-use-an-external-authenticator) · [P25-04](../../../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#scenario-p25-04-count-only-confirmed-gaps) · [P25-09](../../../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#scenario-p25-09-keep-an-external-method-separate) · [P25-10](../../../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#scenario-p25-10-track-recovery-separately) · [P25-11](../../../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#scenario-p25-11-protect-progress-and-resume-safely) |
| [P26.9 Security dashboard](../../../openspec/changes/define-mobile-security-fixes/coverage.md#p26) | [P21.1 Dashboard](../../../openspec/changes/define-mobile-security-fixes/coverage.md#p21) | [P26-01](../../../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#scenario-p26-01-inspect-readiness) · [P26-03](../../../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#scenario-p26-03-record-external-storage) · [P26-04](../../../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#scenario-p26-04-scope-the-readiness-review) · [P26-07](../../../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#scenario-p26-07-commit-only-the-reviewed-set) · [P26-11](../../../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#scenario-p26-11-recalculate-progress-across-vaults) |
