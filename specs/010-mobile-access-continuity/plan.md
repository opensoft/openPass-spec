# Implementation Plan — Recover access and limit device exposure

**openPass · P31–P35 · Plan 07 of 14 · 2026-12-28**

**Plan approved by Brett · 2026-12-28 · Design and specification only** · Spec branch `define-mobile-onboarding` · Provisional feature `010-mobile-access-continuity`

[Planning review](../../requirements/mobile-speckit-planning.md) · [Handoff](spec.md) · [OpenSpec design](../../openspec/changes/define-mobile-access-continuity/design.md) · [Coverage](../../openspec/changes/define-mobile-access-continuity/coverage.md) · [Acceptance](acceptance.md)

[Plan](plan.md) · [Research](research.md) · [Data model](data-model.md) · [Interaction contracts](contracts/interactions.md) · [Quickstart](quickstart.md)

## Summary

Recover the existing vault using independent proofs. Account separately for registration, each session, offline exposure and replacement enrollment. On reconnect, apply current travel restrictions before showing or sending any local work.

Recovery needs the existing account, device inventory, safe file choices and separate session outcomes.

**Approved clarifications · 2026-12-28** · [A06](../../requirements/mobile-speckit-convergence.md#a06) · [Planned checks](quickstart.md#approved-clarification-checks)

## Technical Context

- **Platform and language** · Android and the shared mobile web vault. Reference baseline uses TypeScript 7.0.2 on Node 24.21 or later within 24.x, browser modules and a Java Android client. Qualify native and browser behavior separately.
- **Primary dependencies** · Existing human vault services, local protected UI and the authorities in [Research](research.md#evidence-and-dependencies).
- **Storage** · Reuse the SQLite service boundary for authorized metadata and protected records. Keep private inputs out of navigation, telemetry and receipts. Respect [record lifetimes](data-model.md).
- **Testing** · Node contract checks and disposable Playwright flows, then targeted Android checks where supported. Browser simulation cannot qualify device behavior. Apple support remains deferred.
- **Performance and limits** · One active kit after reconciliation. Offline eligibility ends at the earlier policy deadline or 24 hours from authorized refresh. Wake, unlock and sync add no time.
- **Scope** · 5 workflows, 5 requirements and 64 scenarios. The 54 original previews include 5 reused routes. Original tiers comprise 34 MVP, 11 Beta, 9 Future.

## Constitution Check

Apply the assembly’s draft constitution 0.1.0 to this design. These are document checks. This review does not qualify a runtime, connector or release.

| Principle | Before research | After design |
| --- | --- | --- |
| I · Explicit authority | Identify actor, destination, operation and active scope. | A missing required proof stops recovery. Apply known exclusions before access or upload. A remote receipt cannot prove deletion from a disconnected device. |
| II · Managed custody | Keep protected data with its owner. | The model separates protected values from navigation and sanitized outcomes. |
| III · Restricted operation | Identify the maximum permitted effect. | The feature introduces no agent operation. Its controls cannot confer broker permission. |
| IV · Durable evidence | Treat a missing reply as unknown. | Match one admission to one bounded outcome. Reconcile a missing result before any new effect. |
| V · Reproducible validation | Require disposable cases and observable outcomes. | The quickstart pairs each story with a measurable result and linked acceptance examples. |

No governance exception is proposed. A change to authority, custody or a governed contract requires separate review before delivery.

## Project Structure

### Documentation

This feature stays in `specs/010-mobile-access-continuity/`. Phase 0 records [decisions and dependency evidence](research.md). Phase 1 defines the [logical records](data-model.md), [interaction contracts](contracts/interactions.md) and [validation guide](quickstart.md). The [approved specification](spec.md) and [acceptance map](acceptance.md) control behavior.

### Source boundaries

Use `src/human-vault/recovery.ts` and `travel.ts` with `web/offline-cache.mjs` and `web/offline-sync.mjs` in the same tree. Require device capability checks for private output, protected local storage and reliable elapsed time.

Keep implementation and tests in the code leg. These paths identify proposed owners only. No source change, feature branch, delivery task list or rollout is authorized.

## Review sequence

**Inputs** · [004-mobile-onboarding](../004-mobile-onboarding/plan.md) · [005-mobile-vault-items](../005-mobile-vault-items/plan.md) · [008-mobile-data-portability](../008-mobile-data-portability/plan.md) · [009-mobile-account-controls](../009-mobile-account-controls/plan.md).

**Wave two** · [W2-07](../../openspec/changes/define-mobile-access-continuity/design.md#w2-07-offline-deadlines-and-backgrounding) · [W2-10](../../openspec/changes/define-mobile-access-continuity/design.md#w2-10-owner-recovery-and-helper-thresholds) · [W2-15](../../openspec/changes/define-mobile-access-continuity/design.md#w2-15-supported-files-and-kit-recovery)

| Story | Proposed interaction boundaries | Planned evidence |
| --- | --- | --- |
| 1. Recover the original vault | [FR-001](contracts/interactions.md#fr-001) · [FR-003](contracts/interactions.md#fr-003) | [SC-001](quickstart.md#1-recover-the-original-vault) |
| 2. Contain the missing phone | [FR-002](contracts/interactions.md#fr-002) | [SC-002](quickstart.md#2-contain-the-missing-phone) |
| 3. Carry only what is allowed | [FR-004](contracts/interactions.md#fr-004) · [FR-005](contracts/interactions.md#fr-005) | [SC-003](quickstart.md#3-carry-only-what-is-allowed) |

## Proposed delivery sequence

1. Resolve owner proof, active kit and any required helper result before recovering the same vault. Track removal and new enrollment under separate device identities.
2. Check elapsed time and the last authorized snapshot before offline display. On reconnect process current travel exclusions before pending edits or sync.

### If a dependency fails

Fall back to online-only access when clock or storage is unreliable. Preserve eligible encrypted work on expiry without restoring excluded records.
