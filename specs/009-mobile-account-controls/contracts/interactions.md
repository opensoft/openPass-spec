# Interaction contracts — Manage an account and its sessions

**openPass · P27–P30** · [Plan](../plan.md) · [Records](../data-model.md) · [Validation](../quickstart.md) · [Original routes](../../../openspec/changes/define-mobile-account-controls/coverage.md)

## Shared boundary

These are proposed user and service interactions. Existing governed names, versions and authority checks still apply. Do not treat these descriptions as transport schemas.

An unknown obligation blocks voluntary closure. Recheck coverage, policy version and proof before committing. Mandatory company removal remains independent.

Bind an action to the current actor, scope, selected object, applicable version and originating view. Before a protected effect, check permission and freshness again. A changed context invalidates the review. A lost reply offers a status check against the same operation. Retire a dismissed view before accepting any return.

## FR-001

[P27 Account and settings](../../../openspec/changes/define-mobile-account-controls/specs/mobile-account-controls/spec.md#requirement-p27-account-and-settings) · [25 planned cases](../acceptance.md#fr-001)

**Request** · Select a method change or voluntary closure for the current account.

**Permitted result** · Preserve a viable sign-in. For closure show removed, retained and external categories with service, reason and disposal condition.

**Refusal or interruption** · Block incomplete review and offer Retry or Keep my account. A return from export or transfer is insufficient.

**Dependency cases** · [P27-20](../../../openspec/changes/define-mobile-account-controls/specs/mobile-account-controls/spec.md#scenario-p27-20-require-an-applicable-retention-schedule) · [P27-21](../../../openspec/changes/define-mobile-account-controls/specs/mobile-account-controls/spec.md#scenario-p27-21-reopen-a-changed-disclosure) · [P27-22](../../../openspec/changes/define-mobile-account-controls/specs/mobile-account-controls/spec.md#scenario-p27-22-distinguish-account-closure-from-purge) · [P27-23](../../../openspec/changes/define-mobile-account-controls/specs/mobile-account-controls/spec.md#scenario-p27-23-handle-an-unavailable-ownership-check) · [P27-24](../../../openspec/changes/define-mobile-account-controls/specs/mobile-account-controls/spec.md#scenario-p27-24-decline-an-unavailable-export) · [P27-25](../../../openspec/changes/define-mobile-account-controls/specs/mobile-account-controls/spec.md#scenario-p27-25-keep-the-last-approved-sign-in-route)

## FR-002

[P28 Trusted devices](../../../openspec/changes/define-mobile-account-controls/specs/mobile-account-controls/spec.md#requirement-p28-trusted-devices) · [15 planned cases](../acceptance.md#fr-002)

**Request** · Inspect a trusted phone and its selected vault.

**Permitted result** · Show verification, registration and grants separately.

**Refusal or interruption** · An expired proof cannot be revived by polling or a lock.

**Dependency cases** · [P28-15](../../../openspec/changes/define-mobile-account-controls/specs/mobile-account-controls/spec.md#scenario-p28-15-lock-without-resetting-verification)

## FR-003

[P29 Account activity](../../../openspec/changes/define-mobile-account-controls/specs/mobile-account-controls/spec.md#requirement-p29-account-activity) · [10 planned cases](../acceptance.md#fr-003)

**Request** · Review activity and name the sessions to end.

**Permitted result** · Record an individual result for each selected session.

**Refusal or interruption** · Reconcile unknown replies. Do not end new sessions or promise a remote wipe.

**Dependency cases** · [P29-10](../../../openspec/changes/define-mobile-account-controls/specs/mobile-account-controls/spec.md#scenario-p29-10-resolve-a-disconnected-sign-out)

## FR-004

[P30 Notification Center](../../../openspec/changes/define-mobile-account-controls/specs/mobile-account-controls/spec.md#requirement-p30-notification-center) · [12 planned cases](../acceptance.md#fr-004)

**Request** · Open a generic notification or change delivery preferences.

**Permitted result** · Resolve a private event for the current account. Start push off and preserve required email.

**Refusal or interruption** · Block stale links. Quiet hours and denied permission do not silence mandatory notices.

**Dependency cases** · [P30-11](../../../openspec/changes/define-mobile-account-controls/specs/mobile-account-controls/spec.md#scenario-p30-11-follow-a-stale-private-alert) · [P30-12](../../../openspec/changes/define-mobile-account-controls/specs/mobile-account-controls/spec.md#scenario-p30-12-deduplicate-private-incident-alerts)

[A07](../../../requirements/mobile-speckit-convergence.md#a07) · Resolve an opaque site identity privately across affected logins. Never include site or login details in public text. Reading or suppressing a notice cannot resolve the finding.

## Return routes

Keep the caller and its selected record separate from the destination. Verify the result on return. Cancelling creates no new authority.

| From | Existing destination | Review before accepting a result |
| --- | --- | --- |
| [P27.8 Active sessions](../../../openspec/changes/define-mobile-account-controls/coverage.md#p27) | [P29.1 Active sessions](../../../openspec/changes/define-mobile-account-controls/coverage.md#p29) | [P27-02](../../../openspec/changes/define-mobile-account-controls/specs/mobile-account-controls/spec.md#scenario-p27-02-review-settings) · [P27-13](../../../openspec/changes/define-mobile-account-controls/specs/mobile-account-controls/spec.md#scenario-p27-13-return-from-session-review) · [P27-19](../../../openspec/changes/define-mobile-account-controls/specs/mobile-account-controls/spec.md#scenario-p27-19-keep-settings-private-and-accessible) |
| [P30.3 Unrecognized sign-in](../../../openspec/changes/define-mobile-account-controls/coverage.md#p30) | [P29.7 Unrecognized sign-in](../../../openspec/changes/define-mobile-account-controls/coverage.md#p29) | [P30-01](../../../openspec/changes/define-mobile-account-controls/specs/mobile-account-controls/spec.md#scenario-p30-01-review-an-alert) · [P30-05](../../../openspec/changes/define-mobile-account-controls/specs/mobile-account-controls/spec.md#scenario-p30-05-route-a-sign-in-alert) · [P30-11](../../../openspec/changes/define-mobile-account-controls/specs/mobile-account-controls/spec.md#scenario-p30-11-follow-a-stale-private-alert) |
