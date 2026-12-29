## Purpose

Define how openPass handles items and autofill on mobile. Opening a saved item, using it on a site and saving an edit have different disclosure risks. Keep each action tied to the selected vault, item revision and destination.

## ADDED Requirements

### Requirement: P04 Saved login

openPass SHALL open a selected login in **Full details** with the password hidden. Reveal, copy and edit SHALL be separate actions, each subject to current field permissions and the selected item's identity, vault and revision. A standalone owner SHALL be able to use them without openWallet.

#### Scenario: P04-01 Read a login

- **WHEN** an authorized owner opens a login from Quick access, a list, a search result or the quick sheet
- **THEN** openPass SHALL show the source vault, login title, collection where present, username, a fixed-length password mask, website and permitted notes. Item history and favorite state SHALL address that same record.
- **AND** Back SHALL restore the authorized source and its filters. Opening a row menu, changing favorite status or opening history SHALL NOT reveal or copy a password. No website SHALL receive a credential from this view.

#### Scenario: P04-02 Reveal or copy privately

- **WHEN** the owner requests Reveal or Copy password for the displayed login
- **THEN** openPass SHALL recheck authorization and the current record before performing only the requested action. Copy SHALL work directly from the masked state without first displaying the value.
- **AND** a successful copy SHALL remask a revealed password and confirm the field without echoing its value. Copy username SHALL copy only the username. A refused operation SHALL keep the password hidden and never claim success.

#### Scenario: P04-03 Edit the saved version

- **WHEN** an authorized owner selects Edit and changes the username, password, website or notes
- **THEN** openPass SHALL open a private draft tied to the original revision, start with a masked password and explain that saving changes only the vault. Save SHALL remain unavailable for an unchanged or invalid draft.
- **AND** an explicit Save SHALL commit at most one new revision to the selected login. After confirmation the client SHALL return to masked details, acknowledge the update and expose the confirmed revision in history. Saving SHALL NOT submit a form or change the website account.

#### Scenario: P04-04 Limit a reveal

- **WHEN** an authorized user chooses Reveal in details or the eye in Edit
- **THEN** the client SHALL show only the requested password, offer Hide and display the remaining time for at most 20 seconds, subject to a shorter policy limit. Hide, timeout, navigation, an intervening sheet or moving to the background SHALL remask it immediately.
- **AND** returning to the screen SHALL require another explicit reveal. A device verification refresh or copy action SHALL NOT prolong visibility.

#### Scenario: P04-05 Respect clipboard ownership

- **WHEN** the platform accepts a copy and supports conditional clipboard clearing
- **THEN** openPass SHALL show the remaining interval, proposed as 30 seconds or a shorter configured limit. On expiry or lock it SHALL clear only the still-owned, unchanged copy. A later copy, including one from another app, SHALL survive an earlier timer.
- **AND** where safe clearing is unavailable the client SHALL omit the countdown and disclose the limitation before copying, or block copy when policy requires clearing. A failed copy SHALL leave earlier clipboard contents untouched.

#### Scenario: P04-06 Generate into the draft

- **WHEN** the owner enters a replacement or chooses Generate password in Edit
- **THEN** the client SHALL keep the replacement in the draft and mask a generated value until explicitly revealed. It SHALL mark the generated value unsaved and offer Undo to restore the entry that preceded generation without changing the other edits.
- **AND** generating, inspecting or undoing a candidate SHALL NOT copy it, change the saved item or contact the website. Saving a replacement SHALL require a separate decision.

#### Scenario: P04-07 Discard or keep editing

- **WHEN** the owner taps Cancel or uses Back in Edit
- **THEN** an unchanged editor SHALL return directly to masked details. A changed editor SHALL hide the password and offer Keep editing or Discard changes. Dismissing the decision SHALL keep the draft masked.
- **AND** discarding SHALL erase the draft and generated candidates without writing a revision or changing any unrelated item.

#### Scenario: P04-08 Handle concurrent or uncertain saves

- **WHEN** another device has updated the selected revision or the save response is lost
- **THEN** openPass SHALL prevent a stale overwrite. On conflict it SHALL distinguish the newer saved version from the draft without exposing passwords and offer to keep editing or discard the draft and reload. Any later write requires review against the current revision.
- **AND** after an uncertain response it SHALL reconcile the original operation before retry, avoid duplicate history entries and withhold success until confirmed. A response for a different account, vault or item SHALL NOT update this view.

#### Scenario: P04-09 Lose authorization

- **WHEN** permissions narrow, the vault locks, the session ends or access to the login is withdrawn
- **THEN** openPass SHALL remove disallowed actions, reject pending unauthorized operations and clear any protected view or draft that is no longer authorized. A read-only login SHALL omit Edit. An inaccessible item SHALL leave no protected metadata on screen.
- **AND** phone verification SHALL NOT substitute for vault authorization. Lock SHALL take precedence over an unsaved-changes prompt. Reopening a saved login after unlock SHALL read the last confirmed version with the password hidden.

#### Scenario: P04-10 Use accessible controls

- **WHEN** the owner navigates the detail or edit screen with large text, a screen reader or the software keyboard
- **THEN** openPass SHALL label each field action separately, distinguish Reveal from Hide, keep the focused field and Save reachable and return focus after closing a sheet.
- **AND** the client SHALL announce changes in visibility, copy result and save status without reading a secret or every timer tick. Logs, analytics, notifications, persisted navigation and preview images SHALL contain no real credentials.

