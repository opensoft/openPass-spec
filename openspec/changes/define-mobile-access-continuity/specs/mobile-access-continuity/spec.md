## Purpose

Define how openPass handles recovery, offline access and travel on mobile. Owners need to know which access survives a lost device, a trip or a period without connectivity.

## ADDED Requirements

### Requirement: P31 Emergency Kit

openPass SHALL keep the current kit usable until the owner confirms a replacement and the service atomically activates it. When the result is uncertain, openPass SHALL reconcile the active kit ID before identifying which copy to keep.

#### Scenario: P31-01 Prepare a private copy

- **WHEN** an owner starts setup in an open vault
- **THEN** openPass SHALL require the current passphrase or fresh local verification on a phone authorized for that vault. Offer private save and print with a kit ID and equivalent text and QR code. Cancelled proof exposes no recovery code.

#### Scenario: P31-02 Activate a replacement

- **WHEN** the owner confirms possession of the new copy within the allowed time
- **THEN** openPass SHALL activate only the confirmed kit, show its non-secret ID and retire the old kit atomically. Cancellation, lock or expiry before submission preserves prior recovery.

#### Scenario: P31-03 Resolve uncertainty

- **WHEN** the activation response is lost or the vault locks
- **THEN** openPass SHALL clear secret material, direct the owner to keep both copies private and on authorized return identify the active ID before suggesting disposal or retry.

#### Scenario: P31-04 Recover access

- **WHEN** a signed-in owner supplies the current kit and any required independent approval
- **THEN** openPass SHALL verify current vault authority, confirm the new passphrase, retire superseded access and preserve items. Invalid proof never replaces the old passphrase.

#### Scenario: P31-05 Identify the active copy

- **WHEN** an authorized owner opens Emergency Kit from Security with Personal unlocked
- **THEN** openPass SHALL show the vault and the confirmed state. An active kit shows only its non-secret kit ID. No active kit offers setup. A kit consumed by recovery offers fresh setup after unlock. An unavailable status SHALL NOT be represented as no kit.
- **AND** **Check my copy** SHALL let the owner compare the printed or saved ID visually without entering the recovery code. A matching label alone SHALL NOT authorize recovery, certify readability or expose the active secret. A missing or different ID offers help finding the current copy or replacing the kit.
- **AND** The client SHALL keep website backup codes and their counts separate from Personal recovery.

#### Scenario: P31-06 Choose authority for this vault

- **WHEN** the owner chooses a format for initial setup or replacement in open Personal
- **THEN** openPass SHALL retain the current vault passphrase route without openWallet. It SHALL offer phone proof only online to a verified account device with a current unlock permission for this specific vault.
- **AND** The phone route SHALL require fresh local fingerprint or PIN confirmation. Prior device verification, an unlocked screen or a grant for another vault alone is insufficient. Cancellation, failed proof or loss of authority SHALL expose no new code and change no existing access.

#### Scenario: P31-07 Prepare equivalent private copies

- **WHEN** the owner authorizes a new kit
- **THEN** openPass SHALL show a distinct proposed ID and a visible inactive state. The readable code and its equivalent recovery QR SHALL start concealed and be revealed and hidden together. PDF and print SHALL include the same vault, proposed ID, full code, equivalent QR and recovery steps.
- **AND** The client SHALL warn about private storage outside the vault and collecting a legible printout. A cancelled or failed output SHALL allow retry or a format change within the original deadline. Repeating output for this proposal SHALL reuse its ID and secret.
- **AND** Preview, reveal, output or returning from a system dialog alone SHALL NOT activate a kit. After activation, Save and Print SHALL only be available by preparing a new kit.

#### Scenario: P31-08 Confirm a readable copy before switching

