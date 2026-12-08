# Design

## Context

The Phase 2 broker, issuer, signer and Actions workflow are bound to a QA-only environment, audiences and workflow path. Those resources were retired. The same fixed GitHub Metadata operation can serve the pilot under newly commissioned trust and a fresh repository-scoped installation.

## Goals / Non-Goals

**Goals.** One account, one protected workflow, one assignment, and one active broker. Qualify recoverability and operational control on the target before enabling the pilot.

**Non-goals.** Additional repositories, permissions, arbitrary upstream targets, multi-tenant service, multiple broker replicas, or general availability.

## Decisions

- A dedicated `openpass-phase3-pilot` Actions environment, immutable repository and subject claims, distinct broker and signer audiences, and a dedicated grant issuer isolate the pilot. The broker uses the same fixed connector and requires the signed HTTPS mutual-TLS feed. Use separate signing keys and sign-only identities.
- Enroll one approved private Opensoft dispatch repository. The protected workflow on its `main` branch checks out the assembly-tested code SHA from the public code repository. The broker and signer bind the same immutable dispatch subject and workflow and execution revisions, private repository visibility, the approved dispatcher account ID, the first attempt, and the self-hosted runner. The Metadata installation remains scoped to the separately approved `opensoft/openPass-spec` target. Verify the environment reviewer and runner-group restrictions before qualifying the target.
- Use the dedicated rg-opensoft-openpass-pilot resource group in the Opensoft platform QA subscription in West US. Run the broker as a single Linux service on durable encrypted storage, with private ingress through the approved operator and workload routes. Use separate hosts or managed identity isolation for issuer and signer, no public ingress, controlled outbound routes, separate exact-version read and write identities, and a protected destination for backup and audit.
- Keep the runner and operator paths closed until identity, custody, readiness, and recovery are proved with a disposable fixture. Use the operator controls to revoke the assignment and disable the item, the issuer to revoke the root grant, and the provider to retire the token. Keep the workload route closed throughout restore and until the restored state and provider-side retirement are verified.
- Brett Heap is the sponsor, runtime on-call, security reviewer, upstream scope approver, and stop authority. Record his approval for the live window after target qualification. Correlate broker and provider records independently of the workload report. Pin the exact tested source and record the provider scope, terminal outcomes and closeout. Keep all credential material and raw protected logs outside Git.

## Risks / Trade-offs

- A single instance causes an outage during maintenance. Verify bounded recovery on the target and preserve the one-writer invariant.
- Delivery delay can make custody events temporarily absent. Withhold acceptance until the ingestion monitor detects a gap and the expected events are matched after recovery.
- Restoring an older SQLite file can revive a locally revoked assignment. Retain an external revocation record and keep ingress closed until replay and active-version reconciliation pass.
