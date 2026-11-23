# Implementation Plan: Agent Credential Broker MVP

**Feature**: `001-agent-credential-broker`
**Date**: 2026-11-20
**Spec**: [spec.md](spec.md)
**Status**: Implemented and accepted in disposable QA

## Summary

Prove that one identified agent can use one operator-managed API credential for one configured read. openPass verifies the workload and its openWallet grant, admits the operation against current state, retrieves the pinned secret version from Azure Key Vault, and sends the request through a fixed connector. The operator can enroll an item, search metadata, see its grant and usage, rotate the version, and revoke use.

## Technical Context

| Area | Planned choice |
|---|---|
| Runtime | TypeScript on a supported Node.js LTS. Pin versions at implementation. |
| Service | A single-instance API and same-origin operator UI. Enroll the pilot operator through OIDC. Use a separate workload identity and audience for agent requests. |
| Secret store | Dedicated Azure Key Vault with RBAC. Use separate broker reader and enrollment writer managed identities. |
| Metadata | SQLite with transactions, a durable volume in the test environment, and one writer instance. |
| Upstream | Synthetic HTTPS `GET /v1/status` under a fixed manifest. Output is the finite states `ready` and `degraded`. |
| Tests | Unit and contract checks, fault-controlled lifecycle tests, and one independent end-to-end suite using disposable identities and credentials. |
| Scope | One tenant, one operator, one enrolled agent composition, one provider, one operation. |

## Constitution Check

The pilot design is reviewed against the assembly's draft project principles.

- **Explicit authority** — grant verification and local state checks run before a use is admitted. Tests cover mismatched identities, scope, freshness, and revocation.
- **Managed custody** — Key Vault holds credential values. Model-facing and operator read interfaces expose bounded metadata and results. Separate service identities minimize custody privileges.
- **Restricted operation** — one configured method, origin, path, credential header and result schema. The connector refuses redirects and streams only up to its response limit.
- **Durable evidence** — admission and revocation are serialized against the same state. Audit captures stable attribution and unresolved outcomes without secret fields.
- **Reproducible validation** — synthetic fixtures cover each required path. Azure connectivity and role checks are a separate test environment acceptance item.

## Project Structure

The assembly holds Spec Kit tooling and the two leg pins. The spec leg holds the [spec](spec.md), this plan, [research](research.md), [data model](data-model.md), [API contract](contracts/openpass.openapi.yaml), [quickstart](quickstart.md), and [tasks](tasks.md). The code leg will hold:

```text
code/
├── src/auth/          # operator session and workload / grant adapters
├── src/policy/        # scope, admission, and revocation decisions
├── src/custody/       # Key Vault read and write interfaces
├── src/connector/     # fixed status operation and output projection
├── src/storage/       # metadata, audit, and migrations
├── src/api/           # agent and operator HTTP interfaces
├── src/web/           # same-origin operator vault
└── tests/             # fixtures, contract, security, lifecycle, acceptance
```

## Execution and lifecycle

1. Authenticate the agent with an issuer-backed workload proof. The approved enrollment maps authenticated workload evidence to the openWallet holder and composition. Resolve and verify the assigned issuer grant. Verify proof of possession from the enrolled audience wallet over the broker audience, tenant, holder, wallet, composition, assignment, item, operation, destination, and request UUID. The pilot signs the exact claims using ES256 JWS with a lifetime of at most 60 seconds. The synthetic issuer supplies reproducible signed fixtures until a live identity integration is separately accepted.
2. In one metadata transaction, validate the current item, verified grant and active enrollment, reject duplicate request IDs, record admission, and capture the active version. Any earlier refusal records only sanitized categories. Admission is the boundary after which revocation may leave a call in flight.
3. Retrieve only the stored version. The connector sends the configured read using a bounded deadline, disabled redirects and retries, expected TLS origin, and scoped egress. It accepts the declared response shape and reconstructs the finite output. Error paths return stable categories.
4. Persist success, refusal, or failure evidence. A crash between admission and durable outcome leaves a visible unresolved state. The same request ID cannot dispatch again, including after restart.
5. Rotation stages a replacement from the authorized operator, validates it via the same fixed read, then compares and swaps the active pointer. A failed attempt preserves the current pointer. Mark retired versions for issuer-side retirement and use separate operator recovery for unfinished staging.

## Verification and rollout boundary

The first independent run uses the [synthetic quickstart](quickstart.md). An Azure integration gate subsequently verifies limited Key Vault roles, exact-version retrieval, diagnostics and recovery in a dedicated test environment. Before any real-account pilot, select the issuer and upstream owner, verify operational permissions, and document issuer-side retirement and rollback. The feature plan makes no environment changes.

## Landed implementation and acceptance

The MVP landed in the code leg at [`089418a`](https://github.com/opensoft/openPass-code/commit/089418a794865ab5bd6bb55185e2c0e443e1d6cd) and was pinned in assembly [`2735546`](https://github.com/opensoft/openPass/commit/2735546af213a0f28196cb27e5444f993eb7a6bc). All 23 Speckit tasks are complete. The [QA receipt](receipts/key-vault-test.md) records live Keycloak operator sign-in, authenticated non-operator refusal, and scoped Key Vault lifecycle checks against disposable fixtures. The final live audit correlation used code `7066284`. The landed code includes a subsequent vault refresh correction covered by the 59-test synthetic suite. Qualify the target environment separately before enabling a real account.

## Later integration seams

- **openMFA** — add an evidence adapter only when a policy requires fresh authentication. Bind evidence to the operator or workload, tenant, action, destination, request ID and expiry. Keep domain consent and authorization in openPass.
- **Browser autofill** — use a different connector type with explicit per-use approval and an origin- and session-bound trusted runtime. Define the protection and termination of cookies and browser sessions. Run separate browser acceptance against a synthetic site.
- **openSig** — reuse the approval-binding approach for future sensitive operations. Signing remains under openSig's domain controls.

## Complexity Tracking

Two service identities isolate secret read and write authority. The single-instance model allows one transactional admission and revocation boundary without requiring distributed coordination. Revisit both assumptions before broadening tenancy or throughput.