- **WHEN** the owner has accessed a copy of the proposed kit
- **THEN** openPass SHALL require a fresh, unchecked-by-default acknowledgment that the copy is readable and accessible outside openPass and an explicit activation action. Show the proposed ID, explain when the old kit stops working and check current authority again.
- **AND** Phone activation SHALL require a second fresh platform confirmation that opens the proposed replacement permission locally. The one-use setup SHALL remain bound to the same session, registration, vault generation and permission.
- **AND** On confirmed success the service SHALL switch kits atomically, retire superseded grants and retain only a successfully tested replacement phone permission on the phone path. Passphrase, items and revisions SHALL remain unchanged. Cancellation, stale authority, replay or a rejected write SHALL NOT activate a proposal or restore permission.

#### Scenario: P31-09 Enforce the original deadlines

- **WHEN** initial phone proof arrives at or after 90 seconds from issue or setup reaches the earlier of service expiry and ten minutes from challenge issue
- **THEN** openPass SHALL count delivery and time away, recheck time on receipt, resume, prompt completion and each protected action, block late access and submission, clear the pending ID, secret and confirmation and offer fresh setup after unlock.
- **AND** A delayed display timer, second copy or unlock SHALL NOT extend the deadline. Confirmed access and saved data SHALL remain intact. A submission whose result is unknown SHALL follow P31-10.

#### Scenario: P31-10 Separate interruption from an unknown result

- **WHEN** Personal locks or the activation reply is interrupted
- **THEN** openPass SHALL conceal the code and QR, clear pending acknowledgment and require unlock. Before submission, only a still-valid setup with a copy already accessed in the same session may resume. It SHALL keep the code hidden, require renewed acknowledgment and any fresh phone proof, and allow cancellation without changing the current kit.
- **AND** After a submission with no definitive result, the client SHALL discard the pending confirmation, lock Personal, ask the owner to keep every copy and check the active ID online after authorized unlock. It SHALL NOT replay activation.
- **AND** The client SHALL support either the original ID or the proposed ID being active. Without an authoritative result it SHALL ask the owner to keep all copies, offer a status retry and avoid disposal or success advice.

#### Scenario: P31-11 Recover with the current kit

- **WHEN** a signed-in owner chooses recovery from locked Personal
- **THEN** openPass SHALL offer local scanning on explicit camera permission and masked manual entry of the equivalent text. Camera denial SHALL keep manual entry available. Both routes SHALL require the same current kit and vault authority. An ID, account sign-in or website backup code alone SHALL NOT recover the vault.
- **AND** Where policy requires independent approval, the client SHALL wait for that approval. Cancellation, denial, an invalid, stale, foreign or consumed kit or lack of authority SHALL leave the vault locked and existing access unchanged. Missing-kit help SHALL describe only available authorized alternatives.

#### Scenario: P31-12 Review and commit recovery once

- **WHEN** the owner has satisfied all recovery proofs
- **THEN** openPass SHALL request a new vault passphrase and a matching repeat, conceal both by default, flag a mismatch with text as it occurs and prevent submission while invalid. Before final confirmation it SHALL identify the vault and explain the access that will end.
- **AND** Only an authorized current-generation commit SHALL replace the passphrase and consume both representations of the same kit atomically. It SHALL preserve the original encrypted items and revisions and retire the old passphrase, Personal unlock permissions, peer sessions and offline enrollments according to policy.
- **AND** The owner SHALL be able to sign in, unlock with the new passphrase and prepare a fresh kit. The client SHALL NOT silently re-enable phone unlock or offline access.

#### Scenario: P31-13 Protect kit material and accessible feedback

- **WHEN** a recovery screen, device prompt, private copy or status changes
- **THEN** openPass SHALL keep generation and secret processing local. Outside the protected local view, only deliberate private output may include the full code and QR. The service, logs, notifications, status history and automatic announcements SHALL receive no recovery secret, passphrase or plaintext vault key.
- **AND** The client SHALL provide readable state labels, named controls, announced errors and focus return after a sheet closes. It SHALL avoid announcing every timer tick. Lock or account change SHALL clear exposed material and reject late responses outside the authorized context.

