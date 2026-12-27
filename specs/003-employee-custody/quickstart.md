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
| Organization 16–17 | Personal ownership boundary and [two-store rollback](#two-store-rollback) under task 4.3 |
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

## Two-store rollback

Run `node --test --test-name-pattern="switching two services" tests/acceptance/employee-custody.test.ts` on [Employee commit 2e2fcf9](https://github.com/opensoft/openPass-code/commit/2e2fcf9a258a96459748ccd6a45bf3a95dd6d5f4). All seven Employee service cases passed locally. The rollback case uses one synthetic issuer, tenant and subject with two distinct loopback services, databases, Personal vaults and company keys. Each service has its own registered callback.

1. Create two Personal revisions on each service before enabling Employee. Compare each vault, key binding and revision history with its own baseline after enablement, rollback and re-enablement. The original passphrase opened both revisions at every checkpoint. Database triggers observed zero inserts, updates or deletes on the Personal vault, revision and attachment tables after setup.
2. Save two company revisions with attachments on each service. Remove the employee, preview a transfer and stop before confirmation. Disable support on both services, then enable them in reverse order. Each old administrator session was rejected. Each departed employee retained Personal access and could no longer unlock Employee.
3. Verify the original unassigned queue and rotation flag on each service. The administrator signed in again on each service and recovered both revisions and attachments. The stored history and earlier audit events were unchanged. Neither preview completed a transfer.

## Combined beta.2 checks

The [combined candidate](https://github.com/opensoft/openPass-code/commit/26e5618bd901eaa30dd41835127ef4ddd949103c) includes the Personal toolbar and the Employee web vault. TypeScript, 34 targeted Node tests including subtests, and nine browser and simulated-device cases passed locally. To reproduce the browser run, add `Personal toolbar|` at the beginning of the test name pattern above.

An additional local Chromium check used the same site in two Businesses and Personal. From the toolbar account menu, open Vaults, select Employee, unlock and confirm a unique login for each Business in turn. Return to Personal and unlock it separately. Neither company's title or username appeared in Personal search, inline suggestions or the fill picker. Selecting a Personal suggestion still required confirmation before filling the test form. This exercised isolation only. Employee autofill remains outside this web feature.

The [Employee job](https://github.com/opensoft/openPass-code/actions/runs/50738600512/job/156568380345) and [combined job](https://github.com/opensoft/openPass-code/actions/runs/50738695157/job/156568683892) both passed rollback and the Chromium save, recovery and transfer scenario. The [combined PR run](https://github.com/opensoft/openPass-code/actions/runs/50738707848) passed all five standard jobs. Its Node suite passed 159 tests and skipped the SSH case, which passed separately against a disposable loopback server.

The [full non-Apple workflow](https://github.com/opensoft/openPass-code/actions/runs/50738695157) passed all nine jobs on the same commit. Seven passed on the first attempt. After a browser launch timeout and a toolbar invocation failure, [Windows desktop](https://github.com/opensoft/openPass-code/actions/runs/50738695157/job/156576230442) and [Edge NVDA Autofill](https://github.com/opensoft/openPass-code/actions/runs/50738695157/job/156576231035) passed on rerun. Desktop recovery blocked a pending phone unlock and preserved revision 1 with openWallet absent and unreachable. Android coverage used builds, import checks and a simulated bridge. This run did not qualify physical devices.

The [Employee SonarCloud gate](https://sonarcloud.io/dashboard?id=opensoft_openPass-code&pullRequest=124) passed with no new issues. The [combined gate](https://sonarcloud.io/dashboard?id=opensoft_openPass-code&pullRequest=125) passed with eight warnings already reported for the Chromium toolbar. They concern status markup and JavaScript readability. SonarCloud reported zero new security hotspots and zero duplication. The coverage metric was 0% on new code. Use the linked run logs for test outcomes.

The code leg's `docs/employee-custody.md` describes configuration and the trusted service boundary. This slice covers standalone web Employee logins and their attachments. Cross-client and physical Family/Employee acceptance, including the deferred Samsung picker and timeout retest, plus final assembly closeout remain open in [OpenSpec](../../openspec/changes/add-organization-vault-custody/tasks.md). Later merged code [b00e88f](https://github.com/opensoft/openPass-code/commit/b00e88f8944bc9d5964555586609f8f945b2f1b6) covers cross-company Chromium save and fill with disposable companies; see the [native Chromium evidence](../../openspec/changes/add-organization-vault-custody/employee-acceptance.md#native-chromium-toolbar). Passkeys remain in openWallet. The tests excluded existing QA vaults, Apple platforms, store distribution and the live pilot.
