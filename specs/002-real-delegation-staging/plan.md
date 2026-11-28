# Implementation plan

The code leg uses TypeScript on the existing Node.js runtime and SQLite for durable state. Reuse the MVP admission transaction, exact-version custody adapter, operator routes, and audit. Add a separate GitHub workload verification profile and pin its repository, ref, environment, subject, workflow and execution SHAs. Bind the connector operation and destination to broker storage to prevent reuse of an enrollment database under another operation.

Build a narrow openWallet-owned QA authority adapter in the code leg for this integration. Store one root grant and its issue and revocation facts in a separate issuer database. The issuer signs an assertion and a bounded snapshot for the broker. Keep the issuer store separate from broker metadata. The broker persists a monotonic snapshot watermark and checks it again inside the transaction that admits a call or assigns a grant.

The wallet signer accepts the exact staging request from the same pinned workload with a distinct signer audience. Keep the issuer and signer behind separate service identity and key boundaries. Use a bounded Key Vault signing adapter with pinned key versions. A fixture-based end-to-end run precedes commissioning of the three processes and the approved private QA route.

The [Phase 2 OpenSpec design](../../openspec/changes/archive/2026-11-28-integrate-real-delegation-staging/design.md) governs the approved rollout, commissioning and evidence.

The [staging broker API contract](contracts/openpass-staging.openapi.yaml) specifies the single exercise request and its response. The issuer delivers a compact ES256 JWS with type `openpass-grant-snapshot+jwt`, signed revision and observation time, and either a single signed grant or a null active record. The broker checks its signature, binding and freshness, and commits the highest accepted revision with a digest of the active grant payload. Commissioning must provide authenticated delivery and atomically replace the broker's protected file.

The deterministic qualification composes the production broker configuration and HTTPS exercise route with fixture GitHub OIDC, isolated issuer and wallet keys, versioned custody, and the fixed upstream response. The operator enrollment probe contributes one custody read and one upstream request before exercise counters are measured. Check the separate service entry points, signer binding source, private snapshot delivery, and workflow in live commissioning.
