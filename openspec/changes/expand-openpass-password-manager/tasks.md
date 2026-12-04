## 1. Verify the baseline and approve the foundation design

- [x] 1.1 Inventory published 1Password Personal, Families, Teams, Business, and Developer workflows. Verify every parity row names a source, plan, platform, owner, and test. See the [parity checklist](parity-checklist.md).
- [ ] 1.2 Review human vault key ownership, sync, offline limits, device enrollment, and recovery. Record the agreed design and threat model. See [S02 passphrase rotation evidence](parity-checklist.md#standalone-vault-passphrase-rotation-evidence), [S04 trusted browser evidence](parity-checklist.md#standalone-trusted-browser-evidence), and [S05 emergency kit evidence](parity-checklist.md#standalone-emergency-kit-evidence) for the standalone development slices.
- [ ] 1.3 Define standalone and integrated profiles. Document how each profile rolls back and which acceptance suite it runs.

## 2. Build the standalone human vault

- [ ] 2.1 Implement encrypted vault and versioned item APIs. Test independent tenant roles and storage-only access to encrypted data. See [S01 storage evidence](parity-checklist.md#standalone-storage-isolation-evidence) for the personal vault. Shared vaults and multi-role qualification remain open.
- [ ] 2.2 Implement credential types, authorized reveal, search, and item history. Verify a representative create, edit, reveal, delete, and restore sequence.
- [ ] 2.3 Implement human sign-in and standalone recovery. Test provider-held passkey sign-in, lost-device recovery, and denial of an unauthorized recovery actor. See [S03 provider assurance and lock evidence](parity-checklist.md#standalone-provider-assurance-and-lock-evidence) and [S05 emergency kit evidence](parity-checklist.md#standalone-emergency-kit-evidence) for the standalone browser slices.
- [x] 2.4 Implement password generation, save, and autofill in the first supported browser client. Test origin binding and field selection. See the [V09 browser evidence](parity-checklist.md#standalone-password-workflow-evidence).
- [ ] 2.5 Add desktop and mobile client support in separate platform slices. Run the applicable save, fill, unlock, and recovery tests for each client.
- [ ] 2.6 Implement offline edits and synchronization. Test consistent reads after reconnection and recoverability of concurrent versions. The [V10 browser evidence](parity-checklist.md#standalone-offline-login-evidence) covers the personal login slice. Other item types and production client qualification remain open.
- [ ] 2.7 Implement shared vault membership, scoped item links, and guest permissions. Test expiry, revocation, and audit. See [S09 shared vault evidence](parity-checklist.md#standalone-shared-vault-evidence) for online login sharing, single-vault guests, and revocation. See [S10 item link evidence](parity-checklist.md#standalone-item-link-evidence) for recipient-scoped login links.
- [ ] 2.8 Implement supported import and export paths. Verify per-item outcomes, idempotent retries, and exact results for a mixed credential migration. See [S11 vault migration evidence](parity-checklist.md#standalone-vault-migration-evidence) for the Chromium personal vault.
- [ ] 2.9 Run standalone acceptance with openWallet unavailable. Record which human workflows passed through each normal client entry point. See [V11 browser evidence](parity-checklist.md#standalone-accessible-client-evidence) for the verified development profile and remaining client checks.

## 3. Complete business, developer, and agent workflows

- [ ] 3.1 Implement organization roles, policies, SSO, and provisioning. Test deprovisioning, tenant isolation, and configured offline access limits. See [A06 family sponsorship evidence](parity-checklist.md#standalone-family-sponsorship-evidence) for work-linked onboarding and personal account continuity, [A04 directory lifecycle evidence](parity-checklist.md#standalone-directory-lifecycle-evidence) for directory activation, retry and suspension, [A03 configured-provider evidence](parity-checklist.md#standalone-configured-provider-sign-in-evidence) for standalone sign-in and fallback, [A02 organization access evidence](parity-checklist.md#standalone-organization-access-evidence) for the online shared-vault policy slice, [A01 family membership evidence](parity-checklist.md#standalone-family-membership-evidence) for the family development slice, [S06 scoped recovery evidence](parity-checklist.md#standalone-household-and-organization-recovery-evidence) for static recovery roles and [S07 travel evidence](parity-checklist.md#standalone-travel-evidence) for static travel management.
- [ ] 3.2 Implement security findings, reports, and audit delivery. Test scoped visibility, subscriber delivery, and absence of raw credentials from outputs. See [A05 reports and SIEM evidence](parity-checklist.md#standalone-organization-reporting-evidence) for the scoped report and pull feed, and [S08 credential health evidence](parity-checklist.md#standalone-credential-health-evidence) for on-demand Chromium personal-vault checks.
- [ ] 3.3 Implement audited CLI and SDK access and secret references. Verify narrow access and a representative IDE, shell, and CI integration. See [D01 developer environment evidence](parity-checklist.md#standalone-developer-environment-evidence) for the attended local terminal slice and [D02 application API evidence](parity-checklist.md#standalone-application-api-evidence) for scoped Node reads and credential rotation. See [D03 attended developer task evidence](parity-checklist.md#attended-developer-task-evidence) for the metadata plan and approved subprocess.
- [ ] 3.4 Implement SSH and Git signing and service credential use in separate slices. Test caller identity, signing scope, and audit in each slice. See [D04 service account evidence](parity-checklist.md#standalone-service-account-evidence) for the scoped CI fixture.
- [ ] 3.5 Implement policy-controlled browser sign-in for agents. Test refusal for unknown origins, missing authority, and requests outside an approved scope.
- [ ] 3.6 Run the existing exact-version, wallet proof, revocation, and audit checks in both profiles. Verify invalid authority causes zero credential reads and zero upstream calls.

## 4. Integrate openWallet passkeys

- [ ] 4.1 Pin the released openWallet handoff contract through its assembly. Verify account binding, supported contract versions, and allowed reference fields.
- [ ] 4.2 Add passkey linking and provider handoff to a login item. Test mismatched accounts and origins, unlinking, and provider outage.
- [ ] 4.3 Run integrated acceptance for creation, use, eligible sync and sharing, migration, and recovery on each claimed platform.

## 5. Qualify parity

- [ ] 5.1 Link each claimed baseline workflow to platform-specific acceptance evidence and publish outstanding gaps in the parity register.
- [ ] 5.2 Verify standalone and integrated release candidates with existing broker acceptance and security regressions. See [S12 backup and recovery evidence](parity-checklist.md#standalone-encrypted-backup-and-recovery-evidence) for the standalone database drill and [A07 support and assurance evidence](parity-checklist.md#standalone-support-and-assurance-evidence) for candidate and escalation evidence.
