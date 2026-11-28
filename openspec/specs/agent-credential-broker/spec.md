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

### Requirement: Approved staging workload identity

The staging broker SHALL trust only the enrolled GitHub Actions workload for the approved repository, environment, workflow and execution revision. It SHALL verify issuer, audience, signature and time claims, map the signed workload identity to one configured composition, wallet and holder, and preserve separate trust policies for the operator, grant issuer and wallet.

#### Scenario: The approved protected workflow requests a use

- **WHEN** the enrolled workflow presents a current GitHub OIDC token bound to its approved execution context
- **THEN** the broker resolves the configured workload, holder, wallet and composition and proceeds to the independent proof and grant checks

#### Scenario: An unauthorized execution context presents a token

- **WHEN** the token is expired, unverifiable, intended for another service, or identifies an unapproved repository, environment, workflow, runner class, event or revision
- **THEN** the broker refuses before any secret read or outbound dispatch

### Requirement: Authoritative grant and wallet possession

The staging broker SHALL use the approved openWallet-owned QA issuer as authoritative for issuance and revocation of the one root grant. It SHALL validate both the issuer grant and a separately signed, fresh audience-wallet proof over the exact use request. The grant SHALL restrict the tenant, holder, wallet, composition, item, operation, broker audience, destination, environment and expiry. The broker SHALL reject unsupported grant constraints and SHALL reject stale, unavailable, invalid or rolled-back issuer state at assignment and admission.

#### Scenario: The enrolled wallet proves one exact authorized request

- **WHEN** an operator has assigned the active issuer grant and the enrolled workload supplies an unexpired proof for the exact request
- **THEN** the broker applies its local admission rules and records the effective grant and selected version before dispatch

#### Scenario: The authoritative issuer revokes the grant

- **WHEN** revocation commits at the issuer or the issuer feed stops producing current state
- **THEN** the broker refuses new admissions for the grant within 30 seconds of the issuer commit or last successful authoritative observation, respectively, with zero secret reads or outbound requests for refused uses

#### Scenario: The grant or exercise does not match

- **WHEN** an issuer or proof signature, grant scope, wallet binding, request binding or freshness check fails
- **THEN** the broker refuses before custody access or dispatch and records a sanitized outcome where attribution is available

### Requirement: One authenticated GitHub repository metadata read

The staging runtime SHALL enable only `github-repository-metadata-read` for `GET https://api.github.com/repos/opensoft/openPass-spec`. It SHALL use the stored exact version of a dedicated GitHub App installation token restricted to Metadata read on that repository. It SHALL validate the expected private repository identity and return only the request ID and a bounded status. The operation binding SHALL be independent of caller input and the synthetic profile SHALL remain independently verifiable.

#### Scenario: GitHub returns the selected private repository

- **WHEN** GitHub returns a valid bounded response for the enrolled private repository
- **THEN** the broker returns the request ID and `ready` without forwarding the response body, token or provider headers

#### Scenario: GitHub refuses or deviates from the declared response

- **WHEN** GitHub redirects, times out, rejects the token, or returns a malformed, oversized or unexpected response
- **THEN** the broker records one terminal failure and returns a bounded error without following a redirect or forwarding provider content

### Requirement: Staging qualification and shutdown

Staging acceptance SHALL record the pinned workflow and broker revisions, evidence of one real authorized read, matching admission and terminal audit entries, the exact selected version, and the observed issuer revocation window. It SHALL prove zero custody reads and outbound calls for denied uses, transactional local revocation, and safe retirement of the staging access.

#### Scenario: The approved staging window closes

- **WHEN** the acceptance run completes or the operator stops it
- **THEN** the operator closes new admissions, retires the upstream token and issuer grant, reconciles in-flight outcomes, and records sanitized evidence for the rollout decision
