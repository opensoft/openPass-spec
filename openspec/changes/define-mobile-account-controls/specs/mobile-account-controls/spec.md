## Purpose

Define how openPass handles account, devices, sessions and alerts on mobile. Signing in, trusting a phone, opening a vault and acknowledging an alert have different consequences.

## ADDED Requirements

### Requirement: P27 Account and settings

openPass SHALL keep profile, authentication, device settings and account deletion independent of vault contents.

#### Scenario: P27-01 Update sign-in methods

- **WHEN** the owner edits a profile, sign-in method or account second factor
- **THEN** openPass SHALL verify sensitive changes, show confirmed methods and prevent removal of the last viable sign-in or recovery path. A pending change leaves the prior method usable.

#### Scenario: P27-02 Review settings

- **WHEN** a signed-in owner opens biometric preferences, alerts, security or sessions
- **THEN** openPass SHALL identify this phone and current session, route to the relevant settings and keep per-vault permission separate from account registration. Merely opening settings changes nothing.

#### Scenario: P27-03 Review account deletion

- **WHEN** the owner starts deletion
- **THEN** openPass SHALL list affected data, outstanding transfers and retention effects. Block deletion while ownership is unresolved, require fresh verification and an explicit final decision, and retain the account if cancelled.

#### Scenario: P27-04 Open the signed-in account

- **WHEN** a person opens Account & settings from the avatar
- **THEN** openPass SHALL show the current verified identity and the applicable personal, work and device controls. Open a child view without changing a setting, membership, vault selection or lock. A standalone account requires no organization or wallet.

#### Scenario: P27-05 Review the profile draft

- **WHEN** the owner edits a display name or picture
- **THEN** openPass SHALL show where the profile is visible and distinguish unsaved edits. Validate the name, require Save and show the confirmed profile on return. Let the owner discard or continue editing. Display attributes confer no identity or membership.

#### Scenario: P27-06 Verify both sides of an email change

- **WHEN** the owner requests a different address
- **THEN** openPass SHALL require fresh proof for the current account and separate verification of the exact new address. Mark it pending and keep the previous verified address usable until confirmation. Cancellation, expiry, mismatch or replay cannot replace it. Changing email cannot establish organization membership.

#### Scenario: P27-07 Protect viable sign-in and recovery

- **WHEN** the owner selects a default or disconnects a method
- **THEN** openPass SHALL identify confirmed, pending, available and required methods. Require fresh proof before a sensitive change and verify a permitted remaining method before removal. Prevent loss of the last viable sign-in or recovery route. Resolve the default only after success. Never change a vault passphrase.

#### Scenario: P27-08 Respect provider and wallet boundaries

- **WHEN** the owner connects a method or changes the account password
- **THEN** openPass SHALL require current identity and method proof. Validate matching password entries, or match a single authorized return to its initiating identity and provider. Reject cancelled, wrong or unavailable returns without losing the prior method or bypassing work sign-in. Keep private passkeys and their lifecycle in openWallet. Disconnect only the openPass reference.

#### Scenario: P27-09 Replace an account second factor

- **WHEN** the owner changes two-step verification
- **THEN** openPass SHALL show which sign-in it protects. Require fresh authentication, test the new factor and confirm the replacement before retiring the old one. A failed test keeps the old method usable. Distinguish account recovery codes, vault Emergency Kits and codes for saved websites. Expose no code in the status view.

#### Scenario: P27-10 Use the current phone permission

- **WHEN** the owner opens biometric unlock from settings
- **THEN** openPass SHALL identify the exact phone, registration, verification, lock and selected vault grant separately. Reuse P28 for qualification and current verification. Require an open vault, verified phone and fresh local confirmation to edit its permission. Withdrawal ends only affected grants and bound sessions. Registration and unrelated access survive.

#### Scenario: P27-11 Preview delivery preferences

- **WHEN** the owner chooses push, email or lock screen details
- **THEN** openPass SHALL show effective delivery for that channel including mandatory account security alerts, verified destination and blocked system permission. Keep category choices through denial and recheck system status on return. Default to a private preview. Never put credentials, codes or private item names in public notifications. Read state and actions belong to P30.

