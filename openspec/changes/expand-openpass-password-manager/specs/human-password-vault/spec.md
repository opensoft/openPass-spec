## Purpose

Defines standalone human credential storage, sign-in, use, device continuity, sharing, and migration across supported clients.

## ADDED Requirements

### Requirement: Standalone human vault access

openPass SHALL authenticate human users through its configured sign-in provider, accept provider-supported passkey sign-in, and enforce role and vault permissions. It SHALL provide ordinary vault workflows with openWallet absent or unreachable.

#### Scenario: Standalone access with a provider-held passkey

- **GIVEN** a human has an enrolled account and an allowed passkey at the sign-in provider
- **WHEN** the human signs in and unlocks an authorized vault while openWallet is unavailable
- **THEN** openPass SHALL allow the human to manage and use authorized vault items
- **AND** openPass SHALL require only the configured sign-in and vault-unlock dependencies

#### Scenario: Personal vault in the standalone MVP picker

- **WHEN** the signed-in owner opens the personal vault account menu
- **THEN** openPass SHALL show the signed-in user name in prominent bold text, followed by Vaults, Offline Mode, Account and Sign out in that order
- **AND** Vaults SHALL offer Add vault and show Personal selected only when it exists
- **AND** when organization selection is enabled, Vaults SHALL follow the organization-vault-custody requirements for Family, Business and standalone Personal access
- **AND** entering the picker SHALL preserve the current vault, permissions and lock state
- **AND** sign-out SHALL clear the displayed user name and hide the current vault

#### Scenario: Start on My vaults after sign-in

- **WHEN** a signed-in user opens the personal vault service
- **THEN** My vaults SHALL show the current user's available vaults and Add vault without opening protected items
- **AND** on the Android account-device client the signed-in home SHALL hide unlock and recovery controls until the owner selects a vault. Verification SHALL remain available on the home screen
- **AND** selecting a locked Personal vault SHALL use the existing authorized unlock flow independently of device verification
- **AND** returning to My vaults or locking Personal SHALL clear any passphrase and recovery inputs and close the unlock view
- **AND** switching to a shared vault SHALL clear the prior vault context and recheck authorization at the destination
- **AND** sign-out, session loss and travel restrictions SHALL clear the home list and dismiss pending setup
- **AND** late membership responses SHALL NOT repopulate a retired view

#### Scenario: Group vaults without inventing access

- **WHEN** My vaults displays the Android account directory
- **THEN** it SHALL display at most one Personal and one Family entry and group companies separately from organizations
- **AND** an explicitly enabled QA preview MAY show clearly labeled, non-interactive Family, Company A and Organization B samples. A real family SHALL replace the sample
- **AND** samples SHALL have no vault identifiers, unlock actions, membership requests or persisted data. Failed membership lookups SHALL offer retry without substituting samples for actual access

#### Scenario: Keep Personal private under an active Family

- **GIVEN** the owner has an existing Personal vault and a pending Family invitation
- **WHEN** the owner accepts the invitation and returns to My vaults
- **THEN** the client SHALL group the same Personal controls under the active Family heading and state that Personal stays private
- **AND** a late membership update SHALL preserve focus and lock state. An unrelated shared vault SHALL remain outside the Family group
- **AND** before acceptance or after removal the client SHALL show Personal independently, preserving its owner, device permissions, keys and item revisions
- **AND** a failed lookup or sign-out SHALL clear the Family label. A failed lookup SHALL still allow the owner to select Personal

#### Scenario: Add the first Personal vault once

- **GIVEN** the service has confirmed the signed-in user has no Personal vault
- **WHEN** the user chooses Create personal vault from the empty state or Add vault
- **THEN** the same setup form SHALL require explicit confirmation with matching passphrases before creation
- **AND** cancellation SHALL discard the inputs without a vault write
- **AND** a repeat visit SHALL identify the existing Personal vault as Already added and offer no second creation action
- **AND** failed lookups and stale setup attempts SHALL NOT create or replace a vault
- **AND** Family, Business, Join organization and Accept invitation SHALL be labeled Coming soon and perform no registration or membership operations

#### Scenario: Correct a passphrase as it is typed

- **WHEN** a user repeats a passphrase for Personal creation, change or recovery
- **THEN** the first differing or excess character SHALL immediately mark the repeat field invalid with a red outline and an accessible text warning
- **AND** editing either field back to a matching prefix SHALL clear the warning while submission still requires an exact match
- **AND** each passphrase field SHALL start masked and have its own accessible show or hide control that preserves typing focus
- **AND** submitting, resetting or hiding the page SHALL mask revealed fields again

#### Scenario: Lock the selected vault independently of device verification

- **GIVEN** a signed-in owner has a personal vault available
- **WHEN** openPass shows the active vault
- **THEN** it SHALL display the selected vault name (Personal in the standalone MVP) and the current lock state below device verification, with an accessible lock control
- **AND** activating the open padlock SHALL lock the vault and clear protected content
- **AND** activating the closed padlock SHALL start the existing device unlock when eligible or focus the vault passphrase input otherwise
- **AND** selecting Personal or checking the device registration SHALL NOT unlock the vault

#### Scenario: Vault and tenant isolation

- **WHEN** a signed-in human attempts to access an item outside their effective vault permissions or tenant
- **THEN** openPass SHALL refuse item metadata and secret access and record the denial under the authorized audit policy


### Requirement: macOS desktop standalone vault entry point

openPass SHALL provide a macOS application bundle that opens the configured standalone vault on the same computer. The launcher SHALL open the system-installed Chromium or Google Chrome browser in app mode with a private user-owned profile dedicated to the exact canonical HTTPS IPv4 loopback origin. It SHALL preserve standard browser certificate verification and the vault's identity-provider sign-in, passphrase lock, and recovery controls.

#### Scenario: Open and use the vault on macOS without openWallet

