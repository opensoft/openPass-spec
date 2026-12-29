# Implementation Plan — Review and fix security findings

**openPass · P21–P26 · Plan 09 of 14 · 2026-12-28**

**Plan approved by Brett · 2026-12-28 · Design and specification only** · Spec branch `define-mobile-onboarding` · Provisional feature `012-mobile-security-fixes`

[Planning review](../../requirements/mobile-speckit-planning.md) · [Handoff](spec.md) · [OpenSpec design](../../openspec/changes/define-mobile-security-fixes/design.md) · [Coverage](../../openspec/changes/define-mobile-security-fixes/coverage.md) · [Acceptance](acceptance.md)

[Plan](plan.md) · [Research](research.md) · [Data model](data-model.md) · [Interaction contracts](contracts/interactions.md) · [Quickstart](quickstart.md)

## Summary

Give each affected login one place in the scoped review while keeping every reason and incident step. Treat website acceptance, updating the saved password and reassessing the finding as separately evidenced outcomes.

Guided changes reuse the saved login, codes, private alerts and interruption rules.

**Approved clarifications · 2026-12-28** · [A07](../../requirements/mobile-speckit-convergence.md#a07) · [A09](../../requirements/mobile-speckit-convergence.md#a09) · [Planned checks](quickstart.md#approved-clarification-checks)

## Technical Context

- **Platform and language** · Android and the shared mobile web vault. Reference baseline uses TypeScript 7.0.2 on Node 24.21 or later within 24.x, browser modules and a Java Android client. Qualify native and browser behavior separately.
- **Primary dependencies** · Existing human vault services, local protected UI and the authorities in [Research](research.md#evidence-and-dependencies).
- **Storage** · Reuse the SQLite service boundary for authorized metadata and protected records. Keep private inputs out of navigation, telemetry and receipts. Respect [record lifetimes](data-model.md).
- **Testing** · Node contract checks and disposable Playwright flows, then targeted Android checks where supported. Browser simulation cannot qualify device behavior. Apple support remains deferred.
- **Performance and limits** · Count one login once in a scope. Limit protected pending replacements to 24 hours from authorization, ending earlier on authority loss or untrusted time. Never repeat a site submission on resume.
- **Scope** · 6 workflows, 6 requirements and 99 scenarios. The 44 original previews include 5 reused routes. Original tiers comprise 44 Beta.

## Constitution Check

Apply the assembly’s draft constitution 0.1.0 to this design. These are document checks. This review does not qualify a runtime, connector or release.

| Principle | Before research | After design |
| --- | --- | --- |
| I · Explicit authority | Identify actor, destination, operation and active scope. | The owner controls sign-in, challenges, website submission and vault save. The assistant receives no candidate or protected input. A dismissed alert supplies no mitigation evidence. |
| II · Managed custody | Keep protected data with its owner. | The model separates protected values from navigation and sanitized outcomes. |
| III · Restricted operation | Identify the maximum permitted effect. | The feature introduces no agent operation. Its controls cannot confer broker permission. |
| IV · Durable evidence | Treat a missing reply as unknown. | Match one admission to one bounded outcome. Reconcile a missing result before any new effect. |
| V · Reproducible validation | Require disposable cases and observable outcomes. | The quickstart pairs each story with a measurable result and linked acceptance examples. |

No governance exception is proposed. A change to authority, custody or a governed contract requires separate review before delivery.

## Project Structure

### Documentation

This feature stays in `specs/012-mobile-security-fixes/`. Phase 0 records [decisions and dependency evidence](research.md). Phase 1 defines the [logical records](data-model.md), [interaction contracts](contracts/interactions.md) and [validation guide](quickstart.md). The [approved specification](spec.md) and [acceptance map](acceptance.md) control behavior.

### Source boundaries

Use `src/human-vault/web/credential-health.mjs` and the generator and item controls alongside it. Keep incident reconciliation separate from notification delivery and any optional navigation assistant.

Keep implementation and tests in the code leg. These paths identify proposed owners only. No source change, feature branch, delivery task list or rollout is authorized.

## Review sequence

**Inputs** · [005-mobile-vault-items](../005-mobile-vault-items/plan.md) · [006-mobile-organization-and-search](../006-mobile-organization-and-search/plan.md) · [009-mobile-account-controls](../009-mobile-account-controls/plan.md) · [010-mobile-access-continuity](../010-mobile-access-continuity/plan.md).

**Wave two** · [W2-14](../../openspec/changes/define-mobile-security-fixes/design.md#w2-14-interrupted-password-changes) · [W2-16](../../openspec/changes/define-mobile-security-fixes/design.md#w2-16-breach-reports-that-lose-their-source)

| Story | Proposed interaction boundaries | Planned evidence |
| --- | --- | --- |
| 1. Count the accounts needing attention | [FR-001](contracts/interactions.md#fr-001) | [SC-001](quickstart.md#1-count-the-accounts-needing-attention) |
| 2. Replace one password at a time | [FR-002](contracts/interactions.md#fr-002) · [FR-003](contracts/interactions.md#fr-003) · [FR-004](contracts/interactions.md#fr-004) | [SC-002](quickstart.md#2-replace-one-password-at-a-time) |
| 3. Distinguish a protection gap from missing information | [FR-005](contracts/interactions.md#fr-005) · [FR-006](contracts/interactions.md#fr-006) | [SC-003](quickstart.md#3-distinguish-a-protection-gap-from-missing-information) |
| 4. Resume the same incident after a correction | [FR-001](contracts/interactions.md#fr-001) | [SC-004](quickstart.md#4-resume-the-same-incident-after-a-correction) |

## Proposed delivery sequence

1. Join current findings by login and source revision, retaining the original checklist separately. Preserve the distinction between a partial refresh and withdrawal of a source.
2. Progress through website acceptance, revision-checked save and reassessment. Resume only the unfinished step, checking authority before presenting any private choice.

### If a dependency fails

Hold unsupported recommendations and preserve confirmed results. If protected resumption is unavailable, warn before leaving for the site and offer manual care.