### Requirement: P05 New login and generator

openPass SHALL let an authorized owner create a standalone login in a selected, unlocked vault with a manually entered or generated password. The same generator SHALL serve the Screen 11 editor. A candidate, an unsaved draft and a confirmed item SHALL have distinct states. Passkey custody remains in openWallet.

#### Scenario: P05-01 Generate to fit a site

- **WHEN** the owner chooses Generate password in a new or edited login
- **THEN** openPass SHALL open a sheet over the originating draft with Random, Passphrase and PIN choices. Changing type or settings SHALL update only the sample and keep unrelated form fields intact.
- **AND** the sheet SHALL display the active constraints, explain impossible combinations and prevent applying an invalid candidate. Only the explicit Use action for the selected type SHALL insert the current value into the password field.

#### Scenario: P05-02 Save one login

- **WHEN** the owner reviews a valid draft and taps Save
- **THEN** openPass SHALL recheck the original vault, write permission, selected collection and duplicate status. A successful submission SHALL create exactly one initial revision in that vault with the confirmed fields, favorite choice and collection.
- **AND** the client SHALL open the new record in masked Full details, confirm its destination and make it available from Personal. Retrying the same operation SHALL NOT add a second login. Saving SHALL NOT create or update an account on the website.

#### Scenario: P05-03 Leave without a write

- **WHEN** the owner dismisses the generator with Close, Back or a tap outside the sheet
- **THEN** the client SHALL drop the unused candidate, restore the original masked field and return focus to the invoking control. Discarding the sheet SHALL NOT discard the login draft.
- **AND** leaving an unchanged new login SHALL return to the source. With unsaved changes, the owner SHALL be offered Keep editing and Discard login. Discard SHALL clear the draft, candidate and undo value without adding an item or changing any existing favorite.

#### Scenario: P05-04 Review a new draft

- **WHEN** the owner selects Login from Add to Personal on Screen 10
- **THEN** the client SHALL name Personal as the destination and show an editable login name, website, username or email, a masked password, optional favorite, collection and notes. The owner SHALL be able to choose no collection and finish without using a generator or linking a wallet.
- **AND** Save SHALL be disabled until the required name, supported website, account label and password are valid. Validation SHALL identify the affected field without changing the password. Example values in review images SHALL NOT populate a real new login.

#### Scenario: P05-05 Choose random characters

- **WHEN** the owner first opens Random with no prior choices
- **THEN** openPass SHALL start at 20 characters, with a range of 8–64 and uppercase, lowercase, numbers and symbols enabled. Avoid look-alikes SHALL initially omit 0, O, 1, I and lowercase l.
- **AND** generated values SHALL meet the selected length, include every enabled class and exclude disabled classes and excluded characters. Attempting to disable the last class SHALL keep it selected and explain why. A stricter applicable policy SHALL take precedence.

#### Scenario: P05-06 Configure a passphrase

- **WHEN** the owner chooses Passphrase
- **THEN** the client SHALL offer 3–8 words, initially four, with a choice of hyphen, period, underscore, space or slash between words. The default proposal uses a hyphen, capitalizes each word and adds two digits to the last word.
- **AND** the two switches SHALL work independently. The selected separator and case SHALL survive insertion and saving exactly, including spaces. Random character filters SHALL NOT affect this mode.

#### Scenario: P05-07 Configure a numeric PIN

- **WHEN** the owner selects PIN for a site that requires a numeric credential
- **THEN** the sheet SHALL explain when to use a PIN and offer 4–12 digits, initially six, subject to applicable restrictions. It SHALL preserve leading zeros through generation, insertion, saving and later use.
- **AND** the choice SHALL affect only this login. It SHALL NOT change the device PIN, sign-in method or vault passphrase.

#### Scenario: P05-08 Inspect and apply a candidate

- **WHEN** the owner regenerates, reveals, copies or uses a candidate
- **THEN** Regenerate SHALL produce a fresh candidate under the same options without changing the draft. Hide SHALL mask it immediately. A visible preview SHALL end within the Screen 11 reveal interval. A hidden preview SHALL stay hidden on regeneration unless explicitly revealed.
- **AND** Copy SHALL follow the same clipboard rules as a saved password and SHALL NOT apply or save a candidate. Use password, Use passphrase or Use PIN SHALL close the sheet, insert the chosen value masked and mark it Generated and Unsaved.
- **AND** Undo SHALL restore the entry from before generation, including an empty entry, and preserve other edits. Manual password editing SHALL end that undo action. Further generation SHALL NOT create item history before Save.

#### Scenario: P05-09 Review a possible duplicate

- **WHEN** the destination already contains an accessible login matching the website and username
- **THEN** openPass SHALL suspend creation and identify the potential match without exposing a password. Keep editing SHALL preserve the new draft. Discard draft and view existing SHALL open the selected saved item masked after a fresh access check.
- **AND** neither choice SHALL overwrite the original or create another record. A matching title alone SHALL NOT establish a duplicate. An inaccessible record SHALL NOT be disclosed through this review.

#### Scenario: P05-10 Protect unfinished work

- **WHEN** the app locks, the account or destination changes, write authority is lost or a save response is interrupted
- **THEN** access loss SHALL take precedence over the draft and generator. The client SHALL clear private inputs, undo state and pending candidate views, reject late responses for an obsolete context and never switch the write to a different vault.
- **AND** for an uncertain save, openPass SHALL check the original operation before retrying or reporting success. It SHALL preserve confirmed items on lock and keep candidates and drafts out of logs, analytics, notifications and persisted navigation. Only non-secret generator preferences may be remembered.

