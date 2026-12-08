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
- The active workflow permits only its pinned repository, the main branch, the configured dispatcher, and a first-attempt dispatch. The pilot runner group restricts access to that workflow on main and excludes public repositories. The current workflow repository is public, so the runner group is unavailable to it. [Pilot workflow](https://github.com/opensoft/openPass-code/blob/b94b983eaa6ca6525bf0bc390976cb776cb5795b/.github/workflows/phase3-pilot.yml) · [GitHub runner-group policy](https://docs.github.com/en/actions/how-tos/manage-runners/self-hosted-runners/manage-access).
- The pilot environment permits main and requires approval from the same account that the workflow allows to dispatch. Prevent self-review is enabled. A qualified private dispatch and approval path remains open before any live pilot run. [GitHub environment review rules](https://docs.github.com/en/actions/reference/workflows-and-actions/deployments-and-environments#required-reviewers).
