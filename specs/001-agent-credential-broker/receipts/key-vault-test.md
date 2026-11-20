# T023 Key Vault and OIDC qualification receipt

**Status** Prepared. Open for SC-006 and the operator OIDC checks.
**Procedure** [T023 runbook](../qualification.md)
**Baseline** `52c1a3bcffca60dc2c93009d9e096885c1b40264`

The [local synthetic receipt](local-pilot.md) records 22 passing tests,
typecheck, and the browser vault flow. That run injected Key Vault clients
and supplied a session via the test assertion seam. The baseline contains
no browser OIDC callback. No Azure tenant or live issuer was contacted to
prepare this receipt.

## Evidence to attach during qualification

- Tested code and harness commits, runtime version, protected configuration
  revision, approved environment alias, reviewer, and UTC window.
- For each row, expected and observed result, elapsed time, safe evidence
  reference, and any required follow-up. Leave unavailable rows pending or
  blocked and record the reason.
- Only aliases, statuses, sanitized diagnostic categories, and comparison
  results belong here. Keep environment identifiers, raw diagnostics and
  credentials in the applicable protected system.

| Cases | Status | Current evidence |
|---|---|---|
| KV-01 through KV-06 | Pending | Local injected-client tests cover the adapter contract and exact-version behavior. Live identity, role, network, diagnostics and recovery checks are outstanding. |
| OIDC-01 through OIDC-04 | Pending | Local tests cover signed operator assertions, expiry and nonce checking, and protected vault routes. The callback, provider integration and true browser sign-in are outstanding. |

The current preparation does not close T023.
