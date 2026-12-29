# Research — Sign in and open Personal

**openPass · 004-mobile-onboarding · P01–P03**

[Plan](plan.md) · **Research** · [Data model](data-model.md) · [Interaction contracts](contracts/interactions.md) · [Quickstart](quickstart.md)

## Decisions

### 1. Resume by owner and confirmed vault identity

**Rationale** · The service can confirm creation after an interrupted response without retaining a passphrase in navigation.

**Alternative considered** · Blindly resubmitting setup risks a second identity or overwriting existing keys.

### 2. Keep two independent deadlines

**Rationale** · A three-minute phone check answers a different question from the five-minute vault inactivity limit or a shorter policy.

**Alternative considered** · A single resettable countdown would extend phone readiness each time the vault locks.

## Evidence and dependencies

[Adopted design](../../openspec/changes/define-mobile-onboarding/design.md) · [Decision rules](spec.md#decision-rules) · [W2-01](../../openspec/changes/define-mobile-onboarding/design.md#w2-01-one-verification-clock) · [W2-12](../../openspec/changes/define-mobile-onboarding/design.md#w2-12-work-sign-in-and-account-discovery) · [W2-15](../../openspec/changes/define-mobile-onboarding/design.md#w2-15-supported-files-and-kit-recovery)

The [human vault proposal](../../openspec/changes/expand-openpass-password-manager/specs/human-password-vault/spec.md) supplies custody context. The locally available assembly revision `dcdc63b7db1ee6bb749f7f1302cacb55c256b195` points to code `c3ac81fc74636b75d7a1d8fee90a23eded0c23ab`. The module names in the plan refer to that snapshot. Recheck them against the selected delivery base before any implementation.

Start with an account and the correct locked vault. Phone setup, recovery preparation and import are separate choices. This is an independent starting point in the [approved order](../../requirements/mobile-speckit-handoff.md#order).

## Limits of this decision

Use P28 for later phone management, P31 for kit replacement and P36 for the per-client file list. Until those paths are available, preserve authorized standalone entry and the option to skip.

Client capability, service availability and performance still need direct evidence. Preserve every original destination tier and keep unavailable actions explicit.
