# Interaction contracts — Sign in and open Personal

**openPass · P01–P03** · [Plan](../plan.md) · [Records](../data-model.md) · [Validation](../quickstart.md) · [Original routes](../../../openspec/changes/define-mobile-onboarding/coverage.md)

## Shared boundary

These are proposed user and service interactions. Existing governed names, versions and authority checks still apply. Do not treat these descriptions as transport schemas.

A verified phone alone opens no vault. On backgrounding, lock immediately and recheck elapsed time before presenting readiness.

Bind an action to the current actor, scope, selected object, applicable version and originating view. Before a protected effect, check permission and freshness again. A changed context invalidates the review. A lost reply offers a status check against the same operation. Retire a dismissed view before accepting any return.

## FR-001

[01 Welcome](../../../openspec/changes/define-mobile-onboarding/specs/mobile-onboarding/spec.md#requirement-01-welcome) · [3 planned cases](../acceptance.md#fr-001)

**Request** · Open Welcome signed out.

**Permitted result** · Offer creation or sign-in without a wallet prerequisite.

**Refusal or interruption** · Backing out starts no enrollment.

## FR-002

[02 Create account](../../../openspec/changes/define-mobile-onboarding/specs/mobile-onboarding/spec.md#requirement-02-create-account) · [4 planned cases](../acceptance.md#fr-002)

**Request** · Submit a proposed address.

**Permitted result** · Issue a neutral confirmation step for this attempt.

**Refusal or interruption** · Hide membership and company hints until verification.

**Dependency cases** · [M02-04](../../../openspec/changes/define-mobile-onboarding/specs/mobile-onboarding/spec.md#scenario-m02-04-delay-organization-disclosure)

## FR-003

[03 Confirm your email](../../../openspec/changes/define-mobile-onboarding/specs/mobile-onboarding/spec.md#requirement-03-confirm-your-email) · [5 planned cases](../acceptance.md#fr-003)

**Request** · Submit mailbox proof for that attempt.

**Permitted result** · Advance once for the confirmed address.

**Refusal or interruption** · Reject superseded proof and offer a current attempt.

## FR-004

[04 Set up your sign-in method](../../../openspec/changes/define-mobile-onboarding/specs/mobile-onboarding/spec.md#requirement-04-set-up-your-sign-in-method) · [7 planned cases](../acceptance.md#fr-004)

**Request** · Select an allowed provider and return with proof.

**Permitted result** · Resolve the same subject and current work membership when required.

**Refusal or interruption** · Discard mismatched returns and preserve permitted alternatives.

**Dependency cases** · [M04-07](../../../openspec/changes/define-mobile-onboarding/specs/mobile-onboarding/spec.md#scenario-m04-07-require-a-bound-work-identity)

[A01](../../../requirements/mobile-speckit-convergence.md#a01) · On cancellation or a mismatched return, keep the attempt incomplete and retain policy-permitted alternatives.

[R01](../../../requirements/mobile-speckit-readiness.md#r01) · A browser error returns control to openPass for a fresh attempt. Neither the browser nor Personal inherits a vault session on successful account retry.

## FR-005

[05 Create your Personal vault](../../../openspec/changes/define-mobile-onboarding/specs/mobile-onboarding/spec.md#requirement-05-create-your-personal-vault) · [4 planned cases](../acceptance.md#fr-005)

**Request** · Confirm a local vault passphrase for the authenticated owner.

**Permitted result** · Resolve one Personal ID and preserve existing keys.

**Refusal or interruption** · Look up the original creation after timeout.

## FR-006

[06 Set up this phone](../../../openspec/changes/define-mobile-onboarding/specs/mobile-onboarding/spec.md#requirement-06-set-up-this-phone) · [10 planned cases](../acceptance.md#fr-006)

**Request** · Opt into setup on a supported phone.

**Permitted result** · Show registration, verification and separate vault permission.

**Refusal or interruption** · Late checks cannot reopen readiness. Offer the passphrase.

**Dependency cases** · [M06-09](../../../openspec/changes/define-mobile-onboarding/specs/mobile-onboarding/spec.md#scenario-m06-09-expire-a-verification-during-a-silent-check) · [M06-10](../../../openspec/changes/define-mobile-onboarding/specs/mobile-onboarding/spec.md#scenario-m06-10-return-after-the-phone-sleeps)

## FR-007

[07 Set up your Emergency Kit](../../../openspec/changes/define-mobile-onboarding/specs/mobile-onboarding/spec.md#requirement-07-set-up-your-emergency-kit) · [9 planned cases](../acceptance.md#fr-007)

**Request** · Prepare a kit and verify private output.

**Permitted result** · Show the non-secret active ID after confirmed activation.

**Refusal or interruption** · Reject initial phone proof at 90 seconds or later. Stop at the earlier service deadline or ten minutes from issue.

**Dependency cases** · [M07-09](../../../openspec/changes/define-mobile-onboarding/specs/mobile-onboarding/spec.md#scenario-m07-09-handle-missing-private-output)

## FR-008

[08 Import your passwords](../../../openspec/changes/define-mobile-onboarding/specs/mobile-onboarding/spec.md#requirement-08-import-your-passwords) · [10 planned cases](../acceptance.md#fr-008)

**Request** · Choose a qualified local file or start empty.

**Permitted result** · Preview eligible rows for unlocked Personal and exclude passkey secrets.

**Refusal or interruption** · Reject unsupported sources without writes. Preserve the skip action.

**Dependency cases** · [M08-10](../../../openspec/changes/define-mobile-onboarding/specs/mobile-onboarding/spec.md#scenario-m08-10-check-the-local-format-list)

[A02](../../../requirements/mobile-speckit-convergence.md#a02) · Carry the operation and reviewed row identities across entry points. Resolve any pending write before retry.

[R04](../../../requirements/mobile-speckit-readiness.md#r04) · Use the same five dispositions and reviewed total as Settings. Saved is added plus updated. A pending row prevents completion. An empty start never resolves an uncertain write.

## FR-009

[Cross-screen continuity and accessibility](../../../openspec/changes/define-mobile-onboarding/specs/mobile-onboarding/spec.md#requirement-cross-screen-continuity-and-accessibility) · [3 planned cases](../acceptance.md#fr-009)

**Request** · Resume from an interruption.

**Permitted result** · Return to the confirmed step with accessible focus.

**Refusal or interruption** · Clear sensitive inputs and ignore old callbacks.

## FR-010

[09 My vaults](../../../openspec/changes/define-mobile-onboarding/specs/mobile-vault-directory/spec.md#requirement-09-my-vaults) · [12 planned cases](../acceptance.md#fr-010)

**Request** · Open My vaults for the current account.

**Permitted result** · Show per-vault locks, Add vault and account controls independently of the shield.

**Refusal or interruption** · If device proof is unavailable keep permitted manual unlock.

## FR-011

[10 Personal vault contents](../../../openspec/changes/define-mobile-onboarding/specs/mobile-vault-contents/spec.md#requirement-10-personal-vault-contents) · [12 planned cases](../acceptance.md#fr-011)

**Request** · Open unlocked Personal and combine filters.

**Permitted result** · Use the same authorized item identities for Quick access, search and full list.

**Refusal or interruption** · Clear terms, selections and results on lock.

## Return routes

Keep the caller and its selected record separate from the destination. Verify the result on return. Cancelling creates no new authority.

| From | Existing destination | Review before accepting a result |
| --- | --- | --- |
| [P01.8 Check this phone](../../../openspec/changes/define-mobile-onboarding/coverage.md#p01) | [P02.3 Qualify phone](../../../openspec/changes/define-mobile-onboarding/coverage.md#p02) | [M06-01](../../../openspec/changes/define-mobile-onboarding/specs/mobile-onboarding/spec.md#scenario-m06-01-skip-or-use-unsupported-hardware) · [M06-02](../../../openspec/changes/define-mobile-onboarding/specs/mobile-onboarding/spec.md#scenario-m06-02-qualify-the-phone) · [M06-10](../../../openspec/changes/define-mobile-onboarding/specs/mobile-onboarding/spec.md#scenario-m06-10-return-after-the-phone-sleeps) |
| [P01.10 Register phone](../../../openspec/changes/define-mobile-onboarding/coverage.md#p01) | [P02.4 Register phone](../../../openspec/changes/define-mobile-onboarding/coverage.md#p02) | [M06-03](../../../openspec/changes/define-mobile-onboarding/specs/mobile-onboarding/spec.md#scenario-m06-03-register-and-verify-at-account-level) · [M06-08](../../../openspec/changes/define-mobile-onboarding/specs/mobile-onboarding/spec.md#scenario-m06-08-read-the-shield-without-relying-on-color) · [M06-09](../../../openspec/changes/define-mobile-onboarding/specs/mobile-onboarding/spec.md#scenario-m06-09-expire-a-verification-during-a-silent-check) |
| [P01.12 Emergency Kit](../../../openspec/changes/define-mobile-onboarding/coverage.md#p01) | [P31.1 Emergency Kit](../../../openspec/changes/define-mobile-access-continuity/coverage.md#p31) | [M07-01](../../../openspec/changes/define-mobile-onboarding/specs/mobile-onboarding/spec.md#scenario-m07-01-prepare-using-existing-authority) · [M07-04](../../../openspec/changes/define-mobile-onboarding/specs/mobile-onboarding/spec.md#scenario-m07-04-defer-setup) · [M07-08](../../../openspec/changes/define-mobile-onboarding/specs/mobile-onboarding/spec.md#scenario-m07-08-use-the-kit-during-recovery) · [M07-09](../../../openspec/changes/define-mobile-onboarding/specs/mobile-onboarding/spec.md#scenario-m07-09-handle-missing-private-output) |
| [P01.17 My vaults](../../../openspec/changes/define-mobile-onboarding/coverage.md#p01) | [P02.1 My vaults](../../../openspec/changes/define-mobile-onboarding/coverage.md#p02) | [M09-01](../../../openspec/changes/define-mobile-onboarding/specs/mobile-vault-directory/spec.md#scenario-m09-01-enter-or-return-to-the-directory) |
| [P01.18 Quick access](../../../openspec/changes/define-mobile-onboarding/coverage.md#p01) | [P03.1 Quick access](../../../openspec/changes/define-mobile-onboarding/coverage.md#p03) | [M10-01](../../../openspec/changes/define-mobile-onboarding/specs/mobile-vault-contents/spec.md#scenario-m10-01-enter-from-my-vaults) · [M10-02](../../../openspec/changes/define-mobile-onboarding/specs/mobile-vault-contents/spec.md#scenario-m10-02-show-quick-access-without-duplicate-rows) |
| [P02.7 Set up Personal](../../../openspec/changes/define-mobile-onboarding/coverage.md#p02) | [P01.6 Set up Personal](../../../openspec/changes/define-mobile-onboarding/coverage.md#p01) | [M05-03](../../../openspec/changes/define-mobile-onboarding/specs/mobile-onboarding/spec.md#scenario-m05-03-create-and-continue) · [M09-07](../../../openspec/changes/define-mobile-onboarding/specs/mobile-vault-directory/spec.md#scenario-m09-07-add-personal-once) |
| [P02.9 Vault items](../../../openspec/changes/define-mobile-onboarding/coverage.md#p02) | [P03.1 Quick access](../../../openspec/changes/define-mobile-onboarding/coverage.md#p03) | [M10-01](../../../openspec/changes/define-mobile-onboarding/specs/mobile-vault-contents/spec.md#scenario-m10-01-enter-from-my-vaults) · [M10-02](../../../openspec/changes/define-mobile-onboarding/specs/mobile-vault-contents/spec.md#scenario-m10-02-show-quick-access-without-duplicate-rows) |
| [P02.10 Login details](../../../openspec/changes/define-mobile-onboarding/coverage.md#p02) | [P04.1 Full details](../../../openspec/changes/define-mobile-vault-items/coverage.md#p04) | [M10-07](../../../openspec/changes/define-mobile-onboarding/specs/mobile-vault-contents/spec.md#scenario-m10-07-select-an-item-or-its-actions) |
| [P02.13 Emergency kit](../../../openspec/changes/define-mobile-onboarding/coverage.md#p02) | [P31.1 Emergency Kit](../../../openspec/changes/define-mobile-access-continuity/coverage.md#p31) | [M07-01](../../../openspec/changes/define-mobile-onboarding/specs/mobile-onboarding/spec.md#scenario-m07-01-prepare-using-existing-authority) |
| [P02.14 Recovery](../../../openspec/changes/define-mobile-onboarding/coverage.md#p02) | [P31.9 Recover access](../../../openspec/changes/define-mobile-access-continuity/coverage.md#p31) | [M07-08](../../../openspec/changes/define-mobile-onboarding/specs/mobile-onboarding/spec.md#scenario-m07-08-use-the-kit-during-recovery) |
| [P02.15 Account devices](../../../openspec/changes/define-mobile-onboarding/coverage.md#p02) | [P28.1 Trusted devices](../../../openspec/changes/define-mobile-account-controls/coverage.md#p28) | [M09-09](../../../openspec/changes/define-mobile-onboarding/specs/mobile-vault-directory/spec.md#scenario-m09-09-open-account-navigation) |
| [P02.16 Offline mode](../../../openspec/changes/define-mobile-onboarding/coverage.md#p02) | [P34.1 Offline Mode](../../../openspec/changes/define-mobile-access-continuity/coverage.md#p34) | [M09-09](../../../openspec/changes/define-mobile-onboarding/specs/mobile-vault-directory/spec.md#scenario-m09-09-open-account-navigation) |
