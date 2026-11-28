## Context

The [landed openPass code](https://github.com/opensoft/openPass-code/tree/001ae807560a0283220ff7e64ac13e06d9b971fe) verifies four independent ES256 trust roles. It reads grants from a protected local snapshot and uses one fixed `GET /v1/status` connector. The [MVP QA receipt](../../../../specs/001-agent-credential-broker/receipts/key-vault-test.md) covers live Keycloak operator sign-in and Key Vault custody with fixture delegation. This design keeps those boundaries and replaces the fixture inputs in a separate QA profile.

## Goals / Non-Goals

**Goals**

- Prove that one approved workflow can exercise one operator-assigned openWallet grant for one real repository metadata read.
- Keep issuer authority, workload identity, wallet possession, broker admission, and the upstream credential independently attributable.
- Measure issuer revocation reach and prove the distinction from local revocation at commit. Preserve the existing transaction and audit semantics.

**Non-Goals**

- Persistent internal rollout, a second workload or upstream, arbitrary URLs, GitHub writes or repository contents, automated token renewal, general-purpose wallet signing, or production account onboarding.
- Changing the Keycloak human operator protocol, the neutral wallet contract, or the semantics of the existing synthetic profile.

## Decisions

### GitHub Actions OIDC for one approved workflow

Propose `opensoft/openPass-code/.github/workflows/phase2-staging.yml`, manual dispatch from protected `main`, and protected environment `openpass-phase2-qa`. Run the job on an approved ephemeral self-hosted runner with private HTTPS access to QA. The existing hosted test workflow serves a separate purpose. Scope the runner group to this repository and the staging job. Run it separately from the broker and issuer with only the permissions to request job OIDC tokens and invoke the approved staging endpoints.

Use the broker-only audience `urn:openpass:opensoft:qa:github-actions`. Enroll the exact issuer-provided subject after observing an approved run. Verify the GitHub OIDC issuer, exact audience, verified time claims, repository owner ID `638385`, code repository ID `1464967780`, workflow path and ref, environment, event and runner class. Pin the approved workflow revision and execution commit using the signed `workflow_sha` and `sha` claims. Map them to one enrolled composition, holder, and wallet in trusted configuration. Pin invoked code and reusable components to reviewed revisions. A branch name, environment label or caller-supplied composition ID cannot establish the mapping by itself. [GitHub OIDC claims](https://docs.github.com/en/actions/reference/security/oidc)

GitHub's discovery advertises RS256, and the landed verifier accepts ES256 and local tenant and composition claims. Introduce a separate workload profile with a trusted GitHub-only JWKS source, bounded key refresh and fail-closed behavior when the required trust state is unavailable. Keep operator, grant and proof key and algorithm policies separately pinned. A Keycloak service account could represent a client, but would need a separate control to attest the exact workflow and executing revision. [GitHub issuer discovery](https://token.actions.githubusercontent.com/.well-known/openid-configuration)

### Dedicated openWallet-owned QA grant issuer

Propose issuer ID `urn:openwallet:opensoft:openpass:qa:grant-issuer:v1` under the Opensoft openWallet maintainer's authority. An approved issuer operator creates and revokes one root grant in durable, auditable state. The source records the accountable issuer, issue and expiry times, grant ID, wallet and holder, exact item, operation, environment and destination, plus the revocation revision and time. Restrict the grant to a singleton act and object with the existing `attest` tier. Record the issuer and the openPass operator assignment as separate authorities.

Adapt that narrow record to the existing ES256 grant envelope. Bind the tenant, holder, composition, broker audience, item, environment and fixed destination, and cap its expiry at the source grant's expiry. Retain the full authoritative record at the issuer. Refuse unsupported delegation chains and approval constraints at translation. Use separate protected issuer and wallet signing keys and configure trust out of band. [openWallet grant schema](https://github.com/opensoft/openWallet-code/blob/6fb72ed4c820d927775ccb698c5cfbd8adff71d7/contracts/openxwallet/openxwallet-grant.schema.yaml)

The landed openWallet reference service exposes current binding resolution and context-restricted Ed25519 possession signing. It has no grant issuance or revocation feed for this profile and cannot sign the MVP's exact-request ES256 proof. Propose a separately commissioned signing profile using the enrolled wallet's protected P-256 key and the existing openPass request format. The signer authenticates the same approved workload with its own audience-bound OIDC token, resolves the current wallet binding, and permits only the exact typed staging request. The runner obtains separate tokens for the signer and the broker. Keep signing keys outside the job. The proof lasts at most 60 seconds and binds the request ID, assignment, item, operation, destination, wallet, holder, composition, tenant and audience. openPass independently verifies the proof and current grant before admission. [Reference service](https://github.com/opensoft/openWallet-code/blob/6fb72ed4c820d927775ccb698c5cfbd8adff71d7/openwallet_runtime/reference_service.py) [Possession profile](https://github.com/opensoft/openWallet-code/blob/6fb72ed4c820d927775ccb698c5cfbd8adff71d7/docs/runtime-candidate.md)

Deliver authenticated snapshots from a consistent read of the authoritative store, with a monotonic revision, source observation time and active assertions. The private mutual-TLS service observes fresh authoritative state on every broker lookup. A file-based deployment publishes a fresh snapshot at least every 10 seconds while healthy. The broker verifies a profile-specific signed envelope and accepts it for at most 25 seconds from source observation, with no more than 2 seconds of relative clock drift in the staging window. Reject invalid, future, stale or rolled-back state, retain an accepted revision watermark across restart, and recheck the deadline in the admission transaction. Heartbeats may retain the revision after a fresh authoritative read. Re-signing a cached grant after a failed read cannot renew eligibility. Measure a maximum of 30 seconds from issuer revocation commit to refusal. Local revocation continues to block every admission after its own commit.

### GitHub repository metadata as the only upstream operation

Use `github-repository-metadata-read` for `GET https://api.github.com/repos/opensoft/openPass-spec`. The selected repo is private and active, with ID `1464967714`. This gives a real authentication boundary without needing customer data or repository content. The repository owner approves a dedicated GitHub App installation with Metadata read and only that repository selected. Provision a separate App and verify its installation permissions and repository selection before the staging window. [Get a repository](https://docs.github.com/en/rest/repos/repos#get-a-repository)

The App custodian mints a one-hour installation token for the staging window and enrolls it via the existing write-only operator path. OpenPass stores and uses only the installation token. Keep the App private key with its custodian and retire the token at teardown. [Installation token lifetime and scope](https://docs.github.com/en/apps/creating-github-apps/authenticating-with-a-github-app/generating-an-installation-access-token-for-a-github-app)

Configure a distinct staging connector and database binding for the operation and full destination. The connector uses a fixed HTTPS origin, method, path and headers, a supported API version, a short deadline and bounded response size. Require HTTP 200, JSON and the expected immutable private repository identity and active state. Project only `{request_id, status: "ready"}`. Refuse redirects, errors and unexpected or oversized responses with bounded output. Preserve exact Key Vault version selection and the one-dispatch request ID boundary. Keep the synthetic profile as the default for deterministic verification.

## Ownership and approvals for live QA

On November 23, 2026, Brett Heap accepted all four Phase 2 operating assignments. This supersedes the nominations and approval routing in the earlier PR discussion. The assignment covers this QA proposal.

| Area | Accountable owner | Scope and evidence before live QA |
| --- | --- | --- |
| Issuer sponsorship and operations | Brett Heap | Commission the openWallet QA issuer and exercise profile. Own grant issuance and revocation, snapshot publication, audit, and recovery. Link the owning change and record the permitted grant and exact issuer identity. |
| Signing custody | Brett Heap | Administer access, rotation, disablement, and audit for the two non-exportable P-256 keys. Confirm authority over the selected QA vault and record effective permissions and distinct signer identities. |
| QA runner and private route | Brett Heap | Own runner selection, workflow configuration, private network scope, the QA window, and teardown. Verify authority over the selected environment and route. Record the dedicated single-job runner, private TLS, permitted network destinations, and exact workflow and execution commits. |
| GitHub App | Brett Heap | Own registration, installation, and App key custody, and take responsibility for minting and retiring the installation token. Verify that the Opensoft-owned App has only repository Metadata read with only `opensoft/openPass-spec` selected. Record the approved scope and token expiry. |

One human owns these four QA responsibilities. The issuer and wallet signer still use separate service identities, each scoped to signing with its own key. Keep both signing keys separate from the QA runner, openPass's credential reader and writer, and the GitHub App key. Record issuer and openPass operator actions under their respective roles.

Brett owns Actions configuration and explicitly approved using `brettheap` as both manual dispatcher and required environment reviewer for Phase 2 live QA. The job starts after Brett approves it. Limit the exception to `openpass-phase2-qa` and keep the independent observation requirement for the acceptance receipt.

Keep resource references, effective permissions, the approved scope and window, and retirement or teardown details in the protected environment record. Link its opaque reference and a sanitized outcome in the qualification receipt. [GitHub environment rules](https://docs.github.com/en/actions/how-tos/deploy/configure-and-manage-deployments/manage-environments) [Runner group access](https://docs.github.com/en/actions/how-tos/manage-runners/self-hosted-runners/manage-access) [GitHub App installation authority](https://docs.github.com/en/apps/using-github-apps/installing-a-github-app-from-a-third-party) [MVP QA approval procedure](../../../../specs/001-agent-credential-broker/qualification.md)

### Setup verification

On November 23, 2026, Azure readback confirmed Brett's custom custody role on exactly the two Phase 2 QA signing keys in the MVP QA vault. The role permits metadata read, rotation, and key attribute updates. It confers no signing operation. Metadata reads passed for both keys and vault-wide key listing returned `ForbiddenByRbac`. Both P-256 keys are non-exportable and disabled. Keep key references in the protected environment record. Provision and verify the distinct sign-only service identities before commissioning the issuer and exercise signer. [Azure Key Vault key permissions](https://learn.microsoft.com/en-us/azure/role-based-access-control/permissions/security#microsoftkeyvault)

GitHub readback on November 23, 2026 confirmed that `openpass-phase2-qa` requires review by `brettheap`, permits self-review, and permits deployments from `main` only. Brett dispatches and approves from his own account. Capture the pending approval and the approval review on the commissioned live workflow before treating the gate as exercised. [QA environment](https://github.com/opensoft/openPass-code/deployments/activity_log?environments_filter=openpass-phase2-qa) [GitHub deployment review](https://docs.github.com/en/actions/how-tos/deploy/configure-and-manage-deployments/review-deployments)

### Credential-free rehearsal result

On November 23, 2026, Brett Heap dispatched rehearsal run #2 from `main` at `a12c46cb8c30ea7a254ba4c4e8de0fd3e7cf3e0c`. GitHub recorded `brettheap` approving the `openpass-phase2-rehearsal` environment, and the job succeeded. The rehearsal used a dedicated environment with self-review allowed and completed without credential or service operations. This evidence covers the solo rehearsal. The separate live QA environment still needs evidence from the commissioned staging workflow. [Successful run](https://github.com/opensoft/openPass-code/actions/runs/45274690540) [Rehearsal workflow PR](https://github.com/opensoft/openPass-code/pull/4)

### Live commissioning checkpoint

The staging workflow and private service entry points landed on protected `main` at `e7c4e35a03299af60e69f99553ffc8343ccbb06a`. Hosted tests passed. The `openpass-phase2-qa` runner group permits only the code repo and the staging workflow from `main`. It registered an online single-job runner on the existing QA VNet for an approval-gated OIDC preflight. [Code PR](https://github.com/opensoft/openPass-code/pull/5) [Phase 2 staging workflow](https://github.com/opensoft/openPass-code/actions/workflows/phase2-staging.yml)

The QA issuer and broker have separate private hosts. A broker-host probe verified mutual TLS to the issuer, rejection without a client certificate, and an ES256 snapshot signed by the issuer's scoped Key Vault identity. Its smoke snapshot carried no active grant. After the probe, Key Vault readback showed the issuer key disabled. The signer runs separately in a private container. It generated its TLS private key locally, and the runner verified the resulting TLS endpoint and the refusal of a proof request without workload identity. A signer-host probe verified a signature with the signer's scoped Key Vault identity. Both signing keys were verified disabled after the probes. The broker's two managed identities are scoped to the one QA App token secret.

The dedicated Opensoft GitHub App installation was verified in GitHub settings. Its only selected repository is the private `opensoft/openPass-spec`, and its only permission is Metadata read. The settings show Contents at No access. GitHub's organization installation inventory independently confirmed selected-repository access, Metadata read, an empty event list, and an active installation. [GitHub installation settings](https://github.com/organizations/opensoft/settings/installations/185226033)

Brett approved the successful credential-free private preflight. The runner observed the immutable subject `repo:opensoft@638385/openPass-code@1464967780:environment:openpass-phase2-qa` and the workflow and execution SHA `a8d31ae9512542e8c16de53bcad1c2e9d08af69a`. The exercise broker and signer were staged with those pins. [Successful private preflight](https://github.com/opensoft/openPass-code/actions/runs/45317481344)

The broker verified the disposable QA Keycloak issuer through a time-limited private TLS relay. The real operator authorization-code callback passed with a Strict session cookie. An unauthenticated request to the operator route was refused, and the private agent ingress denied operator paths. The new single-job runner reached the signer and broker over trusted TLS and both services denied requests without workload identity.

The installation token was minted with only Metadata read on the private spec repository, verified through GitHub's installation API, and enrolled as the broker's active exact Key Vault version through the authenticated operator route. The QA issuer issued one grant for the enrolled item and the fixed repository metadata operation. The broker verified its signed snapshot and recorded the operator assignment. The separately pinned signer has that exact assignment, and a proof-of-custody check verified signing with its scoped Key Vault key.

The exercise runner was online and privately reached both the broker and signer, which refused unauthenticated requests. The protected GitHub environment contains the matching item and assignment references. The grant allows exercise until `2026-11-24T00:39:07-04:00`, within the one-hour installation-token lifetime. Brett dispatches and approves the exercise on protected `main`. On November 24, 2026, Brett dispatched and approved the exercise. The successful run and verified teardown are recorded on PR #3. Live revocation timing and independently observed acceptance remain open. [Exercise and teardown receipt](https://github.com/opensoft/openPass-spec/pull/3#issuecomment-7121803617) [Protected Phase 2 environment](https://github.com/opensoft/openPass-code/deployments/activity_log?environments_filter=openpass-phase2-qa) [Live environment](https://github.com/opensoft/openPass-code/deployments/activity_log?environments_filter=openpass-phase2-qa)

### Attended acceptance window

Brett approved a fresh private QA window on November 24, 2026. The existing `openpass-phase2-qa` environment keeps Brett as dispatcher and required reviewer and restricts deployment to `main`. The acceptance mode runs one case per dispatch against a freshly commissioned assignment and single-job private runner. It captures a baseline, wrong-audience and wrong-request-proof refusals, and sustained refusal after issuer revocation, feed loss, or broker-local revocation. The observer will correlate the workflow request IDs with the broker audit, custody and connector counts, authority timestamps, and teardown. [Acceptance code PR](https://github.com/opensoft/openPass-code/pull/7) [Operator and observer runbook](https://github.com/opensoft/openPass-code/blob/2ec007631904e7cdd74b24b7641ec418d574bded/docs/phase2-acceptance.md)

On November 24, 2026, Brett designated QA Engineer 001 (`engineer001@opensoft.dev`) as the independent observer. Opensoft's directory shows this as an enabled member account and a separate principal from Brett's operator account. Confirm that the person operating the observer account is independent of dispatch, approval, and revocation. Confirm attendance and arrange a protected read-only evidence review before dispatch. The observer correlates the exact acceptance pins, request IDs, revocation timing, custody and dispatch counts, and teardown, then signs the sanitized receipt.

On November 24, 2026, Brett Heap approved the Phase 2 QA issuer, bounded signed grant feed, and separate exact-request signing profile in his capacity as openWallet maintainer. The approved components and qualification evidence are linked in the decision record. Task 1.2 still tracks the owning change reference. [Maintainer decision](https://github.com/opensoft/openPass-spec/pull/3#issuecomment-7141086941)

The fresh QA window still needs the final broker and signer build, exact workflow and execution enrollment, active disposable fixtures, a single-job runner for each case, and a scoped installation token. Link the independently observed receipt after the attended run.

## Risks / Trade-offs

- **Uncommissioned issuer and custody.** Brett must commission the narrow issuance and signing profiles and verify access to the selected custody resources. A fixture issuer or possession receipt cannot satisfy staging acceptance.
- **Workflow or issuer key rotation.** A changed executable commit requires re-enrollment. Verify issuer and audience-wallet rollover independently and reject retired keys after their approved overlap.
- **Partial failure.** Stale issuer state fails closed. The short-lived upstream token limits the window. On outage, audit gaps, configuration drift or an expired token, stop admissions and reconcile any existing in-flight outcome before reopening.

## Migration Plan

1. Approve the selected identities, issuer profile, repository scope, separate signer custody and private staging route. Record exact resource identities and approvers in protected configuration and sanitized receipts.
2. Preserve the existing synthetic verification. Qualify staging contracts, counters, failure paths and token version handling with disposable inputs before the attended run.
3. Activate one approved staging broker profile for the window. Record one successful real read, zero secret reads and upstream requests for denied cases, revocation timings, and request-to-version audit correlation.
4. Disable the item, revoke the grant and installation token, stop the runner, and reconcile admissions and outcomes. Escalate unknown outcomes to the operator. Record the pinned code and evidence for the Phase 3 decision.

## Open Questions

- Which QA signing resources and private route will Brett designate in the protected environment record? Confirm the exact GitHub subject and claims on the approved workflow.
