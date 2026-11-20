# Acceptance Quickstart: Agent Credential Broker MVP

This is the acceptance runbook to implement with the feature. It describes a disposable test environment and expected results.

## Prepare fixtures

- Create a synthetic operator and one workload identity registered to a known composition. Use a signed local issuer and separate per-run audience-wallet proof keys. Sign each exact synthetic use request. Include missing proof and wrong wallet, correlation ID, and destination in the denied matrix.
- Start the HTTPS test upstream with a fixed `GET /v1/status`. Record outbound attempts and support valid, redirect, echo, timeout, and malformed cases. Keep the fixture loopback or isolated within the test network.
- Start openPass with an isolated metadata store and the fake versioned custody adapter for the deterministic suite. Configure the single connector and operator issuer.
- Register only one synthetic canary token. Capture tool responses, sanitized app logs and audit exports for the checks.

## Run and record

| Case | Action | Required evidence |
|---|---|---|
| SC-001 | Enroll and grant through the human vault. Read three times with unique request IDs. | Three typed outputs, three downstream calls, and three matching audit outcomes. |
| SC-002 | Run mismatched identity, tenant, composition, audience, scope, expiry, destination and revocation cases. | Zero secret reads and zero downstream calls across all denied agent requests. |
| SC-003 | Make the upstream echo the canary or send an unexpected result, redirect or timeout. | The tool receives a stable result or refusal. The token stays absent from human read responses, agent outputs, application logs and audit. |
| SC-004 | Search the item, inspect its use, reject a bad replacement, activate a good one, and revoke while a prior call is held. | Exact old/new version assertions, a visible earlier outcome, and zero new admissions once revoke commits. |
| SC-005 | Replay a request ID and interrupt after durable admission. Restart against the same metadata. | At most one outbound dispatch per ID, and the interrupted admission is visible for review. |
| SC-006 | Run an independently approved non-production Key Vault integration check with disposable data. | Correct read/write role separation, pinned-version behavior, sanitized diagnostics, and recovery readiness. |

Record the source commit, fixture versions, and elapsed results. Keep real tokens, tenant identifiers, and live upstream access outside development artifacts. The deterministic suite closes local acceptance. Run `node --test tests/qualification/*.test.ts` from the code worktree for the local T023 matrix. The [T023 runbook](qualification.md) governs Key Vault and OIDC environment checks before a live-account pilot.
