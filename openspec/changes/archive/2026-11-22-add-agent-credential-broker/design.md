## Context

The first openPass slice has one enrolled agent, one human operator, one tenant, and one upstream read. Existing openWallet contracts provide the grant vocabulary. Runtime proof and revocation verification require an adapter. openMFA's verifier and browser-based credential use are future work.

## Goals / Non-Goals

**Goals**

- Keep API tokens behind a fixed connector and managed secret store.
- Make grant evaluation, dispatch admission, rotation, and revocation observable and testable.
- Provide a small management surface for an operator.

**Non-goals**

- General-purpose password retrieval, browser autofill, human passkey custody, automatic issuer rotation, and live rollout.

## Decisions

- Use a dedicated Azure Key Vault and two service identities for connector reads and enrollment writes. Pin the exact secret version in app metadata. A broker with a defined trust boundary makes the initial pilot testable. User-held end-to-end encryption remains an alternative architecture.
- Use verified workload identity plus an issuer-verified openWallet grant. Fixed operation mapping narrows authority to the one supported read. A general-purpose HTTP relay carries a wider authority surface.
- Use a durable metadata and audit store for policy state and evidence. The operator sees opaque IDs and status. The model receives typed data and a request ID.
- Use the [Speckit plan](../../../../specs/001-agent-credential-broker/plan.md) for code leg structure and acceptance. Keep approval evidence and delegation checks distinct, following openSig's exact-operation design precedent.

## Risks / Trade-offs

- Broker compromise exposes the secrets its identity can read. Limit the backend scope and the permitted egress.
- A revoked grant can have an admitted call in flight. Record that boundary and stop admissions after revocation commits.
- A failed metadata update can leave a staged Key Vault version. Preserve the active pointer and record reconciliation work.
- An upstream response can reflect a secret. Enforce a finite response shape and sanitize failure outputs.

## Migration Plan

The baseline is a new repository. Establish the synthetic pilot, validate the Key Vault adapter with dedicated non-production material under separate operational approval, and enable an explicitly enrolled upstream account only after acceptance. Disable new admissions and reconcile the audit log before rollback.

## Open Questions

Pick the pilot workload issuer and isolated Key Vault environment during implementation preparation. Use the supplied synthetic fixture for reproducible development. Future openMFA and browser integration choices remain in [the brainstorm](../../../../ideation/brainstorm/openpass-overview.md).
