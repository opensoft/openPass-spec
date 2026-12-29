# Implementation Plan — Share a login or a vault

**openPass · P17–P20 · Plan 04 of 14 · 2026-12-28**

**Plan approved by Brett · 2026-12-28 · Design and specification only** · Spec branch `define-mobile-onboarding` · Provisional feature `007-mobile-sharing`

[Planning review](../../requirements/mobile-speckit-planning.md) · [Handoff](spec.md) · [OpenSpec design](../../openspec/changes/define-mobile-sharing/design.md) · [Coverage](../../openspec/changes/define-mobile-sharing/coverage.md) · [Acceptance](acceptance.md)

[Plan](plan.md) · [Research](research.md) · [Data model](data-model.md) · [Interaction contracts](contracts/interactions.md) · [Quickstart](quickstart.md)

## Summary

Give each Personal link its own delivery history. Keep an independent recipient save and a shared-vault membership change on separate paths. Let the service order delivery against closure and make the owner review effective grants before changing them.

A link needs an existing revision. A recipient who saves a copy needs a separately unlocked destination.

**Approved clarifications · 2026-12-28** · [A05](../../requirements/mobile-speckit-convergence.md#a05) · [Planned checks](quickstart.md#approved-clarification-checks)

## Technical Context

- **Platform and language** · Android and the shared mobile web vault. Reference baseline uses TypeScript 7.0.2 on Node 24.21 or later within 24.x, browser modules and a Java Android client. Qualify native and browser behavior separately.
- **Primary dependencies** · Existing human vault services, local protected UI and the authorities in [Research](research.md#evidence-and-dependencies).
- **Storage** · Reuse the SQLite service boundary for authorized metadata and protected records. Keep private inputs out of navigation, telemetry and receipts. Respect [record lifetimes](data-model.md).
- **Testing** · Node contract checks and disposable Playwright flows, then targeted Android checks where supported. Browser simulation cannot qualify device behavior. Apple support remains deferred.
- **Performance and limits** · At most one delivery of a final view and one independent save per confirmed receipt. Do not release a write during required rotation.
- **Scope** · 4 workflows, 4 requirements and 47 scenarios. The 46 original previews include 3 reused routes. Original tiers comprise 1 MVP, 44 Beta, 1 Future.

## Constitution Check

Apply the assembly’s draft constitution 0.1.0 to this design. These are document checks. This review does not qualify a runtime, connector or release.

| Principle | Before research | After design |
| --- | --- | --- |
| I · Explicit authority | Identify actor, destination, operation and active scope. | Never charge a view for status. Require a named eligible recipient and the complete link for delivery. Only the vault owner may change vault grants. |
| II · Managed custody | Keep protected data with its owner. | The model separates protected values from navigation and sanitized outcomes. |
| III · Restricted operation | Identify the maximum permitted effect. | The feature introduces no agent operation. Its controls cannot confer broker permission. |
| IV · Durable evidence | Treat a missing reply as unknown. | Match one admission to one bounded outcome. Reconcile a missing result before any new effect. |
| V · Reproducible validation | Require disposable cases and observable outcomes. | The quickstart pairs each story with a measurable result and linked acceptance examples. |

No governance exception is proposed. A change to authority, custody or a governed contract requires separate review before delivery.

## Project Structure

### Documentation

This feature stays in `specs/007-mobile-sharing/`. Phase 0 records [decisions and dependency evidence](research.md). Phase 1 defines the [logical records](data-model.md), [interaction contracts](contracts/interactions.md) and [validation guide](quickstart.md). The [approved specification](spec.md) and [acceptance map](acceptance.md) control behavior.

### Source boundaries

Use `src/human-vault/item-links.ts` for link state, `src/human-vault/shared-vaults.ts` for vault grants and the corresponding web views for confirmation. Keep rotation progress visible to the owner.

Keep implementation and tests in the code leg. These paths identify proposed owners only. No source change, feature branch, delivery task list or rollout is authorized.

## Review sequence

**Inputs** · [004-mobile-onboarding](../004-mobile-onboarding/plan.md) · [005-mobile-vault-items](../005-mobile-vault-items/plan.md).

**Wave two** · [W2-05](../../openspec/changes/define-mobile-sharing/design.md#w2-05-shared-links-and-independent-copies)

| Story | Proposed interaction boundaries | Planned evidence |
| --- | --- | --- |
| 1. Close exactly one shared link | [FR-001](contracts/interactions.md#fr-001) · [FR-002](contracts/interactions.md#fr-002) | [SC-001](quickstart.md#1-close-exactly-one-shared-link) |
| 2. Save an allowed copy deliberately | [FR-003](contracts/interactions.md#fr-003) | [SC-002](quickstart.md#2-save-an-allowed-copy-deliberately) |
| 3. Change a shared vault role safely | [FR-004](contracts/interactions.md#fr-004) | [SC-003](quickstart.md#3-change-a-shared-vault-role-safely) |

## Proposed delivery sequence

1. Serialize view consumption and link closure against the same link state. Return the existing delivery decision on duplicate status requests.
2. Use a separate destination save identity. For vault access compute grant paths before changing the roster and require a confirmed fresh key distribution when the final path disappears.

### If a dependency fails

Stop new deliveries while ordering is unavailable. Maintain revocations and any write pause. Reconcile copies and resume only the unfinished rotation step.
