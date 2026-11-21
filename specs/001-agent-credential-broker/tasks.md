# Tasks: Agent Credential Broker MVP

**Input**: [Specification](spec.md), [plan](plan.md), [data model](data-model.md), [contract](contracts/openpass.openapi.yaml), and [acceptance](quickstart.md)

## Format

Tasks marked `[P]` can run in parallel once their phase prerequisites are met. Paths beginning with `code/` are relative to the triad assembly. Stories use `[US1]`, `[US2]`, and `[US3]`.

## Phase 1 — Setup

- [X] T001 [S] Initialize the TypeScript project with a pinned supported Node.js runtime and typecheck/test entrypoints in `code/package.json` and `code/tsconfig.json`. — files: `package.json`, `package-lock.json`, `tsconfig.json`, `.node-version`, `.gitignore` — verify: `test -f package.json && test -f package-lock.json && test -f tsconfig.json && test -f .node-version && test -f .gitignore && npm test`
- [X] T002 [P] [S] Add disposable workload, operator, grant, custody, HTTPS status, and outage fixtures in `code/tests/fixtures/`. — files: `tests/fixtures/` — verify: `test -d tests/fixtures/ && npm test`
- [X] T003 [P] [S] Add an implementation guide and environment-variable names for synthetic mode in `code/README.md` and `code/.env.example`. Keep real identifiers and values outside the repository. — files: `README.md`, `.env.example` — verify: `test -f README.md && test -f .env.example && npm test`

## Phase 2 — Foundations

- [X] T004 [P] [O] Create tenant-scoped tables, constraints, and append-only audit records in `code/src/storage/migrations/001-pilot.sql` and `code/src/storage/audit.ts`. — files: `src/storage/migrations/001-pilot.sql`, `src/storage/store.ts`, `src/storage/audit.ts` — verify: `test -f src/storage/migrations/001-pilot.sql && test -f src/storage/store.ts && test -f src/storage/audit.ts && npm test`
- [X] T005 [P] [O] Implement independent operator, workload, and signed grant verification, including composition-to-enrollment and exact audience mappings, in `code/src/auth/`. — files: `src/auth/`, `tests/security/identity.test.ts` — verify: `test -d src/auth/ && test -f tests/security/identity.test.ts && npm test`
- [X] T006 [P] [O] Define versioned secret reader and writer interfaces, Azure Key Vault adapters, and failure mapping in `code/src/custody/`. — files: `src/custody/index.ts`, `src/custody/key-vault.ts`, `tests/contract/custody.test.ts` — verify: `test -f src/custody/index.ts && test -f src/custody/key-vault.ts && test -f tests/contract/custody.test.ts && npm test`
- [X] T007 [P] [O] Implement request ID generation, bounded schema parsing, problem codes, and logging projections in `code/src/api/http.ts` and `code/src/api/problems.ts`. — files: `src/api/http.ts`, `src/api/problems.ts` — verify: `test -f src/api/http.ts && test -f src/api/problems.ts && npm test`
- [X] T008 [O] Bind the tenant, one connector manifest, identity and store adapters in `code/src/server.ts`. Default to no operable upstream until configured. — files: `src/server.ts` — verify: `test -f src/server.ts && npm test`

## Phase 3 — US1 delegated API read

**Independent test**: Run SC-001 to SC-003 with seeded custody and grant metadata. Verify fixed destination, exact version and response shape, plus zero reads or network calls for failed authorization.

- [X] T009 [P] [US1] [O] Add grant, destination, source identity and expiry refusal tests in `code/tests/security/grant-admission.test.ts`. — files: `tests/security/grant-admission.test.ts` — verify: `test -f tests/security/grant-admission.test.ts && npm run typecheck`
- [X] T010 [P] [US1] [O] Add bounded response, header isolation, canary echo, redirects and timeout contract cases in `code/tests/contract/status-connector.test.ts`. — files: `tests/contract/status-connector.test.ts` — verify: `test -f tests/contract/status-connector.test.ts && npm run typecheck`
- [X] T011 [US1] [O] Implement exact-grant evaluation and transactional deduplication/admission in `code/src/policy/admit-use.ts` and `code/src/storage/uses.ts`. — files: `src/policy/admit-use.ts`, `src/storage/uses.ts` — verify: `test -f src/policy/admit-use.ts && test -f src/storage/uses.ts && npm test`
- [X] T012 [US1] [O] Implement the fixed status connector and output projection in `code/src/connector/status.ts`. — files: `src/connector/status.ts` — verify: `test -f src/connector/status.ts && npm test`
- [X] T013 [US1] [O] Wire the agent use endpoint, pinned-version retrieval, and terminal/unknown outcome handling in `code/src/api/agent-uses.ts`. — files: `src/api/agent-uses.ts` — verify: `test -f src/api/agent-uses.ts && npm test`

## Phase 4 — US2 small human vault

**Independent test**: Use the operator console to enroll one item, locate its metadata, assign the grant, and find its audit outcome. Verify role isolation and write-only input across all management responses.