#### Scenario: P05-11 Operate the generator accessibly

- **WHEN** the owner uses large text, the keyboard, a screen reader or a narrow phone
- **THEN** each mode and switch SHALL have a name and selected state. Length and word count SHALL have a labeled value and step controls alongside the slider. The editor SHALL keep the focused field and Save reachable above the keyboard.
- **AND** changes, warnings and the unsaved state SHALL be understandable without color. The client SHALL announce a new candidate without reading its value automatically or speaking each timer tick. Focus SHALL stay within the open sheet and return to the editor on exit.

### Requirement: P06 Login autofill

openPass SHALL bind each mobile fill, save or update to the authorized vault, chosen login or new account, approved website or Android app and current request. A completed fill SHALL grant no permission to sign in or write to the vault. Standalone password use SHALL remain available without a wallet. Passkey custody SHALL remain in openWallet.

#### Scenario: P06-01 Choose a matching login

- **WHEN** an eligible website or Android application requests fill
- **THEN** openPass SHALL identify the origin or verified app, show matching account labels and fill just the chosen login into the unchanged form without submitting it.
- **AND** only active, authorized matches from the indicated unlocked vault SHALL appear. Each row SHALL distinguish title and username. Even a single match SHALL require an explicit choice. A favorite or recent login SHALL NOT be chosen automatically.

#### Scenario: P06-02 Confirm once

- **WHEN** a new login or changed password is detected in an authorized capture request
- **THEN** openPass SHALL show Save login for a new record or Update password with the matched account and destination. One explicit confirmation SHALL write once. An ambiguous match SHALL require selection first.
- **AND** opening a review, choosing a target, returning from confirmation, tapping Not now or dismissing the sheet SHALL NOT create or modify a record. An unchanged credential or an unchanged fill by openPass SHALL NOT prompt for a write.

#### Scenario: P06-03 Invalidate the request

- **WHEN** the form, origin, package binding, account, permission, revision or lock state changes before confirmation, or the request expires
- **THEN** openPass SHALL discard the pending values, explain how to restart on the current page or app when safe, and prevent both fill and save. A dismissed, late or repeated confirmation SHALL produce no write or fill.
- **AND** locking SHALL hide all account rows and pending details. After unlocking, the owner SHALL make a fresh selection or start a new capture. Returning to the same address or unlocking SHALL NOT restore consent.

#### Scenario: P06-04 Verify the website

- **WHEN** a supported mobile browser presents a password form
- **THEN** openPass SHALL use the browser-provided exact approved HTTPS origin including its effective port and an unambiguous top-level sign-in form. It SHALL show the destination before selection and make the full origin available before consent.
- **AND** a lookalike host, unapproved port or origin, embedded frame or unsupported form SHALL receive no suggestions, fill or capture. Page text and icons SHALL NOT establish a match. Save prompts SHALL require permission for that origin.

#### Scenario: P06-05 Verify the Android app

- **WHEN** Android presents a native login request
- **THEN** openPass SHALL verify the package and current signing identity against an approved binding, display the app and make the package available for inspection. A website association alone SHALL NOT authorize an application.
- **AND** an unknown package, replaced signer or ambiguous form SHALL block both fill and capture before disclosing matches. An imported transfer SHALL still require its current authorization, expiry check, transfer passphrase and one-time system handoff. It SHALL NOT confer a vault write permission.

#### Scenario: P06-06 Confirm the chosen account

- **WHEN** the owner selects an eligible login from the vault
- **THEN** openPass SHALL show the account and destination and require a fresh confirmation for this fill. It SHALL offer fingerprint confirmation only when allowed for the current device and vault, and an independent passphrase path where permitted. A prior phone verification or unlocked vault alone SHALL NOT approve filling.
- **AND** canceling or failing the prompt SHALL release nothing and leave existing fields unchanged. A still-valid request SHALL allow another choice. A successful confirmation SHALL apply once to the exact record, revision, form and destination the owner reviewed.

#### Scenario: P06-07 Return to the requesting form

- **WHEN** the owner completes confirmation and the original request is still valid
- **THEN** openPass SHALL recheck the destination, active record, permissions and target fields immediately before release. It SHALL fill only the requested compatible username and password fields. If a password is already present or a username conflicts with the chosen login, openPass SHALL stop and preserve the existing entries.
- **AND** the user SHALL remain in control of Sign in. No clipboard transfer, automatic submission, automatic save, one-time code, passkey or unrelated field SHALL be part of this fill.

#### Scenario: P06-08 Handle no matches

- **WHEN** no eligible saved record matches a verified destination, or the owner chooses Use another login
- **THEN** openPass SHALL allow the owner to return to manual sign-in without revealing unrelated logins or widening the approved scope. A verified destination with no matches SHALL be distinguishable from an unverified one.
- **AND** a subsequent manual entry SHALL require its own valid capture request and explicit write approval. An unverified destination SHALL offer no override to expose a saved login.

#### Scenario: P06-09 Save a new login

- **WHEN** the owner confirms Save login for a new account after reviewing the exact destination, account, masked password and writable vault
- **THEN** openPass SHALL recheck the capture, vault permission and absence of a conflicting record, create one initial revision and acknowledge the save only after it is confirmed.
- **AND** if another device created a matching record during review, openPass SHALL stop and require a new review. It SHALL NOT create a duplicate, silently update the existing record or turn a save confirmation into an update.

