## Purpose

Define how an openPass Chrome user opens and locks the standalone vault, approves a site for login prompts, confirms a password save or update, and chooses a saved login to fill on that site.

## ADDED Requirements

### Requirement: Chromium toolbar access and lock state

The toolbar SHALL open an accessible extension popup. It SHALL distinguish signed out, signed in and locked, and unlocked. The popup SHALL expose **Sign in**, **Unlock**, **Lock**, or **Open vault** as appropriate. The toolbar SHALL communicate the confirmed state with an icon or text and an accessible title, alongside its color.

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
- **WHEN** the user enters a password in an eligible top-level login form
- **THEN** openPass SHALL offer a non-blocking action to review the login in the extension
- **AND** it SHALL show the site and account during confirmation and require an explicit action to save or update the login

#### Scenario: The form or site is outside the approved scope

- **WHEN** the user visits an unapproved origin, the origin changes, approval is withdrawn, or the form is in an embedded frame or is ambiguous
- **THEN** the extension SHALL suppress or withdraw the offer and SHALL leave credential values unread
- **AND** it SHALL refuse a pending confirmation if the document or form no longer matches the one the user approved

### Requirement: Field-side saved login picker

On an approved HTTPS origin with a confirmed unlocked vault, openPass SHALL offer an accessible fill control outside the right edge of a supported top-level sign-in password field when space permits. The extension popup SHALL offer the same picker when the field-side control cannot open it. The picker SHALL list only active logins from the vault for the exact origin, including its port.

#### Scenario: Select a saved login for the current form

- **GIVEN** an eligible sign-in form on an approved origin and an unlocked vault
- **WHEN** the user activates the field-side control or chooses a saved login from the toolbar
- **THEN** the browser-owned popup SHALL display the current site and its matching login choices before filling
- **AND** openPass SHALL fill only after the user confirms a selected login and the original top-level form, site approval, unlock, and item revision still match
- **AND** the fill SHALL preserve an entered password or incompatible username and SHALL leave the form for the user to submit

#### Scenario: Distinguish a password edit from a fill

- **WHEN** the user enters a password on the approved page
- **THEN** openPass SHALL offer a distinct save or update review
- **AND** when openPass itself fills the form it SHALL leave the save or update review closed

#### Scenario: Lose the approved fill context

- **WHEN** the vault locks, site approval is withdrawn, or the document or form changes
- **THEN** openPass SHALL invalidate the pending picker and refuse to fill the original choice
- **AND** openPass SHALL hide the field-side control while unlock or site approval is unavailable

### Requirement: Confirmed credential access and versioned writes

The extension SHALL use password-field interaction only as a non-secret signal before the user opens a trusted extension confirmation. It SHALL read credential values only for the approved current form after the user chooses to review. It SHALL require a separate explicit **Save login** or **Update login** action to persist credentials through the encrypted personal vault.

#### Scenario: Create a new login or update a selected login

- **WHEN** the user reviews the eligible current form and chooses **Save login** or selects an eligible same-origin item and chooses **Update login**
- **THEN** openPass SHALL create one encrypted login or update the selected item through its current revision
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