#### Scenario: P27-12 Limit local exposure

- **WHEN** the owner edits security preferences
- **THEN** openPass SHALL offer only permitted idle limits up to five minutes. Backgrounding locks vaults immediately. Keep device verification separate. Clear only the unchanged openPass copy where supported on lock or within at most 30 seconds. Preserve later copies and disclose unavailable clearing before copying. A recent-apps cover preference cannot weaken lock or mandatory privacy controls.

#### Scenario: P27-13 Return from session review

- **WHEN** the owner opens Active sessions or signs out here
- **THEN** openPass SHALL reuse P29.1 with its caller, exact current session and target list. Confirm one session or the reviewed set of other sessions, report partial outcomes and refresh remaining sessions. Signing out this phone locks its vaults and returns to sign-in. Registration, unrelated sessions, grants and the account survive.

#### Scenario: P27-14 Inventory consequences before deletion

- **WHEN** the owner opens the deletion checklist
- **THEN** openPass SHALL show the exact account, Personal data and history, ended access, surviving shared and company data, external accounts, passkeys, offline copies, exports and applicable retention effects. Offer optional encrypted Personal export through P36 without assuming success. Do not claim remote erasure. Hide ownership work when none exists.
- **AND** The review SHALL separate what disappears with this account, what policy retains and what remains outside openPass. Each retained category SHALL name its responsible service, purpose and deadline or specific release condition.

#### Scenario: P27-15 Resolve each ownership obligation

- **WHEN** a pending deletion has an owned household or company
- **THEN** openPass SHALL block completion and reuse the authorized P38 handoff for each exact scope. Require fresh owner confirmation and independent verified acceptance by an active organizer or admin respectively. Until confirmed, pending, failed, declined, cancelled or stale transfers leave the obligation unresolved. After acceptance return with Member or ordinary Admin respectively. Keep unrelated vault ownership separate and block unresolved independent obligations.

#### Scenario: P27-16 Preserve company admin coverage on exit

- **WHEN** the departing account is the only remaining active company admin besides the owner
- **THEN** openPass SHALL block voluntary deletion after the ownership transfer until another eligible admin is confirmed by the new owner. Recheck membership and minimum coverage at commit. Never self-promote, silently appoint anyone, transfer item ownership or delay separate company revocation. Keeping the account preserves completed transfers and lists any still pending.

#### Scenario: P27-17 Require a distinct final decision

- **WHEN** the current checklist permits deletion
- **THEN** openPass SHALL review permanent loss and retained data again. Require an explicit acknowledgement, fresh identity proof bound to the current review and a separate final confirmation. A vault kit cannot undo deletion. Cancel, a failed check, lock, changed scope or session expiry invalidates that proof and leaves the account intact.

#### Scenario: P27-18 Reconcile the original decision

- **WHEN** a change or deletion response is interrupted
- **THEN** openPass SHALL show an unresolved status, block duplicates and check the same scoped decision. Show success only on authoritative completion. After confirmed noncompletion require a new review and proof. After deletion end account access without deleting unrelated shared data, work identities or wallet passkeys.

#### Scenario: P27-19 Keep settings private and accessible

- **WHEN** the interface is interrupted or used with a keyboard, enlarged text or assistive technology
- **THEN** openPass SHALL name controls, announce effective state and errors without secrets, keep focus within open sheets and restore it on dismissal. Clear abandoned sensitive drafts, withhold protected details offline and recheck account, phone, session and authority on return. Never replay a decision.

#### Scenario: P27-20 Require an applicable retention schedule

- **WHEN** one retained category lacks its owner, purpose or an effective disposal rule
- **THEN** openPass SHALL identify the unresolved category without exposing protected content, disable final deletion and offer a policy refresh or exit. An optional export cannot bypass this check.

#### Scenario: P27-21 Reopen a changed disclosure

- **WHEN** the policy version or affected account changes after acknowledgement
- **THEN** openPass SHALL invalidate the acknowledgement and proof, show the changed effects and require fresh review. A previous successful ownership handoff stays effective.

