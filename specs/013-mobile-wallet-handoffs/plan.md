# Implementation Plan — Connect passkey and agent sign-ins

**openPass · X01–X02 · Plan 14 of 14 · 2026-12-28**

**Plan approved by Brett · 2026-12-28 · Design and specification only** · Spec branch `define-mobile-onboarding` · Provisional feature `013-mobile-wallet-handoffs`

[Planning review](../../requirements/mobile-speckit-planning.md) · [Handoff](spec.md) · [OpenSpec design](../../openspec/changes/define-mobile-wallet-handoffs/design.md) · [Coverage](../../openspec/changes/define-mobile-wallet-handoffs/coverage.md) · [Acceptance](acceptance.md)

[Plan](plan.md) · [Research](research.md) · [Data model](data-model.md) · [Interaction contracts](contracts/interactions.md) · [Quickstart](quickstart.md)

## Summary

Keep the personal passkey route and the enrolled agent operation independent. For X01 the wallet checks one account, confirms linking separately and returns a ceremony only through the verified platform. For X02 openPass admits a single enrolled operation after matching both authorities.

The passkey path needs the holder and selected login. The agent path also needs a live grant, policy, reviewer and independent broker decision.

**Approved clarifications · 2026-12-28** · [A01](../../requirements/mobile-speckit-convergence.md#a01) · [A10](../../requirements/mobile-speckit-convergence.md#a10) · [A11](../../requirements/mobile-speckit-convergence.md#a11) · [Planned checks](quickstart.md#approved-clarification-checks)

## Technical Context

- **Platform and language** · Android and the shared mobile web vault. Reference baseline uses TypeScript 7.0.2 on Node 24.21 or later within 24.x, browser modules and a Java Android client. Qualify native and browser behavior separately.
- **Primary dependencies** · Existing human vault services, local protected UI and the authorities in [Research](research.md#evidence-and-dependencies).
- **Storage** · Reuse the SQLite service boundary for authorized metadata and protected records. Keep private inputs out of navigation, telemetry and receipts. Respect [record lifetimes](data-model.md).
- **Testing** · Node contract checks and disposable Playwright flows, then targeted Android checks where supported. Browser simulation cannot qualify device behavior. Apple support remains deferred.
- **Performance and limits** · Limit an eligible inventory result to 60 seconds or less. Consume a ceremony once. Record at most one dispatch per exact admitted operation. Do not retry on an uncertain result.
- **Scope** · 2 workflows, 2 requirements and 27 scenarios. The 34 original previews include 2 reused routes. Original tiers comprise 17 MVP, 17 Beta.

## Constitution Check

Apply the assembly’s draft constitution 0.1.0 to this design. These are document checks. This review does not qualify a runtime, connector or release.

| Principle | Before research | After design |
| --- | --- | --- |
| I · Explicit authority | Identify actor, destination, operation and active scope. | Leave standalone password use available by explicit choice. A wallet match cannot sign in, and a wallet decision alone cannot admit an agent. Refuse mismatches before credential retrieval or upstream contact. |
| II · Managed custody | Keep protected data with its owner. | The model separates protected values from navigation and sanitized outcomes. |
| III · Restricted operation | Identify the maximum permitted effect. | Only a separately enrolled fixed operation may reach the broker. Both decisions must match. |
| IV · Durable evidence | Treat a missing reply as unknown. | Match one admission to one bounded outcome. Reconcile a missing result before any new effect. |
| V · Reproducible validation | Require disposable cases and observable outcomes. | The quickstart pairs each story with a measurable result and linked acceptance examples. |

No governance exception is proposed. A change to authority, custody or a governed contract requires separate review before delivery.

## Project Structure

### Documentation

This feature stays in `specs/013-mobile-wallet-handoffs/`. Phase 0 records [decisions and dependency evidence](research.md). Phase 1 defines the [logical records](data-model.md), [interaction contracts](contracts/interactions.md) and [validation guide](quickstart.md). The [approved specification](spec.md) and [acceptance map](acceptance.md) control behavior.

### Source boundaries

Use `src/human-vault/wallet-lookup.ts`, `wallet-passkeys.ts` and `web/wallet-reference.mjs` in the human vault tree for X01. Preserve separate broker policy, custody, storage and connector boundaries in `src/policy/`, `src/custody/`, `src/storage/` and `src/connector/` for X02.

Keep implementation and tests in the code leg. These paths identify proposed owners only. No source change, feature branch, delivery task list or rollout is authorized.

## Review sequence

**Inputs** · [004-mobile-onboarding](../004-mobile-onboarding/plan.md) · [005-mobile-vault-items](../005-mobile-vault-items/plan.md) · [009-mobile-account-controls](../009-mobile-account-controls/plan.md) · openWallet `026-mobile-wallet-workflows` · openWallet `027-mobile-agent-management` · openWallet `028-mobile-agent-protection` · openWallet `029-mobile-agent-oversight`.

**Wave two** · [W2-23](../../openspec/changes/define-mobile-wallet-handoffs/design.md#w2-23-verified-passkey-handoff) · [W2-24](../../openspec/changes/define-mobile-wallet-handoffs/design.md#w2-24-independent-agent-sign-in-decisions)

| Story | Proposed interaction boundaries | Planned evidence |
| --- | --- | --- |
| 1. Check before linking a passkey | [FR-001](contracts/interactions.md#fr-001) | [SC-001](quickstart.md#1-check-before-linking-a-passkey) |
| 2. Return only to the original requester | [FR-001](contracts/interactions.md#fr-001) | [SC-002](quickstart.md#2-return-only-to-the-original-requester) |
| 3. Authorize a single enrolled agent operation | [FR-002](contracts/interactions.md#fr-002) | [SC-003](quickstart.md#3-authorize-a-single-enrolled-agent-operation) |
| 4. Account for a revocation in flight | [FR-002](contracts/interactions.md#fr-002) | [SC-004](quickstart.md#4-account-for-a-revocation-in-flight) |

## Proposed delivery sequence

1. Enable X01 only for an opted-in authenticated connection. Compare the exact origin, account, relying party and selected revision before separate lookup, link and platform ceremony decisions.
2. For X02 verify both exact approvals against current enrollment before retrieval. Persist admission before dispatch. Correlate one bounded response with the original task even if authority later ends.

### If a dependency fails

Withhold an unsupported agent action. Keep local unlink and ordinary password use independent. An unavailable wallet cannot create a fallback session or trigger silent submission.
