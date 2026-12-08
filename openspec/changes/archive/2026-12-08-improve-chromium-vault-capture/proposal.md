## Why

The current Chromium extension opens a vault tab and relies on a short-lived manual capture request. After sign-in, a user can reach the vault without a clear save action. V09 needs a toolbar workflow that shows lock state and offers to save or update a login on sites the user approves. It also needs a dedicated way to choose an existing login beside a supported password field.

## What Changes

- Add a Chrome toolbar popup with sign-in, unlock, lock, and open-vault actions. Show whether openPass is signed out, locked, or unlocked using an accessible label and icon alongside color.
- Allow a user to enable save prompts for a specific HTTPS site. While the vault is unlocked, offer **Save login** or **Update login** for supported forms after user input.
- Place a small fill control to the right of a supported password field, outside its text area. Open the extension's list of saved logins for that site when the vault is unlocked.
- Show the pending login review directly in the browser-owned popup. Require one explicit **Save login** or **Update login** action to write to the vault. Keep the manual save and origin-bound fill actions available.
- Size the native toolbar popup to 480 CSS pixels wide and give its login picker a searchable list and selected-login details pane.
- Explain when the original form or session is no longer available and give the user a way to restart from the current page.
- Keep standalone sign-in, unlock, save, update, and fill usable without openWallet. Passkey storage stays in openWallet.

## Capabilities

### New Capabilities

- `chromium-vault-interaction` defines toolbar access, lock state, site approval, and confirmation before creating or updating password logins.

### Modified Capabilities

This change adds the Chromium interaction requirements as a separate capability alongside the active human password vault change.

## Impact

- Code touches the Chromium extension action, popup, checked browser-to-vault interaction, and standalone vault feedback. Existing encrypted item creation and versioned writes stay authoritative.
- Qualification covers Chrome or supported Chromium with synthetic sign-in and login fixtures. Additional browsers and native clients are outside this slice.
- The Phase 5 parity checklist records reviewed evidence after the behavior passes. V09 remains partial wherever platform or workflow coverage is incomplete.
