# Data Model: Agent Credential Broker MVP

## Records

| Record | Key and fields | Invariants |
|---|---|---|
| Tenant | `tenant_id`, state | One configured tenant. Every record includes tenant scope, including compound foreign keys where applicable. |
| Operator enrollment | Tenant, issuer, subject, role, state | One enrolled operator. Operator session is separate from workload identity. |
| Agent enrollment | Tenant, holder ID, issuer, workload subject, wallet reference, enrolled wallet key reference, composition ID, state | One active agent composition. Rotation of composition requires re-enrollment or reauthorization. |
| Connector binding | Tenant, connector ID, manifest revision, origin, method, path | Trusted configuration. The pilot has one immutable binding for `GET /v1/status`. An origin or operation change requires fresh grant authorization. |
| Credential item | Tenant, item ID, label, binding ID, active version ID, lifecycle state | One active version for an active item. Metadata can be searched and paginated by the operator. |
| Credential version | Tenant, item ID, version ID, opaque Key Vault version reference, state, timestamps | Version belongs to the item. Secret values live in Key Vault. Stored states are staged, write unconfirmed, failed, active, and retired. Validation runs while a version is staged. |
| Grant assignment | Tenant, assignment ID, verified issuer grant ID, enrolled holder, composition, item, operation, destination, audience, validity and status | Bindings are exact. Local revocation is terminal for the assignment. Credential rotation preserves grant scope only while item, connector, and operation are unchanged. |
| Use request | Tenant, request UUID, holder, assignment, item, operation, selected version, state, time | Unique tenant plus request UUID. The admission transaction records the authorization snapshot and prevents repeat dispatch. |
| Audit event | Tenant, event ID, request ID when available, actor, item ID, assignment ID, version ID when applicable, operation, transition, code, server time | Append-only application records. Never store credentials, grant bearer tokens, HTTP bodies, headers, URL credentials, or unsafe exception text. |

## Transitions

- **Item** — staged → active → disabled. An item becomes active after its first version validates. A disabled item cannot admit another use. A scoped first enrollment may retry the same staged item after confirmed validation failures. In-progress and unconfirmed writes block retry.
- **Grant** — active → revoked or expired. A changed composition or unverified issuer state causes refusal. Expiry derives from the verified grant and current time.
- **Version** — staged → active, failed, or write unconfirmed. A successful expected-version update retires the prior version. A failed, concurrent or interrupted attempt keeps the selected version intact. Preserve pending facts for reconciliation.
- **Use** — denied, or admitted → succeeded / failed / outcome unknown. The operator sees outcome unknown if an old admission has no terminal event after interruption. No automatic redispatch for that request ID.

## Transaction and recovery notes

Serialize local revocation and admission in the same database. Verify current state in the admission transaction, then release the lock before vault or upstream I/O. Revocation excludes later admissions. Calls admitted before revoke may complete. Terminal outcomes identify their admission for audit. Reconcile grant state against the current authorization source before restoring service from a metadata backup.

A failed or timed-out Key Vault write can leave a version whose state is uncertain. Record the unresolved outcome and correlate it with staging through the opaque version ID. Reconcile with narrowly scoped operator tooling. The broker only reads the approved version pointer.
