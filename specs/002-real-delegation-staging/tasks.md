# Phase 2 implementation tasks

- [x] T001 [O] Add the fixed GitHub metadata connector and pin connector operation and destination at the broker. — files: `src/connector/`, `src/api/`, `src/server.ts`, `src/storage/store.ts`, `tests/qualification/phase2.test.ts` — verify: `npm run typecheck && node --test tests/qualification/phase2.test.ts`
- [x] T002 [O] Verify the pinned GitHub workload with a separate RS256 trust policy and integrate the broker's signed snapshot and durable watermark. — files: `src/auth/`, `src/staging/`, `src/runtime.ts`, `src/server.ts`, `src/api/`, `src/storage/`, `src/policy/`, `tests/qualification/phase2.test.ts` — verify: `npm run typecheck && npm test`
- [x] T003 [O] Implement the QA issuer, exact-request wallet signing, and pinned Key Vault signing adapter. — files: `src/staging/`, `tests/qualification/phase2.test.ts` — verify: `node --test tests/qualification/phase2.test.ts`
- [x] T004 [O] Run the configured staging broker against fixture issuance, proof, custody and upstream, including revocation and restart. — files: `tests/qualification/phase2.test.ts` — verify: `npm test`
- [x] T005 [O] Commission separate runtime identities and restricted service entry points, pin the private workflow, and capture attended QA evidence. — files: `src/staging/`, `.github/workflows/`, `docs/` — verify: `test -s docs/phase2-live-qa-receipt.md`

## Local qualification

Code commit `6e7ecfb07c88f7245248a6a15d6d5f9eb6a04247` passed `npm run typecheck` and all 63 tests in `cloud-bench` on November 23, 2026. The suite ran with Node 24.22.3 and npm 11.19.0. The staging fixture exercised the configured HTTPS broker, distinct signer and broker audiences, separate ES256 trust keys, exact custody version, fixed metadata projection, denial counters and revocation rollback refusal after restart. The legacy schema and synthetic runtime tests also passed. T005 tracks live service entry points, infrastructure and attended acceptance.
[Live QA acceptance and teardown receipt](https://github.com/opensoft/openPass-code/blob/98a54e640a9967b3b365011a00dab2d10b16915a/docs/phase2-live-qa-receipt.md)