#### Scenario: P06-10 Update a password

- **WHEN** the owner confirms Update password for a matched account with a changed password
- **THEN** openPass SHALL verify the account, destination, vault, write permission and selected active revision again, update only that record’s password and advance its revision once under the existing history policy. All other item data and logins SHALL remain unchanged.
- **AND** a newer revision, account mismatch or unavailable target SHALL stop the write and require review. Updating the vault SHALL NOT change the remote password or resubmit the sign-in.

#### Scenario: P06-11 Disambiguate and reconcile writes

- **WHEN** two eligible records match the same submitted account and destination
- **THEN** openPass SHALL show distinguishing non-secret details and withhold Update password until the owner picks one record. The review SHALL allow changing that selection before confirmation. Selecting a row SHALL NOT itself save anything.
- **AND** if the result of a submitted write is uncertain, openPass SHALL show that it is unresolved, check the original outcome before retry and prevent duplicate revisions. It SHALL NOT report success from submission alone.

#### Scenario: P06-12 Preserve privacy and accessibility

- **WHEN** the owner navigates the chooser, confirmation, save or update with touch, keyboard or assistive technology
- **THEN** openPass SHALL expose accessible names for destination, account, actions and verification alternatives, keep controls usable with enlarged text, announce non-secret results and restore focus to the invoking control when it remains available.
- **AND** passwords SHALL remain masked in the sheets and absent from accessible labels, announcements, history summaries, notifications, analytics and receipts. Cancellation, refusal, unresolved writes and success SHALL be distinguishable without relying on color.

### Requirement: P07 Secure notes

openPass SHALL let an authorized owner create, read and revise a secure note in an unlocked vault, keep private values separate from ordinary note text and control disclosure of each field and attachment independently. The flow SHALL work without linking openWallet.

#### Scenario: P07-01 Create and read a note

- **WHEN** the owner chooses Secure note from the Personal add menu or Add note from a saved note
- **THEN** openPass SHALL open a blank draft in the named vault. Save SHALL require a title plus note text, at least one nonempty protected field or an eligible attachment.
- **AND** one confirmed save SHALL return to the same item with its line breaks, visibility choice, masked private values and attachment together. The owner SHALL be able to reopen it from Notes or Quick access.

#### Scenario: P07-02 Revise a note

- **WHEN** the owner chooses Edit on a saved note
- **THEN** openPass SHALL preserve its identity, unchanged fields and file, keep private values concealed and stage edits against the selected revision. Only a confirmed Save SHALL create one new version with all reviewed changes.
- **AND** Cancel or Back on a changed draft SHALL offer Keep editing or Discard changes. Discard SHALL leave the prior text, fields, visibility and attachment intact.

#### Scenario: P07-03 Interrupt a file change

- **WHEN** a file fails validation, verification or transfer, or the vault locks during selection, editing or preview
- **THEN** openPass SHALL prevent partial publication. While authorized it SHALL identify the unsaved file and let the owner retry, remove or replace it without losing other draft changes.
- **AND** on lock it SHALL close previews, clear pending selections and sensitive drafts, discard late picker results and withhold any success message until a save is confirmed.

#### Scenario: P07-04 Protect a selection or add a field

- **WHEN** the owner selects text in the editor and chooses Protect selection or chooses Add protected text directly
- **THEN** openPass SHALL request a visible label and a masked private value. Use protected text SHALL move only the selected range out of the ordinary body or add a separate field, with no duplicate of the moved range left in the body. Cancelling the sheet SHALL preserve the original text.
- **AND** unsupported selections SHALL remain unchanged with an explanation. Editing a private value SHALL start masked. Removing a field SHALL require confirmation and take effect only with the note save.

#### Scenario: P07-05 Hide the note on open

- **WHEN** the owner creates a note or changes Hide note text on open
- **THEN** openPass SHALL default this switch on for a new note, explain that the title, field labels and filename remain visible in authorized details and apply the choice after Save. An existing hidden body SHALL require an explicit reveal or edit action to display it.
- **AND** disabling the switch SHALL affect only the body. Protected values SHALL always open masked. The visibility preference SHALL NOT alter encryption or grant access.

#### Scenario: P07-06 Reveal one value

- **WHEN** an authorized owner reveals a hidden body or protected field
- **THEN** openPass SHALL remask any prior reveal, display only the requested value with Hide and a countdown and remask within 20 seconds or sooner if required by policy.
- **AND** Hide, copying, opening a sheet or file, leaving the note, backgrounding, locking or losing access SHALL end the reveal immediately without a write. Revealing a value SHALL NOT copy it.

#### Scenario: P07-07 Copy only the requested text

- **WHEN** the owner chooses Copy text, Copy selection or a protected field’s copy control
- **THEN** openPass SHALL check current access and copy only the note body, the selected range within that body or that single protected value, respectively. A stale or out-of-bounds selection SHALL fail without falling back to copying the whole note. Copying SHALL NOT require revealing the source.
- **AND** the body action SHALL exclude the title, protected fields and files. The client SHALL follow P04-05 for clipboard ownership and clearing, preserve later clipboard contents and report a failed or blocked copy without echoing the value or claiming success.

#### Scenario: P07-08 Attach or replace a file

