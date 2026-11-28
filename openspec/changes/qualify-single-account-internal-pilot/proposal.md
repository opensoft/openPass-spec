# Proposal

## Why

Phase 2 proved one real workload and one fixed GitHub Metadata read in temporary QA. The internal pilot needs separate trust, durable custody and audit, and observed recovery and shutdown on the intended host.

## What Changes

- Add an isolated trust profile for the same read on one approved GitHub App installation limited to `opensoft/openPass-spec`.
- Qualify one private broker instance, separate custody identities, and protected durable state.
- Require audit delivery and recovery, restore with revocation replay, rotation with provider retirement, and a witnessed stop before closing the pilot.

## Capabilities

### New Capabilities

### Modified Capabilities

- `agent-credential-broker` gains a single-account pilot profile and operating acceptance criteria.

## Impact

The code leg carries the pilot profile and qualification runbook. Azure hosts the private broker, signing services, storage and custody paths. GitHub supplies the protected workload and the repository-scoped App installation. The assembly pins the actual released legs and the closeout receipt records the pilot result.
