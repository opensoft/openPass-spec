## Purpose

Guide a new mobile openPass owner from first launch to a usable Personal vault, with safe alternatives for returning owners and independently optional phone, recovery and migration steps.

## ADDED Requirements

### Requirement: 01 Welcome

The mobile client SHALL offer a simple first launch with Create account, Sign in and Recover access. Standalone onboarding SHALL work when openWallet is absent or unavailable.

#### Scenario: M01-01 Start a new account

- **WHEN** a signed-out user opens openPass and selects **Create account**
- **THEN** the client SHALL open 02 without requesting wallet installation, biometric enrollment, file access or a recovery secret.

#### Scenario: M01-02 Use an existing account

- **WHEN** a returning owner chooses **Sign in** and successfully authenticates
- **THEN** the client SHALL resolve the account and show an existing Personal vault locked, with applicable unlock and recovery options.
- **AND** a cancelled sign-in SHALL return to 01 without creating an account or vault.

#### Scenario: M01-03 Recover access

- **WHEN** a user chooses **Recover access**
- **THEN** the client SHALL distinguish account sign-in help from recovery of a forgotten vault passphrase.
- **AND** starting or cancelling help SHALL leave account bindings, kits and vault data unchanged.

### Requirement: 02 Create account

The client SHALL collect an email first, discover an applicable organization automatically and request address confirmation before revealing organization-specific information.

#### Scenario: M02-01 Validate the address

- **WHEN** the field is empty or malformed and the user submits
- **THEN** the client SHALL show an actionable inline error, retain the editable input and send no request.

#### Scenario: M02-02 Request a link once

- **WHEN** a valid address is submitted, including repeated taps during submission
- **THEN** the client SHALL have one pending request for that attempt, show progress and open 03 on acceptance.
- **AND** the response before confirmation SHALL reveal neither whether the account exists nor which company manages it.

#### Scenario: M02-03 Retry or leave

- **WHEN** delivery cannot be requested or the network fails
- **THEN** the client SHALL keep the address editable, explain how to retry and avoid claiming that mail arrived.
- **AND** **Back** SHALL return to 01 and **Sign in** SHALL enter the returning-owner path without provisioning a vault.

#### Scenario: M02-04 Delay organization disclosure

- **WHEN** an address is entered or changed before mailbox confirmation
- **THEN** openPass SHALL return a neutral confirmation step, withhold company and membership details and invalidate the superseded attempt. Never carry a prior address’s organization choice forward.

### Requirement: 03 Confirm your email

The service SHALL accept a link or a six-digit code for the same outstanding address-confirmation attempt. Both proofs SHALL be single-use, time-limited and bound to that purpose. The service SHALL limit retries and resends.

#### Scenario: M03-01 Follow the link

- **WHEN** the owner opens the latest valid confirmation link from the mail app
- **THEN** the service SHALL confirm the bound address once, retire the companion code and return the requesting flow to the appropriate sign-in choice.
- **AND** a confirmed existing account SHALL enter its authorized sign-in path without replacing its credentials.

#### Scenario: M03-02 Enter a code instead

- **WHEN** the owner selects **Enter six-digit code**
- **THEN** the client SHALL support typing or pasting six digits including a leading zero, require all six and offer a clear correction for invalid input.
- **AND** a valid submission SHALL have the same result as the link and retire that link.

#### Scenario: M03-03 Confirm elsewhere

- **WHEN** the owner selects **I’ve already confirmed** after opening the email elsewhere
- **THEN** the original client SHALL advance only on a successful check of its own confirmed attempt.
- **AND** a pending result SHALL keep 03 visible with help. Confirmation alone SHALL NOT sign another device in or unlock Personal.

#### Scenario: M03-04 Resend or change email

- **WHEN** a request is accepted
- **THEN** the client SHALL offer inbox help and show a 30-second resend countdown, respecting any longer service cooldown.
- **AND** a successful resend SHALL replace the link and code together. Changing address SHALL invalidate the previous attempt and return to 02.

#### Scenario: M03-05 Reject stale or incorrect proof

- **WHEN** the proof is wrong, expired, replayed, superseded or belongs to a different attempt
- **THEN** the client SHALL remain unconfirmed, explain how to retry or request fresh mail and respect any rate limit.
- **AND** a late confirmation SHALL NOT advance a different address or a cancelled flow.

### Requirement: 04 Set up your sign-in method

For a confirmed standalone account the client SHALL default to passwordless email and offer an account password or an optional openWallet passkey where available. It SHALL enforce required organizational sign-in and distinguish account sign-in from vault unlock.