- **WHEN** a user launches the macOS app with the running standalone vault's canonical HTTPS loopback origin
- **THEN** the launcher SHALL open that origin in a browser app window with its dedicated profile
- **AND** the existing controls SHALL support authorized sign-in, save, search, unlock, and emergency-kit recovery
- **AND** ordinary vault use SHALL work without openWallet and passkey storage SHALL remain in openWallet

#### Scenario: Refuse an unsafe macOS launch

- **WHEN** the supplied address is remote, uses HTTP, is noncanonical, or includes a path, query, fragment, or credentials
- **THEN** the launcher SHALL refuse to open the browser and report the failure in a visible alert for graphical launches
- **AND** if the targeted profile is a symlink or is accessible to other users, the launcher SHALL also refuse to open the browser

### Requirement: Windows desktop standalone vault entry point

openPass SHALL provide a Windows desktop entry point for a configured standalone
vault on the same computer. It SHALL launch the system-installed Edge browser
in an app window with a dedicated profile for each configured vault origin.
The launcher SHALL accept only a canonical HTTPS IPv4 loopback origin and
preserve browser certificate validation and the existing provider sign-in,
vault unlock, and recovery controls.

#### Scenario: Open the vault from Windows without openWallet

- **WHEN** the user opens the desktop app with the running vault's HTTPS loopback origin
- **THEN** the app SHALL open the existing standalone vault in its Windows app window
- **AND** it SHALL use the same browser vault controls for authorized save, unlock, and recovery flows
- **AND** passkey storage SHALL remain in openWallet

#### Scenario: Refuse an unsafe launch address

- **WHEN** the supplied launch address is noncanonical, remote, uses HTTP, or includes a path, query, fragment, or credentials
- **THEN** the app SHALL refuse launch without opening the supplied address

### Requirement: Linux desktop standalone vault entry point

openPass SHALL provide a Linux desktop entry point for a configured standalone vault on the same computer. It SHALL launch Chromium in an app window with a private user-owned browser profile dedicated to the exact canonical HTTPS IPv4 loopback origin. It SHALL preserve the browser’s TLS validation and the vault’s provider sign-in, lock, and recovery controls.

#### Scenario: Open the vault on Linux without openWallet

- **WHEN** a user launches the desktop app with the running vault’s canonical HTTPS loopback origin
- **THEN** Chromium SHALL open that origin in an app window with its dedicated profile
- **AND** the existing controls SHALL support authorized save, search, unlock, and recovery
- **AND** openWallet SHALL remain optional for these workflows and retain passkey storage

#### Scenario: Refuse an unsafe launch address or profile

- **WHEN** the address is remote, uses HTTP, is noncanonical, or includes a path, query, fragment, or credentials
- **THEN** the launcher SHALL refuse to open Chromium
- **AND** the launcher SHALL also refuse to open Chromium if the selected profile is a symlink or lacks private user ownership and permissions

### Requirement: Standalone mobile vault entry point

openPass SHALL supply same-origin install assets for a mobile Home Screen web
app that opens the existing standalone vault. It SHALL preserve the current
provider sign-in, vault passphrase, and emergency recovery boundaries. The
normal mobile entry point SHALL add no service worker with root scope or cache
of authenticated vault responses.

#### Scenario: Open and use the standalone vault from a mobile web app

- **WHEN** a user opens the vault as a mobile web app from a trusted HTTPS origin
- **THEN** the existing controls SHALL support authorized sign-in, save, unlock, and recovery
- **AND** ordinary vault use SHALL work without openWallet and passkey storage SHALL remain in openWallet

#### Scenario: Background the installed mobile vault

- **WHEN** the installed mobile app reports that its vault page is hidden
- **THEN** the client SHALL lock and clear decrypted data from the active view
- **AND** the user SHALL unlock again before viewing protected data

### Requirement: Provider assurance and vault lock

A configured provider assurance policy SHALL require a signed ID token that reports an approved authentication context class and a recent authentication time. Supported clients SHALL enforce the configured idle lock and session expiry and clear decrypted material from the active view on lock or sign-out.

#### Scenario: Provider assurance is required

- **GIVEN** the standalone vault requires approved assurance classes from its configured provider
- **WHEN** the provider returns a signed token for the enrolled user
- **THEN** openPass SHALL establish a session only if the token contains an approved class and a fresh authentication time
- **AND** the provider SHALL retain responsibility for MFA and provider-held passkey ceremonies

#### Scenario: Vault locks and signs out

- **WHEN** a supported client reaches its inactivity deadline
- **THEN** the client SHALL lock and clear decrypted values while preserving encrypted records and drafts
- **AND** explicit sign-out SHALL invalidate the current online session and clear open vault views in the same browser profile

### Requirement: Encrypted vaults and versioned items

openPass SHALL support encrypted personal and shared vaults and typed items for logins, passwords, one-time codes, recovery codes, notes, sensitive records, documents, and attachments. It SHALL encrypt item values and sensitive metadata on the client and support search, organization, item history, archive, deletion, and recovery under documented policy.

#### Scenario: Versioned editing and recovery

- **WHEN** an authorized human edits an item and later restores an eligible version
- **THEN** openPass SHALL retain its item identity, create a recoverable version history, and disclose secret values only through authorized client actions

#### Scenario: Storage-only access

- **WHEN** a storage administrator or service has only access to stored encrypted vault data

- **THEN** openPass SHALL protect plaintext secrets and sensitive metadata with keys unavailable to that storage-only identity
- **AND** databases, journals, and backups SHALL retain only ciphertext for vault-protected content and wrapped forms of vault keys
- **AND** authenticated decryption SHALL reject ciphertext relabeled to another vault, item, revision, or field group as applicable


#### Scenario: Replace a vault passphrase

- **GIVEN** an authorized person has a vault enrolled for key rotation
- **WHEN** that person changes the passphrase using the current vault key material
- **THEN** the client SHALL rewrap the data key locally and prove authority for the exact replacement and current generation
- **AND** the service SHALL deny an account-only, altered, or stale replacement
- **AND** a reconnecting client SHALL be able to unlock existing data and resume authorized sync under the current passphrase

