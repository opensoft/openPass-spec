# 007 · Share a login or a vault

**openPass · 4 of 14 · Readiness design approved by Brett · 2026-12-28**

[Combined decision](../../requirements/mobile-speckit-readiness.md) · [Specification](spec.md) · [Plan](plan.md) · [Tasks](tasks.md) · [Acceptance](acceptance.md) · [Review checklist](checklists/readiness.md)

**Assessment** · Needs 004 and 005. The stories can be reviewed using supplied predecessor evidence. Integration depends on the actual owner results below. Implementation remains deferred.

**Before integration** · A later group change in 011 consumes the same effective permissions. The owner alone changes the vault grant. After final access loss, the required key update and remaining membership must be confirmed before writes resume.

**Approved decisions** · [R01](../../requirements/mobile-speckit-readiness.md#r01) · [R06](../../requirements/mobile-speckit-readiness.md#r06)

**Approved clarifications** · [A05](../../requirements/mobile-speckit-convergence.md#a05)

**Original preview tiers** · 1 MVP · 44 Beta · 1 Future

## First bounded scope

Start with one selected login revision, two independent links and two requests for the final view. Order revocation and delivery by the original link and service result.

Start with T001 and T002, then T003–T008 for US1. Keep T021 as the cross-cutting check after the stories. Use the approved task paths and require a reviewed change for any further revision. The first scope does not promote later tiers.

## Evidence from predecessors

| Required feature | Required input and response to missing evidence |
| --- | --- |
| [004 · Sign in and open Personal](../004-mobile-onboarding/readiness.md) | Verify the intended signed-in recipient and unlocked save destination independently. Stop if the account changes. |
| [005 · Save and use private items](../005-mobile-vault-items/readiness.md) | Select one eligible active Personal login revision and permitted fields. A stale revision requires a fresh share review. |

Separate consuming a link, saving a copy and accepting vault membership. A deliberate update targets one reviewed destination revision. Recheck direct and inherited paths before reporting a full loss.

**If a dependency fails** · Stop new deliveries while ordering is unavailable. Maintain revocations and any write pause. Reconcile copies and resume only the unfinished rotation step.

## Story checkpoints

The two examples per story identify the independent check. The full [acceptance map](tasks.md#acceptance-coverage) remains binding. Only the named pairs have disjoint file scopes within their own story. Each pair waits for its documented predecessor and rejoins before integration.

### US1 · Close exactly one shared link

P1 · T003–T008 · 21 primary cases · [FR-001](contracts/interactions.md#fr-001) · [FR-002](contracts/interactions.md#fr-002)

**Independent check** · Use two fictional links to one account. Drop the revocation reply and compare Sent, Expiring and the last view. [P17-10](../../openspec/changes/define-mobile-sharing/specs/mobile-sharing/spec.md#scenario-p17-10-reconcile-link-status-across-lists) → T007 · [P18-11](../../openspec/changes/define-mobile-sharing/specs/mobile-sharing/spec.md#scenario-p18-11-order-the-last-view-against-revocation) → T006

**SC-001** · The last available view is delivered at most once. Revoking one link changes zero other links.

**Order** · After T003, T004 and T005 may proceed together. Finish with T008.

### US2 · Save an allowed copy deliberately

P2 · T009–T013 · 11 primary cases · [FR-003](contracts/interactions.md#fr-003)

**Independent check** · Use a permitted share and a locked destination. Compare cancellation before saving with an interrupted confirmed save. [P19-02](../../openspec/changes/define-mobile-sharing/specs/mobile-sharing/spec.md#scenario-p19-02-save-to-a-vault) → T012 · [P19-11](../../openspec/changes/define-mobile-sharing/specs/mobile-sharing/spec.md#scenario-p19-11-settle-a-copy-at-closure) → T012

**SC-002** · The same receipt accounts for at most one saved item. Reconciliation consumes no additional view.

**Order** · After T009, T010 and T011 may proceed together. Finish with T013.

### US3 · Change a shared vault role safely

P3 · T014–T020 · 15 primary cases · [FR-004](contracts/interactions.md#fr-004)

**Independent check** · Compare two access paths, then remove the final path for a member who held the key. Interrupt rotation. [P20-11](../../openspec/changes/define-mobile-sharing/specs/mobile-sharing/spec.md#scenario-p20-11-distinguish-direct-and-group-access) → T018 · [P20-13](../../openspec/changes/define-mobile-sharing/specs/mobile-sharing/spec.md#scenario-p20-13-complete-rotation-before-resuming-writes) → T019

**SC-003** · Zero new writes succeed during a required rotation. Surviving authorized paths remain visible in the role comparison.

**Order** · After T015, T016 and T017 may proceed together. Finish with T020.

## Evidence boundary

Retain a redacted link disposition, save outcome and effective role before and after removal. Include the paused-write interval. Never retain link secrets, vault keys or shared values.

The [quickstart](quickstart.md) defines the planned walkthrough. Associate future results with the exact revision, scenario, supported client, expected and observed disposition, and any missing evidence. Separate synthetic checks from platform and physical evidence. A pending reply remains unknown until the original owner resolves it.

## File review

Compared with the local openPass code reference `c3ac81fc7463`. Present means a path exists in that snapshot. Proposed means it is absent there. Neither establishes behavior.

**22 source paths** · 11 present · 11 proposed · 7 shared across features. **15 planned test files** · 4 used by several tasks. No listed test path exists in this reference.

The final selector covers the planned filenames on paper. Preserve the individual checks and separate build requirements. No command was run against product code.

| Code-relative source | Reference | Tasks | Feature order |
| --- | --- | --- | --- |
| `src/human-vault/mobile/sharing/share-context.ts` | Proposed | T001 | 007 |
| `src/human-vault/mobile/sharing/share-status.ts` | Proposed | T002 | 007 |
| `src/human-vault/item-links.ts` | Present | T002, T004, T006, T010 | 007 |
| `src/human-vault/mobile/sharing/personal-link.ts` | Proposed | T003 | 007 |
| `src/human-vault/web/item-link-controls.mjs` | Present | T005 | 007 |
| `src/human-vault/store.ts` | Present | T006, T012 | 004 → 005 → 006 → 007 → 008 → 009 → 010 → 012 |
| `src/human-vault/mobile/sharing/sharing-center.ts` | Proposed | T007 | 007 |
| `src/human-vault/server.ts` | Present | T008, T013, T020 | 004 → 005 → 006 → 007 → 008 → 009 → 010 → 011 → 012 → 013 |
| `src/human-vault/web/item-link-page.mjs` | Present | T008, T013, T021 | 007 |
| `src/human-vault/web/vault.mjs` | Present | T008, T020 | 004 → 005 → 006 → 007 → 008 → 009 → 010 → 011 → 012 → 013 |
| `src/human-vault/mobile/sharing/independent-copy.ts` | Proposed | T009 | 007 |
| `src/human-vault/mobile/sharing/recipient-review.ts` | Proposed | T010 | 007 |
| `src/human-vault/web/receive-item.mjs` | Proposed | T011 | 007 |
| `src/human-vault/mobile/sharing/copy-receipt.ts` | Proposed | T012 | 007 |
| `src/human-vault/web/vault-picker.mjs` | Present | T013, T020 | 004 → 006 → 007 → 008 → 010 |
| `src/human-vault/mobile/sharing/vault-membership.ts` | Proposed | T014 | 007 |
| `src/human-vault/mobile/sharing/rotation.ts` | Proposed | T015 | 007 |
| `src/human-vault/shared-vaults.ts` | Present | T016, T018, T019 | 007 → 011 |
| `src/human-vault/web/shared-page.mjs` | Present | T017, T021 | 007 → 011 |
| `src/human-vault/mobile/sharing/grant-preview.ts` | Proposed | T018 | 007 |
| `src/human-vault/rotation.ts` | Present | T019 | 007 |
| `src/human-vault/web/vault-lock.mjs` | Present | T021 | 004 → 005 → 006 → 007 → 008 → 009 → 010 → 011 → 012 → 013 |

### Planned test ownership

| Approved test path | Tasks | Primary cases |
| --- | --- | --- |
| `tests/acceptance/mobile/sharing/setup.test.ts` | T001 | 0 |
| `tests/acceptance/mobile/sharing/foundation.test.ts` | T002 | 0 |
| `tests/acceptance/mobile/sharing/us1-records.test.ts` | T003 | 0 |
| `tests/acceptance/mobile/sharing/us1-rules.test.ts` | T004, T006, T007 | 21 |
| `tests/browser/mobile/sharing/us1-view.mjs` | T005 | 0 |
| `tests/browser/mobile/sharing/us1-flow.mjs` | T008 | 0 |
| `tests/acceptance/mobile/sharing/us2-records.test.ts` | T009 | 0 |
| `tests/acceptance/mobile/sharing/us2-rules.test.ts` | T010, T012 | 11 |
| `tests/browser/mobile/sharing/us2-view.mjs` | T011 | 0 |
| `tests/browser/mobile/sharing/us2-flow.mjs` | T013 | 0 |
| `tests/acceptance/mobile/sharing/us3-records.test.ts` | T014, T015 | 0 |
| `tests/acceptance/mobile/sharing/us3-rules.test.ts` | T016, T018, T019 | 15 |
| `tests/browser/mobile/sharing/us3-view.mjs` | T017 | 0 |
| `tests/browser/mobile/sharing/us3-flow.mjs` | T020 | 0 |
| `tests/browser/mobile/sharing/finish.mjs` | T021 | 0 |

A zero identifies supporting work such as a record, view or integration check. It does not waive the linked story outcome. The primary case column counts scenario assignments, not completed tests.
