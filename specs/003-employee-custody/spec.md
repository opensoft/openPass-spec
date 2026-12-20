# Employee vaults and company custody

**Feature** `003-employee-custody` · [OpenSpec handoff](../../openspec/changes/add-organization-vault-custody/tasks.md)

## User Scenarios & Testing

### US1 · Employee (P1)
An employee explicitly chooses Employee in a configured Business. They confirm the owner and recovery notice, save a login with an optional file and later update it. Only that employee has ordinary access. A failed recovery binding leaves the previous revision intact. Access to Personal and a second company remains independent.

### US2 · Recovery (P1)
After a device is lost, an assigned Super Admin authenticates again and supplies an approved reason. They inventory company items, recover a selected retained revision and attachment or explicitly reveal that revision. A routine administrator, different company, stale proof or failed audit cannot authorize disclosure.

### US3 · Transfer and departure (P1)
An authorized administrator previews the exact recipient and resulting permissions, then transfers custody to an employee or active group without reading the password. Old access ends, valid independent grants survive, and a repeat produces one outcome. Removed users lose access even if transfer fails. Interrupted work stays available in a company queue.

## Requirements

- FR1. Preserve identity, immutable creator, company ownership, encrypted history and attachments across grants and transfers.
- FR2. Keep Employee online, recheck eligibility, and require a fresh key on each revision. Fail closed without company custody. Never fall back to Personal.
- FR3. Separate ordinary grants, privileged recovery and transfer. Require a fresh verified identity, reason and durable audit for privileged operations. Exclude secret values and keys from inventory, transfer and audit.
- FR4. Recheck recipients and versions at commit. Flag exposed items for credential rotation. Do not grant bulk export, recovery-policy changes or cross-company access.
- FR5. Protect Personal, standalone sign-in and openWallet passkey custody. Leave existing deployments unchanged unless configured.

## Success Criteria

Two businesses with the same subject cannot open one another's work. A removed employee's two revisions and attachment remain recoverable. One repeated transfer produces one change. Zero private values appear in inventory, transfer or audit. An unavailable key or audit sink produces zero new writes or releases.

## Assumptions

Use existing provider assurance, configured membership and organization groups. The scope covers company login records on the standalone web client. Existing Personal and shared records retain their original ownership. Browser fill across companies and platform certification require separate acceptance.
