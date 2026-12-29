# Implementation Plan — Save and use private items

**openPass · P04–P10 · Plan 02 of 14 · 2026-12-28**

**Plan approved by Brett · 2026-12-28 · Design and specification only** · Spec branch `define-mobile-onboarding` · Provisional feature `005-mobile-vault-items`

[Planning review](../../requirements/mobile-speckit-planning.md) · [Handoff](spec.md) · [OpenSpec design](../../openspec/changes/define-mobile-vault-items/design.md) · [Coverage](../../openspec/changes/define-mobile-vault-items/coverage.md) · [Acceptance](acceptance.md)

[Plan](plan.md) · [Research](research.md) · [Data model](data-model.md) · [Interaction contracts](contracts/interactions.md) · [Quickstart](quickstart.md)

## Summary

Use one permission-aware item editor for logins, notes, cards and identities. Keep a generated candidate separate from the saved revision. For fill, show a field preview bound to one verified destination and consume the choice once.

An unlocked vault supplies item identity, field permissions and the return path from a saved login.

**Approved clarifications · 2026-12-28** · [A03](../../requirements/mobile-speckit-convergence.md#a03) · [A04](../../requirements/mobile-speckit-convergence.md#a04) · [Planned checks](quickstart.md#approved-clarification-checks)

## Technical Context

- **Platform and language** · Android and the shared mobile web vault. Reference baseline uses TypeScript 7.0.2 on Node 24.21 or later within 24.x, browser modules and a Java Android client. Qualify native and browser behavior separately.
- **Primary dependencies** · Existing human vault services, local protected UI and the authorities in [Research](research.md#evidence-and-dependencies).
- **Storage** · Reuse the SQLite service boundary for authorized metadata and protected records. Keep private inputs out of navigation, telemetry and receipts. Respect [record lifetimes](data-model.md).
- **Testing** · Node contract checks and disposable Playwright flows, then targeted Android checks where supported. Browser simulation cannot qualify device behavior. Apple support remains deferred.
- **Performance and limits** · End a reveal within 20 seconds or sooner under policy. Apply the 30-second clipboard example only where the unchanged copy can be cleared safely.
- **Scope** · 7 workflows, 7 requirements and 83 scenarios. The 11 original previews include 0 reused routes. Original tiers comprise 7 MVP, 4 Beta.

## Constitution Check

Apply the assembly’s draft constitution 0.1.0 to this design. These are document checks. This review does not qualify a runtime, connector or release.

| Principle | Before research | After design |
| --- | --- | --- |
| I · Explicit authority | Identify actor, destination, operation and active scope. | Recheck field eligibility and the verified caller immediately before delivery. A changed destination gets no previously approved value. |
| II · Managed custody | Keep protected data with its owner. | The model separates protected values from navigation and sanitized outcomes. |
| III · Restricted operation | Identify the maximum permitted effect. | The feature introduces no agent operation. Its controls cannot confer broker permission. |
| IV · Durable evidence | Treat a missing reply as unknown. | Match one admission to one bounded outcome. Reconcile a missing result before any new effect. |
| V · Reproducible validation | Require disposable cases and observable outcomes. | The quickstart pairs each story with a measurable result and linked acceptance examples. |

No governance exception is proposed. A change to authority, custody or a governed contract requires separate review before delivery.

## Project Structure

### Documentation

This feature stays in `specs/005-mobile-vault-items/`. Phase 0 records [decisions and dependency evidence](research.md). Phase 1 defines the [logical records](data-model.md), [interaction contracts](contracts/interactions.md) and [validation guide](quickstart.md). The [approved specification](spec.md) and [acceptance map](acceptance.md) control behavior.

### Source boundaries

Use `src/human-vault/web/item-controls.mjs` and its item type, generator and checkout modules. Keep Android Autofill caller verification in `clients/android/`, separate from the vault client in `clients/android-vault/`.

Keep implementation and tests in the code leg. These paths identify proposed owners only. No source change, feature branch, delivery task list or rollout is authorized.

## Review sequence

**Inputs** · [004-mobile-onboarding](../004-mobile-onboarding/plan.md).

**Wave two** · [W2-13](../../openspec/changes/define-mobile-vault-items/design.md#w2-13-card-storage-and-checkout)

| Story | Proposed interaction boundaries | Planned evidence |
| --- | --- | --- |
| 1. Save a login and fill it once | [FR-001](contracts/interactions.md#fr-001) · [FR-002](contracts/interactions.md#fr-002) · [FR-003](contracts/interactions.md#fr-003) | [SC-001](quickstart.md#1-save-a-login-and-fill-it-once) |
| 2. Keep a note’s private fields private | [FR-004](contracts/interactions.md#fr-004) | [SC-002](quickstart.md#2-keep-a-notes-private-fields-private) |
| 3. Review a checkout before filling | [FR-005](contracts/interactions.md#fr-005) · [FR-006](contracts/interactions.md#fr-006) · [FR-007](contracts/interactions.md#fr-007) | [SC-003](quickstart.md#3-review-a-checkout-before-filling) |

## Proposed delivery sequence

1. Use one field policy at read, edit and save. Stage attachments and a candidate revision together so a failed file cannot partially publish the note.
2. Derive the fill preview from that revision. Verify browser and Android targets independently and consume the request only after the final caller check.

### If a dependency fails

Disable the affected fill path when the target cannot be verified. Retain the original revision and any independent permitted manual access.
