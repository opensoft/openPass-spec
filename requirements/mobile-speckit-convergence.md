# openPass mobile Spec Kit design convergence

**A01–A11 approved by Brett · 2026-12-28 · Design and specification only**

[Decisions](#decisions) · [Feature order](#feature-order) · [Revision history](#revision-history) · [Design catalog](mobile-design-catalog.md) · [Task lists](mobile-speckit-tasks.md) · [Planning](mobile-speckit-planning.md) · [Handoff](mobile-speckit-handoff.md) · [Adoption](mobile-spec-adoption.md)

Brett approved all 11 clarifications across the 14 features together. “Approved all. Keep it design and spec only.” The decision covers the rules and planned checks below, with no exclusions. The approved order, release tiers, 64 functional requirements, 45 success criteria and 778 scenario assignments remain in force.

Use the original OpenSpec scenarios with the clarified Spec Kit decisions. Each entry identifies the prior ambiguity, the accepted rule and the outcome to check later. Links open files owned by this repository. For the other product use `opensoft/openWallet-spec/requirements/mobile-speckit-convergence.md`.

## Feature order

| Step | Product | Feature | Needs | Decisions |
| ---: | --- | --- | --- | --- |
| 1 | openPass | [004 · Sign in and open Personal](../specs/004-mobile-onboarding/spec.md#decision-rules) | Independent | [A01](#a01) · [A02](#a02) |
| 2 | openPass | [005 · Save and use private items](../specs/005-mobile-vault-items/spec.md#decision-rules) | 004 | [A03](#a03) · [A04](#a04) |
| 3 | openPass | [006 · Find, organize and recover items](../specs/006-mobile-organization-and-search/spec.md#decision-rules) | 004, 005 | [A04](#a04) |
| 4 | openPass | [007 · Share a login or a vault](../specs/007-mobile-sharing/spec.md#decision-rules) | 004, 005 | [A05](#a05) |
| 5 | openPass | [008 · Move and back up Personal](../specs/008-mobile-data-portability/spec.md#decision-rules) | 004, 005, 006 | [A02](#a02) · [A06](#a06) |
| 6 | openPass | [009 · Manage an account and its sessions](../specs/009-mobile-account-controls/spec.md#decision-rules) | 004, 007, 008 | [A07](#a07) |
| 7 | openPass | [010 · Recover access and limit device exposure](../specs/010-mobile-access-continuity/spec.md#decision-rules) | 004, 005, 008, 009 | [A06](#a06) |
| 8 | openPass | [011 · Manage membership, succession and recovery](../specs/011-mobile-family-and-organization/spec.md#decision-rules) | 007, 009, 010 | [A08](#a08) |
| 9 | openPass | [012 · Review and fix security findings](../specs/012-mobile-security-fixes/spec.md#decision-rules) | 005, 006, 009, 010 | [A07](#a07) · [A09](#a09) |
| 10 | openWallet | 026 · Set up and recover a wallet | Independent | [A01](#a01) |
| 11 | openWallet | 027 · Register agents and delegate work | 026 | [A10](#a10) |
| 12 | openWallet | 028 · Protect and contain agents | 027 | [A10](#a10) |
| 13 | openWallet | 029 · Decide and audit agent requests | 026, 027, 028 | [A10](#a10) · [A11](#a11) |
| 14 | openPass | [013 · Connect passkey and agent sign-ins](../specs/013-mobile-wallet-handoffs/spec.md#decision-rules) | 004, 005, 009, 026, 027, 028, 029 | [A01](#a01) · [A10](#a10) · [A11](#a11) |

## Decisions

### A01

**Separate account sign-in from saved-login lookup** · Medium priority · Approved

**Reviewed gap** · Account sign-in can happen before Personal exists. The later lookup requires an unlocked login. The provider task describes a status check but leaves the handoff between these purposes implicit.

**Decision** · Bind the optional account ceremony to the current provider, account attempt and intended subject. Reserve saved-login lookup for the opted-in, unlocked context. Only openWallet can confirm a check-only binding, approve a separate opaque credential reference or answer a fresh platform request. A lookup cannot do any of those things.

**Planned check** · Start without a vault. Cancel the provider return and retain the other permitted methods. Later, expire the lookup at 60 seconds or switch account. Clear its status without linking, signing in or treating failure as absence.

- **004 · openPass** · [define-mobile-onboarding](../openspec/changes/define-mobile-onboarding/design.md) · [FR-004](../specs/004-mobile-onboarding/contracts/interactions.md#fr-004) · [M04-03](../openspec/changes/define-mobile-onboarding/specs/mobile-onboarding/spec.md#scenario-m04-03-use-an-openwallet-passkey) · [T008](../specs/004-mobile-onboarding/tasks.md) · [Check](../specs/004-mobile-onboarding/quickstart.md#approved-clarification-checks)
- **026 · openWallet** · `define-mobile-wallet-workflows` · FR-001 · W01-12 · T006, T010
- **013 · openPass** · [define-mobile-wallet-handoffs](../openspec/changes/define-mobile-wallet-handoffs/design.md) · [FR-001](../specs/013-mobile-wallet-handoffs/contracts/interactions.md#fr-001) · [X01-13](../openspec/changes/define-mobile-wallet-handoffs/specs/mobile-wallet-handoffs/spec.md#scenario-x01-13-distinguish-a-lookup-failure-from-absence) · [X01-14](../openspec/changes/define-mobile-wallet-handoffs/specs/mobile-wallet-handoffs/spec.md#scenario-x01-14-reject-a-switched-caller) · [T005, T007, T010](../specs/013-mobile-wallet-handoffs/tasks.md) · [Check](../specs/013-mobile-wallet-handoffs/quickstart.md#approved-clarification-checks)

### A02

**Reconcile imports across both entry points** · Medium priority · Approved

**Reviewed gap** · The reader list is shared. Both workflows also describe retry, but neither task says how a first-run import is recognized from Settings.

**Decision** · Use one import operation and one reviewed row identity per destination and review version, independent of entry point. Setup consumes the common import contract. A later Settings visit must resolve a pending operation before retrying its rows. Preserve Start empty when the reader is unavailable.

**Planned check** · Lose the reply after one row commits. Reopen from Settings. Count that row once, reconcile unknown rows and require a new decision for a changed destination revision.

- **004 · openPass** · [define-mobile-onboarding](../openspec/changes/define-mobile-onboarding/design.md) · [FR-008](../specs/004-mobile-onboarding/contracts/interactions.md#fr-008) · [M08-07](../openspec/changes/define-mobile-onboarding/specs/mobile-onboarding/spec.md#scenario-m08-07-reconcile-an-interrupted-import) · [M08-10](../openspec/changes/define-mobile-onboarding/specs/mobile-onboarding/spec.md#scenario-m08-10-check-the-local-format-list) · [T012](../specs/004-mobile-onboarding/tasks.md) · [Check](../specs/004-mobile-onboarding/quickstart.md#approved-clarification-checks)
- **008 · openPass** · [define-mobile-data-portability](../openspec/changes/define-mobile-data-portability/design.md) · [FR-001](../specs/008-mobile-data-portability/contracts/interactions.md#fr-001) · [P36-02](../openspec/changes/define-mobile-data-portability/specs/mobile-data-portability/spec.md#scenario-p36-02-commit-a-reviewed-selection) · [P36-08](../openspec/changes/define-mobile-data-portability/specs/mobile-data-portability/spec.md#scenario-p36-08-reconcile-a-partial-import) · [T003, T005, T007](../specs/008-mobile-data-portability/tasks.md) · [Check](../specs/008-mobile-data-portability/quickstart.md#approved-clarification-checks)

### A03

**Block capture when Android caller proof changes** · High priority · Approved

**Reviewed gap** · The caller check and the later save decision sit in separate tasks. A one-time imported transfer could be mistaken for permission to capture or write.

**Decision** · Check the approved package, current signer, form and account before showing matches and again before use. A mismatch blocks fill and capture. A transfer needs its own current authorization, unexpired handoff, passphrase and single system use. A separate writable-vault decision is required for any save.

**Planned check** · Replace the signer between selection and return. Show no new matches, fill nothing and offer no capture. A valid transfer alone also leaves the vault unchanged.

- **005 · openPass** · [define-mobile-vault-items](../openspec/changes/define-mobile-vault-items/design.md) · [FR-003](../specs/005-mobile-vault-items/contracts/interactions.md#fr-003) · [P06-05](../openspec/changes/define-mobile-vault-items/specs/mobile-vault-items/spec.md#scenario-p06-05-verify-the-android-app) · [P06-09](../openspec/changes/define-mobile-vault-items/specs/mobile-vault-items/spec.md#scenario-p06-09-save-a-new-login) · [T005, T009, T010](../specs/005-mobile-vault-items/tasks.md) · [Check](../specs/005-mobile-vault-items/quickstart.md#approved-clarification-checks)

### A04

**Keep revision history inside its source vault** · Medium priority · Approved

**Reviewed gap** · Saved item names the vault and item separately. Revision names only the item. The reference does not say whether the vault is implicit.

**Decision** · Define Revision.item ID as a reference to the same vault and item as Saved item. Bind restore to that vault, its current head and current field permissions. A reference that cannot establish the original scope is ineligible.

**Planned check** · Give two vaults the same local item label and identifier. Switch vaults or change the head during review. Reject the stale restore without revealing restricted values or changing either history.

- **005 · openPass** · [define-mobile-vault-items](../openspec/changes/define-mobile-vault-items/design.md) · [FR-005](../specs/005-mobile-vault-items/contracts/interactions.md#fr-005) · [P08-13](../openspec/changes/define-mobile-vault-items/specs/mobile-vault-items/spec.md#scenario-p08-13-protect-a-preexisting-restricted-field) · [T003, T016](../specs/005-mobile-vault-items/tasks.md) · [Check](../specs/005-mobile-vault-items/quickstart.md#approved-clarification-checks)
- **006 · openPass** · [define-mobile-organization-and-search](../openspec/changes/define-mobile-organization-and-search/design.md) · [FR-005](../specs/006-mobile-organization-and-search/contracts/interactions.md#fr-005) · [P15-06](../openspec/changes/define-mobile-organization-and-search/specs/mobile-organization-and-search/spec.md#scenario-p15-06-restore-without-rewriting-history) · [T016, T017](../specs/006-mobile-organization-and-search/tasks.md) · [Check](../specs/006-mobile-organization-and-search/quickstart.md#approved-clarification-checks)

### A05

**Name the destination of a saved share** · Medium priority · Approved

**Reviewed gap** · Independent copy.created item ID describes a creation only. The approved outcome also allows a deliberate update to an existing item.

**Decision** · Use destination item ID for either committed result and distinguish created, updated, skipped and unresolved. An update requires the selected item and reviewed revision. Only a confirmed commit links to a saved item. Update the model and its T009 field reference together.

**Planned check** · Choose an existing record, lose the write reply and close the source link. Look up the same save without rereading the share. A committed update links to the original item once. A non-commit creates no copy.

- **007 · openPass** · [define-mobile-sharing](../openspec/changes/define-mobile-sharing/design.md) · [FR-003](../specs/007-mobile-sharing/contracts/interactions.md#fr-003) · [P19-08](../openspec/changes/define-mobile-sharing/specs/mobile-sharing/spec.md#scenario-p19-08-resolve-a-possible-duplicate) · [P19-09](../openspec/changes/define-mobile-sharing/specs/mobile-sharing/spec.md#scenario-p19-09-confirm-the-independent-copy) · [P19-11](../openspec/changes/define-mobile-sharing/specs/mobile-sharing/spec.md#scenario-p19-11-settle-a-copy-at-closure) · [T009, T012](../specs/007-mobile-sharing/tasks.md) · [Check](../specs/007-mobile-sharing/quickstart.md#approved-clarification-checks)

### A06

**Apply travel exclusions before sync** · High priority · Approved

**Reviewed gap** · Ordinary conflict review preserves edits. A received travel exclusion removes them. The return task requires fresh online authority but leaves fresh offline enrollment implicit.

**Decision** · Apply current registration, travel policy and permissions before comparing or uploading queued revisions. Remove excluded drafts on receipt. Preserve only permitted encrypted work under ordinary expiry. Exiting travel requires a fresh online check. Offline use then requires separate new enrollment.

**Planned check** · Reconnect with a pending edit and a mandatory exclusion. Expect no upload or preview of that edit. Confirm exit online and keep offline access unavailable until enrollment succeeds.

- **008 · openPass** · [define-mobile-data-portability](../openspec/changes/define-mobile-data-portability/design.md) · [FR-002](../specs/008-mobile-data-portability/contracts/interactions.md#fr-002) · [P37-08](../openspec/changes/define-mobile-data-portability/specs/mobile-data-portability/spec.md#scenario-p37-08-resolve-concurrent-edits) · [T015](../specs/008-mobile-data-portability/tasks.md) · [Check](../specs/008-mobile-data-portability/quickstart.md#approved-clarification-checks)
- **010 · openPass** · [define-mobile-access-continuity](../openspec/changes/define-mobile-access-continuity/design.md) · [FR-004](../specs/010-mobile-access-continuity/contracts/interactions.md#fr-004) · [FR-005](../specs/010-mobile-access-continuity/contracts/interactions.md#fr-005) · [P34-13](../openspec/changes/define-mobile-access-continuity/specs/mobile-access-continuity/spec.md#scenario-p34-13-reconcile-a-lost-sync-reply) · [P35-15](../openspec/changes/define-mobile-access-continuity/specs/mobile-access-continuity/spec.md#scenario-p35-15-receive-a-travel-exclusion-on-reconnect) · [T016, T019, T020](../specs/010-mobile-access-continuity/tasks.md) · [Check](../specs/010-mobile-access-continuity/quickstart.md#approved-clarification-checks)

### A07

**Deduplicate incident notices by affected site** · Medium priority · Approved

**Reviewed gap** · Private alert identifies the incident and revision. The delivery limit is per affected site, which can include multiple logins.

**Decision** · Scope optional generic updates by account, incident, private site reference and material revision. Derive the site privately or carry an opaque reference. Keep mandatory notices independent. Reading or withholding an alert cannot resolve a finding.

**Planned check** · Replay one revision affecting two logins at site A and one at site B. Each eligible site can receive at most one generic update. No site or login appears in public text. Replaying the revision adds none.

- **009 · openPass** · [define-mobile-account-controls](../openspec/changes/define-mobile-account-controls/design.md) · [FR-004](../specs/009-mobile-account-controls/contracts/interactions.md#fr-004) · [P30-12](../openspec/changes/define-mobile-account-controls/specs/mobile-account-controls/spec.md#scenario-p30-12-deduplicate-private-incident-alerts) · [T011, T014](../specs/009-mobile-account-controls/tasks.md) · [Check](../specs/009-mobile-account-controls/quickstart.md#approved-clarification-checks)
- **012 · openPass** · [define-mobile-security-fixes](../openspec/changes/define-mobile-security-fixes/design.md) · [FR-001](../specs/012-mobile-security-fixes/contracts/interactions.md#fr-001) · [P21-22](../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#scenario-p21-22-apply-a-material-update-once) · [T019, T022](../specs/012-mobile-security-fixes/tasks.md) · [Check](../specs/012-mobile-security-fixes/quickstart.md#approved-clarification-checks)

### A08

**Separate release notices from closure notices** · High priority · Approved

**Reviewed gap** · The model says a failed mandatory dispatch closes the attempt without disclosure. A closure message may fail after a beneficiary has already viewed data.

**Decision** · Require authoritative inbox and verified-email dispatch evidence for each due stage through release before disclosure. Withhold on uncertainty. A confirmed missing dispatch ends that attempt. After release, close access on revocation or deadline even if the closure notice is unresolved. Preserve the actual viewing record.

**Planned check** · Lose the release receipt and show nothing. Let an earlier cancellation win. In a separate released case, lose the closure receipt. End access on time, retain the unresolved notice and never claim prior views were recalled.

- **011 · openPass** · [define-mobile-family-and-organization](../openspec/changes/define-mobile-family-and-organization/design.md) · [FR-003](../specs/011-mobile-family-and-organization/contracts/interactions.md#fr-003) · [P40-06](../openspec/changes/define-mobile-family-and-organization/specs/mobile-family-and-organization/spec.md#scenario-p40-06-check-waiting-and-alert-policy) · [P40-12](../openspec/changes/define-mobile-family-and-organization/specs/mobile-family-and-organization/spec.md#scenario-p40-12-set-both-service-deadlines) · [P40-13](../openspec/changes/define-mobile-family-and-organization/specs/mobile-family-and-organization/spec.md#scenario-p40-13-resolve-notice-failure-or-cancellation) · [P40-14](../openspec/changes/define-mobile-family-and-organization/specs/mobile-family-and-organization/spec.md#scenario-p40-14-close-a-beneficiary-view) · [T020, T021, T023](../specs/011-mobile-family-and-organization/tasks.md) · [Check](../specs/011-mobile-family-and-organization/quickstart.md#approved-clarification-checks)

### A09

**Expire only the pending password candidate** · Medium priority · Approved

**Reviewed gap** · The instruction to retire expired recovery material is broader than the weak-password scenario. It could be read to include recovery codes or a kit.

**Decision** · Limit expiry cleanup to the protected replacement candidate on the originating device. Reconcile the original save separately. Keep kits, recovery codes and the existing login intact. Require acceptance evidence and a separate authorized save before recording progress.

**Planned check** · Expire a candidate while the site outcome is unknown. Discard that candidate, keep the finding open and offer a private site check. No automatic submission, replacement or recovery-factor change follows.

- **012 · openPass** · [define-mobile-security-fixes](../openspec/changes/define-mobile-security-fixes/design.md) · [FR-002](../specs/012-mobile-security-fixes/contracts/interactions.md#fr-002) · [FR-004](../specs/012-mobile-security-fixes/contracts/interactions.md#fr-004) · [P24-11](../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#scenario-p24-11-retire-an-expired-replacement) · [P22-26](../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#scenario-p22-26-resume-only-the-original-pending-change) · [T007, T008, T012](../specs/012-mobile-security-fixes/tasks.md) · [Check](../specs/012-mobile-security-fixes/quickstart.md#approved-clarification-checks)

### A10

**Spend the last shared use once** · High priority · Approved

**Reviewed gap** · Use one operation identity and one authoritative consumption decision. Delegation checks the live chain. Task use coordinates a single atomic debit by the consuming authority. The broker requires the matching decision and independently enforces its own limits at durable admission. It never debits that allowance again. A hold or missing proof before admission prevents dispatch.

**Decision** · Use one operation identity and one authoritative consumption decision. Delegation checks the live chain. Task use obtains the consuming authority’s atomic result. The broker verifies that same result and its own limits before durable admission, without charging the ancestor again. Missing proof or a pre-admission hold stops dispatch.

**Planned check** · Race two children for the final use and lose the winner’s reply. Allow at most one debit and one dispatch. Resolve the original result only. A later hold prevents new use and cannot turn an unknown provider result into confirmed closure.

- **027 · openWallet** · `define-mobile-agent-management` · FR-003 · W06-09 · T018
- **028 · openWallet** · `define-mobile-agent-protection` · FR-004 · W10-11 · T007
- **029 · openWallet** · `define-mobile-agent-oversight` · FR-001, FR-002 · W11-10, W12-15 · T006, T009
- **013 · openPass** · [define-mobile-wallet-handoffs](../openspec/changes/define-mobile-wallet-handoffs/design.md) · [FR-002](../specs/013-mobile-wallet-handoffs/contracts/interactions.md#fr-002) · [X02-07](../openspec/changes/define-mobile-wallet-handoffs/specs/mobile-wallet-handoffs/spec.md#scenario-x02-07-require-both-decisions) · [X02-13](../openspec/changes/define-mobile-wallet-handoffs/specs/mobile-wallet-handoffs/spec.md#scenario-x02-13-reconcile-a-revoked-operation) · [T017, T019](../specs/013-mobile-wallet-handoffs/tasks.md) · [Check](../specs/013-mobile-wallet-handoffs/quickstart.md#approved-clarification-checks)

### A11

**Bind broker approval to tenant and expiry** · High priority · Approved

**Reviewed gap** · The governing broker rule already binds issuer, tenant and freshness. The mobile decision lists request and limits without making those checks explicit. The tenant on the separate passkey ceremony cannot supply broker authority.

**Decision** · Compare the applicable issuer, tenant and earliest effective expiry from current authoritative evidence alongside the existing decision fields. Reject missing, mismatched or expired evidence before retrieval. Bind the admission record to the verified decision without recording secrets.

**Planned check** · Keep the item and destination fixed. Change only the tenant or issuer, or let the shortest limit expire before admission. Each case must yield zero credential reads, upstream calls and successful-use receipts.

The existing issuer and tenant checks are governed by [exact broker authorization](../openspec/specs/agent-credential-broker/spec.md#requirement-exact-agent-authorization). The mobile review cannot expand that authority.

- **029 · openWallet** · `define-mobile-agent-oversight` · FR-002 · W12-15 · T003, T009
- **013 · openPass** · [define-mobile-wallet-handoffs](../openspec/changes/define-mobile-wallet-handoffs/design.md) · [FR-002](../specs/013-mobile-wallet-handoffs/contracts/interactions.md#fr-002) · [X02-07](../openspec/changes/define-mobile-wallet-handoffs/specs/mobile-wallet-handoffs/spec.md#scenario-x02-07-require-both-decisions) · [X02-12](../openspec/changes/define-mobile-wallet-handoffs/specs/mobile-wallet-handoffs/spec.md#scenario-x02-12-deny-an-incomplete-admission) · [T013, T017](../specs/013-mobile-wallet-handoffs/tasks.md) · [Check](../specs/013-mobile-wallet-handoffs/quickstart.md#approved-clarification-checks)

## Revision history

These fingerprints describe the A01–A11 revision. The subsequent [Approved readiness revision](mobile-speckit-readiness.md#approved-revision) records the current fingerprints, including revised test paths and planned commands.

The 16 adopted OpenSpec source files and the scenario maps retain their approved text. The revision adds decisions to the feature specifications, aligns the interaction contracts and logical models, and records the corresponding checks in the quickstarts. Original approval records remain in their phase indexes.

The 58 records now contain **347 logical fields**. A05 renames the Independent copy field to `destination item ID` and distinguishes `save outcome`. A11 names `issuer`, `tenant` and `effective expiry` on Broker decision. A07 derives the private site reference from the affected logins. These are design constraints. No storage format or wire protocol changes are authorized.

The same fingerprints apply in both repositories. Compute SHA-256 over the UTF-8 text with LF line endings and final newlines retained. Follow the original file order in each linked index. The indexes themselves are excluded.

| Document set | Original approval | After A01–A11 |
| --- | --- | --- |
| [OpenSpec](mobile-spec-adoption.md#reviewed-text) | `ebd211cf85b9d9f46c5cdc46a0ca1bdef7e9865ee6a2a9d3a5ad7b8b4afa591a` | `ebd211cf85b9d9f46c5cdc46a0ca1bdef7e9865ee6a2a9d3a5ad7b8b4afa591a` |
| [Handoff](mobile-speckit-handoff.md#reviewed-drafts) | `a27c21cd33ff7ab2bfc2791421e106356bee1dfe76997387adca1c6d7c6df762` | `2167bdfde086a885f1d26cdc15cdbc0b30c1e2ae70ce4312c40cca5e56bba78d` |
| [Planning](mobile-speckit-planning.md#reviewed-files) | `24e043ce358125afd37a1781e68f6ea97e1fab018eab54598ed0fb61ed52fc8d` | `9b997d7d365b11235bac3dc34644c0a89aff5e7f34a85d7cf7919452995a094d` |
| [Tasks](mobile-speckit-tasks.md#reviewed-files) | `60f3fc88e471c1ca2ab62e3979dfcc6ecfcb624b699749864425ac24bbb1ca18` | `9735e1fed12229dd4db49ca328f2051cac14c8b9c44115f43db0015f96a50ca3` |

## Scope of approval

The 302 Spec Kit tasks remain unchecked. Their identifiers, order, file lists and verification commands are unchanged. All 43 outstanding OpenSpec tasks remain open. Product testing, implementation, deployment and release remain deferred. The planned checks above carry no product evidence.

This is the design decision record for later reconciliation. Code-level Spec Kit convergence follows a separately authorized implementation run. Nothing in this approval starts that work.
