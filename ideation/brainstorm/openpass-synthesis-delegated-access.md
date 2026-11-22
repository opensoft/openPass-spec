# Synthesis: Delegated Credential Access — Brainstorm

Status: brainstorm
Kind: architecture
Summary: Combine a human-managed credential, a narrow agent grant, and a fixed connector into a read with attributable authority and bounded output.
Topics: openpass, delegated-access, credential-brokering, openwallet, openmfa, synthesis
Repository context: opensoft/openPass-spec and its interfaces with openWallet, openMFA, and openSig
Captured: 2026-11-20

## Possible feats

- **One operation with an evidence trail** — connect the operator's grant, enrolled agent composition, managed secret version, connector result, and revocation state.
- **Step-up for a later browser action** — require fresh human evidence when the connector would create a more powerful session.

## Members and their joints

[Wallet grants](openpass-wallet-grants.md) identify the holder and the scope. [The human vault](openpass-human-vault.md) owns the credential and grant record. [The connector](openpass-credential-use.md) performs the permitted action. [Browser assurance](openpass-browser-assurance.md) describes a later recipient of the same authorization decision.

### Consent binds to what the connector can do

The operator selects a credential and fixed operation. The enrolled agent proves its identity, and the broker resolves the signed grant against the current policy and active version. Authority narrows to one agent, tenant, item, environment, destination, request shape, and expiry. openSig's exact-operation approval pattern informs a future confirmation challenge. A credential approval remains separate from any action-specific consent required by a downstream product.

### Custody and lifecycle meet at admission

The metadata record binds an item to a connector and one active version. The broker admits use only while both item and grant are active, reads that version, and commits a separate outcome. Rotation can carry a valid delegation forward when the item and operation are unchanged. Revocation prevents subsequent admissions. An already-admitted upstream call may finish. Provider invalidation removes an old token or browser session when the provider supports it.

### Future evidence and browser session

openMFA can verify fresh, operation-bound evidence. The authorization decision stays in openPass. A controlled browser adapter has to protect the login window and resulting site session, with explicit approval and audit about which runtime used it.

## Emergent behavior

An operator can see the delegated action and stop new requests without handling the API token on every run. A model can work with the upstream result while the credential stays within the connector and its permitted channel.

## Tensions to hold

A standing narrow grant avoids asking the human for each read. Browser login can give a much broader session and may justify per-use approval. Credential issuer revocation and broker authorization changes have different lifetimes.

## Recombination opportunities

Reuse the grant and audit identifiers across internal agent runtimes. Explore stronger provider-native read scopes and short-lived federation when supported.

## Open questions

Can the chosen agent runtime attest a composition reliably? Which provider can offer an independently restricted sandbox account after the synthetic pilot?