#### Scenario: P31-14 Identify the correct recovery material

- **WHEN** the owner presents a superseded kit, a backup passphrase or the second representation of a consumed kit
- **THEN** openPass SHALL reject it without changing current access, compare the non-secret confirmed identifier and offer the correct route. Retain both copies while an activation result is unknown.

### Requirement: P32 Lost device

openPass SHALL show the separate outcomes of ending sessions, removing trust and revoking vault permissions on a lost phone.

#### Scenario: P32-01 Contain the selected phone

- **WHEN** the owner reviews its last activity and confirms removal
- **THEN** openPass SHALL identify the device, end its online sessions, revoke its account trust and linked vault permissions and report each confirmed result without changing another phone.

#### Scenario: P32-02 Report partial containment

- **WHEN** a provider fails to respond or an offline copy may remain
- **THEN** openPass SHALL show pending actions and any known offline deadline on the receipt, offer targeted retry and avoid claiming a remote wipe.

#### Scenario: P32-03 Secure or return

- **WHEN** the owner checks other sessions, has no other factor or finds the lost phone
- **THEN** openPass SHALL offer sign-in hardening and the appropriate recovery route. Require fresh enrollment and separate vault approval before a found phone regains access.

#### Scenario: P32-04 Target the missing registration

- **WHEN** the owner selects a phone with a potentially ambiguous name
- **THEN** openPass SHALL identify its profile, last use, online sessions and vault grants. Require fresh owner proof for that target. A stale selection or cancellation cannot change another registration.

#### Scenario: P32-05 Separate containment results

- **WHEN** the service confirms only some removal steps
- **THEN** openPass SHALL list sessions, account trust and bound vault permissions separately. Distinguish pending, failed and confirmed results. Check an unknown result before retrying just the incomplete step, without restoring revoked access.
- **AND** The review SHALL announce confirmed and unresolved steps in accessible text without implying complete containment.

#### Scenario: P32-06 Describe residual exposure

- **WHEN** the missing phone held vault permissions or a prepared offline copy
- **THEN** openPass SHALL show affected vaults and the last known offline deadline or uncertainty. Explain that online denial cannot prove remote erasure and that previously revealed passwords may still need replacement.

#### Scenario: P32-07 Continue with independent protection

- **WHEN** the owner checks other sessions or has no remaining trusted phone
- **THEN** openPass SHALL reuse P29.1 for deliberate session review, offer sign-in hardening and route to an existing account recovery method when needed. Never depend on approval from the lost phone.

#### Scenario: P32-08 Record the latest result

- **WHEN** the owner returns to the activity receipt
- **THEN** openPass SHALL show the same targeted action, time, confirmed outcomes and outstanding work. Refresh privately without exposing keys or interpreting a missing response as completion.

#### Scenario: P32-09 Reenroll a found phone

- **WHEN** the phone is recovered after containment
- **THEN** openPass SHALL leave old credentials and permissions retired. Require authorized sign-in, qualification, a new registration and separate vault grants. Finding the phone alone cannot cancel containment.

#### Scenario: P32-10 Show a disconnected phone separately

- **WHEN** an owner removes a phone that still has a local snapshot
- **THEN** openPass SHALL report confirmed online revocation immediately and show its last known offline cutoff or Unknown. Never report local erasure without confirmation or allow a removed registration to renew the copy.

### Requirement: P33 Replacement phone

openPass SHALL separate recovery of the account and Personal from enrollment of a replacement phone.

#### Scenario: P33-01 Establish account access

- **WHEN** the only trusted phone is lost
- **THEN** openPass SHALL require a previously established identity recovery method, offer removal of the lost phone after authorization and stop with support guidance if proof is unavailable.

#### Scenario: P33-02 Restore Personal

- **WHEN** the owner has signed in on the replacement
- **THEN** openPass SHALL offer the existing passphrase or eligible Emergency Kit recovery and return to the original items after valid proof. Never create a blank replacement for a locked vault.

