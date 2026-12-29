# Implementation Plan — Move and back up Personal

**openPass · P36–P37 · Plan 05 of 14 · 2026-12-28**

**Plan approved by Brett · 2026-12-28 · Design and specification only** · Spec branch `define-mobile-onboarding` · Provisional feature `008-mobile-data-portability`

[Planning review](../../requirements/mobile-speckit-planning.md) · [Handoff](spec.md) · [OpenSpec design](../../openspec/changes/define-mobile-data-portability/design.md) · [Coverage](../../openspec/changes/define-mobile-data-portability/coverage.md) · [Acceptance](acceptance.md)

[Plan](plan.md) · [Research](research.md) · [Data model](data-model.md) · [Interaction contracts](contracts/interactions.md) · [Quickstart](quickstart.md)

## Summary

Route migration, encrypted backup and isolated restore through separate file profiles. Keep scheduling optional. Publish a verified result only after confirming the source snapshot and the selected destination.

Import, backup and conflict review depend on the destination vault, permitted fields and revision history.

**Approved clarifications · 2026-12-28** · [A02](../../requirements/mobile-speckit-convergence.md#a02) · [A06](../../requirements/mobile-speckit-convergence.md#a06) · [Planned checks](quickstart.md#approved-clarification-checks)

## Technical Context

- **Platform and language** · Android and the shared mobile web vault. Reference baseline uses TypeScript 7.0.2 on Node 24.21 or later within 24.x, browser modules and a Java Android client. Qualify native and browser behavior separately.
- **Primary dependencies** · Existing human vault services, local protected UI and the authorities in [Research](research.md#evidence-and-dependencies).
- **Storage** · Reuse the SQLite service boundary for authorized metadata and protected records. Keep private inputs out of navigation, telemetry and receipts. Respect [record lifetimes](data-model.md).
- **Testing** · Node contract checks and disposable Playwright flows, then targeted Android checks where supported. Browser simulation cannot qualify device behavior. Apple support remains deferred.
- **Performance and limits** · Coalesce missed windows into one due opportunity. Bound row, file and attachment processing by the qualified profile. A failed verification permits zero pruning.
- **Scope** · 2 workflows, 2 requirements and 31 scenarios. The 34 original previews include 1 reused route. Original tiers comprise 25 Beta, 9 Future.

## Constitution Check

Apply the assembly’s draft constitution 0.1.0 to this design. These are document checks. This review does not qualify a runtime, connector or release.

| Principle | Before research | After design |
| --- | --- | --- |
| I · Explicit authority | Identify actor, destination, operation and active scope. | Bind output to the current Personal revision and destination. Withhold a receipt on an incomplete write. Never substitute readable output for an unavailable encrypted export. |
| II · Managed custody | Keep protected data with its owner. | The model separates protected values from navigation and sanitized outcomes. |
| III · Restricted operation | Identify the maximum permitted effect. | The feature introduces no agent operation. Its controls cannot confer broker permission. |
| IV · Durable evidence | Treat a missing reply as unknown. | Match one admission to one bounded outcome. Reconcile a missing result before any new effect. |
| V · Reproducible validation | Require disposable cases and observable outcomes. | The quickstart pairs each story with a measurable result and linked acceptance examples. |

No governance exception is proposed. A change to authority, custody or a governed contract requires separate review before delivery.

## Project Structure

### Documentation

This feature stays in `specs/008-mobile-data-portability/`. Phase 0 records [decisions and dependency evidence](research.md). Phase 1 defines the [logical records](data-model.md), [interaction contracts](contracts/interactions.md) and [validation guide](quickstart.md). The [approved specification](spec.md) and [acceptance map](acceptance.md) control behavior.

### Source boundaries

Use `src/human-vault/web/migration.mjs` for reviewed mapping and separate the proposed Personal archive path from operator tools such as `src/human-vault/vault-backup.ts`. Let the client capability list determine available readers and destinations.

Keep implementation and tests in the code leg. These paths identify proposed owners only. No source change, feature branch, delivery task list or rollout is authorized.

## Review sequence

**Inputs** · [004-mobile-onboarding](../004-mobile-onboarding/plan.md) · [005-mobile-vault-items](../005-mobile-vault-items/plan.md) · [006-mobile-organization-and-search](../006-mobile-organization-and-search/plan.md).

**Wave two** · [W2-06](../../openspec/changes/define-mobile-data-portability/design.md#w2-06-optional-export-before-deletion) · [W2-08](../../openspec/changes/define-mobile-data-portability/design.md#w2-08-scheduled-backups-and-retention) · [W2-09](../../openspec/changes/define-mobile-data-portability/design.md#w2-09-portable-backup-and-isolated-restore) · [W2-15](../../openspec/changes/define-mobile-data-portability/design.md#w2-15-supported-files-and-kit-recovery)

| Story | Proposed interaction boundaries | Planned evidence |
| --- | --- | --- |
| 1. Choose what actually enters Personal | [FR-001](contracts/interactions.md#fr-001) | [SC-001](quickstart.md#1-choose-what-actually-enters-personal) |
| 2. Keep a verifiable backup history | [FR-002](contracts/interactions.md#fr-002) | [SC-002](quickstart.md#2-keep-a-verifiable-backup-history) |
| 3. Restore without overwriting live data | [FR-002](contracts/interactions.md#fr-002) | [SC-003](quickstart.md#3-restore-without-overwriting-live-data) |

## Proposed delivery sequence

1. Classify the source and bound the reader before building an in-memory preview. Check the confirmed target revision again immediately before a write.
2. Verify a manual encrypted copy and isolated restore before allowing scheduled output. Require a complete listing of the same destination before retention can remove anything.

### If a dependency fails

Disable only the unqualified reader, writer or schedule. Retain known-good archives and identify partial external files without claiming cleanup.