### Requirement: Human capture, autofill, and device continuity

openPass SHALL provide supported browser, desktop, and mobile workflows for generating and saving credentials, authorized reveal, and filling a selected credential into an approved app or browser origin. It SHALL specify supported offline access and reconcile synchronization after concurrent edits.

#### Scenario: Autofill is bound to a site

- **WHEN** a user selects saved credentials on the approved relying site or app
- **THEN** the openPass client SHALL fill only approved fields in that site or app
- **AND** it SHALL withhold the same credential on a mismatched origin or app

#### Scenario: A mobile export loses authorization or becomes stale

- **GIVEN** the owner starts an encrypted password export for iPhone or Android from the unlocked standalone vault
- **WHEN** the vault prepares the copy
- **THEN** it SHALL check the active session, the platform's export permission and the selected login's active revision before encryption and again before download
- **AND** it SHALL withhold the file if either check fails, the vault locks, or the selected login changes
- **AND** the owner SHALL be able to select the current authorized login and start a fresh export

#### Scenario: Fill an imported openPass password on iPhone

- **GIVEN** the user exported one current, active personal login from an unlocked standalone vault and imported its encrypted copy in the iPhone app
- **WHEN** the iPhone Password AutoFill picker requests the matching site, and the user enters the transfer passphrase and confirms the fill
- **THEN** the native provider SHALL return only the selected username and password to the system picker
- **AND** the provider SHALL withhold the login for a missing or unsupported identifier, a different site, a failed unlock, an expired or removed copy, or a canceled request
- **AND** the standalone vault and password provider SHALL operate without openWallet and SHALL leave all passkey storage in openWallet

#### Scenario: Fill an imported openPass password in an Android app

- **GIVEN** the user imported a current personal login's encrypted transfer bound to an approved Android package and its current signing certificate
- **WHEN** the Android system picker requests an unambiguous native login form for that app and the user enters the transfer passphrase and confirms
- **THEN** the Android provider SHALL fill only the requested username and password fields through a one-time system dataset
- **AND** the provider SHALL withhold the login for a different package or signer, unsupported form, failed unlock, expired or removed copy, or canceled request
- **AND** the standalone vault and provider SHALL operate without openWallet and SHALL leave passkey storage in openWallet

#### Scenario: Offline edits reconnect

- **WHEN** an authorized device edits an item offline and reconnects after another device changed it
- **THEN** openPass SHALL reconcile versions or show a conflict with both recoverable versions


#### Scenario: Accessible core vault workflow

- **GIVEN** an authorized person uses a supported human client and its platform accessibility features
- **WHEN** the person navigates sign-in, vault unlock, search, item actions, and applicable fill or recovery without a pointer
- **THEN** openPass SHALL provide accessible control names and state, visible focus where applicable, and predictable focus after view changes
- **AND** the client SHALL expose task feedback to assistive technology without announcing protected credential values as status messages

### Requirement: Register and verify devices before opening a vault

After sign-in, openPass SHALL offer account registration and verification independently of vault creation, selection, approval and unlock. Account verification SHALL NOT release any vault material.

#### Scenario: Register a phone before opening Personal

- **GIVEN** a signed-in owner on a supported Android profile with Personal absent or locked
- **WHEN** the owner chooses **Register device**, accepts or edits the suggested phone name and completes local authentication
- **THEN** the client SHALL prove possession of a separate hardware-backed account signing key and show **Device verified** without asking for a vault passphrase
- **AND** signing back in SHALL require fresh device verification. A qualification result or stored registration alone SHALL NOT count as verification

#### Scenario: Verify a phone before Personal exists

- **WHEN** the owner verifies the phone, starts creating Personal and cancels
- **THEN** openPass SHALL clear the passphrase fields and leave the account verified without creating a vault
- **AND** completing creation later SHALL create one vault and no device grant until the owner separately approves Personal

#### Scenario: Sign in on a phone without the required secure hardware

- **WHEN** Android reports that the required hardware is unavailable
- **THEN** openPass SHALL explain the hardware limitation and offer passphrase access without an ineffective registration retry
- **AND** it SHALL keep registration and device unlock unavailable and preserve the owner's existing items

#### Scenario: Open the same app in another Android profile

- **GIVEN** an account has a registered device and the current Android profile has no matching device key
- **WHEN** the owner signs in to another copy of openPass
- **THEN** the client SHALL explain that this copy is unregistered and how to return to the original app
- **AND** if the platform prompt succeeds but signing fails, the client SHALL keep the vault locked and allow an inventory refresh without replacing the existing registration or requesting vault approval

#### Scenario: Reuse the phone name across vaults

- **WHEN** an owner opens account registration on Android
- **THEN** the client SHALL suggest the Android device name when available, fall back to the model or an editable generic name and allow correction before submission
- **AND** returning owners SHALL retain the registered name. Each new linked approval SHALL use that name and reject a different vault-specific label
- **AND** identical labels SHALL NOT imply identical registrations or permit another profile to use a grant

#### Scenario: Change device unlock in the open vault

- **GIVEN** the phone is verified for the signed-in account and the owner has opened Personal
- **WHEN** the owner opens vault settings
- **THEN** the client SHALL show the registered phone name and an accessible **Allow this phone to unlock Personal** switch that reflects confirmed access
- **AND** turning it on SHALL request explicit local platform approval for that phone and vault without a second device name, sign-in, pairing code or passphrase
- **AND** cancellation, an expired request, loss of verification or a lock before approval SHALL prevent a pending proof from enabling the grant
- **AND** turning it off SHALL retire the grant and end its bound sessions while preserving account registration, other permissions, vault keys and item revisions
- **AND** the switch SHALL remain unavailable when the vault is locked or verification is missing. Remote approval SHALL still require a separate reviewed request

#### Scenario: Authorize one vault independently