#### Scenario: P27-22 Distinguish account closure from purge

- **WHEN** the service confirms closure while a named retention rule still applies
- **THEN** openPass SHALL report closure and the remaining category and release condition separately. End account access and keep the signed-out result free of private records. Do not claim all copies have been erased.

#### Scenario: P27-23 Handle an unavailable ownership check

- **WHEN** the company route is unavailable or the directory returns only some memberships
- **THEN** openPass SHALL keep the unresolved obligation visible, block voluntary deletion and allow independent account use. Offer an approved management route or retry without assuming there are zero obligations.

#### Scenario: P27-24 Decline an unavailable export

- **WHEN** the account has no eligible Personal backup route or the owner cancels export
- **THEN** openPass SHALL explain that no verified backup was made, retain the account and allow a deliberate return to deletion review without requiring a file. Keep ownership and retention checks mandatory.
- **AND** Any offered deletion export SHALL use the eligible encrypted Personal route only. On return the client SHALL refresh the checklist and require separate, fresh deletion proof even if export succeeded.

#### Scenario: P27-25 Keep the last approved sign in route

- **WHEN** a provider becomes mandatory while a person edits a preferred method or recovery factor
- **THEN** openPass SHALL refresh the current policy, block a disallowed fallback and keep the prior configuration until a permitted replacement passes a separate verification. A new email alone cannot change the work binding.

### Requirement: P28 Trusted devices

openPass SHALL separate account registration, online verification and the unlock permission for each vault.

#### Scenario: P28-01 Register this phone

- **WHEN** an eligible signed-in owner accepts the automatic device name and verifies locally
- **THEN** openPass SHALL register a single account device and allow online verification with every vault locked. Cancel creates no registration and unsupported hardware keeps passphrase access.

#### Scenario: P28-02 Grant one permission

- **WHEN** the owner inspects registration and last use and enables unlock in an open vault
- **THEN** openPass SHALL require fresh local confirmation without a second passphrase, bind the switch to this phone and vault and leave other vaults unchanged. Cancellation preserves the prior switch state.

#### Scenario: P28-03 Remove only a permission

- **WHEN** the owner disables one vault permission
- **THEN** openPass SHALL stop device unlock for that vault while preserving the account registration and passphrase access. Never turn remote inspection into a new device grant.

#### Scenario: P28-04 Revoke account trust

- **WHEN** the owner confirms device removal
- **THEN** openPass SHALL invalidate its linked permissions and bound sessions, show pending offline exposure separately and require fresh registration for reuse. Preserve saved items and other devices.

#### Scenario: P28-05 Identify the current registration

- **WHEN** the signed-in owner opens **Account → Trusted devices**, refreshes the list or selects a device
- **THEN** openPass SHALL distinguish this app profile from the other registrations for this account. Show the registered name, protection or compatibility status for this phone, last use when known and the scope of each vault permission. Details SHALL identify the account, profile and registration date before a sensitive action.
- **AND** An identical name SHALL NOT select or merge a registration. If the current profile has no matching key, explain that this copy is unregistered and allow return to the original app. Never replace another registration through a name match. A failed refresh SHALL NOT imply an empty list.

#### Scenario: P28-06 Start setup on the new phone

- **WHEN** the owner selects **Add a device** or opens the shield before qualification
- **THEN** openPass SHALL direct the owner to sign in and run the optional Screen 06 qualification on the intended phone. It SHALL disclose the supported protection level, clean up temporary keys, offer a retry for a failed step and keep passphrase access available. Qualification alone SHALL NOT register a device or grant vault access.
- **AND** An unsupported phone SHALL explain the limitation without offering an ineffective retry. An eligible compatibility path SHALL require explicit opt-in after explaining exposure of unsealed key material in memory and two fresh strong biometric prompts per unlock. It SHALL NOT accept PIN-only unlock or silently downgrade.

#### Scenario: P28-07 Register independently of Personal

