# 012 · Review and fix security findings

**openPass · Step 9 of 14 · Delivery baseline approved by Brett · 2026-12-28 · Design and specification only**

[Combined approval](../../requirements/mobile-delivery-baseline.md) · [Readiness](readiness.md) · [Adopted design](../../openspec/changes/define-mobile-security-fixes/design.md) · [Plan](plan.md) · [Task coverage](tasks.md#acceptance-coverage)

**Predecessors** · [005](../005-mobile-vault-items/delivery-baseline.md), [006](../006-mobile-organization-and-search/delivery-baseline.md), [009](../009-mobile-account-controls/delivery-baseline.md), [010](../010-mobile-access-continuity/delivery-baseline.md)

**Approved decisions** · [B01](../../requirements/mobile-delivery-baseline.md#b01) · [B04](../../requirements/mobile-delivery-baseline.md#b04) · [B06](../../requirements/mobile-delivery-baseline.md#b06)

## Keep guided changes under the owner’s control

S08 drafts include batch password upgrades and site submission by an adapter. P22 ends assistant access before preparation and leaves submission to the owner. Retain the approved mobile boundary. A site advisory can inform review, but it cannot confirm account exposure, authorize a batch or mark a password changed. The pending work and incident history on those branches carry no mobile qualification.

After a site change and an interrupted save, resume only the original eligible encrypted draft on the originating device, within 24 hours of authorization. Expiry leaves the existing login, kit and recovery codes intact. A material correction reopens only affected actions on the same incident. Reuse the private alert identity from 009.

## Comparison sources

`openPass dcdc63b7db1e` · `code c3ac81fc7463` · `spec 448bee7ec0ac`

| Role | Revision | Document and line | Rule |
| --- | --- | --- | --- |
| Spec pin | `openPass-spec@448bee7ec0` | `openspec/changes/expand-openpass-password-manager/specs/password-manager-integrations/spec.md#L21` | Standalone credential health |
| S08 comparison | `openPass-spec@e536d03386` | `openspec/changes/expand-openpass-password-manager/specs/password-manager-integrations/spec.md#L180` | Automatic password upgrades |
| S08 comparison | `openPass-spec@e536d03386` | `openspec/changes/expand-openpass-password-manager/specs/password-manager-integrations/spec.md#L148` | Security incident history |

Line numbers refer to the recorded Git objects. The [reference table](../../requirements/mobile-delivery-baseline.md#reference-revisions) distinguishes pinned material, later proposals and separate branches.

## Acceptance impact

| Case | Review point | Contract | Story | Task |
| --- | --- | --- | --- | --- |
| [P21-26](../../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#scenario-p21-26-hold-a-previously-eligible-report) | Hold a previously eligible report | [FR-001](contracts/interactions.md#fr-001) | US4 | [T022](tasks.md#acceptance-coverage) |
| [P22-20](../../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#scenario-p22-20-separate-navigation-from-the-change) | Separate navigation from the change | [FR-002](contracts/interactions.md#fr-002) | US2 | [T010](tasks.md#acceptance-coverage) |
| [P22-21](../../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#scenario-p22-21-require-website-acceptance-first) | Require website acceptance first | [FR-002](contracts/interactions.md#fr-002) | US2 | [T010](tasks.md#acceptance-coverage) |
| [P22-26](../../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#scenario-p22-26-resume-only-the-original-pending-change) | Resume only the original pending change | [FR-002](contracts/interactions.md#fr-002) | US2 | [T008](tasks.md#acceptance-coverage) |
| [P24-11](../../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#scenario-p24-11-retire-an-expired-replacement) | Retire an expired replacement | [FR-004](contracts/interactions.md#fr-004) | US2 | [T012](tasks.md#acceptance-coverage) |

These examples identify where the comparison matters. The [full case list](../../requirements/mobile-delivery/cases.csv) retains all 99 cases for 012-mobile-security-fixes in their approved stories. All 24 tasks remain open, including the two initial tasks and the final cross-cutting check.

| Story | Scope | Tasks | Cases |
| --- | --- | --- | --- |
| US1 | Count the accounts needing attention | T003–T006 | 12 |
| US2 | Replace one password at a time | T007–T013 | 49 |
| US3 | Distinguish a protection gap from missing information | T014–T018 | 23 |
| US4 | Resume the same incident after a correction | T019–T023 | 15 |

## Planned files

The code pin contains 8 of 27 proposed source paths. The remaining 19 source paths and all 19 test paths are absent. Other mobile features also name 8 of these source paths. The [file list](../../requirements/mobile-delivery/paths.csv) records every task and shared path in order.

| Path | Local tasks | Feature order | Other branches |
| --- | --- | --- | --- |
| `src/human-vault/server.ts` | T006, T013, T018, T023 | 004 → 005 → 006 → 007 → 008 → 009 → 010 → 011 → 012 → 013 | incident, upgrade, employee |
| `src/human-vault/store.ts` | T002 | 004 → 005 → 006 → 007 → 008 → 009 → 010 → 012 | incident, upgrade, employee |
| `src/human-vault/web/password-generator.mjs` | T008 | 005 → 012 | upgrade |
| `src/human-vault/web/vault.mjs` | T006, T013, T018 | 004 → 005 → 006 → 007 → 008 → 009 → 010 → 011 → 012 → 013 | incident, upgrade, employee |

A matching path calls for comparing the eventual file contents before editing. It provides no evidence that a story has shipped or a check has run. Retain the [approved conditions](readiness.md#evidence-from-predecessors) and review any changed input before delivery.