#### Scenario: P33-03 Register deliberately

- **WHEN** the owner chooses to trust the replacement phone
- **THEN** openPass SHALL qualify hardware, request fresh registration and separately offer per-vault permission. Show outstanding actions and preserve passphrase use if registration is skipped or fails.

#### Scenario: P33-04 Regain the original account

- **WHEN** the owner has lost the only trusted phone
- **THEN** openPass SHALL show the existing provider and eligible backup methods. Verify that the returning subject belongs to the same account. Without proof, stop at provider help without requesting the vault passphrase or kit from support.

#### Scenario: P33-05 Contain the previous phone

- **WHEN** the newly signed-in owner reviews the old registration
- **THEN** openPass SHALL offer explicit targeted containment and retain incomplete outcomes on return. Do not claim that the old phone was removed merely because the replacement signed in.

#### Scenario: P33-06 Locate the existing Personal vault

- **WHEN** the owner reaches Personal on the replacement
- **THEN** openPass SHALL reuse P02.5 for normal unlock or P31.9 for eligible kit recovery. Keep the existing vault identity and never offer an empty replacement for a locked or temporarily unavailable vault.

#### Scenario: P33-07 Check a recovered passphrase

- **WHEN** the owner completes current kit and vault proof and confirms a replacement passphrase
- **THEN** openPass SHALL confirm restoration of the original items and retirement of superseded recovery authority before success. Show the need for a replacement kit. A rejected or missing reply must be resolved before retry.

#### Scenario: P33-08 Enroll only by choice

- **WHEN** the user continues to phone setup
- **THEN** openPass SHALL reuse P02.3 and P02.4 for qualification and registration. Explain compatibility limits, allow skipping and require a separate authorized Personal permission. Failed enrollment cannot remove existing passphrase access.
- **AND** Skip and enrollment SHALL be separately named accessible actions. Cancelling setup leaves confirmed account recovery intact.

#### Scenario: P33-09 Report remaining work

- **WHEN** the owner reaches the summary
- **THEN** openPass SHALL show account access, old-device containment, vault access, kit renewal, new registration and vault permission separately. Resume unresolved work without rerunning completed recovery or granting new access.

#### Scenario: P33-10 Distinguish a lost factor from a lost kit

- **WHEN** the owner has enough helper decisions but lacks sign-in or the current recovery kit
- **THEN** openPass SHALL show the relevant provider recovery or existing authorized unlock choices without claiming a restore. Neither customer support nor an administrator may replace the missing proof.

### Requirement: P34 Offline Mode

openPass SHALL limit opt-in offline access to an eligible Personal snapshot for at most 24 hours from its last authorized refresh.

#### Scenario: P34-01 Prepare this phone

- **WHEN** an online owner explicitly enables selected Personal data
- **THEN** openPass SHALL require authorization, confirm included items and attachments and show the deadline only after encrypted storage succeeds. Shared vaults remain online and cancellation creates no enrollment.

#### Scenario: P34-02 Use the local copy

- **WHEN** the owner enters the vault passphrase during a valid offline interval
- **THEN** openPass SHALL limit access to the prepared records, mark supported edits as encrypted pending revisions and block online-only operations. Phone verification alone cannot unlock the copy.

#### Scenario: P34-03 Enforce expiration

- **WHEN** the interval nears its end or expires during sleep
- **THEN** openPass SHALL warn while eligible, lock before showing data at expiry or resume and require an online authorized refresh. Reopening the app cannot reset the deadline.

#### Scenario: P34-04 Reconnect safely

- **WHEN** connectivity returns or is interrupted during sync
- **THEN** openPass SHALL validate the original enrollment, owner and revisions before sending edits. On revocation clear visible data and deny refresh. Preserve unresolved encrypted drafts for authorized resolution without extending the lease, except when an effective travel restriction requires local removal under P34-14 and P35.

#### Scenario: P34-05 Review the phone and eligible scope

