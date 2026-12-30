# openPass mobile Spec Kit planning

**All 14 plans approved · 2026-12-28 · Design and specification only**

[14 approved task lists](mobile-speckit-tasks.md) · [Order](#dependency-order) · [Local packages](#local-packages) · [Joint review](#joint-review) · [Decision](#decision) · [Approved handoffs](mobile-speckit-handoff.md) · [OpenSpec adoption](mobile-spec-adoption.md) · [Design catalog](mobile-design-catalog.md) · [11 approved clarifications](mobile-speckit-convergence.md)

Brett approved the 10 openPass and 4 openWallet plans together. They cover 56 workflows, 45 stories, 64 requirements and 778 planned acceptance cases. This repository owns **10 plans, 50 planning documents and 608 planned cases**. Open `opensoft/openWallet-spec/requirements/mobile-speckit-planning.md` for the companion packages.

## Dependency order

Each row consumes only earlier prerequisites. A later screen can be an optional destination. Its absence must leave the affected action unavailable without granting access on return. Rows without links belong to the companion project.

| Order | Feature | Workflows | Requires | Design boundary to review |
| ---: | --- | --- | --- | --- |
| 1 | [004 · Sign in and open Personal](../specs/004-mobile-onboarding/plan.md) | P01–P03 | Independent | A verified phone alone opens no vault. On backgrounding, lock immediately and recheck elapsed time before presenting readiness. |
| 2 | [005 · Save and use private items](../specs/005-mobile-vault-items/plan.md) | P04–P10 | 004 | Recheck field eligibility and the verified caller immediately before delivery. A changed destination gets no previously approved value. |
| 3 | [006 · Find, organize and recover items](../specs/006-mobile-organization-and-search/plan.md) | P11–P16 | 004, 005 | Invalidate results and shortcuts on access loss. Recheck the source login, factor and time window before revealing or delivering a code. |
| 4 | [007 · Share a login or a vault](../specs/007-mobile-sharing/plan.md) | P17–P20 | 004, 005 | Never charge a view for status. Require a named eligible recipient and the complete link for delivery. Only the vault owner may change vault grants. |
| 5 | [008 · Move and back up Personal](../specs/008-mobile-data-portability/plan.md) | P36–P37 | 004, 005, 006 | Bind output to the current Personal revision and destination. Withhold a receipt on an incomplete write. Never substitute readable output for an unavailable encrypted export. |
| 6 | [009 · Manage an account and its sessions](../specs/009-mobile-account-controls/plan.md) | P27–P30 | 004, 007, 008 | An unknown obligation blocks voluntary closure. Recheck coverage, policy version and proof before committing. Mandatory company removal remains independent. |
| 7 | [010 · Recover access and limit device exposure](../specs/010-mobile-access-continuity/plan.md) | P31–P35 | 004, 005, 008, 009 | A missing required proof stops recovery. Apply known exclusions before access or upload. A remote receipt cannot prove deletion from a disconnected device. |
| 8 | [011 · Manage membership, succession and recovery](../specs/011-mobile-family-and-organization/plan.md) | P38–P40 | 007, 009, 010 | Membership, admin status and domain proof grant no Personal data or recovery power. Preserve the current owner until the intended successor separately verifies and accepts. |
| 9 | [012 · Review and fix security findings](../specs/012-mobile-security-fixes/plan.md) | P21–P26 | 005, 006, 009, 010 | The owner controls sign-in, challenges, website submission and vault save. The assistant receives no candidate or protected input. A dismissed alert supplies no mitigation evidence. |
| 10 | 026 · Set up and recover a wallet | W01–W03 | Independent | A key proof alone cannot establish human presence, a verified claim or ongoing authority. Never move a device-bound credential. Keep the source until verified destination use and a separate removal choice. |
| 11 | 027 · Register agents and delegate work | W04–W06 | 026 | A missing comparison blocks use without asserting drift. A confirmed change invalidates affected authority and descendants. Require explicit human issuance before resuming under a changed composition. |
| 12 | 028 · Protect and contain agents | W07–W10 | 027 | A local hold does not prove provider sign-out or retirement. Keep the affected branch held until required evidence exists and review each eligible restoration separately. |
| 13 | 029 · Decide and audit agent requests | W11–W14 | 026, 027, 028 | Recheck authority at use. Only a matching broker receipt can establish broker completion. Separate admission, bounded delivery, later hold and any outstanding provider action. |
| 14 | [013 · Connect passkey and agent sign-ins](../specs/013-mobile-wallet-handoffs/plan.md) | X01–X02 | 004, 005, 009, 026, 027, 028, 029 | Leave standalone password use available by explicit choice. A wallet match cannot sign in, and a wallet decision alone cannot admit an agent. Refuse mismatches before credential retrieval or upstream contact. |

## Local packages

Worktree branch `define-mobile-onboarding`. Feature numbers remain provisional until a delivery checkout is authorized. The planning review did not select a feature for implementation. Brett separately approved the 14 task lists on 2026-12-28 for design and specification only.

| Plan | Phase 0 | Phase 1 | Stories | Checks |
| --- | --- | --- | ---: | ---: |
| [004-mobile-onboarding](../specs/004-mobile-onboarding/plan.md) | [Research](../specs/004-mobile-onboarding/research.md) | [Model](../specs/004-mobile-onboarding/data-model.md) · [Interactions](../specs/004-mobile-onboarding/contracts/interactions.md) · [Quickstart](../specs/004-mobile-onboarding/quickstart.md) | 3 | [79](../specs/004-mobile-onboarding/acceptance.md) |
| [005-mobile-vault-items](../specs/005-mobile-vault-items/plan.md) | [Research](../specs/005-mobile-vault-items/research.md) | [Model](../specs/005-mobile-vault-items/data-model.md) · [Interactions](../specs/005-mobile-vault-items/contracts/interactions.md) · [Quickstart](../specs/005-mobile-vault-items/quickstart.md) | 3 | [83](../specs/005-mobile-vault-items/acceptance.md) |
| [006-mobile-organization-and-search](../specs/006-mobile-organization-and-search/plan.md) | [Research](../specs/006-mobile-organization-and-search/research.md) | [Model](../specs/006-mobile-organization-and-search/data-model.md) · [Interactions](../specs/006-mobile-organization-and-search/contracts/interactions.md) · [Quickstart](../specs/006-mobile-organization-and-search/quickstart.md) | 3 | [67](../specs/006-mobile-organization-and-search/acceptance.md) |
| [007-mobile-sharing](../specs/007-mobile-sharing/plan.md) | [Research](../specs/007-mobile-sharing/research.md) | [Model](../specs/007-mobile-sharing/data-model.md) · [Interactions](../specs/007-mobile-sharing/contracts/interactions.md) · [Quickstart](../specs/007-mobile-sharing/quickstart.md) | 3 | [47](../specs/007-mobile-sharing/acceptance.md) |
| [008-mobile-data-portability](../specs/008-mobile-data-portability/plan.md) | [Research](../specs/008-mobile-data-portability/research.md) | [Model](../specs/008-mobile-data-portability/data-model.md) · [Interactions](../specs/008-mobile-data-portability/contracts/interactions.md) · [Quickstart](../specs/008-mobile-data-portability/quickstart.md) | 3 | [31](../specs/008-mobile-data-portability/acceptance.md) |
| [009-mobile-account-controls](../specs/009-mobile-account-controls/plan.md) | [Research](../specs/009-mobile-account-controls/research.md) | [Model](../specs/009-mobile-account-controls/data-model.md) · [Interactions](../specs/009-mobile-account-controls/contracts/interactions.md) · [Quickstart](../specs/009-mobile-account-controls/quickstart.md) | 3 | [62](../specs/009-mobile-account-controls/acceptance.md) |
| [010-mobile-access-continuity](../specs/010-mobile-access-continuity/plan.md) | [Research](../specs/010-mobile-access-continuity/research.md) | [Model](../specs/010-mobile-access-continuity/data-model.md) · [Interactions](../specs/010-mobile-access-continuity/contracts/interactions.md) · [Quickstart](../specs/010-mobile-access-continuity/quickstart.md) | 3 | [64](../specs/010-mobile-access-continuity/acceptance.md) |
| [011-mobile-family-and-organization](../specs/011-mobile-family-and-organization/plan.md) | [Research](../specs/011-mobile-family-and-organization/research.md) | [Model](../specs/011-mobile-family-and-organization/data-model.md) · [Interactions](../specs/011-mobile-family-and-organization/contracts/interactions.md) · [Quickstart](../specs/011-mobile-family-and-organization/quickstart.md) | 4 | [49](../specs/011-mobile-family-and-organization/acceptance.md) |
| [012-mobile-security-fixes](../specs/012-mobile-security-fixes/plan.md) | [Research](../specs/012-mobile-security-fixes/research.md) | [Model](../specs/012-mobile-security-fixes/data-model.md) · [Interactions](../specs/012-mobile-security-fixes/contracts/interactions.md) · [Quickstart](../specs/012-mobile-security-fixes/quickstart.md) | 4 | [99](../specs/012-mobile-security-fixes/acceptance.md) |
| [013-mobile-wallet-handoffs](../specs/013-mobile-wallet-handoffs/plan.md) | [Research](../specs/013-mobile-wallet-handoffs/research.md) | [Model](../specs/013-mobile-wallet-handoffs/data-model.md) · [Interactions](../specs/013-mobile-wallet-handoffs/contracts/interactions.md) · [Quickstart](../specs/013-mobile-wallet-handoffs/quickstart.md) | 4 | [27](../specs/013-mobile-wallet-handoffs/acceptance.md) |

## Joint review

Review each proposed sequence against the [eight shared decisions](mobile-speckit-handoff.md#joint-decisions) and the [original route map](mobile-speckit-handoff.md#reused-routes). The links below open local source cases. The companion index links the other side.

| Interface | Check together | Expected boundary |
| --- | --- | --- |
| Phone and vault | [M06-09](../openspec/changes/define-mobile-onboarding/specs/mobile-onboarding/spec.md#scenario-m06-09-expire-a-verification-during-a-silent-check) · [M09-03](../openspec/changes/define-mobile-onboarding/specs/mobile-vault-directory/spec.md#scenario-m09-03-read-the-remaining-time) · [P28-15](../openspec/changes/define-mobile-account-controls/specs/mobile-account-controls/spec.md#scenario-p28-15-lock-without-resetting-verification) | A locked vault and a verified device may coexist. A silent result never resets either deadline. |
| Migration and restore | [M08-10](../openspec/changes/define-mobile-onboarding/specs/mobile-onboarding/spec.md#scenario-m08-10-check-the-local-format-list) · [P36-14](../openspec/changes/define-mobile-data-portability/specs/mobile-data-portability/spec.md#scenario-p36-14-reject-the-wrong-kind-of-archive) · [P37-14](../openspec/changes/define-mobile-data-portability/specs/mobile-data-portability/spec.md#scenario-p37-14-restore-into-a-new-private-copy) · [P31-14](../openspec/changes/define-mobile-access-continuity/specs/mobile-access-continuity/spec.md#scenario-p31-14-identify-the-correct-recovery-material) | Match file purpose and client capability. A recovered copy cannot overwrite Personal or act as a replacement kit. |
| Sharing and groups | [P18-11](../openspec/changes/define-mobile-sharing/specs/mobile-sharing/spec.md#scenario-p18-11-order-the-last-view-against-revocation) · [P19-11](../openspec/changes/define-mobile-sharing/specs/mobile-sharing/spec.md#scenario-p19-11-settle-a-copy-at-closure) · [P20-13](../openspec/changes/define-mobile-sharing/specs/mobile-sharing/spec.md#scenario-p20-13-complete-rotation-before-resuming-writes) · [P38-12](../openspec/changes/define-mobile-family-and-organization/specs/mobile-family-and-organization/spec.md#scenario-p38-12-compare-effective-group-permissions) | Resolve disclosure once. Preserve direct access through group changes. Block writes while a required rotation is incomplete. |
| Ownership and exit | [P27-23](../openspec/changes/define-mobile-account-controls/specs/mobile-account-controls/spec.md#scenario-p27-23-handle-an-unavailable-ownership-check) · [P36-12](../openspec/changes/define-mobile-data-portability/specs/mobile-data-portability/spec.md#scenario-p36-12-reject-a-stale-deletion-export) · [P38-21](../openspec/changes/define-mobile-family-and-organization/specs/mobile-family-and-organization/spec.md#scenario-p38-21-resolve-the-transfer-deadline) · [P38-22](../openspec/changes/define-mobile-family-and-organization/specs/mobile-family-and-organization/spec.md#scenario-p38-22-recheck-a-departing-administrator) | An unresolved transfer blocks voluntary exit. Declining export remains possible. Mandatory removal keeps company custody. |
| Helpers and emergency access | [P33-10](../openspec/changes/define-mobile-access-continuity/specs/mobile-access-continuity/spec.md#scenario-p33-10-distinguish-a-lost-factor-from-a-lost-kit) · [P39-13](../openspec/changes/define-mobile-family-and-organization/specs/mobile-family-and-organization/spec.md#scenario-p39-13-consume-one-approved-recovery) · [P40-12](../openspec/changes/define-mobile-family-and-organization/specs/mobile-family-and-organization/spec.md#scenario-p40-12-set-both-service-deadlines) · [P40-13](../openspec/changes/define-mobile-family-and-organization/specs/mobile-family-and-organization/spec.md#scenario-p40-13-resolve-notice-failure-or-cancellation) | A one-use helper decision cannot replace owner proof. A beneficiary needs valid notices and an independent viewing window. |
| Incidents | [P30-12](../openspec/changes/define-mobile-account-controls/specs/mobile-account-controls/spec.md#scenario-p30-12-deduplicate-private-incident-alerts) · [P21-26](../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#scenario-p21-26-hold-a-previously-eligible-report) · [P21-27](../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#scenario-p21-27-reopen-only-affected-steps) · [P22-26](../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#scenario-p22-26-resume-only-the-original-pending-change) | A corrected report reopens only affected work. A pending password save resumes without a new site submission. |
| Custody and passkeys | W01-12 · W03-15 · [X01-13](../openspec/changes/define-mobile-wallet-handoffs/specs/mobile-wallet-handoffs/spec.md#scenario-x01-13-distinguish-a-lookup-failure-from-absence) · [X01-14](../openspec/changes/define-mobile-wallet-handoffs/specs/mobile-wallet-handoffs/spec.md#scenario-x01-14-reject-a-switched-caller) | Keep separate account check, linking and sign-in decisions. A changed caller gets no result. openWallet retains the private key. |
| Agent admission | W04-14 · W10-11 · W12-15 · W14-10 · [X02-12](../openspec/changes/define-mobile-wallet-handoffs/specs/mobile-wallet-handoffs/spec.md#scenario-x02-12-deny-an-incomplete-admission) · [X02-13](../openspec/changes/define-mobile-wallet-handoffs/specs/mobile-wallet-handoffs/spec.md#scenario-x02-13-reconcile-a-revoked-operation) | No matching broker decision means no dispatch. An admitted operation can yield one bounded outcome after a hold. External sign-out still needs evidence. |

## Review basis

The openPass plans use draft constitution 0.1.0 and the locally cached assembly reference named in Research. The openWallet assembly has no Spec Kit constitution. Its plans follow existing repository guidance, the Q7 contract placement decision and the 017 reference precedent. Its Python and SQLite baseline is for service design exercises. No native wallet framework or live provider is selected.

Both assemblies supplied their own plan template. Each setup used a temporary Spec Kit selection pointing to the existing spec folder. The optional Git commit hooks were skipped. Working checkouts, selected features and assembly pins remain separate from these plans.

The 70 documents comprise 14 plans, 14 research records, 14 data models, 14 interaction contracts and 14 quickstarts. Together they describe 58 logical records, 64 requirement interfaces and 44 fictional walkthrough steps. The quickstarts compare the acceptance maps with OpenSpec. Their walkthroughs describe expected behavior for later qualification.

## Validation results

Local document checks on 2026-12-28 confirmed all 34 predecessor relationships, 45 story outcomes, 64 requirement mappings and 778 distinct scenario IDs. All 14 quickstart commands passed. The combined link check resolved 13,071 local references, including anchors. The original 621 previews still map to 574 distinct destinations and 47 reused routes.

Strict OpenSpec validation passed for each of the 14 mobile changes and for the full sets of 16 openPass and 13 openWallet items. The pinned openWallet check ran offline against the worktree with temporary copies of the committed validator inputs after verifying that only line endings differed. Its five informational length notices concern existing wallet requirements.

The 16 adopted OpenSpec files and 42 approved handoff documents matched their recorded fingerprints. The 43 remaining OpenSpec tasks stay open. No walkthrough, client behavior or product qualification is recorded as passed.

## Decision

**Brett approved all 14 plans without exclusions on 2026-12-28.** “Approved all. Keep it design and spec only.”

This decision covers the technical approach, dependency order, research decisions, data models, service boundaries, interaction contracts and validation guides. Existing design, OpenSpec and handoff approvals remain in effect. The separate task list approval leaves execution, product testing, live operations and release deferred.

### Reviewed files

Both indexes identify the same 70 approved planning documents. Compute SHA-256 over UTF-8 text with LF endings and final newlines retained. Follow the dependency order above. For each feature concatenate `plan.md`, `research.md`, `data-model.md`, `contracts/interactions.md` and `quickstart.md` in that order. Indexes and source specifications are excluded.

**As reviewed** · `f7e94d88cccbe566a01c62e2fbdf0f13adc523fc7dd6dea3ca8d91b073501211`

**With approval recorded** · `24e043ce358125afd37a1781e68f6ea97e1fab018eab54598ed0fb61ed52fc8d`

Within these 70 files only the status line of each `plan.md` changed. The remaining 56 documents are unchanged. Both fingerprints use the same calculation.

### Approved clarification revision

The fingerprints above identify the original approval. Brett approved [A01–A11](mobile-speckit-convergence.md#decisions) on 2026-12-28 for design and specification only. The current planning set uses the same file order.

**After A01–A11** · `9b997d7d365b11235bac3dc34644c0a89aff5e7f34a85d7cf7919452995a094d`

### Readiness decision

[Approved readiness revision](mobile-speckit-readiness.md#approved-revision) · Brett approved R01–R07 for design and specification only on 2026-12-28. The current planning documents apply the approved browser retry, native build evidence, source-only wallet convention, import accounting and separate integration boundaries.

**After R01–R07** · `0e228d6c075fcecea7f428173bb0c9e84b038da9109ea644bbfc55acdfcb353e`
