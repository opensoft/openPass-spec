# A Small Human Credential Vault — Brainstorm

Status: brainstorm
Kind: architecture
Summary: Give one operator a vault for credential enrollment, metadata search, delegation, rotation, revocation, and audit.
Topics: openpass, credential-custody, human-vault, credential-rotation
Repository context: opensoft/openPass-spec and the human management surface
Captured: 2026-11-20

## Possible feats

- **A standing-grant review** — a human can see which agent can use a credential, the approved operation, and when the grant expires.
- **Versioned rotation** — a replacement can be staged and verified before becoming active.

## Focus

People need to manage credentials and understand downstream access while the broker controls use. The first vault is a small console for one tenant and one operator.

## Proposed model

The operator enrolls a credential through a masked, write-only form and can view its label, status, owner, grant, and last use. Rotation creates a staged Key Vault version. A fixed connector validates it before the metadata pointer changes atomically. A failed replacement leaves the current version available. Disabling the item or revoking the openPass grant blocks subsequent use. The upstream provider owns its credential's revocation.

## Interfaces and boundaries

The operator authenticates through the existing identity provider. The web client exchanges only the newly entered secret and receives metadata. Key Vault read and write permissions belong to separate service identities. Enrollment, activation, rotation, and revocation are attributable through the audit trail.

## Alternatives and tensions

A human reveal-and-copy flow would support more sites immediately and introduce additional approval and auditing concerns. End-to-end encryption with user-held keys would change the broker's ability to execute unattended and add device enrollment, recovery, and sharing protocols.

## Open questions

What is the human team's acceptable recovery procedure for a lost operator or a compromised downstream token? When would mediated human use justify a separate surface?

## Relationships

See [the fixed connector](openpass-credential-use.md) and [the delegated workflow](openpass-synthesis-delegated-access.md).