- **WHEN** the owner opens **Offline Mode** from the profile menu or returns from device settings
- **THEN** openPass SHALL distinguish the network connection, this profile’s offline enrollment, current vault lock and remaining offline access. Opening the view or verifying a phone SHALL NOT enroll it or download records.
- **AND** Only an authorized Personal vault may be prepared. Shared vaults SHALL stay online. A missing copy, prohibited enrollment and a failed lookup SHALL be distinguishable. Existing account registration or phone unlock permission alone SHALL NOT enable offline access.

#### Scenario: P34-06 Choose a private copy deliberately

- **WHEN** the signed-in owner starts or revises a selection in an authorized open Personal vault
- **THEN** openPass SHALL start a new selection empty, require at least one eligible item and identify the selected vault, phone, items, included files and time limit before approval. Attachments SHALL be opt-in per item. Removing an item SHALL remove its attachments from the proposed selection.
- **AND** The client SHALL require explicit approval and current passphrase authority before profile-specific enrollment. A cancelled, denied or incomplete preparation SHALL NOT publish a usable partial copy, a new deadline or a success message. A previous valid copy keeps its original scope and deadline unless policy withdraws access.
- **AND** The phone SHALL remain online only unless it can protect the local copy, enforce an offline passphrase and establish reliable elapsed time.

#### Scenario: P34-07 Show the last successful refresh

- **WHEN** an authorized encrypted Personal copy is committed to the selected profile
- **THEN** openPass SHALL show the confirmed count, last refresh, absolute local expiration and readable time left. Measure at most 24 hours from the last successful authorized online snapshot refresh. An earlier policy deadline SHALL take precedence.
- **AND** Changing selection alone, losing or regaining connectivity, unlocking, restarting, changing time zone, editing and syncing SHALL NOT restart the interval. A failed refresh SHALL NOT advance the deadline. Only an authorized completed refresh may start a new interval.

#### Scenario: P34-08 Unlock only the prepared records

- **WHEN** the owner opens a valid copy without a connection
- **THEN** openPass SHALL require the Personal vault passphrase, keep the copy locked on failure and never substitute phone verification or biometrics. Limit this view to explicitly prepared records and included attachments. Require deliberate actions to reveal or copy a protected field or open a private file.
- **AND** The proposed mobile view SHALL keep unselected items, shared vaults, sign-in and device management, sharing, autofill, two-factor and recovery codes and recovery settings unavailable offline. Standalone use SHALL work without openWallet. No passkey material belongs in this copy.
- **AND** Clear decrypted details, visible selections and transient editors when the owner locks the vault, leaves the app or reaches five idle minutes. Apply a shorter policy limit if required. An unexpired copy can be reopened with the passphrase. The three-minute device indicator SHALL NOT extend or replace either lock.

#### Scenario: P34-09 Save an encrypted local revision

- **WHEN** the owner confirms an edit supported by this offline copy
- **THEN** openPass SHALL store the encrypted proposed revision against its original owner, profile, item and base revision, preserve its attachment association and show **Pending** separately from confirmed online state. Unselected files SHALL NOT be dropped from the online item.
- **AND** Cancel before local save SHALL preserve the previous version. Lock, ordinary expiry, an interrupted connection or suspended authorization SHALL conceal private content and retain unresolved encrypted revisions for later authorized resolution. The explicit travel restriction in P34-14 takes precedence.

#### Scenario: P34-10 Lock on expiry or uncertain time

- **WHEN** the deadline approaches, is reached while open or asleep, or elapsed time becomes unreliable
- **THEN** openPass SHALL warn with text, remaining time, exact deadline and a reconnect action. Check validity on open, unlock, resume and before each protected action. At expiry or on a backwards clock, lock before displaying or releasing any content, dismiss protected sheets and suspend offline use.
- **AND** An encrypted pending edit SHALL NOT extend access. Require an online authority check and successful refresh before resuming expired offline use. The owner may resolve retained drafts separately online. Convey errors and important state changes accessibly without speaking each timer tick.
- **AND** Backgrounding SHALL lock the vault immediately. On return the client SHALL check elapsed time and effective restrictions before rendering protected content.