- **WHEN** a qualified phone is missing its registration in the signed-in account
- **THEN** openPass SHALL suggest the device name, falling back to the model or an editable generic name. Register only after fresh permitted local proof and service confirmation for the correct profile. Reuse the confirmed name across vaults.
- **AND** Allow registration and online verification with Personal locked or absent. Neither action SHALL request a vault passphrase, open a vault or create an unlock permission. Cancellation, a failed signature or an expired request SHALL preserve previous registrations and allow a safe retry.

#### Scenario: P28-08 Show current verification without opening a vault

- **WHEN** the owner opens the shield, checks verification or loses online authorization
- **THEN** openPass SHALL distinguish qualification, registration and current verification in text and by shape. A labeled three-minute ring SHALL drain independently of silent 15-second checks and show a text warning alongside the amber cue for the last 36 seconds. Only fresh verification or deliberate Reverify completed before expiry may start a new window. Background checks SHALL NOT extend the ring, the session or the five-minute vault idle limit.
- **AND** On expiry or failed checks, clear phone readiness and offer an explanation and the next permitted step. Reconnection alone SHALL NOT verify the phone. Require explicit verification and fresh proof after expiry. Apply the separate vault lock policy on authorization loss. Manual or idle vault lock alone SHALL preserve still-valid verification.
- **AND** Controls SHALL identify the device and action to assistive technology, announce meaningful changes without per-second speech and return focus after dismissing a sheet.

#### Scenario: P28-09 Control local access for exactly one vault

- **WHEN** the owner inspects or changes **Allow this phone to unlock Personal**
- **THEN** openPass SHALL reflect the confirmed permission separately from the lock state. Changes on this phone SHALL require current verification and an open authorized vault. While locked, show a read-only state with an explicit unlock action. An enabled but unusable permission SHALL be distinguishable from no permission.
- **AND** Enabling SHALL use a fresh local approval without a second name, pairing code, sign-in or passphrase. Recheck the registration, exact vault, generation and authority before showing success. Cancellation, a lock before approval or expiration SHALL NOT enable the switch.
- **AND** A subsequent unlock SHALL require a separate current online authorization and fresh permitted proof. Cancelling either compatibility prompt SHALL release no partial proof or vault data.

#### Scenario: P28-10 Inspect activity and sign out only the selected session

- **WHEN** the owner selects **Device activity** and reviews a particular session
- **THEN** openPass SHALL distinguish dated registration, sign-in, verification and unlock events from present session state. Identify the source and time basis, label estimates or unknown locations, and offer investigation through account activity without disclosing secrets.
- **AND** On confirmed session sign-out, end only the named session. Preserve the registration, existing permissions and other sessions. A new sign-in SHALL start locked and require fresh verification. Dismissal SHALL change nothing.

#### Scenario: P28-11 Withdraw vault access without removing the phone

- **WHEN** the owner reviews a remote phone or turns off one confirmed permission from an authorized context
- **THEN** openPass SHALL identify the phone, profile, vault and sign-out consequences before confirmation. Remote inspection SHALL permit authorized withdrawal but never a silent grant. A new remote approval SHALL require a separate reviewed request.
- **AND** Confirmed withdrawal SHALL retire the selected permission and end affected bound sessions, including a session verified by that registration while Personal was locked. Clear affected verification on the next authorization check. Keep the registration, passphrase access, other permissions, unrelated sessions, saved items and revisions. Sign-in and verification alone SHALL NOT restore the removed permission.

#### Scenario: P28-12 Remove an account device deliberately

- **WHEN** the owner selects **Remove from account** for this phone or another registration
- **THEN** openPass SHALL show the account, target device and affected permissions and sessions, distinguish local sign-out from remote removal and require explicit confirmation with fresh authentication from a verified context. Back or Cancel SHALL leave access unchanged.
- **AND** On confirmed removal, reject pending and future proofs for that registration, end bound sessions and retire linked grants. Return an affected local client to sign-in. Preserve other registrations, independent sessions, vault keys, passphrase access and item revisions. Reuse SHALL require new registration and separate grants.

#### Scenario: P28-13 Reconcile uncertain device changes

