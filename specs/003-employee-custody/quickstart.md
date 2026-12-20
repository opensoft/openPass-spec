# Verify locally

Run npm ci, npm run typecheck, node --test tests/acceptance/employee-custody.test.ts and npm test from the code leg. Use only disposable companies and keys. Validate the spec leg with openspec validate --all --strict.

## Scenario map

| OpenSpec scenarios in document order | Acceptance owner |
| --- | --- |
| Organization 1–2 | Existing account, provider and directory tests plus Employee visibility |
| Organization 3–5 | Existing Personal boundary, family and sponsorship tests. Full household qualification remains separate |
| Organization 6–7 | US1 creation and unavailable recovery key |
| Organization 8–9 | US3 grants, recipient preview and transfer |
| Organization 10–11 | US2 scoped recovery, proof and audit failure |
| Organization 12–13 | US3 departure, queue and interrupted retries |
| Organization 14–15 | Web picker and company save. Remaining clients require task 4.1 |
| Organization 16–17 | Personal ownership boundary and disposable legacy-store checks. Rollback remains task 4.3 |
| Chromium 1–5 | Extension owner, task 4.2 before cross-company browser writes or fill |

## Local acceptance record

Code leg commit `6e67ef8dec99b06f357feebca46ce8ff936114fc` on `003-employee-custody`. All checks used disposable data, local HTTPS identity and vault services, and temporary company keys. No existing QA service participated.

- `npm run typecheck` passed. The full `npm test` run passed 158 tests with zero failures and one optional skip. The separate SSH loopback fixture required interactive sudo, so it remains unverified here.
- `tests/acceptance/employee-custody.test.ts` passed all six tests. They cover fresh provider proof, missing key or audit, company and revision binding, old keys, an unshared item and attachment, independent group grants, account suspension, departure, administrator replacement and transfer retries. A repeated successful operation produced one transfer event. Revoking one Business left the other membership and a separately encrypted Personal login intact. Disabling Employee support kept the departed membership hidden. The replacement administrator recovered the work after removal of the original employee account.
- The eight targeted Chromium and simulated-device cases passed. In `tests/browser/employee-custody.mjs`, separate employee, Super Admin and recipient sessions exercised cancelled and confirmed saves, a two-item transfer with one changed revision, explicit recovery, a locked company switch and offline lock. The transfer UI withheld the password. Only the reviewed, unchanged item moved. The recipient could open it and the former custodian lost access.
- Reproduce the browser selection from the code leg after installing its Playwright Chromium build and required system libraries.

```sh
node --test --test-concurrency=1 \
  --test-name-pattern="Employee selection|Personal organization menu|Android device unlock stays separate|applies organization policy changes|vault picker" \
  tests/browser/employee-custody.mjs tests/browser/trusted-devices.mjs \
  tests/browser/vault-sign-out.mjs tests/browser/standalone-accessibility.mjs
```

The code leg's `docs/employee-custody.md` describes configuration and the trusted service boundary. This slice covers standalone web Employee logins and their attachments. Family qualification, cross-client and extension tests, full two-store rollback, hosted evidence and assembly pins remain open in [OpenSpec](../../openspec/changes/add-organization-vault-custody/tasks.md). No passkey custody moved from openWallet.
