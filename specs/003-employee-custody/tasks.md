# Tasks · 003 Employee custody

## Setup and foundations
- [x] T001 Map acceptance and boundaries in specs/003-employee-custody/quickstart.md.
- [x] T002 Define protected key policy and disposable recovery tests in src/human-vault/company-keys.ts and tests/acceptance/employee-custody.test.ts.

## US1 · Save and access work
- [x] T003 [US1] Implement encrypted revisions, current grants and isolated Employee storage in src/human-vault/employee.ts and register tables in vault-backup.ts.
- [x] T004 [US1] Bind the directory and online session to /v1/employee in src/human-vault/server.ts and start.ts.

## US2 · Recover a selected revision
- [x] T005 [US2] Exercise role, reason, fresh proof, unavailable key and audit failures in tests/acceptance/employee-custody.test.ts.
- [x] T006 [US2] Gate inventory and selection of retained revisions in src/human-vault/employee.ts.

## US3 · Change custody
- [x] T007 [US3] Test direct and group transfers, stale state, interrupted batches and departure in tests/acceptance/employee-custody.test.ts.
- [x] T008 [US3] Implement atomic transfer and queue reconciliation in src/human-vault/employee.ts.

## Web and verification
- [x] T009 [US1] Add explicit selection and confirmed company save in src/human-vault/web/employee-page.mjs and vault-picker.mjs.
- [x] T010 [US2] Add audited recovery and attachment retrieval in src/human-vault/web/employee-page.mjs.
- [x] T011 [US3] Add transfer preview and confirmation in src/human-vault/web/employee-page.mjs.
- [x] T012 Validate the web flow with tests/browser/employee-custody.mjs, run regressions and record evidence in specs/003-employee-custody/quickstart.md.

## Dependencies

T002 precedes storage. US2 and US3 build on US1. Client qualification follows service tests.
