## ADDED Requirements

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
