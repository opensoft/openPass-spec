# Implementation Plan — Manage membership, succession and recovery

**openPass · P38–P40 · Plan 08 of 14 · 2026-12-28**

**Plan approved by Brett · 2026-12-28 · Design and specification only** · Spec branch `define-mobile-onboarding` · Provisional feature `011-mobile-family-and-organization`

[Planning review](../../requirements/mobile-speckit-planning.md) · [Handoff](spec.md) · [OpenSpec design](../../openspec/changes/define-mobile-family-and-organization/design.md) · [Coverage](../../openspec/changes/define-mobile-family-and-organization/coverage.md) · [Acceptance](acceptance.md)

[Plan](plan.md) · [Research](research.md) · [Data model](data-model.md) · [Interaction contracts](contracts/interactions.md) · [Quickstart](quickstart.md)

## Summary

Make a membership decision, a change of owner, an assisted recovery and an emergency view four different actions. Show the exact household or company on each request and recompute effective access before confirmation.

Group changes use effective vault grants. Voluntary exit uses current roles. Assisted recovery adds checks to owner recovery.

**Approved clarifications · 2026-12-28** · [A08](../../requirements/mobile-speckit-convergence.md#a08) · [Planned checks](quickstart.md#approved-clarification-checks)

## Technical Context

- **Platform and language** · Android and the shared mobile web vault. Reference baseline uses TypeScript 7.0.2 on Node 24.21 or later within 24.x, browser modules and a Java Android client. Qualify native and browser behavior separately.
- **Primary dependencies** · Existing human vault services, local protected UI and the authorities in [Research](research.md#evidence-and-dependencies).
- **Storage** · Reuse the SQLite service boundary for authorized metadata and protected records. Keep private inputs out of navigation, telemetry and receipts. Respect [record lifetimes](data-model.md).
- **Testing** · Node contract checks and disposable Playwright flows, then targeted Android checks where supported. Browser simulation cannot qualify device behavior. Apple support remains deferred.
- **Performance and limits** · Default invitations to seven days and ownership requests to 24 hours, subject to earlier cutoffs. Recheck role coverage at acceptance. Keep emergency viewing within 24 hours of scheduled release.
- **Scope** · 3 workflows, 3 requirements and 49 scenarios. The 40 original previews include 0 reused routes. Original tiers comprise 5 Beta, 35 Future.

## Constitution Check

Apply the assembly’s draft constitution 0.1.0 to this design. These are document checks. This review does not qualify a runtime, connector or release.

| Principle | Before research | After design |
| --- | --- | --- |
| I · Explicit authority | Identify actor, destination, operation and active scope. | Membership, admin status and domain proof grant no Personal data or recovery power. Preserve the current owner until the intended successor separately verifies and accepts. |
| II · Managed custody | Keep protected data with its owner. | The model separates protected values from navigation and sanitized outcomes. |
| III · Restricted operation | Identify the maximum permitted effect. | The feature introduces no agent operation. Its controls cannot confer broker permission. |
| IV · Durable evidence | Treat a missing reply as unknown. | Match one admission to one bounded outcome. Reconcile a missing result before any new effect. |
| V · Reproducible validation | Require disposable cases and observable outcomes. | The quickstart pairs each story with a measurable result and linked acceptance examples. |

No governance exception is proposed. A change to authority, custody or a governed contract requires separate review before delivery.

## Project Structure

### Documentation

This feature stays in `specs/011-mobile-family-and-organization/`. Phase 0 records [decisions and dependency evidence](research.md). Phase 1 defines the [logical records](data-model.md), [interaction contracts](contracts/interactions.md) and [validation guide](quickstart.md). The [approved specification](spec.md) and [acceptance map](acceptance.md) control behavior.

### Source boundaries

Use `src/human-vault/families.ts`, `organizations.ts` and `recovery-requests.ts` with the shared vault grant and company custody services. Keep household and transfer proposals distinct from Future domain, group and administrator controls.

Keep implementation and tests in the code leg. These paths identify proposed owners only. No source change, feature branch, delivery task list or rollout is authorized.

## Review sequence

**Inputs** · [007-mobile-sharing](../007-mobile-sharing/plan.md) · [009-mobile-account-controls](../009-mobile-account-controls/plan.md) · [010-mobile-access-continuity](../010-mobile-access-continuity/plan.md).

**Wave two** · [W2-03](../../openspec/changes/define-mobile-family-and-organization/design.md#w2-03-ownership-and-mandatory-removal) · [W2-10](../../openspec/changes/define-mobile-family-and-organization/design.md#w2-10-owner-recovery-and-helper-thresholds) · [W2-11](../../openspec/changes/define-mobile-family-and-organization/design.md#w2-11-emergency-waiting-and-access-windows)

| Story | Proposed interaction boundaries | Planned evidence |
| --- | --- | --- |
| 1. Understand what membership grants | [FR-001](contracts/interactions.md#fr-001) | [SC-001](quickstart.md#1-understand-what-membership-grants) |
| 2. Hand over management without losing coverage | [FR-001](contracts/interactions.md#fr-001) | [SC-002](quickstart.md#2-hand-over-management-without-losing-coverage) |
| 3. Add independent recovery approval | [FR-002](contracts/interactions.md#fr-002) | [SC-003](quickstart.md#3-add-independent-recovery-approval) |
| 4. Release temporary viewing only when due | [FR-003](contracts/interactions.md#fr-003) | [SC-004](quickstart.md#4-release-temporary-viewing-only-when-due) |

## Proposed delivery sequence

1. Calculate current roster, administrator coverage and grant paths before presenting a proposed change. Accept a handoff only after fresh successor verification and a final comparison of both parties, scope, revision and deadline.
2. Keep the outgoing owner until one authoritative role transition. Publish the result to both views. Bind helper proof to one replacement and beneficiary access to its own notice schedule.

### If a dependency fails

On an uncertain decision show the last confirmed roles and block duplicates. Withhold beneficiary views on missing notice evidence. Enforce mandatory company denial independently.