- **WHEN** a verified phone requests access to Personal
- **THEN** the client SHALL require separate vault-specific proof and explicit owner approval before allowing device unlock
- **AND** opening or locking Personal SHALL NOT confer or remove account verification. Other vaults SHALL inherit no access
- **AND** removing a single vault grant SHALL leave the account registration available for fresh verification

#### Scenario: Roll back a service with account-linked device approvals

- **WHEN** an operator returns to a supported vault-only service on the same database
- **THEN** the service SHALL keep account-linked approvals ineligible for unlock while preserving eligible vault-only approvals within their original scope
- **AND** after upgrading again, a retained linked grant SHALL require a fresh sign-in and account device verification before vault unlock
- **AND** the upgrade SHALL NOT revive a revoked account registration, a removed Personal approval or a grant retired by recovery

#### Scenario: Sign in after an SSO binding changes

- **WHEN** a new provider subject replaces the previous subject for the same account
- **THEN** the new subject SHALL NOT inherit the previous phone registration or unlock eligibility
- **AND** registering the same phone under the new subject SHALL NOT reactivate the previous Personal grant

#### Scenario: Review phones registered during an existing session

- **GIVEN** a second phone registered after the owner signed in
- **WHEN** the owner opens Account on the first phone
- **THEN** openPass SHALL refresh the device list without opening a vault or renewing device verification
- **AND** the client SHALL withhold stale removal controls on failure and discard results from earlier requests after a later refresh

#### Scenario: Recover Personal while another registered phone is unlocking

- **WHEN** the owner recovers Personal with the active emergency kit
- **THEN** openPass SHALL end the other session, discard a late unlock result and retire the previous Personal grants
- **AND** the Android client SHALL return focus to Personal in My vaults with the vault locked and the kit consumed
- **AND** existing account devices SHALL require fresh verification and separate Personal approval to use device unlock again

#### Scenario: Withdraw Personal access after a fresh sign-in

- **GIVEN** a phone with a linked Personal grant signs in again, verifies its account registration and keeps Personal locked
- **WHEN** another authorized client removes that Personal grant
- **THEN** openPass SHALL end sessions verified by that registration, and the next account check SHALL return the affected phone to sign-in and clear its verification display
- **AND** the registration SHALL remain available for verification after sign-in without restoring the removed grant
- **AND** sessions using another registration or an independent browser SHALL remain active

#### Scenario: Remove an account device

- **WHEN** the owner confirms account removal on a verified phone and completes fresh authentication
- **THEN** the service SHALL reject outstanding and future operations for that registration, revoke its linked grants and end its bound sessions
- **AND** other phones, passphrase access, encrypted vault keys and item revisions SHALL remain unchanged

### Requirement: Personal vault unlock on a trusted device

After SSO, qualified clients SHALL offer opt-in unlock using a non-exportable, vault-specific signing key, protected agreement material, platform user verification and current online authorization. Passphrase unlock, device unlock and recovery SHALL work with openWallet absent or unreachable. First-party passkey storage and ceremonies SHALL remain in openWallet.

#### Scenario: Explain what the owner needs after sign-in

- **WHEN** the authenticated client looks up a personal vault
- **THEN** it SHALL offer creation only on confirmed absence and explain how the vault passphrase differs from the sign-in credential
- **AND** for an existing vault it SHALL identify the account and offer applicable unlock, device approval, account switching and recovery choices without implying the user created a passphrase
- **AND** a failed lookup SHALL offer retry without creating or replacing a vault

#### Scenario: Enroll the first device and approve a replacement

- **GIVEN** an authenticated owner has unlocked the vault with the passphrase, completed authorized recovery or unlocked an already trusted device
- **WHEN** the owner explicitly approves the named target and verifies its fresh pairing request
- **THEN** openPass SHALL verify target key possession and bind the one-use approval to the account, provider binding, origin, vault generation and target key
- **AND** the authorized client SHALL wrap the existing data key for that target without disclosing plaintext keys to the service or changing the passphrase or item revisions
- **AND** when a locked phone confirms approval from another client, it SHALL offer a separate unlock for Personal without opening it. A legacy vault-only client MAY offer vault verification first
- **AND** denied, expired, replayed or redirected approvals SHALL leave trust and vault data unchanged

#### Scenario: Return from SSO to the requesting client

- **WHEN** sign-in completes on an enrolled device
- **THEN** openPass SHALL return to the initiating client and offer device unlock for the bound account without prompting for the vault passphrase first
- **AND** an expired or mismatched return, a different browser profile or a failed local check SHALL leave the vault locked. A fresh attempt SHALL require a new challenge

#### Scenario: Android sign-in returns directly to locked Personal

- **WHEN** a user taps **Sign in** with a supported Auth Tab browser
- **THEN** openPass SHALL launch a single browser-owned authorization flow and accept its verified HTTPS result without a second browser selection or a manual continuation page
- **AND** openPass SHALL show that sign-in is pending and ignore repeated activation through completion of the server exchange
- **AND** the vault SHALL remain locked after sign-in. Opening Personal SHALL require separate local authentication
- **AND** cancellation, failed domain verification, an expired attempt or a mismatched return SHALL NOT start a second attempt or open the vault
- **AND** clients without Auth Tab support SHALL retain the verified HTTPS App Link fallback. Both paths SHALL require the one-use code and the original app verifier

#### Scenario: Retry an incomplete Android sign-in

- **WHEN** the browser cancels the request, the server rejects the return or the exchange fails
- **THEN** openPass SHALL explain the failure, keep Personal closed and restore the sign-in action
- **AND** when the browser provides a reason, the notice SHALL distinguish cancellation, failed link verification, a verification timeout and an invalid return without displaying a return URL or code
- **AND** only an explicit retry SHALL start a fresh browser request
- **AND** after a provider error in the browser, the page SHALL direct the user to close the tab and tap **Sign in** in openPass. A successful retry SHALL leave Personal locked and the external browser without a new vault session

