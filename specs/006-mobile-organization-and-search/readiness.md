# 006 · Find, organize and recover items

**openPass · 3 of 14 · Readiness design approved by Brett · 2026-12-28**

[Combined decision](../../requirements/mobile-speckit-readiness.md) · [Specification](spec.md) · [Plan](plan.md) · [Tasks](tasks.md) · [Acceptance](acceptance.md) · [Review checklist](checklists/readiness.md)

**Assessment** · Needs 004 and 005. The stories can be reviewed using supplied predecessor evidence. Integration depends on the actual owner results below. Implementation remains deferred.

**Before integration** · Use the same identity and field restrictions as item editing. A later source lock or a newer head invalidates the old review even if another vault contains the same local item ID.

**Approved decisions** · [R01](../../requirements/mobile-speckit-readiness.md#r01) · [R06](../../requirements/mobile-speckit-readiness.md#r06)

**Approved clarifications** · [A04](../../requirements/mobile-speckit-convergence.md#a04)

**Original preview tiers** · 15 MVP · 12 Beta · 1 Future

## First bounded scope

Exercise one vault item referenced by a manual collection, a rule, recents and a search result. Retire the source while a previously valid query is still pending.

Start with T001 and T002, then T003–T009 for US1. Keep T021 as the cross-cutting check after the stories. Use the approved task paths and require a reviewed change for any further revision. The first scope does not promote later tiers.

## Evidence from predecessors

| Required feature | Required input and response to missing evidence |
| --- | --- |
| [004 · Sign in and open Personal](../004-mobile-onboarding/readiness.md) | Use the current unlocked source set and return control. A cancelled unlock keeps the previous scope. |
| [005 · Save and use private items](../005-mobile-vault-items/readiness.md) | Resolve the item ID, field policy and revision on use. A missing or changed record cannot be filled from a saved shortcut. |

An item reference must resolve to its original vault, item and current revision. A derived view cannot extend authority. A code being visible or copied does not constitute enrollment or consumption.

**If a dependency fails** · Discard derived views when their source changes. Preserve canonical items, earlier revisions and evidence of any unresolved destructive action.

## Story checkpoints

The two examples per story identify the independent check. The full [acceptance map](tasks.md#acceptance-coverage) remains binding. Only the named pairs have disjoint file scopes within their own story. Each pair waits for its documented predecessor and rejoins before integration.

### US1 · Find the same item in several views

P1 · T003–T009 · 33 primary cases · [FR-001](contracts/interactions.md#fr-001) · [FR-002](contracts/interactions.md#fr-002) · [FR-006](contracts/interactions.md#fr-006)

**Independent check** · File one login in overlapping collections and a saved rule, then delete the rule and change the login’s permissions. [P12-10](../../openspec/changes/define-mobile-organization-and-search/specs/mobile-organization-and-search/spec.md#scenario-p12-10-delete-only-the-rule) → T007 · [P16-07](../../openspec/changes/define-mobile-organization-and-search/specs/mobile-organization-and-search/spec.md#scenario-p16-07-run-an-eligible-shortcut) → T008

**SC-001** · The same login keeps one identity across all views. A withdrawn grant leaves zero usable shortcuts to that item.

**Order** · After T004, T005 and T006 may proceed together. Finish with T009.

### US2 · Use the code for the right login

P2 · T010–T015 · 24 primary cases · [FR-003](contracts/interactions.md#fr-003) · [FR-004](contracts/interactions.md#fr-004)

**Independent check** · Prepare two same-named accounts, reject the first enrollment code and lock one source while viewing the code list. [P13-02](../../openspec/changes/define-mobile-organization-and-search/specs/mobile-organization-and-search/spec.md#scenario-p13-02-reject-incomplete-setup) → T011 · [P14-03](../../openspec/changes/define-mobile-organization-and-search/specs/mobile-organization-and-search/spec.md#scenario-p14-03-lose-visibility) → T014

**SC-002** · Zero unconfirmed enrollments count as enabled. Only current authorized accounts remain available to copy.

**Order** · After T010, T011 and T012 may proceed together. Finish with T015.

### US3 · Recover the right version

P3 · T016–T020 · 10 primary cases · [FR-005](contracts/interactions.md#fr-005)

**Independent check** · Choose an earlier revision and change the current revision before confirmation. Repeat with an unchanged current revision. [P15-06](../../openspec/changes/define-mobile-organization-and-search/specs/mobile-organization-and-search/spec.md#scenario-p15-06-restore-without-rewriting-history) → T017 · [P15-09](../../openspec/changes/define-mobile-organization-and-search/specs/mobile-organization-and-search/spec.md#scenario-p15-09-verify-permanent-removal) → T019

**SC-003** · A confirmed restore creates exactly one new revision and preserves all earlier attribution.

**Order** · After T016, T017 and T018 may proceed together. Finish with T020.

## Evidence boundary

Record the source generation, count of surviving authorized references and revision lineage using fictional labels. Keep search text, recovery values and active codes out of retained evidence.

The [quickstart](quickstart.md) defines the planned walkthrough. Associate future results with the exact revision, scenario, supported client, expected and observed disposition, and any missing evidence. Separate synthetic checks from platform and physical evidence. A pending reply remains unknown until the original owner resolves it.

## File review

Compared with the local openPass code reference `c3ac81fc7463`. Present means a path exists in that snapshot. Proposed means it is absent there. Neither establishes behavior.

**24 source paths** · 8 present · 16 proposed · 8 shared across features. **15 planned test files** · 4 used by several tasks. No listed test path exists in this reference.

The final selector covers the planned filenames on paper. Preserve the individual checks and separate build requirements. No command was run against product code.

| Code-relative source | Reference | Tasks | Feature order |
| --- | --- | --- | --- |
| `src/human-vault/mobile/organization-and-search/source-scope.ts` | Proposed | T001 | 006 |
| `src/human-vault/mobile/organization-and-search/visible-items.ts` | Proposed | T002 | 006 |
| `src/human-vault/store.ts` | Present | T002, T005, T013, T017, T019 | 004 → 005 → 006 → 007 → 008 → 009 → 010 → 012 |
| `src/human-vault/mobile/organization-and-search/collection.ts` | Proposed | T003 | 006 |
| `src/human-vault/mobile/organization-and-search/search-view.ts` | Proposed | T004 | 006 |
| `src/human-vault/mobile/organization-and-search/membership.ts` | Proposed | T005 | 006 |
| `src/human-vault/web/collection-controls.mjs` | Proposed | T006 | 006 |
| `src/human-vault/mobile/organization-and-search/smart-rules.ts` | Proposed | T007 | 006 |
| `src/human-vault/mobile/organization-and-search/scope-search.ts` | Proposed | T008 | 006 |
| `src/human-vault/web/vault.mjs` | Present | T009, T015, T020, T021 | 004 → 005 → 006 → 007 → 008 → 009 → 010 → 011 → 012 → 013 |
| `src/human-vault/web/vault-picker.mjs` | Present | T009 | 004 → 006 → 007 → 008 → 010 |
| `src/human-vault/server.ts` | Present | T009, T015, T020 | 004 → 005 → 006 → 007 → 008 → 009 → 010 → 011 → 012 → 013 |
| `src/human-vault/mobile/organization-and-search/code-entry.ts` | Proposed | T010 | 006 |
| `src/human-vault/mobile/organization-and-search/factor-enrollment.ts` | Proposed | T011 | 006 |
| `src/human-vault/web/crypto.mjs` | Present | T011 | 004 → 006 → 008 → 010 → 013 |
| `src/human-vault/web/totp.mjs` | Present | T012, T021 | 006 → 012 |
| `src/human-vault/mobile/organization-and-search/recovery-codes.ts` | Proposed | T013 | 006 |
| `src/human-vault/mobile/organization-and-search/code-window.ts` | Proposed | T014 | 006 |
| `src/human-vault/web/item-controls.mjs` | Present | T015, T020 | 005 → 006 → 012 |
| `src/human-vault/mobile/organization-and-search/revision.ts` | Proposed | T016 | 006 |
| `src/human-vault/mobile/organization-and-search/restore-revision.ts` | Proposed | T017 | 006 |
| `src/human-vault/web/item-history.mjs` | Proposed | T018 | 006 |
| `src/human-vault/mobile/organization-and-search/item-lifecycle.ts` | Proposed | T019 | 006 |
| `src/human-vault/web/vault-lock.mjs` | Present | T021 | 004 → 005 → 006 → 007 → 008 → 009 → 010 → 011 → 012 → 013 |

### Planned test ownership

| Approved test path | Tasks | Primary cases |
| --- | --- | --- |
| `tests/acceptance/mobile/organization-and-search/setup.test.ts` | T001 | 0 |
| `tests/acceptance/mobile/organization-and-search/foundation.test.ts` | T002 | 0 |
| `tests/acceptance/mobile/organization-and-search/us1-records.test.ts` | T003, T004 | 0 |
| `tests/acceptance/mobile/organization-and-search/us1-rules.test.ts` | T005, T007, T008 | 33 |
| `tests/browser/mobile/organization-and-search/us1-view.mjs` | T006 | 0 |
| `tests/browser/mobile/organization-and-search/us1-flow.mjs` | T009 | 0 |
| `tests/acceptance/mobile/organization-and-search/us2-records.test.ts` | T010 | 0 |
| `tests/acceptance/mobile/organization-and-search/us2-rules.test.ts` | T011, T013, T014 | 24 |
| `tests/browser/mobile/organization-and-search/us2-view.mjs` | T012 | 0 |
| `tests/browser/mobile/organization-and-search/us2-flow.mjs` | T015 | 0 |
| `tests/acceptance/mobile/organization-and-search/us3-records.test.ts` | T016 | 0 |
| `tests/acceptance/mobile/organization-and-search/us3-rules.test.ts` | T017, T019 | 10 |
| `tests/browser/mobile/organization-and-search/us3-view.mjs` | T018 | 0 |
| `tests/browser/mobile/organization-and-search/us3-flow.mjs` | T020 | 0 |
| `tests/browser/mobile/organization-and-search/finish.mjs` | T021 | 0 |

A zero identifies supporting work such as a record, view or integration check. It does not waive the linked story outcome. The primary case column counts scenario assignments, not completed tests.