- **WHEN** an action expires, the account or target changes or the service reply is missing
- **THEN** openPass SHALL dismiss stale prompts, ignore late success for the retired context and avoid displaying unconfirmed access. For an unknown result, offer a read-only lookup of current authorized state before any retry. Never replay a grant or revocation automatically.
- **AND** Keep unresolved changes distinct from success. If a matching status cannot be established, keep sensitive actions unavailable and provide a safe way to retry the lookup. Lock or sign-out SHALL clear any exposed vault material.

#### Scenario: P28-14 Report offline exposure separately

- **WHEN** an eligible Personal offline snapshot may exist on a device being reviewed or removed
- **THEN** openPass SHALL distinguish confirmed online revocation from possible access to a prepared copy. Show the last authorized deadline when known and uncertainty otherwise. Never claim remote erasure or extend the offline window through a status check.
- **AND** Under the separate Offline Mode policy the passphrase-protected Personal snapshot may remain usable until reconnection or expiry, capped at 24 hours from the last authorized refresh. Registration and verification alone SHALL NOT enable offline access. Shared vaults remain online.

#### Scenario: P28-15 Lock without resetting verification

- **WHEN** the owner locks Personal with 35 seconds of valid phone verification left
- **THEN** openPass SHALL clear vault contents immediately, keep the text warning and original deadline during the same-session recheck, and expire at the original deadline even on success. On failure clear readiness immediately. Require separate current proof to unlock.

### Requirement: P29 Account activity

openPass SHALL let the owner inspect activity and end sessions without silently removing device registrations.

#### Scenario: P29-01 Identify a session

- **WHEN** the owner opens activity by time or location
- **THEN** openPass SHALL identify this phone, label estimates and unknown locations, and show session status and last activity independently from historical attempts.

#### Scenario: P29-02 Investigate an attempt

- **WHEN** the owner flags an unfamiliar sign-in
- **THEN** openPass SHALL distinguish successful and blocked attempts, offer protective actions for active access and preserve the record even if dismissed.

#### Scenario: P29-03 End selected sessions

- **WHEN** the owner confirms sign out of one or all other sessions
- **THEN** openPass SHALL show the precise target set, retain this session for the others action and show partial failures. A cancelled decision ends no sessions.

#### Scenario: P29-04 Separate sessions from attempts

- **WHEN** the owner switches between Sessions and Sign-in history
- **THEN** openPass SHALL mark this phone, client, profile and last activity on active rows. Retain the outcome and time of each historical attempt after sign-out without presenting it as a live session.

#### Scenario: P29-05 Disambiguate devices and estimates

- **WHEN** two devices share a label or the owner groups by location
- **THEN** openPass SHALL distinguish session identifiers through safe device and time details, label approximate or unavailable locations and offer the same actions without a map. A location change cannot establish compromise.

#### Scenario: P29-06 Review an unfamiliar success

- **WHEN** the owner chooses Was this you from settings or a notification
- **THEN** openPass SHALL resolve the current account and attempt before showing the associated session. Offer targeted sign-out and account protection when unrecognized. Acknowledging or going back cannot terminate a session.

#### Scenario: P29-07 Explain a blocked attempt

- **WHEN** a blocked attempt has no active session
- **THEN** openPass SHALL show when the attempt failed and how to review protection. Offer no fictitious session to end and preserve the history after dismissal.

#### Scenario: P29-08 Freeze the sign-out targets

- **WHEN** the owner reviews one session or all others
- **THEN** openPass SHALL list the exact targets and exclude this session for the others action. A newly arrived session requires a new decision. Cancelling makes no change.

#### Scenario: P29-09 Reconcile a partial sign-out

- **WHEN** one target fails, this phone is selected or the reply is interrupted
- **THEN** openPass SHALL show confirmed results individually, refresh unknown targets before retry and retain registrations. On confirmed local sign-out lock vaults and return to sign-in. Otherwise return to the caller with remaining sessions.
- **AND** Each reviewed session SHALL show Ended, Still active or Checking status with the last confirmed time when known. An uncertain result cannot count as ended.
- **AND** Each accessible result SHALL identify its own session and offer retry only for a selected target still active after a fresh check.

