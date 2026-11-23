## Why

Agent jobs sometimes need a credentialed read from a system that expects an API token. The pilot proves that a human can delegate one read through an attributable grant while keeping credential values in a trusted broker and a managed secret store.

## What Changes

- Introduce one agent holder, one tenant, one human operator, and one fixed read-only API operation.
- Add versioned secret enrollment, metadata search, rotation, grant assignment and revocation, and sanitized audit history.
- Validate openWallet grants and workload identity before sending a request through the fixed connector.
- Define future integration points for openMFA evidence and controlled browser autofill.

## Capabilities

### New Capabilities

- `agent-credential-broker` — authorized use of a managed credential through a fixed read-only connector and a small operator vault.

### Modified Capabilities

None.

## Impact

The spec leg holds the [Speckit feature](../../../../specs/001-agent-credential-broker/spec.md). Future implementation will live in the code leg and depend on one identity issuer, Azure Key Vault, a metadata store, and a synthetic read-only test upstream. Product implementation, Azure provisioning, and live credentials require separate rollout work.
