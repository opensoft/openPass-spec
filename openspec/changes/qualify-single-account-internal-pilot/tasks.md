# Tasks

## 1. Pilot trust and release

- [ ] 1.1 Add a distinct pilot trust profile and pinned private workflow for the fixed Metadata read. Show that QA and pilot identities cannot cross profiles.
- [x] 1.2 Document protected startup, readiness, audit delivery and reconciliation, durable backup and restore, credential rotation, and stop procedures.
- [x] 1.3 Land the qualified code and specification and pin the tested assembly revision.

## 2. Target qualification

- [x] 2.1 Confirm network and Azure placement, runtime on-call and stop authority, security reviewer, upstream owner and scope. Commission dedicated private services and runner with admissions closed.
- [ ] 2.2 Prove real operator authorization, isolated workload and signing trust, exact-version custody with separate identities, constrained egress, and restart with durable state.
- [ ] 2.3 Verify admitted-to-terminal and custody audit correlation. Detect a controlled audit delivery gap and reconcile all expected events after recovery.
- [ ] 2.4 Perform backup, restore, revocation replay, rotation with provider retirement, and exercised stop. Obtain security signoff and live window approval.

## 3. Live pilot and closeout

- [ ] 3.1 During the approved window, admit the single Metadata-read operation and reconcile its exact version and terminal outcome.
- [ ] 3.2 Stop admissions, reconcile in-flight work, retire the token and grant, verify access removal, and record the durable pilot receipt and rollout decision.

## Source qualification for task 1.3