#### Scenario: M04-01 Choose passwordless email

- **WHEN** a new standalone owner accepts **Email link or code**
- **THEN** the service SHALL bind the choice to the confirmed enrollment without requiring an account password or openWallet.
- **AND** each subsequent email sign-in SHALL require a fresh sign-in link or code. An old registration message SHALL NOT satisfy it.

#### Scenario: M04-02 Choose an account password

- **WHEN** the owner chooses **Account password**
- **THEN** the client SHALL mask both entries, allow independent reveal, show the applicable requirements and reject a mismatch before saving.
- **AND** the sign-in password SHALL NOT prefill, replace or automatically open the vault.

#### Scenario: M04-03 Use an openWallet passkey

- **WHEN** the owner chooses **Passkey with openWallet**
- **THEN** openPass SHALL request the wallet ceremony for the intended account, accept only an authorized matching result and retain only permitted references and display metadata.
- **AND** cancellation, a mismatched return or wallet unavailability SHALL leave setup incomplete and allow other policy-permitted methods. Private passkey material SHALL remain outside openPass.

#### Scenario: M04-04 Follow the organization route

- **WHEN** a confirmed address matches an exact verified domain that the account may discover
- **THEN** the client SHALL identify the organization, offer its configured single sign-on and allow another email.
- **AND** only a verified provider return for the correct issuer, subject, organization and initiating attempt with confirmed membership SHALL authorize organization access. A domain match alone SHALL grant nothing.
- **AND** If several work contexts qualify, the client SHALL require a choice. It SHALL recheck allowed methods on return and SHALL NOT replace required work sign-in with a Personal method.

#### Scenario: M04-05 Handle provider failure

- **WHEN** discovery fails, membership is denied, a required provider is unreachable or the owner cancels
- **THEN** the client SHALL offer retry or another address without silently bypassing required sign-in, attaching membership or linking an existing account by email alone.
- **AND** a supported Android authorization return SHALL go back to the initiating client once. A failed return SHALL NOT start a second browser flow.

#### Scenario: M04-06 Resolve Personal before creation

- **WHEN** the owner completes an allowed sign-in method
- **THEN** openPass SHALL show 05 only after confirming that Personal is absent for this account.
- **AND** confirmed presence SHALL lead to the existing locked vault. Unknown or failed lookup SHALL offer retry without a create or overwrite action.

#### Scenario: M04-07 Require a bound work identity

- **WHEN** a verified address matches a permitted company but its provider proof names a different tenant or lacks an active membership
- **THEN** openPass SHALL offer a join request only where allowed and deny work access until a current subject, issuer, tenant, transaction and membership all match. Never merge accounts by email or unlock a vault on sign-in.

### Requirement: 05 Create your Personal vault

An authenticated owner SHALL be able to create exactly one Personal vault with a separate passphrase. openPass SHALL keep plaintext passphrases, suggestions and unwrapped keys local.

#### Scenario: M05-01 Check both entries while typing

- **WHEN** the owner enters a passphrase and repeats it
- **THEN** the client SHALL require at least 16 characters, enforce the supported upper bound consistently with unlock and recovery, and enable creation only for an exact match.
- **AND** a matching prefix SHALL remain incomplete. The first divergent character SHALL trigger a red outline and accessible mismatch message, cleared when corrected.
- **AND** each field SHALL have its own labeled show or hide control and start masked.

#### Scenario: M05-02 Suggest a passphrase

- **WHEN** the owner opens **Suggest** and requests another suggestion
- **THEN** the client SHALL produce a new local suggestion and preserve the previous field values until acceptance.
- **AND** accepting SHALL populate both masked fields and allow editing. Dismissal SHALL leave the original entries unchanged.

#### Scenario: M05-03 Create and continue

- **WHEN** the owner confirms valid entries and the service commits creation
- **THEN** the client SHALL clear the entries, show one unlocked Personal with zero items and offer 06 without granting phone unlock or activating a kit.
- **AND** **What if I forget my passphrase?** SHALL explain kit setup and why email sign-in alone cannot recover Personal.

#### Scenario: M05-04 Lose a creation response

- **WHEN** the owner retries after a lost response or another client creates Personal first
- **THEN** openPass SHALL reconcile the authoritative vault identity before another write and preserve any existing keys, grants and items.
- **AND** leaving before submission SHALL clear the draft. Returning after confirmed creation SHALL NOT re-create Personal.

### Requirement: 06 Set up this phone