#### Scenario: P34-11 Recheck access before sending

- **WHEN** the connection returns, sign-in changes, the owner requests a refresh or synchronization begins
- **THEN** openPass SHALL check the original session, same owner and vault, profile-specific proof, current key generation and effective policy. While connected and open it SHALL also recheck authorization periodically. Reconnection alone SHALL NOT unlock, submit drafts or reset the deadline.
- **AND** On failure to reach the service, show an interrupted check, submit nothing and preserve the original time limit. If the session is rejected, the account changes or enrollment is revoked, clear visible content and suspend access. Never authorize a different account with the old proof or sign it out as a side effect.
- **AND** Require original-owner authentication and current vault authority before reviewing preserved drafts. A removed enrollment SHALL NOT renew or sync. Any authorized re-enrollment requires a new explicit choice.

#### Scenario: P34-12 Resolve conflicting revisions explicitly

- **WHEN** the authorized owner unlocks to review a pending edit online
- **THEN** openPass SHALL compare the base revision with the current online item and recheck authority and versions before committing. If unchanged, offer explicit sync. If diverged, distinguish the phone and online versions, keep both recoverable and offer a separate copy, a reviewed new revision against current state or deferral.
- **AND** No stale overwrite or silent choice is allowed. Commit the item and corresponding attachment together where applicable. A separate copy SHALL preserve the original and carry its own protected attachment where applicable. Cancellation or another intervening edit SHALL preserve unresolved work.

#### Scenario: P34-13 Reconcile a lost sync reply

- **WHEN** a connection fails after submission and before confirmation
- **THEN** openPass SHALL show an unknown result, preserve encrypted work and prevent blind resubmission. Recheck the original operation under current owner and profile authority before retrying, including the corresponding attachment where applicable.
- **AND** A confirmed operation SHALL clear the matching pending entry once. A confirmed non-commit SHALL require new authorization and revision checks before retry. Unknown or unrelated results SHALL NOT create duplicate versions, clear drafts or advance offline expiration.

#### Scenario: P34-14 Distinguish removal from travel cleanup

- **WHEN** the owner disables access, a profile is removed remotely or an effective travel restriction excludes Personal
- **THEN** openPass SHALL identify the phone and Personal copy before ordinary removal, require explicit confirmation and first resolve pending edits. Retire the matching enrollment and local copy without changing the online vault or other devices. Only show success after confirmation.
- **AND** Remote removal SHALL deny future renewal and sync on the removed proof. Explain that a disconnected copy may remain usable until it learns of removal or expires. When the phone learns of removal, lock the vault, clear visible details and retain unresolved encrypted edits under the account policy.
- **AND** Before activating travel restrictions, warn that excluded copies and pending local drafts will be removed. When the phone receives the restriction, follow P35 and remove the excluded local copies and drafts. Lifting the restriction SHALL NOT restore an offline enrollment automatically.

#### Scenario: P34-15 Resume with unreliable time

- **WHEN** a prepared phone sleeps through its deadline, restarts without reliable elapsed time or rolls its clock back
- **THEN** openPass SHALL lock before showing rows, search, previews or fill suggestions. Preserve only permitted encrypted pending work and require a confirmed online refresh. An independently verified phone cannot override expiry.

### Requirement: P35 Travel Mode

openPass SHALL limit access on the traveling phone to currently authorized vaults the owner marks safe for travel. It SHALL preserve the encrypted online vaults and honor applicable managed restrictions.

#### Scenario: P35-01 Plan the trip

- **WHEN** an authorized owner marks safe vaults and requests activation
- **THEN** openPass SHALL review included and hidden vaults and affected copies, confirm the restriction and local cleanup before reporting readiness. Show incomplete cleanup or failed activation explicitly.

