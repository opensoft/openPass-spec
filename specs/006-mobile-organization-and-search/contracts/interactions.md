# Interaction contracts — Find, organize and recover items

**openPass · P11–P16** · [Plan](../plan.md) · [Records](../data-model.md) · [Validation](../quickstart.md) · [Original routes](../../../openspec/changes/define-mobile-organization-and-search/coverage.md)

## Shared boundary

These are proposed user and service interactions. Existing governed names, versions and authority checks still apply. Do not treat these descriptions as transport schemas.

Invalidate results and shortcuts on access loss. Recheck the source login, factor and time window before revealing or delivering a code.

Bind an action to the current actor, scope, selected object, applicable version and originating view. Before a protected effect, check permission and freshness again. A changed context invalidates the review. A lost reply offers a status check against the same operation. Retire a dismissed view before accepting any return.

## FR-001

[P11 Collections](../../../openspec/changes/define-mobile-organization-and-search/specs/mobile-organization-and-search/spec.md#requirement-p11-collections) · [12 planned cases](../acceptance.md#fr-001)

**Request** · Choose items within a vault.

**Permitted result** · Show each authorized reference once per collection.

**Refusal or interruption** · Dropping membership leaves the original item intact.

## FR-002

[P12 Smart collections](../../../openspec/changes/define-mobile-organization-and-search/specs/mobile-organization-and-search/spec.md#requirement-p12-smart-collections) · [12 planned cases](../acceptance.md#fr-002)

**Request** · Preview a rule and its matching scope.

**Permitted result** · Recompute matches against eligible records when opened.

**Refusal or interruption** · Reject invalid rules and retire stale results.

## FR-003

[P13 Two-factor setup and fill](../../../openspec/changes/define-mobile-organization-and-search/specs/mobile-organization-and-search/spec.md#requirement-p13-two-factor-setup-and-fill) · [12 planned cases](../acceptance.md#fr-003)

**Request** · Select the exact login and factor.

**Permitted result** · Enable only after confirmation with the intended service.

**Refusal or interruption** · A rejected proof keeps setup incomplete.

## FR-004

[P14 Two-factor codes](../../../openspec/changes/define-mobile-organization-and-search/specs/mobile-organization-and-search/spec.md#requirement-p14-two-factor-codes) · [12 planned cases](../acceptance.md#fr-004)

**Request** · Choose an eligible current code.

**Permitted result** · Present account and remaining time with accessible text.

**Refusal or interruption** · Pause late copy and remove locked sources immediately.

## FR-005

[P15 History, archive and trash](../../../openspec/changes/define-mobile-organization-and-search/specs/mobile-organization-and-search/spec.md#requirement-p15-history-archive-and-trash) · [10 planned cases](../acceptance.md#fr-005)

**Request** · Inspect a historical revision or trash entry.

**Permitted result** · Compare target, current head and permitted fields before committing.

**Refusal or interruption** · On conflict request new review. Resolve an uncertain deletion before retry.

[A04](../../../requirements/mobile-speckit-convergence.md#a04) · Recheck the source vault, item, head and field policy. A scope change invalidates the review even if the local item ID matches.

## FR-006

[P16 Search and shortcuts](../../../openspec/changes/define-mobile-organization-and-search/specs/mobile-organization-and-search/spec.md#requirement-p16-search-and-shortcuts) · [9 planned cases](../acceptance.md#fr-006)

**Request** · Search or follow a shortcut.

**Permitted result** · Restore allowed filters and focus after return.

**Refusal or interruption** · Refuse stale references and remove suggestions when the source locks.

## Return routes

Keep the caller and its selected record separate from the destination. Verify the result on return. Cancelling creates no new authority.

| From | Existing destination | Review before accepting a result |
| --- | --- | --- |
| [P13.2 Saved login](../../../openspec/changes/define-mobile-organization-and-search/coverage.md#p13) | [P04.1 Full details](../../../openspec/changes/define-mobile-vault-items/coverage.md#p04) | [P13-01](../../../openspec/changes/define-mobile-organization-and-search/specs/mobile-organization-and-search/spec.md#scenario-p13-01-pair-the-right-account) · [P13-02](../../../openspec/changes/define-mobile-organization-and-search/specs/mobile-organization-and-search/spec.md#scenario-p13-02-reject-incomplete-setup) · [P13-06](../../../openspec/changes/define-mobile-organization-and-search/specs/mobile-organization-and-search/spec.md#scenario-p13-06-commit-after-service-acceptance) · [P13-07](../../../openspec/changes/define-mobile-organization-and-search/specs/mobile-organization-and-search/spec.md#scenario-p13-07-return-to-the-saved-login) · [P13-10](../../../openspec/changes/define-mobile-organization-and-search/specs/mobile-organization-and-search/spec.md#scenario-p13-10-add-or-defer-recovery-codes) · [P13-12](../../../openspec/changes/define-mobile-organization-and-search/specs/mobile-organization-and-search/spec.md#scenario-p13-12-protect-private-views) |
| [P14.1 Quick access](../../../openspec/changes/define-mobile-organization-and-search/coverage.md#p14) | [P03.1 Quick access](../../../openspec/changes/define-mobile-onboarding/coverage.md#p03) | [P14-01](../../../openspec/changes/define-mobile-organization-and-search/specs/mobile-organization-and-search/spec.md#scenario-p14-01-open-codes-from-quick-access) · [P14-03](../../../openspec/changes/define-mobile-organization-and-search/specs/mobile-organization-and-search/spec.md#scenario-p14-03-lose-visibility) · [P14-11](../../../openspec/changes/define-mobile-organization-and-search/specs/mobile-organization-and-search/spec.md#scenario-p14-11-return-after-lock) · [P14-12](../../../openspec/changes/define-mobile-organization-and-search/specs/mobile-organization-and-search/spec.md#scenario-p14-12-support-assistive-technology) |
| [P15.10 Quick access](../../../openspec/changes/define-mobile-organization-and-search/coverage.md#p15) | [P03.1 Quick access](../../../openspec/changes/define-mobile-onboarding/coverage.md#p03) | [P15-02](../../../openspec/changes/define-mobile-organization-and-search/specs/mobile-organization-and-search/spec.md#scenario-p15-02-archive-and-unarchive) · [P15-10](../../../openspec/changes/define-mobile-organization-and-search/specs/mobile-organization-and-search/spec.md#scenario-p15-10-clear-stale-shortcuts) |
| [P16.1 Quick access](../../../openspec/changes/define-mobile-organization-and-search/coverage.md#p16) | [P03.1 Quick access](../../../openspec/changes/define-mobile-onboarding/coverage.md#p03) | [P16-01](../../../openspec/changes/define-mobile-organization-and-search/specs/mobile-organization-and-search/spec.md#scenario-p16-01-choose-scope) · [P16-04](../../../openspec/changes/define-mobile-organization-and-search/specs/mobile-organization-and-search/spec.md#scenario-p16-04-name-the-searchable-scope) |
| [P16.7 My vaults](../../../openspec/changes/define-mobile-organization-and-search/coverage.md#p16) | [P02.1 My vaults](../../../openspec/changes/define-mobile-onboarding/coverage.md#p02) | [P16-01](../../../openspec/changes/define-mobile-organization-and-search/specs/mobile-organization-and-search/spec.md#scenario-p16-01-choose-scope) · [P16-08](../../../openspec/changes/define-mobile-organization-and-search/specs/mobile-organization-and-search/spec.md#scenario-p16-08-resolve-a-locked-source) |