#### Scenario: Qualify a phone without opening a vault

- **WHEN** the owner selects **Qualify device** on the Android sign-in page, Personal screen or under **Account → Device security**
- **THEN** the private Key Check activity SHALL use temporary keys and random samples without requiring an account, openWallet, a vault key or network access during the diagnostic
- **AND** leaving the vault for Key Check SHALL lock an open vault. Returning SHALL NOT open it
- **AND** only a complete successful test of protected key agreement, biometric encryption and signing on a supported Android Keystore with confirmed test-key cleanup SHALL display **Device qualified**
- **AND** other results SHALL explain the limitation and preserve passphrase access. Qualification SHALL NOT enroll, verify, unlock, or imply PIN support

#### Scenario: Restore only the Android qualification indicator

- **GIVEN** the owner completed Key Check and the temporary keys were removed
- **WHEN** the Android app restarts or the phone reboots
- **THEN** the qualification row SHALL restore the last successful result for this installation and protection method without replaying the success animation
- **AND** it SHALL persist only a versioned capability marker in app-private storage excluded from backup and transfer. The marker SHALL NOT contain keys, biometric data, reports, device identifiers, account data or authorization
- **AND** starting another test SHALL invalidate the previous result before creating test keys. An interrupted or unsuccessful test, missing or invalid marker, unsupported hardware or changed method SHALL NOT restore a pass
- **AND** the marker SHALL NOT enable enrollment, satisfy verification, recover a session or open a vault. An enrollment alone SHALL NOT produce a qualification result

#### Scenario: Opt into biometric compatibility mode on older Android hardware

- **GIVEN** a new enrollment on an eligible phone with Android Keystore feature version 40 through 99
- **WHEN** the owner opts in after seeing the software agreement key exposure and two-prompt requirement
- **THEN** the client SHALL require separate non-exportable hardware-protected AES-256-GCM and P-256 signing keys, each requiring a fresh strong biometric per operation. The device PIN alone SHALL NOT suffice
- **AND** the client SHALL keep the separate P-256 agreement private key sealed at rest and bind it to the enrollment and scope. Key Check SHALL exercise a temporary sealed agreement key with a matching peer result
- **AND** verification alone SHALL use a separate signed challenge. Unlock SHALL require both signing and opening the sealed key with separate confirmations and current server approval. Cancellation of either prompt SHALL release no partial proof or vault data
- **AND** missing hardware protection, a failed native agreement operation or an offline client SHALL NOT select a weaker unlock path. Authorized passphrase access remains available independently
- **AND** device removal SHALL end that enrollment’s access, including after a new sign-in or restart. Restoring trust SHALL require explicit approval

#### Scenario: Verify while Personal stays locked

- **GIVEN** a signed-in owner has an account-registered phone and a locked Personal vault
- **WHEN** the owner chooses **Verify device** and completes the fingerprint or PIN prompt
- **THEN** openPass SHALL verify the signed challenge and current authorization, display green **Device verified** and keep Personal locked
- **AND** the client SHALL show a labeled three-minute verification ring with a warning for the last 36 seconds. Automatic authorization checks every 15 seconds SHALL be silent and SHALL NOT extend the ring, session or vault inactivity deadline
- **AND** a successful explicit **Reverify** completed while verification is still current MAY restart the ring without opening Personal. At expiry or failed authorization the client SHALL clear readiness, ignore old replies and require fresh verification
- **AND** cancellation or timeout of the verification challenge, revocation or disconnection SHALL leave the vault locked and clear verification. Reconnection alone SHALL NOT verify or unlock
- **AND** opening Personal with the padlock SHALL require separate fresh authentication and authorization

#### Scenario: Keep a verified Android device verified across a vault lock

- **GIVEN** a signed-in owner has opened Personal with an enrolled device and the server still authorizes it
- **WHEN** the owner locks Personal or the five-minute idle timer locks it
- **THEN** openPass SHALL immediately discard the vault key, hide the items, clear sensitive fields and invalidate pending operations
- **AND** while verification is current it SHALL show **Device verified** with the remaining time as it starts a fresh check of the same device and session. A successful check SHALL preserve the original three-minute deadline without another biometric prompt. Neither a lock nor a late reply SHALL restore expired verification
- **AND** neither the lock nor its checks SHALL release a key, extend the session or change the last-unlock record. Opening Personal again SHALL require fresh local authentication and online authorization
- **AND** a failed check, disconnect, changed scope, revocation, session expiry or sign-out SHALL clear verified status. A late reply SHALL NOT restore it
- **AND** if the account or Personal check fails while locking, a late success from the other check SHALL NOT restore device unlock or restart polling. The client SHALL keep the failure visible until the owner retries or connectivity changes

#### Scenario: Unlock locally and lock again

- **GIVEN** an active enrollment and a current authorized SSO session
- **WHEN** the owner chooses device unlock and completes a supported biometric or device PIN check through the operating system
- **THEN** the client SHALL unlock the same personal vault locally without requesting the vault passphrase or storing the PIN or biometric
- **AND** cancellation, failed verification, missing key protection or loss of network access SHALL leave the vault locked and offer only policy-approved alternatives
- **AND** manual lock, five minutes of inactivity or a shorter policy deadline, mobile backgrounding, expiry and sign-out SHALL clear decrypted state and pending unlocks. Returning or refreshing a session SHALL require fresh local verification for device unlock

#### Scenario: Recover from a failed device access check

- **GIVEN** the owner unlocked Personal with a trusted device
- **WHEN** a manual or scheduled check cannot contact openPass
- **THEN** openPass SHALL lock the vault, clear protected content and replace the verified state with a visible connection explanation and a retry action
- **AND** the explanation SHALL offer troubleshooting and a control to close it
- **AND** a failed account or Personal check SHALL retain the connection notice through automatic locking until an explicit retry or connectivity change
- **AND** a successful registration retry SHALL leave the vault locked until a fresh authorized unlock
- **AND** if the service reports an expired or revoked session, openPass SHALL return to sign-in and clear the account and verification display

