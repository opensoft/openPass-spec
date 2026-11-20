# Research: Agent Credential Broker MVP

## Managed custody

**Decision** — Use a dedicated RBAC-enabled Azure Key Vault. Use managed identities with separate read and write permissions. Agents and operator clients authenticate to openPass. The service identities alone receive their specific data-plane roles.

**Rationale** — An existing managed store avoids designing vault encryption and recovery for the pilot. A vault-scoped built-in Secrets User role includes metadata access. Use a narrower read role if necessary. The enrollment identity needs set-secret and any explicitly justified metadata actions for reconciliation.

**Alternatives** — A custom encrypted datastore increases key-management and recovery work. A broad Secrets Officer role grants additional operations the pilot does not need. [Key Vault authentication](https://learn.microsoft.com/en-us/azure/key-vault/general/authentication) · [RBAC guide](https://learn.microsoft.com/en-us/azure/key-vault/general/rbac-guide) · [Key Vault data actions](https://learn.microsoft.com/en-us/azure/role-based-access-control/permissions/security#microsoftkeyvault)

## Workload identity and grants

**Decision** — Verify a workload proof against an explicitly configured issuer and audience. Resolve the enrolled holder and approved composition from authenticated evidence. Verify the grant's issuer and effective scope, validate an exact request signature from the enrolled audience wallet, and check local assignment status. Support one directly issued grant shape in the pilot.

**Rationale** — Identity verifies who calls. The grant binds the permitted act to a tenant, item, operation and destination. A caller-provided ID or composition hash cannot establish the caller's authority.

**Alternatives** — A shared service token weakens attribution. Autonomous multi-agent delegation adds scope, freshness, and revocation chains. Use a signed synthetic issuer for local acceptance and a separately approved runtime adapter for operational use. [openWallet contract](https://github.com/opensoft/openWallet-spec/blob/c059714e36dca763af49896bde2b6ba8ecc037fa/openspec/specs/openxwallet/spec.md) · [openWallet agent profile](https://github.com/opensoft/openWallet-spec/blob/c059714e36dca763af49896bde2b6ba8ecc037fa/openspec/specs/openxwallet-agent-profile/spec.md)

## Agent operation

**Decision** — Expose one fixed status operation with a finite output schema. Keep the upstream credential in the trusted connector. Disable redirects and implicit retries.

**Rationale** — Scope includes what the credential is used for and where it is sent. A status enum permits safe projection and dependable echo/refusal tests.

**Alternatives** — Runtime injection accommodates more existing tools and requires trusting the receiver with plaintext. A generic relay would require a much broader policy and egress design. [1Password Credential Broker](https://1password.com/product/credential-broker) · [Runtime delivery patterns](https://1password.com/resources/guides/developer-secrets-ai-agent-governance)

## Rotation, recovery and audit

**Decision** — Stage a new version, validate it, activate it with an expected-pointer transition, and use exact-version reads. Use a separate recovery operator. Reconcile restored metadata against current revocations before resuming service.

**Rationale** — Setting a secret under the same name adds a version. A read with no version selects the latest one, even if the app has not approved it. Key Vault diagnostics complement the app's authorization and outcome trail. Purge protection and soft delete reduce accidental destruction risk. Whole-vault recovery also requires restoring external configuration such as RBAC.

**Alternatives** — Automatic provider rotation and expiration depend on provider capabilities. A separate operations procedure retires the superseded token at the provider. [Set Secret](https://learn.microsoft.com/en-us/rest/api/keyvault/secrets/set-secret/set-secret) · [Get Secret](https://learn.microsoft.com/en-us/rest/api/keyvault/secrets/get-secret/get-secret) · [Soft delete](https://learn.microsoft.com/en-us/azure/key-vault/general/soft-delete-overview) · [Key Vault audit logs](https://learn.microsoft.com/en-us/azure/key-vault/general/howto-logging)

## Future human evidence and browser login

**Decision** — Preserve interfaces for fresh, operation-bound evidence and a separate trusted browser connector. Keep them outside the MVP.

**Rationale** — Approval of a credential's use is a different decision from verifying fresh authentication. Browser login also creates session authority that outlives credential submission.

**Alternatives** — A general browser extension would widen the supported origin, permission, rendering, and session surface. An origin-bound single-runtime pilot is the next design step. [openMFA custody boundary](https://github.com/opensoft/openMFA-spec/blob/de4a58e6d4ae77bdf4c390280faac3785a0f4aa3/ideation/brainstorm/wallet-mfa-verifier-boundary.md) · [1Password for Agents security](https://support.1password.com/1password-for-agents-security/)
