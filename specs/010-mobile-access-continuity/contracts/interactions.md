# Interaction contracts — Recover access and limit device exposure

**openPass · P31–P35** · [Plan](../plan.md) · [Records](../data-model.md) · [Validation](../quickstart.md) · [Original routes](../../../openspec/changes/define-mobile-access-continuity/coverage.md)

## Shared boundary

These are proposed user and service interactions. Existing governed names, versions and authority checks still apply. Do not treat these descriptions as transport schemas.

A missing required proof stops recovery. Apply known exclusions before access or upload. A remote receipt cannot prove deletion from a disconnected device.

Bind an action to the current actor, scope, selected object, applicable version and originating view. Before a protected effect, check permission and freshness again. A changed context invalidates the review. A lost reply offers a status check against the same operation. Retire a dismissed view before accepting any return.

## FR-001

[P31 Emergency Kit](../../../openspec/changes/define-mobile-access-continuity/specs/mobile-access-continuity/spec.md#requirement-p31-emergency-kit) · [14 planned cases](../acceptance.md#fr-001)

**Request** · Review or replace an Emergency Kit.

**Permitted result** · Display the confirmed active identifier after private confirmation.

**Refusal or interruption** · A lost reply leads to status review. Do not tell the owner to destroy a copy yet.

**Dependency cases** · [P31-14](../../../openspec/changes/define-mobile-access-continuity/specs/mobile-access-continuity/spec.md#scenario-p31-14-identify-the-correct-recovery-material)

## FR-002

[P32 Lost device](../../../openspec/changes/define-mobile-access-continuity/specs/mobile-access-continuity/spec.md#requirement-p32-lost-device) · [10 planned cases](../acceptance.md#fr-002)

**Request** · Report a named lost device.

**Permitted result** · Separate session, registration and offline exposure outcomes.

**Refusal or interruption** · Keep missing evidence outstanding and never claim unverified erasure.

**Dependency cases** · [P32-10](../../../openspec/changes/define-mobile-access-continuity/specs/mobile-access-continuity/spec.md#scenario-p32-10-show-a-disconnected-phone-separately)

## FR-003

[P33 Replacement phone](../../../openspec/changes/define-mobile-access-continuity/specs/mobile-access-continuity/spec.md#requirement-p33-replacement-phone) · [10 planned cases](../acceptance.md#fr-003)

**Request** · Recover the original vault on a replacement.

**Permitted result** · Require current account, kit and vault-key proofs plus any applicable helper threshold.

**Refusal or interruption** · Offer eligible recovery choices for lost factors. A missing kit cannot be replaced by helper votes.

**Dependency cases** · [P33-10](../../../openspec/changes/define-mobile-access-continuity/specs/mobile-access-continuity/spec.md#scenario-p33-10-distinguish-a-lost-factor-from-a-lost-kit)

## FR-004

[P34 Offline Mode](../../../openspec/changes/define-mobile-access-continuity/specs/mobile-access-continuity/spec.md#requirement-p34-offline-mode) · [15 planned cases](../acceptance.md#fr-004)

**Request** · Opt into selected offline records and attachments.

**Permitted result** · Show the deadline and remaining time after authorized refresh.

**Refusal or interruption** · Clock uncertainty locks the copy before suggestions, previews or fill.

**Dependency cases** · [P34-15](../../../openspec/changes/define-mobile-access-continuity/specs/mobile-access-continuity/spec.md#scenario-p34-15-resume-with-unreliable-time)

[A06](../../../requirements/mobile-speckit-convergence.md#a06) · Evaluate registration, travel policy and current permissions first. Isolate permitted work on ordinary expiry and remove excluded work on receipt.

## FR-005

[P35 Travel Mode](../../../openspec/changes/define-mobile-access-continuity/specs/mobile-access-continuity/spec.md#requirement-p35-travel-mode) · [15 planned cases](../acceptance.md#fr-005)

**Request** · Review the travel set and reconnect.

**Permitted result** · Enforce current exclusions before rendering or transmitting queued changes.

**Refusal or interruption** · Hold pending work while eligibility is unknown. Remove excluded local copies once confirmed.

**Dependency cases** · [P35-15](../../../openspec/changes/define-mobile-access-continuity/specs/mobile-access-continuity/spec.md#scenario-p35-15-receive-a-travel-exclusion-on-reconnect)

[A06](../../../requirements/mobile-speckit-convergence.md#a06) · Keep offline access disabled after a successful online exit until separate enrollment succeeds.

## Return routes

Keep the caller and its selected record separate from the destination. Verify the result on return. Cancelling creates no new authority.

| From | Existing destination | Review before accepting a result |
| --- | --- | --- |
| [P32.9 Other sessions](../../../openspec/changes/define-mobile-access-continuity/coverage.md#p32) | [P29.1 Active sessions](../../../openspec/changes/define-mobile-account-controls/coverage.md#p29) | [P32-03](../../../openspec/changes/define-mobile-access-continuity/specs/mobile-access-continuity/spec.md#scenario-p32-03-secure-or-return) · [P32-07](../../../openspec/changes/define-mobile-access-continuity/specs/mobile-access-continuity/spec.md#scenario-p32-07-continue-with-independent-protection) |
| [P33.5 Unlock Personal](../../../openspec/changes/define-mobile-access-continuity/coverage.md#p33) | [P02.5 Unlock Personal](../../../openspec/changes/define-mobile-onboarding/coverage.md#p02) | [P33-02](../../../openspec/changes/define-mobile-access-continuity/specs/mobile-access-continuity/spec.md#scenario-p33-02-restore-personal) · [P33-06](../../../openspec/changes/define-mobile-access-continuity/specs/mobile-access-continuity/spec.md#scenario-p33-06-locate-the-existing-personal-vault) · [P33-10](../../../openspec/changes/define-mobile-access-continuity/specs/mobile-access-continuity/spec.md#scenario-p33-10-distinguish-a-lost-factor-from-a-lost-kit) |
| [P33.6 Use Emergency Kit](../../../openspec/changes/define-mobile-access-continuity/coverage.md#p33) | [P31.9 Recover access](../../../openspec/changes/define-mobile-access-continuity/coverage.md#p31) | [P33-02](../../../openspec/changes/define-mobile-access-continuity/specs/mobile-access-continuity/spec.md#scenario-p33-02-restore-personal) · [P33-06](../../../openspec/changes/define-mobile-access-continuity/specs/mobile-access-continuity/spec.md#scenario-p33-06-locate-the-existing-personal-vault) · [P33-10](../../../openspec/changes/define-mobile-access-continuity/specs/mobile-access-continuity/spec.md#scenario-p33-10-distinguish-a-lost-factor-from-a-lost-kit) |
| [P33.9 Qualify phone](../../../openspec/changes/define-mobile-access-continuity/coverage.md#p33) | [P02.3 Qualify phone](../../../openspec/changes/define-mobile-onboarding/coverage.md#p02) | [P33-03](../../../openspec/changes/define-mobile-access-continuity/specs/mobile-access-continuity/spec.md#scenario-p33-03-register-deliberately) · [P33-08](../../../openspec/changes/define-mobile-access-continuity/specs/mobile-access-continuity/spec.md#scenario-p33-08-enroll-only-by-choice) · [P33-10](../../../openspec/changes/define-mobile-access-continuity/specs/mobile-access-continuity/spec.md#scenario-p33-10-distinguish-a-lost-factor-from-a-lost-kit) |
| [P33.10 Register replacement](../../../openspec/changes/define-mobile-access-continuity/coverage.md#p33) | [P02.4 Register phone](../../../openspec/changes/define-mobile-onboarding/coverage.md#p02) | [P33-03](../../../openspec/changes/define-mobile-access-continuity/specs/mobile-access-continuity/spec.md#scenario-p33-03-register-deliberately) · [P33-08](../../../openspec/changes/define-mobile-access-continuity/specs/mobile-access-continuity/spec.md#scenario-p33-08-enroll-only-by-choice) |
