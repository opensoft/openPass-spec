## Why

Returning to a login after signing in to the vault takes extra tab switches. Users also need a way to find other Personal items without offering their logins to the current site.

## What Changes

- Bring openPass by Opensoft branding, Personal lock controls and an account menu to the toolbar.
- Reuse the vault for sign-in and unlock, then return to the initiating tab when it is still safe to do so.
- Show suggestions below approved sign-in fields and allow a separate search across active Personal items.

## Capabilities

### New Capabilities

### Modified Capabilities

- `chromium-vault-interaction` adds Personal navigation, sign-in return, inline selection and a vault-wide search mode.

## Impact

The Chromium client, standalone vault bridge, tests and operator documentation change together. Keep existing site grants, confirmation checks, standalone access and openWallet passkey custody. No store distribution or pilot change.
