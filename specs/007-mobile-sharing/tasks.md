---
description: "Proposed implementation tasks for 007-mobile-sharing"
---

# Tasks — Share a login or a vault

**openPass · 007-mobile-sharing · P17–P20 · 04 of 14**

**Task list approved by Brett** · 2026-12-28 · Design and specification only. Every checkbox is future work.

[Combined review](../../requirements/mobile-speckit-tasks.md) · [Specification](spec.md) · [Plan](plan.md) · [Research](research.md) · [Data model](data-model.md) · [Interaction contracts](contracts/interactions.md) · [Quickstart](quickstart.md) · [Acceptance](acceptance.md)

## Scope and conventions

**Prerequisites** · [004-mobile-onboarding](../004-mobile-onboarding/tasks.md) · [005-mobile-vault-items](../005-mobile-vault-items/tasks.md). See [dependency evidence](research.md#evidence-and-dependencies) for handling unavailable inputs.

Target the Node 24 and TypeScript vault baseline in [Research](research.md#evidence-and-dependencies). Reconcile the named modules with the selected delivery checkout first. Use isolated fixtures for browser and service checks. A native build and simulated browser flow cannot establish physical Android behavior.

Paths in each task are relative to the future code leg. New paths and checks are proposed. Include the named behavioral checks with the change, using disposable inputs and the linked expected outcomes. A missing check, skipped case or unavailable dependency leaves the corresponding evidence open. No verification command below runs during document review.

Each task has a local ID, an optional parallel marker `[P]`, a story label where applicable and a build tier. `[O]` covers new interfaces, security or cross-module decisions. `[S]` covers bounded work under an existing contract. New interfaces and protected data handling in this set require the higher tier. Read a case range inclusively in the [acceptance map](acceptance.md). All conditions in the linked OpenSpec scenario apply.

[R06](../../requirements/mobile-speckit-readiness.md#r06) · Follow the [shared file order](../../requirements/mobile-speckit-readiness.md#file-ownership). Only the declared within-story pairs may overlap. Record each scenario and applicable branch separately with feature, task, revision, expected and observed disposition, and missing evidence. Keep blocked, skipped and unknown outcomes distinct. Use redacted disposable fixtures.

## Phase 1 — Setup

Establish the [research decisions](research.md#decisions) against the [proposed sequence](plan.md#proposed-delivery-sequence).

- [ ] T001 [O] Separate Personal links, destination copies and shared-vault memberships in request scope. Supply disposable issuer, tenant, recipient and authoritative event-order fixtures. — files: `src/human-vault/mobile/sharing/share-context.ts`, `tests/acceptance/mobile/sharing/setup.test.ts` — verify: `node --test tests/acceptance/mobile/sharing/setup.test.ts`

## Phase 2 — Foundational prerequisites

Complete this phase before any story.

- [ ] T002 [O] Resolve link, delivery, save and grant results by their original scope and operation. Bind status reads to the permitted party. Race two responses and reject both cross-recipient disclosure and repeated charging. — files: `src/human-vault/mobile/sharing/share-status.ts`, `src/human-vault/item-links.ts`, `tests/acceptance/mobile/sharing/foundation.test.ts` — verify: `node --test tests/acceptance/mobile/sharing/foundation.test.ts`

**Checkpoint** · Stop new deliveries while ordering is unavailable. Maintain revocations and any write pause. Reconcile copies and resume only the unfinished rotation step.

## Phase 3 — User Story 1 · Close exactly one shared link (P1)

**Goal** · A sender wants to stop future views without disturbing another link to the same person.

**Independent test** · Use two fictional links to one account. Drop the revocation reply and compare Sent, Expiring and the last view.

[FR-001](contracts/interactions.md#fr-001) · [FR-002](contracts/interactions.md#fr-002) · [SC-001](quickstart.md#1-close-exactly-one-shared-link) · 21 primary cases

- [ ] T003 [US1] [O] Implement the Personal link record and validate its transitions. Reverse the order of final delivery and revocation and check the documented outcome. Bind the following fields to [data-model.md](data-model.md#personal-link) · [Personal link.link ID](data-model.md#personal-link), [Personal link.source revision](data-model.md#personal-link), [Personal link.permitted fields](data-model.md#personal-link), [Personal link.recipient](data-model.md#personal-link), [Personal link.expiry](data-model.md#personal-link), [Personal link.views left](data-model.md#personal-link), [Personal link.closure time](data-model.md#personal-link). — files: `src/human-vault/mobile/sharing/personal-link.ts`, `tests/acceptance/mobile/sharing/us1-records.test.ts` — verify: `node --test tests/acceptance/mobile/sharing/us1-records.test.ts`
- [ ] T004 [P] [US1] [O] Create one bounded snapshot from a permitted active Personal login. Check recipient, issuer and tenant, limit the selected fields and reconcile an uncertain issue without creating a second link. [FR-002](contracts/interactions.md#fr-002) · P18-01–P18-02, P18-05–P18-07. — files: `src/human-vault/item-links.ts`, `tests/acceptance/mobile/sharing/us1-rules.test.ts` — verify: `node --test tests/acceptance/mobile/sharing/us1-rules.test.ts`
- [ ] T005 [P] [US1] [O] Separate Sent, Received, Expiring and history views. Name the selected recipient, snapshot, remaining views and exact consequence of closing this link. Distinguish checking delivery from a confirmed closure. — files: `src/human-vault/web/item-link-controls.mjs`, `tests/browser/mobile/sharing/us1-view.mjs` — verify: `node --test tests/browser/mobile/sharing/us1-view.mjs`
- [ ] T006 [US1] [O] Serialize use of the last view against revocation. Require a complete link, named account and explicit delivery choice. Preserve the confirmed ordering and make status reads non-consuming. [FR-002](contracts/interactions.md#fr-002) · P18-03–P18-04, P18-08–P18-11. — files: `src/human-vault/item-links.ts`, `src/human-vault/store.ts`, `tests/acceptance/mobile/sharing/us1-rules.test.ts` — verify: `node --test tests/acceptance/mobile/sharing/us1-rules.test.ts`
- [ ] T007 [US1] [O] Project each relationship and invitation into authorized lists from a single current status. Resolve one selected closure, handle interrupted status refresh and update all matching views. [FR-001](contracts/interactions.md#fr-001) · P17-01–P17-10. — files: `src/human-vault/mobile/sharing/sharing-center.ts`, `tests/acceptance/mobile/sharing/us1-rules.test.ts` — verify: `node --test tests/acceptance/mobile/sharing/us1-rules.test.ts`
- [ ] T008 [US1] [O] Wire the same link identity through creation, history, status and revocation. Reverse the order of final delivery and closure with two links to the same login and confirm only one link changes. Bind the handlers and register only required web assets. — files: `src/human-vault/server.ts`, `src/human-vault/web/item-link-page.mjs`, `src/human-vault/web/vault.mjs`, `tests/browser/mobile/sharing/us1-flow.mjs` — verify: `node --test tests/browser/mobile/sharing/us1-flow.mjs`

**Checkpoint** · The last available view is delivered at most once. Revoking one link changes zero other links. Compare [P17-10](../../openspec/changes/define-mobile-sharing/specs/mobile-sharing/spec.md#scenario-p17-10-reconcile-link-status-across-lists) and [P18-11](../../openspec/changes/define-mobile-sharing/specs/mobile-sharing/spec.md#scenario-p18-11-order-the-last-view-against-revocation).

## Phase 4 — User Story 2 · Save an allowed copy deliberately (P2)

**Goal** · A recipient wants to choose whether to view or keep a copy and where it belongs.

**Independent test** · Use a permitted share and a locked destination. Compare cancellation before saving with an interrupted confirmed save.

[FR-003](contracts/interactions.md#fr-003) · [SC-002](quickstart.md#2-save-an-allowed-copy-deliberately) · 11 primary cases

- [ ] T009 [US2] [O] Implement the Independent copy record and validate its transitions. Lose the destination reply at link closure and check the documented outcome. Bind the following fields to [data-model.md](data-model.md#independent-copy) · [Independent copy.delivery reference](data-model.md#independent-copy), [Independent copy.save operation](data-model.md#independent-copy), [Independent copy.save outcome](data-model.md#independent-copy), [Independent copy.chosen vault](data-model.md#independent-copy), [Independent copy.destination item ID](data-model.md#independent-copy). — files: `src/human-vault/mobile/sharing/independent-copy.ts`, `tests/acceptance/mobile/sharing/us2-records.test.ts` — verify: `node --test tests/acceptance/mobile/sharing/us2-records.test.ts`
- [ ] T010 [P] [US2] [O] Check the intended account before identifying private data. Distinguish review from use, enforce eligibility at delivery and discard an expired or abandoned view. [FR-003](contracts/interactions.md#fr-003) · P19-01, P19-04–P19-06, P19-10. — files: `src/human-vault/item-links.ts`, `src/human-vault/mobile/sharing/recipient-review.ts`, `tests/acceptance/mobile/sharing/us2-rules.test.ts` — verify: `node --test tests/acceptance/mobile/sharing/us2-rules.test.ts`
- [ ] T011 [P] [US2] [O] Display scope and conditions before spending a view. Offer a separate destination unlock, duplicate comparison and final copy confirmation. Restore the caller on cancellation. — files: `src/human-vault/web/receive-item.mjs`, `tests/browser/mobile/sharing/us2-view.mjs` — verify: `node --test tests/browser/mobile/sharing/us2-view.mjs`
- [ ] T012 [US2] [O] Bind the selected vault and duplicate resolution to one save operation. Preserve a committed copy independently and discard uncommitted content when authority ends. Require a reviewed item and revision for updates. Link the destination only after a confirmed creation or update. Resolve a lost reply without rereading a closed share. [FR-003](contracts/interactions.md#fr-003) · P19-02–P19-03, P19-07–P19-09, P19-11. — files: `src/human-vault/mobile/sharing/copy-receipt.ts`, `src/human-vault/store.ts`, `tests/acceptance/mobile/sharing/us2-rules.test.ts` — verify: `node --test tests/acceptance/mobile/sharing/us2-rules.test.ts`
- [ ] T013 [US2] [O] Follow one received link into a separately unlocked vault. Close the link during save and resolve the original receipt without another disclosure or a second copy. Bind the handlers and register only required web assets. — files: `src/human-vault/web/item-link-page.mjs`, `src/human-vault/web/vault-picker.mjs`, `src/human-vault/server.ts`, `tests/browser/mobile/sharing/us2-flow.mjs` — verify: `node --test tests/browser/mobile/sharing/us2-flow.mjs`

**Checkpoint** · The same receipt accounts for at most one saved item. Reconciliation consumes no additional view. Compare [P19-02](../../openspec/changes/define-mobile-sharing/specs/mobile-sharing/spec.md#scenario-p19-02-save-to-a-vault) and [P19-11](../../openspec/changes/define-mobile-sharing/specs/mobile-sharing/spec.md#scenario-p19-11-settle-a-copy-at-closure).

## Phase 5 — User Story 3 · Change a shared vault role safely (P3)

**Goal** · A vault owner wants to understand which access remains before removing someone.

**Independent test** · Compare two access paths, then remove the final path for a member who held the key. Interrupt rotation.

[FR-004](contracts/interactions.md#fr-004) · [SC-003](quickstart.md#3-change-a-shared-vault-role-safely) · 15 primary cases

- [ ] T014 [US3] [O] Implement the Vault membership record and validate its transitions. Remove one of two effective paths for a member and check the documented outcome. Bind the following fields to [data-model.md](data-model.md#vault-membership) · [Vault membership.vault ID](data-model.md#vault-membership), [Vault membership.subject](data-model.md#vault-membership), [Vault membership.direct and group paths](data-model.md#vault-membership), [Vault membership.restrictions](data-model.md#vault-membership), [Vault membership.role](data-model.md#vault-membership), [Vault membership.grant revision](data-model.md#vault-membership). — files: `src/human-vault/mobile/sharing/vault-membership.ts`, `tests/acceptance/mobile/sharing/us3-records.test.ts` — verify: `node --test tests/acceptance/mobile/sharing/us3-records.test.ts`
- [ ] T015 [US3] [O] Implement the Rotation record and validate its transitions. Change the roster during an interrupted key update and check the documented outcome. Bind the following fields to [data-model.md](data-model.md#rotation) · [Rotation.vault ID](data-model.md#rotation), [Rotation.affected key version](data-model.md#rotation), [Rotation.retained members](data-model.md#rotation), [Rotation.item coverage](data-model.md#rotation), [Rotation.confirmation](data-model.md#rotation). — files: `src/human-vault/mobile/sharing/rotation.ts`, `tests/acceptance/mobile/sharing/us3-records.test.ts` — verify: `node --test tests/acceptance/mobile/sharing/us3-records.test.ts`
- [ ] T016 [P] [US3] [O] Create an empty shared vault, bind invitations to an eligible recipient and recheck role, expiry and guest scope on issue, acceptance and use. Reconcile cancellation against acceptance. [FR-004](contracts/interactions.md#fr-004) · P20-01, P20-04–P20-09. — files: `src/human-vault/shared-vaults.ts`, `tests/acceptance/mobile/sharing/us3-rules.test.ts` — verify: `node --test tests/acceptance/mobile/sharing/us3-rules.test.ts`
- [ ] T017 [P] [US3] [O] Show a single roster entry per member. Compare direct and inherited paths, default role, guest limits, invitation deadline and separate denial, rotation and write states. — files: `src/human-vault/web/shared-page.mjs`, `tests/browser/mobile/sharing/us3-view.mjs` — verify: `node --test tests/browser/mobile/sharing/us3-view.mjs`
- [ ] T018 [US3] [O] Require the vault owner for grant changes. Compare all independent paths, policy restrictions and current versions before accepting a preview. Preserve surviving access on the receipt. [FR-004](contracts/interactions.md#fr-004) · P20-02, P20-10–P20-11, P20-14–P20-15. — files: `src/human-vault/shared-vaults.ts`, `src/human-vault/mobile/sharing/grant-preview.ts`, `tests/acceptance/mobile/sharing/us3-rules.test.ts` — verify: `node --test tests/acceptance/mobile/sharing/us3-rules.test.ts`
- [ ] T019 [US3] [O] Deny the removed identity on loss of the final path. Keep writes paused until fresh protection covers retained items and only current members receive required access. Recheck the roster before resuming. [FR-004](contracts/interactions.md#fr-004) · P20-03, P20-12–P20-13. — files: `src/human-vault/shared-vaults.ts`, `src/human-vault/rotation.ts`, `tests/acceptance/mobile/sharing/us3-rules.test.ts` — verify: `node --test tests/acceptance/mobile/sharing/us3-rules.test.ts`
- [ ] T020 [US3] [O] Connect owner actions and verified recipient decisions. Remove an inherited path while retaining a direct grant, then interrupt final-access rotation and allow only the unfinished step to resume. Bind the handlers and register only required web assets. — files: `src/human-vault/server.ts`, `src/human-vault/web/vault-picker.mjs`, `src/human-vault/web/vault.mjs`, `tests/browser/mobile/sharing/us3-flow.mjs` — verify: `node --test tests/browser/mobile/sharing/us3-flow.mjs`

**Checkpoint** · Zero new writes succeed during a required rotation. Surviving authorized paths remain visible in the role comparison. Compare [P20-11](../../openspec/changes/define-mobile-sharing/specs/mobile-sharing/spec.md#scenario-p20-11-distinguish-direct-and-group-access) and [P20-13](../../openspec/changes/define-mobile-sharing/specs/mobile-sharing/spec.md#scenario-p20-13-complete-rotation-before-resuming-writes).

## Phase 6 — Polish and cross-cutting concerns

- [ ] T021 [O] Unify accessibility, redaction and return behavior for received links, role receipts and rotation notices. On identity change clear pending views and ensure a sender cannot see a recipient’s inventory. — files: `src/human-vault/web/item-link-page.mjs`, `src/human-vault/web/shared-page.mjs`, `src/human-vault/web/vault-lock.mjs`, `tests/browser/mobile/sharing/finish.mjs` — verify: `npm run typecheck && node --test tests/acceptance/mobile/sharing/*.test.ts tests/browser/mobile/sharing/*.mjs`

Use the [fictional walkthrough](quickstart.md#fictional-walkthrough) for the combined result. Keep client, version, actual observation and blocked cases separate. Record no sensitive values.

## Dependencies and execution order

Follow the phases in order for delivery. The table identifies the minimum story inputs for an isolated exercise. A fixture may supply those inputs during independent validation. Finish all stories before the last phase.

| Story | Inputs after setup | Task range | Parallel example |
| --- | --- | --- | --- |
| US1 · P1 | Foundation only | T003–T008 | After T003, pair T004 with T005. |
| US2 · P2 | US1 | T009–T013 | After T009, pair T010 with T011. |
| US3 · P3 | Foundation only | T014–T020 | After T015, pair T016 with T017. |

The first behavior change and the isolated view in each pair use the same approved interaction contract. Build the view with simulated responses. Join both before the next step. Keep tasks sharing a file serial, including changes from other features.

## Acceptance coverage

Each case below has one primary behavior task. The story’s integration task checks the observable result through the caller. Model and view work support the same cases.

| Task | Story | Checks | Adopted scenarios |
| --- | --- | ---: | --- |
| T004 | US1 | 5 | [P18-01](../../openspec/changes/define-mobile-sharing/specs/mobile-sharing/spec.md#scenario-p18-01-review-scope) · [P18-02](../../openspec/changes/define-mobile-sharing/specs/mobile-sharing/spec.md#scenario-p18-02-open-a-verified-share) · [P18-05](../../openspec/changes/define-mobile-sharing/specs/mobile-sharing/spec.md#scenario-p18-05-limit-the-shared-snapshot) · [P18-06](../../openspec/changes/define-mobile-sharing/specs/mobile-sharing/spec.md#scenario-p18-06-review-access-limits) · [P18-07](../../openspec/changes/define-mobile-sharing/specs/mobile-sharing/spec.md#scenario-p18-07-recover-an-interrupted-issue) |
| T006 | US1 | 6 | [P18-03](../../openspec/changes/define-mobile-sharing/specs/mobile-sharing/spec.md#scenario-p18-03-enforce-the-limit) · [P18-04](../../openspec/changes/define-mobile-sharing/specs/mobile-sharing/spec.md#scenario-p18-04-end-access) · [P18-08](../../openspec/changes/define-mobile-sharing/specs/mobile-sharing/spec.md#scenario-p18-08-deliver-one-authorized-view) · [P18-09](../../openspec/changes/define-mobile-sharing/specs/mobile-sharing/spec.md#scenario-p18-09-read-status-without-delivery) · [P18-10](../../openspec/changes/define-mobile-sharing/specs/mobile-sharing/spec.md#scenario-p18-10-confirm-the-end-of-access) · [P18-11](../../openspec/changes/define-mobile-sharing/specs/mobile-sharing/spec.md#scenario-p18-11-order-the-last-view-against-revocation) |
| T007 | US1 | 10 | [P17-01](../../openspec/changes/define-mobile-sharing/specs/mobile-sharing/spec.md#scenario-p17-01-find-expiring-access) · [P17-02](../../openspec/changes/define-mobile-sharing/specs/mobile-sharing/spec.md#scenario-p17-02-revoke-from-the-center) · [P17-03](../../openspec/changes/define-mobile-sharing/specs/mobile-sharing/spec.md#scenario-p17-03-follow-an-invitation) · [P17-04](../../openspec/changes/define-mobile-sharing/specs/mobile-sharing/spec.md#scenario-p17-04-identify-the-sharing-relationship) · [P17-05](../../openspec/changes/define-mobile-sharing/specs/mobile-sharing/spec.md#scenario-p17-05-locate-the-affected-recipient) · [P17-06](../../openspec/changes/define-mobile-sharing/specs/mobile-sharing/spec.md#scenario-p17-06-revoke-only-the-selected-link) · [P17-07](../../openspec/changes/define-mobile-sharing/specs/mobile-sharing/spec.md#scenario-p17-07-open-a-received-invitation-deliberately) · [P17-08](../../openspec/changes/define-mobile-sharing/specs/mobile-sharing/spec.md#scenario-p17-08-manage-a-pending-invitation) · [P17-09](../../openspec/changes/define-mobile-sharing/specs/mobile-sharing/spec.md#scenario-p17-09-review-sharing-history-privately) · [P17-10](../../openspec/changes/define-mobile-sharing/specs/mobile-sharing/spec.md#scenario-p17-10-reconcile-link-status-across-lists) |
| T010 | US2 | 5 | [P19-01](../../openspec/changes/define-mobile-sharing/specs/mobile-sharing/spec.md#scenario-p19-01-review-before-viewing) · [P19-04](../../openspec/changes/define-mobile-sharing/specs/mobile-sharing/spec.md#scenario-p19-04-reject-unavailable-shares) · [P19-05](../../openspec/changes/define-mobile-sharing/specs/mobile-sharing/spec.md#scenario-p19-05-check-the-intended-recipient) · [P19-06](../../openspec/changes/define-mobile-sharing/specs/mobile-sharing/spec.md#scenario-p19-06-decide-whether-to-use-a-view) · [P19-10](../../openspec/changes/define-mobile-sharing/specs/mobile-sharing/spec.md#scenario-p19-10-handle-loss-of-authority) |
| T012 | US2 | 6 | [P19-02](../../openspec/changes/define-mobile-sharing/specs/mobile-sharing/spec.md#scenario-p19-02-save-to-a-vault) · [P19-03](../../openspec/changes/define-mobile-sharing/specs/mobile-sharing/spec.md#scenario-p19-03-handle-duplicates) · [P19-07](../../openspec/changes/define-mobile-sharing/specs/mobile-sharing/spec.md#scenario-p19-07-unlock-a-destination-separately) · [P19-08](../../openspec/changes/define-mobile-sharing/specs/mobile-sharing/spec.md#scenario-p19-08-resolve-a-possible-duplicate) · [P19-09](../../openspec/changes/define-mobile-sharing/specs/mobile-sharing/spec.md#scenario-p19-09-confirm-the-independent-copy) · [P19-11](../../openspec/changes/define-mobile-sharing/specs/mobile-sharing/spec.md#scenario-p19-11-settle-a-copy-at-closure) |
| T016 | US3 | 7 | [P20-01](../../openspec/changes/define-mobile-sharing/specs/mobile-sharing/spec.md#scenario-p20-01-create-and-invite) · [P20-04](../../openspec/changes/define-mobile-sharing/specs/mobile-sharing/spec.md#scenario-p20-04-create-an-empty-shared-vault) · [P20-05](../../openspec/changes/define-mobile-sharing/specs/mobile-sharing/spec.md#scenario-p20-05-choose-an-eligible-recipient-and-role) · [P20-06](../../openspec/changes/define-mobile-sharing/specs/mobile-sharing/spec.md#scenario-p20-06-apply-guest-limits-at-each-decision) · [P20-07](../../openspec/changes/define-mobile-sharing/specs/mobile-sharing/spec.md#scenario-p20-07-confirm-an-invitation-with-an-acceptance-deadline) · [P20-08](../../openspec/changes/define-mobile-sharing/specs/mobile-sharing/spec.md#scenario-p20-08-manage-pending-invitations) · [P20-09](../../openspec/changes/define-mobile-sharing/specs/mobile-sharing/spec.md#scenario-p20-09-accept-with-the-invited-identity) |
| T018 | US3 | 5 | [P20-02](../../openspec/changes/define-mobile-sharing/specs/mobile-sharing/spec.md#scenario-p20-02-review-effective-permissions) · [P20-10](../../openspec/changes/define-mobile-sharing/specs/mobile-sharing/spec.md#scenario-p20-10-review-a-direct-permission-change) · [P20-11](../../openspec/changes/define-mobile-sharing/specs/mobile-sharing/spec.md#scenario-p20-11-distinguish-direct-and-group-access) · [P20-14](../../openspec/changes/define-mobile-sharing/specs/mobile-sharing/spec.md#scenario-p20-14-recover-from-uncertainty-without-duplicate-changes) · [P20-15](../../openspec/changes/define-mobile-sharing/specs/mobile-sharing/spec.md#scenario-p20-15-communicate-roles-and-outcomes-privately) |
| T019 | US3 | 3 | [P20-03](../../openspec/changes/define-mobile-sharing/specs/mobile-sharing/spec.md#scenario-p20-03-remove-a-key-holder) · [P20-12](../../openspec/changes/define-mobile-sharing/specs/mobile-sharing/spec.md#scenario-p20-12-revoke-the-last-access-path) · [P20-13](../../openspec/changes/define-mobile-sharing/specs/mobile-sharing/spec.md#scenario-p20-13-complete-rotation-before-resuming-writes) |

**Return paths** · [Recheck the 3 reused routes](contracts/interactions.md#return-routes) under current permissions before accepting a returned result.

## Implementation strategy

P38 supplies later group changes. Without current membership and grant evidence, withhold changes to effective access. Neither a household nor a company role alone unlocks this vault.

**Suggested first increment** · After setup and foundation, finish US1 through T008 and independently demonstrate its checkpoint. Then add one story at a time and repeat the earlier checks. This order leaves the original [release tiers](../../openspec/changes/define-mobile-sharing/coverage.md) unchanged.

1. Serialize view consumption and link closure against the same link state. Return the existing delivery decision on duplicate status requests.
2. Use a separate destination save identity. For vault access compute grant paths before changing the roster and require a confirmed fresh key distribution when the final path disappears.

Approval of this document covers task scope only. Implementation, product qualification and release each need separate authorization.
