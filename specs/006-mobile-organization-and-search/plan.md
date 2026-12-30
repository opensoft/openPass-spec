# Implementation Plan — Find, organize and recover items

**openPass · P11–P16 · Plan 03 of 14 · 2026-12-28**

**Plan approved by Brett · 2026-12-28 · Design and specification only** · Spec branch `define-mobile-onboarding` · Provisional feature `006-mobile-organization-and-search`

[Planning review](../../requirements/mobile-speckit-planning.md) · [Handoff](spec.md) · [OpenSpec design](../../openspec/changes/define-mobile-organization-and-search/design.md) · [Coverage](../../openspec/changes/define-mobile-organization-and-search/coverage.md) · [Acceptance](acceptance.md)

[Plan](plan.md) · [Research](research.md) · [Data model](data-model.md) · [Interaction contracts](contracts/interactions.md) · [Quickstart](quickstart.md)

## Summary

Resolve collections, rules, shortcuts and search against the same live item identity. Bind factor setup to the exact login and make restoration a new revision under current permissions.

Collections, codes and history all refer to the same authorized items and revisions.

**Approved clarifications · 2026-12-28** · [A04](../../requirements/mobile-speckit-convergence.md#a04) · [Planned checks](quickstart.md#approved-clarification-checks)

## Technical Context

- **Platform and language** · Android and the shared mobile web vault. Reference baseline uses TypeScript 7.0.2 on Node 24.21 or later within 24.x, browser modules and a Java Android client. Qualify native and browser behavior separately.
- **Primary dependencies** · Existing human vault services, local protected UI and the authorities in [Research](research.md#evidence-and-dependencies).
- **Storage** · Reuse the SQLite service boundary for authorized metadata and protected records. Keep private inputs out of navigation, telemetry and receipts. Respect [record lifetimes](data-model.md).
- **Testing** · Node contract checks and disposable Playwright flows, then targeted Android checks where supported. Browser simulation cannot qualify device behavior. Apple support remains deferred.
- **Performance and limits** · Deduplicate by vault and item before counting. In the 30-second example, pause code copy during the final five seconds.
- **Scope** · 6 workflows, 6 requirements and 67 scenarios. The 28 original previews include 5 reused routes. Original tiers comprise 15 MVP, 12 Beta, 1 Future.

## Constitution Check

Apply the assembly’s draft constitution 0.1.0 to this design. These are document checks. This review does not qualify a runtime, connector or release.

| Principle | Before research | After design |
| --- | --- | --- |
| I · Explicit authority | Identify actor, destination, operation and active scope. | Invalidate results and shortcuts on access loss. Recheck the source login, factor and time window before revealing or delivering a code. |
| II · Managed custody | Keep protected data with its owner. | The model separates protected values from navigation and sanitized outcomes. |
| III · Restricted operation | Identify the maximum permitted effect. | The feature introduces no agent operation. Its controls cannot confer broker permission. |
| IV · Durable evidence | Treat a missing reply as unknown. | Match one admission to one bounded outcome. Reconcile a missing result before any new effect. |
| V · Reproducible validation | Require disposable cases and observable outcomes. | The quickstart pairs each story with a measurable result and linked acceptance examples. |

No governance exception is proposed. A change to authority, custody or a governed contract requires separate review before delivery.

## Project Structure

### Documentation

This feature stays in `specs/006-mobile-organization-and-search/`. Phase 0 records [decisions and dependency evidence](research.md). Phase 1 defines the [logical records](data-model.md), [interaction contracts](contracts/interactions.md) and [validation guide](quickstart.md). The [approved specification](spec.md) and [acceptance map](acceptance.md) control behavior.

### Source boundaries

Build on `src/human-vault/store.ts` and the vault, item and TOTP views in `src/human-vault/web/`. Keep source selection and lock handling common across list and detail views.

Keep implementation and tests in the code leg. These paths identify proposed owners only. No source change, feature branch, delivery task list or rollout is authorized.

## Review sequence

**Inputs** · [004-mobile-onboarding](../004-mobile-onboarding/plan.md) · [005-mobile-vault-items](../005-mobile-vault-items/plan.md).

| Story | Proposed interaction boundaries | Planned evidence |
| --- | --- | --- |
| 1. Find the same item in several views | [FR-001](contracts/interactions.md#fr-001) · [FR-002](contracts/interactions.md#fr-002) · [FR-006](contracts/interactions.md#fr-006) | [SC-001](quickstart.md#1-find-the-same-item-in-several-views) |
| 2. Use the code for the right login | [FR-003](contracts/interactions.md#fr-003) · [FR-004](contracts/interactions.md#fr-004) | [SC-002](quickstart.md#2-use-the-code-for-the-right-login) |
| 3. Recover the right version | [FR-005](contracts/interactions.md#fr-005) | [SC-003](quickstart.md#3-recover-the-right-version) |

## Proposed delivery sequence

1. Resolve canonical item references, manual membership and revision state first. Make smart collections read-only results of rules and exclude them from move destinations.
2. Evaluate searches against unlocked sources. Attach code actions only to verified factor state and route historical comparisons through the same field policy.

### If a dependency fails

Discard derived views when their source changes. Preserve canonical items, earlier revisions and evidence of any unresolved destructive action.