- **WHEN** the owner chooses Attach file, Replace or Remove in an editable note
- **THEN** openPass SHALL show the supported count and size before selection, validate the file and available encrypted storage and stage only an explicitly chosen eligible file. For the current standalone profile the limit SHALL be one file per revision and at most 1 MiB per file.
- **AND** the owner SHALL see the pending change, be able to undo it and review the current and next attachment before committing a removal or replacement. Earlier versions SHALL retain their files under the vault retention policy. Removing a file from the draft SHALL NOT delete the source file.

#### Scenario: P07-09 Preview and export separately

- **WHEN** the owner taps an attachment
- **THEN** openPass SHALL check the selected vault, note, file and revision and verify integrity before showing a supported private preview. Unverified content SHALL remain closed. An unsupported preview SHALL NOT open an external app automatically.
- **AND** saving an eligible copy outside openPass SHALL require a separate explicit confirmation explaining that the copy can remain available after lock. Back or Cancel SHALL create no external copy.

#### Scenario: P07-10 Resolve a conflicting or uncertain save

- **WHEN** another device has saved a newer version or the client loses the response to a submission
- **THEN** openPass SHALL block overwriting the newer note, keep the authorized draft separate and offer review of the latest version. An uncertain save SHALL be reconciled against the original operation before retrying or reporting success.
- **AND** duplicate taps SHALL NOT create extra versions or files. A late response SHALL NOT reopen a note under a different account or vault.

#### Scenario: P07-11 Respect access and disclosure boundaries

- **WHEN** the owner opens a summary, has view-only access or loses permission
- **THEN** openPass SHALL keep note bodies, private values, field labels and filenames out of list and search previews, protect values and sensitive metadata under the vault encryption rules and omit them from logs, notifications and receipts.
- **AND** view-only access SHALL offer no write action. Revocation or account changes SHALL close protected views, invalidate pending operations and clear plaintext drafts and previews.

#### Scenario: P07-12 Use the note with assistive technology

- **WHEN** the owner uses a screen reader, keyboard, larger text or a narrow display
- **THEN** openPass SHALL distinguish each reveal, copy and edit control by its field, expose switch state and attachment changes without color alone and announce results without reading hidden values or timer ticks.
- **AND** focus SHALL return to the invoking control after a sheet closes or to its logical replacement. Save, validation errors and the focused field SHALL remain reachable with the keyboard open.

### Requirement: P08 Payment cards

openPass SHALL let an authorized owner add, inspect and edit a payment card in an unlocked vault, link its billing address and use individual fields without starting a payment or granting checkout consent. The flow SHALL work without linking openWallet.

#### Scenario: P08-01 Save a card

- **WHEN** an owner chooses Payment card from the Personal add menu or Add card from another card
- **THEN** openPass SHALL show a new draft with the destination vault, card name, name on card, card number, expiration month and year, optional billing address and only permitted optional fields. It SHALL NOT populate the draft from the previously viewed card.
- **AND** one explicit Save of a valid draft SHALL create one item in that vault and return to its masked details after confirmation. Back SHALL lead to Personal, where the item is available under Cards.

#### Scenario: P08-02 Reveal copy and edit

- **WHEN** the owner opens an existing card from Quick access or Cards
- **THEN** openPass SHALL show the selected vault, card name, available brand, last four digits, name on card, expiration and billing selection. It SHALL mask the remaining digits and authorize Reveal, Copy and Edit separately. The initial profile SHALL withhold even a previously saved security code and its field controls.
- **AND** the list, search results and favorite shortcuts SHALL omit the full number, security code and billing street address.

#### Scenario: P08-03 Reject unsafe storage

- **WHEN** policy prohibits retaining a security code or another optional field, including after the editor opens
- **THEN** openPass SHALL identify the restriction, remove the disallowed input and its reveal and copy actions, clear any prohibited draft value and exclude it from the write. No prohibited field SHALL be moved to notes or another field.
- **AND** a policy change SHALL NOT silently overwrite the saved card. Loss of access SHALL stop the write and clear the protected draft.

#### Scenario: P08-04 Validate and check for duplicates

- **WHEN** required values are missing, the number or security code has an unsupported format, the month or year is invalid, or the number matches another accessible card in this vault
- **THEN** openPass SHALL identify the invalid field with a readable correction or present the possible duplicate by name and last four digits. Neither case SHALL create or replace a card.
- **AND** the owner SHALL be able to keep editing or explicitly discard the draft and open the existing match. The same last four digits alone SHALL NOT establish a duplicate.

#### Scenario: P08-05 Choose a billing address

- **WHEN** the owner opens Billing address in the editor
- **THEN** openPass SHALL list accessible addresses in the selected vault with labels, distinguishable address details, the current selection, No billing address and Add address for this card.
- **AND** selecting, changing or unlinking an address SHALL affect only this draft until Save. Closing the picker without choosing SHALL preserve the earlier selection. No action here SHALL edit a linked address, change another card or reassign physical or shipping roles.

#### Scenario: P08-06 Keep a private billing address

- **WHEN** the owner chooses Add address for this card
- **THEN** openPass SHALL collect a label, street and unit, city, region, postal code and country with validation appropriate to the country. Use address SHALL stage the address for this card only. Cancel or discard SHALL leave no orphan record.
- **AND** reopening the saved card SHALL display its own address. If a linked address becomes inaccessible, the client SHALL hide its old details, block copying and offer reselection or explicit removal without guessing a substitute.