#### Scenario: P35-02 Use travel access

- **WHEN** the phone observes the trip restriction
- **THEN** openPass SHALL lock and remove excluded local copies and suppress their search results, quick actions, fill and offline access. Only currently authorized travel-safe vaults remain eligible.

#### Scenario: P35-03 End the trip

- **WHEN** the owner tries to end Travel Mode
- **THEN** openPass SHALL require online verification, fetch current permissions and restore only eligible vault entries in a locked state. Stay restricted offline or when confirmation fails.

#### Scenario: P35-04 Choose travel-safe vaults on this phone

- **WHEN** the signed-in owner opens Travel Mode from the account menu
- **THEN** openPass SHALL identify the phone, show current trip status and list only vaults the owner may currently see. Distinguish safe selections, exclusions, shared online-only access, prepared Personal data and organization restrictions with text and named controls.
- **AND** The owner SHALL be able to mark eligible vaults individually, review the count and leave all unchecked. A first trip starts with no implicit approval. Toggling or leaving the selection SHALL NOT activate a trip, remove data, grant membership, unlock a vault or enable offline access.

#### Scenario: P35-05 Respect managed restrictions

- **WHEN** a vault has a managed restriction or the owner lacks permission for a requested operation
- **THEN** openPass SHALL keep the restriction effective regardless of selection, explain the managed rule without exposing protected data and prevent an override. A safe selection only narrows existing rights. Account, tenant, membership and vault policy still apply.
- **AND** A voluntary trip on one phone SHALL NOT change other devices, another member’s rights or encrypted online records. Show this route only when that scope can be enforced. Never present an account-wide policy as a phone-only action.

#### Scenario: P35-06 Review the exact effects before activation

- **WHEN** the owner taps **Review trip** or returns after changing the selection
- **THEN** openPass SHALL separate vaults that remain eligible from those removed on this phone. Identify the affected copy, its included files, known pending work and the applicable offline deadline for a retained copy. Explain the need to get online and sign in again to end the trip, including when zero vaults will remain.
- **AND** The review SHALL explain the limits of removal, including files previously exported outside openPass. Require explicit confirmation for this phone and selection. Back, cancellation or dismissal before submission SHALL leave the confirmed policy, copies and access unchanged.

#### Scenario: P35-07 Protect pending work before a voluntary trip

- **WHEN** the selected exclusions would remove a known unsynced revision
- **THEN** openPass SHALL warn about losing the edit and pause voluntary activation. Let the owner keep that vault if eligible or resolve the revision through P34. Recheck access, enrollment, pending state and the reviewed selection after returning. An interrupted sync or an open review alone SHALL NOT count as resolution.
- **AND** A newly discovered pending edit before submission SHALL invalidate the earlier review. An already effective restriction, including a mandatory policy, SHALL take precedence and clear matching local data and drafts under P34-14. Ordinary offline expiry alone SHALL NOT trigger this removal.

#### Scenario: P35-08 Confirm activation and local cleanup separately

- **WHEN** the owner confirms the trip while online
- **THEN** openPass SHALL recheck the signed-in owner, phone, current vault permissions, policy version and reviewed effects. Reject stale consent and require another review when conditions change. Never report success for a rejected request.
- **AND** Lock the vaults and suspend disclosure during the transition. On effective restriction deny excluded data, keys and recovery routes, retire matching offline access and remove excluded local material including decrypted views, encrypted snapshots, cached attachments, indexes and pending drafts. Preserve authorized online records.
- **AND** Show **Ready to travel** only after confirming both the effective policy and required cleanup on this phone. If cleanup fails, keep protected views locked, explain what is unfinished and offer targeted retry without resubmitting the activation.

#### Scenario: P35-09 Reconcile an interrupted trip change

