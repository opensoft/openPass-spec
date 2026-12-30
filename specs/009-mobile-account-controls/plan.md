# Implementation Plan — Manage an account and its sessions

**openPass · P27–P30 · Plan 06 of 14 · 2026-12-28**

**Plan approved by Brett · 2026-12-28 · Design and specification only** · Spec branch `define-mobile-onboarding` · Provisional feature `009-mobile-account-controls`

[Planning review](../../requirements/mobile-speckit-planning.md) · [Handoff](spec.md) · [OpenSpec design](../../openspec/changes/define-mobile-account-controls/design.md) · [Coverage](../../openspec/changes/define-mobile-account-controls/coverage.md) · [Acceptance](acceptance.md)

[Plan](plan.md) · [Research](research.md) · [Data model](data-model.md) · [Interaction contracts](contracts/interactions.md) · [Quickstart](quickstart.md)

## Summary

Separate sign-in methods, device registration, active sessions and notifications. For account closure use a versioned checklist that names ownership obligations, retained categories and copies outside openPass before fresh confirmation.

Account settings use the phone clock, sharing obligations and the optional encrypted export decision.

**Approved clarifications · 2026-12-28** · [A07](../../requirements/mobile-speckit-convergence.md#a07) · [Planned checks](quickstart.md#approved-clarification-checks)

## Technical Context

- **Platform and language** · Android and the shared mobile web vault. Reference baseline uses TypeScript 7.0.2 on Node 24.21 or later within 24.x, browser modules and a Java Android client. Qualify native and browser behavior separately.
- **Primary dependencies** · Existing human vault services, local protected UI and the authorities in [Research](research.md#evidence-and-dependencies).
- **Storage** · Reuse the SQLite service boundary for authorized metadata and protected records. Keep private inputs out of navigation, telemetry and receipts. Respect [record lifetimes](data-model.md).
- **Testing** · Node contract checks and disposable Playwright flows, then targeted Android checks where supported. Browser simulation cannot qualify device behavior. Apple support remains deferred.
- **Performance and limits** · Preserve the original phone deadline. Return one outcome per selected session. Deduplicate alerts by private incident and material revision.
- **Scope** · 4 workflows, 4 requirements and 62 scenarios. The 45 original previews include 2 reused routes. Original tiers comprise 33 MVP, 12 Beta.

## Constitution Check

Apply the assembly’s draft constitution 0.1.0 to this design. These are document checks. This review does not qualify a runtime, connector or release.

| Principle | Before research | After design |
| --- | --- | --- |
| I · Explicit authority | Identify actor, destination, operation and active scope. | An unknown obligation blocks voluntary closure. Recheck coverage, policy version and proof before committing. Mandatory company removal remains independent. |
| II · Managed custody | Keep protected data with its owner. | The model separates protected values from navigation and sanitized outcomes. |
| III · Restricted operation | Identify the maximum permitted effect. | The feature introduces no agent operation. Its controls cannot confer broker permission. |
| IV · Durable evidence | Treat a missing reply as unknown. | Match one admission to one bounded outcome. Reconcile a missing result before any new effect. |
| V · Reproducible validation | Require disposable cases and observable outcomes. | The quickstart pairs each story with a measurable result and linked acceptance examples. |

No governance exception is proposed. A change to authority, custody or a governed contract requires separate review before delivery.

## Project Structure

### Documentation

This feature stays in `specs/009-mobile-account-controls/`. Phase 0 records [decisions and dependency evidence](research.md). Phase 1 defines the [logical records](data-model.md), [interaction contracts](contracts/interactions.md) and [validation guide](quickstart.md). The [approved specification](spec.md) and [acceptance map](acceptance.md) control behavior.

### Source boundaries

Use `src/human-vault/account-devices.ts`, `trusted-devices.ts` in the same directory and `web/vault-sign-out.mjs` under it. Keep provider, ownership inventory and retention decisions with the respective services.

Keep implementation and tests in the code leg. These paths identify proposed owners only. No source change, feature branch, delivery task list or rollout is authorized.

## Review sequence

**Inputs** · [004-mobile-onboarding](../004-mobile-onboarding/plan.md) · [007-mobile-sharing](../007-mobile-sharing/plan.md) · [008-mobile-data-portability](../008-mobile-data-portability/plan.md).

**Wave two** · [W2-01](../../openspec/changes/define-mobile-account-controls/design.md#w2-01-one-verification-clock) · [W2-02](../../openspec/changes/define-mobile-account-controls/design.md#w2-02-deletion-and-retained-records) · [W2-03](../../openspec/changes/define-mobile-account-controls/design.md#w2-03-ownership-and-mandatory-removal) · [W2-04](../../openspec/changes/define-mobile-account-controls/design.md#w2-04-session-receipts-and-private-alerts) · [W2-06](../../openspec/changes/define-mobile-account-controls/design.md#w2-06-optional-export-before-deletion) · [W2-12](../../openspec/changes/define-mobile-account-controls/design.md#w2-12-work-sign-in-and-account-discovery) · [W2-16](../../openspec/changes/define-mobile-account-controls/design.md#w2-16-breach-reports-that-lose-their-source)

| Story | Proposed interaction boundaries | Planned evidence |
| --- | --- | --- |
| 1. Keep a viable way to sign in | [FR-001](contracts/interactions.md#fr-001) · [FR-002](contracts/interactions.md#fr-002) | [SC-001](quickstart.md#1-keep-a-viable-way-to-sign-in) |
| 2. Investigate a private alert and end selected sessions | [FR-003](contracts/interactions.md#fr-003) · [FR-004](contracts/interactions.md#fr-004) | [SC-002](quickstart.md#2-investigate-a-private-alert-and-end-selected-sessions) |
| 3. Decide whether to close the account | [FR-001](contracts/interactions.md#fr-001) | [SC-003](quickstart.md#3-decide-whether-to-close-the-account) |

## Proposed delivery sequence

1. Build the account view from provider and device results. Let session endpoints resolve each selected identity independently before deriving account activity.
2. Bind voluntary deletion to the reviewed ownership and retention versions. Recheck after an optional export or transfer. Consume confirmation only after the final checks agree.

### If a dependency fails

Offer Keep my account on missing evidence. Do not reverse confirmed transfers or ended sessions. Continue mandatory notifications independently.
