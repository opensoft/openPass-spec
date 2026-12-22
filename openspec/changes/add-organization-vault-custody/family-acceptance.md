# Family custody acceptance

December 22, 2026 UTC · Task 2.2 · Local candidate

The service used separate synthetic sign-ins and temporary SQLite stores.
The browser checks used the web UI and a simulated Android bridge. No
existing QA vault, physical handset, employer account or hosted pilot was
a test target.

## What the member can do

| Scenario | Observation |
|---|---|
| Join and leave | An outstanding invitation left Personal independent. On acceptance My vaults grouped Personal under Family once. Removal returned Personal to its own entry with unchanged device permissions, vault key record and encrypted revision 1. |
| Select a destination | Selecting a group cleared the generated code for the previous choice. The UI named the Family owner before creation. The new vault had one manager. Other eligible members, including the organizer, received no automatic grants. |
| Add a recipient | The named recipient saw a Family entry in the picker only after an explicit grant. The recipient unlocked the same encrypted login with its separate code. A Viewer could read it but could not edit or grant access. |
| Change recipients | The editor showed the owning Family, group and recipient count. A new recipient cleared an open draft before submission. A role change at constant headcount while the request was in flight returned HTTP 409 without another item or revision. See [picker coverage](picker-acceptance.md#picker-coverage). |
| Withdraw membership | The departing creator lost access on recheck. Rejoining did not restore the old grant. The Family retained the item and the remaining manager could read it. Writes and new grants waited for rotation. Incomplete replacement and stale generation failed. |
| Rotate and reopen | The previous code failed. The replacement opened the original password. A separate API check retained the creator and accepted one edit to revision 2, rejecting a repeated edit. The former member reopened Personal with its original passphrase. |
| Recover Personal | An organizer could neither review nor approve. The designated approver could approve but could not retrieve recovery material. A wrong kit left ciphertext unchanged. The owner's kit and new passphrase reopened the same revision 1 after the prior Personal device grant was retired. |
| End sponsorship | Directory offboarding ended the linked benefit and work session. Personal, the Family grant and the recipient's encrypted login remained unchanged. Neither the work identity nor its administrator could read the household item. Reinstating the worker did not grant access. |

## Enforcement and limits

The Family and selected group bind the vault. The group is the custodian.
The account's configured group list limits eligibility. Grants bind to
the active membership and apply to every item encrypted under that vault
key. Group eligibility, organizer status and employment cannot supply a
grant. Create a separate vault for a different audience.

The service creates separate household tables only on explicit creation.
The ordinary shared route cannot open those records or reuse their IDs.
Removing group eligibility at startup retired the grant even after
eligibility returned. Backup restore retained ciphertext, retired the
grants, changed the key generation and held writes. Rejoining after a
restore did not resurrect either account's access.

Keep another manager with the current unlock code. Losing all managers
or restoring the store leaves no automatic way to reestablish management.
This trial proves retention and denial. A separate manager recovery
procedure still needs design and qualification before use with real data.

## Local checks

- `tests/acceptance/standalone-vault-family.test.ts` covers membership,
  explicit access, cross-scope denials, revisions and rotation.
- `tests/acceptance/standalone-vault-family-benefit.test.ts` covers
  independent sponsorship and the two separate accounts.
- `tests/acceptance/standalone-vault-backup.test.ts` covers retirement
  after a configuration change and archive restore.
- `tests/browser/trusted-devices.mjs` passed ten selected Chromium checks.
  The Family grant, household recovery, Family directory, interrupted
  Personal recovery and separate shared-key flows each passed with
  openWallet absent and with its adapter unreachable. All logins were
  disposable. No passkey storage was added.
- The six vault home and picker checks in `tests/browser/vault-sign-out.mjs`
  passed in both Chromium 159 and Firefox 159. Firefox also passed the
  session-expiry and shared permission-change checks in
  `tests/browser/standalone-accessibility.mjs`. These 14 checks cover
  client regressions. The new encrypted sharing flow ran in Chromium.
- Type checking passed. The Node suite passed 157 of 158 tests with the
  optional SSH integration skipped. Three Android header tests passed.

See also [Personal under an active Family](../expand-openpass-password-manager/parity-checklist.md#personal-under-an-active-family)
and [household recovery](../expand-openpass-password-manager/parity-checklist.md#household-recovery-with-a-configured-approver).
Packaged clients, the employee custody branch, hosted acceptance,
release and assembly pins are separate gates.
