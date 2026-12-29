# Implementation Plan — Sign in and open Personal

**openPass · P01–P03 · Plan 01 of 14 · 2026-12-28**

**Plan approved by Brett · 2026-12-28 · Design and specification only** · Spec branch `define-mobile-onboarding` · Provisional feature `004-mobile-onboarding`

[Planning review](../../requirements/mobile-speckit-planning.md) · [Handoff](spec.md) · [OpenSpec design](../../openspec/changes/define-mobile-onboarding/design.md) · [Coverage](../../openspec/changes/define-mobile-onboarding/coverage.md) · [Acceptance](acceptance.md)

[Plan](plan.md) · [Research](research.md) · [Data model](data-model.md) · [Interaction contracts](contracts/interactions.md) · [Quickstart](quickstart.md)

## Summary

Resolve one owner and Personal vault, then show account readiness and each vault lock independently. Treat phone setup, kit output and importing as resumable choices so an owner can reach an empty vault without another service.

Start with an account and the correct locked vault. Phone setup, recovery preparation and import are separate choices.

**Approved clarifications · 2026-12-28** · [A01](../../requirements/mobile-speckit-convergence.md#a01) · [A02](../../requirements/mobile-speckit-convergence.md#a02) · [Planned checks](quickstart.md#approved-clarification-checks)

## Technical Context

- **Platform and language** · Android and the shared mobile web vault. Reference baseline uses TypeScript 7.0.2 on Node 24.21 or later within 24.x, browser modules and a Java Android client. Qualify native and browser behavior separately.
- **Primary dependencies** · Existing human vault services, local protected UI and the authorities in [Research](research.md#evidence-and-dependencies).
- **Storage** · Reuse the SQLite service boundary for authorized metadata and protected records. Keep private inputs out of navigation, telemetry and receipts. Respect [record lifetimes](data-model.md).
- **Testing** · Node contract checks and disposable Playwright flows, then targeted Android checks where supported. Browser simulation cannot qualify device behavior. Apple support remains deferred.
- **Performance and limits** · One Personal identity across concurrent attempts. Check readiness every 15 seconds without renewing the three-minute interval. Warn with 36 seconds left.
- **Scope** · 3 workflows, 11 requirements and 79 scenarios. The 37 original previews include 12 reused routes. Original tiers comprise 32 MVP, 5 Beta.

## Constitution Check

Apply the assembly’s draft constitution 0.1.0 to this design. These are document checks. This review does not qualify a runtime, connector or release.

| Principle | Before research | After design |
| --- | --- | --- |
| I · Explicit authority | Identify actor, destination, operation and active scope. | A verified phone alone opens no vault. On backgrounding, lock immediately and recheck elapsed time before presenting readiness. |
| II · Managed custody | Keep protected data with its owner. | The model separates protected values from navigation and sanitized outcomes. |
| III · Restricted operation | Identify the maximum permitted effect. | The feature introduces no agent operation. Its controls cannot confer broker permission. |
| IV · Durable evidence | Treat a missing reply as unknown. | Match one admission to one bounded outcome. Reconcile a missing result before any new effect. |
| V · Reproducible validation | Require disposable cases and observable outcomes. | The quickstart pairs each story with a measurable result and linked acceptance examples. |

No governance exception is proposed. A change to authority, custody or a governed contract requires separate review before delivery.

## Project Structure

### Documentation

This feature stays in `specs/004-mobile-onboarding/`. Phase 0 records [decisions and dependency evidence](research.md). Phase 1 defines the [logical records](data-model.md), [interaction contracts](contracts/interactions.md) and [validation guide](quickstart.md). The [approved specification](spec.md) and [acceptance map](acceptance.md) control behavior.

### Source boundaries

Use the human vault modules for registration, sign-in and devices in `src/human-vault/`. Put presentation and lock handling alongside `web/vault-lock.mjs` within that directory. Keep native device proof in `clients/android-vault/`.

Keep implementation and tests in the code leg. These paths identify proposed owners only. No source change, feature branch, delivery task list or rollout is authorized.

## Review sequence

**Inputs** · Independent entry point.

**Wave two** · [W2-01](../../openspec/changes/define-mobile-onboarding/design.md#w2-01-one-verification-clock) · [W2-12](../../openspec/changes/define-mobile-onboarding/design.md#w2-12-work-sign-in-and-account-discovery) · [W2-15](../../openspec/changes/define-mobile-onboarding/design.md#w2-15-supported-files-and-kit-recovery)

| Story | Proposed interaction boundaries | Planned evidence |
| --- | --- | --- |
| 1. Reach Personal without optional services | [FR-001](contracts/interactions.md#fr-001) · [FR-002](contracts/interactions.md#fr-002) · [FR-003](contracts/interactions.md#fr-003) · [FR-004](contracts/interactions.md#fr-004) · [FR-005](contracts/interactions.md#fr-005) · [FR-006](contracts/interactions.md#fr-006) · [FR-007](contracts/interactions.md#fr-007) · [FR-008](contracts/interactions.md#fr-008) · [FR-009](contracts/interactions.md#fr-009) | [SC-001](quickstart.md#1-reach-personal-without-optional-services) |
| 2. Choose a vault independently of phone trust | [FR-010](contracts/interactions.md#fr-010) | [SC-002](quickstart.md#2-choose-a-vault-independently-of-phone-trust) |
| 3. Resume browsing without leaking the last view | [FR-011](contracts/interactions.md#fr-011) | [SC-003](quickstart.md#3-resume-browsing-without-leaking-the-last-view) |

## Proposed delivery sequence

1. Resolve the account attempt and the unique Personal record before rendering the directory. Store only confirmed progress across restarts.
2. Derive the shield from current phone proof and each lock from its vault session. Establish the lock boundary before enabling kit output, file import or search callbacks.

### If a dependency fails

Withhold unavailable shortcuts. Keep passphrase entry and Start empty available when eligible. Reconcile an existing creation before allowing a new attempt.