#### Scenario: Lose or remove a trusted device

- **WHEN** the owner removes a lost device from another authorized client
- **THEN** openPass SHALL invalidate the removed enrollment, its pending approvals and its sessions without revoking unrelated devices
- **AND** this SHALL include a fresh sign-in that verified the device while Personal remained locked. The next authorization check SHALL return the phone to sign-in and clear the verification indicator. The owner’s other authorized sessions SHALL remain usable
- **AND** if no trusted device remains, the owner SHALL be able to use the existing passphrase or previously established recovery process subject to account policy
- **AND** recovery SHALL retire prior device authority and require explicit re-enrollment while preserving the original items. Without existing key authority or valid recovery the vault SHALL remain locked
- **AND** device trust SHALL NOT grant offline enrollment, shared-vault access, passkey custody or agent authority

### Requirement: Standalone browser enrollment and removal

The standalone browser vault SHALL require explicit enrollment for offline access. It SHALL require a current owner session and a profile-specific proof to renew offline access or submit offline revisions. It SHALL require the vault passphrase to decrypt locally cached records. openPass SHALL support this workflow while openWallet is unavailable.

#### Scenario: Enroll and unlock an offline browser

- **GIVEN** an authorized owner has signed in to their personal vault from a browser profile they control
- **WHEN** the owner enables offline access and unlocks with the current vault passphrase
- **THEN** openPass SHALL enroll the profile and prepare an encrypted local copy under the documented offline limit
- **AND** another account or a profile without the enrollment proof SHALL be unable to act on that enrollment

#### Scenario: A new sign-in replaces the session in an offline editor

- **GIVEN** an owner has opened Offline Mode and saved an encrypted local edit
- **WHEN** a different account signs in using the same browser profile
- **THEN** Offline Mode SHALL check the session that opened the view on a sign-in notice, at the next periodic check and before synchronizing edits
- **AND** if the service rejects that session, the client SHALL lock, clear decrypted content and suspend offline unlock without submitting the edit or signing out the replacement account
- **AND** the original owner SHALL be able to recover the preserved edit after signing back in and unlocking the same vault

#### Scenario: Remove an offline browser

- **WHEN** the authorized vault owner removes an enrolled browser
- **THEN** the server SHALL deny later offline renewal and synchronization using the removed proof
- **AND** a browser that observes removal SHALL lock the offline vault and preserve encrypted edits
- **AND** a disconnected browser SHALL be limited by its previously issued local access window until it learns of removal

### Requirement: Standalone personal emergency recovery

The standalone personal vault SHALL allow an authenticated owner to activate and retire an emergency kit using existing vault-key authority. A replacement client SHALL require both the owner's configured sign-in and the current kit to recover a forgotten vault passphrase. It SHALL prepare and use the kit locally and omit the recovery code, passphrase, and plaintext data key from service requests and storage.

#### Scenario: Set up recovery from a phone authorized for Personal

- **GIVEN** the owner has Personal open online and the verified account phone has a current unlock permission for Personal
- **WHEN** the owner chooses fingerprint or device PIN and succeeds at a fresh system prompt for kit setup
- **THEN** the client SHALL generate the kit locally without requesting the vault passphrase and require the owner to access and confirm saving the code outside openPass
- **AND** account verification, an open vault, a previous unlock or a permission for another vault alone SHALL NOT authorize this path
- **AND** the owner SHALL retain the standalone passphrase setup option without openWallet

#### Scenario: Preserve access when activating a saved kit by phone

- **GIVEN** the owner confirms saving the kit and the original phone and vault permission are still authorized
- **WHEN** a second fresh system confirmation successfully opens the proposed next-generation permission locally
- **THEN** the service SHALL bind activation to this one-use setup, session, registration, vault generation and permission, and atomically retire old grants and issue only the tested replacement for the initiating phone
- **AND** the existing passphrase, encrypted items and revisions SHALL remain intact
- **AND** cancellation, failed verification, an expired or replayed request, loss of authorization or a failed replacement write SHALL NOT activate the proposed kit or restore a removed permission
- **AND** an ambiguous network result SHALL direct the owner to check kit status before trying again

#### Scenario: Identify the usable copy after interrupted replacement

- **GIVEN** a Personal vault owner generates a replacement using a fresh phone proof or the passphrase
- **WHEN** the owner views or downloads the proposed kit
- **THEN** the saved file and setup screen SHALL identify it with the same non-secret kit ID, distinct from the current active kit ID
- **AND** the ID alone SHALL confer no recovery authority and SHALL reveal neither the recovery code nor a managed capsule
- **WHEN** activation is interrupted before or after the service commits
- **THEN** the client SHALL discard the pending confirmation, lock Personal, ask the owner to keep both copies and direct them to compare the IDs after unlocking
- **AND** the reopened vault SHALL show the service-confirmed active ID without showing the code or replaying activation. If no ID is available, the client SHALL avoid claiming that a particular copy is valid
- **AND** the copy identified as active SHALL recover the original items at their existing revisions

#### Scenario: Roll back during or after phone kit replacement

- **GIVEN** the owner has an active emergency kit and starts replacing it from a phone authorized for Personal
- **WHEN** the service returns to a supported vault-only version using the same database
- **THEN** the original passphrase SHALL still unlock the original encrypted items until the owner recovers or changes it
- **AND** only the last activated kit SHALL recover the vault. Generating or viewing a proposed code SHALL NOT replace the active kit
- **AND** recovery on the earlier service SHALL consume the kit and retire the Personal permissions. Upgrading again SHALL NOT revive them

#### Scenario: A phone confirmation expires during kit setup