On December 12, 2026, [assembly #89](https://github.com/opensoft/openPass/pull/89)
pinned [code 4605b33](https://github.com/opensoft/openPass-code/commit/4605b339455ea1ea7ad230cea1208be9c4c5b581)
and [spec 30575fc](https://github.com/opensoft/openPass-spec/commit/30575fc7018566037222b6f297918ff1071545b0)
together at [1123483](https://github.com/opensoft/openPass/commit/11234833d60a4b2afd22204ca7d66d6d97dd6dc8).
The merged files in each repository matched the tested PR tree.
[Hosted pin validation](https://github.com/opensoft/openPass/actions/runs/49052384841/job/150884247534)
fetched both legs and checked both pins. A local check on the merged assembly
recomputed the two SHA-256 digests and verified the manifest and gitlinks.

The [code PR tests](https://github.com/opensoft/openPass-code/actions/runs/49041018681),
[expanded suite](https://github.com/opensoft/openPass-code/actions/runs/49041017846)
and [OpenSpec checks](https://github.com/opensoft/openPass-spec/actions/runs/49041025900)
passed. The expanded suite required one retry of the Edge popup job on unchanged code.
All three PR quality gates passed. A separate [assembly main analysis](https://github.com/opensoft/openPass/runs/150885232595)
was cancelled after merge.

The [merged code checks](https://github.com/opensoft/openPass-code/actions/runs/49052234703/job/150883773197)
passed the workflow client, dispatch readback and synthetic pilot steps.
The pinned source also passed four client and sixteen dispatch fixture tests locally.
These results cover the source only. The private workflow, real workload identity,
operational qualification and live approvals remain separate. No live pilot ran.

## Dispatch qualification evidence

### December 19 source and dispatch readback

**Tasks 1.1, 2.2 and 2.3 remain open.** On December 19, 2026 at 21:57 UTC,
GitHub's private workflow matched the rendered template for
[code 4605b33](https://github.com/opensoft/openPass-code/commit/4605b339455ea1ea7ad230cea1208be9c4c5b581).
The configuration check passed for the immutable subject, protected main,
manual review, disabled administrator bypass, four variable names and
runner restrictions. There were no registered pilot runners or manual runs.
The check did not establish the current binding values or credential lifetimes.

At 22:00 UTC each service had one ready pod with a separate service account.
The runner job was suspended with no active instance. Each service's completed
installer mounted the same immutable source package. Its bytes matched the
saved deployment archive. All 128 source files and both package manifests
matched [code 97eccd6](https://github.com/opensoft/openPass-code/commit/97eccd68fc7bf282ec02c35db8afe734e3bef6db)
after normalizing text line endings. This verifies the install input.
It does not attest the executing processes or prove durable restart.

The workload verifier matches both revisions. Two differences affect qualification.

- **Operator form.** The installed source predates the Firefox same-origin
  write fix in 4605b33. Qualify the corrected form on the approved private
  build before relying on browser enrollment or rotation.
- **Audit.** Use the separate reconciliation command from 4605b33 with
  its matching module and the approved operating window. The older module
  cannot prove a single admission across that window. The storage sources
  match. Require a real delivery gap, recovery and independent custody evidence.

No service, approval setting or runner changed. A real Actions identity,
security signoff and an approved window are still required.

### December 14 configuration and trust checks

A read-only GitHub check from 16:48:35 to 16:48:45 UTC verified
the private repository and protected main branch, the immutable subject
configuration, the active workflow and its rendered bytes, the designated
reviewer, disabled administrator bypass, the main-only deployment policy,
the four configuration names and the dedicated runner group's repository
and workflow restrictions. GitHub reported zero manual runs of this workflow.

The workflow still selects [code 4605b33](https://github.com/opensoft/openPass-code/commit/4605b339455ea1ea7ad230cea1208be9c4c5b581)
from [assembly 1123483](https://github.com/opensoft/openPass/commit/11234833d60a4b2afd22204ca7d66d6d97dd6dc8).
The workflow template, dispatch checker, workflow client and trust tests
are unchanged in [code 5f69f7a](https://github.com/opensoft/openPass-code/commit/5f69f7a92ad214128cf9840231eca9af8944918e).
The private pin was left in place.

A local copy of all 302 tracked files from the selected revision matched
their Git blob IDs. The code tree digest matched the assembly contract.
With locked dependencies, the 16 dispatch checks, four workflow-client
tests and 14 broker, isolation, audit and recovery tests all passed. The
separate synthetic broker exercise passed. The fixtures covered mutual
rejection of QA and pilot workload tokens, signer audience enforcement,
audit delivery gaps and replay after a stop.

Task 1.1 remains open for a real Actions identity. This readback did not
check live bindings, grant or token lifetime, runner availability, deployed
custody or ingress. No pilot was dispatched. The live window and security
signoff remain separate decisions.

### December 12 private target qualification

The following checks supersede the earlier dispatch setup notes. Workload admissions stayed closed. No pilot workflow ran.

**Placement and ownership (2.1).** The [recorded operating roles](design.md#decisions) cover the sponsor, on-call operator, security reviewer, upstream scope approver and stop authority. The broker, issuer and separate signer each had one ready replica and a distinct service account on the existing private West US QA cluster. All three used internal services. Public network access to the dedicated Key Vault was disabled. The GitHub App allowed only Metadata read on `opensoft/openPass-spec`.

The single-job runner used a separate namespace and node. A disposable registration reached the listening state in the dedicated private runner group. The placement and egress checks verified the private broker and signer routes and denied direct internet, cluster API, metadata, issuer and custody access. The runner ran without a mounted Kubernetes API token. The qualification registration was removed, the job was suspended and workload ingress was closed again.

The dispatch checker verified the protected workflow against the [assembly-pinned template](https://github.com/opensoft/openPass-code/blob/97eccd68fc7bf282ec02c35db8afe734e3bef6db/infra/phase3-pilot-workflow.yml). The operator independently matched all four environment values and the running signer's item, assignment, subject and commit pins. Manual review is required, the approved dispatcher can approve their own run, and administrator bypass is disabled. Task 1.1 still requires the real Actions identity.

**Operator and custody (2.2).** The dedicated operator completed the QA identity callback. The authenticated credential list returned 200. Anonymous requests to the list and audit endpoints returned 401. The first Firefox enrollment returned 403 before any write. That token was retired. A same-origin operator request with a fresh scoped token enrolled the item and the broker assigned the signed grant at revision 1. Missing and malformed workload credentials both returned 401. The two protected request records each reported zero custody reads and zero connector calls. Real workload and signer acceptance remain open.

A local browser regression reproduced the standard operator form's 403. With the local fix, the disposable issuer and vault completed enrollment, assignment, rotation, revocation and disablement in Firefox and Chromium. The browser sent only the origin as referrer for these same-origin writes. This check used synthetic credentials. The deployed operator UI still needs verification.

**Read-only target verification.** The local dispatch checker compared GitHub's immutable OIDC subject prefix with the approved repository and owner IDs. The running broker and signer matched the subject and both workflow commit pins. The four GitHub settings matched the two private service origins and the enrolled item and assignment. The protected workflow had zero runs and the dedicated group had zero registered runners.

The stronger preflight correctly refused the fixture when both remaining lifetimes fell below the pinned job timeout. After grant expiry, the operator view reported the assignment expired. The deployed verifier used a fresh, valid revision-1 feed and rejected the expired signed assertion with `grant_invalid`. The verification used an in-memory store. The broker recorded zero admissions. Expiry alone does not prove revocation or provider retirement. Fourteen dispatch fixtures and four pilot client fixtures passed locally, including CLI output checks for successful readback, token expiry and a mismatched item. A fresh eligible assignment and token are required before the live window.

**Local preflight format checks.** The protected-input check had accepted matching values that the pilot client would refuse. The local follow-up now compares the same origin and identifier cases against the client. It rejects noncanonical addresses, missing or invalid ports and invalid item or assignment identifiers before querying GitHub. All 28 conflicting cases now agree. Sixteen dispatch checks and four client checks passed. The stricter check still needs a new protected readback before a live run.

**Replacement after expiry (2.2 and 2.4).** The local December 12 pilot fixture rejected the expired assertion even though the issuer returned a freshly signed snapshot. The issuer refused a second issuance and a changed binding on its existing database. The broker refused a conflicting revision 1 and retained revision 2 with no active grant after revocation. A separately stored replacement with a fresh issuer signing key verified its new grant. Each verifier rejected the other fixture's feed, the original persisted revocation remained intact and both broker stores had zero uses. In a separate synthetic restore, the operator tried to assign the retired reference to the disabled item while the workload route stayed closed. The broker refused it, recorded the denial and persisted the signed feed's revision 2 with an empty digest. The one assignment remained revoked and the item stayed disabled. The custody and upstream request counters did not increase. The expanded local Node suite passed 133 tests with two platform skips. This rehearsal did not retire the deployed fixture, replace any live key or demonstrate provider retirement.

The Key Vault role readback found separate, single-object read and write assignments. The writer could set new versions. Neither assignment included the [secret attribute update operation](https://learn.microsoft.com/en-us/azure/role-based-access-control/permissions/security). No permissions changed. The earlier restart check retained the broker's durable claim and connector binding and verified SQLite integrity before enrollment. A restart with enrolled state remains unverified.

**Audit delivery (2.3).** Independent Azure diagnostics matched the enrollment interval to one successful write by the writer and a read of the exact stored version by the reader. Delivery lag was 125 and 161 seconds respectively. With the read withheld from the comparison after the ten-minute rehearsal threshold, the monitor reported the missing read. A new query matched both source events and advanced the ingestion checkpoint. Collection stayed enabled. This covered enrollment. A real workload admission, terminal event and matching provider read still need reconciliation. The on-call owner must agree on the live alert threshold.

**Recovery (2.4).** A protected online SQLite backup at audit sequence 3 passed integrity and foreign key checks. A separate restore on the durable volume matched the independent checksum, active version and signed issuer revision. No workload used the restored copy. The deployed stop, rotation, provider retirement and replay of post-backup revocations remain open, along with security signoff and an approved live window. Keep the runner suspended and admissions closed until the applicable checks and approvals are recorded.

**Local recovery rehearsal.** On December 12, a Windows candidate based on [code d5ee1b1](https://github.com/opensoft/openPass-code/commit/d5ee1b1e02251d9b8b8f58a577afbfc1b2fdd4ea) compared independent SQLite backups from before the stop, after the stop and after replay. The original broker drained an in-flight read. The restored broker replayed both operator actions with new event IDs. While the synthetic issuer still reported the grant active, the restored broker refused the use without a custody read or connector call.

The comparison rejected a wrong digest, reused or incomplete stop evidence, an active assignment on a disabled item, a changed provider version, a stale issuer observation, a different operator, an altered audit prefix and unknown or inconsistent use outcomes. TypeScript passed. The local Node suite reported 132 passes and two Linux-only skips for Git signing and SSH. These checks use disposable fixtures and leave deployed recovery and live approval open.

**Local replay integrity checks.** Matching use and audit records alone had allowed the wrong holder or a retired version to pass the stop comparison in two negative fixtures. The revised comparison reconstructs the successful credential activations and assignment in audit order. It now rejects those cases, admission at the grant expiry boundary, a missing assignment and a missing rotation. The original read admitted before the stop still completed afterward. The unchanged full Node suite ran outside the Windows sandbox after local OpenSSL and file-link restrictions interrupted the first attempt. This verifies the comparison tool with disposable records. A deployed stop and independent custody evidence remain required.

**Private recovery check before the stop.** The original backup still matched its protected digest. The copy matched at restore time. Reading the signed issuer feed later advanced the copy's observation time during the recorded validation interval. A separate read-only comparison found the same issuer authority, revision and grant digest. All other tables matched. The verifier rejected the still-active copy as stop evidence at audit sequence 3, with zero uses. The post-stop comparison requires a new independent journal and restored snapshot after the operator has replayed revocation and disablement.

### Earlier dispatch evidence

- The synthetic Phase 2 QA and Phase 3 pilot trust-isolation test passed on December 8, 2026. It verified workload and snapshot audience separation, rejection of mismatched environment and workflow claims, and signer audience enforcement. [Qualification test](https://github.com/opensoft/openPass-code/blob/b94b983eaa6ca6525bf0bc390976cb776cb5795b/tests/qualification/phase2.test.ts).
- The original public-repository workflow permitted only its pinned repository, the main branch, the configured dispatcher, and a first-attempt dispatch. The original group excluded public repositories, so the original public workflow could not use it. [Pilot workflow](https://github.com/opensoft/openPass-code/blob/b94b983eaa6ca6525bf0bc390976cb776cb5795b/.github/workflows/phase3-pilot.yml) · [GitHub runner-group policy](https://docs.github.com/en/actions/how-tos/manage-runners/self-hosted-runners/manage-access).
- The original environment required approval by its only dispatcher while preventing self-review. The private workflow now uses the approved manual review policy described above. [GitHub environment review rules](https://docs.github.com/en/actions/reference/workflows-and-actions/deployments-and-environments#required-reviewers).

### Private dispatch candidate

[Code PR #83](https://github.com/opensoft/openPass-code/pull/83) replaces the former public workflow with a [private dispatch template](https://github.com/opensoft/openPass-code/blob/cabc2a974090d662170250a7c61f886bbf1bbf61/infra/phase3-pilot-workflow.yml). It binds the exact private dispatch identity in both the broker and signer and pins the public code checkout separately.

The local rendered workflow passed actionlint. The signed workload fixture denied public and internal visibility and unapproved repository, owner, dispatcher, workflow, revision, runner, and attempt claims. An attempted use with public visibility produced zero custody reads and zero upstream requests. The separate signer rejected that visibility before using its signing key.

The integrated candidate passed hosted code tests after the Chrome 120 runner fix. The tests exercised QA and pilot trust separation, selected-repository Metadata access, rotation and recovery of the exact credential version, draining in-flight work and replaying the stop, and refusing public dispatch. The audit reconciliation fixture checked correlated broker and custody evidence and detected missing or inconsistent records. The code is merged and the template is ready for private environment qualification. [Integrated hosted tests](https://github.com/opensoft/openPass-code/actions/runs/48171834128/job/147851524486) · [Audit reconciliation](https://github.com/opensoft/openPass-code/pull/80) · [Rotation and recovery](https://github.com/opensoft/openPass-code/pull/81)

A read-only GitHub check after the code merge confirmed that the group still listed the former public workflow and excluded public repositories. The original review policy blocked self-review.

The later private dispatch check verified the installation and runner policy. The live pilot still requires its own approval and admission window.

### Private dispatch verification

[Code PR #106](https://github.com/opensoft/openPass-code/pull/106) checks the protected workflow revision, reviewer policy, selected runner group and required configuration names through read-only queries. The [first hosted fixtures](https://github.com/opensoft/openPass-code/actions/runs/48337799020/job/148423545910) covered both approval models and rejected a public repository, mismatched pins, wider scope and missing configuration. The integrated tests also reject administrator bypass and a workflow that is inactive or outside the approved protected default branch.

Task 1.1 remains open until the private workflow, runner restrictions and real Actions identity are verified together. The selected repository was verified in the [December 12 scope check](#december-12-app-scope-and-dispatch-check). No live request was authorized by this rehearsal.

### December 11 dispatch preflight

A read-only GitHub check confirmed that the selected workflow path is absent
from the public code repository's default branch. The repository contains the
[installation template](https://github.com/opensoft/openPass-code/blob/46abe3c63088fa7d429b4d0c352603f2f4b21643/infra/phase3-pilot-workflow.yml).
The dedicated private dispatcher and its approval policy were unqualified at that point.
The pilot App reported only Metadata read and selected-repository access.
That API read did not identify the selected repository.

Nine private dispatch checks and four workflow checks passed locally using
synthetic inputs. The profile isolation, stop, replay and audit recovery
tests also passed. Tasks 1.1 and 2.1 were open at that point. No live dispatch occurred.

### December 12 App scope and dispatch check

On December 12, 2026, the GitHub installation page showed the Phase 3 App as installed with only Metadata read and one selected repository, **opensoft/openPass-spec**. The repository ID matched GitHub's repository record. The organization installation record confirmed selected access, the sole permission and an active installation. This verifies the upstream scope for task 2.1. No token was issued and no workflow ran during this check.

The [assembly](https://github.com/opensoft/openPass/commit/d17469544c9609ff1aebc7d01fd26c1c13f3d1c5) matched both pinned leg revisions and tree digests. Its [private dispatch template](https://github.com/opensoft/openPass-code/blob/97eccd68fc7bf282ec02c35db8afe734e3bef6db/infra/phase3-pilot-workflow.yml) matched the template in [the code candidate](https://github.com/opensoft/openPass-code/commit/25b0dcdce8c747d6f382e0a0730b8afcc8ed32c8). The candidate checker accepted a synthetic private dispatch with that assembly's code pin. It rejected public dispatch, a different workflow or code revision, administrator bypass and a sole reviewer barred from approving the run.

The initial check found the former public workflow still selected. A subsequent readback verified the manual workflow on protected main in a dedicated private repository. Its bytes matched the rendered assembly template. GitHub reported the expected immutable subject prefix, the approved dispatcher and required reviewer, a main-only deployment policy and disabled administrator bypass. The dedicated runner group selected only the private repository and its workflow on main.

At this first check the private environment still lacked all four values and a registered runner. The later [target checks](#december-12-private-target-qualification) cover those prerequisites.

### Interrupted admission recovery

Three focused Phase 3 qualification tests and TypeScript validation passed on Windows. The new test simulated an interruption by closing the temporary SQLite store after an exact-version synthetic custody read and before writing a broker terminal result. The reconciliation command reported the missing terminal outcome. On reopening the store, the broker recorded the result as unknown once, retained the admitted credential version, and rejected replay of the same request ID. Even with the matching custody record, reconciliation reported a conflict for the interrupted request and still reconciled the separate completed request. [Code PR #92](https://github.com/opensoft/openPass-code/pull/92) · [Pinned qualification test](https://github.com/opensoft/openPass-code/blob/d63627097a7699b2db8465291f4422d88c38a3d2/tests/qualification/phase3-audit-reconciliation.test.ts)

The combined Linux CI run for code revision `e232b7c7ed4f8ad47819dd555e105bf70c4c7665` passed the recovery test in its regular test suite and passed the Chrome 120 native toolbar step. The browser fixture checks that autofill is unavailable if Chrome loses focus and reopens the popup before performing any action. [Combined hosted job](https://github.com/opensoft/openPass-code/actions/runs/48226253735/job/148038579110)

The Phase 3 Python runner also passed four synthetic transport tests on Windows and in the hosted Linux client step. The success case requested the separate broker and signer audiences and passed the same request ID and assignment to the signer and broker. A timeout, broker refusal, mismatched success response, or redirect stopped the run after one broker attempt. The runner closed HTTP error responses, printed only the request ID and a generic failure message, and sent no broker request when the signer response was refused or malformed. Invalid runner environment inputs were rejected before any request. [Pinned runner test](https://github.com/opensoft/openPass-code/blob/9306a603b7b981f78c58e51fa5156222d5a3c4b6/tests/qualification/phase3-workflow.test.py) · [Hosted client step](https://github.com/opensoft/openPass-code/actions/runs/48244637762/job/148099961535)

### Keycloak operator authorization rehearsal

The hosted Chromium rehearsal used Keycloak 26.8.2 with a disposable ES256 realm on a separate loopback origin and the broker from assembly-pinned code `97eccd68fc7bf282ec02c35db8afe734e3bef6db`. Through the normal browser PKCE flow, signed identities with a mismatched subject or role received no broker session and made zero custody or upstream calls. The configured operator enrolled one synthetic Metadata credential. The broker wrote it through the mocked Key Vault writer, read back the exact version through the separate mocked reader, and made one GET to the fixed Metadata connector fixture.

Reopening the broker on the same SQLite store rejected the old session. A new sign-in saw the same opaque item and active version without another custody or upstream call. The same job also passed standalone vault recovery using the real Keycloak reset flow. [Hosted rehearsal](https://github.com/opensoft/openPass-code/actions/runs/48265086752/job/148168335638) · [Pinned fixture](https://github.com/opensoft/openPass-code/blob/081d9f6520aad405df76e841f67c41f5285a0aa8/tests/fixtures/keycloak-pilot-operator.mjs)

At the end of this rehearsal, task 2.2 still needed evidence from the deployed private target for the named operator, workload and signer trust, separate Azure custody identities, private egress, and durable restart.

### Audit delivery gap rehearsal

The read-only audit watch rehearsal used a consistent SQLite snapshot with a successful admission and terminal record. The custody projection initially withheld the exact-version read. The command reported the missing receipt at the delivery deadline, then reconciled the same request after the file received the matching record. The regression delivered the record with less than one polling interval left and verified reconciliation on the final poll. It rejected a changed reader scope and stayed incomplete when delivery never recovered. The broker snapshot stayed byte-identical. The focused Windows tests and the hosted Linux TypeScript and unit-test steps passed. [Code PR #96](https://github.com/opensoft/openPass-code/pull/96) · [Pinned rehearsal](https://github.com/opensoft/openPass-code/blob/5550aabea87d72ea0532f7e60d1366471c2c2a47/tests/qualification/phase3-audit-delivery-watch.test.ts) · [Hosted test job](https://github.com/opensoft/openPass-code/actions/runs/48263065848/job/148161531967)

At the end of this rehearsal, task 2.3 still needed the audit gap, recovery, independent custody query, and source-to-sink checkpoint from the approved private target.

### Backup, replay, and credential retirement rehearsal

The disposable Phase 3 run used the documented `sqlite3 -readonly` online backup command against a database with committed WAL data. The SQLite CLI returned `ok` for database integrity and no foreign key violations. The `sha256sum` receipt matched an independent Node SHA-256, and a fresh restore matched that digest and the expected active credential version.

The fixture rotated to a replacement, confirmed that subsequent broker use selected its exact custody version, and separately verified refusal of the retired upstream token and custody version. During the stop drill, the already-admitted request reached a recorded terminal result, and the next request was denied without reading custody or calling the upstream. The restored broker started behind a closed fixture route. After replaying the post-backup grant revoke and item disable, a qualification probe was denied with zero custody reads and upstream calls while the issuer still reported the grant active. Closeout revoked the issuer grant and verified refusal of the replacement token and its exact custody version. The upstream and Key Vault clients were synthetic. [Pinned rehearsal](https://github.com/opensoft/openPass-code/blob/34e6a813abe95d10ac837523a184dabf48e9a0cd/tests/qualification/phase2.test.ts) [Hosted Linux rehearsal](https://github.com/opensoft/openPass-code/actions/runs/48266256830/job/148172356911)

At the end of this rehearsal, task 2.4 still needed the deployed private target's backup and restore, revocation replay, retirement in GitHub and Azure Key Vault, and the exercised stop. Security signoff and approval for the live window remain open.

### Integrated pilot fixtures

[Candidate f5d2563](https://github.com/opensoft/openPass-code/tree/f5d2563f9fb51387d8345d038220c058b360aaf1/tests/qualification) passed nine private-dispatch readback fixtures, four runner fixtures and both audit tests locally. The audit watch held the approved window and request scope fixed across delayed delivery. A scope change failed verification. A second admission within the window prevented closeout. Restart preserved the interrupted admission as unknown and refused replay even when custody evidence arrived.

On December 12, the local candidate based on [25b0dcd](https://github.com/opensoft/openPass-code/commit/25b0dcdce8c747d6f382e0a0730b8afcc8ed32c8) passed the nine dispatch and four runner fixtures, QA and pilot audience isolation, and both audit checks. The loopback pilot verified version-specific custody and request binding, denied uses after grant loss and revocation without contacting the upstream, and correlated admission and completion in the redacted audit. No private runner was enrolled or dispatched.

These results cover simulated inputs only. See the [target checks](#december-12-private-target-qualification) for deployed evidence and remaining approvals.

### Offline regression on the A03 candidate

On December 15, 2026, the [local A03 candidate](../expand-openpass-password-manager/parity-checklist.md#a03-trusted-device-acceptance) passed all 16 private dispatch readback fixtures, four pilot runner fixtures and six Phase 2 workflow fixtures. The Node suite verified audience isolation, expired fixture retirement, in-flight stop and replay, audit delivery gap recovery and delayed custody after restart. Only synthetic data and loopback services were used. The pilot remained closed. These results provide no deployed target evidence or live approval.

### December 18 private workflow and local regression

A read-only check confirmed a private repository with a protected main
branch. The installed workflow matched the current template byte for byte
with the previously selected [code pin](https://github.com/opensoft/openPass-code/commit/4605b339455ea1ea7ad230cea1208be9c4c5b581).
GitHub reported zero manual runs. The check covered the workflow and run
count only. No approval, runner, network or service settings changed.

The [December 18 code](https://github.com/opensoft/openPass-code/commit/5b623b2697f8c5dccca409cc67e2a34dcb1d045d)
passed 16 dispatch checks, four workflow client tests and ten local
broker and audit tests. Synthetic QA and pilot identities stayed separate.
The tests covered expiry, an in-flight stop, replay, a delivery gap and
delayed custody after a simulated restart. The pilot remains closed.
Task 1.1 still requires the real Actions identity. Deployment evidence,
security signoff and window approval remain outstanding.