- **WHEN** an activation or return reply is lost, a result is indeterminate or the app restarts mid-change
- **THEN** openPass SHALL retain the unresolved status, suppress protected views and check the original decision online under the same owner and phone before any retry. Reject stale replies for a different request, session or policy. An acknowledgement of activation SHALL keep restrictions effective even if a later status check fails.
- **AND** After confirmed activation finish any outstanding cleanup. After confirmed return check current permissions before repopulating the locked list. A confirmed non-commit SHALL return to the last confirmed policy and require a fresh decision. An unknown result SHALL NOT display readiness, restore data or trigger a blind repeat.

#### Scenario: P35-10 Limit every route during travel

- **WHEN** the owner opens My vaults, signs back in, follows a deep link or uses another vault entry point during a trip
- **THEN** openPass SHALL enforce the current travel restriction before fetching or displaying vault contents. Limit discovery and operations to the intersection of selected, currently authorized and policy-eligible vaults. Suppress excluded names, totals, recents, favorites, search results, previews, suggestions, Autofill, quick actions and cached content. Clear protected views immediately on observed loss of authority.
- **AND** Keep eligible vaults locked until their usual unlock succeeds. With no eligible vaults, keep a clear empty state, Travel Mode settings and sign-out accessible. Neither sign-out, restart, phone verification nor unlocking a different vault SHALL lift the restriction.

#### Scenario: P35-11 Keep offline limits independent

- **WHEN** the owner loses connectivity while traveling with a selected vault
- **THEN** openPass SHALL require a previously prepared, still-valid Personal copy and the vault passphrase under P34. Retain only eligible prepared records. Preserve the original expiry, five-minute idle limit and any earlier policy limit. Keep shared vaults online only.
- **AND** An expired copy SHALL lock even during a trip. A trip change SHALL NOT create or extend an offline window. Reconnection alone SHALL NOT end the trip, unlock a vault or send an edit. A disconnected device can apply a new restriction only once it learns of it.

#### Scenario: P35-12 End a trip with fresh online authority

- **WHEN** the owner chooses **End Travel Mode**
- **THEN** openPass SHALL offer to keep traveling or freshly authenticate online as the original account. Keep restrictions in place through the identity and current access checks. Offline, cancelled, rejected or different-account attempts SHALL NOT expose hidden vaults or change authority. A retry after reconnect SHALL require a new explicit action.
- **AND** The verified-device shield, local biometric success, an existing session or a change of time or location alone SHALL NOT end Travel Mode. Account sign-in SHALL NOT unlock a vault.

#### Scenario: P35-13 Restore only currently eligible entries

- **WHEN** the service confirms the end of the personal trip and current access is available
- **THEN** openPass SHALL repopulate My vaults from current permissions, including active managed restrictions, with all eligible vaults locked. Revoke stale local references. For changed access give a reason and next step without disclosing removed names or item data. A prior travel selection SHALL NOT restore membership, device permission or other revoked rights.
- **AND** Keep removed offline copies and drafts absent. A new copy requires explicit P34 setup. A still-eligible retained copy keeps its original deadline. Preserve online revisions and keep passkey custody in openWallet. Standalone travel settings SHALL work without linking openWallet.

#### Scenario: P35-14 Communicate travel status privately

- **WHEN** the owner uses selection controls, an interruption message, the return screen or the completion receipt
- **THEN** openPass SHALL communicate selection, managed status, blocked cleanup, readiness and changed access with visible text and accessible names independent of color. Announce important changes, keep controls reachable at narrow widths and with larger text and restore focus after a sheet closes.
- **AND** Notifications, activity records and trip receipts SHALL avoid item contents, credentials and excluded vault names. A phone-specific result SHALL NOT claim deletion on disconnected devices or removal of copies saved outside openPass.

#### Scenario: P35-15 Receive a travel exclusion on reconnect

- **WHEN** a reconnecting phone has unsent edits to a copy now excluded by travel policy
- **THEN** openPass SHALL block sync and disclosure before resolving changes. Remove excluded material and queued drafts under the effective restriction and report cleanup separately. Ending the trip requires a new online check and fresh offline enrollment.