#### Scenario: P08-07 Reveal one field temporarily

- **WHEN** an authorized owner reveals the card number or a permitted saved security code in details or in the editor
- **THEN** openPass SHALL first remask any other protected field, show Hide and the time remaining and remask within 20 seconds or sooner if policy requires. Hide, a covering sheet, navigation, backgrounding or lock SHALL end the reveal immediately.
- **AND** revealing or hiding a value SHALL NOT copy it, change a revision or extend the vault session beyond normal activity rules.

#### Scenario: P08-08 Copy one field while masked

- **WHEN** the owner requests a copy of the card number, name on card, expiration, permitted code or linked or private billing address
- **THEN** openPass SHALL recheck access, mask any visible protected value and copy only the requested field. The number SHALL omit display separators and the address SHALL exclude its internal label. Feedback SHALL name the field without echoing its value.
- **AND** the P04-05 clipboard ownership rules SHALL apply, including conditional clearing after at most 30 seconds or on lock, preserving later copies, disclosing unavailable clearing before copy and reporting a blocked or failed copy without success.

#### Scenario: P08-09 Save or discard an edit

- **WHEN** an authorized owner edits an existing card
- **THEN** openPass SHALL reuse the card editor with protected fields masked, preserve the item identity and update only the reviewed revision after an explicit Save. A view-only owner SHALL have no write action.
- **AND** Cancel or Back on a changed draft SHALL offer Keep editing or Discard changes. Discard SHALL restore the previous masked details and address without writing. A conflicting revision SHALL require review of the latest card before a replacement.

#### Scenario: P08-10 Interrupt a card operation

- **WHEN** the vault locks, the account changes, authorization ends or a submitted save loses its reply
- **THEN** openPass SHALL dismiss protected content and clear drafts on loss of access, reject late responses for a retired context and reconcile an uncertain save after authorization before retrying or claiming success.
- **AND** viewing, copying and saving a card SHALL never fill a checkout, submit a payment, change issuer records or grant an app access to any field.

#### Scenario: P08-11 Operate card controls accessibly

- **WHEN** the owner navigates by touch, keyboard or a screen reader on a narrow display or with larger text
- **THEN** openPass SHALL give each action a field-specific name, indicate the selected address without relying on color, keep errors and Save reachable above the keyboard and return focus to the invoking control after a sheet closes.
- **AND** masked values SHALL remain absent from accessible summaries. Announcements SHALL communicate status changes without reading the secrets or every timer tick. Receipts, notifications and logs SHALL omit card and address values.

#### Scenario: P08-12 Apply the restricted card profile

- **WHEN** the initial mobile profile opens a new card or receives an imported security code
- **THEN** openPass SHALL omit code capture, reveal and copy controls, explain the skipped field and exclude its value from drafts and persisted output. If storage authority is unknown, prevent saving and keep private digits out of a preview.
- **AND** The initial profile SHALL exclude security codes from every optional-field route, including validation, notes, backup and history. A permitted-code variant requires a separate policy decision.

#### Scenario: P08-13 Protect a preexisting restricted field

- **WHEN** a saved card contains a now-prohibited optional field or its policy changes mid-edit
- **THEN** openPass SHALL clear exposed input, withhold disallowed operations including export and restore, and show a safe policy notice. Never silently delete the original item or reintroduce restricted values through an older revision.

### Requirement: P09 Identity and addresses

openPass SHALL let an authorized owner save an identity with optional, independent Physical, Billing and Shipping address links inside one unlocked vault. A saved identity SHALL be a user-entered profile usable in standalone openPass. Verified credentials and passkeys SHALL remain in openWallet.

#### Scenario: P09-01 Link addresses

- **WHEN** the owner adds an identity and chooses separate addresses or Same as physical
- **THEN** openPass SHALL show the selected name and role assignments, save the reviewed links by address identity and reopen with the same assignments. It SHALL distinguish the profile from a verified wallet credential.
- **AND** Same as physical SHALL link the current physical address record without copying its contents. The label SHALL appear only while those roles point to the same accessible record. Reassigning Physical later SHALL leave the other links unchanged.

#### Scenario: P09-02 Change a shared address

- **WHEN** the owner taps Edit address on a record used by several roles, identities or cards
- **THEN** openPass SHALL preview the affected uses and offer to update the original for all linked uses or save a separate address for the selected role alone. It SHALL show the proposed address and scope again before confirmation.
- **AND** if Home serves Physical and Shipping for Alex and billing for a Visa, Only shipping SHALL preserve both the original Home record and the Visa link. Updating all three uses SHALL change the shared record once. Cancellation SHALL leave all data and links unchanged.

#### Scenario: P09-03 Handle missing data

- **WHEN** a linked address becomes unavailable through deletion, restricted access or another change
- **THEN** openPass SHALL replace its details with an unavailable label, exclude it from available choices and counts, and suppress stale copy and fill actions. It SHALL offer authorized reselection or unlinking, preserving unaffected roles.
- **AND** an unassigned role SHALL remain empty. openPass SHALL NOT silently substitute another record, infer a missing role from another identity or reconnect by matching a label.

#### Scenario: P09-04 Start a new identity

- **WHEN** the owner chooses Identity from the Personal add menu or Add identity from a saved profile
- **THEN** openPass SHALL open the same blank draft with the destination vault, name fields, email, phone, optional fields and three unassigned address roles. It SHALL NOT inherit data, favorite state or address links from the previous item or signed-in account.
- **AND** Save SHALL require at least one nonblank given or family name and valid supplied contact fields. An owner SHALL be able to save with no address, email or phone. A validation error SHALL preserve the other inputs and identify the correction.