Phone setup SHALL be optional. The client SHALL distinguish local qualification, account registration, current verification and a separate Personal unlock permission. Each SHALL have an accessible status and a clear next action.

#### Scenario: M06-01 Skip or use unsupported hardware

- **WHEN** the owner chooses **Use passphrase for now** or qualification finds no supported protection
- **THEN** the client SHALL offer 07 with passphrase access intact, explain any limitation and allow later setup in settings.
- **AND** a skip SHALL NOT create a grant, erase existing registrations or silently select a weaker protection mode.

#### Scenario: M06-02 Qualify the phone

- **WHEN** the owner starts Key Check
- **THEN** the client SHALL explain each hardware check, explicitly instruct the owner to cancel the cancellation prompt, show any failed step with text and color and allow retry.
- **AND** it SHALL remove temporary test keys and report the supported protection level with **Done** and an optional reviewed report. Passing the check alone SHALL NOT register, verify or unlock.

#### Scenario: M06-03 Register and verify at account level

- **WHEN** a signed-in owner accepts or edits the suggested device name and completes the permitted platform challenge
- **THEN** openPass SHALL verify possession and current registration for that account and phone independently of Personal, including when Personal is absent or locked.
- **AND** the client SHALL show verified status only after success. A cancelled challenge SHALL NOT register the phone or grant vault access.

#### Scenario: M06-04 Enable unlock for Personal

- **GIVEN** Personal is open and this account phone is verified
- **WHEN** the owner enables **Allow this phone to unlock Personal**
- **THEN** the client SHALL reuse the registered name, require fresh platform approval for Personal and show the switch on only after the service confirms the bound grant.
- **AND** it SHALL NOT require a second name, pairing code, sign-in or passphrase for this same-phone approval. Cancellation SHALL leave the switch off and the open vault unchanged.

#### Scenario: M06-05 Try the granted unlock

- **WHEN** the owner locks Personal and selects its device unlock action
- **THEN** access SHALL require this vault's current grant, online authorization and fresh platform proof with fingerprint or PIN only where the protection level permits.
- **AND** compatibility mode SHALL retain its separate opt-in and required strong biometric prompts. Cancellation SHALL leave Personal locked. Passphrase access SHALL remain available.

#### Scenario: M06-06 Separate the display and authorization clocks

- **WHEN** verification succeeds
- **THEN** a labeled three-minute ring SHALL drain while authorized, with silent checks every 15 seconds. Polls SHALL NOT restart the ring, extend the session or count as vault activity.
- **AND** eligible early **Reverify** SHALL refresh the ring on success. Expiry or check failure SHALL clear readiness immediately and offer a fresh verification action with an explanation. Reconnection alone SHALL NOT restore it.
- **AND** The shield SHALL also state the remaining time in words and announce the warning at 36 seconds remaining. Only a deliberate verification completed while the previous window is valid can renew that window.

#### Scenario: M06-07 Lock independently of verification

- **WHEN** the owner locks Personal, leaves the app, or reaches five minutes of inactivity or an earlier policy limit
- **THEN** the client SHALL clear decrypted material and pending unlocks. Manual and idle lock SHALL preserve any still-current, authorized account verification.
- **AND** revocation, sign-out, lost authorization or an account change SHALL clear the affected state and reject late successes. Device status alone SHALL never release a vault key.

#### Scenario: M06-08 Read the shield without relying on color

- **WHEN** the owner opens the device shield in the header
- **THEN** openPass SHALL explain the qualification level, current verification and next permitted action. Show qualification for an unqualified phone, verification for a registered phone that is ready to verify and early recheck while valid.
- **AND** the shield SHALL distinguish unqualified, unverified and verified states with a label and shape as well as color. The vault lock SHALL report its own locked or open state and whether device unlock is enabled for that vault.

#### Scenario: M06-09 Expire a verification during a silent check

- **WHEN** a check starts with one second left and succeeds after the three-minute deadline
- **THEN** openPass SHALL clear readiness at the deadline, discard the late result and require a fresh verification. A manual refresh that has not completed by expiry cannot restore the expired state.

#### Scenario: M06-10 Return after the phone sleeps

- **WHEN** the app returns after four minutes away despite a changed local clock
- **THEN** openPass SHALL leave Personal locked, remove the expired indicator and offer Verify device. If elapsed time cannot be trusted, require verification again. Never count a background return as vault activity.

### Requirement: 07 Set up your Emergency Kit

The owner SHALL be able to defer setup or prepare, save or print, confirm and activate one kit for Personal. Text and QR SHALL encode the same recovery secret. The non-secret kit ID SHALL distinguish copies without authorizing recovery.

