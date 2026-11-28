# Agent Credential Broker Delta

## ADDED Requirements

### Requirement: Isolated single-account pilot

The pilot SHALL admit only the protected pinned pilot workflow and one authoritative openWallet grant and wallet binding. It SHALL perform only the fixed Metadata read on the approved repository using one dedicated installation restricted to Metadata read. It SHALL use separate pilot trust and separate exact-version read and write custody identities.

#### Scenario: An unauthorized execution context attempts a read
- **WHEN** the workload, issuer, wallet proof or deployment context fails the pilot binding
- **THEN** the broker refuses before a custody read or upstream dispatch

### Requirement: Pilot readiness and recoverability

The pilot SHALL prove private single-instance startup and restart, durable backup and restore, revocation replay, and reconciliation of admission, terminal and cloud custody evidence. It SHALL detect an audit delivery gap and verify recovery against the expected records.

#### Scenario: Operations restores an earlier backup
- **WHEN** admissions are closed and operations restores metadata and audit
- **THEN** operations verifies integrity, replays newer revocations, checks the authoritative grant and exact active custody version, and proves a revoked use is refused before reopening

### Requirement: Pilot authorization and stop

The pilot SHALL require upstream owner approval, an approved operating window, named stop authority, and security signoff. Closeout SHALL record the tested assembly revision, outcome, rotation and provider retirement evidence, and final reconciliation.

#### Scenario: The operator stops admissions
- **WHEN** the operator stops the pilot or a rollback criterion is met
- **THEN** the operator closes admissions, reconciles prior in-flight work, retires the grant and upstream access, and records the shutdown evidence
