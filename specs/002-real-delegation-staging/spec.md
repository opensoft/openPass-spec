# Phase 2 real delegation in staging

**Approved baseline:** [openPass-spec PR #3](https://github.com/opensoft/openPass-spec/pull/3), draft head `37048eb22d8933111de02874f73ea3cbf9bccffc`. Brett Heap approved implementation on November 23, 2026.

The [OpenSpec delta](../../openspec/changes/archive/2026-11-28-integrate-real-delegation-staging/specs/agent-credential-broker/spec.md) defines behavior. One pinned GitHub Actions workload uses one authoritative QA issuer grant and an exact-request wallet proof to read the selected private repository. The broker returns only the request ID and a bounded status. The existing synthetic profile remains independently testable.

Before live QA, confirm the runtime security boundaries, selected App and runner, exact execution commit, and approved window. Brett dispatches from `main` and approves the live environment before the job starts. Treat the solo rehearsal as evidence for its credential-free environment.