#### Scenario: P29-10 Resolve a disconnected sign out

- **WHEN** two of three sessions end and confirmation for the third is lost as a fourth session appears
- **THEN** openPass SHALL keep the first two ended, look up the third by its original identity, exclude the fourth from the retry and require another decision before adding it. Preserve the device registrations.

### Requirement: P30 Notification Center

openPass SHALL route alerts to current, authenticated actions while protecting private information in transit and on lock screens.

#### Scenario: P30-01 Review an alert

- **WHEN** the owner opens a sign-in alert, security warning, invitation or expiring link
- **THEN** openPass SHALL recheck session and target status, route to the appropriate review and treat read status separately from accepting, revoking or resolving.

#### Scenario: P30-02 Manage delivery

- **WHEN** the owner adjusts notification categories, channels, quiet hours or lock screen privacy
- **THEN** openPass SHALL preview effective settings, explain mandatory security alerts and denied OS permissions, and omit credentials, codes and private item names from public previews.
- **AND** Optional push SHALL start off until consent. Lock-screen text SHALL start generic. Required security email SHALL remain independent of push and quiet hours. Reading an alert SHALL NOT change session authority.
- **AND** Each channel SHALL have an accessible label and effective state. Cancelling the preview leaves confirmed preferences unchanged.

#### Scenario: P30-03 Clear unread counts

- **WHEN** the owner marks notifications read
- **THEN** openPass SHALL clear unread markers without removing records or changing access. A stale link opens the current terminal state without replaying an action.

#### Scenario: P30-04 Filter the authenticated inbox

- **WHEN** the owner changes category or chooses Unread only
- **THEN** openPass SHALL scope counts and results to this account, show time and status without secrets and distinguish an empty list from unavailable delivery. Refresh must not mark unseen alerts read.

#### Scenario: P30-05 Route a sign-in alert

- **WHEN** a person opens a new sign-in notification on a locked phone
- **THEN** openPass SHALL require the correct signed-in account before revealing details. Resolve the original event and reuse P29.7 for an unrecognized attempt. Returning preserves the event even after the session ends.

#### Scenario: P30-06 Reopen a current finding

- **WHEN** a security alert points at a changed or resolved incident
- **THEN** openPass SHALL open its authorized current state through the dashboard. Show a resolved or unavailable result without repeating mitigation or exposing a locked item.

#### Scenario: P30-07 Separate alert from sharing consent

- **WHEN** an invitation or expiring share is opened from Sharing notifications
- **THEN** openPass SHALL show direction and the live invitation or link status. Route to the correct decision without consuming a view, accepting membership or extending a deadline. Expired actions remain unavailable.

#### Scenario: P30-08 Report effective delivery

- **WHEN** the owner changes category or channel
- **THEN** openPass SHALL reuse Screen 34 preferences with required security delivery identified. Explain a system-level block, retain the saved choice and recheck actual permission on return.

#### Scenario: P30-09 Preview quiet delivery

- **WHEN** a quiet interval crosses midnight or the phone locks
- **THEN** openPass SHALL display local start, end, time zone and exceptions. Preview public text without credentials, codes or item names. Muting a delivery cannot defer a security deadline.

#### Scenario: P30-10 Apply read status to reviewed events

- **WHEN** the owner marks the current inbox read while another event arrives
- **THEN** openPass SHALL update only the reviewed set, keep new events unread and reconcile failed updates. Announce the remaining count without resolving incidents or clearing activity history.

#### Scenario: P30-11 Follow a stale private alert

- **WHEN** an alert refers to a session already ended elsewhere or to another signed-in account
- **THEN** openPass SHALL authenticate before disclosure, show the current result for the correct account and prevent replay of the old decision. Hide mismatched details. A denied push permission cannot suppress required security email.

#### Scenario: P30-12 Deduplicate private incident alerts

- **WHEN** the same revision arrives from another device or a held alert opens from the lock screen
- **THEN** openPass SHALL send at most one generic update per material revision and affected site, require authentication and resolve current source status before displaying actions. Keep held incidents out of actionable counts without marking them resolved.
