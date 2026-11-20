# Tasks: Agent Credential Broker MVP

**Input**: [Specification](spec.md), [plan](plan.md), [data model](data-model.md), [contract](contracts/openpass.openapi.yaml), and [acceptance](quickstart.md)

## Format

Tasks marked `[P]` can run in parallel once their phase prerequisites are met. Paths beginning with `code/` are relative to the triad assembly. Stories use `[US1]`, `[US2]`, and `[US3]`.

## Phase 1 — Setup

- [ ] T001 Initialize the TypeScript project with a pinned supported Node.js runtime and typecheck/test entrypoints in `code/package.json` and `code/tsconfig.json`.
- [ ] T002 [P] Add disposable workload, operator, grant, custody, HTTPS status, and outage fixtures in `code/tests/fixtures/`.
- [ ] T003 [P] Add an implementation guide and environment-variable names for synthetic mode in `code/README.md` and `code/.env.example`. Keep real identifiers and values outside the repository.

## Phase 2 — Foundations

- [ ] T004 [P] Create tenant-scoped tables, constraints, and append-only audit records in `code/src/storage/migrations/001-pilot.sql` and `code/src/storage/audit.ts`.
- [ ] T005 [P] Implement independent operator, workload, and signed grant verification, including composition-to-enrollment and exact audience mappings, in `code/src/auth/`.
- [ ] T006 [P] Define versioned secret reader and writer interfaces, Azure Key Vault adapters, and failure mapping in `code/src/custody/`.
- [ ] T007 [P] Implement request ID generation, bounded schema parsing, problem codes, and logging projections in `code/src/api/http.ts` and `code/src/api/problems.ts`.
- [ ] T008 Bind the tenant, one connector manifest, identity and store adapters in `code/src/server.ts`. Default to no operable upstream until configured.

## Phase 3 — US1 delegated API read

**Independent test**: Run SC-001 to SC-003 with seeded custody and grant metadata. Verify fixed destination, exact version and response shape, plus zero reads or network calls for failed authorization.

- [ ] T009 [P] [US1] Add grant, destination, source identity and expiry refusal tests in `code/tests/security/grant-admission.test.ts`.
- [ ] T010 [P] [US1] Add bounded response, header isolation, canary echo, redirects and timeout contract cases in `code/tests/contract/status-connector.test.ts`.
- [ ] T011 [US1] Implement exact-grant evaluation and transactional deduplication/admission in `code/src/policy/admit-use.ts` and `code/src/storage/uses.ts`.
- [ ] T012 [US1] Implement the fixed status connector and output projection in `code/src/connector/status.ts`.
- [ ] T013 [US1] Wire the agent use endpoint, pinned-version retrieval, and terminal/unknown outcome handling in `code/src/api/agent-uses.ts`.

## Phase 4 — US2 small human vault

**Independent test**: Use the operator console to enroll one item, locate its metadata, assign the grant, and find its audit outcome. Verify role isolation and write-only input across all management responses.

- [ ] T014 [P] [US2] Add operator auth, cross-tenant denial, CSRF, write-only enrollment, and audit tests in `code/tests/security/operator-vault.test.ts`.
- [ ] T015 [US2] Implement masked enrollment, safe metadata pagination, grant assignment and audit queries in `code/src/api/operator-items.ts` and `code/src/api/operator-audit.ts`.
- [ ] T016 [US2] Build the same-origin operator interface for enrollment, search, grant and audit history in `code/src/web/`.

## Phase 5 — US3 rotation and revocation

**Independent test**: Run SC-004 and SC-005. Verify old and new version assertions, concurrent activation, interruption, duplicate ID, and revocation admission boundaries.

- [ ] T017 [P] [US3] Add fault-controlled rotation, concurrency, interruption, disable and revocation cases in `code/tests/lifecycle/credential-lifecycle.test.ts`.
- [ ] T018 [US3] Implement staged validation, expected-version activation, and failed/pending reconciliation metadata in `code/src/custody/rotate.ts` and `code/src/storage/versions.ts`.
- [ ] T019 [US3] Write grant revoke and item disable against admission's transaction boundary. Add the lifecycle routes in `code/src/policy/revoke.ts` and `code/src/api/operator-lifecycle.ts`.
- [ ] T020 [US3] Add operator controls and receipts for rotation, disable, and revocation in `code/src/web/lifecycle.ts`.

## Phase 6 — Cross-cutting verification

- [ ] T021 [P] Document incident revoke, issuer-side retirement, recovery, and minimum Key Vault roles in `code/docs/pilot-operations.md`.
- [ ] T022 Add and independently run the whole synthetic workflow and canary scan in `code/tests/acceptance/pilot.test.ts`. Record exact commit, cases and outcomes in `spec/specs/001-agent-credential-broker/receipts/local-pilot.md`.
- [ ] T023 Document the separate authorized Key Vault qualification in `spec/specs/001-agent-credential-broker/receipts/key-vault-test.md`. Close it only after observing SC-006 in the dedicated test environment.

## Dependencies & Execution Order

Setup precedes foundations. T004–T007 can run independently after setup, then T008 binds them. US1 follows the foundation. US2 can start against seeded fixtures, and its cross-story use inspection needs US1. US3 depends on stored versions and both working surfaces. Cross-cutting proof requires all three stories.

## Implementation Strategy

Make the fixed status read independently testable first. Add operator management next, then prove rotation and revocation. The pilot checkpoint is the complete synthetic workflow in T022. T023 governs the subsequent path to operational use. openMFA, browser autofill, and signing remain outside this feature.