#### Scenario: M07-01 Prepare using existing authority

- **WHEN** an owner with Personal open selects **Save a PDF** or **Print a copy**
- **THEN** openPass SHALL offer current passphrase confirmation, or a fresh permitted platform prompt when online with a verified registration and current Personal permission.
- **AND** cancellation or unsuccessful proof SHALL generate no usable kit and preserve the existing passphrase, permissions and items.

#### Scenario: M07-02 Save or print a private copy

- **WHEN** preparation succeeds
- **THEN** the client SHALL identify the proposed kit as inactive, mask text and QR together and let the owner reveal or hide both. PDF and print SHALL carry the same ID, readable recovery code, scannable equivalent and recovery instructions.
- **AND** the client SHALL warn the owner to protect the copy outside Personal, use a private printer and collect the output. Neither representation of the secret SHALL go to the openPass service or logs.
- **AND** cancelling or failing output SHALL offer retry or another format without reporting an active kit.

#### Scenario: M07-03 Confirm a usable copy

- **WHEN** the owner has accessed a copy, confirmed it is readable and safe outside openPass, and explicitly chooses activation
- **THEN** activation SHALL require an unexpired bound request and current authority. Phone activation SHALL require a second fresh platform proof that the replacement permission works.
- **AND** success SHALL show the service-confirmed ID, retire a previous kit atomically, preserve passphrase and item revisions and retain only authorized replacement permissions. The owner can continue to 08.
- **AND** a preview, return from print or save, or an unchecked confirmation SHALL NOT activate a kit.

#### Scenario: M07-04 Defer setup

- **WHEN** the owner chooses **Set up later**
- **THEN** the client SHALL explain the risk, offer a return to setup and, after confirmation, continue to 08 without activating a proposal. Security settings SHALL offer later setup.

#### Scenario: M07-05 Check deadlines before submitting proof

- **WHEN** an initial phone proof arrives at or after 90 seconds, or activation reaches the earlier of the service deadline and ten minutes from challenge issue
- **THEN** openPass SHALL count delivery and time away, refuse the late operation, clear proposed material and offer fresh setup. A delayed screen timer SHALL NOT extend the window.
- **AND** expiry SHALL leave any active kit, vault items and existing phone permissions unchanged.

#### Scenario: M07-06 Lock before activation

- **WHEN** Personal locks before submission
- **THEN** the client SHALL hide both representations and require unlock, a fresh saved-copy acknowledgment and any fresh phone proof before proceeding within the remaining window.

#### Scenario: M07-07 Lose the activation reply

- **WHEN** a submitted activation has an unknown result
- **THEN** the client SHALL lock Personal, discard the pending confirmation, advise retaining both copies if replacing, and reconcile the active ID after unlock without replaying activation or guessing which copy works.

#### Scenario: M07-08 Use the kit during recovery

- **WHEN** the signed-in owner chooses recovery
- **THEN** the client SHALL accept either local QR scanning or manual entry, offer typing when camera access is denied and enforce the same active-kit and vault proof for both routes.
- **AND** successful recovery SHALL consume the same kit for both representations, preserve original item revisions and retire prior access as required by the vault recovery policy. An invalid, stale or previously consumed kit SHALL change nothing.

#### Scenario: M07-09 Handle missing private output

- **WHEN** the selected phone cannot safely print, save or verify the proposed kit copy
- **THEN** openPass SHALL offer another eligible private output or defer. Keep the previous kit active and prevent activation until the owner has a readable copy and supplies any required second proof within the original window.

### Requirement: 08 Import your passwords

The owner SHALL be able to start empty or review authorized password imports for unlocked Personal without connecting an external account. openPass SHALL exclude passkey secrets and keep normal imports usable without openWallet.

#### Scenario: M08-01 Choose a supported source

- **WHEN** the owner selects a source
- **THEN** the client SHALL use the same versioned source list as P36. It SHALL offer supported login CSV mappings for 1Password, Bitwarden, Chrome, Edge, Firefox, Brave and generic CSV with source-specific help. It SHALL disable file selection for 1PUX, Bitwarden JSON or any other profile unless this client explicitly accepts the layout, version and limits.
- **AND** file selection SHALL be limited to the document selected by the owner. A cancellation SHALL return to source selection without writes or a request for another manager's password.

#### Scenario: M08-02 Inspect locally

