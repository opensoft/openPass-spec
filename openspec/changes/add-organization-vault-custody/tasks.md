## 1. Establish the scope and the test baseline

- [x] 1.1 Hand off to [Spec Kit 003](../../../specs/003-employee-custody/spec.md) and [its local acceptance map](../../../specs/003-employee-custody/quickstart.md). Map each scenario in [organization custody](specs/organization-vault-custody/spec.md) and [Chromium](specs/chromium-vault-interaction/spec.md) to an acceptance case and identify the responsible service or client.
- [x] 1.2 Set up two disposable stores for the same synthetic identity, a family and two companies. Record separate vault, key, revision and access baselines. Verify that neither existing QA vault is a test target.
- [x] 1.3 Review the recovery authority and key lifecycle. Demonstrate on fixtures how to recover retained company revisions after losing an employee device while denying company recovery of Personal data.

## 2. Resolve memberships and ownership

- [x] 2.1 Implement the scoped directory. Test active, pending, suspended, provider-mismatched and same-email identities, including an exact domain match that grants no access.
- [ ] 2.2 Group Personal under Family for members. Verify organizer denial, explicit household sharing, owner-controlled recovery with any configured approvals, standalone continuity on departure and independence from employer sponsorship.
- [x] 2.3 Provision Employee for each employee in each Business. Save an unshared item and verify company ownership, initial custody, independent grants, storage isolation and rejection when recovery protection is unavailable.
- [x] 2.4 Enforce grants on the same encrypted item in multiple views. Verify one revision per edit, removal of a grant, remaining group limits, online-only work access and the existing Personal offline limit.

## 3. Recover work and transfer custody

- [x] 3.1 Implement protected Super Admin recovery. Test unshared items, history and attachments without employee participation. Verify denial for ordinary admins, other companies, expired proof, missing reason, lost role and unavailable audit.
- [x] 3.2 Implement custody transfer to an employee or group without displaying the secret. Verify unchanged ownership and item history, preserved eligible grants, explicit permission changes and rejection of stale or out-of-scope targets.
- [x] 3.3 Revoke company access on departure and retain affected items in the recovery queue. Test immediate denial before reassignment, last group member removal, key rotation before writes, refusal of an unapproved Personal transfer and continued independent access elsewhere.
- [x] 3.4 Interrupt and retry a bulk transfer, then delete the departed account. Verify per-item results, no orphaned items or duplicate outcomes, credential rotation flags and a protected audit free of secrets.

## 4. Qualify the picker and rollback

- [ ] 4.1 Verify the hierarchy, independent locks, accessible controls and ownership notices on web, desktop and mobile. Check destination changes with openWallet unavailable and confirm no passkey material enters the vault.
- [ ] 4.2 Test the native Chromium toolbar, inline picker and search with same-site logins in two companies. Confirm a single explicit save or update creates one revision and a switch or withdrawal prevents stale return, save and fill.
- [x] 4.3 Repeat enablement, service switching and rollback against both disposable stores. Compare each with its own baseline and verify no writes to legacy vaults, automatic transfers or lost recovery records. See the [two-store acceptance record](../../../specs/003-employee-custody/quickstart.md#two-store-rollback).
- [ ] 4.4 Attach sanitized acceptance evidence for the supported non-Apple clients. Record deferred platforms separately. Run strict OpenSpec validation and verify the implementation and assembly pins before archival.
