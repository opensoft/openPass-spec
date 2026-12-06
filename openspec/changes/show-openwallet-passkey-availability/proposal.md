## Why

A user opening a saved login in openPass should be able to tell whether their connected openWallet already has a passkey for that login. The W03 preview prompts users to paste an approved reference, so it cannot show a match before a link exists.

## What Changes

- Show passkey availability on each active login's detail view, including unlinked logins.
- Let the user review ambiguous results and approve linking in openWallet.
- Keep ordinary vault operations available when openWallet is disconnected, locked, offline, or incompatible.

## Capabilities

### New Capabilities

- `openpass-login-passkey-availability` displays and refreshes wallet availability for a selected login.

### Modified Capabilities

None.

## Impact

Extends the W03 experience in [the Phase 5 password manager change](../expand-openpass-password-manager/proposal.md). Integrated lookup depends on the released, versioned contract from openWallet's `add-openwallet-passkey-lookup` change. Passkey custody stays in openWallet. The standalone profile keeps its existing login, vault, and recovery flows.