- **WHEN** an export is selected
- **THEN** the client SHALL check the actual format and supported version locally, reject unsupported or unsafe input with a reason and retry action, and warn that exports may contain readable passwords.
- **AND** the preview SHALL keep passwords hidden. File bytes, plaintext records, passkey material and file paths SHALL stay out of service requests, diagnostics and analytics.

#### Scenario: M08-03 Match CSV columns

- **WHEN** a CSV is selected
- **THEN** the client SHALL suggest editable matches for title, website, username, password and optional notes. It SHALL show the source headers and allow omission of notes.
- **AND** ambiguous or missing required mappings, reuse of a column or mapping a recognized password column into a visible field SHALL block review with an actionable error. Changing a mapping SHALL recompute the preview.

#### Scenario: M08-04 Review duplicates and conflicts

- **WHEN** parsed logins are compared with one another and existing Personal items
- **THEN** the client SHALL skip exact duplicates and exclude same-account conflicts until resolved. For two differing source rows the owner can skip both, keep either or keep both as separate logins.
- **AND** no existing record SHALL be silently replaced. Conflicting destination records SHALL remain unchanged. Skipped, incomplete and unsupported rows including passkeys SHALL have visible reasons.

#### Scenario: M08-05 Confirm an exact selection

- **GIVEN** a seven-entry sample with three ready logins, two conflicting versions, one exact duplicate and one excluded passkey
- **WHEN** the owner opens the review
- **THEN** the initial action SHALL read **Import 3 logins**. Keeping both versions SHALL change it to **Import 5 logins**. Selecting nothing SHALL disable the action.
- **AND** only explicit confirmation SHALL submit the selected, locally encrypted logins for the authorized destination. Keeping both in this example SHALL report five imported and two skipped when all selected records succeed.

#### Scenario: M08-06 Cancel or lose authorization before submission

- **WHEN** review is cancelled, Personal locks or the account, permission or destination changes before submission
- **THEN** the client SHALL discard the sensitive preview, reject stale confirmations and write nothing.

#### Scenario: M08-07 Reconcile an interrupted import

- **WHEN** a submitted import partially succeeds or loses its reply
- **THEN** the client SHALL reconcile the original transaction, account for every parsed record with a reason or next action and retry only eligible unresolved records without duplicating a successful write.

#### Scenario: M08-08 Finish the import

- **WHEN** import completes
- **THEN** the client SHALL show imported and skipped counts, any failures and their remedies, offer **Open Personal** and remind the owner to verify the result and remove the export safely.

#### Scenario: M08-09 Start empty

- **WHEN** the owner selects **Start with an empty vault**
- **THEN** the client SHALL skip the file picker, leave vault contents unchanged and offer **Add a login** and later import from Settings. A new empty Personal SHALL show zero items. Both import and skip SHALL provide access to My vaults.

#### Scenario: M08-10 Check the local format list

- **WHEN** a supported browser CSV has renamed headings or quoted commas and optional notes
- **THEN** openPass SHALL preview the mapping locally, require unambiguous required fields and offer omission of optional notes. Report each malformed record without echoing the source. Let the owner return to Start empty before committing.

### Requirement: Cross-screen continuity and accessibility

The client SHALL preserve confirmed progress without saving secret inputs in navigation state. It SHALL keep the flow usable with touch, the keyboard and a screen reader.

#### Scenario: MX-01 Resume after interruption

- **WHEN** the app restarts, a session expires or an identity changes at any step
- **THEN** the client SHALL re-establish the correct account, resolve confirmed progress and present a safe next step without recreating a vault, re-enabling a grant, activating a kit or repeating an import.
- **AND** navigation history, logs and persisted drafts SHALL contain no raw email proofs, passphrases, QR contents, device challenges or plaintext exports.

#### Scenario: MX-02 Use accessible controls

- **WHEN** a user navigates each screen with enlarged text, the on-screen keyboard or a screen reader
- **THEN** focused fields, actions and error messages SHALL remain reachable, labeled and in reading order. Closing a sheet SHALL return focus to its trigger.
- **AND** errors, permission status and success SHALL have text or accessible names independent of color. Timers SHALL announce meaningful changes without reading every tick.

#### Scenario: MX-03 Review setup progress

- **WHEN** the owner reviews the checklist after creating Personal or the summary after importing or starting empty
- **THEN** the client SHALL distinguish completed, skipped, unavailable and interrupted steps from confirmed state. It SHALL offer eligible unfinished steps and **My vaults** without forcing phone registration, kit activation or import.
- **AND** the summary SHALL contain no secrets. Resuming a step SHALL recheck authorization and SHALL NOT repeat a prior write.
