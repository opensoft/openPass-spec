## Purpose

Defines the openPass consumer experience for securely linking and using a passkey retained by the openWallet provider.

## ADDED Requirements

### Requirement: OpenWallet custody of passkeys

openPass SHALL offer first-party passkey creation, storage, and use through a supported openWallet provider. openPass SHALL persist only the provider and version, opaque credential reference, and permitted display and relying-party metadata. It SHALL reject passkey private-key material and recovery or synchronization secrets in vault items, imports, agent grants, and integration payloads.

#### Scenario: Connect a passkey to an existing login item

- **GIVEN** a holder controls an enrolled openWallet provider account and an openPass login item
- **WHEN** the holder completes the authenticated wallet registration handoff for the relying site
- **THEN** openPass SHALL display the authorized reference and offer the wallet handoff for later sign-in
- **AND** openWallet SHALL retain the passkey private key and handle its use

#### Scenario: Attempt to use another account's reference

- **WHEN** the requested reference or account context belongs to a different user or tenant
- **THEN** openPass SHALL refuse to hand off the operation and avoid disclosing the reference's details

### Requirement: Independent sign-in and graceful loss of integration

openPass SHALL allow human sign-in through the configured identity provider and support existing passkey providers for that sign-in. openPass SHALL continue standalone vault workflows while its linked openWallet is disconnected, unavailable, or on an unsupported contract version.

#### Scenario: Integration is unavailable

- **WHEN** a user opens a login item while its openWallet provider is unavailable
- **THEN** openPass SHALL accurately show the linked action's availability and continue authorized access to the vault item's ordinary fields and actions

#### Scenario: Change a linked login's website

- **WHEN** the current saved HTTPS origin differs from the encrypted wallet reference's authorized origin
- **THEN** openPass SHALL disable handoff for that link and continue to offer ordinary vault actions and local unlink

#### Scenario: User unlinks a passkey reference

- **WHEN** the user removes a wallet link from a vault item
- **THEN** openPass SHALL remove its reference and leave credential lifecycle actions to the openWallet provider and relying party
- **AND** unlinking SHALL succeed while the provider is unavailable and leave the credential lifecycle unchanged
