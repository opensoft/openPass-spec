# chromium-vault-interaction Specification

## Purpose
Define how an openPass Chrome user opens and locks the standalone vault, approves a site for login prompts, confirms a password save or update, and chooses a saved login to fill on that site.

## Requirements

### Requirement: Chromium toolbar access and lock state

The toolbar SHALL open an accessible extension popup. It SHALL distinguish signed out, signed in and locked, and unlocked. The popup SHALL expose **Sign in**, **Unlock**, **Lock**, or **Open vault** as appropriate. The toolbar SHALL communicate the confirmed state with an icon or text and an accessible title, alongside its color.

#### Scenario: Open the native Chrome popup at its intended width

- **GIVEN** Chrome has enough window space to display a 480 CSS pixel wide popup at default zoom
- **WHEN** the user opens or reopens openPass from Chrome's toolbar
- **THEN** the actual toolbar popup SHALL have a content viewport 480 CSS pixels wide, including while loading and when the vault is signed out or locked
- **AND** the main controls and the two-pane picker SHALL fit without horizontal scrolling

#### Scenario: Sign in and unlock from the toolbar

- **GIVEN** a user with a configured standalone account and openWallet unavailable
- **WHEN** the user opens the toolbar popup, signs in through the configured provider, and unlocks through the extension
- **THEN** the popup SHALL distinguish the signed-in locked state from the unlocked state and expose the relevant actions
- **AND** the toolbar SHALL show an unlocked indicator only after vault unlock is confirmed

#### Scenario: Lose the confirmed unlock

- **WHEN** the vault locks, the account signs out, the session expires, or the extension loses confirmation of the unlock
- **THEN** the popup and toolbar SHALL withdraw the unlocked indication and stop offering saves or accepting pending confirmations
- **AND** reconnecting or restarting the extension SHALL require a fresh confirmation before reporting an unlocked state

### Requirement: Approved-site save and update offers

OpenPass SHALL require explicit user approval for save prompts on a specific HTTPS origin, including its port. While the vault is unlocked, the extension SHALL offer a save or update after user input in a supported top-level login form on an approved site. The user SHALL be able to withdraw site approval. The extension SHALL retain a manual capture and fill path.

#### Scenario: Review a login on an approved site

- **GIVEN** the vault is unlocked and the user approved the current HTTPS origin
- **WHEN** the user enters a password in an eligible top-level login form and opens the toolbar popup
- **THEN** the popup SHALL show the confirmation directly, with the exact site, the account if present, and the available save or update action
- **AND** opening the confirmation SHALL leave vault records unchanged

#### Scenario: The form or site is outside the approved scope

- **WHEN** the user visits an unapproved origin, the origin changes, approval is withdrawn, or the form is in an embedded frame or is ambiguous
- **THEN** the extension SHALL suppress or withdraw the offer and SHALL leave credential values unread
- **AND** it SHALL refuse a pending confirmation if the document or form no longer matches the one the user approved

### Requirement: Field-side saved login picker

On an approved HTTPS origin with a confirmed unlocked vault, openPass SHALL offer an accessible fill control outside the right edge of a supported top-level sign-in password field when space permits. The extension popup SHALL offer the same picker when the field-side control cannot open it. The picker SHALL show a search field above two panes. The left pane SHALL list only active logins for the exact origin, including its port. Search SHALL filter those logins by title or username. The right pane SHALL show the selected login's title, username, and site, with an explicit **Autofill** action. The picker SHALL keep passwords out of the displayed details.

#### Scenario: Select a saved login for the current form

- **GIVEN** an eligible sign-in form on an approved origin and an unlocked vault
- **WHEN** the user activates the field-side control or chooses a saved login from the toolbar
- **THEN** the browser-owned popup SHALL display the current site and its matching login choices before filling
- **AND** openPass SHALL fill only when the user activates **Autofill** for the selected login and the original top-level form, site approval, unlock, and item revision still match
- **AND** the fill SHALL preserve an entered password or incompatible username and SHALL leave the form for the user to submit

#### Scenario: Search and select from the current site's logins

- **GIVEN** the vault contains multiple active logins for the approved site and a similarly named login for a different origin or port
- **WHEN** the user searches by title or username and selects a result using the keyboard or pointer
- **THEN** only matching logins for the current origin SHALL appear in the left pane and the selected login's details SHALL appear in the right pane
- **AND** a search with no matches SHALL show an empty state and clear any previous selection and its **Autofill** action

