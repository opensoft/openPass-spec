# Tasks

## 1. Pilot trust and release

- [ ] 1.1 Add a distinct pilot trust profile and pinned private workflow for the fixed Metadata read. Show that QA and pilot identities cannot cross profiles.
- [x] 1.2 Document protected startup, readiness, audit delivery and reconciliation, durable backup and restore, credential rotation, and stop procedures.
- [ ] 1.3 Land the qualified code and specification and pin the tested assembly revision.

## 2. Target qualification

- [ ] 2.1 Confirm network and Azure placement, runtime on-call and stop authority, security reviewer, upstream owner and scope. Commission dedicated private services and runner with admissions closed.
- [ ] 2.2 Prove real operator authorization, isolated workload and signing trust, exact-version custody with separate identities, constrained egress, and restart with durable state.
- [ ] 2.3 Verify admitted-to-terminal and custody audit correlation. Detect a controlled audit delivery gap and reconcile all expected events after recovery.
- [ ] 2.4 Perform backup, restore, revocation replay, rotation with provider retirement, and exercised stop. Obtain security signoff and live window approval.

## 3. Live pilot and closeout

- [ ] 3.1 During the approved window, admit the single Metadata-read operation and reconcile its exact version and terminal outcome.
- [ ] 3.2 Stop admissions, reconcile in-flight work, retire the token and grant, verify access removal, and record the durable pilot receipt and rollout decision.

## Dispatch qualification evidence

