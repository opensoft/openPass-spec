# 005 · Save and use private items

**openPass · 2 of 14 · Readiness design approved by Brett · 2026-12-28**

[Combined decision](../../requirements/mobile-speckit-readiness.md) · [Specification](spec.md) · [Plan](plan.md) · [Tasks](tasks.md) · [Acceptance](acceptance.md) · [Review checklist](checklists/readiness.md)

**Assessment** · Needs 004. The stories can be reviewed using supplied predecessor evidence. Integration depends on the actual owner results below. Implementation remains deferred.

**Before integration** · The vault and autofill apps have different project roots. Retain the two autofill builds and separate caller-binding evidence. Website association alone is insufficient for a native target.

**Approved decisions** · [R01](../../requirements/mobile-speckit-readiness.md#r01) · [R02](../../requirements/mobile-speckit-readiness.md#r02) · [R05](../../requirements/mobile-speckit-readiness.md#r05) · [R06](../../requirements/mobile-speckit-readiness.md#r06)

**Approved clarifications** · [A03](../../requirements/mobile-speckit-convergence.md#a03) · [A04](../../requirements/mobile-speckit-convergence.md#a04)

**Original preview tiers** · 7 MVP · 4 Beta

## First bounded scope

Use one authorized vault generation and two logins at the same site. Keep a draft, a fill approval and a captured save as three independent decisions.

Start with T001 and T002, then T003–T011 for US1. Keep T021 as the cross-cutting check after the stories. Use the approved task paths and require a reviewed change for any further revision. The first scope does not promote later tiers.

## Evidence from predecessors

| Required feature | Required input and response to missing evidence |
| --- | --- |
| [004 · Sign in and open Personal](../004-mobile-onboarding/readiness.md) | Read the unlocked vault ID and current session generation. Drop drafts and stop delivery if either changes. |

Pass the vault and revision reference to organization, history and sharing. A changed package, signer, form or account ends both fill and capture. An imported transfer alone cannot grant write permission.

**If a dependency fails** · Disable the affected fill path when the target cannot be verified. Retain the original revision and any independent permitted manual access.

## Story checkpoints

The two examples per story identify the independent check. The full [acceptance map](tasks.md#acceptance-coverage) remains binding. Only the named pairs have disjoint file scopes within their own story. Each pair waits for its documented predecessor and rejoins before integration.

### US1 · Save a login and fill it once

P1 · T003–T011 · 33 primary cases · [FR-001](contracts/interactions.md#fr-001) · [FR-002](contracts/interactions.md#fr-002) · [FR-003](contracts/interactions.md#fr-003)

**Independent check** · Generate a candidate, discard it, save a different login and change the requesting destination after selection. [P05-02](../../openspec/changes/define-mobile-vault-items/specs/mobile-vault-items/spec.md#scenario-p05-02-save-one-login) → T008 · [P06-03](../../openspec/changes/define-mobile-vault-items/specs/mobile-vault-items/spec.md#scenario-p06-03-invalidate-the-request) → T009

**SC-001** · One confirmed save creates one login. A changed destination receives zero fields from the previous approval.

**Order** · After T005, T006 and T007 may proceed together. Finish with T011.

### US2 · Keep a note’s private fields private

P2 · T012–T015 · 12 primary cases · [FR-004](contracts/interactions.md#fr-004)

**Independent check** · Open a note containing a protected field and a file. Interrupt replacement and inspect the last confirmed revision. [P07-01](../../openspec/changes/define-mobile-vault-items/specs/mobile-vault-items/spec.md#scenario-p07-01-create-and-read-a-note) → T012 · [P07-03](../../openspec/changes/define-mobile-vault-items/specs/mobile-vault-items/spec.md#scenario-p07-03-interrupt-a-file-change) → T014

**SC-002** · Opening a note automatically reveals zero protected values and exports zero files.

**Order** · After T011, T012 and T013 may proceed together. Finish with T015.

### US3 · Review a checkout before filling

P3 · T016–T020 · 38 primary cases · [FR-005](contracts/interactions.md#fr-005) · [FR-006](contracts/interactions.md#fr-006) · [FR-007](contracts/interactions.md#fr-007)

**Independent check** · Use a linked billing address and an alternative shipping address. Include a merchant request for the card security code. [P08-12](../../openspec/changes/define-mobile-vault-items/specs/mobile-vault-items/spec.md#scenario-p08-12-apply-the-restricted-card-profile) → T016 · [P10-13](../../openspec/changes/define-mobile-vault-items/specs/mobile-vault-items/spec.md#scenario-p10-13-keep-checkout-independent) → T019

**SC-003** · The merchant receives only the approved compatible fields. Zero security codes are stored or filled by the initial profile.

**Order** · After T015, T016 and T017 may proceed together. Finish with T020.

## Evidence boundary

Record the approved field names, caller verdict, operation reference and resulting revision count. Include a signer change and an ambiguous form. Exclude credentials, screenshots of values and card security codes.

The [quickstart](quickstart.md) defines the planned walkthrough. Associate future results with the exact revision, scenario, supported client, expected and observed disposition, and any missing evidence. Separate synthetic checks from platform and physical evidence. A pending reply remains unknown until the original owner resolves it.

### Native scope

| Task | Project | Planned command coverage |
| --- | --- | --- |
| T009 | clients/android | Offline debug build named |
| T011 | clients/android | Offline debug build named |

## File review

Compared with the local openPass code reference `c3ac81fc7463`. Present means a path exists in that snapshot. Proposed means it is absent there. Neither establishes behavior.

**26 source paths** · 13 present · 13 proposed · 7 shared across features. **13 planned test files** · 4 used by several tasks. No listed test path exists in this reference.

The final selector covers the planned filenames on paper. Preserve the individual checks and separate build requirements. No command was run against product code.

| Code-relative source | Reference | Tasks | Feature order |
| --- | --- | --- | --- |
| `src/human-vault/mobile/vault-items/item-context.ts` | Proposed | T001 | 005 |
| `src/human-vault/mobile/vault-items/projection.ts` | Proposed | T002 | 005 |
| `src/human-vault/store.ts` | Present | T002, T006, T010, T014, T018 | 004 → 005 → 006 → 007 → 008 → 009 → 010 → 012 |
| `src/human-vault/mobile/vault-items/saved-item.ts` | Proposed | T003 | 005 |
| `src/human-vault/mobile/vault-items/draft.ts` | Proposed | T004 | 005 |
| `src/human-vault/mobile/vault-items/fill-request.ts` | Proposed | T005 | 005 |
| `src/human-vault/mobile/vault-items/login-editor.ts` | Proposed | T006 | 005 |
| `src/human-vault/web/item-controls.mjs` | Present | T007, T015, T020, T021 | 005 → 006 → 012 |
| `src/human-vault/web/password-generator.mjs` | Present | T008 | 005 → 012 |
| `src/human-vault/web/item-types.mjs` | Present | T008, T012, T016 | 005 |
| `src/human-vault/browser-handoff.ts` | Present | T009, T019, T020 | 005 → 013 |
| `clients/android/src/main/java/one/opensoft/openpass/autofill/TargetApp.java` | Present | T009 | 005 |
| `clients/android/src/main/java/one/opensoft/openpass/autofill/PasswordAutofillService.java` | Present | T009 | 005 |
| `src/human-vault/mobile/vault-items/fill-save.ts` | Proposed | T010 | 005 |
| `src/human-vault/server.ts` | Present | T011, T015, T020 | 004 → 005 → 006 → 007 → 008 → 009 → 010 → 011 → 012 → 013 |
| `src/human-vault/web/vault.mjs` | Present | T011, T015, T020, T021 | 004 → 005 → 006 → 007 → 008 → 009 → 010 → 011 → 012 → 013 |
| `src/human-vault/web/browser-handoff.mjs` | Present | T011 | 005 |
| `clients/android/src/main/java/one/opensoft/openpass/autofill/FillActivity.java` | Present | T011 | 005 |
| `src/human-vault/mobile/vault-items/note-fields.ts` | Proposed | T012 | 005 |
| `src/human-vault/web/note-editor.mjs` | Proposed | T013 | 005 |
| `src/human-vault/mobile/vault-items/note-attachments.ts` | Proposed | T014 | 005 |
| `src/human-vault/mobile/vault-items/card-fields.ts` | Proposed | T016 | 005 |
| `src/human-vault/web/checkout-client.mjs` | Present | T017 | 005 |
| `src/human-vault/mobile/vault-items/identity-addresses.ts` | Proposed | T018 | 005 |
| `src/human-vault/mobile/vault-items/checkout-fields.ts` | Proposed | T019 | 005 |
| `src/human-vault/web/vault-lock.mjs` | Present | T021 | 004 → 005 → 006 → 007 → 008 → 009 → 010 → 011 → 012 → 013 |

### Planned test ownership

| Approved test path | Tasks | Primary cases |
| --- | --- | --- |
| `tests/acceptance/mobile/vault-items/setup.test.ts` | T001 | 0 |
| `tests/acceptance/mobile/vault-items/foundation.test.ts` | T002 | 0 |
| `tests/acceptance/mobile/vault-items/us1-records.test.ts` | T003, T004, T005 | 0 |
| `tests/acceptance/mobile/vault-items/us1-rules.test.ts` | T006, T008, T009, T010 | 33 |
| `tests/browser/mobile/vault-items/us1-view.mjs` | T007 | 0 |
| `tests/browser/mobile/vault-items/us1-flow.mjs` | T011 | 0 |
| `tests/acceptance/mobile/vault-items/us2-rules.test.ts` | T012, T014 | 12 |
| `tests/browser/mobile/vault-items/us2-view.mjs` | T013 | 0 |
| `tests/browser/mobile/vault-items/us2-flow.mjs` | T015 | 0 |
| `tests/acceptance/mobile/vault-items/us3-rules.test.ts` | T016, T018, T019 | 38 |
| `tests/browser/mobile/vault-items/us3-view.mjs` | T017 | 0 |
| `tests/browser/mobile/vault-items/us3-flow.mjs` | T020 | 0 |
| `tests/browser/mobile/vault-items/finish.mjs` | T021 | 0 |

A zero identifies supporting work such as a record, view or integration check. It does not waive the linked story outcome. The primary case column counts scenario assignments, not completed tests.
