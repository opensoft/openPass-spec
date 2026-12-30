## Context

Phase 3 qualifies a private credential broker for one pinned GitHub Actions workflow and one repository metadata operation. The current operator console provides write-only enrollment, credential metadata, grant assignment, lifecycle controls, and audit history. This change adds everyday human use and administration as well as broader developer workflows. The openWallet companion change supplies the passkey provider capability.

## Goals

- Ship a standalone human password manager with website and app autofill and independently supported sign-in, device enrollment, and recovery.
- Reach functional 1Password feature parity across the integrated openPass and openWallet experience with recorded acceptance evidence.
- Preserve auditable agent delegation as the way workloads use credentials under a holder's authority.
- Support one login item that can show a password and an authorized openWallet passkey reference.

## Decisions

1. **Use distinct paths for human and agent use.** A human uses a vault session with item permissions, user verification for sensitive actions, and an authorized client. A workload uses the broker path with workload identity, a current grant, and an exact-request wallet proof. A human item becomes eligible for agent use only by an explicit enrollment and scoped grant. Each path keeps its own audit of actor, item, action, and result.
2. **Support standalone openPass.** Sign-in, vault use, autofill, sync, sharing, migration, recovery, and non-wallet administration can be deployed without openWallet. Passkey sign-in to openPass works through a configured identity provider and its allowed passkey providers. If a workload grant or proof provider is unconfigured or unavailable, the broker denies agent use. The openWallet integration can supply those proofs from a separate managed signer.
3. **Encrypt human vaults and isolate custody.** Define client-side encryption for vault secrets and sensitive metadata, scoped sharing keys, enrollment and recovery controls, offline unlock, and durable item versions. Keep workload custody and audit scoped to the broker profile. Select vault encryption, key recovery, and enterprise access policies in the foundation tranche and verify them before client rollout.
4. **Keep passkey private material in openWallet.** Store only the wallet provider and contract version, an opaque credential reference, and authorized display and relying-party metadata in openPass. Protect those fields as vault metadata. OpenPass hands off to the wallet through a supported host integration. OpenWallet independently validates the caller, account, origin, and user interaction and completes the native passkey ceremony. Use the contract published by the openWallet assembly. A missing wallet or incompatible contract disables the integrated action and preserves vault access.
5. **Give migration an explicit boundary.** OpenPass migrates supported non-passkey records and reports outcomes per item. Passkey transfer travels through an authorized provider-to-provider exchange handled by openWallet. Surface actionable steps for unsupported providers, nontransferable credentials, and incomplete migrations. Treat import retries as idempotent and avoid destructive replacements without confirmation.
6. **Qualify functional parity with a maintained register.** Start with the published 1Password Individual, Families, Teams, Business, and Developer workflows reviewed November 30, 2026. Register each workflow with a source, plan and platform applicability, openPass or openWallet owner, acceptance test, and evidence. Update the register when the baseline changes. An outstanding baseline workflow remains a parity gap until it has verified evidence.



### Personal vault and organization navigation

After sign-in, **My vaults** lists the owner's locked Personal vault and
current shared memberships. The service must confirm that the owner has
no Personal vault before setup is available. **Create personal vault**
and **Add vault** lead to the same passphrase form. Cancel clears both
fields. An existing Personal vault is marked **Already added**. Family,
Business, Join organization and Accept invitation are previews only.
Selecting Personal uses the existing device or passphrase unlock path.
The Android account-device client starts with the directory. Selecting
Personal reveals its unlock options, while the padlock retains the authorized
device shortcut. Back to My vaults clears the form. Locking returns to the
directory. Neither displaying the list nor checking a device opens a vault.
Use the signed-in directory response to label the existing Personal
controls under an active Family. Keep one set of controls so delayed
membership data preserves focus and lock state. Explain that only the
owner controls Personal. A pending invitation or a removed membership
cannot supply the label. Clear it on lookup failure, sign-out and when
leaving the home view. Keep unrelated shared vaults outside Family.
Group businesses under Companies and organization entries under
Organizations. The isolated QA preview may show inert sample rows after
a successful directory lookup. Samples never enter the membership
model or the vault picker.
Entering either chooser does not change the active vault or grant access.
The list displays no item contents or counts derived from encrypted data.

With organization selection enabled, the organization-vault-custody
capability groups Personal under Family when applicable. Each Business
has a separate company-owned Employee vault for each employee.
Displaying an existing Personal vault under Family preserves its keys
and contents. This navigation change requires no data migration or
additional identity provider.
Keep the separate shared vault link for the Personal-only MVP.
Offline Mode opens the existing offline workflow for the personal
vault. Entering the menu never enables offline access.

The account menu displays the verified sign-in's preferred user name,
then its display name if needed, and finally the configured account
subject. These are presentation choices. Use the existing issuer,
tenant, subject and provider binding for authorization. Clear the
displayed identity when the session ends. Keep the current vault and
its lock state separate from the device verification result.

**Later organization registration.** Add vault will let an owner create
an organization or request membership in one. Associate each organization
with its own stable identifier and groups. Verify control of the
organization domain before enabling discovery. A verified email with an
exact matching domain can suggest a join request under the organization's
registration policy. Completing registration still requires the
organization's membership decision. Apply group and role grants
separately. A matching address alone grants no membership, vault keys
or access to Personal. An organization switch must clear the prior
vault context and require authorization for the destination.

### Deployment profiles, rollback, and acceptance

**Standalone.** Deploy the vault with the configured identity provider and no openWallet adapter or enrolled wallet connection. The human vault handles passwords, versioned items, offline access, sharing, migration, and recovery independently. A provider-held passkey used for sign-in follows that provider's policy. Keep workload credential admission closed when the broker lacks its configured grant or proof provider.

