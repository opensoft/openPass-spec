## Purpose

Show wallet-confirmed passkey availability on individual openPass login items and maintain independent vault operation.

## ADDED Requirements

### Requirement: Per-login passkey availability

openPass SHALL show passkey availability on the detail view of each eligible unlocked login item. A current match SHALL come from the connected wallet for the exact HTTPS site and verified login account through its supported lookup contract.

#### Scenario: An unlinked login has a confirmed passkey

- **WHEN** the enrolled wallet confirms an active passkey for an unlinked login's exact site and verified account
- **THEN** openPass SHALL show Passkey in openWallet on that item and offer a separate wallet-approved link action
- **AND** opening the item or receiving the match SHALL leave its saved links unchanged

#### Scenario: Wallet requests account selection or reports a negative result

- **WHEN** the provider reports that the login needs account selection
- **THEN** openPass SHALL offer a check-only account confirmation in openWallet without implying that this login has a matching passkey
- **AND** the user SHALL be able to check availability with the resulting opaque binding before choosing whether to link the credential
- **AND** openPass SHALL show No matching passkey only when the wallet confirms a negative result for the verified account

#### Scenario: An old response arrives after a context change

- **WHEN** the item, site, revision, account, wallet connection, or vault lock state changes while lookup is in flight
- **THEN** openPass SHALL discard the stale response
- **AND** a result that has expired or pertains to a retired reference SHALL cease to indicate current availability

### Requirement: Optional discovery and wallet custody

openPass SHALL keep lookup opt-in and independent of ordinary vault access. It SHALL check only the selected login, preserve exact-origin authorization, and keep any approved reference and account binding encrypted on that login item. It SHALL keep passkey private keys and recovery or sync material in openWallet.

#### Scenario: Standalone mode or unavailable wallet

- **WHEN** a login opens in standalone mode or the wallet is missing, locked, unavailable, or incompatible
- **THEN** openPass SHALL continue its normal authorized vault actions and show the applicable wallet state without reporting an unverified match or absence
- **AND** if a link exists, the holder SHALL be able to unlink the local reference regardless of wallet reachability

#### Scenario: The wallet stops supporting a linked login's lookup version

- **GIVEN** a lookup confirmed a passkey for the current linked login
- **WHEN** the wallet withdraws that capability during a lookup, or the handoff becomes unavailable or is denied
- **THEN** openPass SHALL clear the current match, announce that the saved link remains unconfirmed and hide Continue in openWallet until a fresh match
- **AND** the saved link, local unlink action and password access SHALL remain available
- **AND** cancelling a handoff SHALL preserve a still-current match, and an older response SHALL NOT replace a newer lookup
- **AND** a separate legacy handoff SHALL remain usable with an unsupported lookup version

#### Scenario: Another viewer opens a shared login

- **WHEN** a different user opens a shared login or receives an exported item
- **THEN** openPass SHALL keep the original holder's wallet availability, binding, and reference private.