#### Scenario: P09-05 View and edit contact details

- **WHEN** the owner opens an identity from Personal, a collection or search and chooses Edit
- **THEN** openPass SHALL show the same item, its vault, favorite state, collections, contact fields and linked roles. The owner SHALL be able to add or remove optional middle name, date of birth, company and job title fields.
- **AND** saving SHALL update the reviewed identity once. An optional field change SHALL leave unrelated fields, linked addresses, other identities and account details intact. Back SHALL return to the originating list.

#### Scenario: P09-06 Choose an existing address

- **WHEN** the owner selects a role in the editor or taps Change link on an address
- **THEN** openPass SHALL show the active role, current choice and available reusable addresses in that vault with labels and enough address detail to distinguish similar choices. It SHALL offer Same as physical only for Billing or Shipping with an available physical link.
- **AND** choosing or unlinking a record SHALL stage only the selected role. Unlinking SHALL retain the address in the vault. Addresses private to a payment card and records outside the authorized vault SHALL be excluded.

#### Scenario: P09-07 Use one address for all roles

- **WHEN** the owner chooses Use one for all and selects or enters an address
- **THEN** openPass SHALL identify the address and name Physical, Billing and Shipping before replacing any draft links. Link all three SHALL stage three references to one record. The owner SHALL still be able to override one role before saving.
- **AND** closing the review or choosing another address SHALL preserve the preceding draft. Save SHALL retain the previously linked records, other identities and independent card billing choices.

#### Scenario: P09-08 Create a linked address

- **WHEN** the owner chooses New address from the picker
- **THEN** openPass SHALL collect a label, street, optional apartment or suite, locality, region, postal code and country. It SHALL validate the applicable fields and return the selected role and address preview to the draft.
- **AND** the new record SHALL remain provisional until the identity is saved. Reuse across several roles SHALL create one address. Discarding or replacing every provisional link SHALL leave no unused saved address.

#### Scenario: P09-09 Inspect and copy one value

- **WHEN** the owner opens a linked address or uses a copy action in Full details
- **THEN** openPass SHALL display the selected address in full with its roles on this identity and count distinct available address records separately from role links. Each copy action SHALL select only the named field or one postal address and respect the current clipboard policy.
- **AND** a copy confirmation SHALL omit the value. Viewing, linking and copying SHALL NOT grant a website or application permission to fill a form, reveal payment details or activate a wallet credential.

#### Scenario: P09-10 Save or discard a draft

- **WHEN** the owner saves, leaves a changed draft or returns after an interrupted save
- **THEN** openPass SHALL commit the identity and still-linked new addresses together on explicit Save, return to the confirmed details and reconcile an uncertain outcome before retrying. It SHALL prevent partial links and duplicate writes.
- **AND** leaving an unsaved change SHALL offer Keep editing and Discard changes. Discard SHALL preserve all previously saved profiles, address records and links. Closing a picker without choosing SHALL return to the same draft.

#### Scenario: P09-11 Respect authority and revisions

- **WHEN** a record is read-only, permissions change, an affected use changes concurrently or a vault locks
- **THEN** openPass SHALL hide unavailable controls, recheck the destination, revisions, access and affected uses at confirmation and stop a stale write pending fresh review. An incomplete or unauthorized impact review SHALL block the shared update without exposing hidden references.
- **AND** lock, sign-out or account change SHALL clear protected content, provisional addresses and open sheets and ignore late responses. Logs and external receipts SHALL exclude personal fields, addresses and links.

#### Scenario: P09-12 Navigate roles accessibly

- **WHEN** a person uses touch, large text, a keyboard or a screen reader
- **THEN** openPass SHALL give each role a text label, identify linked, shared, missing and unassigned states independently of color, and name copy, favorite and selection controls. The owner SHALL be able to distinguish the selected address and review the scope of a shared edit.
- **AND** validation, save and unlink feedback SHALL be announced. Focus SHALL return to the invoking field or role after closing a sheet, and controls SHALL remain usable with long labels and narrow screens.

### Requirement: P10 Checkout autofill

openPass SHALL let an authorized person review and confirm one checkout fill from one unlocked vault. The review SHALL identify the actual destination, selected identity, shipping and billing addresses, masked payment source and included fields. Standalone openPass SHALL support this flow without a linked wallet. Verified credentials and passkeys SHALL remain in openWallet.

#### Scenario: P10-01 Review and fill

- **WHEN** the owner selects an identity, shipping and billing roles and a card
- **THEN** openPass SHALL preview the selected fields and masked payment source for the current merchant, allow individual omissions and fill only approved compatible fields without placing the order.
- **AND** opening the sheet, changing a selection or returning from a picker SHALL release no values to the merchant. Only a completed confirmation for the current review SHALL authorize one fill.

#### Scenario: P10-02 Stop on destination changes

- **WHEN** the merchant, app, frame, form, target fields or permissions change between review and fill
- **THEN** openPass SHALL invalidate the request, stop before releasing further values, explain what changed and require a new review. A late confirmation SHALL NOT authorize a different destination or a replacement form.
- **AND** missing roles SHALL remain empty unless explicitly supplied. An undetermined or unsupported destination SHALL receive no data.

#### Scenario: P10-03 Enter and leave checkout