If a standalone change must roll back, suspend affected writes and reconcile pending online writes and offline drafts. Restore the last validated compatible server and client revisions while preserving the current database and key-wrap generation. If a rollback needs a database restore, use the encrypted backup procedure to verify the receipt, stage the restored database under a startup hold, and retire and re-establish access as required before reopening. Requalify provider sign-in, vault unlock, revision readback, and recovery against the selected rollback revision. [Standalone vault and restore procedure](https://github.com/opensoft/openPass-code/blob/b94b983eaa6ca6525bf0bc390976cb776cb5795b/docs/standalone-vault.md).

**Integrated.** Run the standalone vault with an explicitly enabled wallet adapter for enrolled holders. Pin the released openWallet contract and verify the provider, account, exact origin, and supported version. Vault items may hold encrypted opaque bindings or references. OpenWallet retains passkey private keys, lifecycle, sync, and recovery. If workloads use wallet-issued grants or proofs, qualify the broker and its independent custody and approval gates separately.

If the integration must roll back, disable the adapter and holder connection, withdraw any affected workload route and revoke the affected assignment and grant before retiring its provider credential. Reconcile all admitted work and keep custody audit evidence. The standalone vault can then serve ordinary items using its existing data and key wraps. Preserve encrypted wallet references for explicit local unlinking or later re-enrollment. Re-enable a wallet integration only after the contract and denial cases pass again. [Pilot stop and reconciliation procedure](https://github.com/opensoft/openPass-code/blob/b94b983eaa6ca6525bf0bc390976cb776cb5795b/docs/phase3-pilot-operations.md).

| Profile | Acceptance suite |
| --- | --- |
| Standalone | Run `npm run typecheck`, `npm test`, and `npm run test:a11y` in the pinned code repo. Use the standalone browser, vault and backup tests for provider sign-in, unlock, reveal, encryption and version history, authorized sharing, offline sync, and recovery. Run `npm run test:chromium-native` in a headed supported Chromium build for the native extension popup. Qualify Windows desktop and mobile clients independently before making platform claims. |
| Integrated | Run the standalone suite and the wallet reference and wallet-confirmed availability browser cases. Repeat the lookup case with the released openWallet provider fixtures via `OPENWALLET_FIXTURE_PYTHON` and `OPENWALLET_FIXTURE_ROOT`. Exercise exact-account and origin checks, unsupported versions, wallet outage, local unlink, and the return to the standalone profile. For workload delegation, run `node tests/qualification/run-pilot.ts` and the exact-version, admission, revocation, and audit fixtures in `npm test`. Live provider, native handoff, and broker pilot qualification require their own acceptance evidence. |

### Standalone vault threat model

The trusted client processes plaintext only after unlock. A configured identity provider authenticates the user to the service. The client unwraps the personal vault data key using the independent vault passphrase or the approved device flow below. The service and storage operators hold ciphertext, wrapped keys, and the operational metadata needed for authorization, synchronization, and audit. OpenWallet retains passkey private material. A linked passkey does not grant access to the vault key.

| Threat | Control and verification | Remaining exposure |
| --- | --- | --- |
| A storage operator or a database, journal, or backup compromise | The client encrypts private fields and summaries. Authenticated encryption binds ciphertext to its vault, item, revision, and field group. The storage tests cover personal items, attachments, collections, and current shared logins. [Storage evidence](parity-checklist.md#standalone-storage-isolation-evidence) | Storage exposes required operational metadata. An offline attacker can attempt to guess a weak vault passphrase. A compromised deployment that serves malicious client code can capture future unlocks. |
| A stolen provider session or access from another tenant | The service checks the issuer, tenant, subject, and applicable role before returning ciphertext or allowing writes. Personal vault decryption also requires the vault passphrase or a verified, enrolled device. Shared vaults retain their separate key requirements. [Provider assurance](parity-checklist.md#standalone-provider-assurance-and-lock-evidence) · [Shared roles](parity-checklist.md#standalone-shared-vault-evidence) | A compromised unlocked client can expose plaintext. Removing a shared role stops subsequent online access, while previously copied shared material can survive removal. |
| Loss of a browser that has enrolled for offline access | An explicit enrollment scopes refresh and sync to the owner's vault. Local storage retains a wrapped key and encrypted data. A current session and enrollment proof authorize synchronization, and the expected revision protects concurrent writes. The browser clears usable state after it observes denial or removal. [Trusted browser evidence](parity-checklist.md#standalone-trusted-browser-evidence) · [Offline synchronization](parity-checklist.md#standalone-offline-login-evidence) | A disconnected Chromium profile can use its last successful snapshot within its 24-hour window. A person who controls the local profile or extracted ciphertext can circumvent the browser timer. Enrollment does not establish hardware-backed trust. |
| Lost vault passphrase, or abuse of recovery by an approver | The owner signs in through the configured provider and supplies the active emergency kit to open the recovery capsule locally. Where managed recovery applies, a separate in-scope approver grants access to the recovery flow and receives no kit or key. Recovery replaces the wrap, consumes the kit, and retires prior openPass sessions and offline enrollments. [Emergency kit evidence](parity-checklist.md#standalone-emergency-kit-evidence) · [Managed recovery](parity-checklist.md#standalone-household-and-organization-recovery-evidence) | Recovery preserves the data key. Earlier copied wraps and ciphertext can outlive recovery. The identity provider owns recovery of the sign-in account. |

These are the acceptance boundaries for the standalone development profile. Production client qualification and independent assurance stay in the parity register.

#### Approved standalone release policies

The project owner approved the three policies below on December 9, 2026 for the first standalone release. The development column describes the earlier assembly pin. The [integrated candidate](parity-checklist.md#phase-5-integration-checks) adds separate verification of the policy controls.

| Decision | Verified development behavior | Approved release policy and acceptance |
| --- | --- | --- |
| Personal offline access | An owner explicitly enrolls a browser. The 24-hour window starts at the last successful authorized snapshot refresh. A disconnected browser can still use its encrypted copy until the deadline. The server refuses refresh and sync after it observes removal. The browser treats a backwards clock or observed revocation as unavailable for offline unlock. | Retain the opt-in 24-hour maximum for personal vaults. Keep shared vaults online. Where policy requires immediate revocation, use an online-only deployment until that policy can disable offline enrollment and use. Verify that denied enrollment cannot create a snapshot and that a removed browser cannot refresh or sync. |
| Removal from a shared vault | Revocation takes effect on the next authorized request, including in an already signed-in session. The client locks the affected view when it next checks access. Removal leaves the existing shared data key and previously distributed copies in place. | Perform immediate online revocation. Require a fresh shared data key before resuming writes after a member with key access is removed. At rotation, distribute the new key only to currently authorized members and re-encrypt the retained current items. Require evidence that an old key cannot decrypt a post-rotation item. Account for retained history and backups under the old key, and treat copied plaintext or ciphertext as potentially exposed. |
| Recovery after suspected data-key exposure | Emergency-kit recovery replaces the passphrase wrap for the existing data key. It consumes the kit and retires old openPass sessions and offline enrollments. The same data key still opens the retained encrypted items. | Use ordinary emergency-kit recovery for a lost passphrase. For suspected data-key exposure, qualify a separate incident procedure that retires access, transitions retained vault contents to a new data key, replaces the emergency kit, and rotates affected credentials at their relying services. Verify a new-key restore and denial with the retired key. Keep prior copies within the incident and retention scope. |

The review used the code pinned by assembly `d17469544c9609ff1aebc7d01fd26c1c13f3d1c5`. Seventeen local acceptance tests passed for standalone storage, offline sync and expiry, organization policy, and recovery. Two Chromium tests passed for organization policy changes in an already-open shared vault and the offline deadline with directory suspension. These results support the development behavior column. Release acceptance still requires implementing and verifying the remaining controls in the approved policy column. [Pinned acceptance tests](https://github.com/opensoft/openPass-code/tree/97eccd68fc7bf282ec02c35db8afe734e3bef6db/tests/acceptance) · [Pinned Chromium fixtures](https://github.com/opensoft/openPass-code/blob/97eccd68fc7bf282ec02c35db8afe734e3bef6db/tests/browser/standalone-accessibility.mjs)

### Standalone passphrase rotation

Enrollment creates a P-256 signing key for a new personal vault. The trusted browser stores the private signer under the encrypted vault data key and the service stores its public coordinates with the wrapped key. The service requires a signed update for the exact vault, current generation, and new wrapping bytes, in addition to an owner session and same-origin request validation. One transaction advances the key generation and records the audit event. Without a registered verifier, older vaults keep their existing unlock and the rotation endpoint refuses them.

A passphrase change rewraps the original data key with a fresh salt and nonce. It preserves item ciphertext, encrypted drafts, and the rotation signer. A browser that sees a changed wrap must unlock with the current passphrase before resuming offline use or sync. Its offline cache need only retain the current wrapped data key. Earlier backups and disconnected copies can still contain the old wrap. Data-key replacement, a reviewed device-bound factor, and recovery require separate lifecycle decisions.

### macOS desktop development slice

The macOS development build produces a local `.app` bundle. Its launcher passes the canonical HTTPS loopback address and a private origin-specific profile to the installed browser as separate process arguments. Browser certificate validation and the vault's existing sign-in, idle lock, and emergency-kit recovery apply. The launcher handles only navigation and profile selection. openWallet retains passkey storage.

The hosted test runs the executable inside the bundle and verifies the standalone vault in the browser app window it opened. It uses synthetic data, a disposable identity provider, and a separate profile for the recovery check. Developer ID distribution, native autofill, and OS-backed unlock have separate acceptance requirements.

### Windows desktop development slice

A Windows executable launches the system-installed Microsoft Edge browser in
app mode. It selects a dedicated local browser profile for the exact canonical
HTTPS IPv4 loopback origin configured by the owner. It passes the destination
and profile to Edge as separate process arguments. Browser certificate
validation and the current OIDC redirect and vault session flows apply.
The standalone server stays independently managed. The launcher neither
receives identity tokens nor handles decrypted vault contents. openWallet
retains passkey storage.

The app uses the existing vault UI for save, unlock, and recovery. Native
autofill, OS-backed unlock, signed distribution, and platform accessibility
qualification remain open. Mobile has its own platform slice.

### Linux desktop development slice

The Linux launcher starts Chromium in app mode for the configured HTTPS vault on `127.0.0.1`. It uses a private profile under the user's XDG state directory, keyed by the exact origin so that different vault ports do not share browser state. It calls Chromium with an argument list and preserves the installed browser's certificate validation. The browser runs the same standalone vault UI and identity-provider flow. openWallet retains passkey storage.

The Linux desktop test invokes the executable launcher under a hosted Linux display. It checks that unsafe inputs stop before browser launch and that the normal entry point supports save, search, lock, unlock, emergency-kit recovery in a fresh profile, and sign-out. Linux system-wide autofill, OS-backed unlock, and signed distribution have separate acceptance requirements.

### Mobile development slice

The standalone vault serves a same-origin web app manifest and install icons
for mobile Home Screen use. The entry point opens the existing vault service
at its configured HTTPS origin and preserves browser TLS validation and
provider sign-in. A paired Android development device can reach the existing
loopback listener using explicit USB forwarding. A separate reachable
deployment and device qualification are required for normal mobile rollout.

Installed touch profiles lock and clear their protected views when they
observe backgrounding. The entry point adds no root service worker and leaves
encrypted offline storage opt-in. App-store packaging and native platform
acceptance stay open for the applicable devices. OpenWallet retains passkey
storage.

### iPhone password AutoFill

The iPhone development client uses a native AutoFill extension for passwords.
Both mobile export formats check the current session, platform permission and
active item revision before encryption and again before download. If a second
device saves a new password during export, the owner must refresh and select
the current login. A session change clears the unlocked view and requires sign-in.
Organization and managed travel accounts are excluded from this slice. The
copy contains the approved HTTPS origin, username and password. The app
accepts the copy for one hour, imports it with a separate transfer passphrase, and keeps only ciphertext in
the data-protected app group. The user enters the passphrase and approves each
fill through the iPhone system picker. The provider matches the most specific
system identifier, using the HTTPS origin for URL requests or the exact host
with the default HTTPS port for domain-only requests. There is no openWallet
dependency. Already exported copies expire locally and can be removed by the
user. Changes to a vault item do not remotely change a saved copy.

### Android password Autofill

The Android development client imports an encrypted copy of one active
personal login revision from the standalone vault. The opt-in web export
checks account policy and the selected revision before and after encrypting.
The copy binds the Android package and current signing certificate to the
authenticated ciphertext and expires after one hour. The app validates the
target and passphrase at import, then keeps the encrypted copy and its target
in app-private storage excluded from backup. The user can remove the local
copy. A vault edit does not recall an already exported copy.

The Android Autofill service uses the system's requesting activity and
Package Manager signing identity. The development client accepts an approved
launchable app with one current signing certificate and an unambiguous native
username and password form. Browser and WebView forms are separate platform
slices. The user enters the transfer passphrase and confirms the specific
request before the service releases a one-time dataset for those fields.
Password transfers work without openWallet. Passkey storage stays in
openWallet.

### Standalone offline development profile

Offline access is opt-in and tied to one personal vault in the browser profile. The service worker serves a versioned static page within its offline scope. It leaves sign-in and API requests on the network. The local database retains the wrapped vault key, encrypted active personal item envelopes and their current attachments, encrypted pending revisions, and sync metadata. Shared vaults stay online. Unlock requires the vault passphrase. The 24-hour offline window starts at the last successful online snapshot refresh.

Sync uses a current signed-in session for the same vault and submits the encrypted edit against its expected item revision. The offline editor preserves a saved attachment unless the user chooses a replacement within the existing 1 MiB limit. The client re-encrypts the file for the new revision, and the server commits the item and file together. An exact retry must match both encrypted values. Rejected drafts remain encrypted locally and can be recovered as new items of the same type with their own separately encrypted attachments. Opening protected fields or downloading a file requires an explicit action. Locking clears disclosure and selection controls. Observed sign-out or authorization denial suspends offline unlock while preserving unsynced ciphertext. This development policy cannot revoke a copy before the device learns of revocation or defend the timer against browser profile tampering. Production device and recovery policy still requires foundation review.

### Standalone browser enrollment

An owner explicitly enables offline access from a signed-in browser and unlocks with the vault passphrase before the client requests enrollment. The service generates a random proof and stores only its hash alongside an opaque identifier and enrollment time. The browser keeps the proof in IndexedDB with the wrapped key and encrypted snapshot. The proof is scoped to offline refresh and sync for the authenticated owner's vault. The service applies the same-origin write checks, serializes enrollment removal with offline revisions, and records enrollment and removal in the vault audit. Existing encrypted drafts survive upgrade and require one online enrollment before the new browser client permits offline unlock.

The owner can review and remove enrolled profiles from the standalone offline page. Removed proofs cannot refresh access or submit offline revisions. The client rechecks on open, unlock, sync, reconnect, and at 30-second intervals while the offline view is open and connected. Observed removal clears the working key and visible values, suspends offline unlock, and preserves encrypted drafts. The original disconnected lease is subject to the local 24-hour deadline. Another profile and ordinary provider-authenticated online sessions continue independently. Re-enrollment is explicit and still requires the passphrase. This browser model relies on profile integrity. Platform-backed local unlock, stronger device trust and lost-device recovery are separate qualification work. Passkey custody remains with openWallet.

### Standalone personal emergency kit

An owner with key rotation enabled can prepare an emergency kit with their current vault passphrase or an authorized Android phone. The client generates a random 256-bit code and a P-256 kit signer. The code wraps the existing vault data key and the kit signer's private key in an AES-GCM capsule bound to the vault ID and the kit public key. The owner views or downloads the code and confirms saving it outside openPass before activating the kit. The service stores the capsule and public verifier and requires the existing vault signer to approve the exact enrollment or retirement. The client retains a pending code only until activation, cancellation, or lock, apart from the file the owner downloads. The cryptographic operations use [Web Crypto](https://www.w3.org/TR/webcrypto/).

A replacement browser signs in through the configured provider, opens the current capsule locally with the code, and signs the exact replacement key wrap with both the kit signer and the existing vault signer. A vault-generation check serializes kit activation, retirement, ordinary passphrase rotation, and recovery. Ordinary passphrase rotation preserves the active kit. Successful recovery preserves the original data key and versioned ciphertext. It commits the replacement wrap, consumes the kit, revokes all offline enrollments, and records the audit event together. The running standalone service then invalidates the owner's other openPass sessions. Provider accounts and their sign-in methods follow the provider's recovery policy.

This development profile covers Chromium and rotation-enrolled personal vaults. A disconnected or previously copied vault can retain older encrypted copies, and recovery does not replace the underlying data key. Native clients, recovery of the identity-provider account, stronger key replacement, legacy vault enrollment, and household or organization recovery need separate qualification. Passkey storage remains with openWallet.

### Phone emergency kit setup

A verified account device and a separate current Personal grant are both required. The first Android system prompt proves possession for a one-use kit operation. The client opens the signed Personal envelope, prepares the recovery capsule and signs a new envelope for the next vault generation. Only the owner sees the code. A saved copy needs explicit confirmation before activation. A second system prompt tests the proposed envelope against the vault signing key before submission. The server binds the signed kit to the one-use renewal ticket, rechecks both authorizations and commits the kit and renewed grant together. If the write fails, the database rolls both back. No other phone inherits a permission. Ordinary passphrase enrollment and actual recovery retain their existing retirement rules.

The initial one-use challenge lasts 90 seconds. The saved activation can resume in the same signed-in context for up to ten minutes. Its locally sealed request contains no recovery code. Phone setup signs the new capsule with a distinct renewal ticket so the passphrase endpoint cannot accept it. The phone starts its ten-minute limit before requesting the activation challenge. The earlier of the local deadline and the service expiry controls whether the phone can submit. Recheck after delivery, after the five-minute idle lock and after the final system prompt. The service still enforces its own deadline.

Ordinary activity keeps Personal open but cannot renew a pending kit. The setup screen clears the proposed ID, code and saved confirmation at the deadline. The client also checks the deadline before showing, copying, downloading or confirming a kit in case the browser delayed its timer. On resuming a replacement after the idle lock, retain the original deadline and identify the existing active kit separately. Expiry leaves the original kit and device permission in place.

Each kit has a comparison ID. The client and service independently take the first eight bytes of SHA-256 over the UTF-8 string `openpass-kit-id-v1:<x>:<y>` using the kit’s public verification coordinates in base64url. Display the ID in four groups of four uppercase hexadecimal characters. The ID has no authority to recover the vault. It requires no database migration or change to the signed request. Managed vault responses continue to withhold the verifier and capsule.

Show the proposed ID with the code and in the saved file. Show the service-confirmed ID separately in the unlocked vault. If the phone or passphrase activation reply is lost, discard the pending confirmation, lock Personal and ask the owner to keep both copies. Read current metadata on reentry. The previous ID means the previous copy still works. The proposed ID means the replacement took effect. If neither matches or a previous service cannot report the ID, keep the copies and avoid guessing from the active badge alone.

### Standalone household and organization recovery approval

The protected configuration assigns an account to at most one recovery scope. The issuer, tenant, group kind, and group ID must all match. The approver role can review requests for other current members of that scope. The browser displays only the requester identifier in the approval queue. The service checks both members' current configuration at approval and revalidates the approver when the owner completes recovery. A deployment that wants approvers to recover their own vaults needs another approver in that group.

The owner requests approval from the locked recovery screen while signed in. The request names the vault's current key generation and expires after 24 hours. An exact retry returns the current request, and retries of an existing approval by the same approver are idempotent. Passphrase changes, kit replacement, and kit retirement supersede requests from the earlier generation. Ordinary vault and passphrase rotation responses report kit availability while keeping the managed capsule private. The service releases the capsule to the owner only after checking a current approval and audits that release. The member signs the exact recovery request, including the approval ID, with the kit signer and vault signer. The transaction consumes the request, commits the new wrap, retires the kit and trusted offline browsers, and records the completion against the same audit ID as request and approval events.

This development profile adds an approval requirement to owner-held emergency kits. Approval grants no access to the member's vault or kit. Managing live directory membership, recovering without a saved kit, and qualifying native clients and shared vaults remain separate work. Passkeys stay in openWallet.

### Standalone travel restrictions

The development Chromium client has one personal vault. Its owner can exclude that vault through signed-in Travel settings. A separately configured administrator can set managed travel for a selected account in the same issuer, tenant, and organization. Either flag restricts the vault. The active policy withholds vault and key material, item reads and writes, offline enrollment, and recovery while allowing signed-in travel settings and sign-out. Administration grants no access to the member's vault.

During sign-in, apply the travel policy before requesting vault data. Show Travel settings only after the initial locked or travel-restricted view and the session deadline are in place. This keeps the initial lock from invalidating a member list requested from an already visible control. Hide Travel settings and clear the list on sign-out.

Turning on a restriction increments a per-account generation and retires offline enrollments in the same transaction as the policy and audit record. A connected client polling or reconnecting locks and discards the matching offline snapshot, including unsynced drafts. The browser confirms activation with an explanation of this effect. The initiating browser applies the policy from the acknowledged write even if a subsequent status request is unavailable. Travel denials identify the affected vault and generation. A browser can then remove its copy without a second request. When a denial arrives without that metadata, the client suspends offline unlock before attempting to refresh the policy. A stale snapshot is invalidated by the new generation even if the browser missed the active travel window. Encrypted server revisions remain available to the owner after releasing all restrictions. Returning to offline use requires explicit enrollment again.

A disconnected browser can only act when it learns about the policy. Existing offline limits still apply before that point. The workflow does not erase previously copied material or data elsewhere. This slice covers the Chromium web and offline vault, and managed settings for statically configured accounts. Per-vault safe-for-travel selection, shared vaults, directory-managed roles, native clients, and extension qualification remain open. Passkeys stay in openWallet.

### Standalone credential health

The unlocked Chromium online vault scans the current encrypted login list on demand. It checks password length and simple predictable patterns, deduplicates exact passwords using an ephemeral keyed comparison within the scan, and checks optional expiry dates encrypted in login summaries. A site catalog is a bounded, versioned JSON file selected by the owner. Hostname matches are local and exact. The catalog supplies a reported breach date and site support for MFA or passkeys. It cannot determine whether an account already enabled those methods or whether a particular password was exposed.

The scan makes one normal encrypted item-list request to the vault. The browser does not send its comparison values, catalog, matched site names, or findings. Findings remain in the unlocked page and are cleared on lock, sign-out, and item changes. The browser reuses the connected vault's owner session, travel restrictions and lock controls. The scan does not require openWallet. Passkey custody and ceremonies stay in openWallet.

This slice covers active personal logins in the Chromium online vault. Catalog maintenance and automatic updates, password exposure feeds, background alerting, organization and shared-vault reporting, and native and extension qualification remain open.

### Proposed breach response on mobile

Extend the on-demand review above with three linked screens. Monitoring starts off. A manual site catalog remains useful without automatic updates. Never authorize a change or a batch by opening an alert.

| Screen | Entry and decision | Return |
| --- | --- | --- |
| 24B · [Breach monitoring and alerts](specs/password-manager-integrations/spec.md#requirement-breach-monitoring-and-alerts) | Security dashboard or a generic notification. Unlock to see a dated report, affected service, source, scope, possible data types and matching accounts. | Review the source, set a reminder or choose **Secure my accounts**. |
| 24C · [Guided breach mitigation](specs/password-manager-integrations/spec.md#requirement-guided-breach-mitigation) | Review a tailored checklist. Use one-account changes with explicit decisions on the service and in the vault. | Return to the incident with pending, owner-confirmed and independently verified steps distinguished. |
| 24D · [Security incident history](specs/password-manager-integrations/spec.md#requirement-security-incident-history) | Review active and past cases, including dismissed reports and corrections. | Reopen the same case and continue only applicable work. |

**Keep three facts separate.** A trusted public notice establishes a reported incident. A domain match indicates possible exposure for a saved account. Confirmed exposure requires evidence for that specific account or credential. The mitigation status records what the owner has done. It does not change the evidence or imply that a system is secure.

**Source review.** Government advisories and vendor disclosures can inform a later source review. An unverified public post cannot trigger an actionable finding. Prefer a dated source summary inside openPass. Treat links as untrusted and never use an advisory link for login or autofill. The HIBP public full catalog is the approved initial source under the policy below. Source validation and notification delivery still require acceptance before activation.

**Approved initial source: Have I Been Pwned (HIBP) public breach catalog.** Brett approved this source policy on December 28, 2026 UTC. Fetch the complete unauthenticated [catalog](https://haveibeenpwned.com/API/V3#GettingAllBreaches) without a `Domain` filter, an account query, a breached-domain query, a password query or an API key. Do not transmit saved sites, account names or passwords to HIBP. Match saved sites only on the authorized device; do not expose a general catalog search or redistribute the full catalog. HIBP's `Domain` names the primary website; it does not establish coverage of every subdomain or prove that a saved account was exposed. Use the stable `Name` for incident identity, `AddedDate` for newly added notices, and `ModifiedDate` to detect corrections to older notices. A latest-breach check cannot replace a full refresh for modifications.

**Draft owner control.** Personal starts with automatic local checks off. The unlocked owner can opt in and choose manual, daily or weekly full audits; the public catalog's daily refresh remains separate from that choice. The client rereads the encrypted owner policy and current eligible login scope before each scheduled check. A one-minute wake-up timer only runs while the page is visible and Personal remains unlocked; checks pause during vault selection and device approval. A lock or sign-out cancels the in-flight source request and clears the timer; denial of monitoring-setting access stops further checks without implying that all vault access was revoked. Unlocking again permits catch-up when due. The owner can turn off automatic checks without deleting incident history or disabling an explicit manual audit. The draft adds a separate per-installation notice choice after monitoring opt-in. It requests operating-system permission only from that action and encrypts the target choice. The control and its alert delivery path remain unqualified and undeployed. Do not enable a live recurring fetch or notification channel until hosted browser and physical Android acceptance pass.

#### Cross-vault full-audit completion

The Personal timer and the foreground Family, shared and Employee checks are partial implementations of the full-audit requirement. At the start of an account-wide request or a due cycle, enumerate the current authorized Personal, Family, independent shared and Employee-company scopes. Check every eligible active login in each scope with a current complete catalog, then recheck the scope inventory, membership, item revision and effective audience before reporting completion. Keep exact covered domains, findings, last attempt and last complete result encrypted in the scope that owns them; a Personal policy must not become a store for Family, shared or company domains. A summary may name an authorized scope and its pending or completed state without moving its domains or incident ciphertext into another vault. Do not claim an account-wide last complete time from a Personal result or from selected-scope results if another eligible scope was locked, unavailable, skipped, changed during the run or not yet visited. Show those scopes as pending or incomplete and offer a route to unlock and resume. A daily or weekly cycle catches up per scope when current authorization and its key are available; it never decrypts a locked vault in the background. Turning monitoring off stops scheduled checks and external alerts across scopes while leaving explicit manual review and encrypted incident history available. A stale catalog, interrupted write, membership withdrawal, company grant change or shared-key rotation must leave the affected scope pending without crediting an all-clear. Reuse one current credential-free public catalog snapshot, but keep incident cases, audit coverage and notification decisions under each scope's own custody. Acceptance must include the same report in Personal, Family, an independent shared vault and two Employee companies; a reader-only scope, locked and offline catch-up, item and scope changes during fetch, removal and rotation, duplicate notices, and a fresh scope added between enumeration and completion.

For Employee, a receipt covers one signed-in person's current company view rather than every company item. Bind its ciphertext to the company scope, an opaque person identifier, the receipt version and a stable digest of that person's effective visible inventory and audience. Keep the key wrapped by the company recovery key. A changed grant, group membership, item revision or company scope makes the historical receipt pending and withholds its decryption key from the ordinary reader; a new authorized audit may replace it. Validate the inventory digest and receipt version atomically with the final write. A reader-only item remains skipped, so it cannot be counted as completed coverage. This per-person custody still needs cross-scope scheduling and final acceptance.

**Read-only coverage heads.** A currently signed-in and authorized client may inspect a Family, independent shared or Employee coverage head without unlocking that vault. The head reports only whether encrypted coverage exists, its version, a current-inventory match, writer eligibility and an opaque digest; it never reports covered sites, findings, audit time or completion. A head match alone never authorizes an account-wide all-clear. For Family and shared vaults, the digest binds destination, vault, key generation, rotation hold, Family audience and sorted item IDs and revisions. An older receipt without this digest remains historical and pending until a fresh authorized audit. For Employee, the head binds the signed-in person's effective company inventory and grants and stays pending for reader-only access. Current sign-in and membership gate every head read; Employee also requires current assurance. Denial or an unavailable head is pending. After each vault's decrypted receipt is checked, the coordinator must re-enumerate authorized scopes and recheck every head before reporting account-wide completion. This head protocol is a prerequisite for scheduling and final reconciliation, which remain open.

**Personal coverage head.** A signed-in Personal owner may read only receipt presence, version, writer eligibility and an opaque digest of the current item IDs, revisions, archive state and vault-key state. The final encrypted audit write supplies the full sorted item inventory; the service checks it in the same transaction as the receipt version and stores the digest. A settings-only or older write without that inventory retains its ciphertext as history but clears current coverage. Existing database rows gain a nullable digest and remain pending until a fresh audit. A new item, revision, archive change, removal, or key change makes the head stale. The head has no sites, findings, audit time or decrypted result. The coordinator must still decrypt the Personal receipt and compare a fresh head at final reconciliation.

**Account-wide reconciliation gate.** A local coordinator may report completion only after every scope in the initial authorized directory has a decrypted complete receipt from the current catalog and this request. Re-enumerate the directory after all scope checks; an added or removed scope invalidates the account-wide result. Recheck each Family, shared and Employee head and require its current writer eligibility, version and digest to match the head captured with that scope's receipt. Recheck Personal's current item scope separately. A head without a decrypted complete receipt is always pending. Return only scope names and pending reasons in a cross-vault summary; never return another vault's domains or findings. A fresh catalog fetched after the request began is valid when its timestamp precedes each recorded audit. The local reconciliation gate is implemented and tested; foreground orchestration, scheduled catch-up and live acceptance remain open.

**Same-tab foreground progress.** An explicit Personal audit begins a same-tab navigation record after enumerating the authorized scopes. Bind it to the current signed-in account and session; store only scope identifiers, the public catalog timestamp, and opaque current head versions and digests after each owning vault has decrypted and checked its own complete receipt. Bind each entry to the exact saved receipt version. Never copy covered domains, findings, decrypted receipts, item fields, account credentials or per-scope audit times into this record. An incomplete or unavailable scope stays pending, and a changed catalog invalidates earlier scope progress. Sign-out discards the record. The record is navigation progress only: even when all scopes have been visited, show final directory and inventory reconciliation as pending. A foreground final check must confirm the public snapshot is still current, re-enumerate memberships before and after rereading every head, and require all head versions and digests to match their recorded values. It reports only a current result, without persisting an account-wide last-complete time. Its loss or corruption cannot produce an all-clear.

**Scheduled navigation start.** When an opted-in Personal audit becomes due while the owner is present and Personal is unlocked, inventory authorized scopes before the audit and start the same-tab progress record. After the scheduled audit, credit Personal only if its saved encrypted receipt and current inventory head agree. An unavailable directory or incomplete Personal check leaves account-wide coverage pending. Other scopes still require their own unlock and authorized audit; no background process opens a locked Family, shared or Employee vault. This is a navigation and pending-state step toward per-scope catch-up, not a durable account-wide completion record.

**Scheduled scoped write boundary.** The client first decrypts Personal's current monitoring policy while Personal is unlocked and confirms opt-in and due status. A scheduled Family, independent shared or Employee audit binds every incident and coverage write to that exact Personal policy version. The service compares it with the owner's current encrypted-policy version inside each scoped write transaction. An opt-out or any intervening policy change therefore refuses pending scheduled writes, including writes after a public-catalog fetch; the scope remains pending. Explicit manual audits omit this guard and remain available after opt-out. The version guard does not itself start a scheduled scope audit or prove the encrypted policy is enabled. Same-tab catch-up must carry the version from the unlocked Personal decision, recheck current authorization and each scope's own encrypted receipt, and never convert a rejected write into an all-clear.

**Foreground same-tab continuation.** After Personal saves its scheduled receipt, the navigation record advances to that exact encrypted policy version. A pending Family, independent shared or Employee scope cannot start until Personal's complete receipt has been credited. When the owner unlocks that scope in the same signed-in tab, the owning page requires a present, current, writable Personal policy head at the saved version before fetching the credential-free catalog. A changed policy or stale Personal inventory leaves the scope pending; the transactional write check handles a policy change after the head read, and final reconciliation rechecks the inventory. The page records a completed scope only after decrypting its own receipt and matching its current inventory head. Losing same-tab state does not create completion or unlock a scope; restoration requires the fresh checks below.

**Later-tab scheduled catch-up.** On a later Personal unlock, the client may rebuild a pending navigation record from the owner's encrypted complete Personal audit, current policy version and inventory head, a still-current identical public catalog snapshot, and a freshly enumerated authorized directory. It does not restore earlier tab claims for other scopes. When the owner opens a Family, independent shared or Employee vault, that vault decrypts its own historical receipt and rechecks Personal's current policy and inventory head, the receipt's catalog and audit times, and its own current writable inventory head; only a current receipt from the resumed cycle is credited. Opt-out stops scheduled continuation; an older catalog or changed scope remains pending for a new check. The final directory, catalog and head reconciliation remains mandatory and no cross-vault completion record is stored. If the Personal catalog or head is stale, the client cannot resume that cycle. A newer public catalog invalidates earlier credit. Synthetic Chromium and Firefox checks show that, after tab loss or sign-out and fresh sign-in, the owner receives Personal restart guidance, runs a full Personal audit and rechecks the remaining scopes before final reconciliation; the selected weekly schedule stays unchanged. Browser lock and sign-out cancellation of in-flight shared and Employee source checks passed. Disposable Family and independent shared service checks now remove a real key-holding member mid-fetch, refuse incident and coverage writes, deny the removed member, hold further writes until staged rotation, and accept a new current receipt only under the replacement key; the old key cannot decrypt its case. An Employee grant removal mid-fetch also refuses writes and denies the removed reader, while an added grant invalidates the stale audit. Account-wide live-source, alert-delivery and RC1 acceptance remain before task 3.15 closes.

**Unreachable Personal monitoring initialization.** If the first encrypted-policy read fails while Personal is unlocked, no scheduled result is credited. While still visible and unlocked, the client retries after connectivity returns and has a bounded periodic fallback for a lost reconnect signal. Lock and sign-out cancel the retry. Session loss and access denial follow their existing stop paths rather than treating the failure as a source all-clear. A retry rereads the current policy and login scope before any credential-free public-catalog request; it cannot reuse an unverified earlier attempt.

**Interrupted scoped check.** A Family, independent shared or Employee check that loses its public source or protected-service read before current access and inventory are verified cannot save a complete scoped receipt or credit account-wide progress. The owning page reports the check as unfinished. Lock or an observed offline transition aborts the source request and clears the unlocked scope; reconnection alone does not reopen it. When the owner unlocks that same scope again, the scheduled continuation rechecks the current Personal policy head and the scope's own authority before trying the catalog and protected writes. A changed catalog invalidates earlier scope credit and requires Personal coverage to be rechecked; the client must not silently turn an interrupted check into an all-clear.

**Changed-catalog recovery.** If a scoped check uses a newer validated public snapshot, its owning page marks earlier scope credit pending and directs the owner back to Personal. Personal compares its encrypted audit's catalog time with the current local snapshot even when its opaque inventory head is current, and offers the existing explicit full-audit action when they differ. That action starts a fresh same-tab navigation record; the owner must reopen each remaining authorized vault and check its current scope before final directory, catalog and head reconciliation can report completion. The older scope receipts remain historical. A manual recovery does not change the owner's selected daily or weekly schedule, and a lost navigation record cannot silently carry old scope credit forward.

Refresh the full catalog daily when opted in, with a bounded response, one replaceable current snapshot on the authorized device and encrypted owner incident history under the vault key. Bound request time and cancel an in-progress fetch when the vault locks or the audit is abandoned. Treat a snapshot as stale after 48 hours or if its fetch time is in the future. A failed refresh leaves history intact but cannot create new findings from a stale snapshot. Before an actionable alert, validate HTTPS origin, full response, schema, size, freshness, dates, domain mapping and revision order. Hold unverified, fabricated, sensitive and retired records; spam lists, malware campaigns and stealer logs must not be presented as breaches of their listed website. Corrections and retractions preserve the historical case while retiring stale advice. Render a controlled summary, never HIBP's supplied HTML. The incident view must visibly [credit and link HIBP](https://haveibeenpwned.com/TermsOfUse/) beside derived results and identify a modified summary. Send only generic external alerts. The [HIBP terms](https://haveibeenpwned.com/TermsOfUse/) permit the unauthenticated catalog in products while retaining the restriction on a substantially similar breach service; openPass is a private vault response feature. This approval does not enable a live feed, monitoring or notifications until adapter and acceptance checks pass.

**Example.** A fictional Northstar Notes disclosure covers one saved host. A second login at Pine Market shares a password. The alert shows one potentially affected login and one related login to review. It does not report an incident at Pine Market. If a later disclosure adds session exposure, keep prior password changes and reopen the session review. A repeated catalog refresh causes no duplicate alert.

**Decisions and scope.** A wizard follows the individual account flow even when several actions are recommended. The separately approved automatic password upgrades proposal has its own entry, consent and eligibility checks. Any AI navigation aid stays optional and has no authority over credentials or security challenges. Passkeys remain in openWallet. The designs do not enable a feed, send alerts or perform changes.

**Incident response state.** A source adapter must validate the notice and locally match currently authorized active logins before creating response state. Keep the source's notice revision separate from the owner's changing saved-login scope: adding or changing a login cannot masquerade as a corrected disclosure. One notice and affected hostname has one generic alert for each material source revision, with a newly matched hostname alerted once. A correction retains unaffected completed steps and opens only newly applicable or invalidated steps; a retraction retires advice while preserving historical decisions. Read, dismissal and reminder state does not change completion counts. A pending action cannot be retried or set aside until the site is checked unchanged against the current saved-item revision. Store this state encrypted under the selected vault key before offering cross-session history. A source-neutral state model alone does not validate a source, persist history, deliver an alert or authorize a credential change.

**Protected history storage.** Persist each incident as a bounded ciphertext record under the selected vault key, bound to that vault, an opaque incident identifier and a compare-and-swap version. The service may store the opaque identifier and ciphertext version but must not receive the source, affected host, account, report text, action details or notification content. Reads and writes require current vault authorization; a stale write cannot replace another device's progress. Include these records in encrypted backup and verified restore, and re-encrypt them during an incident data-key change. A locked client may show only generic pending status. Catalog validation, retention, alert delivery and owner controls still need separate qualification.

**External alert delivery ledger.** Keep discovered alert keys distinct from delivery. Only an explicit owner alert choice can queue an eligible current finding, including one discovered before opt-in. Encrypt a bounded pending entry and an opaque idempotency token under the owner vault key. Before any operating-system call, use a versioned encrypted write to claim the entry for one opaque channel-and-installation target. Only the acknowledged claimant may send or retry with the same token and replacement tag. A different device or channel cannot take over an uncertain claim; it keeps the in-app case available for owner review. Recheck current consent, unlock, source, scope and adapter availability before sending. On successful operating-system acceptance, save an opaque adapter receipt with a compare-and-swap write before showing the alert as delivered. Never infer delivery from a planned key, pending intent, claim or attempted send. Supersede pending and claimed entries when the source or matched site loses eligibility. The draft wires the cycle to the generic adapters and uses a dedicated browser notification worker that does not fetch or cache vault data. Synthetic delivery and interrupted-receipt checks pass locally; the hosted browser check confirmed a versioned encrypted receipt. Physical Android acceptance and post-unlock routing remain open, so no live channel is enabled.

**First notification channels.** Brett selected browser and Android device notifications for initial S08 qualification. Ask for operating-system notification permission only after an explicit owner choice. Browser notices use a [service-worker registration](https://developer.mozilla.org/en-US/docs/Web/API/ServiceWorkerRegistration/showNotification); Android 13 and later require the [runtime notification permission](https://developer.android.com/develop/ui/views/notifications/notification-permission). Use a stable opaque tag derived from the pending token so an uncertain retry by the same claimed target updates its outstanding notification rather than creating a second one. The adapter may record a receipt only after the OS accepts the generic notice; a denied permission or failed OS call leaves the claim unconfirmed and the in-app notice available. A notification tap returns to the ordinary sign-in entry point, where current authorization, vault unlock and scope are checked before any incident is shown. Do not include the affected site, account, vault or source in notification text, title, tag or deep link. Neither channel is enabled by this design choice.

**Browser return routing.** The worker opens the ordinary vault entry with only a generic review hint. The app removes the hint from the URL, bounds it to the current tab for ten minutes, and never treats it as authorization. After Personal unlock, it rereads the encrypted owner consent and incident history, current public catalog and active saved-login scope. It opens history automatically only for a currently permitted browser installation with a delivered receipt and unchanged eligible case. A locked vault, withdrawn choice or permission, stale catalog or changed scope keeps history closed. This route passed a synthetic Chromium check; Android tap-to-review remains separate physical acceptance work. No live channel is enabled.

**Android return routing.** The native notification starts the existing vault activity with a fixed generic intent extra. The activity loads only the ordinary vault entry with the same generic review hint; exact-entry checks continue to protect the native bridges until the web page removes the hint. A notification return asks the native bridge for current notification status without invoking the permission prompt. The web client applies the same encrypted owner consent, delivered-receipt, catalog and saved-login checks after Personal unlock. A simulated Android bridge and host-side intent contract passed locally. Actual notification taps, background return timing and interrupted delivery still need physical Android acceptance at RC1.

**Device-scoped consent.** Keep alert authorization inside the encrypted owner policy as a bounded list of opaque browser-profile or Android-installation targets. The owner must enable each target explicitly; an operating-system notification grant and an alert choice on a different device are insufficient. A legacy policy without target IDs grants no external delivery. Disabling monitoring clears the target opt-ins, so restarting checks needs fresh device consent; withdrawing a target, signing out or losing current owner access also stops sends without deleting encrypted incident history. Before each platform send, reread the owner policy, current source and saved-login scope under a live unlock, then durably bind the pending alert to the consenting target with a versioned claim. A claimed target cannot migrate to another installation after an uncertain result. Browser opt-in and delivery passed synthetic hosted checks. The Android bridge still needs physical acceptance; post-unlock routing remains a gate before either channel is enabled.

**Target identity.** Generate a random, non-secret UUID for each channel and local installation, independent of the account and vault. For the browser, create or reuse it in an origin-local IndexedDB readwrite transaction so concurrent tabs agree; a separate browser profile gets another ID. For Android, persist it in private app data with backup disabled so app updates keep it but uninstall removes it. A missing or failed target store prevents external sends. The target is included only inside the encrypted claim; the service sees ciphertext and a version. A cleared installation cannot silently take over an older uncertain claim on another target. These storage and bridge paths still need hosted and device acceptance before notification opt-in is exposed.

**Source eligibility after an earlier match.** [HIBP says](https://haveibeenpwned.com/API/V3) a retired breach may remain in its catalog after affected accounts are removed from search results; retirement does not say that the breach was false. When a previously matched entry becomes retired, unverified, otherwise ineligible or absent from a complete catalog refresh, retain the encrypted case and completed actions, mark its source on hold and report incomplete coverage. Do not create a new actionable alert from the held entry. A later qualifying entry clears a revisioned hold only when its source revision advances; an older revision cannot silently restore the case. A newly eligible entry still needs an authorized local site match.

**Source-update archive.** The current incident record keeps a bounded recent sequence for immediate review. On every versioned write, the service archives the prior ciphertext in the same compare-and-swap transaction. The owner can request archived revisions in bounded pages only after current Personal authorization, decrypt them under the vault key after unlock, and reconstruct the full source sequence. Backup and incident restore retain and rekey the archive. A case created before this archive may lack older versions; the view labels that gap instead of claiming completeness. Locked views, external notifications and server audit records never expose the source events.

**Cross-vault incident custody.** The Personal archive above is a first implementation, not a storage location for Family, shared or Employee findings. Give each selected vault its own case identity, ciphertext, version sequence and current-access check. For shared vaults, bind reads to active membership and writes to the existing editor/owner rules; include current and archived incident ciphertext in the required shared-key rotation before writes resume after removing a key-holding member. For Employee, bind a case to the company and affected item, check the item's current effective audience on every read and decision, and retain company-owned history through the existing Super Admin recovery and key lifecycle. Do not expose an Employee case to an unrelated item grantee or another company. A removed member or grantee loses future reads and alert delivery even if a generic notice was already sent. Clearing an open view on revocation cannot erase ciphertext or plaintext copied before revocation. Use separate disposable Personal, Family, shared and two-company fixtures for cross-vault acceptance; compare case IDs, keys, revisions, grants and post-revocation results without using a QA vault.

**Shared incident rotation protocol.** The existing Family/household and shared-key rotation requests each replace at most 100 current item envelopes in one bounded call; neither has archived incident ciphertext. Do not attach an unbounded archive to that request or expose incident writes in either destination until rotation can finish safely. After a key-holding member is removed, keep item and incident writes blocked and assign a new rotation epoch. Let the current manager or owner stage re-encrypted current items, current cases and every archived case revision in bounded pages, each bound to the epoch, old key generation and exact row identity and version. A further membership removal invalidates the staged epoch. The service sees ciphertext only. Finalization must verify that the staged set exactly covers the unchanged active row set, then atomically switch the active ciphertext set and key wrap to the new generation before unblocking writes; a missing page, changed row, failed check or interrupted finalization leaves the old active set and the rotation-required block intact. Retire the old active set only after the switch. Reads and notifications still require current membership during staging. Test interruption after each page, a second removal, duplicate and missing rows, stale generations, and complete current-plus-archive rekey before allowing a Family or shared incident route.

**Interrupted client staging.** Re-encryption uses fresh random nonces, so a browser that loses an accepted page reply cannot recreate identical staged ciphertext after restart. Before requesting a reset, the browser confirms that the saved replacement code opens the staged key wrap. The service authorizes a reset only for the current manager or owner at the same removal epoch, old key generation and staged-key digest, and deletes only the staged copy. Every page and finalization also pins that digest so concurrent attempts cannot mix ciphertext encrypted under different replacement keys. The client then stages every current item, case and archived revision again in bounded pages. Reset never changes active ciphertext, the data-key wrap or the removal write hold. A stale epoch, lost manager authority or an unconfirmed final switch must fail closed; the replacement code remains the recovery path for a later attempt.

### Proposed automatic password upgrade execution

An adapter qualifies one exact HTTPS origin and a versioned password-change flow, including the site rules, account check, submission and outcome verification. A reviewed fixture must prove the site's maximum supported length or mark it unknown, allowed characters, required composition and MFA behavior. An unknown maximum uses the owner's strong default within known rules. An adapter cannot follow a redirect to another origin or claim support merely from a catalog entry. A login without a qualified adapter stays in the guided flow.

Before each account check, change submission, MFA response, or outcome check, the adapter rechecks the approved vault, item revision, account, exact document origin, and adapter version. An MFA response additionally requires the unconsumed current challenge for that same target and document, before its deadline. This scope check does not itself grant permission to send a password: the client must also have persisted the pending attempt, and an accepted change still needs independent site-outcome verification before vault promotion. A challenge is consumed once used; a cross-origin redirect or changed account requires a new owner decision.

The unlocked client builds a review for active logins in the selected vault. It distinguishes corroborated exposure, weak or reused passwords, site advisories and accounts needing manual work. Approval binds each selected item ID, revision, account, exact origin and adapter version; no site request or candidate password is created before approval. Each operation rechecks that binding, current access and HTTPS origin. One account has at most one pending change. The generator uses cryptographic randomness and a separate password for every selected account.

A guided row may offer an owner-clicked link only to a validated saved HTTPS origin; the new tab receives neither opener nor referrer and the link carries no account, password, candidate or code. Malformed, non-HTTPS and credential-bearing saved addresses have no handoff link. The owner confirms the site outcome and then updates the saved login manually; opening the site does not credit a verified change. The review shows all active Personal logins and separates qualified automatic accounts from guided ones. Corroborated account exposure ranks first, then weak or reused passwords, then reported site advisories; a catalog advisory never becomes a claim that the account was exposed. Findings carried from a prior scan apply only while the saved item revision is unchanged. Duplicate accounts at the same origin, invalid or non-HTTPS sites, and sites without a qualified adapter remain guided. An empty qualified-adapter registry offers no automatic approval. A selected batch is re-read against the current item state and pending record before approval; approval alone neither creates a candidate nor contacts a site.

The standalone service stores one opaque pending operation per Personal vault at a time, so an approved batch proceeds account by account. The owner-scoped record has a random attempt ID, an item revision and a compare-and-swap state version. Its old and candidate passwords, account, origin, adapter binding and stage remain encrypted under the vault data key. The client must persist that record before contacting a site. A second tab or device cannot overwrite or retire a newer state. Backup restore and incident data-key rotation retain the ciphertext, advance the state version and require a fresh site-outcome check before any retry or promotion. The service cannot infer that a candidate was accepted merely from a stored state label. The client preparation boundary rechecks the approved item and versioned adapter, opens the saved password only while the vault remains active, generates a distinct candidate from explicit site rules, seals both passwords, and confirms the pending write before a site-flow callback receives either. A rejected or uncertain write and a lock before the callback prevent site activity; a lost reply may leave a protected pending record for owner review. This boundary alone does not qualify any real-site adapter or prove a password change.

On Personal unlock and item refresh, the client reads and decrypts the owner-scoped pending record, compares its target with the current login revision, account and origin, and shows a password-free recovery notice. A changed or missing login needs a site check before any retry. A stored stage is not proof of the site's outcome; an uncertain submission asks the owner to check which password works. A failed pending-status read warns the owner without writing a login. Lock and sign-out clear the notice and the in-memory key. The recovery view never submits a site change or promotes a candidate by itself.

After the client verifies site acceptance for the same account, it seals the new item revision and submits a promotion for the exact pending attempt, state version, item and prior revision. The standalone service commits the item revision and removes the pending record in one transaction. A changed or archived item, stale attempt, or stale state version leaves the old item and recovery state intact. If the login has an attachment, the client must re-encrypt that file for the new item revision; omission blocks promotion. A lost commit reply is resolved by re-reading the item and pending record rather than submitting another site change. The service enforces the atomic write and scope, while the client remains responsible for proving the site outcome before calling it.

Keep the old and candidate passwords encrypted in pending recovery state. The approved adapter may submit the candidate only to its bound site and may promote it to the active vault revision only after the same account accepts and verifies it. A linked one-time-code setup key is usable only for that exact account and a fresh challenge on the approved origin; a user-supplied code has the same destination limit. A push prompt, CAPTCHA, unsupported factor or rejected code pauses for the owner. An uncertain submission remains pending: verify the site's current outcome before retrying or replacing the active vault password, and preserve the candidate through an interruption. A stale item revision or lost authority blocks promotion and requires an explicit recovery decision. The report records status and evidence, never passwords, codes or setup keys.

### Standalone shared login vaults

The service maintains shared vaults separately from personal vaults. Only the owner manages membership. A configured identity from the same issuer and tenant can be an editor or viewer in a specific vault. An account marked as a shared guest can be read-only in one shared vault at a time. Its personal vault and management endpoints are unavailable. The service checks current membership at every key, item or roster request, and checks roles and expected revisions inside write transactions. The existing per-account travel restriction applies to shared access.

The browser generates a 256-bit unlock code when creating a vault. It uses the code to wrap a distinct AES-GCM data key and sends the wrapped key to the service. The owner exchanges the code with members through a separate trusted channel. Item ciphertext is bound to the vault, item, revision and field group. Signed-in access and the code are both required for normal use. The development UI displays vault references without storing user-facing names. Shared views run only online and clear working keys, editors and revealed values when they observe loss of access. The service denies without waiting for a browser to refresh. Successful membership changes and their audit records commit together. The protected audit retains scoped access denials without passwords or unlock codes.

Membership removal revokes online access. A former member may retain a copy of the code or data obtained before removal. Key rotation with member-specific key delivery, recovery and ownership transfer, group-only grants, item-links, shared offline use and client qualification remain open. Passkey storage stays in openWallet.

### Standalone personal login links

The owner creates an encrypted snapshot of the current active login. The service verifies the selected revision, configured recipient, issuer and tenant. The ciphertext covers the title, username, website and password. The browser generates a fresh 256-bit AES key for the snapshot and places it in the link fragment. The receiving page removes the fragment from its address bar and keeps it in memory. The recipient uses a separate tab to sign in when needed, then opens and decrypts the snapshot in the original tab. The owner sends the full link privately. Passkey custody stays in openWallet.

The service checks both accounts' eligibility and travel policy at delivery and applies its own clock to expiry. It commits delivery counts and audit entries together. The owner sees scoped link history, including recipient, shared revision, expiry, revocation and ciphertext deliveries. The owner can withdraw a link, and archive or trash retires the affected links in the same transaction. Expired and revoked links refuse new requests. An open receiving page clears upon expiry, when it observes loss of access, or when it locks. Recipients can retain data they previously saved.

The recipient page counts delivery and decryption time against the lifetime returned by the service. It uses the greater of the elapsed time and the wall clock advance, since the elapsed clock can pause during sleep. A wall clock that moves behind the request start invalidates the delivery. The earlier of the resulting link deadline and the recipient session deadline applies on focus, visibility changes and input. A separate timer still limits the visible copy if the wall clock moves back. Backgrounding the installed mobile view clears the fields and discards any pending reply. Returning to the foreground does not reveal the login.

When a recipient follows a second link in the same tab, the browser may reuse the receiving page. The page reads the new fragment, removes it from the address bar, clears the old fields and stops the previous timers. Only a new **Reveal shared login** action can request the replacement. A pending request for the previous link cannot block the replacement. Its response cannot change the new view. The page's **Skip to main content** link leaves the current share in place.

This slice covers one same-tenant account per link. External and anonymous recipients, sharing from shared vaults, other types and attachments, optional one-time delivery and additional clients remain open.

### Standalone personal vault migration

The unlocked Chromium personal vault accepts password CSV files and an openPass versioned JSON format for typed records. CSV maps the URL, username, password, optional title, tags and favorite fields. It reports archived rows and rows containing fields it cannot preserve. JSON accepts supported current typed records. The client validates each record with the normal vault rules, skips passkey records, and seals item fields with the existing vault data key. Results identify source row order and preserve existing items.

The service returns encrypted items and import receipts with a marker covering the observed vault state. The browser compares normalized records locally and seals an exact-record fingerprint for each new item. The owner-scoped service compares the marker and commits item revisions and their encrypted receipts together. Receipts survive item changes, allowing the client to recognize imports after an interrupted response or later edits. An intervening write invalidates the batch and prompts a new comparison. The service receives ciphertext, opaque IDs, and the snapshot marker.

The owner re-enters the vault passphrase to export and the browser verifies it against the current key wrap. The browser produces a local plaintext JSON download of supported current items and reports omitted records. The flow excludes passkeys, documents, attachments, archived and trashed items, older revisions, and shared vaults. There is no openWallet dependency for ordinary migration. Provider-specific archives, passkey handoff and broader client qualification remain open.

The export reads the encrypted current rows and the existing migration marker together after passphrase verification. The owner-only `GET /v1/vault/{id}/migration/export` response omits import receipts. Before downloading, the client checks the key wrap again and requests only the current marker from `GET /v1/vault/{id}/migration/marker`. Both reads require the same session, ownership and travel checks as a migration read. The marker covers the stored vault key, item IDs, revisions, archive flags and receipt IDs. An archive can change eligibility without creating a revision.

A change detected at the final read, an invalid or missing marker, a failed read or a closed export panel cancels the download. The owner can review the current vault and retry with the current passphrase. The final read establishes which snapshot can be exported. Later edits cannot recall an existing file.

### Standalone encrypted backup and recovery

The backup operator runs the SQLite online backup API against the standalone database. The tool validates the snapshot and streams an authenticated AES-256-GCM archive whose key is wrapped using the recovery public key. It records the archive SHA-256. The recovery operator verifies the protected inventory receipt and opens the archive with the separate RSA private key. The receipt also binds the restore to the selected artifact since another public-key holder can create a valid encrypted archive. Protected vault fields and wrapped data keys remain encrypted within the recovered database.

The snapshot excludes account device registrations and vault unlock grants. Removing them from the copy leaves the live phone usable. Restore also clears both kinds of device records before release. The original phone can register again after sign-in, but Personal requires a new approval. In contrast, a passphrase change or emergency kit recovery on the live service retains the account registration and requires fresh verification and a new vault grant.

Restore validates SQLite integrity, stages a fresh database, and records a startup hold. It retires prior offline enrollments, shared memberships, family memberships and invitations, organization group memberships, item links and emergency recovery grants, and assigns fresh rotation generations to refuse earlier signed key changes. It preserves organization groups and their vault policies. It sets personal travel restrictions for restored vault owners while preserving existing managed travel policy. An operator releases the hold using the selected receipt after reconciling active access. Eligible users sign in through the configured identity provider and unlock with snapshot-era credentials. Current members, offline browsers and other delegated access are re-established explicitly. Passkey storage stays in openWallet.

The restore transaction marks each new copy with the SQLite application ID `OPRS` and records one pending receipt. Startup and release check that receipt whenever the marker or receipt table exists. They require a single row, a lowercase SHA-256 digest and a positive staging timestamp. Startup also requires a release time at or after staging. Release compares the operator's protected digest and records the first release time in a single write transaction.

Earlier restores have only the receipt table. They still require release when the table exists. If an older database loses the whole table, it is indistinguishable from a database that has never been restored. Stage a fresh copy from the verified archive in that case. The marker detects accidental loss and depends on protected database storage and a separate trusted backup inventory.

The development procedure covers a single standalone database and a loopback recovery drill. Scheduled backup storage, managed key-service integration, retention automation and operational recovery qualification remain open.

### Standalone family membership

The protected identity mapping can make one family per account eligible and designate a bootstrap organizer. A family is scoped by issuer, tenant, and family ID. A current organizer invites an eligible account by its immutable provider subject. The account must sign in and accept the in-app invitation within 48 hours. Active members see their own membership. Organizers see their family's managed roster and can cancel pending invitations, remove members, and promote or demote delegated organizers. The bootstrap role is managed in protected configuration.

The service checks the current actor and target scope for each operation and commits changes and their audit records together. Removal denies later family-management requests, including from a still-signed-in former organizer. Restore retires dynamic family roles and invitations, leaving past audit events intact. Family membership is separate from personal-vault ownership, shared-vault grants and managed recovery approval. The browser uses the existing standalone OIDC session. Passkey storage remains with openWallet.

The Family tab binds each roster read and action to the session established on load. It checks the roster every 15 seconds while signed in. When organizer authority ends, it clears the invitation field and roster, hides the controls and announces the change. The server checks authority at submission even between refreshes.

A same-origin sign-out notice or session expiry clears the view and cancels outstanding work. The tab also checks expiry on focus and visibility changes. A session-opened notice triggers a server check using the tab's original session proof. A matching session preserves an unfinished invitation. A mismatch or failed check clears only the old view. If a notice is missed, the next bound roster read detects the changed account. The tab keeps its proof and roster out of cross-tab messages.

This slice covers the development web client with in-app invitations. Family shared-vault entitlement, email delivery, billing and native-client qualification remain open.

### Standalone organization access controls

Protected account mappings assign an organization administrator or member role within a single issuer, tenant, and organization. Administrators create groups and add or remove configured organization accounts. The first policy on a shared vault requires its owner to be an organization administrator. That organization's administrators can then update the required group and cap access at viewer or editor. Policy changes and group membership changes carry a scoped audit entry in the same transaction.

The service intersects a non-owner's direct vault role with current group membership and applies the stricter role. The owner provides the direct grant and exchanges the unlock code separately. Administrator status alone confers no vault access. Managed shared vaults exclude guests and foreign organization accounts. Authorization is checked when listing vaults, retrieving wrapped keys and ciphertext, and committing writes. The open web client refreshes roles and locks when it observes removal. Offline copies, cached unlock codes and data copied before revocation remain subject to the existing shared-vault limits. Restore preserves policies while retiring group memberships.

The Organization tab sends its original session proof on reads and writes. A notice that a session opened triggers a session check. A 15-second check also covers missed notices without redrawing the forms. Sign-out, expiry or failure to confirm the administrator closes the view and aborts pending requests. Focus and visibility changes check the local deadline. The tab never sends group details or session proofs in notifications.

The shared vault checks access before saving and while open. A newer check supersedes an outstanding poll for that view and key generation. If the member becomes a viewer during an edit, the client clears the draft, updates both role labels and focuses the heading with a read-only notice. An explicit access denial removes the vault from the selector and requires a fresh choice.

This development slice covers one configured organization per account and one required group per managed vault. Directory provisioning, multi-group grants, finer business policy controls, and additional clients remain open. Passkey storage stays with openWallet.

### Standalone configured-provider sign-in

The protected launcher accepts a primary OIDC provider and optional additional providers. Each additional provider has its own authorization and token endpoints, exact callback route, pinned signing algorithm and public keys, and optional authentication context. Its callback uses authorization code with PKCE S256 and the selected issuer's browser-correlated state and nonce. The token endpoint supports public clients and can receive a secret from a protected file when the issuer requires client secret POST.

A protected account binding uses the exact issuer and immutable subject. A matching token opens the existing internal account in its original issuer, tenant, and subject namespace. The vault stays locked until the user provides a passphrase or completes an authorized device unlock. Account policy can permit primary sign-in as a fallback or require a bound provider. Changing an issuer requires explicit updates to its identity bindings.

Retry guidance comes from the server transaction after the browser cookie and state match and the transaction is consumed. The presence of an app challenge identifies Android. An app retry starts inside openPass with a fresh challenge. A web retry can offer the provider menu. Neither path changes the account's provider policy or carries device authority across bindings.

Returning from Help can reload an already consumed callback. On a deployment that accepts both clients, an unmatched callback explains how to return to the app and offers the web vault home page. The page never chooses a provider based on callback parameters. Help receives no sign-in parameters or referrer.

This development profile uses static provider settings and protected configuration for deprovisioning. Restart closes online sessions and applies deletions to subsequent sign-ins. Disconnected clients retain the existing offline enrollment limit. Live enterprise and social providers, directory-driven deprovisioning, automatic key refresh, and additional clients remain open. Standalone sign-in runs without openWallet and first-party passkey storage stays in openWallet.

### A03 account devices and independent vault grants

An Android profile registers a dedicated hardware-backed signing key after configured sign-in. Bind the record to origin, issuer, tenant, subject, approved provider binding and current account epoch. A one-use signed challenge confirms registration or verifies a returning phone. The server retains a verification receipt for the current session and policy state only. This operation has no vault dependency, agreement key, wrapped data key or item access. The green bar describes account verification. A local hardware test is informational.

Use a single editable display name per account registration. The Android bridge suggests the system name on request, with the model as a fallback. A WebView without native support can use a model hint or a generic label. Source the visible grant label from the verified inventory and check it against the registration at authorization. The signed registration and target key identify the phone. A matching name grants no authority. Preserve existing signed records.

In the open Personal settings, the same-phone switch supplies explicit consent. Use the existing one-use challenge and native proof. When opening or creating Personal on an account-capable client, prepare a memory-only envelope sealed with a fresh non-exportable session key. Associate it with the exact open vault key. Clear it on lock, sign-out or failed opening. Never retain the passphrase. Clear transient raw buffers after use. Limit this path to a fresh local proof for the current verified phone and generation. Recheck scope, expiry, verification and lock state before submission. Refresh authoritative state after success or uncertain delivery. The switch does not approve requests from other clients.

Associate each new vault grant with the verified registration instance and the existing vault-specific key pair. Require separate target proof and explicit owner approval. A user can approve on an unlocked client or ask another unlocked client. The only supported target in this slice is Personal. Every release still requires current authorization, fresh local authentication and a grant matching the selected vault and key generation. Keep existing vault-only enrollments scoped to that vault. Never convert them to account authority automatically.

Keep the signed vault scope unchanged. Store an `account-v1:` prefix on
the lookup scope of every linked approval so a service that understands
only vault-level approvals cannot use it. At startup, tag an unmarked
preview row only when its account reference is present and its stored
scope matches the original signed scope. Reopening leaves already tagged
rows and vault-only grants unchanged. After any restart, require sign-in
and fresh account verification before a retained linked approval can be
used. Never recreate a removed registration or approval from local keys.

A vault lock clears decrypted data without dropping a current account check. Revoking a linked Personal grant ends sessions that proved possession of that grant or its exact account registration, including sessions verified before opening Personal. The registration remains available for a new sign-in and verification. Other registrations and independent browser sessions stay active. Removing the account device invalidates all its linked grants, pending operations and bound sessions. Require a new signed, confirmed request from a verified account device for account removal. Exclude both forms of trust from restore. Sign-out and policy loss discard active verification. Recovery never restores old vault access from account registration.

### A03 trusted-device unlock after SSO

**Proposed.** The owner can choose **Trust this device** on a qualified client. After configured sign-in, the owner can then unlock with a fingerprint or device PIN where supported. The platform verifies the person. The identity provider verifies the account. The vault client alone receives the unwrapped data key. The existing passphrase route remains available under account policy without openWallet.

- **Set up.** Distinguish a new vault, an existing locked vault and a failed lookup. For a new vault, explain the separate passphrase and recovery options before offering enrollment. For an existing vault, show the signed-in account, the reason for the prompt, how to switch accounts and the available approval or recovery paths. Never offer to overwrite an existing vault when a lookup, unwrap or approval fails.
- **Authorize enrollment.** The target creates a non-exportable device key under platform access controls. An owner with current key authority approves the specific device and verifies a short-lived pairing challenge. On a new device this can happen on an already trusted, unlocked client. The target proves possession of its key. Bind approval to the service origin, tenant, canonical account, authorized issuer and subject, vault, key generation, device public key and single-use request. Consume the approval atomically. A recovery flow must restore owner authority before fresh enrollment.
- **Protect the key.** The authorized client wraps the existing vault data key for the approved device using an authenticated, reviewed encryption scheme. The service stores the protected envelope and enrollment metadata. Keep the signing key and either the native agreement key or a dedicated wrapping key in the platform keystore. Require local verification at each use. No reusable vault passphrase, biometric sample, PIN or passkey enters the enrollment record. Exclude device credentials from backups, sync, migration and exports. Never derive a wrapping key from an OIDC token, a cookie or an account identifier. Enabling trust preserves the current vault, items and passphrase wrap.
- **Unlock online.** Check the current session, provider assurance and account policy, then require a fresh, single-use proof bound to this session, device and vault generation. Recheck enrollment and authorization before releasing the envelope. The client verifies the binding and unwraps locally. Discard late responses on lock, account switch, session replacement or revocation. A live session avoids another provider prompt only while policy permits. A renewed session never unlocks the vault silently.
- **Retire trust.** List devices by recognizable label with enrollment and last-use times. On removal, deny outstanding requests and future unlocks for that device and end its sessions. Include sessions that proved possession after a fresh sign-in even if Personal never opened. Bind a successful verification to that session for removal and reject a switch to another device within the session. Clear that binding when recovery or key replacement retires trust. Clear active keys on observed invalidation. Recovery, key replacement or an incident restore invalidates obsolete approvals and device wraps. Require fresh enrollment after recovery. Remote removal cannot erase previously copied material. Suspected exposure still requires the separate data-key rotation procedure.
- **Qualify locally.** Require a user gesture on the configured top-level Android Vault page to launch private Key Check. Test protected P-256 agreement, biometric AES-GCM including cancellation and refusal without a prompt, and biometric P-256 signing including altered-data rejection. After cleanup, persist only a versioned local success marker for the tested protection method in Android’s no-backup directory. Restore the label across app restarts and reboots. The return animation stays in memory. Clear the marker before a retest. Treat missing, corrupt or incompatible data as untested. Never use this result to authorize anything.
- **Android compatibility mode (proposed for review).** For new enrollment, prefer native hardware agreement at Keystore feature version 100 or above. Versions 40–99 can instead request explicit consent for a separate, AES-GCM-sealed P-256 agreement key. A failed native operation never selects compatibility mode. Bind ciphertext to scope, registration ID and both public keys. Require non-exportable TEE or StrongBox AES and signing keys with hardware-enforced per-operation strong biometrics and enrollment invalidation. Verification signs only the dedicated challenge. Unlock signs the server challenge, then asks again to open the agreement key. Withhold the proof until both operations succeed. Keep the current server protocol, session checks, removal and passphrase fallback.
- **Review boundary.** The compatibility agreement private key exists briefly in the app process during creation and use. A compromised process could expose it. Do not claim equivalent isolation to native ECDH, remote attestation or a PIN fallback. The encrypted key stays local and excluded from transfer. Require security review before release.
- **Verify while locked.** Registration lookup alone leaves Personal unverified. After approval from another client, offer **Verify device** as soon as the locked phone confirms its registration. Issue a 90-second challenge for an authenticated signature over the verification-only prefix and nonce. Keep the resulting status separate from unlock authority. Recheck on demand and every 15 seconds while verified. Invalidate stale replies on lock, disconnect, navigation or session change. When an already verified, device-unlocked Personal vault locks manually or after five idle minutes, immediately discard the key, decrypted content and pending operations. Keep the verification indicator green while starting a fresh authorization check for that same device and session. Continue the 15-second checks while locked. No secret, unlock proof or access deadline carries over from an unlock. Clear the indicator on loss of authority, connectivity or session. A registration lookup or passphrase alone cannot restore it. Only the separate unlock operation performs key agreement and releases an envelope.
- **Qualify each client.** A web app installation, Intune assignment, browser profile or offline proof supplies no device-key authority. Where protected storage and per-use verification are unavailable, explain the limitation and offer the authorized passphrase path. Keep S04 offline enrollment separate, including its explicit opt-in, passphrase requirement and 24-hour limit. Shared vault access stays online and independently authorized. No change to agent grants or wallet custody.

### Standalone directory lifecycle

Protected configuration binds an external directory identity to an existing organization member and scopes a unique connector credential to an issuer, tenant, organization, and group allowlist. The connector submits desired activation and group membership with a monotonic revision. The service scopes each update, commits its membership and state with audit, accepts equivalent retries, and refuses stale or conflicting revisions.

Directory-managed accounts start suspended. Current activation permits the account's already configured OIDC sign-in. Suspension invalidates prior sessions, retires offline device proofs and delegated grants, and preserves encrypted personal-vault ownership. A higher revision can resume sign-in and restore approved directory groups. Shared-vault owners regrant direct access separately. The Chromium offline profile retains its latest successful 24-hour window until it observes denial or reaches expiry. Snapshot restore preserves the revision watermark and retires active directory admission. Passkeys remain in openWallet.

A provider redirect starts before openPass knows the user. At the start of the redirect, the service records which directory activations are current. Each activation has a random identifier. Group updates retain it, suspension retires it and reactivation creates a new one. Sign-ins share the same in-memory snapshot until a local activation changes or SQLite reports a commit from another connection. The activation identifiers stay on the server.

After validating the provider response, the service resolves the configured account and checks that its current activation was present at the start. It checks the same activation again when issuing the session, including when Android redeems a one-time return. An interrupted sign-in must start again in the initiating client. This leaves unrelated accounts and group-only changes independent of the interrupted request. Current permissions still govern every vault operation.

This slice covers a standalone desired-state connector for prebound accounts. Standard SCIM client interoperability, automated discovery and live directory integration remain open.

### Standalone reports and SIEM feed

The standalone service records approved organization changes, directory reconciliation and suspension, and selected audit activity on policy-managed shared vaults. A separate projection commits with the existing audit record and captures the current policy scope. It stores an opaque event ID, time, action, category, and outcome and keeps raw actor and resource metadata in the protected audit. Personal-vault operations and local credential-health scans do not contribute to the projection.

Administrators see current managed-vault counts and seven days of recorded item-list reads, item writes, access denials, and directory suspensions. Configured SIEM consumers use dedicated read-only bearer credentials and a pull feed bounded by issuer, tenant, and organization. The standalone collector validates the redacted event fields and writes each page and its checkpoint in a single SQLite transaction. It binds the database to one feed and deduplicates replay by event ID. Restore retains event IDs for its snapshot and refuses a cursor missing from that restored history. The collector preserves its checkpoint for reconciliation when the feed rejects a cursor.

The development slice covers web reporting and a pull subscriber. Production SIEM qualification, scheduled exports, and organization-wide credential-health reporting remain open. The standalone profile uses no openWallet connection and openWallet retains passkey custody.

### Standalone partner integration approval

Protected configuration enrolls one partner credential for one issuer, tenant,
and organization with an explicit set of read operations. A current administrator
reviews the scope in the organization settings and commits an approval with a
comparison against the current configuration and approval revision. Approval,
revocation, and successful reads are serialized in the vault database with
protected audit records. Granting access to one partner gives no authority on
another integration or on the directory connector.

The event interface reuses the scoped redacted feed and cursor semantics. The
user interface exposes only directory admission status and an opaque identifier
specific to the current approval. Revocation blocks subsequent reads. Changing
the credential or operation set requires a new approval. Restart retires approvals for replaced or removed configurations and rolling back never reinstates them. Restore retires active
approvals and retains previous audit records. This standalone slice covers
approved read-only access. Live partner, OAuth, account mutation, and billing
workflows remain open. Passkey storage remains in openWallet.

### Standalone organization-linked family benefit

A protected account binding or self-service pairing links one directory-managed, SSO-required work member with one personal bootstrap organizer. The organizer uses the independent primary provider in a separate account tenant. An active work member signed in through the configured work provider can request a 256-bit one-use pairing code with a ten-minute lifetime. Issuance replaces that member's unused code. Only a separately signed-in eligible personal organizer may redeem it, and neither account can be paired twice. The server stores the code digest, not the code, and removes it at redemption or directory suspension. Pairing changes no vault, key, household, or recovery authority. A self-service participant may remove the pair, which ends any pending or active benefit in the same transaction. A new pair still needs a new work offer and separate personal acceptance.

The work member offers the benefit while directory admission is current. An authenticated personal organizer accepts it within 48 hours. Either side can cancel or unlink. Participant responses carry the state and only the metadata needed to accept or unlink. The scoped state and protected lifecycle audit commit together. The pairing page presents the issue and redeem controls only to the appropriate signed-in participant; codes are never put in URLs, later status responses, or audit rows.

Directory suspension ends any pending or active sponsorship and retires an unused pairing code in the work lifecycle transaction. Reprovisioning starts a new admission generation; old offers cannot be used. Restore discards current sponsorship, pairings, and unused codes while preserving the protected audit. Work enrollment, household roles, offline enrollment, recovery permissions, and vault ownership continue through their existing independent paths. No openWallet connection is required. openWallet retains passkey custody.

Personal account registration is a separate, deployment-opt-in admission path on the primary provider. A user deliberately starts registration and completes the same OIDC issuer, audience, nonce, PKCE, expiry and assurance checks as sign-in. The verified immutable provider subject, never an email address or domain, binds to a randomly allocated Personal tenant and family bootstrap scope. The binding is durable and unique; retrying registration for that identity returns the same account. A subject already reserved by protected configuration cannot acquire a second account through registration. Other providers and ordinary sign-in cannot create accounts. Registration creates no encrypted vault, device enrollment, organization role, pairing or sponsorship. The user creates and unlocks Personal separately, then may redeem a work pairing code and accept a later offer. Existing protected accounts and disabled registrations retain their prior admission behavior. The protected account binding survives encrypted backup and restore; access grants and pairing state still follow their own retirement rules.

The Personal registration link opens a confirmation page. The user must submit a same-origin form before the OIDC redirect; a cross-origin POST cannot start registration. This prevents an ordinary sign-in or an external link from silently registering a Personal account.

This slice covers configured identities, self-service pairing, web onboarding, and sponsorship state. Self-service Personal registration, billing and paid-plan conversion, and live provider qualification remain open until their separate evidence is recorded.

### Standalone support and independent assurance

The standalone vault serves a local help guide before sign-in and while locked. The guide needs only the existing static HTTPS asset path and common styles. Opening it reads no session or vault data. It explains how to sign in, create a vault, lock and unlock, and use the existing emergency-kit and approval flow. Deployments provide their private operator contact at enrollment. Users can follow an explicit link to public project issues for bugs described with synthetic data. Support receives no vault authority. openWallet remains responsible for passkey storage.

The release assurance runbook binds results to the assembly and leg commits, artifacts, profile, exact checks, evidence digest, and reviewer. It distinguishes local and hosted engineering evidence, a staffed support drill, and the eventual independent signed review. Until the latter steps have evidence for the released candidate, A07 remains partial.

### Standalone developer environments

The attended CLI seals an operator-selected environment and its aliases using AES-256-GCM with a fresh salt and nonce and a scrypt-derived key. Secret values and the environment name are authenticated ciphertext. The CLI takes input from a hidden terminal prompt or standard input. It resolves exact `openpass://environment/alias` references in one environment, verifies all references before launch, and starts an absolute executable without a shell. The child receives only explicitly selected variables. The CLI discards child output and reports exit status without printing secret values or arguments.

The local environment passphrase and file access are the authority for that environment. This is separate from browser vault enrollment and workload authorization. The CLI has no broker or human-vault API credential, network resolver, or wallet dependency. Hosted developer environments, live CI authentication and centralized audit, and IDE integration remain open. Passkey storage remains in openWallet.

### Standalone scoped application API and SDK

The application service listens on its own HTTPS IPv4 loopback origin and unlocks one D01 application environment into memory at startup. Its policy stores only digests of explicitly generated application tokens and exact scoped aliases. A valid request can read one selected value over TLS. The Node client checks references, restricts the destination, rejects redirects and bounds the response. The service emits redacted access decisions and omits cacheable responses.

The operator can add a new digest to the same application entry, move the caller to the new token, and remove the old digest. The service reads the current protected policy for each request so rotation can use atomic file replacement without a server restart. Missing, invalid, or conflicting policies fail closed. The API authorizes scoped access to the separate developer environment. Human vault credentials and delegated workload authority remain on their respective routes. This profile has no openWallet dependency, and openWallet continues to store passkeys.

### Attended standalone developer task integration

An operator-owned profile selects one encrypted developer environment, a set of prefixed variables, and a reviewed script identified by SHA-256. A shell, IDE process task, or coding-agent sandbox can inspect its metadata-only plan. The executed entry point reads and verifies the script before displaying the scope and asking the operator to unlock the selected environment in an attended terminal. The child receives the verified script bytes through standard input and the selected secrets through its dedicated environment. A protected log records the task scope, decision, digest, and exit outcome. Child output is suppressed.

This workflow relies on a trusted operator terminal and protected runner, script dependencies, environment and configuration. The coding-agent path shares a plan and receives no credentials through that interface. Hosted or autonomous agent integrations and IDE UI qualification remain open. Existing broker authorization applies to delegated workloads. The attended workflow works independently of openWallet, which retains passkey custody.

### Standalone service accounts for CI

An operator can give the D02 loopback HTTPS application API a dedicated application ID, approved aliases, and up to two expiring token digests during rotation. A credential admits new requests at or after issuance and before expiry. The operator atomically replaces the policy to revoke it. The service reads current policy for each request and emits timestamped decisions. An unknown or removed digest produces an unattributed denial. A recognized digest outside its validity window produces a denial with the application ID. The earlier static token policy remains supported.

The hosted fixture uses only synthetic credentials and keeps the service and job process on the same runner. A deployment must separately qualify real CI, Kubernetes and IaC credential delivery and audit retention. Agent workloads keep their broker grant and proof requirements, and openWallet retains passkey custody.

### Workload federation qualification

The broker keeps the existing workload identity, authoritative grant, and exact-request proof checks. Admission selects one exact credential version and reserves the request before use. Synthetic acceptance exercises concurrent retries, expiry of the underlying workload assertion and the short proof, and the existing grant expiry and revocation checks. It correlates successful admission and terminal records and measures custody and upstream calls for refusals.

The human vault continues to use its own session and client-held key. It has no broker admission route for a workload credential or human session. The hosted fixtures verify those boundaries without requiring an openWallet passkey provider. Live pilot and released integrated profile qualification remain separate.

### Standalone Git signing

The attended Linux CLI uses Git SSH signing with an explicit public key and a private operator-owned OpenSSH agent socket. A profile selects the repository and author identity. A request selects the exact tree, optional parent and message. The CLI verifies the Git objects, displays the scope for explicit approval, and returns the resulting signed commit ID without updating references. The audit records the selected key fingerprint, scope and redacted result. OpenSSH controls private key custody, and openWallet retains passkey custody.

This slice covers Git signatures with a dedicated native agent and operator-controlled files. Remote SSH authentication, application identity at the SSH agent socket, and additional OS and desktop clients remain open.

### OpenWallet passkey handoff preview

An active standalone personal login can carry one optional openWallet reference
in an encrypted item record. The browser uses the origin of the saved HTTPS
website and refuses to use a link for another origin. The vault binds the
approved reference to the owned item and requires the current item version and
link revision on every explicit action. A trusted preview adapter receives the
authenticated actor and exact reference. It independently verifies the wallet
account and relying-party context and returns a bounded decision.

Unlinking, moving an item to trash, and restoring the database retire references
without changing wallet custody. The login remains available if the provider is
disconnected or a reference is unreadable. The standalone launcher has no
preview adapter. The native provider and a published assembly contract are
required for release qualification.

### Parity coverage

| Group | Workflows to inventory and qualify |
| --- | --- |
| Vaults and everyday use | Personal and shared vaults, collections and tags, search, favorites and archive, custom fields, secure notes, documents and attachments, addresses and payment information, login records and one-time codes, password generation, item history, trash and restoration |
| Clients and devices | Browser extensions, desktop and mobile clients, accessible UI, offline unlock and sync, web and app autofill, device addition and removal, account sign-in and lock, supported OS and browser differences |
| Safety and recovery | Client-side encryption, guided household and business recovery, emergency access material, travel controls, security alerts for breached sites and weak or reused credentials, key lifecycle, backup and restore |
| Sharing and migration | Shared vault roles and guest access, scoped expiring item links and history, revocation, portable import and export, recovery and migration reports |
| Organization administration | Teams and family roles, SSO, directory provisioning and deprovisioning, family sponsorship, policy controls, reports, security integrations and SIEM event delivery |
| Developer and agent use | CLI and SDKs, IDE, shell and CI/CD integrations, secret references and environments, service accounts, workload federation, SSH and Git signing, policy-controlled browser sign-in for agents, and audit |
| Passkeys | Registration, assertion, selection, account linkage, device binding and eligible sync, sharing and transfer, recovery, and relying-party deregistration guidance through openWallet |

Baseline references [Personal plans](https://1password.com/pricing/personal), [Business plans](https://1password.com/pricing/business), [password-manager features](https://1password.com/features), [passkeys](https://support.1password.com/save-use-passkeys/), and [Developer workflows](https://www.1password.dev/).

## Risks / Trade-offs

- An external wallet, browser provider, or platform can have limited capabilities. [Mitigation] Document tested combinations and track the affected baseline workflow until an equivalent passes.
- Offline access, sharing, and recovery create competing key and session requirements. [Mitigation] Record the limits for observed revocation and lost-device recovery in the design for each client before enabling those features.
- A combined account view can accidentally blur authority between the products. [Mitigation] Test origin, user, tenant, and grant isolation, including standalone operation and loss of the wallet integration.

## Migration Plan

Introduce the standalone human vault alongside existing broker storage. Test with disposable credentials and preserve existing broker bindings and audit meaning through migration. Qualify wallet linking after the standalone path works. Deploy the linked passkey action for the supported contract version and qualify each platform before enabling it. An operator can disable the wallet handoff while retaining ordinary vault workflows.

## Attended standalone browser handoff

The protected standalone vault configuration binds a dedicated loopback agent
credential to one regular vault account, one canonical HTTPS sign-in page and a
grant deadline. The machine endpoint creates a short-lived request for the exact
page and returns only its identifier, expiry and status. The owner's signed-in
browser shows the requester and address before review. A current owner session
and CSRF proof are required to decide the request. An explicit approval navigates
the owner's tab to the verified URL for manual sign-in. The agent polls only the
decision status, which carries no site authentication result.

The vault enforces a single decision, retires pending requests on restart, and
retains request and decision metadata in the protected audit. Use a browser
profile beyond the agent's control. Agent-owned browser sessions, automatic
sign-in and live relying-party testing remain open. Passkey storage stays in
openWallet.
