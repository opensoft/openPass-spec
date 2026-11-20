# Local synthetic pilot acceptance

**Code commit** `52c1a3bcffca60dc2c93009d9e096885c1b40264`
**Code tree** `fadcf87811fedf35b49a618ccd04b2d9a2234457`
**Branch** `001-agent-credential-broker`
**Date** 2026-11-20
**Result** Local synthetic acceptance passed for SC-001 through SC-005.

Node.js 24.21.0 and npm 11.19.0 ran `npm run typecheck` and `npm test`
against the clean code commit. All 22 tests passed with zero failures,
skips or cancellations. The one read-only upstream ran over loopback HTTPS.
The Key Vault adapter called two injected clients with disposable values.

| Case | Evidence |
|---|---|
| SC-001 | Three authorized reads returned the typed status and matching audit IDs. Each dispatched exactly one fixed GET. |
| SC-002 | Invalid identities, exact-request proofs, mismatched bindings and unavailable or revoked grants caused zero secret reads and zero connector calls. |
| SC-003 | Redirect, echo, malformed-body and timeout responses produced bounded errors. No fixture token entered captured API responses, the SQLite store or its WAL. |
| SC-004 | Operator enrollment, search, tracked use, failed rotation, atomic successful rotation, concurrent rotate, disable and revoke passed. Revocation prevented later admission while a held pre-existing call completed. |
| SC-005 | Replay produced no duplicate dispatch. A killed process left a durable admission that reopened as unknown and remained non-replayable. |

An Astra review of the HTTP, admission, and lifecycle changes identified five
issues. Astra rechecked the fixes and independently passed typecheck and all
22 tests before commit. On the clean exact commit, a separate Sol browser
run passed the complete operator workflow in Chromium headless shell 1248
via bench Playwright. It included session refusal and access, enrollment,
literal label rendering, search, assignment, one agent use and its linked
audit, failed and successful rotation, revocation, disable, and a 390 px
viewport. Masked fields cleared, no fixture token appeared in rendered
content, and no page exceptions were observed.

The session came from a synthetic nonce-bound operator assertion. Real
issuer integration and [Key Vault qualification](key-vault-test.md) remain
separate. This run made no live Azure calls and used no real credentials.