- **GIVEN** an authorized phone begins emergency kit setup
- **WHEN** the first proof arrives 90 seconds or more after issue, or the activation proof arrives ten minutes or more after its own challenge was issued
- **THEN** the service SHALL reject the late proof and preserve the current kit, vault and phone permissions
- **AND** the phone SHALL count delivery time against the ten-minute window, bound it by the service expiry and discard expired confirmations on receipt, resume and completion of the system prompt without submitting activation

#### Scenario: The owner keeps Personal open past the kit deadline

- **GIVEN** the owner prepares an emergency kit with a phone or passphrase and keeps Personal open
- **WHEN** the ten-minute setup window ends
- **THEN** openPass SHALL clear the proposed ID, code and pending confirmation, explain the expiry and offer fresh setup
- **AND** openPass SHALL refuse late attempts to view, copy, download or confirm the expired proposal even if the expiry timer was delayed
- **AND** expiry SHALL leave the active kit, Personal items and phone permission unchanged, including when the owner resumed a replacement after the idle lock

#### Scenario: Resume an unfinished phone activation after the idle lock

- **GIVEN** the owner has accessed the generated code and Personal locks before activation
- **WHEN** the owner reopens Personal in the same session
- **THEN** the client SHALL keep the code hidden and require a new saved-copy confirmation and fresh phone prompt before submitting a still-valid request
- **AND** the client SHALL discard expired requests and offer fresh setup without activating the old code

#### Scenario: Recover a vault on a replacement browser

- **GIVEN** an owner has saved and activated an emergency kit and can sign in through the configured provider
- **WHEN** the owner uses the current kit from a replacement browser and chooses a new vault passphrase while openWallet is unavailable
- **THEN** the service SHALL authorize only the signed, current-generation replacement and consume the kit in the same transaction
- **AND** the owner SHALL be able to unlock the original encrypted items with the new passphrase
- **AND** the service SHALL revoke existing offline enrollments and peer sessions for the recovered account under the documented deployment policy

#### Scenario: Retire an open Personal vault after recovery elsewhere

- **GIVEN** the original signed-in browser has the Vaults picker open over a revealed Personal login
- **WHEN** the owner recovers the vault in another profile and the service remains reachable
- **THEN** the original page SHALL perform its next scheduled access check even when the browser reports it is offline
- **AND** on session rejection the page SHALL close the picker, remove identity and decrypted item details and return to sign-in without requiring a reload

#### Scenario: Refuse unauthorized or stale recovery

- **WHEN** a recovery request lacks the owner's session, the current kit proof, or the vault-key proof, or uses a stale generation or altered replacement
- **THEN** openPass SHALL refuse recovery and leave the current vault state available to the owner

### Requirement: Household and organization recovery approval

A standalone deployment SHALL allow a rotation-enrolled personal vault to require recovery approval from its configured household or organization. Only a distinct approver in the owner's current issuer, tenant, group kind, and group ID SHALL be eligible. The owner SHALL still prove possession of the active emergency kit and vault-key authority to recover.

#### Scenario: An authorized approver approves a member's recovery

- **GIVEN** a signed-in owner submits a recovery request for their current vault generation
- **WHEN** a different signed-in approver from the same configured recovery scope approves it before expiry
- **THEN** openPass SHALL release the encrypted recovery material only to the owner after checking current approval
- **AND** the owner SHALL sign the exact replacement and approval identifier with both recovery proofs
- **AND** openPass SHALL consume the approval with the emergency kit and audit the request, approval, material release, and completion against the same request

#### Scenario: A request or approval is outside scope

- **WHEN** an unauthorized actor attempts to list or approve another group's request, approve their own request, or use an expired or stale approval
- **THEN** openPass SHALL hide out-of-scope requests and refuse any unauthorized approval or recovery
- **AND** the approval role SHALL confer no access to the member's vault data

### Requirement: Standalone travel restrictions

The standalone browser vault SHALL allow a signed-in owner to exclude their personal vault during travel. The service SHALL withhold the excluded vault, its keys, and data operations under the effective travel policy. A supported client SHALL lock and remove its stored copy of the excluded vault when it observes the restriction. The service SHALL preserve its encrypted revisions for restoration after the policy lifts.

#### Scenario: Exclude and restore a personal vault

- **WHEN** the owner enables travel restrictions and a browser receives the effective policy
- **THEN** the browser SHALL clear visible vault data and remove the matching encrypted offline copy and pending drafts
- **AND** the service SHALL retire the previous offline enrollments
- **AND** after restrictions lift, the owner SHALL be able to unlock the original vault and explicitly enroll a new offline copy

### Requirement: Standalone shared login vaults

The standalone service SHALL require a current authenticated session and a vault-scoped role for shared login access. Shared vault contents SHALL be encrypted on the client. A vault owner SHALL be able to assign or remove roles for configured subjects in the same issuer and tenant. An editor SHALL be able to read and save logins. A viewer or guest SHALL be able to read logins. Membership management SHALL require the owner role.

#### Scenario: Assign and enforce a guest role

- **WHEN** an owner assigns a configured guest account to a shared vault
- **THEN** openPass SHALL permit read-only online access to that vault
- **AND** it SHALL deny access to private vault operations, other shared vaults, and attempts to assign a second active guest membership

#### Scenario: Remove shared vault access

- **WHEN** the owner removes a member
- **THEN** openPass SHALL deny the member's subsequent reads and writes and clear open browser data when it observes the removal
- **AND** it SHALL record role changes, removals, and scoped authorization denials in the protected audit

### Requirement: Recipient-scoped personal login links

The standalone vault SHALL let an unlocked owner share one active personal login revision with a configured recipient in the same issuer and tenant. The browser SHALL encrypt a copy of the title, username, website and password using a fresh link key. The link key SHALL stay out of HTTP requests, service storage and audit. The recipient SHALL authenticate as the selected subject and present the complete link to decrypt the copy.

#### Scenario: A link is forwarded or opened after expiry

- **WHEN** a different account opens the link or the receiving account requests it at or after the expiry time
- **THEN** openPass SHALL deny delivery without revealing the item or its encrypted copy

