# Credential Use Through a Fixed Connector — Brainstorm

Status: brainstorm
Kind: architecture
Summary: A trusted connector uses a versioned Key Vault secret to perform one approved read and returns only typed business data.
Topics: openpass, credential-brokering, azure-key-vault, least-privilege
Repository context: opensoft/openPass-spec and the broker custody boundary
Captured: 2026-11-20

## Possible feats

- **A narrow credentialed read** — an agent can request status and receive the result through the connector without receiving the API token.

## Focus

The application needs a defensible boundary between a model-facing tool and the process trusted to hold plaintext for a single operation.

## Proposed model

A configured connector resolves a fixed operation to an HTTPS origin, HTTP method, path, and response schema. It retrieves the exact approved credential version from Key Vault on demand. It sends the credential only to that destination, rejects redirects, and maps the result into a small, bounded response. The agent interface accepts an item ID and operation ID. The operator controls the connector configuration.

## Interfaces and boundaries

The broker is trusted to decrypt through Key Vault and receives plaintext transiently. Key Vault holds values. The metadata store holds item state and opaque version references. The model tool receives structured business data and an audit reference. The operator and agent clients lack direct Key Vault access.

## Alternatives and tensions

Runtime injection works for trusted jobs that need a native client. Giving plaintext to an agent-controlled shell enlarges the trust boundary. Short-lived upstream credentials can reduce exposure where the provider offers federation. Static credentials in the pilot still require issuer-side rotation and revocation.

## Open questions

Which read-only upstream account should follow the synthetic fixture? Which identity and environment can guarantee restricted outbound network access?

## Relationships

See [wallet grants](openpass-wallet-grants.md), [human credential lifecycle](openpass-human-vault.md), and [the delegated workflow](openpass-synthesis-delegated-access.md).