#### Scenario: Distinguish a password edit from a fill

- **WHEN** the user enters a password on the approved page
- **THEN** openPass SHALL offer a distinct save or update review
- **AND** when openPass itself fills the form it SHALL leave the save or update review closed

#### Scenario: Lose the approved fill context

- **WHEN** the vault locks, site approval is withdrawn, or the document or form changes
- **THEN** openPass SHALL invalidate the pending picker and refuse to fill the original choice
- **AND** openPass SHALL hide the field-side control while unlock or site approval is unavailable

### Requirement: Confirmed credential access and versioned writes

The extension SHALL use password-field interaction as a non-secret signal. Credential values SHALL be read only for the approved current form while presenting or confirming its review in the browser-owned popup. The open popup SHALL present the review without requiring an extra review click. One explicit activation of **Save login** or **Update login** SHALL confirm the write through the encrypted personal vault. Opening the popup, showing the review, and submitting the site's form SHALL leave vault records unchanged.

#### Scenario: Create a new login or update a selected login

- **GIVEN** the popup already shows the review for the eligible current form and, for an update, an eligible same-origin item is selected
- **WHEN** the user clicks **Save login** or **Update login** once, or activates that button with the keyboard
- **THEN** openPass SHALL create one encrypted login or update the selected item through one new revision and show the result in the popup
- **AND** it SHALL revalidate the approved origin, document, form, account, and unlocked vault before writing
- **AND** it SHALL reject a stale revision, account mismatch, or repeated confirmation and give the user a way to retry without overwriting another item

#### Scenario: Cancel, lock, or lose the form

- **WHEN** the user dismisses the offer, cancels confirmation, locks the vault, signs out, or navigates away before saving
- **THEN** the extension SHALL clear the pending interaction and any temporary credential values
- **AND** it SHALL leave vault records unchanged and keep credential values out of extension storage, logs, telemetry, and audit

### Requirement: Standalone vault and passkey custody

The Chromium login workflow SHALL use the configured standalone sign-in provider and existing vault protections. Passkey creation, storage, and lifecycle for openPass integration SHALL remain under openWallet custody.

#### Scenario: Use password workflows without openWallet

- **WHEN** openWallet is absent or unreachable
- **THEN** the user SHALL still be able to sign in, unlock, save or update a login, and use the approved fill action
- **AND** the extension SHALL keep passkey private material out of password capture, transfer, and vault records

### Requirement: Personal toolbar navigation

The 480 CSS pixel popup SHALL identify openPass by Opensoft, the selected Personal vault and its lock state, and provide an accessible account menu for a signed-in user.

#### Scenario: Open account controls
- **WHEN** the owner opens the account menu
- **THEN** it SHALL display their account name and offer Vaults, Offline Mode, Account and Sign out
- **AND** the selected vault control SHALL allow explicit locking or unlocking

### Requirement: Return after sign-in

The extension SHALL reuse the matching vault tab for provider sign-in or unlock without receiving provider credentials or a vault passphrase.

#### Scenario: Finish from the originating site
- **WHEN** the owner finishes unlocking from an extension-initiated visit with the original page still present
- **THEN** the extension SHALL return to that tab without filling or submitting
- **AND** a changed destination or expired return SHALL cancel the automatic switch

### Requirement: Inline account suggestions

The extension SHALL offer inline matching login choices on approved eligible login fields while the vault is unlocked.

#### Scenario: Choose an inline account
- **WHEN** a user selects an exact-origin suggestion
- **THEN** the native picker SHALL present that account for explicit Autofill confirmation
- **AND** loss of eligibility SHALL clear the suggestions
- **AND** the toolbar SHALL remain available when automatic popup opening fails

### Requirement: Search all active Personal items

The popup SHALL offer a separate vault-wide search by title, login username and site, including when no login form is available.

#### Scenario: Find an item outside the current site
- **WHEN** the owner searches Personal
- **THEN** results SHALL exclude archived and deleted items, expose only summary fields to the popup and open the selected current revision in the vault
- **AND** results SHALL NOT authorize filling another origin or expose global matches to page scripts
- **AND** closing search or losing vault access SHALL clear the results
