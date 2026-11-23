# Agent Credential Broker

## Purpose

Allow an enrolled agent to use an operator-managed credential for one authorized, read-only operation. The broker verifies the workload and its exact grant, confines the secret to the configured connector, and gives the operator attributable records and control over rotation and revocation.

## Requirements

### Requirement: Exact agent authorization

The broker SHALL verify the enrolled workload identity and openWallet grant against the applicable issuer, active composition, tenant, item, action, audience, destination, freshness, and revocation state before admitting the fixed operation. The broker SHALL require fresh proof of possession by the audience wallet over that exact use request.

#### Scenario: An authorized read

- **WHEN** the enrolled agent requests the allowed read with a current matching grant
- **THEN** the broker admits one request to the configured read-only destination and returns typed results with an audit reference

#### Scenario: Denied authorization

- **WHEN** the wallet proof is missing or invalid, or the grant is invalid, revoked, expired, out of scope, or bound to a different composition
- **THEN** the broker refuses before secret access or outbound dispatch and records a sanitized outcome

### Requirement: Managed custody and operation-specific disclosure

The broker SHALL resolve the active secret version through Azure Key Vault, confine its use to the fixed connector, and keep credential values out of model-facing outputs, metadata records, and logs.

#### Scenario: Upstream anomalies

- **WHEN** the upstream redirects, echoes sensitive data, or supplies an unexpected result
- **THEN** the connector refuses the response with a bounded error and never forwards an unexpected body or credentials to the agent

### Requirement: Operator lifecycle

The platform SHALL allow an authorized operator to enroll, find, rotate, disable, delegate, revoke, and inspect access without revealing stored credential values. It SHALL activate a replacement only after validation and refuse new admissions once revocation commits.

#### Scenario: Staged rotation fails

- **WHEN** the replacement fails its check or loses a concurrent activation race
- **THEN** the previous active version stays selected and the failure is auditable

#### Scenario: Revoke while a call is in flight

- **WHEN** revocation commits after one dispatch was admitted
- **THEN** later admissions fail and the pre-existing dispatch can finish with its outcome recorded
