# Integrate real delegation in staging

**Status** Approved for implementation by Brett Heap on November 23, 2026

## Why

The landed MVP proved delegated access with live Keycloak operator sign-in and Azure Key Vault, using a fixture workload, a fixture grant, and a synthetic upstream. Phase 2 should prove the same authorization and credential boundaries with one real workload, an authoritative openWallet issuer, and one read against a private resource before considering an internal pilot.

## What Changes

- Enroll one protected GitHub Actions workflow in `opensoft/openPass-code` using the GitHub OIDC issuer. Bind admission to the exact approved workflow and commit in a private QA execution path. Keep Keycloak as the human operator issuer. [GitHub OIDC claims](https://docs.github.com/en/actions/reference/security/oidc)
- Commission one dedicated Opensoft QA grant issuer under openWallet ownership. Use independent issuer and audience-wallet keys, explicit issuance and revocation, and a fresh, authenticated feed of current grants. The existing openWallet registry and signer cover possession in an isolated reference runtime. The issuer and the openPass exercise profile need owning-team approval and implementation. [openWallet reference scope](https://github.com/opensoft/openWallet-spec/blob/878293fb3ed84073dd7e285f56f4fee62413297e/openspec/changes/add-reference-registry-custody/proposal.md)
- Add one fixed operation, `github-repository-metadata-read`, for `GET https://api.github.com/repos/opensoft/openPass-spec`. Use an installation token from a dedicated GitHub App with Metadata read, scoped to that private repository. Return the existing bounded success status and request ID. [GitHub Get a repository](https://docs.github.com/en/rest/repos/repos#get-a-repository)
- Demonstrate issuance, enrollment, one authorized read, and issuer revocation in an approved staging window. Verify that authorization denials make zero custody reads and outbound requests.

## Capabilities

### New Capabilities

The staging integration extends the existing broker capability.

### Modified Capabilities

- `agent-credential-broker` adds a real workload profile, an authoritative openWallet grant source, one staging connector profile, and independently verifiable staging acceptance. The existing synthetic operation remains available for deterministic tests.

## Impact

The change affects openPass workload verification, the grant-source adapter, connector configuration, operator enrollment and audit attribution, and the feature API contract. It depends on the openWallet owner for issuance and exercise signing, GitHub repository administrators for the protected workload and narrow App installation, and QA operations for the private route, custody, and acceptance window. The staging runtime retains one enrolled workload, one operator, one repository, and one enabled operation.

The [ownership and approval record](design.md#ownership-and-approvals-for-live-qa) records Brett Heap's confirmed ownership of issuer operations, signing custody, the QA runner, and the GitHub App. Resource verification and Brett's required environment approval remain prerequisites for live QA. Brett can dispatch the workflow and approve the same run. [Handoff tasks](tasks.md) track their disposition. The paired [Spec Kit feature](../../../../specs/002-real-delegation-staging/spec.md) owns the executable implementation list. Phase 3 owns persistent runtime qualification and the internal pilot.
