# Interaction contracts — Manage membership, succession and recovery

**openPass · P38–P40** · [Plan](../plan.md) · [Records](../data-model.md) · [Validation](../quickstart.md) · [Original routes](../../../openspec/changes/define-mobile-family-and-organization/coverage.md)

## Shared boundary

These are proposed user and service interactions. Existing governed names, versions and authority checks still apply. Do not treat these descriptions as transport schemas.

Membership, admin status and domain proof grant no Personal data or recovery power. Preserve the current owner until the intended successor separately verifies and accepts.

Bind an action to the current actor, scope, selected object, applicable version and originating view. Before a protected effect, check permission and freshness again. A changed context invalidates the review. A lost reply offers a status check against the same operation. Retire a dismissed view before accepting any return.

## FR-001

[P38 Family and organizations](../../../openspec/changes/define-mobile-family-and-organization/specs/mobile-family-and-organization/spec.md#requirement-p38-family-and-organizations) · [22 planned cases](../acceptance.md#fr-001)

**Request** · Choose a scope, review the person and compare roles, grant paths and deadlines.

**Permitted result** · Apply only the confirmed membership or management decision. Transfer needs two verified parties and refreshes both accounts together.

**Refusal or interruption** · Resolve an unknown submission by reference. Reject stale role coverage. Preserve company custody during mandatory removal and pause writes on required rotation.

**Dependency cases** · [P38-21](../../../openspec/changes/define-mobile-family-and-organization/specs/mobile-family-and-organization/spec.md#scenario-p38-21-resolve-the-transfer-deadline) · [P38-22](../../../openspec/changes/define-mobile-family-and-organization/specs/mobile-family-and-organization/spec.md#scenario-p38-22-recheck-a-departing-administrator)

## FR-002

[P39 Assisted recovery](../../../openspec/changes/define-mobile-family-and-organization/specs/mobile-family-and-organization/spec.md#requirement-p39-assisted-recovery) · [13 planned cases](../acceptance.md#fr-002)

**Request** · Start assisted recovery for a specific replacement.

**Permitted result** · Count current independent approvals once. Require active kit, account and vault-key proof from the owner.

**Refusal or interruption** · Reject an insufficient or expired set. Helpers never see items. Outside a plan retain standalone kit recovery.

**Dependency cases** · [P39-11](../../../openspec/changes/define-mobile-family-and-organization/specs/mobile-family-and-organization/spec.md#scenario-p39-11-refuse-a-plan-without-enough-approvers) · [P39-12](../../../openspec/changes/define-mobile-family-and-organization/specs/mobile-family-and-organization/spec.md#scenario-p39-12-resolve-the-helper-window-once) · [P39-13](../../../openspec/changes/define-mobile-family-and-organization/specs/mobile-family-and-organization/spec.md#scenario-p39-13-consume-one-approved-recovery)

## FR-003

[P40 Emergency Access](../../../openspec/changes/define-mobile-family-and-organization/specs/mobile-family-and-organization/spec.md#requirement-p40-emergency-access) · [14 planned cases](../acceptance.md#fr-003)

**Request** · Request temporary viewing as the named beneficiary.

**Permitted result** · Show both deadlines and required notices. Allow online viewing of selected vaults only within the authorized interval.

**Refusal or interruption** · A prior committed cancellation wins. Revoke released access immediately on confirmation and clear the protected view at cutoff.

**Dependency cases** · [P40-12](../../../openspec/changes/define-mobile-family-and-organization/specs/mobile-family-and-organization/spec.md#scenario-p40-12-set-both-service-deadlines) · [P40-13](../../../openspec/changes/define-mobile-family-and-organization/specs/mobile-family-and-organization/spec.md#scenario-p40-13-resolve-notice-failure-or-cancellation) · [P40-14](../../../openspec/changes/define-mobile-family-and-organization/specs/mobile-family-and-organization/spec.md#scenario-p40-14-close-a-beneficiary-view)

[A08](../../../requirements/mobile-speckit-convergence.md#a08) · Withhold access while a due dispatch is uncertain. A confirmed missing pre-release or release dispatch ends the attempt. Preserve actual viewing history and any unresolved closure notice.

## Return routes

This group owns its original destinations. For optional onward paths, follow the [feature assumptions](../spec.md#assumptions). On return re-read the original scope before showing an effect.