- **WHEN** the owner invokes openPass from a supported merchant checkout
- **THEN** openPass SHALL show the source vault and the destination identified by the browser or operating system. If a payment frame has another recipient, the review SHALL identify the recipient for those fields and omit any field whose recipient cannot be established.
- **AND** closing the request before confirmation SHALL return to the original form with existing values untouched. The merchant name or page artwork alone SHALL confer no authority.

#### Scenario: P10-04 Switch identities

- **WHEN** the owner changes the selected identity
- **THEN** openPass SHALL discard the prior identity's suggestions and checkout overrides, show the new profile's eligible contact information, shipping link and available card choices, and identify which suggestions changed. The owner SHALL be able to inspect them before filling.
- **AND** a profile without eligible addresses or cards SHALL leave those groups empty. The previous profile's values SHALL NOT carry over. Private profile fields unrelated to the requested form SHALL stay out of the field list.

#### Scenario: P10-05 Choose shipping

- **WHEN** the owner opens Shipping address
- **THEN** openPass SHALL identify the current selection and its source, show distinguishable eligible addresses in that vault and offer Leave blank. A checkout override SHALL preserve saved roles and the selected card.
- **AND** changing shipping SHALL leave an independently selected billing address alone, even when the two addresses previously had the same value. No physical address SHALL be silently substituted for a missing shipping link.

#### Scenario: P10-06 Choose a card

- **WHEN** the owner selects a different eligible credit card or chooses Leave blank
- **THEN** openPass SHALL identify each eligible card by recognizable name, brand, last four digits, cardholder and expiration. Choosing a card SHALL suggest its authorized billing link, label the source and flag the change for review. An unavailable link SHALL leave billing blank.
- **AND** skipping the card SHALL omit all payment fields and remove a billing suggestion derived solely from that card. An independent billing choice SHALL remain available. A private card address SHALL stay scoped to billing for that card.

#### Scenario: P10-07 Choose billing independently

- **WHEN** the owner reviews Billing address
- **THEN** openPass SHALL distinguish a card suggestion, an identity billing link, an eligible saved address, Same as shipping and Leave blank. The owner SHALL be able to override billing for this checkout without editing any saved record.
- **AND** only explicitly choosing Same as shipping SHALL make billing follow shipping for this request. If the new shipping address is missing or ineligible for billing, openPass SHALL clear the dependent choice, explain why and offer reselection. It SHALL NOT silently revert to another address.

#### Scenario: P10-08 Review individual fields

- **WHEN** the owner opens Review fields and changes a selection
- **THEN** openPass SHALL group compatible requested fields by Contact, Shipping, Card and Billing, show the current values subject to masking, and expose selected and available counts. It SHALL support including or skipping one field or one group independently.
- **AND** Done SHALL apply these choices to the review only. Back SHALL abandon pending field edits. Explicit omissions SHALL survive compatible source changes. Zero included fields SHALL disable confirmation. Skipped fields SHALL leave merchant values untouched.

#### Scenario: P10-09 Protect the payment source

- **WHEN** card details are available for checkout
- **THEN** openPass SHALL keep the number masked in its selection, review, confirmation and result views, explain that including the number fills its full value and distinguish it from the name and expiration. The full value SHALL be released only to the approved compatible payment field.
- **AND** the proposed flow SHALL leave security code entry to the owner. Autofill SHALL NOT place payment or identity data on the clipboard, in notifications, in analytics or in receipts outside the authorized view.

#### Scenario: P10-10 Confirm or cancel once

- **WHEN** the owner taps Verify and fill
- **THEN** openPass SHALL bind the confirmation to the current request, destinations, vault, selected records and revisions, and exact field choices. It SHALL show the recipient, included groups and selected field count. The owner SHALL be able to confirm through an authorized device or an allowed standalone method.
- **AND** an unlocked vault or verified device alone SHALL NOT authorize a fill. Cancellation or unsuccessful confirmation SHALL leave the form unchanged. While the review remains valid, the owner SHALL be able to return and try again. A repeated response SHALL NOT repeat a fill.

#### Scenario: P10-11 Lose authorization during review

- **WHEN** the vault locks, access is withdrawn, the account changes, a selected revision becomes stale or the checkout request expires
- **THEN** openPass SHALL clear protected previews and pending consent, refuse stale replies and require a fresh authorized review. Unlocking SHALL NOT resume or approve the old fill.
- **AND** if a handoff was interrupted after release began, openPass SHALL distinguish confirmed, skipped and uncertain fields without displaying their values or automatically retrying. A fresh review SHALL protect any existing form values from unreviewed replacement.

#### Scenario: P10-12 Return to the merchant

- **WHEN** the owner completes the review using touch, keyboard or assistive technology
- **THEN** openPass SHALL give every picker, selected source, group and omission a text equivalent, announce material changes and counts, restore focus when returning from a choice and return control to the merchant after filling.
- **AND** the result SHALL distinguish a fill from a purchase. Any available clear action SHALL affect only unchanged values from that fill. It SHALL NOT promise to retract data already received. Order review, submission and payment SHALL remain separate merchant actions.

#### Scenario: P10-13 Keep checkout independent

- **WHEN** an owner chooses a saved payment card and the merchant requests its security code
- **THEN** openPass SHALL list only compatible permitted fields, leave code entry to the owner at the verified merchant and withhold the fill after an origin or policy change. Neither saving a card nor filling it places an order.