- The synthetic Phase 2 QA and Phase 3 pilot trust-isolation test passed on December 8, 2026. It verified workload and snapshot audience separation, rejection of mismatched environment and workflow claims, and signer audience enforcement. [Qualification test](https://github.com/opensoft/openPass-code/blob/b94b983eaa6ca6525bf0bc390976cb776cb5795b/tests/qualification/phase2.test.ts).
- The original public-repository workflow permitted only its pinned repository, the main branch, the configured dispatcher, and a first-attempt dispatch. The pilot runner group restricts access to that workflow on main and excludes public repositories. The current workflow repository is public, so the runner group is unavailable to it. [Pilot workflow](https://github.com/opensoft/openPass-code/blob/b94b983eaa6ca6525bf0bc390976cb776cb5795b/.github/workflows/phase3-pilot.yml) · [GitHub runner-group policy](https://docs.github.com/en/actions/how-tos/manage-runners/self-hosted-runners/manage-access).
- The pilot environment permits main and requires approval from the same account that the workflow allows to dispatch. Prevent self-review is enabled. A qualified private dispatch and approval path remains open before any live pilot run. [GitHub environment review rules](https://docs.github.com/en/actions/reference/workflows-and-actions/deployments-and-environments#required-reviewers).

### Private dispatch candidate

[Code PR #83](https://github.com/opensoft/openPass-code/pull/83) replaces the former public workflow with a [private dispatch template](https://github.com/opensoft/openPass-code/blob/cabc2a974090d662170250a7c61f886bbf1bbf61/infra/phase3-pilot-workflow.yml). It binds the exact private dispatch identity in both the broker and signer and pins the public code checkout separately.

The local rendered workflow passed actionlint. The signed workload fixture denied public and internal visibility and unapproved repository, owner, dispatcher, workflow, revision, runner, and attempt claims. An attempted use with public visibility produced zero custody reads and zero upstream requests. The separate signer rejected that visibility before using its signing key.

The integrated candidate passed hosted code tests after the Chrome 120 runner fix. The tests exercised QA and pilot trust separation, selected-repository Metadata access, rotation and recovery of the exact credential version, draining in-flight work and replaying the stop, and refusing public dispatch. The audit reconciliation fixture checked correlated broker and custody evidence and detected missing or inconsistent records. The code is merged and the template is ready for private environment qualification. [Integrated hosted tests](https://github.com/opensoft/openPass-code/actions/runs/48171834128/job/147851524486) · [Audit reconciliation](https://github.com/opensoft/openPass-code/pull/80) · [Rotation and recovery](https://github.com/opensoft/openPass-code/pull/81)

A read-only GitHub check after the code merge confirmed that the pilot runner group still lists the former public workflow on main and excludes public repositories. Its current environment has one required reviewer and blocks self-review. The private dispatch workflow and its actual reviewer and runner policy still require qualification.

Task 1.1 remains open until the reviewed workflow is installed in the approved private repository and verified against the actual Actions identity and runner configuration. The private repository, reviewer policy and runner-group access still need qualification. The live pilot still requires its own approval and admission window.

### Private dispatch verification

[Code PR #106](https://github.com/opensoft/openPass-code/pull/106) checks the protected workflow revision, reviewer policy, selected runner group and required configuration names through read-only queries. The [first hosted fixtures](https://github.com/opensoft/openPass-code/actions/runs/48337799020/job/148423545910) covered both approval models and rejected a public repository, mismatched pins, wider scope and missing configuration. The integrated tests also reject administrator bypass and a workflow that is inactive or outside the approved protected default branch.

Task 1.1 remains open until the private workflow, runner restrictions and real Actions identity are verified together. The selected repository was verified in the [December 12 scope check](#december-12-app-scope-and-dispatch-check). No live request was authorized by this rehearsal.

### December 11 dispatch preflight

A read-only GitHub check confirmed that the selected workflow path is absent
from the public code repository's default branch. The repository contains the
[installation template](https://github.com/opensoft/openPass-code/blob/46abe3c63088fa7d429b4d0c352603f2f4b21643/infra/phase3-pilot-workflow.yml).
The dedicated private dispatcher and its approval policy are still unqualified.
The pilot App reported only Metadata read and selected-repository access.
That API read did not identify the selected repository.

Nine private dispatch checks and four workflow checks passed locally using
synthetic inputs. The profile isolation, stop, replay and audit recovery
tests also passed. Tasks 1.1 and 2.1 remain open. No live dispatch occurred.

### December 12 App scope and dispatch check

On December 12, 2026, the GitHub installation page showed the Phase 3 App as installed with only Metadata read and one selected repository, **opensoft/openPass-spec**. The repository ID matched GitHub's repository record. The organization installation record confirmed selected access, the sole permission and an active installation. This verifies the upstream scope for task 2.1. No token was issued and no workflow ran during this check.

The [assembly](https://github.com/opensoft/openPass/commit/d17469544c9609ff1aebc7d01fd26c1c13f3d1c5) matched both pinned leg revisions and tree digests. Its [private dispatch template](https://github.com/opensoft/openPass-code/blob/97eccd68fc7bf282ec02c35db8afe734e3bef6db/infra/phase3-pilot-workflow.yml) matched the template in [the code candidate](https://github.com/opensoft/openPass-code/commit/25b0dcdce8c747d6f382e0a0730b8afcc8ed32c8). The candidate checker accepted a synthetic private dispatch with that assembly's code pin. It rejected public dispatch, a different workflow or code revision, administrator bypass and a sole reviewer barred from approving the run.

The initial check found the former public workflow still selected. A subsequent readback verified the manual workflow on protected main in a dedicated private repository. Its bytes matched the rendered assembly template. GitHub reported the expected immutable subject prefix, the approved dispatcher and required reviewer, a main-only deployment policy and disabled administrator bypass. The dedicated runner group selected only the private repository and its workflow on main.

Tasks 1.1 and 2.1 remain open. No runner was registered. The private environment still needs its broker and signer origins and the approved item and assignment identifiers. Verify the actual workload identity and private target before requesting live approval. No pilot workflow was dispatched.

### Interrupted admission recovery

Three focused Phase 3 qualification tests and TypeScript validation passed on Windows. The new test simulated an interruption by closing the temporary SQLite store after an exact-version synthetic custody read and before writing a broker terminal result. The reconciliation command reported the missing terminal outcome. On reopening the store, the broker recorded the result as unknown once, retained the admitted credential version, and rejected replay of the same request ID. Even with the matching custody record, reconciliation reported a conflict for the interrupted request and still reconciled the separate completed request. [Code PR #92](https://github.com/opensoft/openPass-code/pull/92) · [Pinned qualification test](https://github.com/opensoft/openPass-code/blob/d63627097a7699b2db8465291f4422d88c38a3d2/tests/qualification/phase3-audit-reconciliation.test.ts)

The combined Linux CI run for code revision `e232b7c7ed4f8ad47819dd555e105bf70c4c7665` passed the recovery test in its regular test suite and passed the Chrome 120 native toolbar step. The browser fixture checks that autofill is unavailable if Chrome loses focus and reopens the popup before performing any action. [Combined hosted job](https://github.com/opensoft/openPass-code/actions/runs/48226253735/job/148038579110)

The Phase 3 Python runner also passed four synthetic transport tests on Windows and in the hosted Linux client step. The success case requested the separate broker and signer audiences and passed the same request ID and assignment to the signer and broker. A timeout, broker refusal, mismatched success response, or redirect stopped the run after one broker attempt. The runner closed HTTP error responses, printed only the request ID and a generic failure message, and sent no broker request when the signer response was refused or malformed. Invalid runner environment inputs were rejected before any request. [Pinned runner test](https://github.com/opensoft/openPass-code/blob/9306a603b7b981f78c58e51fa5156222d5a3c4b6/tests/qualification/phase3-workflow.test.py) · [Hosted client step](https://github.com/opensoft/openPass-code/actions/runs/48244637762/job/148099961535)

### Keycloak operator authorization rehearsal

The hosted Chromium rehearsal used Keycloak 26.8.2 with a disposable ES256 realm on a separate loopback origin and the broker from assembly-pinned code `97eccd68fc7bf282ec02c35db8afe734e3bef6db`. Through the normal browser PKCE flow, signed identities with a mismatched subject or role received no broker session and made zero custody or upstream calls. The configured operator enrolled one synthetic Metadata credential. The broker wrote it through the mocked Key Vault writer, read back the exact version through the separate mocked reader, and made one GET to the fixed Metadata connector fixture.

Reopening the broker on the same SQLite store rejected the old session. A new sign-in saw the same opaque item and active version without another custody or upstream call. The same job also passed standalone vault recovery using the real Keycloak reset flow. [Hosted rehearsal](https://github.com/opensoft/openPass-code/actions/runs/48265086752/job/148168335638) · [Pinned fixture](https://github.com/opensoft/openPass-code/blob/081d9f6520aad405df76e841f67c41f5285a0aa8/tests/fixtures/keycloak-pilot-operator.mjs)

Task 2.2 still needs evidence from the deployed private target for the named operator, workload and signer trust, separate Azure custody identities, private egress, and durable restart.

### Audit delivery gap rehearsal

The read-only audit watch rehearsal used a consistent SQLite snapshot with a successful admission and terminal record. The custody projection initially withheld the exact-version read. The command reported the missing receipt at the delivery deadline, then reconciled the same request after the file received the matching record. The regression delivered the record with less than one polling interval left and verified reconciliation on the final poll. It rejected a changed reader scope and stayed incomplete when delivery never recovered. The broker snapshot stayed byte-identical. The focused Windows tests and the hosted Linux TypeScript and unit-test steps passed. [Code PR #96](https://github.com/opensoft/openPass-code/pull/96) · [Pinned rehearsal](https://github.com/opensoft/openPass-code/blob/5550aabea87d72ea0532f7e60d1366471c2c2a47/tests/qualification/phase3-audit-delivery-watch.test.ts) · [Hosted test job](https://github.com/opensoft/openPass-code/actions/runs/48263065848/job/148161531967)

Task 2.3 still needs the audit gap, recovery, independent custody query, and source-to-sink checkpoint from the approved private target.

### Backup, replay, and credential retirement rehearsal

The disposable Phase 3 run used the documented `sqlite3 -readonly` online backup command against a database with committed WAL data. The SQLite CLI returned `ok` for database integrity and no foreign key violations. The `sha256sum` receipt matched an independent Node SHA-256, and a fresh restore matched that digest and the expected active credential version.

The fixture rotated to a replacement, confirmed that subsequent broker use selected its exact custody version, and separately verified refusal of the retired upstream token and custody version. During the stop drill, the already-admitted request reached a recorded terminal result, and the next request was denied without reading custody or calling the upstream. The restored broker started behind a closed fixture route. After replaying the post-backup grant revoke and item disable, a qualification probe was denied with zero custody reads and upstream calls while the issuer still reported the grant active. Closeout revoked the issuer grant and verified refusal of the replacement token and its exact custody version. The upstream and Key Vault clients were synthetic. [Pinned rehearsal](https://github.com/opensoft/openPass-code/blob/34e6a813abe95d10ac837523a184dabf48e9a0cd/tests/qualification/phase2.test.ts) [Hosted Linux rehearsal](https://github.com/opensoft/openPass-code/actions/runs/48266256830/job/148172356911)

Task 2.4 still needs the deployed private target's backup and restore, revocation replay, retirement in GitHub and Azure Key Vault, and the exercised stop. Security signoff and approval for the live window remain open.

### Integrated pilot fixtures

[Candidate f5d2563](https://github.com/opensoft/openPass-code/tree/f5d2563f9fb51387d8345d038220c058b360aaf1/tests/qualification) passed nine private-dispatch readback fixtures, four runner fixtures and both audit tests locally. The audit watch held the approved window and request scope fixed across delayed delivery. A scope change failed verification. A second admission within the window prevented closeout. Restart preserved the interrupted admission as unknown and refused replay even when custody evidence arrived.

On December 12, the local candidate based on [25b0dcd](https://github.com/opensoft/openPass-code/commit/25b0dcdce8c747d6f382e0a0730b8afcc8ed32c8) passed the nine dispatch and four runner fixtures, QA and pilot audience isolation, and both audit checks. The loopback pilot verified version-specific custody and request binding, denied uses after grant loss and revocation without contacting the upstream, and correlated admission and completion in the redacted audit. No private runner was enrolled or dispatched.

These results cover simulated inputs only. Private enrollment, operator and signer trust, independent audit delivery, stop and restore, security signoff, the live window and actual retirement evidence remain open.