#### Scenario: A recipient opens a second share in the same tab

- **WHEN** the recipient follows another item link in a tab displaying a shared login or waiting for a delivery
- **THEN** the page SHALL remove the new fragment from the address bar and clear the previous login and its reveal authority
- **AND** a late reply for the previous link SHALL NOT display its fields or change the new link's status
- **AND** revealing a replacement SHALL require a complete link, a new explicit action and successful authorization for that link
- **AND** an incomplete link SHALL leave the prior login hidden and give instructions to reopen the complete link

#### Scenario: A shared login expires while the recipient's browser is asleep

- **GIVEN** the recipient has revealed a shared login or is waiting for an authorized delivery
- **WHEN** the browser resumes at or after the earlier of link expiry and recipient session expiry
- **THEN** the receiving page SHALL clear the title, username, website and password on resume before accepting input, without waiting for the next server check
- **AND** a delivery received after that deadline SHALL NOT reveal the login
- **AND** an installed mobile view that entered the background SHALL keep those fields empty until a new explicit reveal succeeds

#### Scenario: An owner inspects or ends a share

- **WHEN** the owner views the selected item's links, revokes one, or archives or trashes the source item
- **THEN** openPass SHALL scope the history to that item, retain the delivery and withdrawal metadata, and stop subsequent delivery for withdrawn links
- **AND** restoring a source item SHALL leave retired links revoked

### Requirement: Scoped sharing and account recovery

openPass SHALL support scoped shared vaults, household and team membership, guests, and item sharing with explicit recipients, expiry and revocation controls, and audit history. It SHALL provide device enrollment, lost-device removal, and account recovery with documented actor and key access requirements.

#### Scenario: Expiring or revoked share

- **WHEN** a recipient requests a shared item after the share is revoked or expires
- **THEN** openPass SHALL reject the new access and retain share history for an authorized operator

#### Scenario: Recovery with openWallet unavailable

- **WHEN** an eligible recovery actor completes the configured recovery procedure from a replacement device
- **THEN** openPass SHALL restore eligible vault access using its standalone recovery policy

### Requirement: Standalone encrypted backup and controlled recovery

openPass SHALL provide operators a consistent standalone vault snapshot encrypted to a separately held recovery key. The archive SHALL preserve client ciphertext and wrapped vault keys. A public-key holder SHALL be able to create a backup without the private recovery key or user unlock credentials. Restore SHALL require the private key and expected digest from the protected backup receipt and SHALL publish only to a fresh path.

#### Scenario: Stage a consistent standalone restore

- **WHEN** the recovery operator stages an authenticated backup for the approved source
- **THEN** openPass SHALL verify SQLite integrity and hold the restored database until the operator releases it using its receipt
- **AND** it SHALL retire restored offline enrollments, shared and family memberships, family invitations, family benefit links, organization group memberships, item links, emergency kits, and recovery requests and invalidate pre-restore signed key updates before access can resume
- **AND** it SHALL retain organization group definitions and required vault policies, and require fresh directory reconciliation at a newer revision

#### Scenario: A restore receipt is incomplete

- **GIVEN** a staged standalone database passes SQLite integrity checks
- **WHEN** its restore receipt is missing, ambiguous or invalid
- **THEN** openPass SHALL refuse both service startup and release, even if the operator supplies the original digest
- **AND** a newly restored database SHALL remain identifiable if its receipt table is lost
- **AND** a valid pending receipt SHALL allow release only with the matching protected digest and a release time at or after staging
- **AND** repeating a successful release with the matching digest SHALL preserve the first release time

#### Scenario: Restore without account or vault device authority

- **WHEN** a backup includes the vault of an owner with a registered phone and an approved Personal grant
- **THEN** the snapshot and restored database SHALL omit the account registration and device envelope, while the source retains both
- **AND** even the original phone SHALL require a fresh registration and separate Personal approval before device unlock can resume

#### Scenario: An eligible owner unlocks after recovery

- **WHEN** the restore is released, current access policy is reconciled, and an eligible owner authenticates
- **THEN** the owner SHALL be able to open the restored vault using unlock credentials valid for that snapshot
- **AND** server and backup operator access alone SHALL leave protected item contents encrypted

### Requirement: Portable migration

openPass SHALL provide authorization and format checks for importing and exporting supported non-passkey vault records, with outcomes reported per item. It SHALL handle retries without duplicating successful imports and coordinate eligible passkey migration through openWallet's provider-to-provider exchange.

#### Scenario: A mixed password-manager export is imported

- **WHEN** an authorized user starts a mixed migration containing vault items and passkeys
- **THEN** openPass SHALL report each item as imported, already imported, handed off, unsupported, or failed with a recovery action
- **AND** openPass SHALL persist only the authorized opaque references returned by openWallet for successful passkey transfers

#### Scenario: Import supported records into a standalone personal vault

- **WHEN** an unlocked owner submits a supported migration file
- **THEN** openPass SHALL validate and encrypt supported records in the browser and report an outcome for each parsed record
- **AND** it SHALL skip passkeys, preserve existing items, and record the successful import transaction so retries cannot duplicate those records

#### Scenario: Export the current standalone personal records

- **WHEN** an unlocked owner verifies the current vault passphrase and requests a portable export
- **THEN** openPass SHALL generate a local file for supported current non-passkey records and report omitted records
- **AND** openPass SHALL keep plaintext export contents and passkey material outside the service

#### Scenario: Personal changes while the owner prepares a plaintext export

- **GIVEN** an unlocked owner has verified the vault passphrase and the browser is preparing a local export
- **WHEN** another tab edits or archives an item before the final snapshot check, or the browser cannot confirm the snapshot
- **THEN** openPass SHALL discard the prepared export without downloading a file or reporting successful rows
- **AND** it SHALL explain how to retry while the vault is open
- **AND** a fresh, authorized retry SHALL export only eligible current records
- **AND** locking the vault before the final response SHALL prevent that response from starting a download
