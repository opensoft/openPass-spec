# openPass mobile Spec Kit tasks

**All 14 task lists approved · 2026-12-28 · Design and specification only**

[Order](#dependency-order) · [Story checkpoints](#story-checkpoints) · [Shared decisions](#shared-decisions) · [Decision](#decision) · [Approved plans](mobile-speckit-planning.md) · [Design catalog](mobile-design-catalog.md) · [11 approved clarifications](mobile-speckit-convergence.md)

**302 future tasks across 45 stories. All 302 remain unchecked.** The 10 openPass lists contain 220 tasks and the 4 openWallet lists contain 82. Approval covers the descriptions of future work only. Implementation, product testing and release remain deferred.

This spec worktree uses `define-mobile-onboarding`. Its 10 task lists cover 608 planned cases. The companion index is `opensoft/openWallet-spec/requirements/mobile-speckit-tasks.md`. Both indexes use the same order and fingerprint. Only local files are linked.

## Dependency order

The three shared tasks per feature cover setup, prerequisites and the final cross-cutting check. The story columns count the remaining tasks. IDs restart at T001 for each feature. Use the feature number and task ID together. The approved order puts 013 last because it consumes both products.

| Order | Feature | Needs | Shared | US1 | US2 | US3 | US4 | Total | Cases |
| ---: | --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 1 | [004 · Sign in and open Personal](../specs/004-mobile-onboarding/tasks.md) | Independent | 3 | 12 | 4 | 3 | – | 22 | 79 |
| 2 | [005 · Save and use private items](../specs/005-mobile-vault-items/tasks.md) | 004 | 3 | 9 | 4 | 5 | – | 21 | 83 |
| 3 | [006 · Find, organize and recover items](../specs/006-mobile-organization-and-search/tasks.md) | 004, 005 | 3 | 7 | 6 | 5 | – | 21 | 67 |
| 4 | [007 · Share a login or a vault](../specs/007-mobile-sharing/tasks.md) | 004, 005 | 3 | 6 | 5 | 7 | – | 21 | 47 |
| 5 | [008 · Move and back up Personal](../specs/008-mobile-data-portability/tasks.md) | 004, 005, 006 | 3 | 8 | 6 | 4 | – | 21 | 31 |
| 6 | [009 · Manage an account and its sessions](../specs/009-mobile-account-controls/tasks.md) | 004, 007, 008 | 3 | 8 | 5 | 5 | – | 21 | 62 |
| 7 | [010 · Recover access and limit device exposure](../specs/010-mobile-access-continuity/tasks.md) | 004, 005, 008, 009 | 3 | 8 | 4 | 7 | – | 22 | 64 |
| 8 | [011 · Manage membership, succession and recovery](../specs/011-mobile-family-and-organization/tasks.md) | 007, 009, 010 | 3 | 7 | 5 | 5 | 5 | 25 | 49 |
| 9 | [012 · Review and fix security findings](../specs/012-mobile-security-fixes/tasks.md) | 005, 006, 009, 010 | 3 | 4 | 7 | 5 | 5 | 24 | 99 |
| 10 | 026 · Set up and recover a wallet | Independent | 3 | 9 | 5 | 4 | – | 21 | 38 |
| 11 | 027 · Register agents and delegate work | 026 | 3 | 7 | 5 | 6 | – | 21 | 38 |
| 12 | 028 · Protect and contain agents | 027 | 3 | 7 | 5 | 5 | – | 20 | 48 |
| 13 | 029 · Decide and audit agent requests | 026, 027, 028 | 3 | 8 | 5 | 4 | – | 20 | 46 |
| 14 | [013 · Connect passkey and agent sign-ins](../specs/013-mobile-wallet-handoffs/tasks.md) | 004, 005, 009, 026, 027, 028, 029 | 3 | 6 | 4 | 6 | 3 | 22 | 27 |

## Story checkpoints

The first proposed increment for openPass is 004 US1, reaching Personal without optional services. For openWallet it is 026 US1, recognizing the wallet and comparing independent endpoints. Include setup and foundation first. The original MVP, Beta and Future tiers remain unchanged.

For each story the primary behavior task and isolated view may proceed together after the named predecessor. They have disjoint file scopes and communicate through the approved interaction contract. The integration task waits for both. Keep shared service, routing and fixture changes serial.

### 004 · Sign in and open Personal

[Tasks](../specs/004-mobile-onboarding/tasks.md) · [Plan](../specs/004-mobile-onboarding/plan.md) · [Interactions](../specs/004-mobile-onboarding/contracts/interactions.md) · [Acceptance](../specs/004-mobile-onboarding/acceptance.md) · [Quickstart](../specs/004-mobile-onboarding/quickstart.md)

| Story | Tasks | Parallel pair | Independent result |
| --- | --- | --- | --- |
| [US1 · P1 · Reach Personal without optional services](../specs/004-mobile-onboarding/tasks.md#phase-3--user-story-1--reach-personal-without-optional-services-p1) | T003–T014 | T006 + T007 | Repeating setup after a lost reply leaves one Personal vault and preserves its existing keys and records. |
| [US2 · P2 · Choose a vault independently of phone trust](../specs/004-mobile-onboarding/tasks.md#phase-4--user-story-2--choose-a-vault-independently-of-phone-trust-p2) | T015–T018 | T016 + T017 | A silent check every 15 seconds adds zero time to the three-minute verification period and opens zero vaults. |
| [US3 · P3 · Resume browsing without leaking the last view](../specs/004-mobile-onboarding/tasks.md#phase-5--user-story-3--resume-browsing-without-leaking-the-last-view-p3) | T019–T021 | T019 + T020 | After any lock, zero protected rows, search terms or pending selections remain visible before a new unlock. |

### 005 · Save and use private items

[Tasks](../specs/005-mobile-vault-items/tasks.md) · [Plan](../specs/005-mobile-vault-items/plan.md) · [Interactions](../specs/005-mobile-vault-items/contracts/interactions.md) · [Acceptance](../specs/005-mobile-vault-items/acceptance.md) · [Quickstart](../specs/005-mobile-vault-items/quickstart.md)

| Story | Tasks | Parallel pair | Independent result |
| --- | --- | --- | --- |
| [US1 · P1 · Save a login and fill it once](../specs/005-mobile-vault-items/tasks.md#phase-3--user-story-1--save-a-login-and-fill-it-once-p1) | T003–T011 | T006 + T007 | One confirmed save creates one login. A changed destination receives zero fields from the previous approval. |
| [US2 · P2 · Keep a note’s private fields private](../specs/005-mobile-vault-items/tasks.md#phase-4--user-story-2--keep-a-notes-private-fields-private-p2) | T012–T015 | T012 + T013 | Opening a note automatically reveals zero protected values and exports zero files. |
| [US3 · P3 · Review a checkout before filling](../specs/005-mobile-vault-items/tasks.md#phase-5--user-story-3--review-a-checkout-before-filling-p3) | T016–T020 | T016 + T017 | The merchant receives only the approved compatible fields. Zero security codes are stored or filled by the initial profile. |

### 006 · Find, organize and recover items

[Tasks](../specs/006-mobile-organization-and-search/tasks.md) · [Plan](../specs/006-mobile-organization-and-search/plan.md) · [Interactions](../specs/006-mobile-organization-and-search/contracts/interactions.md) · [Acceptance](../specs/006-mobile-organization-and-search/acceptance.md) · [Quickstart](../specs/006-mobile-organization-and-search/quickstart.md)

| Story | Tasks | Parallel pair | Independent result |
| --- | --- | --- | --- |
| [US1 · P1 · Find the same item in several views](../specs/006-mobile-organization-and-search/tasks.md#phase-3--user-story-1--find-the-same-item-in-several-views-p1) | T003–T009 | T005 + T006 | The same login keeps one identity across all views. A withdrawn grant leaves zero usable shortcuts to that item. |
| [US2 · P2 · Use the code for the right login](../specs/006-mobile-organization-and-search/tasks.md#phase-4--user-story-2--use-the-code-for-the-right-login-p2) | T010–T015 | T011 + T012 | Zero unconfirmed enrollments count as enabled. Only current authorized accounts remain available to copy. |
| [US3 · P3 · Recover the right version](../specs/006-mobile-organization-and-search/tasks.md#phase-5--user-story-3--recover-the-right-version-p3) | T016–T020 | T017 + T018 | A confirmed restore creates exactly one new revision and preserves all earlier attribution. |

### 007 · Share a login or a vault

[Tasks](../specs/007-mobile-sharing/tasks.md) · [Plan](../specs/007-mobile-sharing/plan.md) · [Interactions](../specs/007-mobile-sharing/contracts/interactions.md) · [Acceptance](../specs/007-mobile-sharing/acceptance.md) · [Quickstart](../specs/007-mobile-sharing/quickstart.md)

| Story | Tasks | Parallel pair | Independent result |
| --- | --- | --- | --- |
| [US1 · P1 · Close exactly one shared link](../specs/007-mobile-sharing/tasks.md#phase-3--user-story-1--close-exactly-one-shared-link-p1) | T003–T008 | T004 + T005 | The last available view is delivered at most once. Revoking one link changes zero other links. |
| [US2 · P2 · Save an allowed copy deliberately](../specs/007-mobile-sharing/tasks.md#phase-4--user-story-2--save-an-allowed-copy-deliberately-p2) | T009–T013 | T010 + T011 | The same receipt accounts for at most one saved item. Reconciliation consumes no additional view. |
| [US3 · P3 · Change a shared vault role safely](../specs/007-mobile-sharing/tasks.md#phase-5--user-story-3--change-a-shared-vault-role-safely-p3) | T014–T020 | T016 + T017 | Zero new writes succeed during a required rotation. Surviving authorized paths remain visible in the role comparison. |

### 008 · Move and back up Personal

[Tasks](../specs/008-mobile-data-portability/tasks.md) · [Plan](../specs/008-mobile-data-portability/plan.md) · [Interactions](../specs/008-mobile-data-portability/contracts/interactions.md) · [Acceptance](../specs/008-mobile-data-portability/acceptance.md) · [Quickstart](../specs/008-mobile-data-portability/quickstart.md)

| Story | Tasks | Parallel pair | Independent result |
| --- | --- | --- | --- |
| [US1 · P1 · Choose what actually enters Personal](../specs/008-mobile-data-portability/tasks.md#phase-3--user-story-1--choose-what-actually-enters-personal-p1) | T003–T010 | T005 + T006 | Each reviewed row has one outcome. Added, updated, skipped, failed and unresolved counts sum to the reviewed total. Saved equals added plus updated. Completion requires zero unresolved rows. Unsupported files produce zero writes. |
| [US2 · P2 · Keep a verifiable backup history](../specs/008-mobile-data-portability/tasks.md#phase-4--user-story-2--keep-a-verifiable-backup-history-p2) | T011–T016 | T012 + T013 | Two missed windows leave one pending opportunity. Unverified output never displaces the last verified backup. |
| [US3 · P3 · Restore without overwriting live data](../specs/008-mobile-data-portability/tasks.md#phase-5--user-story-3--restore-without-overwriting-live-data-p3) | T017–T020 | T018 + T019 | One successful restore produces one private copy, zero overwritten live records and zero restored grants. |

### 009 · Manage an account and its sessions

[Tasks](../specs/009-mobile-account-controls/tasks.md) · [Plan](../specs/009-mobile-account-controls/plan.md) · [Interactions](../specs/009-mobile-account-controls/contracts/interactions.md) · [Acceptance](../specs/009-mobile-account-controls/acceptance.md) · [Quickstart](../specs/009-mobile-account-controls/quickstart.md)

| Story | Tasks | Parallel pair | Independent result |
| --- | --- | --- | --- |
| [US1 · P1 · Keep a viable way to sign in](../specs/009-mobile-account-controls/tasks.md#phase-3--user-story-1--keep-a-viable-way-to-sign-in-p1) | T003–T010 | T005 + T006 | A lock or a background check adds zero seconds to device readiness. No unverified method displaces the last approved method. |
| [US2 · P2 · Investigate a private alert and end selected sessions](../specs/009-mobile-account-controls/tasks.md#phase-4--user-story-2--investigate-a-private-alert-and-end-selected-sessions-p2) | T011–T015 | T012 + T013 | Three selected sessions have three separate results. No fourth session or device registration ends through that decision. |
| [US3 · P3 · Decide whether to close the account](../specs/009-mobile-account-controls/tasks.md#phase-5--user-story-3--decide-whether-to-close-the-account-p3) | T016–T020 | T017 + T018 | Zero accounts close with unresolved ownership or retention obligations. Export alone never closes an account. |

### 010 · Recover access and limit device exposure

[Tasks](../specs/010-mobile-access-continuity/tasks.md) · [Plan](../specs/010-mobile-access-continuity/plan.md) · [Interactions](../specs/010-mobile-access-continuity/contracts/interactions.md) · [Acceptance](../specs/010-mobile-access-continuity/acceptance.md) · [Quickstart](../specs/010-mobile-access-continuity/quickstart.md)

| Story | Tasks | Parallel pair | Independent result |
| --- | --- | --- | --- |
| [US1 · P1 · Recover the original vault](../specs/010-mobile-access-continuity/tasks.md#phase-3--user-story-1--recover-the-original-vault-p1) | T003–T010 | T006 + T007 | Exactly one kit is authoritative after reconciliation. No replacement phone is enrolled merely by recovering Personal. |
| [US2 · P2 · Contain the missing phone](../specs/010-mobile-access-continuity/tasks.md#phase-4--user-story-2--contain-the-missing-phone-p2) | T011–T014 | T011 + T012 | Every confirmed action is distinguishable from outstanding exposure. No unconfirmed wipe is reported. |
| [US3 · P3 · Carry only what is allowed](../specs/010-mobile-access-continuity/tasks.md#phase-5--user-story-3--carry-only-what-is-allowed-p3) | T015–T021 | T016 + T017 | Offline access lasts at most 24 hours from the last authorized refresh or less under policy. A travel exclusion permits zero queued writes from the excluded copy. |

### 011 · Manage membership, succession and recovery

[Tasks](../specs/011-mobile-family-and-organization/tasks.md) · [Plan](../specs/011-mobile-family-and-organization/plan.md) · [Interactions](../specs/011-mobile-family-and-organization/contracts/interactions.md) · [Acceptance](../specs/011-mobile-family-and-organization/acceptance.md) · [Quickstart](../specs/011-mobile-family-and-organization/quickstart.md)

| Story | Tasks | Parallel pair | Independent result |
| --- | --- | --- | --- |
| [US1 · P1 · Understand what membership grants](../specs/011-mobile-family-and-organization/tasks.md#phase-3--user-story-1--understand-what-membership-grants-p1) | T003–T009 | T005 + T006 | No membership action creates implicit Personal access. Every surviving independent grant appears in the preview. |
| [US2 · P2 · Hand over management without losing coverage](../specs/011-mobile-family-and-organization/tasks.md#phase-4--user-story-2--hand-over-management-without-losing-coverage-p2) | T010–T014 | T011 + T012 | The scope has one owner before and after transfer. New invitations default to seven days and transfers to 24 hours, subject to shorter limits. |
| [US3 · P3 · Add independent recovery approval](../specs/011-mobile-family-and-organization/tasks.md#phase-5--user-story-3--add-independent-recovery-approval-p3) | T015–T019 | T016 + T017 | A household plan needs one designated helper and a company plan two distinct approvers unless stricter policy applies. An assisted recovery request expires within 24 hours. |
| [US4 · P3 · Release temporary viewing only when due](../specs/011-mobile-family-and-organization/tasks.md#phase-6--user-story-4--release-temporary-viewing-only-when-due-p3) | T020–T024 | T021 + T022 | Views are limited to the designated vaults for at most 24 hours after scheduled release. No viewing period starts from invitation acceptance. |

### 012 · Review and fix security findings

[Tasks](../specs/012-mobile-security-fixes/tasks.md) · [Plan](../specs/012-mobile-security-fixes/plan.md) · [Interactions](../specs/012-mobile-security-fixes/contracts/interactions.md) · [Acceptance](../specs/012-mobile-security-fixes/acceptance.md) · [Quickstart](../specs/012-mobile-security-fixes/quickstart.md)

| Story | Tasks | Parallel pair | Independent result |
| --- | --- | --- | --- |
| [US1 · P1 · Count the accounts needing attention](../specs/012-mobile-security-fixes/tasks.md#phase-3--user-story-1--count-the-accounts-needing-attention-p1) | T003–T006 | T004 + T005 | Every affected login counts once in the selected scope. Incomplete checks produce zero all-clear messages. |
| [US2 · P2 · Replace one password at a time](../specs/012-mobile-security-fixes/tasks.md#phase-4--user-story-2--replace-one-password-at-a-time-p2) | T007–T013 | T008 + T009 | Each changed login earns at most one confirmed update. An eligible protected recovery draft lasts at most 24 hours from authorization. |
| [US3 · P3 · Distinguish a protection gap from missing information](../specs/012-mobile-security-fixes/tasks.md#phase-5--user-story-3--distinguish-a-protection-gap-from-missing-information-p3) | T014–T018 | T015 + T016 | Unknown status contributes zero confirmed gaps. Reporting outside storage saves zero external recovery values. |
| [US4 · P3 · Resume the same incident after a correction](../specs/012-mobile-security-fixes/tasks.md#phase-6--user-story-4--resume-the-same-incident-after-a-correction-p3) | T019–T023 | T020 + T021 | One material revision updates the same incident. Unaffected completed actions remain complete and duplicate reports add zero progress. |

### 013 · Connect passkey and agent sign-ins

[Tasks](../specs/013-mobile-wallet-handoffs/tasks.md) · [Plan](../specs/013-mobile-wallet-handoffs/plan.md) · [Interactions](../specs/013-mobile-wallet-handoffs/contracts/interactions.md) · [Acceptance](../specs/013-mobile-wallet-handoffs/acceptance.md) · [Quickstart](../specs/013-mobile-wallet-handoffs/quickstart.md)

| Story | Tasks | Parallel pair | Independent result |
| --- | --- | --- | --- |
| [US1 · P1 · Check before linking a passkey](../specs/013-mobile-wallet-handoffs/tasks.md#phase-3--user-story-1--check-before-linking-a-passkey-p1) | T003–T008 | T005 + T006 | A lookup is usable for at most 60 seconds. It creates zero credential associations and performs zero sign-ins. |
| [US2 · P2 · Return only to the original requester](../specs/013-mobile-wallet-handoffs/tasks.md#phase-4--user-story-2--return-only-to-the-original-requester-p2) | T009–T012 | T010 + T011 | A successful ceremony returns to one verified requester. No changed caller receives a result or a fallback password. |
| [US3 · P3 · Authorize a single enrolled agent operation](../specs/013-mobile-wallet-handoffs/tasks.md#phase-5--user-story-3--authorize-a-single-enrolled-agent-operation-p3) | T013–T018 | T015 + T016 | Both authorities must agree on every admitted operation. One approval alone permits zero dispatches. |
| [US4 · P3 · Account for a revocation in flight](../specs/013-mobile-wallet-handoffs/tasks.md#phase-6--user-story-4--account-for-a-revocation-in-flight-p3) | T019–T021 | T019 + T020 | Revocation before admission leaves zero dispatches. Revocation after admission leaves at most one bounded result and zero repeat dispatches. |

## Shared decisions

A screen can open a later feature before that feature is available. Simulate the return for an isolated exercise. In a future client, require the owning system’s confirmed result. A missing route cannot authorize the action. The [shared planning decisions](mobile-speckit-planning.md#joint-review) still apply.

**004 → 008** · Use the same qualified source rules for setup and later import. Earlier clients retain Start empty.

[004 T012 · M08-10](../specs/004-mobile-onboarding/tasks.md#acceptance-coverage) · [008 T005 · P36-15](../specs/008-mobile-data-portability/tasks.md#acceptance-coverage)

**007 → 011** · Recalculate every direct and inherited path. Only final loss by a potential key holder can trigger the corresponding write pause for that removal.

[007 T019 · P20-13](../specs/007-mobile-sharing/tasks.md#acceptance-coverage) · [011 T008 · P38-12](../specs/011-mobile-family-and-organization/tasks.md#acceptance-coverage) · [011 T008 · P38-13](../specs/011-mobile-family-and-organization/tasks.md#acceptance-coverage)

**008 → 009 → 011** · Reject a stale deletion export. Incomplete ownership evidence blocks voluntary exit and leaves mandatory company removal independent.

[008 T008 · P36-12](../specs/008-mobile-data-portability/tasks.md#acceptance-coverage) · [009 T017 · P27-23](../specs/009-mobile-account-controls/tasks.md#acceptance-coverage) · [011 T013 · P38-22](../specs/011-mobile-family-and-organization/tasks.md#acceptance-coverage)

**009 → 010 → 011** · Keep device verification, helper decisions and emergency viewing separate from owner proof.

[009 T008 · P28-15](../specs/009-mobile-account-controls/tasks.md#acceptance-coverage) · [010 T008 · P33-10](../specs/010-mobile-access-continuity/tasks.md#acceptance-coverage) · [011 T018 · P39-13](../specs/011-mobile-family-and-organization/tasks.md#acceptance-coverage) · [011 T023 · P40-13](../specs/011-mobile-family-and-organization/tasks.md#acceptance-coverage)

**009 → 012** · Deduplicate alerts and reconcile changes by the original operation before awarding progress.

[009 T014 · P30-12](../specs/009-mobile-account-controls/tasks.md#acceptance-coverage) · [012 T022 · P21-27](../specs/012-mobile-security-fixes/tasks.md#acceptance-coverage) · [012 T008 · P22-26](../specs/012-mobile-security-fixes/tasks.md#acceptance-coverage)

**026 → 013** · Keep key custody in openWallet. Keep independent password access and cancellation in openPass. A lookup cannot authorize a ceremony.

026 T010 · W01-12 · 026 T019 · W03-15 · [013 T005 · X01-13](../specs/013-mobile-wallet-handoffs/tasks.md#acceptance-coverage) · [013 T010 · X01-14](../specs/013-mobile-wallet-handoffs/tasks.md#acceptance-coverage)

**027–029 → 013** · Recheck both authorities before one admitted operation. Separate its original result from any later revocation and unresolved provider session.

027 T008 · W04-14 · 028 T007 · W10-11 · 029 T009 · W12-15 · 029 T016 · W14-10 · [013 T017 · X02-12](../specs/013-mobile-wallet-handoffs/tasks.md#acceptance-coverage) · [013 T019 · X02-13](../specs/013-mobile-wallet-handoffs/tasks.md#acceptance-coverage)

## Scope of verification

The 14 lists use the assembly task template and the repository’s build-tier and file-scope format. Both assemblies offer optional Git commit hooks before and after task generation. Neither hook ran. Temporary selections preserved the current feature settings.

The paths after `files:` identify future code-leg changes, including the proposed checks that belong with each behavior. The commands after `verify:` describe future verification from the relevant code root. New modules and check files are proposed paths. Reconcile them with the selected code revision before authorizing execution. No native wallet framework has been selected. Wallet tasks cover the approved reference service and client-independent interaction states.

## Document validation

On 2026-12-28 the local review verified the following across both projects.

- All 302 tasks have an unchecked box, a sequential feature-local ID, a build tier, scoped paths and a syntactically valid verification command. All use the O tier because these changes involve protected records, interfaces or multiple modules.
- The 45 story phases have independent checkpoints and 45 pairs of tasks with disjoint file scopes. The 34 predecessor relationships follow the approved order.
- Each of the 778 planned OpenSpec scenarios has one primary task. Coverage includes 64 requirements, all 76 wave-two cases and 47 reused routes. The 58 record definitions supply 343 field references. All 14,995 local links and anchors resolved.
- Strict OpenSpec validation passed for all 14 mobile changes, all 16 openPass items and all 13 openWallet items. The pinned openWallet validator ran offline against the worktree using temporary copies of the committed validator inputs after checking that only line endings differed. Five informational length notices concern existing requirements.
- The 70 planning documents, 42 handoff documents and 16 adopted OpenSpec files match their approved fingerprints. All 43 outstanding OpenSpec tasks remain open.

The shell checks parsed the proposed verification commands without executing them. These results cover documents only. They provide no product, client or release evidence.

## Decision

**Brett approved all 14 task lists without exclusions on 2026-12-28.** “Approved all. Keep it design and spec only.”

The decision covers all 302 task descriptions, file boundaries, dependency order, independent checkpoints, parallel opportunities and planned verification commands. All checkboxes remain open. Earlier approvals for the designs, OpenSpec changes, handoffs and plans remain in effect. Executing these tasks requires separate authorization.

### Reviewed files

Both indexes identify the same set. Concatenate the contents of each feature’s `tasks.md` in the dependency order above as UTF-8 with LF endings, preserving final newlines. Compute SHA-256 over the resulting bytes. These indexes and the separate OpenSpec governance checklists are excluded.

**As reviewed** · `ff3d6286c0503df9a9511794679ac4855df61050ab0b7e1f048b061bce0fa108`

**With approval recorded** · `60f3fc88e471c1ca2ab62e3979dfcc6ecfcb624b699749864425ac24bbb1ca18`

The same calculation applies to both fingerprints. Only the status line in each of the 14 task lists changed. All task descriptions, checkboxes and verification commands are unchanged.

### Approved clarification revision

The fingerprints above identify the original approval. Brett approved [A01–A11](mobile-speckit-convergence.md#decisions) on 2026-12-28 for design and specification only. The current tasks set uses the same file order.

**After A01–A11** · `9735e1fed12229dd4db49ca328f2051cac14c8b9c44115f43db0015f96a50ca3`

All 302 task IDs, file lists, verification commands and unchecked states are preserved. The updated logical models now supply 347 field references across 58 records.

### Readiness decision

[Approved readiness revision](mobile-speckit-readiness.md#approved-revision) · Brett approved R01–R07 for design and specification only on 2026-12-28. The 302 tasks remain open. The two T022 verification commands now include the vault Android build. Wallet test references now use 58 unique basenames. R04 distinguishes pending outcomes from completed imports. R05 and R06 govern route returns and shared file ownership.

**After R01–R07** · `540993e2d055316f11cc0f95ac1f50454697b49fb415720a2ad39a031b76ae51`
