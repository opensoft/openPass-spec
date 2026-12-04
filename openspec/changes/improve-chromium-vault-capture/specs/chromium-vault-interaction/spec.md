## Purpose

Define how an openPass Chrome user opens and locks the standalone vault, approves a site for login prompts, and confirms a password save or update from that site.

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
