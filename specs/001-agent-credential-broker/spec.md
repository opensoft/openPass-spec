# Feature Specification: Agent Credential Broker MVP

**Feature**: `001-agent-credential-broker`
**Created**: 2026-11-20
**Status**: Implemented and accepted in disposable QA
**Governance**: [OpenSpec change](../../openspec/changes/archive/2026-11-22-add-agent-credential-broker/proposal.md)

## User Scenarios & Testing

### User Story 1 — Run one delegated read (Priority: P1)

An enrolled agent uses an authorized credential to read the status of a service. The agent sees a bounded status result and request reference.

**Why this priority**: It proves the core agent-first value and credential boundary.

**Independent test**: Seed the one item and grant through fixtures. Use the enrolled workload and signed grant against a synthetic read-only status API. Observe one outbound request, the expected typed response, and a matching audit result.

1. **Given** an active item and current matching grant, **when** the enrolled agent requests the fixed operation, **then** it receives the status and request reference.
2. **Given** a bad issuer, expired or revoked grant, wrong tenant, item, scope, audience, environment, destination, or changed composition, **when** it asks to use the credential, **then** the read is refused before secret access or outbound dispatch.
3. **Given** an upstream redirect, invalid result, or echo of the token, **when** the connector receives it, **then** the response is refused and the tool receives only a stable error and request reference.

### User Story 2 — Manage the pilot vault (Priority: P1)

An authorized human operator enrolls an API credential, locates its metadata, assigns a grant, and sees its use and status.

**Why this priority**: The agent pilot needs a usable human ownership and delegation workflow.

**Independent test**: An operator signs in, creates an item with a synthetic token, finds it by label, registers a valid grant, and sees the related use. An unauthorized identity cannot read or mutate its records. No response reveals the stored value.

1. **Given** an authenticated operator, **when** they enroll a credential, **then** the vault returns metadata and stores the value in Key Vault.
2. **Given** a credential and eligible grant, **when** the operator assigns it and an agent uses it, **then** the operator can match the result to that grant and agent.
3. **Given** an identity outside the allowed tenant or operator role, **when** it requests item or audit data, **then** no protected metadata or secret is returned.

### User Story 3 — Rotate and revoke safely (Priority: P1)

The operator replaces a token without silently activating an invalid version and revokes the agent's access.

**Why this priority**: Secret lifecycle and a reliable stop path are required for the pilot.

**Independent test**: Exercise a failed replacement, a successful replacement, simultaneous activations, and a grant revocation with a held pre-existing request. Trace the exact version used and each state change.

1. **Given** an active version, **when** the replacement fails validation, **then** the active version stays selected and the failure is recorded.
2. **Given** a validated replacement, **when** activation succeeds, **then** new admissions select that version and the former version is recorded for provider-side retirement.
3. **Given** an admitted request, **when** the operator revokes the grant, **then** every later admission is denied and the earlier outcome remains auditable.

### Edge cases

- A missing or disabled pinned secret or unavailable eligibility service yields a bounded refusal.
- A repeated request ID cannot produce a second outbound call. A crash after admission may leave an unknown outcome and requires explicit reconciliation.
- An interrupted or concurrent rotation leaves one active pointer. The operator can identify pending work.
- A malformed or oversized result, timeout, or redirect yields a sanitized error. The agent controls neither URL nor HTTP method, headers, credentials, or query.
- Broker revocation closes new broker admissions. Provider-side token retirement and sessions use separate procedures.

## Requirements

- **FR-001** — Limit the pilot to one tenant, one operator role with one enrolled operator, one enrolled agent composition, one configured upstream, and one read-only operation.
- **FR-002** — Verify workload identity and require an issuer-verified openWallet grant bound to holder, composition, tenant, item, operation, audience, destination, expiry, and current revocation state. Verify a fresh audience-wallet signature over the exact request before admission. Distinguish missing and invalid proof in the internal audit.
- **FR-003** — Keep an opaque identifier and a version pointer in the item record. Store the actual secret version in Azure Key Vault.
- **FR-004** — Present one agent operation that accepts only approved identifiers. Use only the registered API request and return a bounded, typed result and request reference.
- **FR-005** — Keep credential values, proof tokens, authorization headers, and untrusted upstream content out of tool responses, management read responses, logs, and audit.
- **FR-006** — Provide a human vault for write-only enrollment, metadata listing/search, grant registration and inspection, and audit browsing.
- **FR-007** — Stage and validate replacements before an atomic pointer update. An unsuccessful rotation leaves the active version in place. Resolve by exact version.
- **FR-008** — Support item disable and grant revocation. Refuse later admissions once either state change commits. Treat in-flight outcome explicitly.
- **FR-009** — Audit actor, tenant, item, grant, operation, outcome, and time without secret values. Record a durable admission before dispatch and an outcome after it.
- **FR-010** — Enforce access separation for agent, operator, connector, enrollment writer, and recovery operator. Assess permissions for the intended environment.
- **FR-011** — Provide the synthetic path and testable evidence for access, denial, leak prevention, lifecycle, and interruption. Future openMFA and browser work have separate acceptance.

### Key Entities

- **Credential item** — tenant, label, connector binding, status, and one active version.
- **Credential version** — opaque backend reference, state, and activation history.
- **Agent enrollment** — holder, audience, approved composition, issuer binding, and state.
- **Grant assignment** — verified issuer grant reference, effective scope, expiry and local revocation state.
- **Use request / audit event** — stable request identity, decision, actor and action bindings, and bounded outcome.

## Success Criteria

- **SC-001** — Three consecutive valid synthetic reads produce the expected typed result and exactly one traceable outbound request each.
- **SC-002** — Every denied scenario in the grant matrix produces zero secret reads and zero upstream requests.
- **SC-003** — The synthetic canary token is absent across agent results, operator metadata, logs and audit after success, upstream echo, error and timeout.
- **SC-004** — An operator independently enrolls, finds, grants, reviews, rotates, and revokes one credential. After failed rotation the old version continues to work, and after revocation subsequent requests are all denied.
- **SC-005** — Duplicate requests and induced interruption never produce a second dispatch for the same request ID. Each admitted request has a recorded terminal or unresolved outcome.
- **SC-006** — The intended broker identities and their Key Vault privileges are verified in the dedicated test environment before a real-account pilot.

## Assumptions and scope boundaries

Seed the first evaluation with disposable credentials and a synthetic authenticated `GET /v1/status` service. The destination and schema are configured by the operator. The pilot assumes one enrolled operator and a single broker instance. A production identity issuer, live account, deployment, regulated recovery, openMFA verification, browser autofill, passkeys, general password reveal, and signing are separate milestones.
