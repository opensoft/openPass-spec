# 004 · Find the right account and vault

**openPass · Beta 01 · Design approved by Brett · Delivery deferred · 2026-12-29**

[Joint decisions](../../requirements/mobile-deferred-beta.md#decisions) · [OpenSpec design](../../openspec/changes/define-mobile-onboarding/design.md#deferred-beta-review) · [Requirements](spec.md) · [Plan](plan.md) · [Acceptance](acceptance.md) · [Tasks](tasks.md) · [Scope](delivery-scope.md)

Only a verified return can open work access. Keep Personal setup independent and make the offline menu informational until a separate opt-in.

**Predecessors** · Independent start

Start with no prerequisite feature. An organization may require its own sign-in. Check the selected account again on every return. P02.16 hands control to 010 without preparing local data.

**What stays separate.** The same P02.16 surface appears again at step 07 under P34-01. This step covers only M09-09 menu behavior. Do not credit enrollment here.

## Screen index

6 deferred combinations · 6 scenarios · 3 source previews. Each review uses fictional inputs. Brett approved the suggested labels and expected outcomes for design and specification only. Every client remains outside delivery for these rows.

| Preview | Suggested label | Rows | Destination |
| --- | --- | ---: | --- |
| [P01.4 · Work SSO](#screen-p014) | Continue with your organization | 3 | P01.4 · openPass |
| [P02.8 · Add vault](#screen-p028) | Add a vault | 2 | P02.8 · openPass |
| [P02.16 · Offline mode](#screen-p0216) | View offline options | 1 | P34.1 · openPass |

## How to read the checks

The combination ID links to the adopted scenario and its trigger. Apply the stated outcome on this screen only. The task order in each row is rule, view, flow, then feature close. A second criterion indicates an additional check. It adds no scenario. See the [row register](../../requirements/mobile-deferred-beta.csv) for exact source lines and return owners.

**When interrupted.** Require a discoverable verified domain, a supported identity provider and an authoritative directory. Until the relevant source is available, retain the permitted Personal route and withhold work or new-vault actions. Return focus to the initiating control or a safe heading. Announce changes once in text, without reading protected values. On lost authority, redact the view and discard stale consent. Check the original operation before any retry.

### Screen P01.4

**Work SSO** · Suggested label “Continue with your organization”

Cancel abandons the pending transaction. A retry starts a fresh one. A domain suggestion cannot grant membership.

| Combination and visual | Observable result for this screen | Story and checks | Tasks |
| --- | --- | --- | --- |
| [004-US1-M04-04-P01.4](../../openspec/changes/define-mobile-onboarding/specs/mobile-onboarding/spec.md#scenario-m04-04-follow-the-organization-route) · [View](../../requirements/mobile-design-catalog.md#04-set-up-your-sign-in-method) | Show the exact discovered organization and configured sign-in beside “Use another email”. Require the matching issuer and subject on return. | US1 · SC-001 · [FR-004](../../specs/004-mobile-onboarding/contracts/interactions.md#fr-004) | T008 · T007 · T014 · T022 |
| [004-US1-M04-05-P01.4](../../openspec/changes/define-mobile-onboarding/specs/mobile-onboarding/spec.md#scenario-m04-05-handle-provider-failure) · [View](../../requirements/mobile-design-catalog.md#04-set-up-your-sign-in-method) | Distinguish an unreachable provider from denied membership. Offer retry or another address without bypassing a required provider or linking by email. | US1 · SC-001 · [FR-004](../../specs/004-mobile-onboarding/contracts/interactions.md#fr-004) | T008 · T007 · T014 · T022 |
| [004-US1-M04-07-P01.4](../../openspec/changes/define-mobile-onboarding/specs/mobile-onboarding/spec.md#scenario-m04-07-require-a-bound-work-identity) · [View](../../requirements/mobile-design-catalog.md#04-set-up-your-sign-in-method) | Reject a wrong tenant, expired request or missing active membership. Offer a separate join request only when policy permits it. | US1 · SC-001 · [FR-004](../../specs/004-mobile-onboarding/contracts/interactions.md#fr-004) | T008 · T007 · T014 · T022 |

[Screen index](#screen-index)

### Screen P02.8

**Add vault** · Suggested label “Add a vault”

An unavailable directory leaves creation disabled. Check the original request after an interrupted save.

| Combination and visual | Observable result for this screen | Story and checks | Tasks |
| --- | --- | --- | --- |
| [004-US2-M09-07-P02.8](../../openspec/changes/define-mobile-onboarding/specs/mobile-vault-directory/spec.md#scenario-m09-07-add-personal-once) · [View](../../requirements/mobile-design-catalog.md#09-my-vaults) | Offer the original Personal setup only after confirmed absence. Show “Already added” on presence. Cancel creates nothing. | US2 · SC-002 · [FR-010](../../specs/004-mobile-onboarding/contracts/interactions.md#fr-010) | T016 · T017 · T018 · T022 |
| [004-US2-M09-08-P02.8](../../openspec/changes/define-mobile-onboarding/specs/mobile-vault-directory/spec.md#scenario-m09-08-group-entries-without-granting-access) · [View](../../requirements/mobile-design-catalog.md#09-my-vaults) | Group companies and organizations separately. Show at most one Personal and one Family. Hide empty groups and keep sample rows inert. | US2 · SC-002 · [FR-010](../../specs/004-mobile-onboarding/contracts/interactions.md#fr-010) | T016 · T017 · T018 · T022 |

[Screen index](#screen-index)

### Screen P02.16

**Offline mode** · Suggested label “View offline options”

Return to the selected vault with its authorization unchanged. Opening this route cannot download records.

**Return.** P02.16 → P34.1 · openPass · 010/US3 · Beta. Recheck at step 07. The source remains deferred Beta.

| Combination and visual | Observable result for this screen | Story and checks | Tasks |
| --- | --- | --- | --- |
| [004-US2-M09-09-P02.16](../../openspec/changes/define-mobile-onboarding/specs/mobile-vault-directory/spec.md#scenario-m09-09-open-account-navigation) · [View](../../requirements/mobile-design-catalog.md#09-my-vaults) | Place Offline Mode between Vaults and Account in the named account menu. Preserve the signed-in name, Sign out, Help and version. | US2 · SC-002 · [FR-010](../../specs/004-mobile-onboarding/contracts/interactions.md#fr-010) | T016 · T017 · T018 · T022 |

[Screen index](#screen-index)