- [X] T014 [P] [US2] [O] Add operator auth, cross-tenant denial, CSRF, write-only enrollment, and audit tests in `code/tests/security/operator-vault.test.ts`. — files: `tests/security/operator-vault.test.ts` — verify: `test -f tests/security/operator-vault.test.ts && npm run typecheck`
- [X] T015 [US2] [O] Implement masked enrollment, safe metadata pagination, grant assignment and audit queries in `code/src/api/operator-items.ts` and `code/src/api/operator-audit.ts`. — files: `src/api/operator-items.ts`, `src/api/operator-audit.ts` — verify: `test -f src/api/operator-items.ts && test -f src/api/operator-audit.ts && npm test`
- [X] T016 [US2] [S] Build the same-origin operator interface for enrollment, search, grant and audit history in `code/src/web/`. — files: `src/web/index.ts` — verify: `test -f src/web/index.ts && npm test`

## Phase 5 — US3 rotation and revocation

**Independent test**: Run SC-004 and SC-005. Verify old and new version assertions, concurrent activation, interruption, duplicate ID, and revocation admission boundaries.

- [X] T017 [P] [US3] [O] Add fault-controlled rotation, concurrency, interruption, disable and revocation cases in `code/tests/lifecycle/credential-lifecycle.test.ts`. — files: `tests/lifecycle/credential-lifecycle.test.ts` — verify: `test -f tests/lifecycle/credential-lifecycle.test.ts && npm run typecheck`
- [X] T018 [US3] [O] Implement staged validation, expected-version activation, and failed/pending reconciliation metadata in `code/src/custody/rotate.ts` and `code/src/storage/versions.ts`. — files: `src/custody/rotate.ts`, `src/storage/versions.ts` — verify: `test -f src/custody/rotate.ts && test -f src/storage/versions.ts && npm test`
- [X] T019 [US3] [O] Write grant revoke and item disable against admission's transaction boundary. Add the lifecycle routes in `code/src/policy/revoke.ts` and `code/src/api/operator-lifecycle.ts`. — files: `src/policy/revoke.ts`, `src/api/operator-lifecycle.ts` — verify: `test -f src/policy/revoke.ts && test -f src/api/operator-lifecycle.ts && npm test`
- [X] T020 [US3] [S] Add operator controls and receipts for rotation, disable, and revocation in `code/src/web/lifecycle.ts`. — files: `src/web/lifecycle.ts` — verify: `test -f src/web/lifecycle.ts && npm test`

## Phase 6 — Cross-cutting verification

- [X] T021 [P] [S] Document incident revoke, issuer-side retirement, recovery, and minimum Key Vault roles in `code/docs/pilot-operations.md`. — files: `docs/pilot-operations.md` — verify: `test -f docs/pilot-operations.md && npm test`
- [X] T022 [O] Add and independently run the whole synthetic workflow and canary scan in `code/tests/acceptance/pilot.test.ts`. Record exact commit, cases and outcomes in `spec/specs/001-agent-credential-broker/receipts/local-pilot.md`. — files: `tests/acceptance/pilot.test.ts` — verify: `test -f tests/acceptance/pilot.test.ts && npm test`
- [ ] T023 [O] Wire the configured Key Vault runtime and operator OIDC callback, run synthetic qualification, then verify SC-006 and the callback in the approved test environment. — files: `.env.example`, `README.md`, `docs/pilot-operations.md`, `src/runtime.ts`, `src/server.ts`, `src/auth/`, `src/api/operator-items.ts`, `src/custody/rotate.ts`, `src/storage/versions.ts`, `src/policy/admit-use.ts`, `tests/lifecycle/credential-lifecycle.test.ts`, `tests/fixtures/pilot.ts`, `tests/fixtures/oidc.ts`, `tests/fixtures/oidc-issuer.ts`, `tests/qualification/` — verify: `node --test tests/qualification/*.test.ts` and `node tests/qualification/run-pilot.ts`

## Dependencies & Execution Order

Setup precedes foundations. T004–T007 can run independently after setup, then T008 binds them. US1 follows the foundation. US2 can start against seeded fixtures, and its cross-story use inspection needs US1. US3 depends on stored versions and both working surfaces. Cross-cutting proof requires all three stories.

## Implementation Strategy

Make the fixed status read independently testable first. Add operator management next, then prove rotation and revocation. The pilot checkpoint is the complete synthetic workflow in T022. T023 governs the subsequent path to operational use. openMFA, browser autofill, and signing remain outside this feature.

## Codex execution mapping

GPT-6.2 Sol at high effort handles scoped setup, UI, and operations documentation. GPT-6.2 Astra handles security boundaries, cross-module integration, and independent acceptance. Preserve the named build tiers and route through these Codex models for this feature. Test-only definitions and cases can be checked for shape before their target implementation exists. Independent acceptance still runs the behavior after wiring.

## Local acceptance

[Local pilot receipt](receipts/local-pilot.md) records the accepted code
snapshot. [T023 qualification](qualification.md) passed synthetically. Its [receipt](receipts/key-vault-test.md) stays open until an approved environment verifies Key Vault and operator OIDC.
