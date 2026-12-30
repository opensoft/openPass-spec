# 1Password parity checklist

Baseline reviewed November 30, 2026. This register covers functional workflows across Individual, Families, Teams Starter Pack, Business, and the published developer tools. Record results for each supported deployment profile and each applicable platform. One passing platform or one subset of a workflow does not close the row. Recheck the source and note any plan or platform eligibility changes when updating evidence.

**Plan key.** I = Individual, F = Families, T = Teams Starter Pack, B = Business, D = Developer tools. “All” means I/F/T/B. D rows apply to the relevant tools and account entitlement. **Client key.** Desktop = Windows, macOS, Linux. Mobile = iOS and Android. Extension = Chrome, Edge, Safari, Firefox, and Brave, subject to vendor platform availability. Web = browser vault or admin console as applicable.

Select a workflow ID to see the verified platform and profile and the remaining gaps. Each test is an acceptance target. **Partial** means the first implementation covers a subset and requires more evidence. **Open** means no Phase 5 acceptance evidence is recorded.

## Current release scope

On December 13, 2026, the release owner deferred **all Apple testing** to a
future release. This includes macOS, iOS, iPadOS, watchOS, Safari, WebKit,
VoiceOver, Swift import, Apple AutoFill, Apple simulators and Apple devices. The
platform lists below describe the long-term parity target. Earlier Apple
results and failures remain in the record. They do not qualify an Apple
release or block the current non-Apple scope.

For the published standalone beta, review [hosted client coverage](#hosted-client-coverage-for-the-beta-source)
for Windows, Linux, Android and the supported non-Apple browsers. The
[downloaded source checks](#published-standalone-beta-source-verification)
cover the package and local regressions for task 5.2. The remaining
release decisions have separate gates.

- The [Motorola Home Screen run](#motorola-android-12-home-screen-acceptance)
  passed sign-in, save, background lock, unlock and recovery after a Chrome
  upgrade on Android 12.
- The [physical Motorola Autofill check](#motorola-android-12-autofill) covered fill,
  cancellation, expiry, removal, both themes and unsupported forms. The
  [published beta rebuild](#android-autofill-from-the-published-beta)
  reproduced the two unsigned provider packages. Repeat the affected
  physical checks for a change to the provider, signer or profile.
- The release owner deferred the [remaining signed Android kit checks](#samsung-kit-cancellation-activation-and-recovery)
  in task 3.13 to final release testing. Continue other non-Apple checks
  now. Keep 3.13 open until the physical results are recorded.
- Verify the [approved vault policies](design.md#approved-standalone-release-policies)
  on the selected release candidate, including incident recovery and
  credential rotation at the affected services. See the
  [standalone rotation rehearsal](#standalone-credential-rotation-after-incident-recovery) for local coverage.
- Record a [staffed support drill and independent assessment](#standalone-support-and-assurance-evidence)
  against the pinned candidate. Retain signed evidence privately.
- Qualify the integrated profile separately against released openWallet
  contracts. Standalone access remains independent of openWallet. Passkey
  storage stays in openWallet.

## RC1 pinned source rehearsal

On December 27, 2026, [draft assembly PR #124](https://github.com/opensoft/openPass/pull/124)
first recorded the `v0.2.0-rc.1` descriptor and notes. Its source-release,
assembly validation and SonarCloud checks passed. That initial descriptor
pointed to assembly `ddcd916ad0fdbfdfe2f5b951e20fa59ff7511dc4`, whose verified
gitlinks and digests pin code `c3ac81fc74636b75d7a1d8fee90a23eded0c23ab`
and spec `590d7db77e4b6803ac850e29c46ddb53f597514a`. Each pinned squash
commit has the same source tree as its passing PR head.

The local source builder produced the named bundle without a release tag.
`sha256sum -c SHA256SUMS` passed; the bundle SHA-256 was
`7020c27c0e79e3f9ca02dff009a8a66036ae946e1856a559d30baf3b07af9805`.
`SOURCE-MANIFEST.json` names the three exact commits and records the added
Apache-2.0 license. Four source-builder unit tests and the assembly naming,
manifest, pin and shape validators passed. The bundle is a local rehearsal;
no RC1 tag or release was published.

A disposable extraction of that exact bundle installed locked dependencies
with `npm ci --ignore-scripts`, passed `npm run typecheck`, and passed
`npm test`: 190 passed, one existing skip and zero failures. The test
output includes broker acceptance, security and standalone vault cases.
Node.js 24.24.0 and npm 11.21.3 were within the declared engine ranges.
This is package-level automated evidence, not physical-client acceptance.

The same extracted bundle passed 51 standalone Chromium browser cases
and seven native toolbar cases with zero failures. A cached Playwright
container (`mcr.microsoft.com/playwright` at SHA-256
`02bbb2155cd7109e3e9c741941097ed1608cf8b6fa44ee2595896da2bdc1f471`)
ran Chromium 159.0.8154.6 with Node.js 24.24.0. It had no external
network, and the source bundle and browser cache were mounted read-only.
Disposable loopback fixtures covered standalone sign-in, lock, recovery,
offline access, migration, session renewal, Family pairing and wallet
outage. The native extension run covered save and update to revision 2,
exact autofill, cancellation, navigation, form replacement, permission
withdrawal and stale revision refusal, including Employee isolation.
The direct WSL attempt ran no browser assertions because the host lacked
`libnspr4.so`; the isolated container supplied browser dependencies.
These automated package checks do not close physical or independent
acceptance.

### Refreshed descriptor and hosted package rehearsal

Later on December 27, [the same draft PR](https://github.com/opensoft/openPass/pull/124)
was refreshed at head `fee9c0684eb4898244818a7ec81a5ee0090c96a9`.
Its descriptor now names assembly `e0aea3b5b2b1688624936b3dff600d48d02b73ae`,
which pins unchanged code `c3ac81fc74636b75d7a1d8fee90a23eded0c23ab`
and spec `9addc0925a1d9c5c065192463c4c3a8be8fb9305`.
The [hosted source-release rehearsal](https://github.com/opensoft/openPass/actions/runs/52154749490/job/161273717100)
built the refreshed source bundle twice, verified both `SHA256SUMS` files
and compared the assets byte for byte. [Assembly validation](https://github.com/opensoft/openPass/actions/runs/52154749606/job/161273717309)
and [SonarCloud](https://github.com/opensoft/openPass/runs/161273893899)
passed on that exact head. No tag, release or asset was published.

At [draft head `4d7dfdb`](https://github.com/opensoft/openPass/commit/4d7dfdbb7b98794c8ef5a992175f4eda559265ae),
the [hosted source-release job](https://github.com/opensoft/openPass/actions/runs/52156042267/job/161277849182)
extracted the refreshed bundle built from assembly `e0aea3b5b2b1688624936b3dff600d48d02b73ae`.
With locked dependencies and install scripts disabled, typechecking and
`npm test` passed: 190 passes, one existing skip and zero failures.
Chromium then passed 51 standalone browser cases and seven native toolbar
cases with zero failures. The tests used disposable fixtures and did not
access the existing QA vault. Assembly validation and SonarCloud passed on
that PR head. The prior extracted results and checksum above remain tied
to the older `ddcd916ad0fdbfdfe2f5b951e20fa59ff7511dc4` bundle.
The draft remains open for release-owner and independent review; physical
client and integrated acceptance remain separate.

### Hosted client checks on the pinned RC1 code

At [draft head `6d20ba6`](https://github.com/opensoft/openPass/commit/6d20ba63dece3e58fe0b5419dbc368674408707b),
the [hosted source-release job](https://github.com/opensoft/openPass/actions/runs/52157184802/job/161281465476)
again passed deterministic bundle construction and extraction checks, including
typecheck, core tests, standalone Chromium and native toolbar tests.
[Assembly validation](https://github.com/opensoft/openPass/actions/runs/52157184918/job/161281465388)
and [SonarCloud](https://github.com/opensoft/openPass/runs/161281724278)
passed on the same draft head. The selected assembly remains `e0aea3b5b2b1688624936b3dff600d48d02b73ae`;
there is still no RC1 tag or published release.

The selected RC1 assembly pins code `c3ac81fc74636b75d7a1d8fee90a23eded0c23ab`.
The [hosted code run](https://github.com/opensoft/openPass-code/actions/runs/52143622636)
completed successfully at that exact commit. Its [Ubuntu core job](https://github.com/opensoft/openPass-code/actions/runs/52143622636/job/161238069271)
passed the Linux desktop launcher and standalone vault test, the mobile
Home Screen simulation and Android import checks, native Chromium toolbar
checks, and the standalone browser accessibility checks.
The [Windows desktop job](https://github.com/opensoft/openPass-code/actions/runs/52143622636/job/161238069186)
built the desktop app and passed its launcher, vault picker, phone approval and
recovery checks. The [Android provider job](https://github.com/opensoft/openPass-code/actions/runs/52143622636/job/161238069439)
built and linted the unsigned standard and Android 12 QA packages and passed
device qualification, cancellation, Auth Tab return and transfer checks.
[Microsoft Edge](https://github.com/opensoft/openPass-code/actions/runs/52143622636/job/161238068841)
and [Firefox](https://github.com/opensoft/openPass-code/actions/runs/52143622636/job/161238069169)
extension and vault jobs passed. [SonarCloud](https://github.com/opensoft/openPass-code/runs/161238599210)
passed on the same code commit.

These are source-commit CI results alongside the extracted RC1 source-package
checks above; they do not prove a signed Android installation, physical client
behavior, or independent release acceptance. Brave and Edge NVDA
jobs were skipped in this push run. Keep tasks 2.5 and 5.2 open for the remaining RC1
client matrix, physical checks and release decisions. User testing remains
deferred to RC1; Apple testing remains in the future-release scope.

Task 5.2 remains open for RC1 user testing, signed Android kit acceptance,
Employee vault switching and timeout behavior, the supported client matrix,
independent security assessment and the staffed support drill. The integrated
profile still needs a released openWallet contract and separate acceptance.
Apple testing remains deferred to a future release. The Chrome Web Store
listing is draft, the live broker pilot is closed, and the existing QA vault
was not used in this rehearsal.

## Vaults and everyday use

| Evidence | Workflow | Plans | Platforms | Owner | Acceptance test | Source | Status |
| --- | --- | --- | --- | --- | --- | --- | --- |
| [V01](#first-standalone-slice-evidence) | Personal and multiple vaults | All | Web, desktop, mobile, extension | openPass | Create, rename, lock and reopen multiple vaults with private owner isolation and no openWallet configured. | [Plans][personal] | Partial. One browser personal vault. |
| [V02](#standalone-credential-lifecycle-evidence) | Login, password, and custom fields | All | Web, desktop, mobile, extension | openPass | Create, edit, search and reveal representative records and custom field types without leaking data into logs. | [Features][features] | Partial. Browser login records with fixed fields. |
| [V03](#standalone-typed-item-evidence) | Notes, identity and sensitive record templates | All | Web, desktop, mobile, extension | openPass | Round-trip secure notes, identities and representative sensitive templates while retaining field types and masking secrets. | [Item categories][item-categories] | Partial. Secure notes, identities, and software licenses qualified in the web vault. |
| [V04](#standalone-checkout-evidence) | Addresses and payment details | All | Web, desktop, mobile, extension | openPass | Save and fill representative shipping and payment forms only on the selected origin. | [Plans][personal] | Partial. Encrypted web records and selected-origin development Chromium fill. |
| [V05](#standalone-one-time-and-recovery-code-evidence) | One-time codes and recovery codes | All | Web, desktop, mobile, extension | openPass | Enroll a TOTP seed, match the expected code for the selected time step, and keep recovery codes masked until requested. | [Features][features] | Partial. Manual Base32 setup, TOTP generation, and masked recovery codes qualified in the web vault. |
| [V06](#standalone-document-and-attachment-evidence) | Documents and attachments | All | Web, desktop, mobile | openPass | Attach and download a test file with owner-only decryption, integrity verification, size limits and retention behavior. | [Files][files] | Partial. Web document and item attachment workflows qualified within development limits. |
| [V07](#standalone-vault-organization-evidence) | Collections, tags, favorites and search | All | Desktop, mobile, extension, web where supported | openPass | Find representative entries via title, fields, collections, tags and favorites across eligible vaults. | [Features][features] | Partial. Web tags, favorites, local search, and saved views in one personal vault. |
| [V08](#standalone-archive-and-retention-evidence) | Version history, archive, trash and restoration | All | Web, desktop, mobile | openPass | Recover a prior version and a trashed item with the same ID, and verify archive visibility and expired retention. | [Archive and delete][archive-delete] | Partial. Web archive, version restore, same-ID trash restore, and 30-day expiry. |
| [V09](#standalone-password-workflow-evidence) | Password generation, capture and autofill | All | Extension, mobile, desktop where supported | openPass | Generate a password that matches site rules, save or update it and fill an approved form while refusing another origin. | [Plans][personal], [Save and fill][save-fill] | Partial. Standalone web generation, a Chromium field-side login picker, and [popup save and update prompts](../../specs/chromium-vault-interaction/spec.md#requirement-approved-site-save-and-update-offers) for approved HTTPS origins. [Android Password Autofill](#android-password-autofill-development) passed native system-picker fill on the Android 16 emulator and [signed QA checks on a Motorola running Android 12](#motorola-android-12-autofill). [iPhone Password AutoFill](#iphone-password-autofill-development) has a development build with signed device acceptance pending. |
| [V10](#standalone-offline-item-evidence) | Offline unlock and synchronization | All | Desktop, mobile, extension where supported | openPass | Unlock offline, edit two copies and reconnect, then verify conflict retention and revocation limits. | [Features][features], [Sync][sync] | Partial. Standalone Chromium supports opt-in offline editing, explicit sync, and conflict recovery for personal items, including documents and attachments. |
| [V11](#standalone-accessible-client-evidence) | Supported client and accessible workflows | All | Web, extension, desktop, mobile, watchOS where supported | openPass | Verify applicable sign-in, unlock, search, fill and recovery on each planned platform and check keyboard and screen-reader operation. | [Plans][business], [System requirements][system-requirements] | Partial. Keyboard, accessibility semantics, and narrow reflow verified in the Chromium development profile. Windows Edge app mode covers standalone vault workflows. The Android 16 emulator, physical Samsung Android 17, and physical iPhone each passed Home Screen installation, sign-in, background lock, and emergency-kit recovery. [Motorola Android 12](#motorola-android-12-home-screen-acceptance) passed the vault workflow using an existing Home Screen icon after the Chrome update. [Native Android development](#android-password-autofill-development) passed system-picker fill on the emulator. [Native iPhone AutoFill acceptance](#iphone-password-autofill-development) is still open. |

## Security, device continuity, sharing and migration

| Evidence | Workflow | Plans | Platforms | Owner | Acceptance test | Source | Status |
| --- | --- | --- | --- | --- | --- | --- | --- |
| [S01](#standalone-storage-isolation-evidence) | End-to-end encryption of values and sensitive metadata | All | Web, desktop, mobile, extension, service | openPass | With database and backup access alone, recover zero plaintext or usable vault keys across all record and share types. Reject relabeled ciphertext. | [Plans][business], [Security model][security-model] | Partial. Storage-only checks cover standalone personal-vault items, collections, attachments, Chromium offline login storage, and current shared login revisions. |
| [S02](#standalone-vault-passphrase-rotation-evidence) | Independent account protection and key lifecycle | All | Web, desktop, mobile, extension | openPass | Verify protection against an offline storage copy even when the account password is known, using independent client-held key material or a reviewed equivalent. Verify rotation and authorized-device continuity. | [Account security][security], [Secret Key][secret-key] | Partial. Separate OIDC and vault passphrase, signed passphrase changes for newly created personal vaults, and two-profile Chromium continuity. |
| [S03](#standalone-provider-assurance-and-lock-evidence) | Sign-in, lock and MFA | All | Web, desktop, mobile, extension | openPass | Verify configured provider sign-in and provider MFA including passkeys, standalone availability, autosession lock and manual sign-out. | [Plans][personal], [OIDC Core][oidc-core], [Auto-lock][auto-lock] | Partial. Chromium sign-in through a disposable WebAuthn provider, web and offline idle lock, and same-browser sign-out. |
| [S04](#standalone-trusted-browser-evidence) | Trusted device enrollment, unlock and removal | All | Web, desktop, mobile | openPass | Add a device, unlock with a supported platform method, remove it, and verify its online and offline policy. | [Plans][business] | Partial. Chromium development profiles support enrollment, passphrase unlock, and removal that denies renewal and sync after revocation. |
| [S05](#standalone-emergency-kit-evidence) | Emergency kit and lost-device recovery | All | Web, desktop, mobile | openPass | Recover a disposable vault from a replacement device with openWallet absent and refuse an unauthorized recovery actor. | [Account security][security] | Partial. A rotation-enrolled personal vault can be recovered from a replacement Chromium profile with owner sign-in and a saved kit. |
| [S06](#standalone-household-and-organization-recovery-evidence) | Household and organization recovery | F, T, B | Web admin, desktop, mobile | openPass | Approve an eligible recovery and deny a cross-household or cross-tenant attempt, with audit showing the responsible actors. | [Plans][personal], [Account security][security] | Partial. The standalone web vault supports scoped household and organization approval before owner-held kit recovery. |
| [S07](#standalone-travel-evidence) | Travel restrictions and managed travel | All for personal controls, B for managed controls | Web, desktop, mobile, extension | openPass | Verify client removal and restoration of excluded vaults, then check that only authorized business administrators can manage the policy. | [Travel Mode][travel] | Partial. Chromium can remove and restore its single personal vault. A separately configured same-organization administrator can apply managed travel to a member. |
| [S08](#standalone-credential-health-evidence) | Credential health alerts | All | Web, desktop, mobile, extension | openPass | Detect weak, reused, or expiring passwords and eligible MFA or passkeys. Alert on newly reported breaches affecting saved logins and run full domain audits on demand, daily, or weekly. | [Watchtower][watchtower] | Partial. Hosted Chromium covers Personal manual and opted-in scheduled checks with synthetic notices. Foreground Family, independent shared and Employee-company audits passed scoped browser checks. They report covered domains and retain encrypted incident cases; Personal retains the last complete coverage across a later incomplete attempt. [Account-wide scheduling and completion](design.md#cross-vault-full-audit-completion), read-only scope coverage, private alert delivery and RC1 source qualification remain open. No live recurring feed or external channel is enabled. |
| [S09](#standalone-shared-vault-evidence) | Shared vaults, roles and guests | F, T, B | Web, desktop, mobile, extension | openPass | Assign view and edit roles, limit a guest to a specific vault, remove access, and verify denial and audit. | [Shared vaults][shared-vaults], [Guest access][shared-guests] | Partial. The Chromium development vault supports owner, editor, viewer and one-vault guest roles for encrypted shared logins. |
| [S10](#standalone-item-link-evidence) | Item links, expiry, revocation and history | All | Web, desktop, mobile, extension where supported | openPass | Share one item with an intended recipient, verify expiry and revocation, and inspect scoped share history. | [Item sharing][item-sharing] | Partial. Chromium, Firefox, Edge and Brave cover same-tenant login sharing, revocation, [restoration](#item-links-after-archive-and-trash) and [expiry after sleep](#shared-login-expiry-after-sleep). |
| [S11](#standalone-vault-migration-evidence) | Password and non-passkey migration | All | Desktop, eligible mobile and web workflows | openPass | Import a mixed export, report every item outcome, retry without duplicates and verify an authorized non-passkey export. | [Export][export], [Features][features] | Partial. Chromium, Firefox, Edge and Brave import password CSV and mixed openPass JSON, report each row and [recheck Personal before plaintext export](#rechecking-personal-before-plaintext-export). |
| [S12](#standalone-encrypted-backup-and-recovery-evidence) | Encrypted backups and recovery operations | All | Service, web or client recovery UI | openPass | Restore a consistent backup, verify access for eligible clients and confirm that backup operators cannot decrypt vault data. | [Account security][security], [SQLite Online Backup API][sqlite-backup] | Partial. The standalone operator workflow verifies encrypted backups, retires snapshot access and [checks the restore receipt](#restore-receipt-validation) before startup and release. |

## Organization administration and operations

| Evidence | Workflow | Plans | Platforms | Owner | Acceptance test | Source | Status |
| --- | --- | --- | --- | --- | --- | --- | --- |
| [A01](#standalone-family-membership-evidence) | Family invitations, member access and organizers | F | Web admin, desktop, mobile | openPass | Invite and remove members, grant organizer controls, and deny member access to another member's personal vault. | [Family organizers][family-organizers], [Family membership][family-membership] | Partial. The standalone web vault supports scoped invitations, removal and delegated roles. See [Family access in an open tab](#family-access-in-an-open-tab) for session and role changes. |
| [A02](#standalone-organization-access-evidence) | Organization access policies, groups and roles | T, B; advanced controls B | Web admin, clients | openPass | Scope groups and vault policy to the right tenant, deny an unauthorized admin and verify policy changes reach clients. | [Manage vault access][organization-vault-permissions], [Custom groups][organization-groups] | Partial. Standalone administrators can scope shared-vault access using a required group and role cap. See [Organization access in an open tab](#organization-access-in-an-open-tab) for session and role changes. |
| [A03](#standalone-configured-provider-sign-in-evidence) | SSO, configured providers and trusted-device unlock | B for enterprise SSO, All for supported social sign-in | Web admin, desktop, mobile, extension | openPass | Verify provider binding, fallback, deprovisioning and [trusted-device unlock](#a03-trusted-device-acceptance) with independent local key protection. | [Configured SSO][configured-sso], [Unlock with SSO security][sso-security], [OAuth security BCP][oauth-bcp] | Partial. See [Retrying configured sign-in](#retrying-configured-sign-in) for local web and simulated Android coverage. [Samsung QA](#samsung-trusted-device-unlock-and-display-changes) covered fingerprint and PIN unlock, prompt cancellation and locking on return to Home. A timed retry verified the five-minute foreground idle lock. [Independent verification](#android-device-qualification-and-locked-verification) and the [first check after locking](#first-authorization-check-after-locking-personal) have separate hardware and browser results. |
| [A04](#standalone-directory-lifecycle-evidence) | Directory provisioning and deprovisioning | B | Web admin, directory/SCIM | openPass | Provision a user and group membership, reconcile a retry and remove access on deprovisioning including offline limits. | [Automated provisioning][automated-provisioning], [SCIM protocol][scim-protocol] | Partial. A scoped standalone connector provisions prebound users, reconciles group membership and suspends access. See [Sign-in after directory changes](#sign-in-after-directory-changes) for web and simulated Android results. |
| [A05](#standalone-organization-reporting-evidence) | Reports, health dashboards and SIEM | B | Web admin, event API, SIEM | openPass | Produce scoped usage and health reports, stream events to test subscribers, and verify retry and redaction. | [Business reports][business-reports], [Events Reporting][events-reporting] | Partial. The standalone web vault provides scoped access metrics and a resumable redacted SIEM feed with a durable SQLite collector. |
| [A06](#standalone-family-sponsorship-evidence) | Organization-linked family entitlement and onboarding | B where offered | Web account and admin | openPass | Activate eligible household access, onboard and offboard a user, and preserve personal ownership when employment ends. | [Link a family account][family-entitlement], [Unlink a family account][family-offboarding] | Partial. Fixed and self-service pairing, sponsorship, and Personal registration passed hosted synthetic checks. Billing, RC1 user testing and live provider qualification remain open. |
| [A07](#standalone-support-and-assurance-evidence) | Support, onboarding and independent assurance | All for standard support; B for applicable programs | Help center, support channels, audit process | openPass product operations | Publish support and onboarding paths, test escalation, and retain independently verified assurance evidence for released controls. | [Get started][get-started], [Contact support][contact-support], [Independent audits][independent-audits] | Partial. Standalone web guidance and escalation routing verified. Private intake, staffed-channel, and independent release evidence pending. |

## Developer and agent workflows

| Evidence | Workflow | Plans | Platforms | Owner | Acceptance test | Source | Status |
| --- | --- | --- | --- | --- | --- | --- | --- |
| [D01](#standalone-developer-environment-evidence) | CLI, secret references and environments | D | Desktop terminals, CI | openPass | Resolve a scoped reference and inject a process secret without writing plaintext files or logs. | [Secret references][secret-references], [Run command][run-command], [Environments][developer-environments] | Partial. The attended standalone CLI resolves exact references from an encrypted local environment into one subprocess. |
| [D02](#standalone-application-api-evidence) | SDKs and application APIs | D | Applications, CI, service | openPass | Use supported SDKs and APIs to read a scoped secret, refuse out-of-scope access and safely rotate service credentials. | [SDKs][developer-sdks], [Connect API][developer-connect], [Service accounts][developer-service-accounts] | Partial. The standalone loopback HTTPS API and Node client support scoped reads and application token rotation. |
| [D03](#attended-developer-task-evidence) | IDE, shell and developer agent integrations | D | IDE, terminal, coding agent sandbox | openPass | Use an approved secret in representative IDE, shell and coding-agent flows, with auditable scope and no plaintext spill. | [Developer][developer], [VS Code tasks][vs-code-tasks] | Partial. The standalone CLI offers a metadata plan and attended execution of a reviewed Node task with scoped secrets. Windows PowerShell and a VS Code process task passed acceptance. |
| [D04](#standalone-service-account-evidence) | Scoped service accounts, CI/CD and infrastructure | D | GitHub Actions, Kubernetes, IaC, service | openPass | Run a scoped service credential through representative CI and infrastructure workflows, including revocation and audit. | [Service accounts][developer-service-accounts], [CI integrations][developer-ci] | Partial. A synthetic CI process uses expiring application credentials with exact alias scope, revocation and redacted audit. |
| [D05](#workload-federation-and-time-limited-access-evidence) | Workload federation and time-limited access | D | CI and brokered workload runtime | openPass | Verify exact workload identity, current grant, request-bound proof, one upstream use, and zero reads on invalid authorization. | [Developer][developer], [Private QA baseline][d05-qa-baseline] | Partial. Hosted synthetic broker checks qualify exact enrollment, expiry, replay, and denial alongside standalone vault access. |
| [D06](#standalone-ssh-agent-backed-git-signing-evidence) | SSH agent and Git signing | D | Desktop terminal, Git, SSH client | openPass | Sign a commit and complete SSH authentication with approval and scoped custody, then refuse an unauthorized caller. | [SSH agent][developer-ssh-agent], [Git signing][developer-git-signing] | Partial. Attended Linux workflows sign a reviewed Git commit and authenticate to a pinned SSH server through an operator-controlled OpenSSH agent. |
| [D07](#attended-standalone-browser-handoff-evidence) | Agent browser sign-in | D | Approved browser and agent client | openPass | Authorize one exact site and action, then refuse a mismatched origin, expired grant or missing approval. | [Developer][developer] | Partial. An enrolled local agent requests an exact sign-in page for the owner to open after approval. |
| [D08](#standalone-partner-integration-evidence) | Developers' operations and partner integrations | D, B where entitled | API, CI, service | openPass | Exercise scoped user, event and integration interfaces, approve partner access and verify audit and revocation. | [Users API][developer-users], [Events API][developer-events], [Partnership API][developer-partners] | Partial. Organization administrators can approve and revoke enrolled partners for scoped read-only access. |

## Passkeys and wallet handoff

| Evidence | Workflow | Plans | Platforms | Owner | Acceptance test | Source | Status |
| --- | --- | --- | --- | --- | --- | --- | --- |
| [W01](#openwallet-passkey-ceremony-reference-evidence) | Passkey creation, storage and assertion | All where clients support passkeys | Extension, desktop, mobile, supported relying sites | openWallet | Create and use a passkey, verify origin and user presence and confirm the private key stays with the wallet. | [Passkeys][passkeys], [WebAuthn][webauthn] | Partial. The wallet reference and physical Android QA provider both registered a passkey and completed a verified assertion at a disposable relying party. |
| [W02](#openwallet-eligible-passkey-sync-evidence) | Device-bound passkeys and eligible sync | All where clients support passkeys | Desktop, mobile, extension | openWallet | Use an eligible synchronized credential on a second device and ensure device-bound material stays on its enrolled device. | [Passkeys][passkeys], [WebAuthn][webauthn] | Partial. The wallet reference synchronizes an eligible passkey to an enrolled second device and refuses device-bound export. |
| [W03](#openwallet-passkey-reference-and-handoff-preview-evidence) | Passkey reference and provider handoff | All, integrated profile | Extension, desktop, mobile, web where supported | openPass | Link an opaque wallet reference, reject account and origin mismatches, and preserve ordinary vault use while the wallet is disconnected. | [Passkeys][passkeys], [WebAuthn][webauthn] | Partial. The preview covers account and origin checks and wallet outage. Physical Android displayed and linked the wallet match through the local QA bridge and the test site accepted the passkey sign-in. |
| [W04](#openwallet-approved-passkey-exchange-evidence) | Passkey sharing, transfer and recovery | All where provider and platform support them | Eligible desktop and mobile providers | openWallet | Share, transfer and recover supported credentials through the wallet, reporting ineligible credentials without exporting raw keys. | [Passkeys][passkeys], [Export][export], [FIDO exchange][fido] | Partial. The wallet reference covers approved encrypted sharing, transfer between reference providers, and preauthorized recovery. |
| [W05](#openwallet-passkey-retirement-and-replacement-evidence) | Remove or replace a passkey | All where clients support passkeys | Wallet client, relying site | openWallet | Revoke or replace the wallet credential, guide relying-party deregistration, and verify unlinking the openPass reference alone leaves the wallet lifecycle unchanged. | [Passkeys][passkeys], [WebAuthn][webauthn] | Partial. Chromium verified separate replacement approval, refusal of the old link, and local unlink while the wallet credential remained usable. |

## Planned openPass features

These features are tracked alongside the parity checklist.

| Feature | Acceptance test | Status |
| --- | --- | --- |
| [Breach response](design.md#proposed-breach-response-on-mobile) | Review the evidence behind a private alert, mitigate affected accounts individually and resume history after a material update. Verify that a reported service breach alone never counts as confirmed credential exposure. | Proposed · S08 · Screens 24B–24D |
| [Automatic password upgrades](specs/password-manager-integrations/spec.md#requirement-automatic-password-upgrades) | Review all active saved logins, approve a bulk upgrade, and verify each supported site accepts its unique, randomly generated password at the maximum known compatible length. Continue through MFA when a valid code is available or the site confirms user verification. Guide the user through accounts that need a manual step. | Partial. Synthetic guarded submission, separate fresh sign-in verification, atomic vault promotion and owner-supplied MFA continuation passed hosted checks. Explicit encrypted code-to-login binding, synthetic linked-code continuation, migration relink safety and the browser picker passed the exact-head non-Apple hosted suite after an unchanged-head Firefox retry. No real-site adapter is qualified. |

## First standalone slice evidence

On November 30, 2026, the local implementation passed the following checks with a disposable provider and database. This evidence qualifies the specific browser subset of V01, V02, V07, V08, S01, S02, and S03.

- The normal standalone launcher passed a Chrome smoke run covering OIDC sign-in, personal-vault setup, lock and unlock, login save, search, explicit password reveal, edit, trash, version restore, and sign-out. The browser contacted only the standalone vault and the disposable identity provider. Vault writes contained encrypted envelopes.
- The automated openPass-code test at `tests/acceptance/standalone-vault.test.ts` exercised the HTTPS callback and browser crypto module, rejected same-tenant and cross-tenant access, checked concurrent version conflicts, and found no plaintext values in SQLite or its write-ahead log. It also rejected a wrong passphrase and ciphertext reassigned to a different record, revision, or field group.
- The implemented profile is for development. Shared roles, additional item types, the foundation design review, provider-held passkey sign-in, and production recovery qualification remain open. Passkey storage and lifecycle belong to openWallet.

## Standalone credential lifecycle evidence

The standalone Chromium workflow created a synthetic login by keyboard and found it by title. It explicitly revealed and concealed the original password, saved a replacement, and revealed the replacement. Moving the login to trash hid the reveal action and cleared the secret from the view. Restoring from trash recovered the replacement. Restoring version 1 recovered the original password. All five writes referenced the same item ID, and their request bodies contained neither password in plaintext. The browser used a disposable identity provider with openWallet disconnected. [Chromium acceptance fixture](https://github.com/opensoft/openPass-code/pull/64) · [Hosted run](https://github.com/opensoft/openPass-code/actions/runs/48081161094/job/147529282230)

The HTTPS acceptance fixture covers typed items including secure notes, identities, software licenses, addresses, payment cards, one-time codes, and recovery codes. The V02, V03, V07, and V08 rows retain their platform and feature gaps. [HTTPS acceptance fixture](https://github.com/opensoft/openPass-code/blob/e9f6e47a862b5a360b9b31b2dec0a2a7055ceb30/tests/acceptance/standalone-vault.test.ts)

## Standalone typed item evidence

On December 1, 2026, the standalone vault passed local Chrome acceptance against a disposable HTTPS identity provider. A user created secure notes, identities, and software licenses and found a note by its title. The browser showed protected values only after an explicit reveal or edit action and cleared them on conceal, selection, lock, and sign-out. Editing a note, restoring its original version from trash, and reopening an identity and software license preserved the record types and values. Requests went only to the vault and identity provider.

The HTTPS acceptance test round-tripped all three types by item ID through create, edit, trash, and restore, read the existing login format, and verified that item types and values were absent from SQLite, its write-ahead log, and audit records. V03 remains partial for desktop, mobile, and extension acceptance. [Implementation](https://github.com/opensoft/openPass-code/pull/11). [Automated acceptance test](https://github.com/opensoft/openPass-code/blob/b182d5356d20626cc1ef44c3a4a62420faef28b5/tests/acceptance/standalone-vault.test.ts). [Hosted tests](https://github.com/opensoft/openPass-code/actions/runs/46656721124).

## Standalone checkout evidence

On December 1, 2026, the standalone vault saved and reopened synthetic shipping addresses and payment cards. The HTTPS tests round-tripped both record types through editing, trash, and version restore. Item type, title, and protected values traveled to the vault in encrypted envelopes. The storage and audit checks found no test credential markers.

Chrome for Testing 159 filled representative shipping and card forms on the selected HTTPS origin. The disposable browser profile used a fixture-only host permission to invoke the extension handler. The run exercised standalone OIDC sign-in, explicit fill approval, one-time use, untouched unrelated, hidden, billing-only and populated fields, and refusal after a navigation within the same origin or to another origin. A second vault tab could not claim the request. This verifies the development browser slice. Desktop, mobile, broader extension qualification, and additional form layouts remain open. [Implementation and checks](https://github.com/opensoft/openPass-code/pull/12)

## Standalone one-time and recovery code evidence

On December 1, 2026, the standalone web vault accepted a manual Base32 setup key, generated a one-time code locally, and displayed the countdown. Chromium verified the exact code and rollover at a selected time step, concealed the setup key, and showed service-issued recovery codes only after explicit reveal. Switching items and locking cleared the output and stopped the code timer. The test also edited and restored recovery codes and checked that item writes contained ciphertext.

The automated suite passed all 18 RFC 6238 Appendix B vectors for SHA-1, SHA-256, and SHA-512. The HTTPS acceptance test exercised both encrypted record types through editing, trash, and restore, and checked SQLite, its write-ahead log, and audit rows for plaintext markers. QR or setup-URI enrollment and desktop, mobile, and extension qualification remain open. [Implementation and checks](https://github.com/opensoft/openPass-code/pull/13) · [RFC 6238 test vectors](https://www.rfc-editor.org/rfc/rfc6238.html#appendix-B)

## Standalone document and attachment evidence

On December 1, 2026, the standalone web vault saved and downloaded a document and a file attached to an existing secure note with openWallet absent. Chromium verified the exact filename and bytes, preservation after a title edit, removal from the current version, historical downloads, and restoration after trash. It also refused an oversized file and changed ciphertext and cleared a pending file selection when locked.

The HTTPS and storage tests accepted a 1 MiB file, rejected a larger ciphertext and other users' reads, and refused decryption under an unrelated key or a changed vault, item, or revision. They checked for plaintext filenames and file markers in storage and enforced the 16 MiB retained ciphertext quota atomically. Older versions and trash retain their files and count against that limit. Each version supports one attachment. Desktop and mobile acceptance and the broader file-size and attachment workflows remain open. [Implementation and checks](https://github.com/opensoft/openPass-code/pull/14)

## Standalone vault organization evidence

The standalone web vault passed local search over title, type, tags, and visible login fields. Chromium combined the search query with tag and favorite filters, saved and recalled a named collection, and verified rename and deletion. Definitions survived a lock and unlock. Lock cleared the visible filter data. Trash and restore preserved item tags and favorites. Protected values were absent from search results and vault writes carried ciphertext.

The HTTPS acceptance suite reopened an older login revision alongside an organized revision, refused another owner's or tenant's collection reads and writes, rejected a conflicting collection update, and detected altered or relabeled collection ciphertext. Storage and audit checks found no plaintext tag, collection name, or saved query markers.

This qualifies saved views in one personal web vault. Collections grouping eligible vaults across accounts and the desktop, mobile, and extension workflows remain open. [Implementation and checks](https://github.com/opensoft/openPass-code/pull/15) · [Baseline collections, favorites, and tags](https://support.1password.com/getting-started-windows/)

## Standalone archive and retention evidence

On December 2, 2026, the standalone web vault retained the same item ID through archive, unarchive, history restore, and trash restore. Chromium confirmed that archived records were absent from normal search and Favorites, and a separate checkout run refused a card archived in another vault tab before fill. Downloads matched the saved bytes after restoration.

The standalone API and storage tests verified owner-only archive changes, refusal at the 30-day deadline, and pruning of expired encrypted revisions and attachments on startup or item access. Legacy trash started its 30-day window on upgrade. The live database retained the audit records and an opaque marker that prevents reuse of the expired item ID. Archive retains history until the item is moved to trash and expires. This evidence covers the web vault. Desktop and mobile qualification remain open. [Implementation and checks](https://github.com/opensoft/openPass-code/pull/16)


## Standalone password workflow evidence

On December 2, 2026, the disposable Chromium profile ran the standalone vault with openWallet absent. The login editor generated a password locally at the selected length and character settings. Chromium generated within a registration form's native length limits, saved an encrypted login, and filled the new-password field. It captured a populated login, reviewed and saved an update as a new version, and filled the current-password and username fields. Lock cleared an unsaved capture. The browser observed only encrypted item writes and no unexpected network requests.

The browser tests rejected a different HTTPS origin, prior document after same-origin navigation, changed cross-origin form action, ambiguous forms, occupied password fields, and a mismatched username. Existing address and card fill passed in the same build. Automated tests covered exact HTTPS origin matching, generator bounds, and capture request scope, expiration, and replay. The disposable browser profile used a fixture-only loopback host permission to invoke the extension toolbar handler. [Implementation and checks](https://github.com/opensoft/openPass-code/pull/17)

This qualifies one development Chromium flow using a single top-level HTML form with explicitly labeled fields. Broader prompt coverage, inline password suggestions, multi-step and other unsupported form layouts, production extension qualification, and desktop and mobile support remain open. Passkey storage belongs to openWallet.

The V09 Chromium follow-up qualified the supported standalone extension flow for approved HTTPS top-level login forms. Hosted QA exercised exact-origin approval, a single explicit Save and Update, version and account checks, refusal after lock or approval withdrawal, and autofill of the current revision. The native picker and toolbar fallback passed in Chrome for Testing 120 on hosted Linux and current Chromium builds on Windows and hosted Linux. Navigation, including a same-document route change during the final vault read, form replacement, withdrawal, and stale revisions left the form blank and produced zero vault writes. These results support browser development qualification. Production extension distribution, unsupported form layouts, and native Windows and mobile AutoFill qualification remain open. Passkey custody remains in openWallet. [Chromium acceptance evidence](../archive/2026-12-08-improve-chromium-vault-capture/tasks.md#native-chromium-autofill-evidence) · [Chrome 120 and current Chromium checks](https://github.com/opensoft/openPass-code/actions/runs/48076991599/job/147514499379).

### Native toolbar capture with openWallet unavailable

**December 15, 2026 regression.** All three `tests/browser/standalone-native-autofill.mjs` cases passed locally on the [A03 candidate](#a03-trusted-device-acceptance) with Chromium 159.0.8154.6 and unpacked extension 0.1.1. With openWallet absent or unreachable, cancellation and dismissal wrote nothing. Save and Update wrote revisions 1 and 2 of one login. The native picker filled revision 2 only on confirmation and did not submit. Simulated popup refusal left the toolbar usable. Navigation, a same-document route change during the final read, form replacement, revision mismatch and withdrawn site access all prevented fill. Reopening the picker after withdrawal did not restore access.

The separate [hosted Chrome 120 fallback check](https://github.com/opensoft/openPass-code/actions/runs/49645679208/job/152904362221) passed on `fe6ca5e`, whose tree matched the pinned code `269e7e4`. At that point the A03 changes still needed local Chrome 120 and hosted qualification.

On December 12, 2026, a local candidate based on [code cc8f1f3](https://github.com/opensoft/openPass-code/commit/cc8f1f3c0bb9c4d6d65a45d36180b8a6f2c908f2) exercised temporary extensions on Windows with synthetic logins and a loopback vault. Each browser ran with openWallet absent and with an enrolled adapter that failed every provider request.

| Browser | Observed native toolbar behavior |
| --- | --- |
| Chrome for Testing 158.0.8127.107 and Chromium 159.0.8154.6 | Save and update each required one confirmation. Cancelling or dismissing wrote nothing. Native invocation and the fallback after simulated popup rejection also passed. |
| Microsoft Edge 159.0.4402.55 | Both capture runs confirmed one save and one update to the same item. This local run used a pre-granted loopback host permission and explicit site approval in the extension. |
| Brave 1.100.62 | The native toolbar preserved the pending offer across a missing tab URL. Keyboard and pointer confirmation passed, as did recovery from a dropped edit signal. |
| Firefox 162.0 | Keyboard confirmation saved and updated the login. A changed form and a neighboring origin were refused. Removing approval cleared the fill option. |

With the enrolled adapter offline, opening the saved item showed “OpenWallet unavailable”. The provider received only the lookup operation, contract version, correlation ID and exact origin. Toolbar lock cleared the picker. Unlock left the form blank. Explicit autofill placed the exact revision 2 username and password into the approved form without submitting it. Unlock and fill made no further provider requests.

The Chromium test distinguishes the read-only availability POST from a wallet save on the same route. It still rejects unexpected item writes. The separate Firefox run uses the native extension in headless Firefox. These local checks cover synthetic password logins. They leave signed distribution, physical device acceptance and released-provider qualification open.

#### Linux desktop and Chromium on the verified lock candidate

On December 17, 2026, local tasks 2.5, 2.9 and 5.2 used the archive of
`fe175418edb13c747db4c967b963f679cf048f81`. All 374 tracked files matched
after the runs. Each container had only loopback networking and used a
private virtual display.

The Linux desktop launcher refused unsafe addresses and profiles. In both
wallet states, absent and enrolled but unreachable, the owner signed in,
saved and reopened a login, locked and unlocked Personal, then recovered
in a fresh profile. Recovery ended the original session and preserved the
exact login. Sign-out survived reload.

Chrome for Testing 159.0.8154.6 and 120.0.6099.109 both passed the native
popup and fallback check on unpacked extension 0.1.1. The field control
opened the picker. Explicit fill matched revision 2. After a simulated
popup refusal the toolbar still worked, including the registered keyboard
shortcut on Chrome 120. Navigation, a same-document route change during
the final read, form replacement, a stale revision and withdrawal of site
approval each blocked fill.

The first Chrome 159 run passed four of five cases. The popup failed to
acknowledge fill after an offline-wallet lock and unlock. A fresh run of
the same five tests passed without changing the source or timeouts. One
save and one update wrote revisions 1 and 2 of the same item. Dismissal
and cancellation wrote nothing. Recovery blocked pending updates and fills.
Unlock and fill made no wallet calls.

Five of six diagnostic repeats filled both exact fields without a submission
or write. One stopped before the click because the toolbar did not report
an unlocked vault. The container clock stepped backward during both passing
and failing runs. In a disposable copy, stepping the vault page clock back
576 ms during the session check reproduced the missed acknowledgement.
That check and a three-second rollback both locked the vault with zero
field inputs, submissions or writes. A fresh unlock and selection filled
revision 2. The first run had no clock trace, so its cause remains unconfirmed.
The clock rollback diagnostic remains local to `fe17541`. Hosted
qualification of that exact revision remains unconfirmed. The following
run exercised the newer assembly pin.

#### Native toolbar on the phone kit candidate

**December 22, 2026 UTC. Tasks 2.9 and 5.2.** All eight native cases
passed on Linux with unpacked extension 0.1.1 in disposable headed
profiles. Each used Node 24.21.0, Xvfb and a container limited to loopback.
All 135 files in the test manifest matched the local source bytes inside
both containers. This rechecks the archived Chromium capture task 4.3.

| Browser | Result |
| --- | --- |
| Chrome for Testing 159.0.8154.6 | Seven passed, including explicit save, update, recovery and both Employee toolbar cases. |
| Chrome for Testing 120.0.6099.109 | One passed. After a simulated popup rejection the native keyboard shortcut opened the picker. The first run stopped before browser launch because the extracted directory was owner-only. The retry made the unprivileged container user the directory owner. |

Both browsers opened the action popup from the field and required
confirmation before filling revision 2. The toolbar stayed usable after
popup rejection. Same-origin navigation, a route change during the final
read, a replaced form and an obsolete revision 1 choice prevented fill.
Withdrawing the site's approval disabled Autofill even after reopening.

On 159, closing and cancelling made no writes. Save and Update produced
revisions 1 and 2 of the same item. Fill matched the second version and
did not submit. Recovery in another profile stopped stale update and
fill with no extra revision. With openWallet unreachable, the fixture
observed only origin lookups. It saw no requests for unlock or fill.

The [Employee tests](../add-organization-vault-custody/employee-acceptance.md#native-chromium-toolbar)
used Personal and two companies on one site. Search and fill used the
selected company. Switching companies discarded a pending return and
picker. Withdrawal cleared open search results and blocked pending save
and fill without changing either company's history.

| Local file | SHA-256 |
| --- | --- |
| `tests/browser/standalone-native-autofill.mjs` | `70ca7988e9767c37ba983b4c32f36bba3e492830bb6d3d1d6f36286d30b86a4f` |
| `tests/fixtures/employee-toolbar.mjs` | `f1a0b0a95c2815443194858b09d30b34d3a59dc9fabe44406d1eac23a9b0e28c` |

#### Hosted native toolbar on ef0159c

**December 20, 2026 UTC. Tasks 2.9 and 5.2.** The
[hosted Linux job](https://github.com/opensoft/openPass-code/actions/runs/50644111779/job/156270727081)
ran [the native fixture](https://github.com/opensoft/openPass-code/blob/ef0159c71f70205274c3b10a43e5b90304580bdc/tests/browser/standalone-native-autofill.mjs#L989-L1142)
with unpacked extension 0.1.1. Chrome for Testing 159.0.8154.6 and
120.0.6099.109 both opened the popup from the field control and filled
revision 2 after confirmation. Both retained a toolbar fallback when
the browser refused the programmatic popup. Chrome 120 used the
toolbar keyboard shortcut.

Both versions refused to fill after navigation, a same-document route
change during the final read, form replacement, a stale selection at
revision 1 or withdrawal of the site's exact-origin approval. Withdrawal
kept Autofill unavailable after reopening. This tests the extension's
site approval. The Chrome Web Store listing remains in draft.

**Local regression on the Android account candidate.** Five native popup
tests passed on Chromium 159.0.8154.6 with unpacked extension 0.1.1. The
field control and toolbar fallback filled revision 2. Navigation, a
same-document route change, form replacement, a stale selection and
withdrawal of site approval blocked filling. Recovery on another client
invalidated pending actions with openWallet absent or unreachable.
Chrome 120 evidence above applies to the hosted assembly pin.

#### Native toolbar after recovery in another profile

**December 17, 2026. Local checks for 2.9 and 5.2.** Code
`3855e0f53dc97f6a0d0b6f481af61d58aa5a000e` ran against a synthetic HTTPS
vault with an unpacked 0.1.1 extension and a separate browser for
emergency recovery. The fixture granted browser permission for one
loopback host. The test explicitly approved the exact site through the popup.

Chrome for Testing 159.0.8154.6 exercised all four recovery cases below.
Each started with a confirmed save and update of the same login and an
explicit fill matching revision 2. The old toolbar then stayed open while
a fresh browser profile recovered the vault.

| Pending action | openWallet absent | Enrolled provider unreachable |
| --- | --- | --- |
| Autofill | Scheduled check cleared the picker | Click rejected by session check |
| Update login | Click rejected by session check | Scheduled check cleared the confirmation |

- With no click, the next real 30-second policy check returned HTTP 401.
- For the stale clicks, the fixture blocked the scheduled check.
  Each action's own session request returned HTTP 401.
- The original toolbar showed **Signed out**, cleared its badge, removed
  the login details and offered no fill. The empty form stayed blank.
  The pending update left the typed fields intact. No form submitted
  and no stale action attempted an item write. The recovered vault
  still held revisions 2 and 1 with the exact current password.
- The first fixture missed the kit checkbox in the toolbar profile.
  A later attempt missed the download event and the following fixture
  could not bind the port. The final setup used a separate profile,
  waited for the download and keyboard action together and checked
  the saved-kit confirmation before activating the kit.

All five current Chrome cases and the separate Chrome 120.0.6099.109
case passed in an isolated Linux display. Both versions verified the
480 CSS pixel popup, field invocation, toolbar fallback, navigation,
form replacement, permission withdrawal and stale revision refusal.
Chrome 120 used its toolbar shortcut after simulated popup rejection.
Only Chrome 159 exercised recovery in the native popup.

One Chrome 120 run timed out waiting for the first saved item heading
before it reached the popup. Three clean profiles passed on that
intermediate tree. Both browsers passed together after the kit fixture
change. The first Chrome 120 timeout remains unexplained.

The same candidate passed TypeScript, 12 web recovery and credential
rotation checks on Windows across Chromium, Edge and Firefox, both Linux
desktop launcher checks and 26 offline workflow checks. The two Linux
cases also verified that recovery closed the Personal picker and cleared
the original identity and password. These local results cover synthetic
data only. Hosted checks and physical device acceptance remain separate.

### Microsoft Edge extension development evidence

Hosted Windows Server 2025 ran installed Microsoft Edge `158.0.4370.45` with unpacked openPass extension `0.1.1` from code `769af4fa23190d6b363989dfd7e1f6067f3b9f1c`. A disposable browser profile used a standalone HTTPS loopback vault, a synthetic identity provider, and no openWallet provider. The fixture loaded the extension through the local DevTools pipe and scoped its browser host permission to the test site. The popup still required approval of the exact site before fill.

The field control opened the native popup, and explicit confirmation filled the exact revision 2 login without submitting the form. When Edge dismissed a popup before confirmation, the fixture verified that the form remained blank and reopened a fresh picker. The native toolbar picker still worked when the fixture simulated rejection of the field-initiated popup. The toolbar recovered from an unanswered vault state check. Same-origin navigation, a route change during the vault read, replacement of the form, a stale revision, and withdrawal of site approval all blocked the applicable fill. Blocked forms stayed blank, and the fixture observed zero vault writes. [Implementation PR](https://github.com/opensoft/openPass-code/pull/100) · [Hosted Edge job](https://github.com/opensoft/openPass-code/actions/runs/48290662235/job/148256971486)

A second hosted Edge scenario ran code `769af4fa23190d6b363989dfd7e1f6067f3b9f1c` in its own disposable profile. An unapproved site offered no save, and review exposed the site and account while keeping the password hidden. Cancelling and dismissal before confirmation attempted zero vault writes. One **Save login** confirmation wrote revision 1 and one **Update login** confirmation wrote revision 2 to the same item. The vault showed one saved login. Autofill in a fresh document used the exact revision 2 username and password without submitting the form. [Hosted Edge save and update scenario](https://github.com/opensoft/openPass-code/actions/runs/48290662235/job/148256971486)

A third scenario used the unmodified optional host permissions from the development manifest in a fresh Edge profile. The runner found Edge's browser-owned prompt for the synthetic loopback host and selected **Deny**, then reopened the popup and selected **Allow** on a fresh request. Denial left the browser permission and openPass approval absent. Allow granted browser access to the host, while openPass approved only the tested HTTPS origin. A login form on a second port of the same host offered no autofill and stayed blank. Turning off approval removed the browser permission and kept autofill unavailable after reopening. [Hosted Edge permission scenario](https://github.com/opensoft/openPass-code/actions/runs/48290662235/job/148256971486)

Hosted Windows Server 2025 also ran the unpacked Edge extension from code `8957f5c4e080274561126aacbca6500dfbe0a3f4` with signed portable NVDA `2026.3.2`, an isolated profile, and a standalone loopback vault. With **Tab** and **Enter**, the tester approved the exact origin, opened the saved-login picker from the toolbar, and confirmed autofill in both the field-initiated native popup and the toolbar picker. NVDA queued the site approval label, the toolbar picker action, and the fill action and success message on both paths. Each fill used the exact revision 2 login, with zero form submissions and zero vault writes. The probe recorded only fixed marker names and detected neither complete synthetic protected value in queued speech. A follow-up run on `416ebb59b5ad7c6379ade7e740a3b1977fdd8263` missed the toolbar fill success announcement. [Initial hosted Edge NVDA job](https://github.com/opensoft/openPass-code/actions/runs/48292063135/job/148261832405) · [Follow-up Edge NVDA job](https://github.com/opensoft/openPass-code/actions/runs/48293473065/job/148266710117)

The candidate `1299b4502e1e187c2a2e0eedbb759a84664a052a` moves keyboard focus to the popup status before hiding the autofill control. Hosted Edge `158.0.4370.45` with NVDA `2026.3.2` passed all three scenarios. NVDA announced the autofill result in both popup paths. The operator also used **Tab** and **Enter** to review a synthetic login and confirm **Save login** and **Update login**. NVDA queued both confirmation labels and their success messages. The first write created revision 1, the second wrote revision 2 of the same item, and cancelling a review attempted zero writes. In Edge's browser-owned prompt, Windows accessibility automation focused each choice in the identified browser process. NVDA announced both the denial and approval choices before they were invoked. The test verified permission denial, grant, exact-origin isolation, and removal. The marker probe detected no complete synthetic password or vault passphrase. Store distribution remains open. [Hosted Edge NVDA job for the focus fix](https://github.com/opensoft/openPass-code/actions/runs/48294133370/job/148268963721)

## Standalone offline login evidence

On December 2, 2026, two disposable Chromium profiles signed in to the same standalone vault with openWallet absent. One opted in, disconnected, reopened the offline page from its static cache, rejected a wrong passphrase, and saved two encrypted edits locally. The other changed one of the same logins online. On reconnect the independent edit synchronized, the concurrent server revision remained intact, and the local conflict could be opened and saved as a separate login. Both profiles then read the same resulting records. The browser retried an already committed write after its reply was interrupted and created only one copy.

The automated tests cover the exact 24-hour boundary, backwards clock refusal, wrong-vault sync refusal, exact ciphertext replay, concurrent version checks, and archived, attached, trashed, or expired items. Browser storage held encrypted envelopes and a wrapped vault key. Cached responses were limited to the static offline page and its assets. Both explicit sign-out and an authentication denial in a separate online tab cleared visible values and suspended offline unlock even after a subsequent disconnect. [Implementation and checks](https://github.com/opensoft/openPass-code/pull/18)

The browser-clock limit applies to an ordinary browser profile. A disconnected copy cannot observe server revocation, and a person who controls the device or extracted ciphertext can bypass the client timer. Restoring access or uploading drafts requires the same vault and a live session. See the [typed item evidence](#standalone-offline-item-evidence) for the newer Chromium scope. The [S04 evidence](#standalone-trusted-browser-evidence) covers standalone browser enrollment and removal. Passkey storage belongs to openWallet.


## Standalone offline item evidence

The first typed-item run used two disposable Chromium profiles to edit a secure note, an identity, and a one-time code offline. Browser storage contained encrypted drafts. Locking cleared the revealed fields and unlocking restored the pending drafts. On reconnection the independent edits synced, and the local secure-note conflict became a separate item while the online version stayed intact. [Typed offline acceptance](https://github.com/opensoft/openPass-code/pull/66) · [Hosted run](https://github.com/opensoft/openPass-code/actions/runs/48085923564/job/147546270242)

The document run downloaded an original file offline and saved a replacement while a second profile edited the online document to use a different file. Sync preserved both versions. After recovering the local edit as a new document, the browser reopened both records and verified the filename and bytes of each file. An independent note edit retained its unchanged attachment. Browser storage contained no plaintext file names or tested file bytes. The server tests accepted exact retries of both ciphertexts and refused altered or omitted attachments and a removed enrollment. [Document and attachment acceptance](https://github.com/opensoft/openPass-code/pull/67) · [Hosted run](https://github.com/opensoft/openPass-code/actions/runs/48088574552/job/147555673095)

The hosted Chromium regression advanced the browser past its 24-hour offline access deadline and resumed the view. Expiry cleared the revealed field and a fresh offline view refused the expired copy. Directory suspension still locked the vault and preserved encrypted drafts for authorized recovery. [Offline deadline fix](https://github.com/opensoft/openPass-code/pull/85) · [Hosted run](https://github.com/opensoft/openPass-code/actions/runs/48138542209/attempts/2)

The original [login fixture](#standalone-offline-login-evidence) covers interrupted replies and browser revocation limits. Shared vaults stay online. Additional browser and native client qualification and production rollout remain open. Passkey custody stays in openWallet.

### Offline reconnect across browsers

On December 12, 2026, the local task 2.9 test used disposable Windows profiles and a loopback personal vault with openWallet unavailable. It withheld the browser's online notification while restoring network access. On [the original code](https://github.com/opensoft/openPass-code/commit/25b0dcdce8c747d6f382e0a0730b8afcc8ed32c8), Chromium, Edge and Firefox did not return to the unlock prompt after the next simulated 30-second device check.

With the local fix, each browser detected the transition after observing the offline state. The next device check locked the view and removed the password field. Selecting **Sync with online vault** before the next check also locked the view and sent no update request. Both paths preserved the encrypted drafts. The device check left the offline deadline unchanged. The user could unlock again and see the pending edit.

Chromium 159.0.8154.6, Edge 159.0.4402.55 and Playwright Firefox 159.0 each passed three scenarios covering reenrollment under an online-only policy, offline edits and attachment conflicts, and offline expiry and directory suspension. These runs used browser clocks for the deadlines. The [hosted browser checks](#hosted-vault-network-and-session-checks) also passed. Signed native client acceptance remains open.

#### Offline edits after enrollment suspension

On December 12, 2026, a local test-only change against [code cc8f1f3](https://github.com/opensoft/openPass-code/commit/cc8f1f3c0bb9c4d6d65a45d36180b8a6f2c908f2)
extended the online-only policy scenario in `tests/browser/standalone-accessibility.mjs`.
The first three browsers used that test change. The [Brave follow-up](#brave-on-windows) also included the wallet compatibility fix. Each browser ran the scenario twice on
Windows with a disposable HTTPS vault. The first run omitted openWallet. The
second used an enrolled adapter that failed every lookup.

| Browser | No adapter | Enrolled adapter offline | Broader offline and shared vault suite, including these two cases |
| --- | --- | --- | --- |
| Chromium 159.0.8154.6 | Passed | Passed | 6 of 6 |
| Edge 159.0.4402.55 | Passed | Passed | 6 of 6 |
| Firefox 159.0 | Passed | Passed | 6 of 6 |
| Brave 1.100.62 | Passed | Passed | 6 of 6 |

The owner enabled offline access, disconnected, reloaded, unlocked and edited
a login. A missed reconnect notification did not allow a write. Switching to
online-only mode refused offline enrollment, device validation and sync while
preserving the encrypted draft. The owner could still open the online vault.

After the policy allowed offline access again, the owner explicitly enrolled
the browser again. The server observed one update marked offline with the
new device proof. The same item reached revision 2, the draft queue emptied
and the online vault revealed the original password. In the outage case, the
adapter observed fresh origin-only lookups before and after this workflow.
No handoff was attempted.

The other four cases per browser exercised attachment conflicts, expired
sessions, shared vault policy changes and directory suspension. These local
results cover the web vault. Signed native acceptance is tracked separately.

## Standalone accessible client evidence

The Chromium development profile used a disposable identity provider, HTTPS vault, and login page with openWallet absent. The browser test used keyboard navigation to enter the vault, set a passphrase, search, edit and cancel, restore an item from trash, lock, and detect an incorrect passphrase. It verified result counts and keyboard focus, and checked the status and error state in Chromium's accessibility tree. axe reported zero violations for the selected WCAG A and AA rules on the exercised views. The test verified reflow at 320 CSS pixels and a 44 CSS pixel lock target. [Implementation and checks](https://github.com/opensoft/openPass-code/pull/19) · [WCAG 2.2][wcag22]

| Client | Verified in this slice | Open qualification |
| --- | --- | --- |
| Chromium web vault | Keyboard sign-in, unlock, search, item actions, trash restoration, offline unlock and editing. [Hosted Chromium web vault with NVDA](#chromium-web-vault-nvda-development-evidence) verified the main standalone workflow and spoken feedback. [Hosted Keycloak account recovery](#keycloak-sign-in-account-recovery) restored sign-in while preserving the vault passphrase requirement. | Other configured identity providers. |
| Chromium development extension | A user-assignable activation command is registered. The [hosted native popup fixture](https://github.com/opensoft/openPass-code/actions/runs/48081161094/job/147529282230) exercised field invocation and the Chrome 120 toolbar keyboard fallback, with explicit fill approval. [Hosted Chromium with NVDA](#chromium-native-popup-nvda-development-evidence) verified keyboard confirmation and spoken feedback in the native popup. | Broader browser and form layouts. |
| Windows | [The published executable](#windows-desktop-development-evidence) passed hosted standalone sign-in, save and search, lock, unlock, recovery, and sign-out in its Edge app windows. [NVDA](#windows-nvda-development-evidence) queued the expected vault control and status announcements. | Native autofill, OS-backed unlock, signed distribution, and broader Windows accessibility qualification. |
| Android | [Android 16 emulator](#android-emulator-acceptance) and [physical Android 17](#physical-android-standalone-vault-acceptance) passed Home Screen installation, sign-in, background lock, and emergency-kit recovery. [Motorola Android 12](#motorola-android-12-home-screen-acceptance) also passed sign-in, save, lock, unlock and recovery from its existing icon. [TalkBack on Android Chrome](#android-chrome-talkback-development-evidence) announced the main standalone vault controls. The [signed native provider on Motorola](#motorola-android-12-autofill) filled the approved test app, exposed the picker label in both themes and withheld suggestions on ambiguous and mixed WebView forms. | Qualify the release artifact, distribution and rollout. |
| iPhone | [Physical iPhone](#physical-iphone-standalone-vault-acceptance) passed Home Screen installation, sign-in, background lock, and emergency-kit recovery. | [Signed native Password AutoFill acceptance](#iphone-password-autofill-development), rollout, and VoiceOver. |
| Firefox | [Firefox standalone web vault evidence](#firefox-standalone-development-evidence) covers sign-in, save and search, lock, recovery, sign-out, offline behavior, and keyboard navigation with NVDA. [The temporary Firefox extension](#firefox-toolbar-extension-development-evidence) passed hosted toolbar save, update, and autofill. | Signed Firefox Add-ons distribution, broader screen-reader coverage and additional browser and form layouts. |
| macOS Safari standalone web vault | [Hosted Safari acceptance](#macos-safari-standalone-development-evidence) passed sign-in, save and search, lock and unlock, offline editing and sync, conflict recovery, emergency-kit recovery, and sign-out. VoiceOver verified sign-in, search and lock on the earlier fix candidate. The current pin contains the search change. | VoiceOver rerun on the current pin, Safari extension and OS-generated reconnect-event coverage. |
| [Microsoft Edge development extension](#microsoft-edge-extension-development-evidence) | Installed Edge passed the native field and toolbar popup paths, explicit fill of the exact saved revision, and refusal after navigation, form replacement, a stale revision, or site-approval withdrawal. The hosted NVDA fixture exercised keyboard interaction and spoken popup feedback. [Hosted Edge job](https://github.com/opensoft/openPass-code/actions/runs/48327829504/job/148387700144) | Signed store distribution and broader sign-in forms. |
| [Brave development extension and web vault](#brave-development-extension-and-web-vault) | The same combined candidate passed the native popup and autofill invalidation checks in Brave, plus standalone vault and extension workflows. [Hosted Brave job](https://github.com/opensoft/openPass-code/actions/runs/48327829504/job/148387699876) | Brave-specific screen-reader coverage and signed distribution. |
| [Linux desktop](#linux-desktop-development-evidence) | The shipped launcher opened a private Chromium app profile. The hosted vault fixture passed sign-in, save and search, lock and unlock, emergency-kit recovery of the exact saved password in a fresh profile, and sign-out after reload. [Hosted Linux job](https://github.com/opensoft/openPass-code/actions/runs/48317181578/job/148349635540) | Linux screen-reader and distribution qualification. |
| [macOS desktop](#macos-desktop-development-evidence) | The built app bundle opened a private browser profile. The hosted vault fixture passed sign-in, save and search, lock and unlock, emergency-kit recovery of the exact saved password in a fresh profile, and sign-out after reload. [Hosted macOS job](https://github.com/opensoft/openPass-code/actions/runs/48317181578/job/148349634910) | VoiceOver through the macOS launcher and signed distribution. |
| Other browsers, desktop platforms, and watchOS where applicable | Qualification open. | Applicable sign-in, unlock, search, fill, recovery, and platform-specific accessibility checks. |

Account recovery remains separate from trash restoration. Passkey storage belongs to openWallet.

### Brave development extension and web vault

Hosted Ubuntu 24.04 ran Brave `1.100.62` with unpacked openPass `0.1.1` from code `e07161d2a7693de4c423e3f24cdb194a2c5eeefe`. The runner verified the official package digest and used disposable profiles with a loopback vault, synthetic identity provider, and no openWallet provider. [Brave release](https://github.com/brave/brave-browser/releases/tag/v1.100.62) · [Hosted Brave job](https://github.com/opensoft/openPass-code/actions/runs/48295504124/job/148273709346)

The native field popup and toolbar fallback both filled the exact revision 2 login after confirmation, with zero submissions or vault writes. The fixture rejected a fresh document after navigation, a route change during the final vault read, a replaced form, a stale revision, and withdrawn exact-origin approval. Its browser host permission was pre-granted for loopback, and openPass still required approval for the specific origin.

The standalone keyboard and accessibility suite covered sign-in, search, item editing, lock and unlock, and emergency-kit recovery in a fresh Brave profile. The same suite exercised explicit save and update through the extension popup document and verified a single item with two revisions. Passkey storage stays in openWallet. [Implementation and checks](https://github.com/opensoft/openPass-code/pull/101)

The follow-up on code `60acf2021c833305f54f50911916dcd5140314b0` opened Brave's native toolbar popup and used keyboard focus and **Enter** for review, save, and update. An unapproved site offered no review. The confirmation showed the exact origin and account and kept the password out of the visible text and input values. Closing and cancelling attempted zero vault writes. One **Save login** confirmation created revision 1. One **Update login** confirmation wrote revision 2 to the same item. The fresh form autofilled revision 2 without submitting. The earlier pointer attempt stopped before confirmation. The [combined popup run](https://github.com/opensoft/openPass-code/actions/runs/48327829504) subsequently verified both keyboard and pointer confirmation. Browser-owned permission prompts, screen-reader speech and distribution remain separate for Brave. [Keyboard capture job](https://github.com/opensoft/openPass-code/actions/runs/48297428618/job/148280447673)

#### Brave on Windows

On December 12, 2026, the local candidate based on [cc8f1f3](https://github.com/opensoft/openPass-code/commit/cc8f1f3c0bb9c4d6d65a45d36180b8a6f2c908f2) ran `npm run test:a11y` in headless [Brave 1.100.62](https://github.com/brave/brave-browser/releases/tag/v1.100.62) on Windows. The x64 archive matched the published SHA-256. Windows validated the Brave Software signatures on the executable and browser library. The browser reported Chromium 158.0.8127.108 and the vault confirmed the Brave runtime.

All 22 cases passed, matching the Chromium case list. They covered the web vault, keyboard navigation, the extension popup document, [migration](#migration-with-openwallet-unavailable), offline enrollment and sync, session expiry, sharing and recovery. Both missing and unreachable wallet configurations passed the migration, offline re-enrollment and emergency recovery cases. Incompatible lookup versions and the malformed scalar capability left password access and the original handoff available.

The proposed Brave workflow runs the full web suite and retains the separate headed native popup step. This local run used temporary profiles and loopback fixtures. Hosted Ubuntu results for the revised workflow and native browser UI require separate evidence.

### Standalone client entry points at 8174570

The [December 14 non-Apple run](https://github.com/opensoft/openPass-code/actions/runs/49324935952)
used [code 6aa2592](https://github.com/opensoft/openPass-code/commit/6aa2592c89dc77358f63f1dc4c7daf7884640826).
Its tree `43845e0be0ebad83de337925fb13562d461d0984` matches
[the pinned code](https://github.com/opensoft/openPass-code/commit/5f69f7a92ad214128cf9840231eca9af8944918e).
The links below identify the jobs that ran the checks. The checks in both
wallet states used no openWallet adapter in one run and an enrolled but
unreachable adapter in the other. Fixture-backed handoff checks do not
qualify a released wallet provider.

| Entry point | Observed standalone workflows |
| --- | --- |
| [Chromium](https://github.com/opensoft/openPass-code/actions/runs/49324935952/job/151784206779) and [Brave](https://github.com/opensoft/openPass-code/actions/runs/49324935952/job/151778095291) web vault | Both wallet states passed provider-held passkey sign-in, migration, support guidance and emergency-kit recovery. The wider suites passed offline synchronization, shared vault operations, lock and session expiry. |
| [Edge](https://github.com/opensoft/openPass-code/actions/runs/49324935952/job/151778096217) and [Firefox](https://github.com/opensoft/openPass-code/actions/runs/49324935952/job/151778095937) web vault | Both wallet states passed migration, onboarding and support, recovery, and suspension of offline access. Both browsers also passed the 24 incident recovery and sign-out cases. |
| [Windows executable and Edge app](https://github.com/opensoft/openPass-code/actions/runs/49324935952/job/151778095937) | The launcher opened the selected vault. Keyboard vault use, recovery and sign-out passed in both wallet states. |
| [Linux desktop](https://github.com/opensoft/openPass-code/actions/runs/49324935952/job/151784206779) | Both wallet states passed the isolated launcher test, including sign-in, save, search, lock, unlock, kit recovery and sign-out. |
| Native popup in the four browsers above | Save, update and fill worked without a responding wallet. The Firefox test rejected a changed form and a neighboring origin. Chromium, Edge and Brave verified revision 2 and no form submission. Chrome 120 separately passed the fallback and invalidation check. |
| Edge with NVDA | Browser [permission choices](https://github.com/opensoft/openPass-code/actions/runs/49324935952/job/151778095890), [save and update](https://github.com/opensoft/openPass-code/actions/runs/49324935952/job/151778096020) and [keyboard autofill](https://github.com/opensoft/openPass-code/actions/runs/49324935952/job/151778096156) were announced. |
| Android mobile web | [Hosted Chromium](https://github.com/opensoft/openPass-code/actions/runs/49324935952/job/151784206779) and the [extracted candidate](#standalone-source-candidate-8174570) passed both emulated Pixel 7 cases, including install assets, save, background lock, recovery and Android transfer checks. |
| Android native Autofill | The [signed Motorola QA test](#motorola-android-12-autofill) used no wallet service. It covered import, approved fill, cancellation, refusal, expiry, removal, themes and unsupported forms. Its Android source tree matches this pin. The [hosted build](https://github.com/opensoft/openPass-code/actions/runs/49324935952/job/151778096365) did not install a production-signed app. |

The [local Android sign-in test](#android-mobile-sign-in-rehearsal-at-8174570)
also checked refusal, help and retry against the selected source.

The [earlier Samsung test](#physical-android-standalone-vault-acceptance)
predates the web vault changes. The [Motorola Home Screen run at f56a493](#motorola-android-12-home-screen-acceptance)
covers the updated vault on a later assembly than this matrix. Tasks 2.5
and 2.9 remain open for the other client and wallet conditions. Apple testing
remains deferred.

### Hosted standalone checks at assembly 3dd02f5

The [merged code](https://github.com/opensoft/openPass-code/commit/fccc1e5de092da618dcba1f59600b347569e841a)
pinned by [assembly 3dd02f5](https://github.com/opensoft/openPass/commit/3dd02f5e2e7646f3fb3bf12e11c385feb234577a)
and [the manually tested head](https://github.com/opensoft/openPass-code/commit/ffe0ffa71006bc1f52333e14301d44e3a82d6033)
have the same Git tree, `d50e5ecf8535e8c0724272735d2855f52a8ac65f`.
The [push run](https://github.com/opensoft/openPass-code/actions/runs/49069203951)
passed six jobs. The [manual run](https://github.com/opensoft/openPass-code/actions/runs/49063677917)
passed twelve, including the scenarios omitted on push. The results below
come from individual job logs for that tree. They predate the local Java
importer and incident recovery browser tests.

| Entry point | Verified human workflows |
| --- | --- |
| Web vault in [Chromium](https://github.com/opensoft/openPass-code/actions/runs/49069203951/job/150938584509), [Edge](https://github.com/opensoft/openPass-code/actions/runs/49069203951/job/150938584293), [Firefox](https://github.com/opensoft/openPass-code/actions/runs/49069203951/job/150938584491) and [Brave](https://github.com/opensoft/openPass-code/actions/runs/49063677917/job/150920917754) | Each browser passed onboarding and help, login recovery, migration and fresh enrollment after online-only policy in both wallet conditions. Separate standalone cases passed offline sync and attachment conflict recovery, session expiry, directory suspension and shared policy changes. |
| [Windows executable](https://github.com/opensoft/openPass-code/actions/runs/49069203951/job/150938584491), [Linux launcher](https://github.com/opensoft/openPass-code/actions/runs/49069203951/job/150938584509) and [macOS application](https://github.com/opensoft/openPass-code/actions/runs/49069203951/job/150938584547) | Sign-in, save, search, lock, unlock, replacement-profile recovery and sign-out passed with no adapter and with an enrolled adapter offline. The macOS app used Chromium. |
| Native extension popups in those four browsers | Save, update and fill passed in both wallet conditions. With the adapter offline, unlock and fill needed no wallet call. The Edge NVDA jobs passed [permission choices](https://github.com/opensoft/openPass-code/actions/runs/49063677917/job/150920917828), [capture](https://github.com/opensoft/openPass-code/actions/runs/49063677917/job/150920917853) and [autofill](https://github.com/opensoft/openPass-code/actions/runs/49063677917/job/150920917890). |
| [Mobile web vault](https://github.com/opensoft/openPass-code/actions/runs/49069203951/job/150938584509) | Both wallet conditions passed installability, save, background lock and recovery with Pixel 7 emulation. Both stale exports were refused. |
| Native development builds | [Android](https://github.com/opensoft/openPass-code/actions/runs/49069203951/job/150938584608) passed lint and debug build only. [iPhone](https://github.com/opensoft/openPass-code/actions/runs/49069203951/job/150938584585) passed Swift transfer, simulator import and removal and the unsigned device build. The iPhone simulators passed [Safari fill](https://github.com/opensoft/openPass-code/actions/runs/49063677917/job/150920917967) and [expiry](https://github.com/opensoft/openPass-code/actions/runs/49063677917/job/150920917944). |

The Linux job also passed typecheck, 135 of 136 Node tests with one skip,
the separate SSH loopback case, all 23 Chromium browser cases and both
current Chromium and Chrome 120 popup checks. The browser migration cases
tested the supported non-passkey formats. Passkeys stayed in openWallet.
Task 2.9 stays open for remaining platform checks. These runs did not
exercise the standalone macOS Safari web vault or signed native phones.

### Sign-out and password rotation at 1f34719

On December 13, 2026, [code #111](https://github.com/opensoft/openPass-code/pull/111)
at [1f34719](https://github.com/opensoft/openPass-code/commit/1f34719e37f142c37b7e21e23abfb37d22caadd9)
passed all four [PR jobs](https://github.com/opensoft/openPass-code/actions/runs/49141978741)
and all eight [manual jobs](https://github.com/opensoft/openPass-code/actions/runs/49141994424)
on the first attempt. Both workflows skipped Apple jobs.
[SonarCloud](https://github.com/opensoft/openPass-code/runs/151169068458)
passed the quality gate. It reported 26 findings across the draft, up from
[24](https://github.com/opensoft/openPass-code/runs/151149659455). The new
findings concern complexity in the vault startup handler and a sequential
test assertion. SonarCloud reported zero security hotspots, 0% duplication
and 0% coverage on new code. The test counts below come from runner logs.

- **Sign-out across tabs.** [Chromium](https://github.com/opensoft/openPass-code/actions/runs/49141994424/job/151168837309),
  [Edge](https://github.com/opensoft/openPass-code/actions/runs/49141994424/job/151168837024)
  and [Firefox](https://github.com/opensoft/openPass-code/actions/runs/49141994424/job/151168837218)
  each passed 24 recovery and sign-out tests. Each browser delayed four
  personal vault responses (session, travel, vault, recovery requests) and
  two shared vault responses (session and vault list). Each response arrived
  in two tests, once during sign-out and once after it finished. Late replies
  left the vault locked and kept sign-in hidden until sign-out finished.
  The signed-out session returned HTTP 401 in every case.
- **Incident recovery.** The [standalone backup test](https://github.com/opensoft/openPass-code/blob/1f34719e37f142c37b7e21e23abfb37d22caadd9/tests/acceptance/standalone-vault-backup.test.ts)
  showed that changing the vault data key left an exposed password valid at
  a synthetic HTTPS service. The service rejected an unauthorized rotation.
  After authorized rotation, the restored archived login retained its
  attachment. Recovery with the replacement kit preserved the revision 3
  password. The service accepted it and rejected both older passwords.
  The [Linux PR job](https://github.com/opensoft/openPass-code/actions/runs/49141978741/job/151168782892)
  passed 135 of 136 Node tests and passed the skipped SSH case separately.
  Local Windows checks passed 134 of 136, skipping SSH and Git signing.
  Both environments passed the synthetic broker exercise.
- **Other clients.** [Android](https://github.com/opensoft/openPass-code/actions/runs/49141994424/job/151168837299)
  passed debug lint and assembly. Isolated Edge NVDA jobs verified
  [permission choices](https://github.com/opensoft/openPass-code/actions/runs/49141994424/job/151168837275),
  [capture](https://github.com/opensoft/openPass-code/actions/runs/49141994424/job/151168837264) and
  [autofill](https://github.com/opensoft/openPass-code/actions/runs/49141994424/job/151168837158).
  Save and Update wrote revisions 1 and 2 to one item. Both keyboard
  entry points filled revision 2 without submitting.
  [Brave](https://github.com/opensoft/openPass-code/actions/runs/49141994424/job/151168837241)
  passed four extension cases and 23 vault checks. The
  [mobile checks](https://github.com/opensoft/openPass-code/actions/runs/49141978741/job/151168782892)
  passed two Pixel 7 emulation scenarios, two Android transfer round trips
  and eight refusal tests with Apple exports disabled.

This evidence advances tasks 2.9 and 5.2. The later [Motorola run](#motorola-android-12-autofill)
covers the signed Android 12 QA build. Release acceptance still needs
rotation at the affected services, a staffed support exercise and independent
assessment. Integrated acceptance awaits released openWallet contracts.
Standalone access remains independent and openWallet retains passkey custody.

### Non-Apple candidate f8874e9

[PR #111](https://github.com/opensoft/openPass-code/pull/111) at
[f8874e9](https://github.com/opensoft/openPass-code/commit/f8874e9d857511e6eccf922fa0857f2652aadbf1)
makes Apple checks opt-in for future releases. Both the
[PR workflow](https://github.com/opensoft/openPass-code/actions/runs/49135876090)
and the [manual workflow](https://github.com/opensoft/openPass-code/actions/runs/49135898613)
skipped the Apple jobs on December 13, 2026. The Chromium mobile test also
omitted Apple assets and iPhone exports. [SonarCloud](https://github.com/opensoft/openPass-code/runs/151149659455)
passed.

All eight manual jobs passed. [Windows and Firefox](https://github.com/opensoft/openPass-code/actions/runs/49135898613/job/151149471002)
passed the desktop, sign-out, incident recovery and offline checks. The
[first PR run on Edge](https://github.com/opensoft/openPass-code/actions/runs/49135876090/job/151149394380)
closed the popup with both fields empty and no submission. The
[manual Edge job](https://github.com/opensoft/openPass-code/actions/runs/49135898613/job/151149471012)
and the [isolated rerun](https://github.com/opensoft/openPass-code/actions/runs/49135876090/job/151151586255)
both filled the exact revision 2 login on unchanged code. The cause of the
first failure remains undetermined.

- The [Linux job](https://github.com/opensoft/openPass-code/actions/runs/49135898613/job/151149470970)
  passed 135 of 136 Node cases in the main suite, then passed the skipped
  SSH case separately. [Brave](https://github.com/opensoft/openPass-code/actions/runs/49135898613/job/151149470667)
  passed all four extension cases and all 23 vault checks.
- [Android](https://github.com/opensoft/openPass-code/actions/runs/49135898613/job/151149471215)
  passed hosted debug lint and assembly. The isolated Windows release build
  used the 24 Android files from this commit. Release lint went from ten
  warnings to zero issues after adding adaptive and monochrome icons and
  moving 25 strings into resources. The unsigned development APK passed
  integrity and alignment checks. Its manifest requires the Autofill binding
  permission, keeps the fill activity private and disables cleartext traffic.
  Both cloud backup and device transfer exclude all nine storage domains.
- [Chromium with Pixel 7 emulation](https://github.com/opensoft/openPass-code/actions/runs/49135898613/job/151149470970)
  ran without openWallet and with an unreachable wallet. The Java importer
  verified downloads at revisions 1 and 3. Two concurrent password edits,
  locking, permission withdrawal and session replacement each prevented
  an export. The reopened vault used the latest password.
- Edge NVDA passed [permissions](https://github.com/opensoft/openPass-code/actions/runs/49135898613/job/151149471001),
  [capture](https://github.com/opensoft/openPass-code/actions/runs/49135898613/job/151149470959)
  and [autofill](https://github.com/opensoft/openPass-code/actions/runs/49135898613/job/151149470995).
  Cancel and close performed zero writes. Save and Update produced revisions
  1 and 2 on one item. Both keyboard entry points filled revision 2 without
  submitting the form.

On Windows, type checking passed and 134 Node tests passed. Windows skipped
the Linux-only SSH and Git signing cases. All 26 workflow fixture tests and
the synthetic broker exercise passed. The latter checked exact-version custody,
request binding, grant loss, revocation and audit correlation without live
access. Digest-verified openWallet development fixtures passed 27 lookup cases,
the no-provider check, 18 reference cases and 10 outcome cases.

These checks support tasks 2.5, 2.9 and 5.2. The [remaining release gates](#current-release-scope)
still apply. Passkey custody stays in openWallet.

### Hosted standalone candidate 9eddb3f

[Code PR #111](https://github.com/opensoft/openPass-code/pull/111) tested
[commit 9eddb3f](https://github.com/opensoft/openPass-code/commit/9eddb3faea2ab47ebcb9137caff83349fb4f0f42)
on December 13, 2026. All six [regular CI jobs](https://github.com/opensoft/openPass-code/actions/runs/49130228441)
and [SonarCloud](https://github.com/opensoft/openPass-code/runs/151131604326)
passed. The [manual suite](https://github.com/opensoft/openPass-code/actions/runs/49130224378/attempts/1)
passed **all eight non-Apple jobs** and 12 of 14 jobs overall. Its final
status was failure because both Apple accessibility jobs failed on retry.

| Non-Apple job | Verified result |
| --- | --- |
| [Linux and Chromium](https://github.com/opensoft/openPass-code/actions/runs/49130224378/job/151131334458) | The Linux launcher, Chromium vault, current Chromium popup and Chrome 120 fallback passed. Navigation, form replacement, withdrawn site approval and stale revisions blocked fill. Synthetic broker and audit checks ran without a live pilot dispatch. |
| [Windows and Firefox](https://github.com/opensoft/openPass-code/actions/runs/49130224378/job/151131334240) | The Windows app built and opened the standalone vault. Firefox passed native toolbar capture, lock and fill with an enrolled wallet offline. |
| [Microsoft Edge](https://github.com/opensoft/openPass-code/actions/runs/49130224378/job/151131334490) | Cancel and close made no writes. Save created revision 1. Update changed the same login to revision 2. Autofill used the updated login without submitting. |
| [Brave](https://github.com/opensoft/openPass-code/actions/runs/49130224378/job/151131334468) | The native popup, toolbar fallback, fill invalidation and standalone vault checks passed. |
| Edge with NVDA, three isolated jobs | [Permission prompts](https://github.com/opensoft/openPass-code/actions/runs/49130224378/job/151131334492), [save and update](https://github.com/opensoft/openPass-code/actions/runs/49130224378/job/151131334521) and [autofill](https://github.com/opensoft/openPass-code/actions/runs/49130224378/job/151131334669) passed. Both keyboard entry points filled revision 2 without submitting. |
| [Android provider](https://github.com/opensoft/openPass-code/actions/runs/49130224378/job/151131334650) | Lint and the debug build passed. The Linux job also passed the Java importer against actual Chromium downloads at revisions 1 and 3, with openWallet absent and with an enrolled wallet offline. Stale revisions, lock, withdrawn permission and session changes blocked downloads. |

Chromium, Edge and Firefox each passed ten personal and shared sign-out
cases and two [incident restore cases](#owner-verification-after-incident-recovery).
Each browser verified the recovered login in a fresh profile under both
wallet conditions. These development checks leave tasks 2.5, 2.9 and 5.2
open for [release qualification](#current-release-scope).

#### Apple results before deferral

The iOS 18.5 simulator passed [import and removal](https://github.com/opensoft/openPass-code/actions/runs/49130224378/job/151131334603),
[Safari AutoFill](https://github.com/opensoft/openPass-code/actions/runs/49130224378/job/151131334742)
and [expiry refusal](https://github.com/opensoft/openPass-code/actions/runs/49130224378/job/151131334597).
The unsigned device build passed. On the first manual attempt Safari
timed out verifying a conflicting password on macOS 15. VoiceOver missed
the no-results announcement on macOS 15 and lock on macOS 26.

On the same-commit retry, [macOS 15](https://github.com/opensoft/openPass-code/actions/runs/49130224378/job/151135626703)
and [macOS 26](https://github.com/opensoft/openPass-code/actions/runs/49130224378/job/151135627005)
passed WebKit sign-out, Swift import of the browser downloads and both
installed Safari profiles, including conflict recovery. Both VoiceOver
checks captured sign-in and missed “No matching items”. The checks stopped
before lock. The cause is unresolved. Defer investigation and all further
Apple qualification to a future release.

### Phase 5 integration checks

[Code PR #108](https://github.com/opensoft/openPass-code/pull/108) combines the standalone clients, approved key policies and provider compatibility tests. The release gate in task 5.2 stays open. The runs below use disposable fixtures. They do not authorize deployment, store distribution or a pilot operation.

| Revision | Evidence | Qualification boundary |
| --- | --- | --- |
| [35de4b5](https://github.com/opensoft/openPass-code/actions/runs/48874134046/attempts/3) | All seven hosted jobs passed on attempt 3. | This was the baseline before integrating the three accessibility fixes. |
| [dd87581](https://github.com/opensoft/openPass-code/actions/runs/48878307380) | TypeScript and all 15 local Chromium tests passed, including wrong-passphrase feedback, recovery focus, settled search counts and wallet status. | The hosted macOS test matched the search count twice. Edge missed a spoken save result and reported an ambiguous permission prompt. |
| [30819b7](https://github.com/opensoft/openPass-code/actions/runs/48878951021) | The [Linux job](https://github.com/opensoft/openPass-code/actions/runs/48878951021/job/150315085957) passed the launcher, both Chromium popup checks and all 15 vault browser tests. A local negative control rejected a stale screen-reader announcement. The [macOS test](https://github.com/opensoft/openPass-code/actions/runs/48878959398/job/150315108416) passed. | The [PR Edge test](https://github.com/opensoft/openPass-code/actions/runs/48878959398/job/150315108014) passed. The separate [dispatch](https://github.com/opensoft/openPass-code/actions/runs/48878951021/job/150315085748) timed out on keyboard input after opening the field picker. The [iPhone simulator](https://github.com/opensoft/openPass-code/actions/runs/48878951021/job/150315086606) reported a busy device while launching its test runner. |

#### Regression checks on the pinned assembly

The [hosted Linux checks](https://github.com/opensoft/openPass-code/actions/runs/49030046300/job/150811624494)
on [cc8f1f3](https://github.com/opensoft/openPass-code/commit/cc8f1f3c0bb9c4d6d65a45d36180b8a6f2c908f2)
passed Git signing and the separate loopback SSH test. Current Chromium
and Chrome 120 both ran the native popup and toolbar fallback fixture.
Navigation, a route change during the final read, replacing the form,
withdrawing site approval and selecting an outdated revision blocked fill.

The December 12 local [offline test extension](#offline-edits-after-enrollment-suspension)
ran against the same application source. TypeScript passed. Of 135 Node
tests on Windows, 133 passed and the two platform-specific tests above
skipped. All 26 Python workflow and dispatch checks passed. A disposable
loopback broker verified exact-version access, proof binding, feed loss,
revocation, denied requests without upstream contact and audit correlation.

The full Chromium and simulated mobile run passed 21 of 21 cases. Six also
ran in the offline suite. The Chromium workflows covered standalone sharing,
migration, autofill, recovery and rejection of an unsupported lookup version.
The wallet tests used development fixtures. The local checks did not dispatch
a live workload or use a released openWallet contract.

#### Consolidated desktop test run

Revision [f5d2563](https://github.com/opensoft/openPass-code/commit/f5d2563f9fb51387d8345d038220c058b360aaf1) shares the Linux and macOS vault workflow. Each platform still checks its own launcher and refuses unsafe addresses and profiles. All six applicable [pull request jobs](https://github.com/opensoft/openPass-code/actions/runs/48880317759) passed. Brave runs only on dispatch. The [SonarCloud gate](https://github.com/opensoft/openPass-code/runs/150320373230) passed after new-code duplication fell from 5.0% to 1.3%. TypeScript and 15 local Chromium tests passed with the development wallet fixture enabled for the connected case.

- [Linux and Chromium](https://github.com/opensoft/openPass-code/actions/runs/48880307896/job/150319807482) passed 129 Node tests. The one skipped SSH test passed in the dedicated loopback step. The job also passed desktop recovery, native popup and toolbar fallback on current Chromium and Chrome 120, all 15 vault browser tests, mobile Home Screen behavior and the synthetic broker exercise.
- [macOS](https://github.com/opensoft/openPass-code/actions/runs/48880307896/job/150319806675) rejected invalid launch settings and displayed the graphical error without opening Chromium. The shared flow preserved the exact saved login across fresh-profile recovery and kept the client signed out after reload.
- [Windows and Firefox](https://github.com/opensoft/openPass-code/actions/runs/48880307896/job/150319806566) passed the desktop and native toolbar checks. Firefox filled revision 2 without submitting. [Brave](https://github.com/opensoft/openPass-code/actions/runs/48880307896/job/150319806148) passed keyboard and pointer confirmation, autofill invalidation and the standalone vault workflow.
- [Android](https://github.com/opensoft/openPass-code/actions/runs/48880307896/job/150319806797) passed the password-provider build. [iPhone](https://github.com/opensoft/openPass-code/actions/runs/48880307896/job/150319806532) passed Web Crypto export and Swift import, simulator launch, encrypted import and removal, and the unsigned arm64 app and provider build. Physical native acceptance remains open.
- [Edge on the PR](https://github.com/opensoft/openPass-code/actions/runs/48880317759/job/150319828772) passed. The [first dispatched Edge job](https://github.com/opensoft/openPass-code/actions/runs/48880307896/job/150319806793) verified both permission choices with NVDA. The search announcement was missing and the popup closed during the Save test before a confirmed write was observed. The [Edge retry](https://github.com/opensoft/openPass-code/actions/runs/48880307896/job/150324017244) passed functional save, update, fill, origin scoping and permission withdrawal. NVDA announced search and autofill but missed Save confirmation and a later site approval. The [third attempt](https://github.com/opensoft/openPass-code/actions/runs/48880307896/job/150325978724) passed speech checks for search, autofill, Save, Update and Deny. NVDA missed the second site-approval announcement before the Allow choice. The [manual run](https://github.com/opensoft/openPass-code/actions/runs/48880307896/attempts/3) finished with six of seven jobs passing. This revision did not pass all three speech scenarios together.

#### Local Edge speech isolation

On December 11, 2026, a local test-only patch based on `f5d2563` ran each speech scenario on a separate Windows Sandbox desktop. The fixtures used Edge 158.0.4370.61, signed portable NVDA 2026.3.2, unpacked openPass 0.1.1 and a standalone loopback vault without openWallet. The three cases used the same test code and the same scenario selector. This local run used a development build.

- NVDA announced approval, search, both autofill confirmations and both results. The native field popup and the toolbar filled revision 2 without submitting.
- NVDA announced Save and Update and their results. Dismissing or cancelling attempted zero writes. Save created revision 1 and Update advanced the same item to revision 2. Autofill matched the updated login.
- The permission scenario failed before Deny. The local helper could not verify the browser-owned dialog, so it made no permission decision. A separate local diagnostic found that Windows UI Automation reported process ID zero for the dialog controls. The hosted failure above occurred later, after Deny. The hosted comparison follows below.

With the same patch, Chrome for Testing 159.0.8154.6 passed the native field popup and toolbar fallback. Navigation, a route change during the final read, form replacement, a stale item revision and approval withdrawal all prevented autofill.

#### Hosted Edge speech isolation

On December 11, 2026, [5758d93](https://github.com/opensoft/openPass-code/commit/5758d9300009d2f1c444b7267407eb2e08d03f96) passed all three isolated speech jobs on the [first dispatch attempt](https://github.com/opensoft/openPass-code/actions/runs/48893110899/attempts/1). Each Windows runner used Edge 158.0.4370.61, signed NVDA 2026.3.2 and the unpacked openPass 0.1.1 extension. Each job ran exactly its assigned test, with one pass and no skips. The speech checks detected no complete synthetic password or vault passphrase.

- [Autofill](https://github.com/opensoft/openPass-code/actions/runs/48893110899/job/150364559847) announced approval, search, both fill controls and their results. The field popup and toolbar fallback filled revision 2 without submitting.
- [Capture](https://github.com/opensoft/openPass-code/actions/runs/48893110899/job/150364560032) announced Save, Update and both results. Dismissal and cancellation attempted no writes. Save created revision 1, Update advanced the same item to revision 2 and autofill used the updated password without submitting.
- [Permissions](https://github.com/opensoft/openPass-code/actions/runs/48893110899/job/150364560200) announced the first approval request, browser-owned Deny, the second request and browser-owned Allow. The test verified exact-origin access and withdrawal.

All six applicable [PR jobs](https://github.com/opensoft/openPass-code/actions/runs/48893116798) passed. The [Linux job](https://github.com/opensoft/openPass-code/actions/runs/48893116798/job/150364570405) passed 133 Node tests and all 15 Chromium vault tests. The skipped SSH case passed in its own loopback step.

The dispatch passed [Brave](https://github.com/opensoft/openPass-code/actions/runs/48893110899/job/150364559103), [Windows and Firefox](https://github.com/opensoft/openPass-code/actions/runs/48893110899/job/150364559997), [macOS](https://github.com/opensoft/openPass-code/actions/runs/48893110899/job/150364559938), [Android build and lint](https://github.com/opensoft/openPass-code/actions/runs/48893110899/job/150364560087) and [iPhone transfer, simulator and unsigned device build](https://github.com/opensoft/openPass-code/actions/runs/48893110899/job/150364560166).

The first manual attempt had two failures outside NVDA. [Pointer-driven Edge](https://github.com/opensoft/openPass-code/actions/runs/48893110899/job/150364559802) lost the popup during Update before the fixture observed a confirmed write. [Chromium](https://github.com/opensoft/openPass-code/actions/runs/48893110899/job/150364560086) timed out waiting for the offline-copy removal notice during the travel check. The corresponding [Edge PR job](https://github.com/opensoft/openPass-code/actions/runs/48893116798/job/150364570311) and Linux PR job both passed on the same commit. Only the two failed jobs were rerun. [Edge](https://github.com/opensoft/openPass-code/actions/runs/48893110899/job/150369221247) and [Linux](https://github.com/opensoft/openPass-code/actions/runs/48893110899/job/150369220860) passed without a code change, bringing the [dispatch](https://github.com/opensoft/openPass-code/actions/runs/48893110899/attempts/2) to ten passing jobs. The original failures remain relevant to test stability.

The [SonarCloud gate](https://github.com/opensoft/openPass-code/runs/150365339973) for this revision failed on new-code reliability (D, required A). Two S2871 findings concern default sorting in the [wallet schema test helper](https://github.com/opensoft/openPass-code/blob/5758d9300009d2f1c444b7267407eb2e08d03f96/tests/qualification/wallet-conformance-artifact.ts#L25-L28). Duplication passed at 1.2% against a 3% limit.

This verifies speech on the unpacked development extension. Store distribution and physical device qualification remain separate. The Chrome Web Store listing stays in draft.

#### Local Windows follow-up after the hosted dispatch

A local candidate based on [5758d93](https://github.com/opensoft/openPass-code/commit/5758d9300009d2f1c444b7267407eb2e08d03f96) reproduced the missed travel notice. Two unlocked tabs shared an offline copy. After the managed travel policy changed, only the tab that removed the copy reliably displayed the notice. Holding the initiating tab until its peer finished removal reproduced the initiating tab's timeout. The revised client checks whether an excluded copy is already gone. Both tabs displayed the notice in either order, cleared the protected view and required fresh enrollment. When the peer enrolled a fresh copy before the other tab checked storage, the new copy remained usable and the delayed tab showed no stale removal prompt.

The wallet contract helper checked the exact four names without sorting. It accepted all 576 pairs of field orders, rejected 601 invalid four-name lists and passed the 27 lookup, 18 reference and 10 outcome development vectors. TypeScript and 132 Windows tests passed. Git signing and SSH loopback were skipped on Windows. The first Chromium run timed out during offline enrollment. All 15 browser tests and the mobile Home Screen check passed with the default Windows temporary folder.

Five isolated Chromium scenarios on Windows exercised creation and use, eligible sync, sharing, encrypted transfer and recovery against [openWallet-code #16](https://github.com/opensoft/openWallet-code/commit/6543c62ab0bf87a9ebcea818008fdb7ff88147ac). Each used a disposable provider with simulated holder confirmation and the original provider expiry. The relying party verified the assertion against the original public key. Passkey storage stayed in openWallet. The hosted results below cover the same code tree. Released provider and signed device acceptance remain open.

Two local builds of the same code tree with an unpublished evidence snapshot produced a byte-identical source archive. The rehearsal verified all 442 files and modes, then ran from the extracted source. Strict OpenSpec validation, TypeScript, 132 Windows Node tests, 19 workflow tests, the loopback broker, 15 Chromium tests, the emulated Home Screen check and five development-provider scenarios passed. Windows skipped Linux Git signing and attended SSH. These disposable assembly commits were used only for the rehearsal.

#### Hosted follow-up for travel, wallet validation and Windows

[Commit c7a5e66](https://github.com/opensoft/openPass-code/commit/c7a5e66df03e902413d855456e8c2868de280153) adds the cross-tab travel notice fix, checks the exact wallet reference fields without sorting and restores the Windows executable test. All ten jobs in the [full dispatch](https://github.com/opensoft/openPass-code/actions/runs/48906065936) and all six applicable jobs in the [pull request workflow](https://github.com/opensoft/openPass-code/actions/runs/48906072620) passed on the first attempt. Both the [pointer-driven Edge check](https://github.com/opensoft/openPass-code/actions/runs/48906065936/job/150409197717) and the two-tab Chromium check passed without a retry.

- [SonarCloud](https://github.com/opensoft/openPass-code/runs/150409650867) passed. New-code reliability improved from D to A. Security and maintainability also rated A, duplication was 1.2% against the 3% limit, and all new security hotspots were reviewed. The analysis reported zero bugs and vulnerabilities and 55 code smells.
- The [Windows desktop job](https://github.com/opensoft/openPass-code/actions/runs/48906065936/job/150409197866) passed all three tests with no skips. The compiled launcher opened two separate Edge app windows. Both vault workflows verified recovery, removal of protected content at sign-out and signed-out state after reload.
- Each isolated NVDA job passed its one assigned test on the first attempt without skips. [Capture](https://github.com/opensoft/openPass-code/actions/runs/48906065936/job/150409197824) announced Save and Update, verified zero writes on cancellation and filled the updated revision 2 login. [Autofill](https://github.com/opensoft/openPass-code/actions/runs/48906065936/job/150409197828) verified the field and toolbar popups filled revision 2 without submitting. [Permissions](https://github.com/opensoft/openPass-code/actions/runs/48906065936/job/150409197899) announced Deny and Allow, verified the exact site grant and confirmed withdrawal.
- The [Linux job](https://github.com/opensoft/openPass-code/actions/runs/48906065936/job/150409197790) passed 133 Node tests including Git signing and wallet schema checks. Attended SSH passed in its dedicated loopback step. Current Chromium and Chrome 120 passed native popup and toolbar checks. All 15 browser tests passed, including the assertion that both tabs show the removal notice. The mobile Home Screen fixture and synthetic broker exercise also passed.
- The [iPhone job](https://github.com/opensoft/openPass-code/actions/runs/48906065936/job/150409197955) launched in the iOS 18.5 simulator, verified the imported encrypted envelope byte for byte and removed it from the shared app group. The unsigned device build also passed.

The extension was unpacked. The store listing stays in draft. The development provider, Windows fixture and mobile build checks leave released wallet contracts, signed device acceptance and independent assurance open.

### Standalone vault policy checks

The [hosted incident restore test](https://github.com/opensoft/openPass-code/actions/runs/49015917221/job/150765882130)
for the [recovery limit](https://github.com/opensoft/openPass-code/commit/1993f4a127ecda9e3cb91d1f84738ce8ccb1824a)
accepted a replacement passphrase of 256 UTF-16 code units through restore
and unlock. It rejected 15 and 257 units and reuse of the original passphrase
before publishing a restored database. The source archive digest stayed
unchanged. This exercise used a disposable backup.

- Personal offline access requires explicit enrollment and expires after at most 24 hours. The online-only configuration rejected enrollment, renewal and offline sync. A previously enrolled browser locked on reconnect, and online access remained available. Shared vaults require an online connection.
- In the [shared-vault rotation fixture](https://github.com/opensoft/openPass-code/pull/103), removing a guest with key access denied that guest's next request. Writes remained blocked until the owner rotated the key. The editor's stale view locked and cleared its revealed password. After rejoining with the replacement code, the editor saved revision 3. Only the replacement key decrypted its summary and password. Prior copies remain in scope for incident handling.
- The [incident restore tests](https://github.com/opensoft/openPass-code/blob/30819b7294f5f1fcf0d5895ce3f65e7374ab8884/tests/acceptance/standalone-vault-backup.test.ts) passed all four local cases. The restore replaced the data key, supported a subsequent backup and restore, and removed purged attachment ciphertext from the staged database. A separate loopback drill verified refusal of the retired password and emergency kit, acceptance of the rotated password and recovery with the replacement kit. The deployed cutover still requires rotation at the affected relying services. Emergency-kit recovery remains available for a lost passphrase.

The remaining checks include signed native device acceptance, standalone and connected coverage on each claimed platform, the released wallet contracts, independent assurance and the final assembly pins. The Chrome Web Store listing stays in draft.

### Connected lifecycle rehearsals

The [combined development candidate](https://github.com/opensoft/openPass-code/actions/runs/48341743129) was exercised locally with a disposable provider and simulated holder approval. Chrome on Windows covered registration and use, eligible sync and encrypted transfer. Edge covered sharing and recovery. The relying party verified the original registration in each case.

An Android 14 emulator passed the five cases on retest. On Android 16, the consumer refused lookups that arrived with 60,001 ms left against a 60,000 ms maximum. A separate sync attempt stopped at vault creation. With a 55-second provider lifetime and keyboard submission, the Android 16 emulator passed all five cases, rejected another handoff after retirement and preserved the standalone password during offline unlink. The consumer limit stayed unchanged.

These are development results. The released provider, physical native clients, holder verification and external provider interoperability still require acceptance.

#### Linux desktop with the development wallet

**December 19, 2026. Local rehearsal for task 4.3.** The Linux desktop
launcher ran Chromium 159.0.8154.6 in a disposable app profile under Xvfb.
See `docs/linux-desktop.md` in local openPass code
`58d736f0a6c7aca528fe3ab631395c82cfa45b0c` for the test procedure.
The container had only loopback networking. Five verified modules from
openWallet `6543c62ab0bf87a9ebcea818008fdb7ff88147ac` used a 55-second
lookup lifetime and simulated holder approval.

Creation and use, eligible sync, sharing, encrypted transfer and recovery
each passed with a disposable account. Each case checked the signature
against the original registration and refused another handoff after
retirement. Password export omitted the wallet binding and reference.
The recipient received only the login fields. openWallet held the passkey.

The first sharing run and a later recovery run each hit the eight-second
navigation timeout. The second timeout occurred when the recipient opened
the shared login link. Both cases passed again from the saved code commit
with the same deadlines. These results span multiple runs. The cause of
the intermittent navigation delay remains open.

Both standalone Linux launcher tests and three default Chromium wallet
checks passed. The broader Chromium run reached the seven-minute container
limit with 23 passes and two cancellations. The wallet and QA renewal
checks both passed in a separate run. Type checking passed.

Task 4.3 remains open for released contracts, physical native clients,
real holder verification and external provider interoperability.

#### Connected browser checks on the locked verification candidate

On December 17, 2026, local code `fe175418edb13c747db4c967b963f679cf048f81`
used the five Git-verified Python modules from the
[openWallet development provider](https://github.com/opensoft/openWallet-code/commit/6543c62ab0bf87a9ebcea818008fdb7ff88147ac).
The browser fixture passed through the provider’s 55-second expiry unchanged.
Each run used disposable accounts and simulated holder approval.

| Windows browser | Connected lifecycle | Standalone compatibility |
| --- | --- | --- |
| Chromium 159.0.8154.6 | 5 of 5 | 2 of 2 |
| Firefox 159.0 | 5 of 5 | 2 of 2 |
| Edge 159.0.4402.55 | 5 of 5 | 2 of 2 |

The site checked the signature against the original registration after
creation, sync, sharing, encrypted transfer and recovery. Retirement
blocked the next handoff. The export omitted the holder binding and opaque
reference. Passkey storage stayed in openWallet. An unsupported lookup
version and a malformed capability each preserved existing handoff and
password access.

These are browser results for a development provider. Tasks 4.1 and 4.3
still need the [released contracts](../show-openwallet-passkey-availability/tasks.md#tagged-inventory-and-consumer-replay-on-fe17541),
supported native clients and external provider interoperability.

#### Connected browser checks at 8174570

The December 14, 2026 run used the [extracted assembly](#standalone-source-candidate-8174570)
and the [55-second development provider](https://github.com/opensoft/openWallet-code/commit/6543c62ab0bf87a9ebcea818008fdb7ff88147ac).
The browser fixture passed through provider expiry without adjusting it.
The two standalone cases per browser used an unsupported lookup version
and a malformed capability. Both preserved the original handoff and
independent password access.

| Windows browser | Connected | Standalone compatibility |
| --- | --- | --- |
| Chromium 159.0.8154.6 | 5 of 5 | 2 of 2 |
| Edge 159.0.4402.55 | 5 of 5 | 2 of 2 |
| Firefox 159.0 | 5 of 5 | 2 of 2 |
| Brave 1.100.62 (Chromium 158.0.8127.108) | 5 of 5 | 2 of 2 |

The first sandboxed Edge launch closed before the test could exercise the
vault. The same source passed in fresh isolated Edge profiles outside
that sandbox.

Each browser covered registration and use, eligible sync, sharing,
encrypted transfer to a fixture provider and recovery after loss of the
source wallet. The disposable site verified the assertion against the
original registration. Retirement blocked a subsequent handoff. Local
unlink and password reveal remained available without a provider call.
The tests used simulated holder approval. Passkey storage stayed in
openWallet.

Tasks 4.1 and 4.3 remain open. The [provider and fixture comparison](../show-openwallet-passkey-availability/tasks.md#lookup-and-handoff-compatibility-at-8174570)
identifies the differing expiry expectations. Released contracts, native
client qualification and interoperability with an external provider still
need their own evidence.

#### December 12 connected browser checks

On the local candidate based on [openPass 25b0dcd](https://github.com/opensoft/openPass-code/commit/25b0dcdce8c747d6f382e0a0730b8afcc8ed32c8), Chromium, Edge and Playwright Firefox on Windows each passed registration and use, eligible sync, sharing, encrypted transfer and recovery with [openWallet 6543c62](https://github.com/opensoft/openWallet-code/commit/6543c62ab0bf87a9ebcea818008fdb7ff88147ac). Each of the 15 runs used a fresh provider fixture with its original expiry. The disposable relying party verified the assertion against the original registration. Retirement denied the next use. Local unlink with the provider unavailable preserved the standalone password. Holder approval was simulated and passkey storage stayed in openWallet. The [contract checks](../show-openwallet-passkey-availability/tasks.md#integrated-development-provider-checks) use development artifacts pending an approved assembly release.

#### Brave wallet lifecycle on Windows

The [Brave candidate](#brave-on-windows) passed five additional runs with the [development provider](https://github.com/opensoft/openWallet-code/commit/6543c62ab0bf87a9ebcea818008fdb7ff88147ac). The local fixture checked registration and use, eligible sync to a second wallet, sharing, encrypted transfer to a fixture provider and recovery after removing the source wallet. The provider supplied its original expiry in all five runs.

The disposable relying party verified each assertion against the original registration. Retirement denied the next attempt. Local unlink and password reveal still worked without another provider request. Neither the exported password file nor the shared login contained the wallet binding or reference. Holder approval was simulated. These results cover the development integration only. Task 4.3 remains open for the released provider and applicable platform checks.

#### Windows wallet browser checks

On December 11, 2026, a local Windows test harness exercised the product files from [openPass c7a5e66](https://github.com/opensoft/openPass-code/commit/c7a5e66df03e902413d855456e8c2868de280153) against [openWallet 6543c62](https://github.com/opensoft/openWallet-code/commit/6543c62ab0bf87a9ebcea818008fdb7ff88147ac). Edge 158.0.4370.61 and Playwright Firefox 159.0 each passed all five isolated scenarios with the original provider expiry. The five scenarios covered registration and use, eligible sync, sharing, encrypted transfer and recovery. The test relying party verified the assertion against the original registration. The provider rejected use after retirement. The saved password remained accessible after local unlink with the provider unavailable. Holder confirmation was simulated. Passkey material stayed with openWallet.

Chromium 159, Edge and Firefox passed the unsupported lookup and connected checks with synthetic fixtures. Each exercised the full configured axe rule set on the newly linked page at 320 CSS pixels before reload. Firefox also checked the live region, the ARIA snapshot and the reopened controls. Reload and unlock preserved the link without a new provider call or browser lookup.

The original Playwright Firefox test crashed during the immediate scan after using `getByLabel` for the opaque reference. A one-line control reproduced the crash. Selecting the textbox by its exact accessible name with `getByRole` passed the immediate and reopened scans in three fresh profiles and in both headed and headless Windows Sandbox runs. The tests used the same keyboard flow and axe rules. This isolates the test trigger without establishing the underlying browser cause. Spoken feedback, physical device acceptance and compatibility with a released provider remain open.

#### Hosted Firefox and Edge wallet checks

[Code 25b0dcd](https://github.com/opensoft/openPass-code/commit/25b0dcdce8c747d6f382e0a0730b8afcc8ed32c8) ran both wallet cases in the existing Windows jobs. Each browser passed both cases with zero skips in both workflows.

| Browser | Full dispatch | Pull request | Evidence |
| --- | --- | --- | --- |
| Playwright Firefox 159.0 | [2 passed](https://github.com/opensoft/openPass-code/actions/runs/48918337701/job/150450917842) | [2 passed](https://github.com/opensoft/openPass-code/actions/runs/48918288594/job/150450745070) | The linked controls passed the axe scan immediately and again after reload and unlock. The link persisted without another provider call or browser lookup. The live region and ARIA snapshot exposed the wallet status. |
| Edge 158.0.4370.61 | [2 passed](https://github.com/opensoft/openPass-code/actions/runs/48918337701/job/150450917975) | [2 passed](https://github.com/opensoft/openPass-code/actions/runs/48918288594/job/150450745502) | The linked controls passed the immediate axe scan. The accessibility tree exposed the status in a polite, atomic live region. |

With an unsupported lookup version, both browsers preserved the existing handoff and password access. With the synthetic provider, both checked availability before linking, rejected handoff after retirement and preserved standalone password access. These hosted checks used test data. The five development-provider scenarios above ran locally. Passkey custody stays in openWallet.

The [Chromium job](https://github.com/opensoft/openPass-code/actions/runs/48918337701/job/150450917791) passed all 15 standalone browser tests, including both wallet cases. The [full dispatch](https://github.com/opensoft/openPass-code/actions/runs/48918337701) passed all ten jobs on the first attempt. Each isolated Edge NVDA job passed its assigned case with zero skips, covering [save and update](https://github.com/opensoft/openPass-code/actions/runs/48918337701/job/150450917595), [autofill](https://github.com/opensoft/openPass-code/actions/runs/48918337701/job/150450918060) and [browser permission choices](https://github.com/opensoft/openPass-code/actions/runs/48918337701/job/150450917944). The [pull request run](https://github.com/opensoft/openPass-code/actions/runs/48918288594) passed all six applicable jobs on the first attempt. Brave and the NVDA matrix run only on dispatch.

[SonarCloud](https://github.com/opensoft/openPass-code/runs/150451113238) passed the code quality gate. It reported zero bugs, zero vulnerabilities, 1.2% duplication and 56 maintainability issues across the PR. The additional warning flags an await in the keyboard helper. Each keystroke changes the focus observed by the next iteration.

### Combined standalone client candidates

The standalone client candidate at code `00e70ae40a76ebc915dc514145e34cfa25018a64` passed the Linux, macOS, and Windows launcher checks, the current and legacy Chromium native popup tests, the standalone browser and Home Screen suites, and the configured synthetic broker exercise. It also built the Android password provider and ran the iPhone Simulator launch, encrypted import, and removal check. The Android provider build and iPhone Simulator run qualify those specific steps. Device fill evidence is recorded in the mobile client sections. [Combined client run](https://github.com/opensoft/openPass-code/actions/runs/48317181578)

The reconciled popup candidate at code `aa01c8ccbecf9ff6883e4a97edddcbe330f57253` passed the Edge, Brave, Windows, current Chromium, and Chrome 120 jobs. This is a separate candidate from the launcher and mobile build. Tasks 2.5 and 2.9 remain open for the applicable platform checks in the matrix and qualification against the selected assembly revision. [Combined popup run](https://github.com/opensoft/openPass-code/actions/runs/48327829504)

The combined standalone candidate `e9d508fc776efa5933f0d0719a6354136be298d1` combines both source revisions above. The merge preserves the popup's originating-window binding and the reviewed save and autofill behavior. The hosted Linux job passed current Chromium and Chrome 120 native popup tests, the Linux launcher, standalone Chromium accessibility and Home Screen suites, and the synthetic broker test. Hosted Edge with NVDA, Brave, Windows and macOS desktop, and Android build and lint, and iPhone Simulator launch, encrypted import, and removal also passed. [Combined candidate](https://github.com/opensoft/openPass-code/commit/e9d508fc776efa5933f0d0719a6354136be298d1) · [Hosted qualification](https://github.com/opensoft/openPass-code/actions/runs/48338772893)

The same code passed local TypeScript, 126 Node tests with two platform skips, and all 14 Chromium browser tests. Its separate Chromium wallet-availability test passed with the disposable openWallet development provider at `dc080049e2e87ec02704b7eb97403987ad049ffa`. The released integrated profile and signed physical-device acceptance remain open.

The Firefox follow-up candidate `d553f0a5f9bae8731e294193f8d417d39a3ec796` reconciles the Firefox extension with the shared popup. Firefox 162.0 with GeckoDriver 0.37.1 passed locally. The native Firefox step also passed on the hosted Windows runner. Firefox prompted for site permission, presented the save and update reviews, and accepted one explicit confirmation per write. Autofill used the updated password on the approved HTTPS origin. A changed form and a second HTTPS port remained empty, and withdrawing site approval removed the fill action. The vault used a disposable identity provider with openWallet disconnected. [Test source](https://github.com/opensoft/openPass-code/blob/d553f0a5f9bae8731e294193f8d417d39a3ec796/tests/windows/desktop/firefox-extension.mjs) · [Hosted Firefox job](https://github.com/opensoft/openPass-code/actions/runs/48341743129/job/148437798732)

All seven hosted jobs passed on this candidate, including current Chromium and Chrome 120, Edge with NVDA, Brave, Windows, Linux and macOS desktop, Android build and lint, and iPhone Simulator import and removal. This is source candidate evidence for tasks 2.5, 2.9, and 5.2. [Combined hosted run](https://github.com/opensoft/openPass-code/actions/runs/48341743129)

### Chromium web vault NVDA development evidence

Hosted Windows Server 2025 ran a regular Chrome 159.0.8154.6 tab with signed portable NVDA 2026.3.2. The source archive came from code revision 97eccd68fc7bf282ec02c35db8afe734e3bef6db. The test used an HTTPS loopback vault, disposable browser profiles, and a synthetic identity provider with no openWallet adapter. With the tab focused, NVDA queued the expected sign-in and New item controls, saved login title, both search states, lock status, recovery completion, and incorrect-passphrase feedback. No complete synthetic password or passphrase appeared in the observed queued speech. Emergency-kit recovery in a fresh profile reopened the exact saved password, and the old passphrase was refused. Sign-out persisted after reload. [Hosted Chromium web vault and NVDA job](https://github.com/opensoft/openPass-code/actions/runs/48255617107/job/148136474609) · [Pinned test revision](https://github.com/opensoft/openPass-code/commit/1f90b49aab35913e4130061610df66c12cd6a020)

### Chromium native popup NVDA development evidence

Hosted Windows Server 2025 used Chrome 159.0.8154.6, signed portable NVDA 2026.3.2, and unpacked extension 0.1.1 with the standalone vault from code revision 97eccd68fc7bf282ec02c35db8afe734e3bef6db. A native popup opened from the field control. After simulated rejection of a second field-initiated popup, the native toolbar popup provided the fallback. Tab and Enter exercised the exact-site approval switch and explicit fill confirmation. The marker-only NVDA probe heard the approval switch, Choose a saved login, Fill selected login, and the “Login filled” status. Both popup paths announced the fill control and the result. Each path filled the exact synthetic revision 2 login without submitting the form. The test also refused a stale item revision and cleared fill after exact-origin approval was withdrawn. The probe observed no complete synthetic password or passphrase in queued speech. [Hosted Chromium and NVDA job](https://github.com/opensoft/openPass-code/actions/runs/48254017817/job/148131144049) · [Pinned test revision](https://github.com/opensoft/openPass-code/commit/44437982f3f7911aa12ffc907634371828db7e28)

### Windows NVDA development evidence

A disposable Windows Server 2025 runner built and launched the desktop client from the reviewed openPass code candidate `1bd8dd549fea9db7af2fe8837be65627d5412f97`. The published launcher reached its selected TLS loopback endpoint. In a separate headed Edge app-mode check, a verified portable copy of NVDA 2026.3.2 queued the sign-in and new-item controls, the saved login, matching search results, the lock status, the incorrect-passphrase error, and the recovery-complete status. The fixture used synthetic data, a temporary browser profile, and no openWallet provider. The marker-only probe observed no full synthetic password or passphrase in queued speech. The recovered vault opened the exact saved password. [Hosted Windows NVDA job](https://github.com/opensoft/openPass-code/actions/runs/48223099508/job/148027972144) · [Accessibility fix candidate](https://github.com/opensoft/openPass-code/pull/91)

### Firefox standalone development evidence

The installed Mozilla Firefox 162.0 ran the same pinned candidate on Windows through GeckoDriver 0.37.1. A headless WebDriver session used a disposable profile, an HTTPS loopback vault, and a synthetic identity provider. The browser passed sign-in, vault creation, save and search, focus restoration, and lock and unlock. An emergency kit downloaded through the browser recovered the exact saved password in a fresh profile. The previous passphrase was refused, and sign-out persisted after reload. [GeckoDriver release](https://github.com/mozilla/geckodriver/releases/tag/v0.37.1)

The source candidate pinned by assembly `d17469544c9609ff1aebc7d01fd26c1c13f3d1c5` passed two development tests in Playwright Firefox 159.0 (revision 1572) on Windows. The HTTPS loopback fixture used a disposable vault and synthetic identity provider, with no openWallet provider configured. Sign-in, saving and searching a login, manual lock and unlock, emergency-kit recovery in a fresh browser context, and sign-out passed. The check exercised Tab and Shift+Tab and recovered the original saved password with the new passphrase. The old passphrase was refused. [Pinned assembly](https://github.com/opensoft/openPass/tree/d17469544c9609ff1aebc7d01fd26c1c13f3d1c5)

The offline check verified that session requests failed while the browser was offline and that the vault reopened from its service worker cache. It queued edits to a document, an identity, a one-time code, and a secure note. The encrypted browser cache contained none of the fixture's plaintext markers. After reconnecting and reopening the offline page, the vault synced the queued edits and recovered a conflicting document as a separate item. Both document versions and their attachments were verified. The browser's network emulation did not deliver an online event, so the test reopened the page before unlocking.

Installed Firefox 162.0 on Windows also passed a same-page reconnect check against code `97eccd68fc7bf282ec02c35db8afe734e3bef6db` without an openWallet provider. GeckoDriver used a temporary profile. Firefox's offline mode generated a trusted browser `online` event, and a loopback relay made the vault's session endpoint unreachable during the outage. On reconnect, the open offline page locked without navigation, cleared the revealed password and item controls, and focused the passphrase field. After a fresh passphrase unlock and explicit **Sync with online vault**, the online vault showed the draft's updated title and the exact original synthetic password. A fresh browser profile also recovered the same login using the emergency kit.

A separate scenario removed the browser's enrollment through a separate loopback connection while Firefox was offline. The trusted reconnect event locked the page, required re-enrollment, and preserved the draft as ciphertext. Going offline again and submitting the correct vault passphrase could not unlock the suspended copy. Explicit online re-enrollment assigned a new device record and reopened the pending edit. The online item still had its prior title, confirming the revoked draft had made no write. This verifies reconnect behavior for an already open offline vault page. [Pinned source](https://github.com/opensoft/openPass-code/tree/97eccd68fc7bf282ec02c35db8afe734e3bef6db)

Hosted Windows 2025 ran installed Firefox 161.0, GeckoDriver 0.37.1, and signed portable NVDA 2026.3.2 against the same pinned openPass product revision with no openWallet provider. Tab and Shift+Tab reached the normal vault controls. The NVDA probe captured only predefined speech markers and verified sign-in, New item, the saved test login, both search states, lock, successful recovery, and the incorrect-passphrase error. No complete synthetic password or vault passphrase appeared in the observed queued speech. A fresh Firefox profile recovered the exact saved password with the new passphrase and refused the previous passphrase. [Hosted Firefox and NVDA job](https://github.com/opensoft/openPass-code/actions/runs/48252440629/job/148125906532) · [Pinned test revision](https://github.com/opensoft/openPass-code/commit/3d5a706af28af708e410c57abb351083deb86345)

### Firefox toolbar extension development evidence

The code candidate `146f2b337eef6f4cb95edb8c7d2df83f6f415daf` passed the native toolbar scenario on hosted Windows Server 2025 with Firefox 161.0 and locally on Windows with Firefox 162.0. GeckoDriver 0.37.1 used a temporary Firefox profile and a standalone loopback vault with synthetic data. In the native popup, the test approved access for one HTTPS site, saved a synthetic login there, and explicitly updated the same login. The extension refused a reviewed fill after the form action changed. A new explicit fill put the updated password into the approved form. The neighboring HTTPS origin on another port was refused, and withdrawing site approval removed the fill option. [Code PR #97](https://github.com/opensoft/openPass-code/pull/97) · [Hosted Windows job](https://github.com/opensoft/openPass-code/actions/runs/48275631171/job/148204534699)

A subsequent local Windows rehearsal used Firefox 162 and NVDA with a temporary extension. The first pass lost foreground focus. Opening Update through the native extension shortcut on the retry produced all eight expected speech markers. Keyboard search, revision-2 autofill without submission, changed-form refusal, neighboring-origin isolation and permission withdrawal passed. Signed Firefox Add-ons distribution remains open.

### macOS Safari standalone development evidence

Installed Safari 27.2 on the GitHub-hosted macOS 15.8.2 runner passed the standalone vault test against code `97eccd68fc7bf282ec02c35db8afe734e3bef6db`. Apple WebDriver used disposable browser sessions with an HTTPS loopback vault, a synthetic identity provider, and no openWallet connection. The run verified vault creation, saving and searching a login, and hiding the saved items at lock. Emergency-kit recovery in a fresh browser session preserved the exact saved password and refused the previous passphrase. Sign-out persisted after a reload. The WebDriver TLS exception was scoped to the disposable sessions. [Hosted Safari job](https://github.com/opensoft/openPass-code/actions/runs/48217070255/job/148007506119) · [Test fixture](https://github.com/opensoft/openPass-code/blob/2b67569fc0eb97b26198de2c66cf59b2e60cc0ed/tests/browser/standalone-safari.mjs)

On Safari 27.2 and macOS 15.8.2, the fixture cut the browser's loopback connection to the same pinned vault and confirmed that session requests failed. Safari reopened the offline page from its service worker, revealed the saved login after passphrase unlock, and queued a title and password edit. The persisted draft contained neither plaintext marker. Locking cleared the protected fields, and a sync attempt during the outage retained the draft. After the connection returned, selecting Sync sent the edit, and the online vault revealed the exact updated password. A second edit competed with a change to the same item in an online tab. Safari surfaced the stale edit as a conflict, recovered the draft as a separate item, and verified both exact passwords online. Emergency-kit recovery still passed after reconciliation. [Hosted offline Safari job](https://github.com/opensoft/openPass-code/actions/runs/48218045690/job/148010827200) · [Test fixture](https://github.com/opensoft/openPass-code/blob/e97087c60fd538f9a8f5a2ab80b2d47ede022877/tests/browser/standalone-safari.mjs)

Hosted Safari on macOS 15 and macOS 26 exercised the standalone vault at
code `97eccd68fc7bf282ec02c35db8afe734e3bef6db` with openWallet absent. The fixture
restored a deliberately interrupted loopback connection and dispatched the
browser's `online` event explicitly. The offline view locked, hid the
password, focused the passphrase field, and preserved the encrypted draft.
Unlocking left the draft queued. Explicit sync submitted one write and the
online vault revealed the exact updated password.

In the revocation case, the fixture owner removed the trusted-browser
enrollment while Safari could not reach the vault. On the simulated
reconnect, Safari required re-enrollment and submitted zero offline writes.
A second disconnection confirmed that offline unlock was suspended and the
encrypted draft was still stored. The original online item and password
remained available to the signed-in owner. Physical network transitions and
the browser's generation of the `online` event are outside this rehearsal.
[macOS 15 job](https://github.com/opensoft/openPass-code/actions/runs/48271187512/job/148189193790) · [macOS 26 job](https://github.com/opensoft/openPass-code/actions/runs/48271187512/job/148189194205) · [Pinned Safari fixture](https://github.com/opensoft/openPass-code/blob/7260f3da7ca0c8ee8c97352467dfa9bc83d1ad98/tests/browser/standalone-safari.mjs)

The standalone Safari step passed again on Safari 27.2 and macOS 15.8.2 at the same pinned product revision. It covered exact password readback after offline sync, conflict recovery, emergency-kit recovery, and sign-out. A separate step started VoiceOver and verified that AppleScript could read its last phrase before opening Safari. An initial in-browser phrase read timed out. On the retry, Safari displayed the no-results message and the probe read VoiceOver phrases, but it did not capture the expected “No matching items” announcement within the observation window. The lock announcement was not reached. The follow-up below verified the sign-in and lock announcements and reproduced the missed search announcement. [Initial hosted job](https://github.com/opensoft/openPass-code/actions/runs/48250530915/job/148119505528) · [Hosted retry](https://github.com/opensoft/openPass-code/actions/runs/48250897852/job/148120734090) · [Test revision](https://github.com/opensoft/openPass-code/commit/4da3e2c90dcd6ac3090d2b17eeec78bdfcec88a2)

A foreground Safari 27.2 session with VoiceOver reproduced the search announcement gap at the current code pin on macOS 15.8.2 and macOS 26.7.2. A sampler started before each action and observed sign-in and lock on both images. The visible no-results message appeared on both and the sampler never captured it as speech. Standalone emergency-kit recovery and sign-out passed. [macOS 15 baseline](https://github.com/opensoft/openPass-code/actions/runs/48257525439/job/148142836561) · [macOS 26 baseline](https://github.com/opensoft/openPass-code/actions/runs/48257525439/job/148142836138)

The fix keeps the visible result count immediate and announces the settled count from a persistent polite status region. Lock clears the announcement and cancels any pending update. The exact candidate product files passed sign-in, no-results, and lock announcements on both macOS versions using standalone Safari with no openWallet adapter. Recovery reopened the exact synthetic password and sign-out persisted after refresh. The separate offline and development provider step also passed on both images. The original PR remains open. [Assembly 3dd02f5](https://github.com/opensoft/openPass/commit/3dd02f5e2e7646f3fb3bf12e11c385feb234577a) already includes the change. A source comparison against [the PR head](https://github.com/opensoft/openPass-code/commit/eb4f676f4c68be3c6d73a06e5bf7f91218008426) found all ten nonempty added blocks in the four affected files and confirmed all three deleted lines were absent. The surrounding HTML and CSS have changed. See the [later hosted results](#hosted-standalone-candidate-9eddb3f) for the Apple checks completed before deferral. [Code fix](https://github.com/opensoft/openPass-code/pull/95) · [macOS 15 candidate](https://github.com/opensoft/openPass-code/actions/runs/48258515470/job/148146141975) · [macOS 26 candidate](https://github.com/opensoft/openPass-code/actions/runs/48258515470/job/148146141688)

### Android Chrome TalkBack development evidence

Android 16 with Chrome 133.0.6943.137 and TalkBack 16.0.0.738667889 ran the standalone web vault at code `97eccd68fc7bf282ec02c35db8afe734e3bef6db` in a disposable emulator. Android accessibility focus and activation exercised the sign-in and vault creation screens, saving and finding a synthetic login, locking and unlocking, and activating and using an emergency kit. A synthetic text-to-speech engine recorded predefined TalkBack speech markers. The passphrase input exposed a protected Android edit role. The probe observed no complete synthetic password or passphrase in speech. The recovered vault refused the old passphrase and revealed the exact original synthetic password with the new one. [Android accessibility testing](https://developer.android.com/guide/topics/ui/accessibility/testing)

TalkBack announced the lock state, emergency-kit activation, and recovery controls. It did not announce the incorrect-passphrase error or successful recovery status in the observed runs, although both messages appeared on the page. This reproduced both gaps on the pinned assembly. The test used a Chrome tab and Android accessibility-node actions. Home Screen, physical-device TalkBack, and gesture qualification remain separate.

The fix candidate `1bd8dd549fea9db7af2fe8837be65627d5412f97` associates the current unlock or recovery message with the focused passphrase control, then restores its normal description on input. The same Android Chrome and TalkBack emulator announced the incorrect-passphrase error and recovery completion without a separate focus action. Recovery reopened the exact original test login. Chromium browser automation also verified the accessible description and normal keyboard focus after each action, and confirmed the feedback is cleared on retry. The fix is pending merge and assembly pinning. [Fix and verification](https://github.com/opensoft/openPass-code/pull/91)

## Standalone storage isolation evidence

An HTTPS test used a disposable standalone vault with all implemented personal item types, saved collections, and attachment history. It inspected the SQLite database, live write-ahead log, and a consistent snapshot from the SQLite Online Backup API. Fixture field markers and raw vault key bytes were absent from all three. The owner reopened a login, a collection, and an attachment from the snapshot using the same vault passphrase. A wrong key and relabeled ciphertext failed authenticated decryption. New and previously wrapped vault keys both unlock with the existing format. The working browser key is non-extractable. [Implementation and checks](https://github.com/opensoft/openPass-code/pull/20) · [SQLite Online Backup API][sqlite-backup]

Chromium verified that its offline login snapshot and pending edit contain encrypted fields and a wrapped key. The application storage did not retain the test session or CSRF values. The service worker cached the static offline page and assets. The service requires access to operational metadata such as owner and tenant identifiers, opaque item identifiers, sizes, revisions, lifecycle state, and audit events.

The standalone Chromium fixture copied live SQLite storage for an encrypted shared login. It found no fixture titles, password, unlock codes, or raw or encoded vault data key in the database, write-ahead log, or SQLite backup. The snapshot retained the wrapped key and current encrypted revision. The client reopened that revision with the correct code and rejected another vault's code and ciphertext relabeled to another vault, item, revision, or field group. The same fixture exercised owner, editor, viewer, guest, and cross-tenant access, including a stale editor write and loss of access after guest removal. [Shared storage acceptance](https://github.com/opensoft/openPass-code/pull/65) · [Hosted run](https://github.com/opensoft/openPass-code/actions/runs/48083449645/job/147537412414)

This evidence covers storage access in the standalone development profile. Shared storage acceptance covers current shared login revisions. The full item-link storage-only key analysis, additional shared item types, production client qualification, and independent security review remain open. Backup and recovery operations are tracked separately in S12. A party that controls the client or its delivered code can access data when the user unlocks it. Passkey storage belongs to openWallet.


## Standalone vault passphrase rotation evidence

The standalone personal vault uses a vault passphrase separate from provider sign-in. The HTTPS fixture verified that a different credential cannot unlock the stored wrap and that an authenticated owner session cannot submit a replacement without the current vault signer. A signed modification is specific to the vault, generation, salt, nonce, and ciphertext. The fixture refused a changed payload, cross-account request, legacy rotation request, and stale replay. Concurrent valid replacements produced one committed generation. The old passphrase failed against the latest wrap, and the new passphrase unlocked existing data. [Implementation and checks](https://github.com/opensoft/openPass-code/pull/21)

Two disposable Chromium profiles exercised the normal vault setup and passphrase-change flow with openWallet absent. A second browser reconnected, refused the old passphrase, unlocked with the new one, and synced an encrypted draft retained from before the change. Existing development vaults remain readable and keep their prior unlock format.

The slice changes the passphrase that wraps an existing data key. Previously copied wraps can still be unlocked with the previous passphrase. A disconnected browser can only observe a change on reconnect. Older vault enrollment, an independently reviewed device-bound factor, data-key replacement, and production platform qualification remain open. See [S05](#standalone-emergency-kit-evidence) for browser vault recovery. Passkey storage belongs to openWallet.


## Standalone provider assurance and lock evidence

The standalone HTTPS fixture requested an explicit provider ACR allowlist and a maximum authentication age of 300 seconds. It created a session after a signed response with an approved ACR and a fresh authentication time. It refused missing or unapproved ACR, an AMR-only response, missing or malformed authentication time, stale or future timestamps, a timestamp after token issuance, and a replayed callback. The opt-in policy exercised the existing OIDC authorization code and PKCE flow. [Implementation and checks](https://github.com/opensoft/openPass-code/pull/22) · [OpenID Connect Core][oidc-core]

Chromium exercised the configured synthetic assertion with openWallet absent. Trusted keyboard activity extended the idle window. Online and disconnected offline vault views locked at the five-minute inactivity boundary. A synthetic event did not extend the offline deadline. Lock cleared displayed protected fields and left encrypted offline edits intact. Explicit sign-out cleared a peer tab in the same browser profile and refused its old session.

In hosted Chromium, expiry on resume cleared revealed fields from the standalone personal and shared vaults and returned keyboard focus to Sign in. A manual lock left a valid session available for unlock. The session deadline also returned an already locked page to sign-in when its timer fired. [Online session expiry fix](https://github.com/opensoft/openPass-code/pull/86) · [Hosted run](https://github.com/opensoft/openPass-code/actions/runs/48169077205/job/147841806843)

A disposable OIDC provider verified a browser-generated WebAuthn assertion against its pre-enrolled public credential. Chromium's virtual authenticator supplied the private-key operation. The provider checked the account and credential binding, one-time challenge, origin, relying party, user presence and verification, counter, and signature before issuing the authorization code. A wrong signing key produced no code exchange. Chromium reached the standalone vault through the normal authorization-code and PKCE flow after the valid assertion. See [replacement browser recovery](#standalone-emergency-kit-evidence) for the same run's recovery result. [Provider passkey acceptance](https://github.com/opensoft/openPass-code/pull/68) · [Hosted run](https://github.com/opensoft/openPass-code/actions/runs/48091159722/job/147564862810)

The fixture qualifies the documented Chromium development profile with a disposable provider. Production provider enrollment, MFA and assurance-class mapping, and broader desktop and mobile qualification remain open. See [S04](#standalone-trusted-browser-evidence) for browser enrollment. First-party passkey storage belongs to openWallet.

## Standalone trusted browser evidence

The HTTPS fixture enrolled two browser profiles against one personal vault. It refused cross-tenant access, missing proof, use of a listed identifier as proof, and removal from a different origin. After removal, the same proof could neither refresh offline access nor replay a previously committed edit. The other enrollment and ordinary signed-in online access continued. [Implementation and checks](https://github.com/opensoft/openPass-code/pull/23)

The Chromium fixture covered explicit enrollment with the correct vault passphrase and normal disconnected unlock. A separate signed-in profile removed the enrollment. The device continued using its preexisting local window while disconnected. On reconnection it locked, preserved its encrypted draft, and denied the next offline unlock. Explicit re-enrollment with the passphrase opened the retained draft under a new registration.

The browser development profile uses a vault passphrase and a profile proof for authenticated online renewal and sync. A disconnected browser cannot observe removal before reconnecting, and the local timer depends on profile integrity. Platform-backed local unlock, native desktop and mobile qualification, and general device-wide online session revocation remain open. [S05](#standalone-emergency-kit-evidence) covers session and offline enrollment revocation during recovery. Passkey storage belongs to openWallet.

## Standalone emergency kit evidence

The Chromium fixture downloaded and explicitly activated a kit from an unlocked personal vault with openWallet absent. A fresh profile signed in to the same account and refused a wrong code without submitting a recovery request. It used the saved kit, chose a new passphrase, and then unlocked an existing item. The old passphrase failed and the kit was consumed.

The HTTPS fixture refused missing sign-in, cross-account use, wrong origin, missing independent proofs, signed-request alteration, and replay. Concurrent submissions committed once. Ordinary passphrase rotation preserved the kit, and retirement and replacement prevented the old kit from opening the current capsule. Recovery invalidated old sessions and browser proofs without altering item revisions. The database and write-ahead log checks found neither the kit codes nor their decoded bytes. [Implementation and checks](https://github.com/opensoft/openPass-code/pull/24)

The provider-passkey run used a new Chromium profile with no previous vault session or browser storage. A separately authenticated account received a denial for the owner's valid recovery request. The replacement profile signed in to the provider, submitted the saved kit, consumed it, and unlocked the original login under a new passphrase. The previous owner session and passphrase were rejected. [Provider passkey recovery](https://github.com/opensoft/openPass-code/pull/68)

This evidence covers rotation-enrolled Chromium personal vaults and the standalone sign-in fixture. Native platforms, legacy vault enrollment, and recovery with data-key replacement remain open. Older copied ciphertext and disconnected access still follow their existing encryption and offline limits. Passkeys stay in openWallet.

### Keycloak sign-in account recovery

A hosted Chromium run exercised Keycloak 26.8.2 with an ephemeral HTTPS realm, an ES256 public OpenID Connect client with PKCE, and a disposable Mailpit inbox. It used assembly-pinned openPass code 97eccd68fc7bf282ec02c35db8afe734e3bef6db with no openWallet adapter. The owner signed in and saved a synthetic login. From a fresh browser profile, Keycloak sent its self-service reset link to the local inbox and accepted a replacement sign-in password. Another fresh profile verified that Keycloak refused the old password. The new password restored sign-in while the vault stayed locked, and entering that password as the vault passphrase was refused. The original vault passphrase unlocked the exact saved password. The browser fixture permitted only the local Keycloak and vault origins. [Hosted recovery run](https://github.com/opensoft/openPass-code/actions/runs/48261071668/job/148154815442) · [Pinned test revision](https://github.com/opensoft/openPass-code/blob/657527b75fb79b6d444bc0f4b107ecf21add109d/tests/browser/keycloak-provider-recovery.mjs)

## Standalone household and organization recovery evidence

The HTTPS fixture approved and completed recovery for one household and one organization. It denied the owner acting as approver, another household, a different tenant with the same group ID, and a different group kind with the same ID. The approver could neither read the member's item nor complete the recovery. Ordinary owner responses excluded the managed capsule. The service refused its release before approval, to a nonowner, and after completion. The fixture verified request and approval retries, the one-time approval, signature binding, and a correlated audit for the requesting, approving, and completing actors. Store tests covered exact expiry, removal of approver authorization, and vault-generation changes. [Implementation and checks](https://github.com/opensoft/openPass-code/pull/25)

In Chromium, a member requested recovery from a replacement profile, a household organizer approved from a separate signed-in profile, and the member used the saved kit to unlock an existing item under the replacement passphrase. The previous member session was refused. The fixture used the standalone service without openWallet.

Scope membership comes from protected service configuration. Kit-independent delegated recovery, directory-managed membership, native clients, and shared vault coverage remain open. Passkey storage stays in openWallet.

## Standalone travel evidence

See the [sign-in regression](#managed-travel-during-sign-in) for the first managed member lookup on a slow connection.

The HTTPS fixture withheld the member's vault, item data, recovery, and offline access while restricted. It refused managed changes by the member, a different organization, and a different tenant. It verified the independent personal and managed flags, actor and target audit records, retired enrollments, and restoration of the original encrypted item. A cache test checked that a copy invalidated during a missed travel window is discarded only for the matching vault. [Implementation and checks](https://github.com/opensoft/openPass-code/pull/26)

Chromium verified that the initiating browser locks and clears its local copy using the acknowledged policy even when its next status request is unavailable. It also refused disconnected unlock after a travel denial whose policy metadata and follow-up were unavailable. The fixture also verified a disconnected profile's limited visibility, successful lock and removal of its encrypted copy and pending draft on reconnect, independent administrative and personal controls, online item restoration, and new explicit offline enrollment.

The development slice covers one personal vault in Chromium. Shared vaults, selecting vaults safe for travel, directory-managed roles, native clients, and extension qualification remain open. Passkey custody stays in openWallet.

## Standalone credential health evidence

Chromium checked weak and reused passwords, expired and upcoming dates, and reported breach, MFA and passkey advisories from a synthetic local catalog. The scan omitted archived logins and exact-host mismatches, rejected an invalid catalog, and allowed password checks without a catalog. The fixture checked that scanning made only ordinary same-origin vault requests with no credential or catalog payload. The report supported keyboard navigation to the saved login, cleared on item updates and lock, and withheld protected fields when opening a result. [Implementation and checks](https://github.com/opensoft/openPass-code/pull/27)

The development slice covers active Chromium personal logins and a caller-provided catalog. Automatically updated coverage, known exposed password checks, notifications, organization and shared-vault reporting, and native and extension qualification remain open. Passkey storage remains in openWallet.

### Synthetic incident response state

[Draft code #143](https://github.com/opensoft/openPass-code/pull/143) models one prevalidated notice against active, exactly matched saved-login hosts. Its seven focused tests cover affected and reused accounts, category-specific actions, generic alert deduplication, correction and retraction, read and reminder state, owner-confirmed external actions, stale item revisions, and locked or wrong-vault redaction. The source revision is distinct from the changing saved-login scope, so a newly saved login cannot be presented as a corrected source notice. A pending action cannot return to retry or be set aside without a checked unchanged site and matching saved-item revision. On code `47e60f9`, the seven focused tests and typecheck passed locally. The [hosted non-Apple run](https://github.com/opensoft/openPass-code/actions/runs/52192743895) and SonarCloud passed on that exact head. Draft-only Brave, Edge NVDA and Apple jobs were skipped.

Code `ebd8a70` rejects unexpected match fields before they can enter history. It adds a bounded encrypted incident record bound to the selected vault, opaque ID and compare-and-swap version; an owner-only HTTPS endpoint stores ciphertext and refuses stale writes or a different owner. The backup path retains the ciphertext, and incident data-key replacement re-encrypts it. Eight focused incident tests, the HTTPS vault test and backup/restore tests passed locally. Typecheck and the local core suite passed: 198 passes and one existing skip. SonarCloud passed on this head. The first hosted storage run could not show sign-in in Edge or Firefox because the newly imported incident module was missing from the server's static asset list. Code `497cc7b` serves that module; its [hosted run](https://github.com/opensoft/openPass-code/actions/runs/52195817284) failed a native Edge popup interaction before a vault write. Code `f7497e9` adds a guarded test retry only when that popup closes before any write, but its [hosted run](https://github.com/opensoft/openPass-code/actions/runs/52196173423) found that the offline worker had not cached the new crypto dependency. Firefox, Edge and core failed offline unlock while the other required platform jobs passed. These are failed runs, not acceptance evidence.

Code `fec4f4f` adds the incident module to a versioned offline shell and checks the served asset. It also lets an unlocked Personal owner load the encrypted history and save read, dismiss, reopen and reminder decisions through version-checked writes. Lock clears the protected view. The focused incident and HTTPS tests passed 16/16, typecheck passed, and the local core suite passed 199 with one existing skip. The added Chromium synthetic-history test could not start locally because Eagle's Playwright browser lacks `libnspr4.so`; the [exact-head hosted run](https://github.com/opensoft/openPass-code/actions/runs/52197764851) passed core, Firefox, Edge, Windows desktop, Android build and trusted-device jobs, including the new synthetic-history browser case and the corrected offline shell. SonarCloud passed on this head. Draft-only Brave, Edge NVDA and Apple jobs were skipped.

Code `f99b6c3` adds source-neutral exact HTTPS host matching for active saved login summaries, excluding lookalike hosts, insecure sites and archived or deleted items. The unlocked Personal view displays the current response steps and identifies a saved login only while its item revision is current. A late encrypted-history read is discarded after lock. Focused incident tests and typecheck passed locally. Its [hosted run](https://github.com/opensoft/openPass-code/actions/runs/52199651000) passed core, Edge, Windows desktop, Android build and trusted-device jobs, including the new checklist browser case; SonarCloud passed. The Firefox job failed when an unrelated Organization reports test exceeded its eight-second disposable-page navigation timeout before reaching an assertion. This is not a passing full run.

Code `9f61f7d` extends the Chromium history test through mark read, reminder, dismissal, reopen, refresh and lock clearing. Node syntax and diff checks passed locally. Its [hosted run](https://github.com/opensoft/openPass-code/actions/runs/52201483706) passed core, Edge, Windows desktop, Android build and trusted-device jobs, including the expanded Chromium history case; SonarCloud passed. Firefox again failed when a different Organization policy test exceeded the same eight-second disposable-page navigation timeout before an assertion. Code `dc4d381` changes only that shared test helper to wait for document readiness, then the sign-in control, with a bounded 15-second navigation allowance; the policy assertions are unchanged. Its [exact-head hosted run](https://github.com/opensoft/openPass-code/actions/runs/52203383515) passed core, Firefox, Edge, Windows desktop, Android build and trusted-device jobs, plus SonarCloud. Draft-only Brave, Edge NVDA and Apple jobs were skipped.

Brett approved HIBP's public full-catalog source policy on December 28, 2026 UTC, with credential-free unfiltered fetch, daily refresh, visible attribution, one current local snapshot, encrypted incident history and generic external alerts. Code `7d1eec3` adds a bounded parser and fetcher for the public `/breaches` endpoint, holds uncertain or non-site records, strips supplied HTML from the stored model, and keeps one browser-origin snapshot that cannot create findings after 48 hours. Five synthetic adapter and cache tests and typecheck passed locally. Its [exact-head hosted run](https://github.com/opensoft/openPass-code/actions/runs/52205250565) passed core, Firefox, Edge, Windows desktop, Android build and trusted-device jobs; SonarCloud passed. Draft-only Brave, Edge NVDA and Apple jobs were skipped. No HIBP request, site query or alert occurred during these tests.

On December 28, a one-shot source check through the draft parser requested the public, unfiltered [HIBP catalog](https://haveibeenpwned.com/API/V3#GettingAllBreaches) with no credentials or saved vault data. All 1,067 returned notices parsed; 185 were held from actionable matching under the current eligibility rules. The response authorized the QA browser origin with `Access-Control-Allow-Origin: *`. A generated login against one eligible catalog host yielded exactly one in-memory incident match. This check did not open a vault, persist a finding, send an alert or enable recurring monitoring. The repeatable command is `node scripts/qualify-hibp-catalog.mjs` at code `e0332da`; the [exact-head non-Apple run 52371419896](https://github.com/opensoft/openPass-code/actions/runs/52371419896) and SonarCloud passed. Signed-in product execution against the live source, cross-vault matching and delivery acceptance remain open.

The follow-up one-shot browser check used a disposable HTTPS origin and the same product parser, with the public catalog as its only external request. Chrome 159.0.8154.113 and Edge 159.0.4402.78 each parsed 1,067 notices and held 185; request inspection found no cookie, authorization or referrer header. The command is `node scripts/qualify-hibp-browser.mjs <browser-path>` at code `91084cd`. The [exact-head non-Apple suite](https://github.com/opensoft/openPass-code/actions/runs/52374825376/attempts/2) and SonarCloud passed after targeted Edge and Firefox retries. The first attempt failed in an Edge native-popup fill and a Firefox disposable sign-in wait, both outside this source check; both passed on the unchanged head in attempt 2. The live-source browser check itself ran locally, not in that hosted suite. It proves CORS and parser behavior in those browsers against the live catalog. It does not exercise the signed-in openPass UI, vault matching, encrypted persistence or notification delivery; those remain task 3.15 and 3.17 acceptance gates.

The opt-in hosted [one-shot product audit](https://github.com/opensoft/openPass-code/actions/runs/52381061619/job/162021469325) passed on code `bf8b1db` with one test, zero failures. Chromium signed into a disposable Personal vault, created one generated login for a uniquely eligible host in the current public catalog, and ran the explicit full audit through the product UI. It observed one current incident case, checked that its stored ciphertext contained neither the host nor synthetic account, confirmed automatic monitoring remained off, and saw one browser GET to `/api/v3/breaches` without cookie, authorization or referrer. The workflow requires the manual `qualify_hibp_live` input; ordinary PR checks skip it. The [complete opt-in non-Apple workflow](https://github.com/opensoft/openPass-code/actions/runs/52381061619) passed on the same head, including Brave and all three isolated Edge NVDA jobs; the PR-head SonarCloud check passed. This is a hosted signed-in Personal flow against the live public source, but not QA-vault, recurring-feed, cross-vault, notification-delivery or RC1 acceptance.

Code `625a38f` adds a controlled HIBP attribution link beside unlocked results and a local audit planner that compares a fresh snapshot with authorized active login summaries. It plans exact-host cases once, detects source corrections without a duplicate same-revision alert, and holds retired or missing source records for review. Seven focused synthetic catalog and audit tests, typecheck and syntax checks passed locally. Its [exact-head hosted run](https://github.com/opensoft/openPass-code/actions/runs/52207125046) passed core, Firefox, Edge, Windows desktop, Android build and trusted-device jobs, including the Chromium attribution check; SonarCloud passed. Draft-only Brave, Edge NVDA and Apple jobs were skipped. The planner does not persist findings, send alerts, schedule refreshes or enable the live feed.

Code `5d746e3` connects an explicit **Run full Personal audit** action to the full HIBP catalog adapter. It reads active login summaries only after the vault is unlocked, matches exact eligible HTTPS hosts locally, encrypts each new or corrected case before writing it with a version check, and reuses one current public catalog snapshot. A repeated audit plans no duplicate case write. The browser shows covered and skipped login counts, held source notices and catalog time. Newly relevant but unverified notices stay held without an actionable case. Skipped logins, held notices, failed refreshes and interrupted audits report incomplete coverage instead of an all-clear. Lock clears the result and protected case list. Running the audit never enables automatic monitoring. Nine focused HIBP adapter, planner and client tests, seven HTTPS vault tests, typecheck and syntax checks passed locally. The [exact-head non-Apple run](https://github.com/opensoft/openPass-code/actions/runs/52211244351) passed core, Firefox, Edge, Windows desktop, Android build and both trusted-device jobs; SonarCloud passed. The [Chromium browser job](https://github.com/opensoft/openPass-code/actions/runs/52211244351/job/161455432283) explicitly passed the private HIBP audit with a synthetic source, repeated-run deduplication and lock clearing. Daily refresh, persistent owner opt-in, catch-up, external generic alerts and guided mitigation are still open; no live feed or external alert has been enabled.

Code `d983634` follows up on the manual audit with a 30-second bounded catalog fetch and cancellation on Personal lock. The cancellation prevents a stalled public request from keeping the client busy after lock; the audit still discards late results before encrypted writes. Ten focused HIBP tests, typecheck and syntax checks passed locally. Its [exact-head hosted run](https://github.com/opensoft/openPass-code/actions/runs/52213597778) passed core, Firefox, Edge, Windows desktop, Android build, both trusted-device jobs and SonarCloud. Deferred Apple, Brave and Edge NVDA jobs were skipped. The reducer's deduplicated alert keys are planned case keys, not proof of delivery; task 3.17 still needs a durable pending/delivered ledger and catch-up before any external alert is enabled.

Code `5ac6d66` adds a versioned, encrypted owner setting for monitoring opt-in, manual/daily/weekly full-audit choice, generic external-alert choice and last audit coverage. It defaults off, and a partial scheduled audit becomes due for catch-up after an hour while retaining the last complete timestamp. The HTTPS service stores only ciphertext and a version, enforces owner access and compare-and-swap writes, and rekeys the setting during incident restore. The browser offline shell includes the new crypto dependency. Typecheck and 26 local tests passed, covering policy validation, vault/version binding, owner isolation, backup recovery and old-key rejection alongside existing standalone vault paths. The [exact-head hosted run](https://github.com/opensoft/openPass-code/actions/runs/52217606313) passed core, Firefox, Edge, Windows desktop, Android build, both trusted-device jobs and SonarCloud. This is storage and scheduling logic only: no settings screen, automatic catalog refresh, background audit, external alert or live HIBP feed is enabled yet.

Code `b8a2138` adds the owner-side encrypted read/write client with cancellation checks before writes and a version check after the server reply. Typecheck and 27 local tests passed, including a check that the request carries no plaintext audit choice and that cancellation sends no write. Its [exact-head hosted run](https://github.com/opensoft/openPass-code/actions/runs/52219365120) passed core, Firefox, Edge, Windows desktop, Android build, both trusted-device jobs and SonarCloud. The client is not yet wired to a settings screen or background task.

Code `44d7503` adds a not-yet-connected, owner-unlocked monitoring cycle for explicit opt-in. It treats the public catalog's daily refresh separately from the chosen full-audit schedule, retains the previous public snapshot when a refresh fails, retries a partial full audit after an hour, and checks current access before any encrypted write. An uncertain source notice reports incomplete coverage. Nine focused synthetic monitoring tests and typecheck passed locally. No automatic job, settings control, external notification or live catalog fetch has been enabled by this draft code. Exact-head hosted checks remain open.

Code `05c049a` treats a malformed or invalid cached public catalog as a cache miss, so a later authorized audit can fetch and validate a complete replacement. It never uses the invalid entry for a finding. Seventeen focused catalog, audit and monitoring tests plus typecheck passed locally. Its [exact-head hosted run](https://github.com/opensoft/openPass-code/actions/runs/52221063955) passed core, Firefox, Edge, Windows desktop, Android build, both trusted-device jobs and SonarCloud. Deferred Apple, Brave and Edge NVDA jobs were skipped.

Code `7cc6278` records the on-demand Personal audit's covered, skipped and held counts, catalog time and last complete audit under the encrypted owner policy before reporting completion. It leaves monitoring opt-in off. The Chromium fixture checks the first and repeated audit, ciphertext-only storage and no duplicate source request. Typecheck, syntax checks and seven focused local tests passed. The local Chromium launcher could not start because this WSL image lacks `libnspr4.so`; the [hosted Chromium job](https://github.com/opensoft/openPass-code/actions/runs/52223068864) passed this scenario on the later `8088fa2` head. No live feed was enabled.

Code `8088fa2` shows the decrypted last full-audit time and coverage gaps only while Personal is unlocked. Opening or refreshing incident history reads the encrypted owner policy; lock clears the status. Incident history remains available if a malformed policy cannot be decrypted, without reporting an all-clear. The Chromium fixture checks the initial no-audit message, completion display, lock clearing and restored coverage on unlock without another source request. Local typecheck, syntax checks and seven focused tests passed. Its [exact-head hosted run 52223068864](https://github.com/opensoft/openPass-code/actions/runs/52223068864) passed core, Firefox, Edge, Windows desktop, Android build, both trusted-device jobs and SonarCloud. This read-only status does not enable automatic monitoring.

Code `9c1e674` connects an explicit Personal opt-in form and manual/daily/weekly full-audit choice to the encrypted owner policy. Its visible, unlocked client checks the latest policy and item scope before each due cycle, refreshes the public catalog when due and cancels a source request on lock. Checks pause during vault selection and device approval; settings-only denial stops monitoring without treating it as blanket vault revocation. It reports incomplete coverage without an all-clear and provides no external alert option. The [synthetic Chromium fixture in hosted run 52228807265](https://github.com/opensoft/openPass-code/actions/runs/52228807265/job/161511614184) passed no request before consent, one local audit after opt-in, ciphertext-only settings, current-catalog reuse after unlock, lock clearing and opt-out with history preserved. The exact-head run passed core, Firefox, Edge, Windows desktop, Android build, both trusted-device jobs and SonarCloud. Local typecheck, syntax checks, seven standalone HTTPS tests and ten focused monitoring tests passed. No live recurring feed or QA deployment is enabled.

Code `37b38df` extends the hosted Chromium opt-in case with an overdue encrypted weekly audit. The fixture locks Personal before catch-up, then unlocks it and verifies that the due audit completes, advances the encrypted last-complete time, checks the one eligible login, reuses the current public snapshot without another source request and leaves one incident case. Opt-out retains the completed timestamp. The local Node suite passed 245 tests with one existing skip; typecheck, browser syntax and diff checks passed. The [exact-head non-Apple run 52359018033, attempt 2](https://github.com/opensoft/openPass-code/actions/runs/52359018033/attempts/2) passed core including this Chromium case, Firefox, Edge, Windows desktop, Android build and lint, both trusted-device jobs, the aggregate gate and SonarCloud. The first Edge attempt lost its native popup debugging session; the isolated retry passed on the same commit. An earlier Firefox head had separate focus and startup failures; this head lengthened the bounded startup request and expanded the visible keyboard-focus search without removing the assertion. This is synthetic Personal catch-up evidence, not multi-vault, interrupted-source or live-feed acceptance.

Code `450c667` records a source hold inside the encrypted incident when a previously matched HIBP entry becomes retired, unverified, otherwise ineligible or absent from a complete refreshed catalog. The unlocked history says **source needs review**, preserves earlier response actions and their completion state, and reports incomplete audit coverage without a new actionable alert. A catalog entry with an older revision cannot clear a revisioned hold; a later qualifying revision can restore the same case. Retirement is not presented as proof that the earlier breach was false. Thirty-one focused local HIBP, monitoring and incident tests passed, including encrypted hold, repeated refresh, stale reactivation refusal and later restoration; syntax and diff checks passed. The [exact-head hosted run 52232795549](https://github.com/opensoft/openPass-code/actions/runs/52232795549) passed core, Firefox, Edge, Windows desktop, Android build, both trusted-device jobs, the aggregate gate and SonarCloud. Its [Chromium job log](https://github.com/opensoft/openPass-code/actions/runs/52232795549/job/161524227206) passed the private HIBP audit with the held-source message and restored coverage. No live feed, external alert or QA deployment was enabled.

Code `9b11280` separates a discovered alert key from an encrypted pending intent and an adapter-confirmed delivery receipt. It queues an already saved eligible finding once after explicit opt-in, keeps the same opaque token for an uncertain retry, supersedes pending intents after source or site ineligibility, and refuses to infer delivery from a manual finding. A receipt write uses the owner vault key and compare-and-swap version. Twenty-four focused local incident, HIBP and monitoring tests passed, including encrypted receipt storage, stale-write refusal and legacy record migration. The first hosted attempt on `5873e7d` passed core and the new cases but hit unrelated Edge popup and Firefox sign-in timeouts. A test-only Edge functional interaction follow-up retained exact-fill and no-write assertions. The [exact-head non-Apple run on `9b11280`](https://github.com/opensoft/openPass-code/actions/runs/52239028578) passed core, Edge, Firefox, Windows desktop, Android build, both trusted-device jobs, the aggregate gate and SonarCloud. Browser and Android device notifications are the selected first channels; this ledger head still had no notification adapter or live feed.

Code `8740207` adds separate browser service-worker and Android native notification adapters with a fixed generic title and body, an opaque replacement tag and an ordinary sign-in tap target. The Android bridge accepts only same-origin main-frame messages while the app is foregrounded and checks notification permission before posting. A denied permission, missing browser worker or interrupted reply does not produce a delivered receipt. Four focused local JavaScript tests, the host-side Android notice contract, vault HTTPS tests and syntax/diff checks passed. The initial `726d235` hosted attempt caught strict TypeScript indexing and Android Java field-order errors; both were corrected before the [exact-head non-Apple run 52243225210](https://github.com/opensoft/openPass-code/actions/runs/52243225210). That run passed core, Edge, Firefox, Windows desktop, Android build and lint, both trusted-device jobs, the aggregate gate and SonarCloud. The adapters are not called by owner settings or audit cycles; no OS permission request, notification send, QA deployment or live feed was enabled. Owner opt-in wiring, cross-device deduplication, post-unlock review routing and platform acceptance keep task 3.17 open.

Code `5fd52ec` adds a versioned encrypted claim for one opaque channel-and-installation target before a platform notification can be sent. A second target cannot claim or record a receipt for the same pending alert; the original target may retry an uncertain send with the same opaque replacement token. A lost claim reply requires rereading the encrypted record before any send, and a source hold retires an unsent claim. Twenty-six focused local incident, notification, HIBP and monitoring tests passed, including a lost-reply and stale-write check. [Exact-head run 52246641355](https://github.com/opensoft/openPass-code/actions/runs/52246641355) passed on attempt 2: core with typecheck, Edge, Firefox, Windows desktop, Android build and lint, both trusted-device jobs, the aggregate gate and SonarCloud. Attempt 1 had an unrelated 8-second Firefox fixture navigation timeout; rerunning only that job on the same commit passed. The claim and adapters remain disconnected from owner settings and audit cycles. Stable target identity, explicit alert opt-in, post-unlock review routing and hosted platform delivery acceptance remain open; no OS notification, QA deployment or live catalog feed was enabled.

Code `59da796` adds local per-installation notification target IDs. The browser uses an origin-local IndexedDB readwrite transaction; a hosted Chromium and Firefox check confirmed that concurrent tabs share one ID, reopen preserves it and a separate profile gets a different ID. The Android same-origin foreground bridge returns a UUID persisted in private app data with backup disabled; its host-side opaque-token contract and Android build/lint passed. Twenty-seven focused local incident, notification, HIBP and monitoring tests and two local browser profile tests passed. The [exact-head non-Apple run 52251240591](https://github.com/opensoft/openPass-code/actions/runs/52251240591) passed core with typecheck and the new browser check, Edge, Firefox, Windows desktop, Android build and lint, both trusted-device jobs, the aggregate gate and SonarCloud. Physical Android persistence, owner opt-in, alert delivery and post-unlock review routing are still unqualified. No OS permission prompt, notice, QA deployment or live catalog feed was enabled.

Code `16ac134` adds an encrypted, bounded browser-profile and Android-installation consent list to the Personal monitoring policy. A legacy policy without target IDs authorizes no external send; the platform adapters refuse sends without an explicit authorization callback. Changing the audit schedule preserves existing target choices, while turning monitoring off clears them so a later restart needs fresh consent. No owner alert control or audit-cycle delivery is wired yet. Eleven focused local policy and notification tests, 23 standalone HTTPS and backup tests, and syntax/diff checks passed. Two hosted attempts on this head passed the S08 and aggregate core gates, Edge, Android build and lint, Windows desktop, both trusted-device jobs and SonarCloud, but each hit different 8-second Firefox waits in older offline and session fixtures. The test-only `aff0d8c` follow-up lengthened those four Firefox waits to 15 seconds without changing their assertions. Its [exact-head non-Apple run 52260367981](https://github.com/opensoft/openPass-code/actions/runs/52260367981) passed core with typecheck, Firefox, Edge, Windows desktop, Android build and lint, both trusted-device jobs, the aggregate gate and SonarCloud. Brave, Edge NVDA and Apple jobs remained deferred. No OS permission prompt, notice, QA deployment or live catalog feed was enabled. Task 3.17 remains open for owner opt-in controls, current-policy checks immediately before delivery, post-unlock review routing and hosted browser and physical Android notification acceptance.

Code `a861477` connects a separate Personal device-notice choice to the encrypted installation policy. Only that explicit action requests browser or Android notification permission. A dedicated root-scoped browser worker accepts generic notification clicks and has no fetch or vault cache handler. The local audit queues eligible findings only when alert targets are present; before a platform send the client rereads encrypted consent, the current full catalog, active saved-login scope and incident history, durably claims the delivery for one target, then repeats those checks. An accepted generic notification gets an encrypted versioned receipt; interruption leaves a retryable claim. Focused synthetic tests passed for browser and Android sends, duplicate suppression, consent withdrawal, stale source and scope, a lost claim reply and lock before send. Typecheck and the full local Node suite passed with the Linux Node path corrected; a new Chromium installation and opt-out fixture is awaiting hosted execution. This draft has not deployed a live feed, requested an OS permission from the QA vault or sent a live notice. Interrupted opt-in catch-up, post-unlock review routing, hosted browser and physical Android notification acceptance remain open.

The [first hosted run 52265502888](https://github.com/opensoft/openPass-code/actions/runs/52265502888) passed SonarCloud and the other non-Apple jobs but failed two synthetic fixture assertions. Code `9fa1d72` corrected both and added catch-up for a saved finding after notice opt-in. The [second run 52267538405](https://github.com/opensoft/openPass-code/actions/runs/52267538405) failed because headless Chromium discarded the OS notice before `getNotifications()` readback. The [third run 52269390459](https://github.com/opensoft/openPass-code/actions/runs/52269390459) returned the first `false` from an asynchronous Playwright receipt check. Neither failure proved delivery. Code `c03be8e` replaced that check with bounded readback of the encrypted delivered receipt. Its [run 52271160119](https://github.com/opensoft/openPass-code/actions/runs/52271160119) was superseded when the new two-browser installation-ID fixture waited for HTTP server shutdown before closing its browsers. Code `7631228` closed browsers first; local Chromium and Firefox target tests passed. Its [exact-head non-Apple run 52273039254](https://github.com/opensoft/openPass-code/actions/runs/52273039254) passed core, including the encrypted receipt readback and two-browser target storage, Edge, Firefox, Windows desktop, Android build and lint, both trusted-device jobs, the aggregate gate and SonarCloud. A full local Chromium accessibility run also passed.

Code `cfb1ec7` adds a passing local regression for an interrupted receipt write: only the claiming installation retries with the same token. Its [exact-head run 52275486810](https://github.com/opensoft/openPass-code/actions/runs/52275486810) passed core, Edge, Windows desktop, Android build and lint, both trusted-device jobs, the aggregate gate and SonarCloud. The first Firefox extension attempt failed an existing popup keyboard-focus assertion during the offline-wallet scenario; the same job passed on attempt 2 without a code change. The hosted browser checks are synthetic; they do not establish physical Android notification acceptance or a live feed. No QA deployment or pilot activation occurred.

Code `a62a9e1` stages a scoped Family and shared notice sender using the existing generic browser/Android adapter. Before a platform call it rechecks encrypted installation consent, current catalog and affected item, membership, key generation, rotation hold and Family audience. Claim and receipt are separate encrypted versioned writes; a lost receipt retries the same target and token. Code `00ce315` blocks a duplicate affected site across two item-bound cases until there is a vault-level claim to coordinate it. Five scoped local service tests and the full Node suite passed. The [exact-head non-Apple hosted run, attempt 3](https://github.com/opensoft/openPass-code/actions/runs/52701225318/attempts/3) passed core, scoped Chromium and Firefox checks, Edge, Windows desktop, Android build, trusted-device jobs, aggregate gate and SonarCloud. Attempt 1 hit unchanged scheduled-audit browser timeouts and a Firefox sign-in wait; attempt 2 passed core but hit a separate Firefox sign-in wait; attempt 3 passed Firefox on the same code head. This helper is not called by the UI, so shared external alerts are not enabled. Shared consent controls, Employee delivery, physical Android and RC1 qualified-source acceptance remain open.

Code `50c1b2c` stages same-site notice coordination across item-bound Family and shared cases. A complete encrypted coverage receipt pins the current inventory; an encrypted in-progress hold blocks delivery while cases are being written and remains after interruption. The custodian chooses one case for a report/site key, with a versioned claim and receipt, and rechecks current consent and scope immediately before the generic platform adapter. A shared editor cannot send because archived cases are outside that role's view. Local typecheck, 23 focused checks and the full Node suite passed (299 passed, one existing skip). The [exact-head non-Apple hosted run](https://github.com/opensoft/openPass-code/actions/runs/52709077536) passed on the first attempt with scoped Chromium and Firefox, core, Edge, Windows desktop, Android build, trusted-device jobs, aggregate gate and SonarCloud. The helper has no product UI caller; live notifications remain off. Code `557047d` adds synthetic simultaneous-client checks for two matching items and two opted-in installations. The versioned claim permits one platform send; a losing 409 claim is a safe no-send result. Local typecheck and the full Node suite passed (300 passed, one existing skip). Hosted non-Apple results: [exact-head non-Apple run 52713290120](https://github.com/opensoft/openPass-code/actions/runs/52713290120) passed core, scoped Chromium and Firefox, Edge, Windows desktop, Android build, both trusted-device jobs, the aggregate gate and SonarCloud. Product installation controls, Employee delivery, physical multi-client and Android acceptance, and RC1 qualified-source checks remain open.

Code `38f3121` stages custodian-only Family and shared per-installation notice controls in the selected unlocked vault. A settings-only encrypted choice clears the current coverage proof; a full audit must run again before delivery. The owner or Family manager explicitly chooses OS permission, and the off control removes that installation target. Local typecheck, the Node suite (301 passed, one existing skip), and ten scoped browser cases in each of Chromium and Firefox passed. Code `2579040` keeps New login usable during a held notice-status request. Hosted non-Apple results: [exact-head non-Apple run 52722171474, attempt 2](https://github.com/opensoft/openPass-code/actions/runs/52722171474/attempts/2) passed core and scoped Chromium/Firefox, Edge, Windows desktop, Android build, both trusted-device jobs, the aggregate gate and SonarCloud. Attempt 1 passed the other required jobs but its Windows Edge toolbar helper exited before the native popup assertion; the unchanged head passed Edge on attempt 2. The sender still has no product UI caller, so no external shared notice is enabled. Employee, physical Android and RC1 source acceptance remain open.

Code `66738d5` connects the Family and shared product UI to the staged sender after a current full audit and on later unlock. The audit queues encrypted pending intents only with an opted-in installation; the product checks current OS permission and inventory coverage before the sender rechecks the source, item revision, access, consent and durable claim. Local typecheck and the Node suite passed (301 passed, one existing skip). All 12 scoped browser cases passed in each of Chromium and Firefox; synthetic product cases saw one generic notice per Family/shared vault, no duplicate on another audit, and a pending no-send after permission withdrawal. The first hosted attempt on `66738d5` exposed an extra scheduled audit on unlock (coverage version 4 instead of 2); code `2af47ae` restores historical credit before the pending decision, and the affected Chromium and Firefox cases passed locally. Hosted non-Apple results: [exact-head non-Apple run 52730379245 on `2af47ae`](https://github.com/opensoft/openPass-code/actions/runs/52730379245) passed core with scoped Chromium and Firefox, Edge, Windows desktop, Android build, both trusted-device jobs, the aggregate gate and SonarCloud. [Superseded run 52729500654 on `66738d5`](https://github.com/opensoft/openPass-code/actions/runs/52729500654) caught the extra audit in its core browser step; it was cancelled after the corrected head started. The PR remains draft: Employee delivery, physical Android notification return, interrupted-send acceptance on a device and RC1 qualified-source use remain open, and no live feed or QA notification channel was enabled.

Code `e306c58` adds a generic browser-notice review hint. The root-scoped worker carries no protected details in the URL. The app removes the hint from the address bar, keeps it tab-local for at most ten minutes, and opens Personal incident history only after current sign-in and unlock, device consent, browser permission, a current full catalog, unchanged saved-login scope and an encrypted delivered receipt for that installation. A locked vault and withdrawn consent expose no incident details through the hint. Seven focused notification and route tests, fourteen standalone HTTPS tests, typecheck, syntax and a local Chromium scenario passed; that scenario exercised a generic tap route while locked, authorized post-unlock review and refusal after opt-out. This qualifies only the synthetic browser route. Physical Android tap-to-review, interrupted-send acceptance on a device and live-source qualification remain open. No live feed, QA notification channel, store publication or pilot was enabled.

The [exact-head non-Apple run 52281367476](https://github.com/opensoft/openPass-code/actions/runs/52281367476) passed core, including the Chromium accessibility route scenario, Edge, Windows desktop, Android build and lint, both trusted-device jobs, the aggregate code gate and SonarCloud. Firefox's organization-report fixture timed out after eight seconds waiting for its initial sign-in link on attempt 1. The exact failed scenario passed locally in 3 seconds, and [Firefox attempt 2](https://github.com/opensoft/openPass-code/actions/runs/52281367476/job/161690270576) passed all Firefox steps on the unchanged code head. This hosted run uses synthetic fixtures, not a physical Android notification or live HIBP feed.

Code `812f138` adds a fixed Android notification intent that returns to the ordinary vault entry with a generic review hint. The native bridge accepts only the exact entry URLs and exposes a separate status action that reads current OS notification permission without prompting. The web client applies the existing post-unlock review gate to an Android installation with encrypted consent and a delivered receipt. Nine focused JavaScript notice and route tests, typecheck, a host-side Java contract check and a local Chromium scenario with a simulated Android bridge passed. The scenario confirmed a generic delivered receipt, locked redaction, post-unlock review and no second permission request. These tests do not establish actual notification tap delivery, background activity timing or physical Android acceptance; those and interrupted-send acceptance remain open for RC1. No QA deployment or live HIBP feed was enabled.

The [exact-head non-Apple run 52286973936](https://github.com/opensoft/openPass-code/actions/runs/52286973936) passed core, including the simulated Android review in Chromium, Edge, Firefox, Windows desktop, Android build and lint, both trusted-device jobs, the aggregate gate and SonarCloud on `812f138`. A local review then found that a wrong-typed extra to the exported Android activity could make the generic review-intent read throw. Code `e534701` catches malformed parcel or type data and treats it as an ordinary launch. The [final-head non-Apple run 52289629817](https://github.com/opensoft/openPass-code/actions/runs/52289629817) passed core, including the simulated Android return in Chromium, Edge, Firefox, Windows desktop, Android build and lint, both trusted-device jobs, the aggregate gate and SonarCloud on `e534701`. No physical Android notification was exercised.

Code `80f1efd` adds a draft manual response checklist under unlocked Personal history. It shows action-type advice, opens the current saved login for a manual password change, and records owner-reported external actions or reasoned inapplicable steps in encrypted incident history with a versioned write and a fresh saved-login revision check. The manual path cannot credit a password change. Code `06a4213` gives each action and reason field a distinct screen-reader name tied to its step and account. Sixteen focused local incident tests, typecheck, syntax and diff checks passed. Local Chromium could not launch in this WSL image because `libnspr4.so` is absent; the [exact-head non-Apple run 52295214198](https://github.com/opensoft/openPass-code/actions/runs/52295214198) passed the hosted Chromium checklist scenario, core, Edge, Firefox, Windows desktop, Android build and lint, both trusted-device jobs, the aggregate gate and SonarCloud. The browser scenario saved an owner-reported session review while leaving the password change outstanding and confirmed it after a history refresh. This is synthetic checklist evidence, not a qualified site submission or proof that an external step occurred.

Code `dbd4ad2` exposes retired response actions only in the unlocked owner view and distinguishes a retracted notice from a currently actionable report. The history screen shows the current report revision and reported categories, explains source holds and retractions, and keeps earlier completed or owner-reported work visible without making it current advice. Sixteen focused local incident tests, typecheck, syntax and diff checks passed. The [exact-head non-Apple run 52298664715](https://github.com/opensoft/openPass-code/actions/runs/52298664715) passed the hosted Chromium correction/retraction scenario, core, Edge, Firefox, Windows desktop, Android build and lint, both trusted-device jobs, the aggregate gate and SonarCloud. The synthetic browser case changed a notice from credentials and sessions to credentials and factors, kept the earlier owner-reported session review, opened the new factor step, then retracted the notice and verified that current advice disappeared while prior work remained. Marking the retraction read changed its state to retracted; locking removed protected history from the page. This is synthetic owner-history evidence. It does not establish a complete source-update timeline, cross-vault scope-loss acceptance or RC1 use with a qualified source.

Code `76a693a` extends the hosted Chromium manual-audit case through the HIBP public full-catalog adapter. After an owner-reported account-activity step, a later synthetic catalog revision changed the reported categories from passwords to email addresses. The next explicit audit reopened the same encrypted case as updated, retained the owner-reported work, retired obsolete password advice and opened identity-review advice. A retired source entry then held current advice without claiming retraction or erasing prior work; a newer restored entry cleared the hold. Four unfiltered catalog fetches occurred only after the public snapshot was made stale, and a repeated audit reused the current snapshot. The [exact-head non-Apple run 52302106934](https://github.com/opensoft/openPass-code/actions/runs/52302106934) passed the Chromium scenario, core, Edge, Firefox, Windows desktop, Android build and lint, both trusted-device jobs, the aggregate gate and SonarCloud. This is synthetic adapter acceptance, not full source qualification or a live feed.

Code `3f93d15` adds a protected, unlocked-only recent source-update sequence to the incident record and Personal history view. It records report corrections, retractions, source holds and restorations with the observed date, source revision and reported categories. A repeated report does not append an event. Legacy records and sequences beyond 16 entries explicitly say earlier updates are unavailable; the current report and owner response work remain. Seventeen focused incident tests, five focused HIBP audit tests, typecheck, syntax and diff checks passed locally. The [exact-head hosted run 52331189358](https://github.com/opensoft/openPass-code/actions/runs/52331189358) passed on attempt 2: core including Chromium source-history assertions, Edge, Firefox, Windows desktop, Android build and lint, both trusted-device jobs, the aggregate gate and SonarCloud. The first Edge attempt timed out in the existing offline native-popup test; the same test passed on retry without a code change. This is a bounded recent sequence, not the complete source-update timeline required to close task 3.19.

Code `71604be` adds an explicit no-current-match state after the last affected saved login is archived. Current advice is retired, earlier owner work stays encrypted and visible only after unlock, and a previously delivered generic alert cannot open that case without a current authorized match. The first [hosted scope-loss run 52337297796](https://github.com/opensoft/openPass-code/actions/runs/52337297796) caught report-wide identity advice persisting after archive; the follow-up corrected the action builder and passed 24 focused local incident, audit and route tests plus typecheck. [Exact-head hosted retry 52339166432](https://github.com/opensoft/openPass-code/actions/runs/52339166432) passed the Chromium archive-to-audit browser check, full non-Apple suite, aggregate code gate and SonarCloud. Shared and Employee vault coverage and broader RC1 scope-change acceptance remain open.

Code `abbf057` stores each prior encrypted incident record version in the same transaction as its successor. A currently authorized owner loads bounded ciphertext pages only after unlock and reconstructs every source event retained since the first archived version; pre-archive gaps remain labeled incomplete. A local 55-version test covered paging, version ordering, stale-write refusal and owner scope. The incident-restore test rekeyed the archived ciphertext and verified that the retired key could not open it. The full local Node suite passed 245 tests with one existing skip. The [exact-head hosted run 52348824008](https://github.com/opensoft/openPass-code/actions/runs/52348824008/attempts/2) passed core including the Chromium history view, Firefox, Windows desktop, Android build and lint, both trusted-device jobs, the aggregate code gate and SonarCloud. Edge's first attempt timed out in the existing offline wallet popup test; its isolated retry passed on the same commit without a code change. This qualifies the synthetic Personal archive view, not cross-vault history or RC1 use with a qualified source.

A one-time read-only compatibility fetch through the adapter retrieved the complete public catalog on December 28, 2026 UTC: 1,065 records parsed, with 881 eligible under the approved conservative policy. The request used only `/api/v3/breaches`, supplied no saved sites, accounts, passwords or API key, and did not store a snapshot or enable recurring fetches.

Code `9bc89d1` binds the existing shared and Family key-replacement request to a removal epoch; a second member removal invalidates a prior replacement even if the key generation is unchanged. Code `94fce58`, refined by `868e474` and `aa40d77`, adds a separate staged rotation path for a vault with incident history. The manager or owner stages at most 32 ciphertext rows per request, covering active items, current incident cases and archived revisions. Finalization streams the staged archive, checks the exact unchanged row set and switches ciphertext and the key wrap in one transaction before lifting the write hold. The former one-call path refuses incident history. Disposable shared and Family HTTPS tests covered a second removal, stale generations, duplicate and missing rows, changed ciphertext, successful complete rotation and revoked readers. A separate persistent-database test restarted between pages and forced a failure after the key update; the transaction left the old item, case, archive, key and write hold intact, then completed on retry. Local typecheck and the full Node suite passed with 248 tests and one existing skip. The [exact-head non-Apple workflow 52389358825, attempt 2](https://github.com/opensoft/openPass-code/actions/runs/52389358825/attempts/2) passed core with the new rotation tests, Chromium, Edge, Firefox, Windows desktop, Android build, both trusted-device jobs, the aggregate gate and SonarCloud. Attempt 1 lost an Edge native popup debugging target and timed out after eight seconds on an existing Firefox offline-wallet page load; both jobs passed on the unchanged head in attempt 2. Brave, Edge NVDA, Apple and the opt-in live HIBP check were skipped in this ordinary PR run. Family and shared incident read/write APIs are still closed; this protocol does not qualify cross-vault incident custody or permit production use.

Code `00c2c34` qualifies the generic return for synthetic Personal notices without placing case or vault identity in the URL. The signed-in entry stays neutral until the owner chooses Personal after unlock; an old notice cannot automatically select another current case. After an explicit choice, the client checks current consent, source, scope and delivered state. Archive and opt-out paths refuse review. The simulated Android bridge follows the same neutral return in Chromium. The [exact-head non-Apple hosted run](https://github.com/opensoft/openPass-code/actions/runs/52687591378) passed Chromium, core, Firefox, Edge, Windows desktop, Android build, trusted-device jobs, aggregate gate and SonarCloud. Physical Android and scoped Family, shared and Employee return acceptance remain open.

Code `a29130e` extends the same-source browser acceptance across five distinct encrypted cases: Personal, Family, independent shared, Studio and Other. Chromium and Firefox each showed one selected-scope history row and a complete source timeline. Family and Studio read choices advanced only their own encrypted inbox versions; the peer shared and Other cases remained unread at version 1, Personal stayed unchanged, and locking cleared scoped history. The [exact-head non-Apple workflow, attempt 2](https://github.com/opensoft/openPass-code/actions/runs/52690911867/attempts/2) passed the changed core cases, Edge, Firefox extension, Windows desktop, Android build, trusted-device jobs, aggregate gate and SonarCloud. The separate Firefox extension job timed out on an existing retired-link sign-in wait in attempt 1 and passed on an unchanged-head failed-job retry. Physical Android, scoped old-notification revocation and RC1 qualified-source checks remain open.

Code `d672477` covers browser history after shared membership and Employee item-grant withdrawal. A disposable reader saw each case while authorized, lost the open view and subsequent reads after removal, and saw no site or case when a simulated old generic notice returned to the neutral review entry. The owner retained both protected cases. The [exact-head hosted run](https://github.com/opensoft/openPass-code/actions/runs/52696045211) passed this case in Chromium and Firefox, all non-Apple required jobs, the aggregate gate and SonarCloud. Scoped external notification delivery, physical Android and RC1 source qualification remain open.

Code `b1769b3` adds the corresponding revoked Family reader to the disposable browser case. The reader first saw the encrypted Family incident, then lost the open view and protected API access when the owner removed the grant. The owner retained the case and the Family vault required key rotation. An old generic notice returned to neutral review without showing the revoked Family site or case. The first hosted attempt exposed a test-sequence omission before the neutral URL visit; the corrected [exact-head non-Apple run 52840233318](https://github.com/opensoft/openPass-code/actions/runs/52840233318) passed the Family and shared step in Chromium and Firefox, all required non-Apple jobs, the aggregate gate and SonarCloud. This is synthetic browser return evidence. Physical Android notice return, live recurring feed and RC1 acceptance remain open.

### Current public-catalog check across writable scopes

The opt-in [one-shot hosted job](https://github.com/opensoft/openPass-code/actions/runs/52822107996/job/163510212686) passed on exact draft code head `756755fba86018b9bfb2dea4ae7798ae2559b066` on December 30, 2026 UTC. Its two explicit steps signed into disposable Chromium vaults, checked the current unfiltered public HIBP catalog through a Personal audit, then reused one credential-free catalog response across Personal, Family, an independent shared vault and two Employee companies. The five-scope case checks require one distinct incident per scope, selected-scope history and source-update views, independent read choices, and an account-wide coverage claim that becomes invalid after a new shared vault appears. Request assertions require exactly one catalog GET with no cookie, authorization or referrer. The job did not open Brett's QA vault or enable recurring monitoring.

The [same-head non-Apple workflow](https://github.com/opensoft/openPass-code/actions/runs/52822107996/attempts/2) passed after a failed-jobs-only retry. Attempt 1 passed the HIBP one-shot, Brave, Edge, all three isolated Edge NVDA jobs, Firefox, Windows desktop, Android build and both trusted-device jobs; its core job reached the 30-minute limit without a failed assertion, which also failed the aggregate gate. Attempt 2 passed the core and aggregate gate on the unchanged code head. Apple jobs were skipped by policy. The [required PR checks](https://github.com/opensoft/openPass-code/pull/143) and SonarCloud also passed on that code head.

This is a writable-scope, foreground browser qualification. The separate reader-only Employee scenario remains pending because it cannot produce a shared incident and coverage receipt under the current policy; it must not be counted as an account-wide all-clear. Physical Android notification delivery, live recurring operation, RC1 acceptance and tasks 3.17–3.19 remain open. A confirmed public source match identifies a saved site, not proof that the particular saved account was breached. No site change or live pilot action was performed.

### Site-rule generation and approval binding for automatic upgrades

[Draft code #142](https://github.com/opensoft/openPass-code/pull/142) adds a cryptographically random generator for a qualified site's known maximum length, allowed characters and required classes, with a strong configurable default when the maximum is unknown. It rejects unsupported lengths and contradictory rules. On code `72b8108`, the four focused password-workflow tests and typecheck passed; the local core suite had 192 passes and one existing skip. A test-only follow-up at `fd1cdaf` extended initial Firefox sign-in readiness after two unrelated hosted timeouts. The [hosted PR run](https://github.com/opensoft/openPass-code/actions/runs/52166824767) passed its required core, Edge, Firefox, Windows, Android build and trusted-device jobs on `fd1cdaf`; SonarCloud passed on that head. Draft-only Brave, Edge NVDA and Apple jobs were skipped.

Code `4433d82` adds a site-independent approval binding for selected active logins. It records the vault, item revision, account, exact HTTPS origin and adapter version without including a password; a changed revision, account, origin, adapter or vault fails revalidation before a future site submission. Three focused approval tests, typecheck and the local core suite passed on this revision: 195 passes and one existing skip. The [hosted run](https://github.com/opensoft/openPass-code/actions/runs/52169312189) passed its required core, Edge, Firefox, Windows, Android build and trusted-device jobs on `4433d82`; SonarCloud passed on the same head. Draft-only Brave, Edge NVDA and Apple jobs were skipped.

Code `2ef4ac6` adds an authenticated encrypted pending record for the selected vault and item. It keeps the previous and candidate passwords, account, origin, adapter binding and stage inside ciphertext so a future durable store can recover the same candidate after interruption. Three focused tests passed for serialization, wrong-key and wrong-scope refusal, tampering and invalid records. Typecheck and the local core suite passed: 198 passes and one existing skip. The [hosted PR run](https://github.com/opensoft/openPass-code/actions/runs/52171601143) passed the required core, Edge, Firefox, Windows desktop, Android build and trusted-device jobs on this exact head; SonarCloud passed. Draft-only Brave, Edge NVDA and Apple jobs were skipped. Durable storage, state transitions and actual recovery were not implemented at this head.

Code `454f423` adds an owner-scoped opaque pending record to the standalone service. It persists across restart, permits one outstanding change per Personal vault, checks the selected item revision at creation and uses a state version to reject stale replacement and retirement. The current login password stays active while the candidate is pending. Snapshot restore and incident data-key rotation retain the encrypted candidate, invalidate old state versions and require site-outcome verification. Local typecheck, focused HTTPS and recovery tests, and the core suite passed: 202 passes and one existing skip. The [hosted PR run](https://github.com/opensoft/openPass-code/actions/runs/52175133529) passed the required core, Edge, Firefox, Windows desktop, Android build and trusted-device jobs on this head; SonarCloud passed. Draft-only Brave, Edge NVDA and Apple jobs were skipped. The browser does not yet invoke this API, and no real-site adapter has been qualified.

Code `2304f7a`, refined by `21c57a1`, adds an atomic commit for the exact pending attempt, state version and active login revision. It rejects a stale or archived item and refuses to drop an attached file; a client must re-encrypt the attachment for the next revision. The service commits the new ciphertext and retires pending recovery in one transaction, but it cannot itself prove site acceptance. Local typecheck, focused store and HTTPS checks, and the core suite passed: 205 passes and one existing skip on `2304f7a`; the focused checks passed again on `21c57a1`. The [hosted code run](https://github.com/opensoft/openPass-code/actions/runs/52178625538) passed the required core, Edge, Firefox, Windows desktop, Android build and trusted-device jobs on `21c57a1`. SonarCloud passed with zero new duplicated lines and no open issues. Draft-only Brave, Edge NVDA and Apple jobs were skipped. No real site was contacted and no saved login was changed.

Code `f9a32db` connects the owner-scoped pending read to Personal unlock and item refresh. The browser decrypts and checks the pending target against the saved login, displays a password-free notice for a changed item or uncertain site result, and clears it on lock. A failed pending read warns the owner without writing a login. Five focused approval and recovery tests, typecheck and the local core suite passed: 208 passes and one existing skip. The new synthetic Chromium recovery test passed in the first [hosted run](https://github.com/opensoft/openPass-code/actions/runs/52181743244). A pre-existing credential-health browser assertion in that run rejected the new read-only pending-status request; `6722ff4` updates the assertion to allow only the same-origin GET of that endpoint while retaining the no-write and no-secret checks. The [revised hosted run](https://github.com/opensoft/openPass-code/actions/runs/52183061642) passed the required core, Chromium, Firefox, Edge, Windows desktop, Android build and trusted-device jobs on `6722ff4`. SonarCloud passed on the same head. Draft-only Brave, Edge NVDA and Apple jobs were skipped. The local Ubuntu browser could not start because its Chromium runtime lacks `libnspr4` and `libnss3`.

Code `a7d8c76` adds an owner-facing Personal review of active saved logins. Its model ranks a supplied account-exposure flag ahead of weak or reused passwords and site advisories, carries prior health findings only across an unchanged item revision, and keeps duplicate accounts, invalid sites and sites without a qualified adapter in a guided list. No live account-exposure source is configured. The production adapter registry remains empty: the automatic approval form is unavailable, and the review makes no site or vault writes. Six focused tests, typecheck and the local core suite passed: 209 passes and one existing skip. The [hosted code run](https://github.com/opensoft/openPass-code/actions/runs/52185509853) passed the required core, Firefox, Edge, Windows desktop, Android build and trusted-device jobs, plus SonarCloud. The Chromium accessibility step passed 53 cases, including the synthetic guided-review and pending-recovery cases; the guided review made no site or vault writes and cleared on lock. Draft-only Brave, Edge NVDA and Apple jobs were skipped. This is a review foundation, not an accepted batch or a site upgrade.

Code `b61f8d3` adds a reusable scope check for a future qualified adapter before account check, password submission, MFA response or outcome verification. It rejects changed vault, item revision, account, adapter, or exact HTTPS document origin; the MFA branch also rejects a mismatched, expired or marked-consumed challenge. This check does not submit a code or password, consume a challenge, verify site acceptance or activate an adapter. Eight focused tests and typecheck passed; the local core suite passed with 211 tests and one existing skip. The [hosted code run](https://github.com/opensoft/openPass-code/actions/runs/52188125373) passed its required core, Firefox, Edge, Windows desktop, Android build and trusted-device jobs, and SonarCloud passed on this exact head. Draft-only Brave, Edge NVDA and Apple jobs were skipped. The production registry remains empty and no site was contacted.

Code 0e8de03 adds an owner-clicked guided handoff that opens only the validated saved HTTPS origin without an opener, referrer, account or secret. Code 61db65e confirms an encrypted pending write before the approved site-flow callback receives either password. Code efd6018 adds a guarded synthetic account check, password submission and separate fresh sign-in verification before atomic promotion. It rechecks the pending attempt and current target before each site step, prepares any attached file before submission, and preserves the old item and encrypted pending record when site verification is uncertain. The [exact-head non-Apple run 52657478227](https://github.com/opensoft/openPass-code/actions/runs/52657478227) passed the synthetic HTTPS form, core, Firefox, Edge, Windows, Android build, both trusted-device jobs, aggregate gate and SonarCloud. The local browser could not start without WSL Chromium shared libraries; the hosted browser test passed. The first two hosted heads exposed only browser test-harness setup and hidden-element wait errors, corrected on the passing head.

Code b3871c8 adds owner-supplied code continuation for an approved MFA challenge during account check, change submission or outcome verification. It persists an encrypted challenge-pending stage, checks the current attempt, item, exact site document, account and deadline before and after the code is supplied, and sends one code to that challenge. Cancellation, expiry, redirection and vault lock leave the old item unchanged. A successful MFA response still requires a separate site acceptance check before promotion. The [exact-head non-Apple run 52660361589, attempt 2](https://github.com/opensoft/openPass-code/actions/runs/52660361589/attempts/2) passed the four MFA service cases, core, Firefox, Edge, Windows, Android build, both trusted-device jobs, aggregate gate and SonarCloud. Attempt 1's existing Edge native popup test timed out after the popup was dismissed with zero writes; the unchanged-head Edge retry passed.

The client still has no registered real-site adapter or explicit one-time-code link to a login account and origin. Owner-facing automatic batch execution, linked-code MFA, real-site acceptance and full interrupted-change recovery remain unqualified. Task 3.16 stays open; no production site, saved QA login or live environment was changed.

## Standalone shared vault evidence

The Chromium and HTTPS fixture created two shared vaults, assigned editor, viewer and guest roles, and verified an editor could change a login. The service denied writes by the viewer and guest, management by an editor, cross-tenant access, private-vault access by a guest, and a second active guest membership. Removing the guest blocked subsequent requests and a live browser recheck cleared the revealed password. The protected audit recorded the role, actor, target, vault and outcome. A storage check confirmed that the unlock codes and login values stayed outside server plaintext. [Implementation and checks](https://github.com/opensoft/openPass-code/pull/28)

The initial Chromium test covered current shared login revisions. Later checks cover [key rotation after removal](#standalone-vault-policy-checks) and [organization access](#standalone-organization-access-evidence). Recipient-specific key delivery, shared recovery, ownership transfer and broader shared item support remain open. Shared vaults require an online connection. Passkeys stay in openWallet.

### Cross-tab sign-out and standalone WebKit recovery

Local Windows checks used [assembly 3dd02f5](https://github.com/opensoft/openPass/commit/3dd02f5e2e7646f3fb3bf12e11c385feb234577a)
and a combined patch against
[code fccc1e5](https://github.com/opensoft/openPass-code/commit/fccc1e5de092da618dcba1f59600b347569e841a).
The patch SHA-256 was
`0b41d7bf509493f261c614b26dff3107a83b3cc61f782318d42c913774cb4f64`.
Each test used disposable profiles, synthetic data and a loopback service.

On the pinned implementation, four WebKit tests saw **Sign in** while
the sign-out response was still on hold. In two recovery runs an
immediate reload timed out waiting for the sign-in link to reappear.
Those observations concern the timing of the prompt. Neither test
established access after a confirmed sign-out.

The patched personal and shared vaults locked immediately in both tabs.
Each run initiated sign-out from both views in turn and checked a single
request. Chromium 159.0.8154.6, Edge 159.0.4402.55, Firefox 159.0 and
Playwright WebKit 27.2 each passed ten cases in
`tests/browser/vault-sign-out.mjs`. The test controlled the service response
and local storage separately.

| Condition | Observed in both vaults unless indicated |
| --- | --- |
| Delayed success | Sign-in stayed hidden until confirmation. Reloading both tabs required sign-in. |
| Service returned 503 | Both tabs reported that the service had not confirmed sign-out. |
| Offline storage check rejected | The warning named browser storage. Reloading both tabs required sign-in. |
| Both operations failed | Both tabs reported that sign-out could not be confirmed. |
| Initiating tab closed before the local check finished | The remaining tab stayed locked. After 21 simulated seconds it offered sign-in with an unconfirmed result. |

`tests/browser/standalone-safari.mjs` ran twice in Playwright WebKit, first
without openWallet and then with an enrolled but unreachable wallet.
Both runs created a vault, saved and searched a login, locked and unlocked
it, and checked the saved password. Cutting the loopback connection and
reloading retained the encrypted draft. Restoring connectivity and
signaling the online event made no write until explicit sync. A concurrent
edit produced a conflict. Keeping the local draft as a separate item
preserved both passwords. Removing trusted access from another profile
suspended offline unlock and retained the next draft without uploading it.
Emergency-kit recovery in a fresh profile rejected the previous passphrase,
preserved the recovered password and stayed signed out after reload.

Six incident recovery runs passed in Chromium, Edge and Firefox. Both
emulated mobile runs passed with the Android Java importer at revisions
1 and 3. All 23 Chromium accessibility tests passed. The Node suite passed 134 tests.
Windows skipped two Linux-only SSH and Git signing tests. Type checking
passed. See the [hosted candidate](#hosted-standalone-candidate-9eddb3f)
for the later installed Safari and VoiceOver checks.
Signed native devices, independent assessment, the staffed support drill
and release acceptance remain separate gates.

### Shared vault disconnect and session checks

On December 12, 2026, local Windows tests opened the standalone personal and shared vaults through disposable sign-in with openWallet unavailable. Chromium 159.0.8154.6, Edge 159.0.4402.55 and Playwright Firefox 159.0 reproduced two failures on [the original code](https://github.com/opensoft/openPass-code/commit/25b0dcdce8c747d6f382e0a0730b8afcc8ed32c8). Without the disconnect notification, selecting **Edit shared login** left the vault unlocked while the network was offline. In a separate test, an unlock that received a disconnect signal could still open the workspace when the last successful server reply arrived.

The local fix passed the following checks in all three browsers.

- With the disconnect notification withheld, clicking **Edit shared login** or pressing Tab during an edit locked the workspace before the next access poll. The view cleared the revealed password, pending replacement and item list. Offline unlock failed and cleared the code. A fresh online unlock returned the original password.
- When the test delivered a disconnect signal during the pending unlock, the late response left the view locked. A fresh unlock succeeded.
- Loss of the shared access endpoint locked the view even while the session endpoint remained reachable. Simulated session expiry cleared both the personal and shared views.
- Changing the group policy from editor to viewer removed the edit action. Removing the member locked the shared vault and cleared its revealed password. The administrator could read the organization report and the member could not.

The tests used loopback services, browser network controls and simulated clocks. The hosted jobs below repeated the same scenarios.

#### Hosted vault network and session checks

On December 12, 2026, [code d5ee1b1](https://github.com/opensoft/openPass-code/commit/d5ee1b1e02251d9b8b8f58a577afbfc1b2fdd4ea) passed the five network, expiry and access scenarios in each browser in both runs. These tests used disposable standalone vaults without openWallet.

| Browser | Pull request | Full workflow |
| --- | --- | --- |
| Chromium | [5 passed](https://github.com/opensoft/openPass-code/actions/runs/48976564529/job/150639271070) | [5 passed](https://github.com/opensoft/openPass-code/actions/runs/48976590474/job/150639358809) |
| Edge | [5 passed](https://github.com/opensoft/openPass-code/actions/runs/48976564529/job/150639271125) | [5 passed](https://github.com/opensoft/openPass-code/actions/runs/48976590474/job/150639358758) |
| Firefox | [5 passed](https://github.com/opensoft/openPass-code/actions/runs/48976564529/job/150639271148) | [5 passed](https://github.com/opensoft/openPass-code/actions/runs/48976590474/job/150639358626) |

The [pull request run](https://github.com/opensoft/openPass-code/actions/runs/48976564529) and [SonarCloud](https://github.com/opensoft/openPass-code/runs/150639597324) passed. In the [first Edge NVDA capture run](https://github.com/opensoft/openPass-code/actions/runs/48976590474/job/150639358747), the login update succeeded with no unexpected writes, but the speech check missed the confirmation. The [isolated retry](https://github.com/opensoft/openPass-code/actions/runs/48976590474/job/150641252606) heard the update announcement on the same commit. The [full workflow](https://github.com/opensoft/openPass-code/actions/runs/48976590474/attempts/2) finished successfully. The cause of the intermittent announcement remains unresolved.

## Standalone item link evidence

Chromium created an encrypted snapshot and opened it as the selected recipient after signing in. A later edit preserved the original shared revision. The service denied other subjects, cross-tenant requests, and revocation through a different item's history. Owner revocation cleared a live receiving view on its next access check. Archiving the source withdrew active links, and the service rejected delivery at the expiry boundary. Owner history retained the recipient, revision, expiry, withdrawal and delivery count. The tests checked that request data and storage excluded the plaintext password and fragment key. [Implementation and checks](https://github.com/opensoft/openPass-code/pull/29)

The initial Chromium check covered one standalone personal login and one configured recipient. External and anonymous recipients, other items and attachments, shared-vault links, and additional clients remain open. Passkey storage remains in openWallet.

The hosted Chromium fixture reran both sharing scenarios. It confirmed guest removal clears a revealed shared login and produces an attributed audit event. The recipient link resolved immediately before expiry, denied delivery at expiry, and showed as expired in owner history. Revoked links denied delivery and the open recipient view cleared the value. Protected audit entries covered successful creation, delivery and revocation, and denied delivery. [Chromium acceptance fixture](https://github.com/opensoft/openPass-code/blob/e9f6e47a862b5a360b9b31b2dec0a2a7055ceb30/tests/browser/standalone-accessibility.mjs) · [Hosted run](https://github.com/opensoft/openPass-code/actions/runs/48081161094/job/147529282230)

### Item links after archive and trash

**December 24, 2026 UTC. Task 2.9, S10.** Local browser tests used
disposable owner and recipient accounts on the
[assembly baseline](https://github.com/opensoft/openPass/commit/ac3d0adf715de93e5e483048c93fb28c9669437f)
with the recipient page and test changes under review. Chromium, Firefox
and Microsoft Edge each passed with openWallet absent and with an
enrolled adapter reporting that the provider was unavailable.

Following another share in the same tab can change only the URL fragment.
Before the fix, Chromium retained the second fragment for the full
eight-second check. The new handler clears the old details, removes the
fragment from the address bar and waits for **Reveal shared login**.

| Check | Observed result |
| --- | --- |
| Archive and restore | The recipient opened a revision 2 share. Archiving cleared the recipient view on the next access check. The same link still returned HTTP 403 after restoration. |
| Trash and restore | A separate link worked before deletion. Restoring the login left that link revoked. After each restoration the service denied the old link without returning an encrypted copy. |
| Owner history | Both retired links retained one delivery each. A fresh link for the restored revision 4 worked. The owner could still see both revoked shares. |
| Replace a link in the same tab | An incomplete link cleared all four fields and hid the reveal action. The skip link preserved the current login. A delayed successful delivery for a previous share could not replace a newer denial. |
| Expiry and isolation | The service accepted the status check one millisecond before expiry and denied delivery at expiry. The open view cleared on recheck. No retired encrypted copy remained in link storage. Recipient requests, link records and the sampled audit rows excluded the tested link keys and login values. |

To repeat the two wallet cases per browser from the code root, run

```sh
for browser in chromium firefox msedge; do
  OPENPASS_TEST_OFFLINE_BROWSER="$browser" node --test \
    --test-name-pattern='keeps retired item links' \
    tests/browser/standalone-accessibility.mjs || exit 1
done
```

These are local web results for one configured recipient per link.
Desktop launchers, mobile and extension qualification remain separate.
Hands-on testing stays deferred to RC1.

### Shared login expiry after sleep

**December 24, 2026 UTC. Task 2.9, S10.** The local candidate builds on
[assembly c7679bb](https://github.com/opensoft/openPass/commit/c7679bbee3826a2259017c79f225271ac9857f3a).
The tests used disposable accounts, loopback HTTPS and synthetic logins.
They exercised each browser with no wallet configured and with an enrolled
openWallet adapter that could not reach its provider.

On the pinned recipient page, Chromium kept an expired login visible on
focus. A second tab displayed a successful delivery that arrived after the
link expired. The fixture advanced the wall clock without running pending
timers to simulate sleep.

| Browser | No wallet | Wallet unreachable | Runner |
| --- | --- | --- | --- |
| Chromium 159.0.8154.6 | Passed | Passed | Windows, Node 24.21.0 |
| Firefox 159.0 | Passed | Passed | Windows, Node 24.21.0 |
| Edge 159.0.4402.78 | Passed | Passed | Windows, Node 24.21.0 |
| Brave 1.100.62 | 3/3 passed | 3/3 passed | Ubuntu 24.04 container, Node 24.22.3 |

The 17 focused service checks for the standalone vault, backup, directory
and item lifecycle also passed on Linux with Node 24.24.0.

- With 30 seconds left on the link, focus preserved the displayed login.
  The service still accepted a status check one millisecond before expiry.
  At expiry, focus immediately hid the login and the late response did
  not reveal it. The title, username, website and password were empty in
  both tabs. The service refused a new delivery with HTTP 403.
- Chromium with an emulated Pixel 7 and installed display mode cleared
  the login on backgrounding and discarded a delivery in progress.
  Returning to the foreground kept the fields empty until the recipient
  tapped **Reveal shared login** again. Advancing the browser clock to
  the recipient session deadline cleared the view on focus while the
  service still reported an active link.

Brave was intermittent on the workstation. The first pair hit a failed
fetch and a timeout waiting for the page to remove the fragment. A fresh
pair passed, then one repeat timed out loading owner history. The cause
is unconfirmed. In a disposable container with only loopback networking,
the same package and tests passed three consecutive pairs on fresh
profiles. Both changed files matched the digests below. No timeout or
assertion changed.

To repeat, use the [item link browser command](#item-links-after-archive-and-trash).
For Brave, use the Chromium selection with `OPENPASS_TEST_BRAVE_PATH`
set to the executable verified by the Brave job in `.github/workflows/test.yml`.
Only the regular Chromium cases run the Android simulation. Physical
testing is deferred to RC1.

#### Chromium expiry and connection checks

On December 24, 2026 UTC, eleven additional local checks passed with
Chromium 159.0.8154.6 and Node 24.24.0 on Linux. They used the candidate
recipient page, synthetic encrypted logins, simulated time and intercepted
service replies. These checks ran separately from the repository browser suite.

- On expiry, a keystroke, pointer press or visibility change cleared the
  four fields even when no timer had fired. The first keystroke and pointer
  press did not reach subsequent event handlers.
- The page refused a reply after session expiry, after the clock moved
  behind the request start or when the link lifetime was missing. Moving
  the clock back five seconds after reveal did not extend the 30-second
  timer. A longer share still locked after five minutes of inactivity.
- A failed status check cleared the fields and explained that access
  could not be confirmed. Going offline hid a visible login and prevented
  a pending reply from revealing it.

The workstation passed both link cases in isolation but passed only 7/8
and 6/8 in two broader Chromium runs. Failures included a fetch after
restoration and a timeout creating a link. A diagnostic rerun captured
`net::ERR_NETWORK_CHANGED` on a link status request while the test
waited for the revocation message. This explains that timeout. The other
workstation failures have no confirmed cause.

With the same tracked files in an Ubuntu 24.04 container with only
loopback networking, Node 24.22.3 and Chromium 159.0.8154.6 passed all
eight cases. These covered offline policy, attachment conflicts, link
restoration and expiry, session loss, company policy changes and directory
suspension. Both link cases passed again in a fresh container that verified
the source digests before and after testing.

The operator lifecycle check also passed in the container. The separate
Employee custody test reached its final offline step and timed out
waiting for the lock. In a separate browser probe, Chromium started
offline in that environment and emitted zero offline events when
Playwright set it offline. The workstation browser started online and
emitted one event. The unmodified Employee test passed there, including
the lock and cleared password assertions.

#### Linux desktop shared login expiry

**December 24, 2026 UTC. Task 2.9, S10.** A local check passed in both
wallet modes on the [same code](#broker-regression-on-the-shared-login-expiry-candidate).
It ran the Linux launcher under a virtual display in disposable Ubuntu
24.04 with only loopback networking, Chromium 159.0.8154.6 and Node
24.22.3. The runner verified the 416 tracked file digests before and
after the check.

The check used the repository's `linuxLauncher` and `desktopSession`
helpers with a temporary test driver. It opened separate private app
profiles for two synthetic accounts in the same tenant. The owner saved
a login and checked wallet availability, first without an adapter and
then in a separate run with an enrolled adapter that could not connect.

1. The owner created two five-minute links to revision 1 for the other
   account. The service denied the owner a recipient delivery for both.
   The driver navigated the recipient app window to each link. The page
   removed its fragment and kept the four fields empty until explicit
   reveal. The recipient saw the exact login.
2. The owner revoked the first link. The next 15-second check cleared
   the title, username, website and password from the recipient window.
3. The recipient revealed the second link with 30 seconds left. The
   driver advanced the service clock to expiry and moved the recipient
   wall clock forward 30 seconds without running timers. The first
   keyboard event cleared the four fields.
4. In both cases, another reveal returned HTTP 403. A separate direct
   request confirmed that the denial contained no sealed payload. Owner
   history showed one delivery for each link and the respective revoked
   and expired states.

This exercises an in-app receiving page. Opening a link from an external
program, real system sleep and other desktop platforms remain separate.

The same candidate passed all eight Linux desktop checks from the core
workflow with zero skips. Two covered launcher safety, independent lock,
recovery and sign-out. Four exercised recovery or targeted removal
during a simulated phone unlock. Two exercised vault switching. Each
pair used both wallet modes. The rerun used memory-backed storage after
a temporary disk shortage interrupted the initial run. It kept the test
timeouts and assertions unchanged and rechecked all source digests.

#### Broker regression on the shared login expiry candidate

**December 24, 2026 UTC. Task 5.2.** The [sleep and resume tests](#shared-login-expiry-after-sleep)
and this regression used the same local code changes over
[code 86eca4b](https://github.com/opensoft/openPass-code/commit/86eca4b536c6f3b96d3309dbf8873568c024c9cd).
The two changed code files had the following SHA-256 digests.

| File | SHA-256 |
| --- | --- |
| `src/human-vault/web/item-link-page.mjs` | `20a7276546e9bd46c215a6c64fce53fcb8629a3f4f0e15f4971abdb2e3ed62c2` |
| `tests/browser/standalone-accessibility.mjs` | `bc02732d6ad8d896024a57e5d553780acf77fea8f92d47856cd14db588898388` |

The workstation passed TypeScript checking and 168 of 169 tests.
Its SSH fixture could not start a local server without interactive
elevation. A disposable Ubuntu 24.04 runner with only loopback networking,
Node 24.22.3 and OpenSSH 9.6 then passed all 169 tests with zero skips.
The runner checked all 416 tracked files before and after testing.
From the code root, `git ls-files -z | xargs -0 sha256sum | sha256sum`
returned `3f73780f977d4b29019928a2a809964840af4b4141e08c0450554ed08fc8842d`
for the tested working files.

- The suite included broker authorization, credential custody, lifecycle,
  SSH and Git signing. The synthetic broker exercise verified exact-version
  selection, request-bound proof, grant loss and revocation, denied attempts
  without upstream contact and correlated audit records.
- All 26 Python checks for the acceptance client, pilot client and private
  dispatch readback passed with fixtures. No live workflow ran.
- All 13 assembly tests for release packaging and wallet contract checks
  passed. The [wallet-v1.6 inventory](https://github.com/opensoft/openWallet/blob/b0af7c2ce53d63786a08a20aa3602a6f90345606/contracts/releases/wallet-v1.6.digests.yaml)
  verified eight entries. The checker returned status 3 because the lookup
  fixtures, reference schema and handoff fixtures were missing. No release
  conformance replay ran. Integrated qualification and independent review
  remain open.

#### Development wallet compatibility and toolbar regression

**December 24, 2026 UTC. Tasks 2.9, 4.1 and 5.2.** The eight files used
by the assembly's wallet consumer matched the [candidate](#broker-regression-on-the-shared-login-expiry-candidate)
and its pinned code byte for byte. The two open proposals still selected
[lookup 348f235](https://github.com/opensoft/openWallet-spec/pull/24)
and [handoff 10954f0](https://github.com/opensoft/openWallet-spec/pull/25).
All three files matched their Git blob IDs and the
[recorded input digests](../show-openwallet-passkey-availability/tasks.md#december-18-release-inventory-and-development-replay).
With Node 24.24.0 the local consumer passed 27 lookup cases, the
no-provider check, 18 reference cases and 10 handoff outcomes. These
development inputs do not satisfy the release gate. Passkey storage
remains in openWallet.

The native toolbar tests used unpacked extension 0.1.1 on disposable
Ubuntu 24.04 displays with only loopback networking. The local runners
used Node 24.22.3 and Playwright 1.65.2.

| Browser | Native toolbar result |
| --- | --- |
| Chromium 159.0.8154.6 | All seven tests passed. Save and update needed one confirmation each. Autofill used revision 2 without submitting. Recovery blocked pending updates and fills. Company withdrawal blocked the pending Employee save and fill. |
| Chrome for Testing 120.0.6099.109 | The legacy test passed. When the fixture simulated a popup rejection the toolbar shortcut opened the picker and let the user confirm a fill. |

Both versions filled the current revision. Navigation, a same-document
route change during the final read, a replaced form, an outdated revision
and withdrawal of site permission each prevented autofill. The runs used
the native popup and Chrome 120 steps from `.github/workflows/test.yml`.
The full Chromium accessibility and session suite then passed all 28
tests with zero skips on the same files. This included shared login expiry
in both wallet modes, the emulated Android background checks, recovery
with another profile open, password access with an unsupported lookup
version or malformed capability, and simulated provider renewal and
revocation. Renewal kept the idle vault locked. Revocation ended the
active session. Both runners rechecked all 416 tracked file digests.
No store submission or hosted deployment was involved.

## Standalone vault migration evidence

Chromium imported mixed typed records and a password CSV. It reported invalid, unsupported, archived and passkey rows, skipped an exact duplicate, and recognized a previously committed import after a lost response and a later item edit. A stale batch and another account's read were refused. The export required the current vault passphrase, omitted archived records, and round-tripped the supported records into a second standalone vault. The fixture checked migration requests and database records for credential and passkey material. [Implementation and checks](https://github.com/opensoft/openPass-code/pull/30)

This slice covers the supported current non-passkey personal records in Chromium. Native clients, 1PUX and other provider archives, attachments, shared vaults, record history and passkey exchange remain open. Passkey custody stays with openWallet.

Phase 5 task 2.8 passed on the supported standalone Chromium paths. The fixture imported four of eight mixed JSON rows and one of four password CSV rows. It dropped the response to a committed import and observed zero duplicates on retry. Export produced five eligible rows from six stored records. Importing those rows into a separate standalone vault and exporting again preserved all five records exactly. The local retest and hosted browser suite passed. S11 remains partial for additional formats and clients. Eligible passkey transfers remain in the separate openWallet handoff scope. [Current fixture](https://github.com/opensoft/openPass-code/blob/33db172a82c7d9298ca01822c71546dbf0163b7f/tests/browser/standalone-accessibility.mjs#L1489) · [Hosted browser run](https://github.com/opensoft/openPass-code/actions/runs/48074202840/job/147504724883).

### Migration with openWallet unavailable

On December 12, 2026, a local candidate based on [code cc8f1f3](https://github.com/opensoft/openPass-code/commit/cc8f1f3c0bb9c4d6d65a45d36180b8a6f2c908f2) exercised the web vault from sign-in through export into a second account on Windows. Each case used disposable profiles, a loopback identity provider and synthetic records.

| Web vault | No wallet configured | Enrolled wallet offline |
| --- | --- | --- |
| Chromium 159.0.8154.6 | Passed | Passed |
| Edge 159.0.4402.55 | Passed | Passed |
| Firefox 159.0 | Passed | Passed |
| Brave 1.100.62 | Passed | Passed |

- The owner imported four of eight JSON rows and one of four CSV rows. The browser reported both passkey rows separately and excluded them. When the response to a committed recovery-code import was lost, retrying the file created no duplicate. The service also refused a stale batch.
- Both accounts could open the imported login. The owner could edit it. With the wallet offline, the test adapter saw fresh lookups scoped to the login origin and no handoff. The passkey actions stayed hidden in both modes.
- A wrong passphrase produced no download. With the correct passphrase the browser exported five of six items, omitting the archived note. The other account could not read the source vault's migration records. It imported all five exported items into its own vault and exported the same five records with matching fields.
- The test checked the six source and five destination receipts, encrypted revisions and migration requests for the fixture secrets and passkey markers. Both browser contexts stayed on the vault and sign-in origins. Lock cleared the report and verification field.

Firefox initially crashed during the accessibility scan and later at the passphrase field when the test used label selectors. The passing test checks the two native label associations directly and runs the same axe rules. In Edge, the test initially read the wallet status before it settled. It now waits for the visible result. These are local browser results for task 2.9. The [hosted checks at assembly 3dd02f5](#hosted-standalone-checks-at-assembly-3dd02f5) subsequently passed all eight browser migration cases. Other client entry points require separate evidence.

### Rechecking Personal before plaintext export

**December 24, 2026 UTC. Task 2.9, S11.** Local tests used disposable accounts,
loopback HTTPS and synthetic records on a candidate based on
[assembly fc9ae2a](https://github.com/opensoft/openPass/commit/fc9ae2a33a2bc762fb98bbe31d83573ed5fb2b87).
On the pinned code, a second tab edited an item after the browser fetched
the export rows. The first tab still reported six of six records exported.
This reproduced in Chromium with openWallet absent and with an enrolled
adapter that could not reach its provider.

| Browser | No wallet configured | Enrolled wallet unreachable |
| --- | --- | --- |
| Chromium 159.0.8154.6 on Linux | Passed | Passed |
| Brave 1.100.62 on Linux | Passed | Passed |
| Firefox 159.0 on Windows | Passed | Passed |
| Edge 159.0.4402.78 on Windows | Passed | Passed |

The browser tests held a real export response while another tab saved a
new login title and password, then repeated the check while the other tab
archived a note. Neither attempt downloaded a file or reported exported
rows. The passphrase field cleared. The same protection held when the
final request failed, when its reply lacked the marker and when the owner
locked Personal before a successful reply arrived. Unlocking did not
resume that download.

A fresh export downloaded one file with five eligible records, including
the updated password. It excluded the archived note and passkey fixtures.
A second account imported and exported the same five records exactly.
The separate Chromium wallet reference check confirmed that an ordinary
export kept the login password and excluded the wallet binding and reference.

All 50 tests in `tests/acceptance/*vault*.test.ts` passed with no skips. The two read-only
endpoints refused unauthenticated requests (401), another owner (403) and
restricted travel access (423). They disabled caching. The export response
omitted receipts and the final check returned only the marker. Rotating
the vault key changed the marker. TypeScript checking passed.

The candidate's 416 tracked code files produced
`d041eb489f2aa95659a1f4473e8f67abe0b5b0fb832bf01b401043bddca2cf86`
with `git ls-files -z | xargs -0 sha256sum | sha256sum` from the code root.

To repeat the browser checks, use Node 24 and the repository's locked
dependencies. Run `node --test --test-name-pattern="migrates standalone records" tests/browser/standalone-accessibility.mjs`
once per browser. Use `OPENPASS_TEST_WALLET_BROWSER=firefox` or `msedge`
for those engines. For Brave use the default Chromium selection with
`OPENPASS_TEST_BRAVE_PATH` pointing at the verified workflow package.
Expect two passes per browser. Linux ran in disposable containers with
only loopback networking and Node 24.24.0. Windows used Node 24.21.0.

These are local browser results. Hands-on testing stays deferred to RC1.
The snapshot check applies before download. It cannot revoke downloaded files.

## Standalone encrypted backup and recovery evidence

The operator fixture backed up a database with committed data in its write-ahead log. It verified the archive digest, refused the wrong key, tampered data, mismatched receipt, and existing targets, and restored to a fresh database. The service refused startup before release. The restore retired offline enrollment, shared membership, an item link, and managed recovery material. A signed key change from the live history was refused after restore. An eligible owner signed in over HTTPS and recovered the original item, attachment, and saved collection using the snapshot-era passphrase. The owner also reopened the restored shared login using its separate unlock code. A former member was denied, and the previous offline proof remained invalid. Backup and restored storage checks found no plaintext vault fields or unlock secrets. [Implementation and checks](https://github.com/opensoft/openPass-code/pull/31)

This slice covers the standalone operator CLI and an isolated HTTPS rehearsal. Scheduling, off-site copies, retention, managed recovery key storage and production cutover remain open. Passkey storage remains in openWallet.

### Restore receipt validation

**December 25, 2026 UTC · S12 · tasks 2.9 and 5.2.** Local engineering
checks used synthetic records, disposable recovery keys and separate
databases based on [assembly 193e41b](https://github.com/opensoft/openPass/commit/193e41b0c0d2e918e96b0e6c202a2bfceef6ee75).

On [code 2957c46](https://github.com/opensoft/openPass-code/commit/2957c46ee2e72c977804a3eae39049ab304772b1),
SQLite reported intact databases for five damaged receipt cases. Startup
accepted a missing row, a lost table, a malformed digest with a release
time, and a release time before staging. Release accepted a zero staging
time. The candidate refused all five cases and duplicate receipts. A
clock behind staging left the restore held. Repeating a valid release
preserved its original time.

| Local check | Result |
| --- | --- |
| Linux, Node 24.24.0 | 16 backup tests passed. The complete suite passed 178 with one opt-in SSH skip. Both SSH tests passed separately on disposable Ubuntu loopback. Type checking passed. |
| Windows, Node 24.21.0 | 16 backup tests passed with no skips. |
| Upgrade and rollback on Linux | Staged on 2957c46 and released on the candidate, then staged on the candidate and released on 2957c46. Both versions refused startup before release and after a wrong digest. Each reopened the same revision 1 login and verified the synthetic password after release. |

The Windows incident restore ran once per wallet condition in each browser.
Each run checked both archive digests, the holds and release, recovery
after restart, replacement of relying-service credentials, and retirement
and renewal of offline access.

| Browser | No wallet configured | Enrolled wallet unreachable |
| --- | --- | --- |
| Chromium 159.0.8154.6 | Passed | Passed |
| Firefox 159.0 | Passed | Passed |
| Edge 159.0.4402.78 | Passed | Passed |

Run `node --test tests/acceptance/standalone-vault-backup.test.ts` for the
operator checks. Run `node --test tests/browser/incident-restore.mjs` with
the default Chromium selection, then with `OPENPASS_TEST_WALLET_BROWSER`
set to `firefox` and `msedge` in turn. The 416 tracked code files yielded
`ecf6b083de4362c19faf718286b623c0be36c6379f0a100f2ba094ffc5c0764f`
using `git ls-files -z | xargs -0 sha256sum | sha256sum` from the code root.

The file identifier covers newly staged restores. Older restores that
lost the entire receipt table require a fresh restore from a verified
archive. Operational cutover, independent assessment and release
qualification remain open. Hands-on testing stays deferred to RC1.

### Shared writes after backup restoration

On December 15, 2026, a local extension of the backup acceptance test ran
against [code f66380e](https://github.com/opensoft/openPass-code/commit/f66380e44556fd439c10a4cf1f2dd0f2785af847)
using disposable HTTPS services and a synthetic shared login. The restored
owner could read the retained login with the backup-era key. An attempted
edit with the restored generation returned 409 and left revision 1 intact.
The service denied a former member’s rotation request and rejected an
owner rotation that omitted the retained item. The key state and item
were unchanged.

The owner replaced the key and re-encrypted revision 1. The generation
advanced once. The former member could access neither the key wrap nor
the items. A stale write still returned 409. The owner unlocked the
replacement key from the service response, verified revision 1, saved a
new password and verified revision 2. The previous key failed to decrypt
both stored revisions. Previously copied backups can still contain data
readable with the old key.

All 17 focused checks passed on Windows with Node 24.21.0. The full
local suite passed 135 tests and skipped the platform-specific Git
signing and SSH tests. Type checking passed. This covers a local restore
exercise for task 5.2. Hosted qualification, operational recovery and
independent assessment remain open.

[item-sharing]: https://support.1password.com/share-items/
[shared-vaults]: https://support.1password.com/create-share-vaults-teams/
[shared-guests]: https://support.1password.com/guests-teams/
## Standalone family membership evidence

On December 3, 2026, the standalone Chromium development profile exercised in-app invitations, acceptance, delegation, and removal through the Family page. The separate browser profiles communicated only with openPass and the configured disposable identity provider. The HTTPS acceptance suite also checked cross-family and cross-tenant denials, invitation expiry, cancellation, stale invitation refusal, scoped audit, and continued personal-vault access after household removal. The backup drill verified that restore retires memberships and pending invitations while retaining audit events. [Implementation](https://github.com/opensoft/openPass-code/pull/33).

The slice requires preconfigured identities and a bootstrap organizer. Family shared-vault entitlement, email delivery, billing and native-client qualification remain open. openWallet owns passkey storage.

### Family access in an open tab

**December 25, 2026 UTC · A01 · task 2.9.** The local candidate builds on
[assembly 5efd63e](https://github.com/opensoft/openPass/commit/5efd63e1984e7373d355ebdafde75115002c1641)
and [code e81e6ec](https://github.com/opensoft/openPass-code/commit/e81e6ecabe2644cd22df91f53c384644603e6c79).
Automated checks used disposable accounts, a loopback identity provider
and in-memory databases.

An organizer invited a member and delegated organizer access after the
member accepted. The test held a second invitation in transit until the
original organizer removed the sender. The server returned 403 and created no
invitation. The original organizer could not read the member's Personal
items before or after removal. The owner reopened the same login with
the original password and unchanged revision 1 ciphertext. The flow
passed both without openWallet and with an enrolled wallet unreachable.

Five further Family checks covered sign-out during a delayed roster
refresh, a replacement account with and without a tab notification,
demotion on the next 15-second refresh and simulated resume at expiry.
Opening a second view of the same session preserved an unsent invitation.
An old view cleared its data without ending the replacement session.
Two existing checks covered Family context on the vault home screen
and session replacement during Personal and Shared polling.

| Windows browser | Family checks | Related vault checks |
| --- | --- | --- |
| Chromium 159.0.8154.6 | 7/7 passed | 2/2 passed |
| Firefox 159.0 | 7/7 passed | 2/2 passed |
| Edge 159.0.4402.78 | 7/7 passed | 2/2 passed |

Run the following from the code root with `OPENPASS_TEST_WALLET_BROWSER`
set to `chromium`, `firefox` and `msedge` in turn. These runs used
Node 24.21.0 and Playwright 1.65.2.

```sh
node --test --test-concurrency=1 \
  --test-name-pattern='family invitations|Family roster|vault home preserves Personal focus|detects a replaced session on both vault polls without a tab notice' \
  tests/browser/standalone-accessibility.mjs tests/browser/vault-sign-out.mjs
```

Linux with Node 24.24.0 passed type checking and 178 tests, including
all five Family membership and sponsorship checks. The opt-in SSH
loopback test was skipped. The 416 tracked code files yielded
`2f3260ca75214d128a38e4fed69132030b020822165037868eb96d8339ac7d3c`
using `git ls-files -z | xargs -0 sha256sum | sha256sum`.

Firefox initially interrupted a reload during navigation. The fixture now
waits for the Family view before reloading. The affected case passed in
isolation and in the complete nine-check rerun above.

Task 2.9 remains open for broader standalone qualification. These are
local browser results. User testing stays deferred to RC1.

## Standalone organization access evidence

On December 3, 2026, the standalone Chromium development profile created an organization group, enrolled a member, and applied a policy to a shared vault. A signed-in editor's controls changed to viewer after the policy update. Removing group membership locked the open vault and cleared its displayed password. The disposable browser profiles contacted only openPass and the configured identity provider.

The HTTPS acceptance suite verified same-tenant cross-organization denials, cross-tenant denials, restricted administrator authority, preservation of direct vault grants, and scoped audit. The backup drill verified retirement of group membership with retention of the policy. Personal vaults continue to use regular standalone access and openWallet retains passkey storage. [Implementation](https://github.com/opensoft/openPass-code/pull/34).

A02 remains partial for group-only grants, multi-group and granular business policy, directory integration, and additional client platforms.

### Organization access in an open tab

On December 25, 2026, local Windows browser tests exercised the standalone
web client with disposable accounts, an in-memory vault service and a
loopback identity provider. The candidate started from
[assembly 99dfd80](https://github.com/opensoft/openPass/commit/99dfd80caeaa8a5ba4a7ffbe10fed6487e364aca)
and [code c0e9018](https://github.com/opensoft/openPass-code/commit/c0e90187d41503acf478ac20cd2c43c5060152a3).

- Two tenants used the same organization ID. Opening a second tab in the
  same session preserved the draft. Switching administrators cleared the
  old view. The replacement saw no groups and could not read the first
  owner's Personal login. Its owner reopened the same revision 1 login
  with openWallet absent and with an enrolled wallet unreachable.
- A missed account change was caught at the next 15-second check. A member
  received no administration access. Simulated expiry on resume cleared the
  membership form and returned focus to sign-in. A delayed group list
  could not restore the view after sign-out.
- Adding an account from another tenant was denied and the form
  retained the input for correction. A stale group creation was denied and the tab
  closed its administration view. A membership change that finished under
  the original identity could not refresh the page under a replacement
  session.
- An editor tried to save after the administrator lowered the role cap to
  viewer. The browser sent no item write, cleared the fields, explained
  the change and focused the updated heading. A deliberately delayed editor reply
  had previously restored the wrong label. The rerun retained viewer
  access. Removing the member from the required group then locked the
  vault, cleared its revealed password and left an unrelated vault
  unselected.

| Windows browser | A02 | Session and picker regressions |
| --- | --- | --- |
| Chromium 159.0.8154.6 | 8/8 passed | 4/4 passed |
| Firefox 159.0 | 8/8 passed | 4/4 passed |
| Edge 159.0.4402.78 | 8/8 passed | 4/4 passed |

Run this command from the code root with both
`OPENPASS_TEST_OFFLINE_BROWSER` and `OPENPASS_TEST_WALLET_BROWSER` set
to the same engine, using `chromium`, `firefox` and `msedge` in turn.
These runs used Node 24.21.0 and Playwright 1.65.2.

```sh
node --test --test-concurrency=1 \
  --test-name-pattern='applies organization policy changes|Organization admin|clears personal and shared views on expired session resume|vault picker rejects a lost destination|vault picker groups memberships|detects a replaced session on both vault polls' \
  tests/browser/standalone-accessibility.mjs tests/browser/vault-sign-out.mjs
```

On Linux, Node 24.24.0 passed type checking and 178 tests, including
five checks for organization access, directory reconciliation and reports.
The opt-in SSH loopback test was skipped. The 416 tracked files in the
code worktree yielded
`0aa6aef7001657bca50af642f1f42f69020bad7ce26f8ac95c27496853833557`
using `git ls-files -z | xargs -0 sha256sum | sha256sum`.

This evidence covers local automation. A02 remains partial for the
broader policy and platform scope above. Task 2.9 stays open. User
testing is deferred to RC1.

## Standalone configured-provider sign-in evidence

On December 4, 2026, a Chromium user signed in through a disposable work provider and saved an encrypted personal login. After that provider stopped issuing tokens, a second browser used its approved primary fallback and unlocked the same login with the original vault passphrase. The browser contacted only the standalone vault and the two disposable providers.

HTTPS acceptance exercised a pinned RS256 confidential client alongside the ES256 primary provider, and rejected cross-provider callbacks, replay, unknown subjects, mismatched assertions, and forbidden fallback. Removing the account and restarting ended its prior online session and refused fresh sign-in through either provider. openWallet remains the passkey store. [Implementation](https://github.com/opensoft/openPass-code/pull/35).

A03 remains partial for live enterprise and social providers, additional clients, and directory-driven lifecycle. Directory provisioning stays under A04.

### Retrying configured sign-in

On December 25, 2026 (Pacific), local checks used disposable HTTPS issuers,
synthetic accounts and local vaults. The starting points were
[assembly ca5b07e](https://github.com/opensoft/openPass/commit/ca5b07ec9de5887a741a06484363a2bd68964aed)
and [code 36806eb](https://github.com/opensoft/openPass-code/commit/36806ebb58ee7587d4854056e1605e9144e054f1).

- A failed Android provider exchange originally offered a link that started
  a browser sign-in. After the fix, denial and outage leave the app and the
  separate browser without a new session. The failure page directs the
  user to tap **Sign in** in the app. A fresh challenge and an approved
  primary provider returned the simulated phone to locked Personal.
- In the web client, a work sign-in created a login. When that provider
  became unavailable, another profile opened local Help without sending
  callback data. Reloading the consumed callback led back to the web vault
  with no automatic sign-in. The approved primary identity reached locked
  Personal and the original passphrase opened the unchanged revision 1
  login. An SSO-only account was denied on the primary route, could use
  its bound work identity and could not read the first account's items.
- On the same simulated phone, primary fallback could not use the work
  registration or its Personal grant. The owner could still open revision 1
  with the passphrase. After a binding replacement the old subject lost
  access and the new subject did not inherit device trust.

| Windows client | Checks | Result |
| --- | --- | --- |
| Chromium 159.0.8154.6 | Configured SSO and sign-in help | 4/4 passed |
| Edge 159.0.4402.78 | Configured SSO and sign-in help | 4/4 passed |
| Firefox 159.0 | Configured SSO and sign-in help | 4/4 passed |
| Simulated Android bridge in Chromium 159.0.8154.6 | Retry, pending requests, Auth Tab, restart, device and grant isolation | 14/14 passed |

The browser runs used Node 24.21.0 and Playwright 1.65.2. Each web
scenario and six phone scenarios ran both without openWallet and with
an enrolled wallet unreachable. Two additional phone checks covered
failure notices and repeated sign-in. For the first command, set both
`OPENPASS_TEST_OFFLINE_BROWSER` and `OPENPASS_TEST_WALLET_BROWSER` to
`chromium`, `msedge` and `firefox` in turn. Run the second command once
with Chromium.

```sh
node --test --test-concurrency=1 --test-name-pattern='approved SSO|gets onboarding' \
  tests/browser/standalone-accessibility.mjs
node --test --test-concurrency=1 \
  --test-name-pattern='Android retries configured SSO|Android explains browser sign-in|Android keeps one sign-in|Android keeps the enrolled phone across|Android Auth Tab return|Android primary fallback|Android device trust after replacing an SSO|Android account registration stays bound' \
  tests/browser/trusted-devices.mjs
```

On Linux, Node 24.24.0 passed type checking and 178 tests. The opt-in
SSH loopback case was skipped. A separate selection of 38 passing checks
covered OIDC, configured providers, directory access, trusted devices
and the QA profile. These overlap with the full suite. The 416 tracked
code files yielded
`002455e209d4e9d272901648d4ab2188eec23f92f0b0fd9e26bae0dcd9c55e3d`
using `git ls-files -z | xargs -0 sha256sum | sha256sum`.

A03 and task 2.9 remain open for wider qualification. Live enterprise
and social providers still need acceptance. At RC1, repeat the failure
and explicit retry on a physical Android phone with a disposable vault.
Check that the external browser stays signed out, Personal remains
locked and a different provider cannot use the work device grant.
Passkey storage stays in openWallet.

### A03 standalone desktop recovery

On December 15, 2026, the local candidate based on [code 269e7e4](https://github.com/opensoft/openPass-code/commit/269e7e4059992fe6ac16e0d4b540ed2964c17893) passed the following desktop checks. The code patch SHA-256 was `266319675ee91c4582920ee1e540961409d68d195bbd06597c29ead69cdedd25`. Only the Windows test changed after the [Android emulator run](#a03-trusted-device-acceptance). The Linux test inputs stayed the same.

| Local entry point | No openWallet | Enrolled wallet offline |
| --- | --- | --- |
| Windows, Edge 159.0.4402.55 in headless app mode, keyboard only | Passed | Passed |
| Linux desktop launcher, Chrome for Testing 159.0.8154.6 on Ubuntu 24.04 under Xvfb | Passed | Passed |

Both tests used Node 24.21.0 and Playwright 1.65.2. Each owner signed in through a disposable provider, created a vault, saved and found a synthetic login, locked and unlocked, and activated an emergency kit. After sign-in from a separate profile, the original profile still had a session on reload (HTTP 200). After recovery, the original profile received HTTP 401 on reload and displayed sign-in with no items or revealed fields. The replacement refused the old passphrase and opened the exact original password with the new one. Sign-out persisted on reload.

Two attempts at the extended Windows check timed out under the former 55-second test limit, including the timing run. The test now cancels a pending download on abort and allows 115 seconds overall. The two passing downloads finished in 60626 and 60592 ms. The interaction deadlines and app lock policy stayed unchanged. Three local simulations checked cancellation before the wait, during it and with a late completion.

The Windows .NET 8 release build and launcher argument and profile checks passed. The Linux process ran with external networking disabled and verified 163 unchanged inputs. The initial Linux setup stopped at a Windows line ending in the Node version file. The version file and launcher used verified Git line endings for the passing run. These results cover session invalidation on reload. Physical device verification, system-wide Autofill and signed distribution remain separate.

**Local Windows Sandbox run.** On December 15, 2026, an offline Windows Sandbox run used the same executable and desktop tests with code patch `58126ed169922a86f995410f3bb031b3e8e80b45dfcb377fc63f90709d68737f`. The first bundle lacked a runtime dependency. With the corrected bundle, the TLS launch check and both executable recovery cases failed before sign-in (0 passed, 3 failed, 0 skipped). Windows Application Control blocked the unsigned executable with error `4551`. Its SHA-256 matched the local build. Both disposable sessions were retired with protection unchanged. A hosted Windows runner subsequently passed all three cases. The Edge app-mode results above cover a separate entry point.

#### Desktop approval while phone unlock is pending

**December 19, 2026. Tasks 2.5, 2.9, 3.8, 3.9 and 5.2. Local checks.**
Code `7729325227dc68bca7f085ed7f89e0e827557951` combines the Android
WebView and Linux desktop changes with a shared Windows recovery test.
Windows used Edge 159.0.4402.55 in headless app mode. Linux used the
desktop launcher with Chrome for Testing 159.0.8154.6 under Xvfb.
Each platform passed once without openWallet and once with an enrolled
adapter whose lookup was unreachable.

1. A desktop owner approved a simulated Android phone. It verified while
   locked and then unlocked the original version 1 login.
2. The test held a second successful response before the phone could
   consume it. A separate desktop profile completed emergency recovery
   while the first desktop still had Personal open behind the vault picker.
3. The phone's final authorization check returned HTTP 401. It showed
   no login, and fresh sign-in did not restore device access. The next
   session check on the approving desktop also returned HTTP 401 and
   cleared the picker, account name and protected fields without a reload.
4. The previous passphrase failed. The replacement passphrase opened the
   original password at revision 1. The trusted-device list was empty.

The first Linux run failed to open the third browser in a container with
a 512-task limit. The successful run had a limit of 1,200 and a peak of
682. Both platforms also passed their two existing desktop recovery cases.

The Windows executable uses one profile per origin. The Windows job opens
the approving window through the published executable and uses a separate
Edge profile for recovery. The [local executable check](#windows-executable-startup-and-recovery-checks)
was blocked at startup. Local tests confirmed that an ordinary workstation refuses
the executable path and that a missing executable fails the launcher case.
See `docs/windows-desktop.md` and `docs/linux-desktop.md` in the code leg.

##### Windows executable startup and recovery checks

**December 19, 2026. Tasks 2.5, 2.9 and 3.9.** The launcher unit checks
passed on .NET SDK 8.0.428. A local build from the [review bundle](#local-standalone-assessment-bundle-for-7729325)
produced an unsigned executable with SHA-256
`247cd4bed7cbb6d664eadf94c36354bcc8fe60c519fdedc1b1c4f46920133c41`.
The application DLL had SHA-256
`20759cd6d64a39b2f75c1f0096a935ac36a08589b2b27118ae93de8cb6efdebc`.
An offline Windows Sandbox guest checked both digests and used Edge
159.0.4402.55, Node 24.21.0 and .NET Desktop 8.0.34.

- Both keyboard workflows in Edge app mode passed. The five tests that
  needed the executable failed at startup. Windows Code Integrity event
  3077 recorded the signing policy denial. This blocked the TLS startup
  probe, both recovery cases and both approval cases before the app opened.
- Closing Edge after a synchronous launch error also rejected an
  unobserved window wait. Test-only code
  `fd21b5af8cef7707e131e87e17d9d893053bb938` now observes both waits
  together. A second offline guest passed the regression with an invalid
  path and a late window close under strict unhandled rejection checks.
  No application executable was present in this regression.
- The final test files passed all four local Edge app-mode cases without
  skips. With openWallet absent and unreachable, keyboard recovery
  preserved the password and sign-out survived reload. In both approval
  cases, recovery denied the pending simulated phone unlock, removed
  trusted access and preserved the synthetic login at revision 1.

Both guests were retired. The signing policy was unchanged. The
[hosted Windows run](#hosted-desktop-and-device-checks-on-3727109)
subsequently passed all five executable cases on a disposable runner.

##### Regression checks on the same code

| Local check | Result |
| --- | --- |
| Node 24.21.0 and npm 11.19.0 | Windows and Linux type checks passed. On Linux all 150 Node tests passed, including SSH on loopback and Git signing. All 391 tracked files matched after the run. |
| Broker and workflow clients | The synthetic broker exercise and 26 workflow tests passed. The live pilot remained closed. |
| Chrome 159, unpacked extension 0.1.1 | All five native popup tests passed, including toolbar fallback, invalidation during fill and stale update and fill after recovery. |
| Edge browser | Both incident restore and credential rotation cases passed against the disposable service. Four tests passed for offline sync with conflicting attachments, session expiry, shared-vault policy changes and the offline window with directory suspension. |
| Windows server tests | Nine checks passed for trusted devices, managed recovery and backup after making OpenSSL available to the fixture. |

These runs used disposable accounts. They do not qualify a physical phone,
a signed desktop release, live credential rotation or a released wallet
provider. Independent assessment and the staffed support drill still need
the selected release candidate.

#### Hosted desktop and device checks on 3727109

**December 20, 2026 UTC. Tasks 2.5, 2.9, 3.8 and 3.9.**
[Assembly ac20595](https://github.com/opensoft/openPass/commit/ac205956a67fcc691d648f3054c805bf469e8561)
pins [code 3727109](https://github.com/opensoft/openPass-code/commit/3727109dd4dfbe4b665a94ad8482e530aaa4c3d1).
The [first main run](https://github.com/opensoft/openPass-code/actions/runs/50598314735)
passed the following checks with disposable accounts and simulated phones.

| Hosted job | Verified result |
| --- | --- |
| [Windows desktop](https://github.com/opensoft/openPass-code/actions/runs/50598314735/job/156127311229) | 8/8. Five exercised the published executable, covering TLS startup, two recovery and sign-out cases, and two desktop approvals followed by recovery during phone unlock. The other three covered Edge app mode and launcher failure handling. |
| [Linux and browser tests](https://github.com/opensoft/openPass-code/actions/runs/50598314735/job/156127311286) | 4/4 Linux launcher cases. On both desktops, recovery denied the delayed phone unlock and preserved the login at revision 1. The Chromium trusted-device suite passed 83/83, including 20 approval cases. Firefox passed the same 20 approval cases. |
| [Edge](https://github.com/opensoft/openPass-code/actions/runs/50598314735/job/156127311027) | 20/20 approval cases. Each owner browser ran ten with openWallet absent and ten with lookup unreachable, including delayed confirmation, lost replies and a failed inventory refresh. |
| [Android build](https://github.com/opensoft/openPass-code/actions/runs/50598314735/job/156127311344) | Auth Tab and App Link checks passed. The unsigned vault built and passed lint. All three package checks passed, including the compiled backup and transfer rules. |

These checks establish launcher behavior and packaged policy. Signed
distribution, physical device transfer and hardware verification require
separate evidence.

#### Desktop removal of one phone during unlock

**December 20, 2026. Task 3.9, A03.5. Local code `eab865084def99218db1557858880a4a2bd282e8`.**
Windows Edge 159.0.4402.55 in app mode and the Linux launcher with Chrome
for Testing 159.0.8154.6 each passed four cases on Node 24.21.0. Each ran
recovery and targeted removal with openWallet absent and again with its
lookup unreachable. Six related Chromium checks also passed on Windows.

1. The desktop owner approved two simulated Android phones. The second
   phone verified while locked and started an unlock. The test held the
   successful reply before the app could use it.
2. The owner removed only the second phone. While the reply was held,
   that phone's session returned HTTP 200 before removal and 401 after
   removal. Releasing the reply led to a second 401 on the final access
   check. The phone returned to sign-in with no verified status or item
   fields. Fresh sign-in offered no device unlock.
3. The desktop still listed the first registration unchanged. The desktop
   and that phone remained authorized and opened the original password
   with only revision 1 in its history.

#### Hosted desktop revocation and recovery on ef0159c

**December 20, 2026 UTC. Tasks 2.5, 2.9 and 3.9, A03.5.**
[Assembly 6fa55df](https://github.com/opensoft/openPass/commit/6fa55dff3a14964be84a4a5218a1768abb25209f)
pins [code ef0159c](https://github.com/opensoft/openPass-code/commit/ef0159c71f70205274c3b10a43e5b90304580bdc).
The [Windows executable](https://github.com/opensoft/openPass-code/actions/runs/50644111779/job/156270727074)
and [Linux launcher](https://github.com/opensoft/openPass-code/actions/runs/50644111779/job/156270727081)
each passed four cases. Both exercised targeted removal and emergency
recovery with openWallet absent and with lookup unreachable.

- The [fixture](https://github.com/opensoft/openPass-code/blob/ef0159c71f70205274c3b10a43e5b90304580bdc/tests/browser/trusted-devices.mjs#L3185-L3271)
  held a successful unlock response while the owner removed the second
  phone. That phone's session changed from HTTP 200 to 401. Its final
  authorization check also returned 401. Signing in again offered no
  device unlock. The desktop and remaining phone still opened the same
  password with only revision 1 in its history.
- Recovery during the same delay denied the pending unlock and retired
  the approving session. The old passphrase failed. The new passphrase
  opened the original login at revision 1 with no trusted devices.

Both jobs used simulated Android clients. Removal and recovery during a
physical phone unlock remain open.

#### Linux desktop recovery during phone unlock

**December 19, 2026. A03.2, A03.3 and A03.5.** Both local cases passed
on code `3599cdcb50a824535170fbc99687facf2e414326` and on a separate
merge preview with the Android changes at
`e9c7e46b381dde9b37aaf6b5167e71b74125c13f`. One case omitted openWallet.
The other used an enrolled adapter that failed every lookup. The app
kept working in both cases.

1. The Linux desktop app approved a simulated Android phone from an
   independently unlocked profile. The phone verified while locked, opened
   the original login at revision 1 and stayed verified after manual lock.
2. The test held the next successful unlock response before the phone could
   use it. A second Linux desktop profile recovered the vault with the saved
   emergency kit. The phone's final authorization check returned HTTP 401.
   The phone showed sign-in and no items. Signing back in offered a new
   enrollment and no device unlock or reusable emergency kit.
3. The approving profile had a synthetic password open behind the vault
   picker. Advancing its clock to the next session check produced HTTP 401.
   The page closed the picker and cleared the login and identity without
   a reload.
4. The old passphrase failed. The new one opened the original password at
   revision 1 with an empty device list. No wallet handoff took place.

The Linux launcher step in `.github/workflows/test.yml` runs the two cases
in `tests/browser/trusted-devices.mjs` with `OPENPASS_TEST_LINUX_APPROVAL=1`.
The test used Chromium 159.0.8154.6 under Xvfb with a disposable OIDC issuer
and vault. On this loopback-only runner Chromium initially reported offline
and hid the approval option. The test simulated an online browser signal
and used real local HTTP responses. A first attempt to launch three browser
instances ran into container process limits. The passing runs used a larger
process allowance. No production network or trust setting changed.

The merge preview also passed type checking, both existing Linux launcher
tests and seven server checks for trusted devices and encrypted backups.
These results cover the Linux owner flow. Signed phone acceptance and hosted checks remain separate.

#### Windows desktop and session checks on fe17541

On December 17, 2026, local Windows tests used Node 24.21.0, disposable
profiles and synthetic accounts. All 374 source files matched
`fe175418edb13c747db4c967b963f679cf048f81` after the runs.

| Check | Result |
| --- | --- |
| Edge app mode, keyboard navigation | 2 of 2 passed. Recovery closed the Personal picker and cleared the original profile before reload. Sign-out cleared the revealed password and persisted after reload. |
| Edge 159.0.4402.55 | 27 session tests and 2 incident recovery tests passed. |
| Playwright Firefox 159.0 | 27 session tests and 2 incident recovery tests passed. |

Both browsers locked Personal and Shared on clock rollback and discarded
late responses after a session change. Each recovery test checked backup
digests, service credential rotation and offline access after re-enrollment.
The recovery and app-mode cases ran both without openWallet and with an
enrolled wallet unreachable.

The .NET 8.0.428 Release build and launcher argument and profile checks
passed despite a workload verification warning. The Edge tests started
app mode directly. Launching the published executable still needs a
disposable Windows runner on this revision. These local checks leave
hosted validation and physical Android lock acceptance open.

#### Personal vault recovery with the picker open

**December 17, 2026. Local acceptance for 2.5 and 2.9.** Code
`871a0f6aa69739b9e8ada12a00733afe28d1ea74` ran against a disposable identity
provider and a local HTTPS vault. Two profiles signed in independently.
The owner selected Personal with the keyboard while unlocked and locked.
Selection preserved the lock state and returned focus to the account menu.
The closed padlock focused the empty passphrase field.

Before the fix, a Linux desktop with only loopback connectivity skipped
the scheduled check because Chromium reported it was offline. Both
launcher cases timed out. A separate Chromium reproduction confirmed
that the service returned HTTP 401 after recovery while the original
page still showed the picker, account name and revealed login.

The signed-in Personal vault now checks the service even when the
browser reports offline. Each case opened the picker over the original
password, recovered from a second profile and advanced the first page
to its next 30-second policy check. HTTP 401 closed the picker, cleared
the identity and protected fields and returned to sign-in before reload.
Reload confirmed the old session was still invalid. The replacement
rejected the old passphrase and recovered the exact saved password.

| Local entry point | No openWallet | Enrolled wallet unreachable |
| --- | --- | --- |
| Chromium 159 web vault | Passed | Passed |
| Edge 159 web vault | Passed | Passed |
| Firefox 159 web vault | Passed | Passed |
| Edge 159 app mode on Windows | Passed | Passed |
| Linux desktop launcher under Xvfb with Chrome for Testing 159 | Passed | Passed |

The web tests without openWallet explicitly simulated a false connectivity
indicator. Linux used a network-isolated container with real loopback HTTPS.
The offline browser enrollment and trusted-device unlock rules were unchanged.
The 30-second policy check runs independently of the 15-second
authorization check after trusted-device unlock.

TypeScript and all 150 Linux tests passed. In addition to the ten cases
above, Chromium passed 24 device and session tests, 26 mobile emulation,
incident restore and sign-out cases, and seven travel, offline and session
policy checks. All these runs used synthetic data and skipped zero cases.
The packaged Windows launcher, hosted run and physical phone still need
confirmation on this revision.

### A03 trusted-device acceptance

**Local implementation evidence, December 15, 2026.** The candidate based on code `269e7e4` adds an opt-in Android vault client. Ordinary browsers keep passphrase unlock, recovery and owner approval. The Home Screen app and the Android Autofill service do not hold the new device keys.

- **A03.1–A03.2.** Local HTTPS tests used disposable OIDC issuers and accounts. New, existing and failed lookups took separate paths. The owner approved a named device and then approved a second device from the first. Cancellation, expiry, proof substitution, a mismatched provider, an unrelated tenant and concurrent approval replay were refused.
- **A03.3–A03.4.** The simulated app cancelled sign-in, retried through a second browser context and redeemed a one-use return code with the initiating verifier. The return page cleared its fragment. The app reached a locked vault and the external browser had no openPass session. Wrong, expired and repeated returns failed. Chromium with a simulated Android bridge opened the same saved password on the second client without entering its vault passphrase. Local refusal, manual lock, backgrounding, simulated five-minute inactivity, loss of network and sign-out closed access. The browser cases passed with openWallet absent and unreachable. Separate provider, travel, directory suspension, session expiry and renewal regressions passed.
- **A03.5–A03.6.** Removing a device blocked its late unlock response and ended its session. A fresh sign-in did not restore trust. Emergency-kit recovery retired prior device access. The backup test inspected the decrypted disposable snapshot for a synthetic device marker and confirmed the enrollment remained in the original database. The device protocol uses app-specific keys and has no passkey storage or wallet dependency.

Run `tests/acceptance/standalone-trusted-devices.test.ts`, `tests/acceptance/standalone-vault-backup.test.ts` and `tests/browser/trusted-devices.mjs` in the code leg. Windows type checking passed. The Node suite with the two device browser cases passed 147 checks on Windows with two Linux-only skips. The isolated Ubuntu 24.04 run passed all 147 Node checks, including Git signing and the disposable SSH session, with external networking disabled. It verified 341 source files before and after the run. The mobile web, accessibility and QA-session fixtures passed 27 checks. The unsigned Android release build and lint passed. These are local results using simulated device responses. No hosted vault, physical phone or production sign-in was used.

The code patch against [269e7e4](https://github.com/opensoft/openPass-code/commit/269e7e4059992fe6ac16e0d4b540ed2964c17893) had SHA-256 `a2fe940c948ff4dbbad4c8f72da16615a06f84111c3542cbd45c7fa634916ce3`. The proposed code workflow runs the simulated Android sign-in checks in Chromium. The Android workflow builds and lints an unsigned app for `vault.invalid`. Both workflow files passed local YAML and job checks. See the hosted results below for the subsequent draft.

**Connection loss during unlock.** The initial local build accepted a delayed final check after disconnecting. The revised client invalidated the pending attempt as soon as connectivity was lost. The regression held a successful response and released it first while offline and then, in a separate attempt, after reconnect. Both attempts kept the vault locked and the item list empty. A fresh explicit unlock opened the same synthetic login. This passed in Chromium with openWallet absent and unreachable. Sign-out and a fresh simulated app return also left the enrolled device locked until local verification.

**Hosted checks on [code 6e40e0f](https://github.com/opensoft/openPass-code/commit/6e40e0f42be1657ee4011bc0608428e4260c63d0).** The [four PR jobs](https://github.com/opensoft/openPass-code/actions/runs/49716595408) passed. The [Windows runner](https://github.com/opensoft/openPass-code/actions/runs/49716595408/job/153149725837) passed all five desktop checks without skips, including the three executable cases blocked locally. The [Chromium job](https://github.com/opensoft/openPass-code/actions/runs/49716595408/job/153149725294) exercised the simulated Android bridge with openWallet absent and unreachable. The [Android job](https://github.com/opensoft/openPass-code/actions/runs/49716595408/job/153149725910) built and linted the unsigned vault client.

The [full non-Apple suite](https://github.com/opensoft/openPass-code/actions/runs/49716634860) passed eight jobs, including Brave and three isolated Edge NVDA scenarios. The [first Edge run](https://github.com/opensoft/openPass-code/actions/runs/49716634860/job/153149865924) timed out navigating to the test vault before sign-in. [Retrying that job](https://github.com/opensoft/openPass-code/actions/runs/49716634860/job/153153703706) passed all 43 checks on the same commit. These results cover synthetic fixtures. Signed Android verification and hosted identity qualification remain open.

**Dependency locking.** [SonarCloud on the first candidate](https://github.com/opensoft/openPass-code/pull/116#issuecomment-7758993558) failed the security rating because the new Gradle project lacked a dependency lockfile. A local follow-up enabled strict locking and resolved 148 module versions, including 25 on the release runtime classpath. A clean offline release build produced the identical unsigned APK described below and lint reported no issues. Gradle rejected both a missing lockfile and a copy without the AndroidX WebKit entry. Those local controls do not establish a passing hosted quality gate.

**Unsigned Android package.** Static inspection of the compiled APK with SHA-256 `ba724fcc5657ba7af090b43e78ca9da96aaabdb90be930a046f29aafe3995dae` confirmed SDK 31 minimum, SDK 36 target and the single HTTPS return path `https://vault.invalid/auth/android/return`. The manifest requested link verification and disabled backup, debugging and cleartext traffic. Compiled backup and transfer rules excluded root, preferences, databases and files. This test host cannot qualify domain association or actual device transfer.

**Recovery and audit.** The HTTPS fixture enrolled a replacement after recovery and decrypted the original revision 1 login. The old passphrase, prior sessions, obsolete proofs and competing approval were refused. Passphrase rotation retired the replacement and its pending unlock. A read-only inspection of the disposable database verified opaque account references and device attribution for known rejected approvals and proofs. It linked retirement records to the recovery and rotation requests. The audit rows excluded the synthetic passphrases, recovery code, login password, device label, proofs, verifier and key material checked by the fixture.

**Android 14 emulator, December 15, 2026.** The test-only addition under `tests/qualification/android-vault` brought the code patch SHA-256 to `590b08775f65389969eb6ea90a3cdb238c72b91326a508bb1bc4dd61c0d1020d`. The 30 previously checked files were unchanged. Two consecutive runs of `run.py` passed on API 34 with WebView 113.0.5672.136, a temporary signature on a copy of the unsigned build above, no screen lock and no openWallet. The test used real Android activity transitions, the native message bridge and the vault web modules. A placeholder activity stood in for the browser. Provider replies, account and return intents were synthetic.

- Cancelling or returning on a different path made zero redemption requests. The valid return made one request bound to the fresh challenge and reached the locked account.
- The native device lookup declined. The vault offered passphrase unlock and hid device unlock and approval. A generated passphrase opened an encrypted item summary. Switching away cleared the WebView. Returning showed the locked vault with no items or passphrase displayed. Sign-out returned to the sign-in screen.
- The runner removed both test apps after each run. Six mocked target checks refused unsuitable devices or pre-existing installations. The emulator and isolated bridge were stopped. No hosted account, installed phone app or release key was used.

**Web approval of a first phone, December 15, 2026.** The additional test in `tests/browser/trusted-devices.mjs` brought the local [269e7e4](https://github.com/opensoft/openPass-code/commit/269e7e4059992fe6ac16e0d4b540ed2964c17893) code patch SHA-256 to `58126ed169922a86f995410f3bb031b3e8e80b45dfcb377fc63f90709d68737f`. This follow-up changed only that test. The owner used a normal Chromium profile with a passphrase and no Android bridge. The phone used a simulated bridge and a separate sign-in browser. The provider, account and login were disposable.

- With openWallet absent and with it unreachable, the phone stayed locked until the owner checked its name and code, confirmed the vault passphrase and approved the request. Unlock still required local verification. The phone displayed the original saved password at version 1.
- Keeping the phone allowed another device unlock. Confirming removal led to HTTP 401 on the next device check. The app signed out without a reload and cleared the item list and revealed fields. A new sign-in offered a new approval request and kept device unlock unavailable. The owner could still use the original passphrase and open the same password with only version 1 in its history.
- The first timing test waited only for a second device check and timed out twice. A separate local repeat waited for a scheduled successful check before removal. In both wallet conditions the travel-policy poll then observed HTTP 401 first and ended the session. The regression requires a denial on one of these two checks and verifies the signed-out and re-entry states. All six standalone device and backup acceptance checks passed.

**Android QA preflight on December 16, 2026.** The unsigned native client built offline from [2350e72](https://github.com/opensoft/openPass-code/commit/2350e7232529cb461443e05855d34908c71f8b70) using the locked dependencies. Lint and APK alignment passed. The manifest required API 31, targeted API 36, disabled backup and cleartext traffic, and requested verified HTTPS links for the expected host and exact Android return path. A managed Moto G Pure running Android 12 reported a secure lock screen and fingerprint hardware. The native vault client was absent. The existing Autofill provider and test form are separate apps.

**Local QA profile regression.** The packaged server refused a missing operator profile and a malformed Android signing fingerprint. With an approved profile and a synthetic fingerprint, the public association returned the exact app package, relation and certificate without a redirect or session cookie. The wrong host was rejected. The app return pages and client modules loaded before sign-in. Session and vault data still required authentication. Without the fingerprint, the profile alone left the association and return pages disabled.

Using a synthetic issuer over loopback, the simulated browser callback issued no vault session. Only the initiating app could redeem its return, and only once. The app session renewed after the first assertion expired and ended at the original 24-hour limit. TypeScript and all 15 focused profile, device, backup and Chromium checks passed locally, including simulated Android with openWallet absent and unreachable. The first sandboxed run could not create temporary backup hard links. The same checks passed with normal Windows temporary-file permissions.

The existing QA host returned HTTP 401 for the association and the two new client modules when signed out. No account was opened. The unsigned build and loopback checks leave installed App Link verification, hosted SSO, Android Keystore enforcement and the real user prompts pending.

**Signed installation and return links, December 16, 2026.** The managed Android 12 test phone received openPass Vault `0.1.0-dev` (version code 1) from Intune. The required assignment contained one device. Its installed APK digest and signing certificate matched the signed QA build from [2350e72](https://github.com/opensoft/openPass-code/commit/2350e7232529cb461443e05855d34908c71f8b70). The original personal vault was left untouched.

- With the package specified, Android matched the exact HTTPS `/auth/android/return` path. It rejected HTTP, a different host, a trailing path segment, the root path, the provider callback and the Android start and finish paths.
- With no package specified, Android selected the system chooser. The domain status was `1024`. Public TLS validation failed for the isolated hostname on an independent request to the association endpoint. These checks queried the resolver without launching the activity, changing link defaults or signing in.
- Seven local QA profile tests passed using the isolated hostname, the actual QA signing fingerprint, a temporary loopback TLS certificate and synthetic identities. The signed app still needs an on-device verified return and local authentication.

**Hosted checks for [code #117](https://github.com/opensoft/openPass-code/pull/117).** The [PR run](https://github.com/opensoft/openPass-code/actions/runs/49826415927) and [eight non-Apple jobs](https://github.com/opensoft/openPass-code/actions/runs/49826410336) passed at [a3e5036](https://github.com/opensoft/openPass-code/commit/a3e50367761f514a64b42684a88188aec3e716a7) after retries on Windows and Edge. The [server and browser job](https://github.com/opensoft/openPass-code/actions/runs/49826410336/job/153534711568) verified the packaged listener, single-use app return, renewal and simulated trusted-device flows with openWallet absent and unreachable. The [Android job](https://github.com/opensoft/openPass-code/actions/runs/49826410336/job/153534805784) built and linted the unsigned client for a placeholder domain. Tasks 3.8 and 3.9 remain open.

#### Cancelling device enrollment during verification

**December 16, 2026. A03.2, local Chromium.** The regression test paused
cryptographic confirmation after the simulated phone had verified the
request. It selected **Cancel request**, waited for the vault to lock,
then let confirmation finish. The test waited for the entire enrollment
handler and counted requests other than device inventory reads.

- At `2aadaf1783aeab84dd65dd618d195b05614a2fd6` both runs sent the proof
  after cancellation and then asked the service to cancel it. Neither
  run approved the phone.
- At `12c2b1007b861b95335eb8e74527307b44cefa74` the client rechecked
  the current operation before sending the proof. Only the initial
  enrollment request was sent. The approval form and device unlock stayed
  hidden, no items or protected fields appeared, and a fresh enrollment
  succeeded after explicit passphrase unlock.

All ten trusted-device browser cases passed across both wallet conditions
(absent and unreachable). All 31 additional local QA profile, session,
sign-out and server device tests passed. The change affects the vault web
module. The signed Android package is unchanged. Hosted deployment and
physical verification of this change remain pending.

#### Standalone regression results after the enrollment fix

On December 16, both local test environments verified all 348 files against
Git before and after testing code `12c2b1007b861b95335eb8e74527307b44cefa74`.
TypeScript checks passed on both platforms.

- Windows with Node 24.21.0 passed 146 tests. The two skipped cases cover
  Linux SSH and Git signing.
- Ubuntu 24.04 with Node 24.24.0 ran without external networking after
  dependency installation. The first run passed 147 of 148 tests. The
  configured-provider test for account binding and fallback reported an
  assertion failure. The retained output did not identify the assertion.
  The same test passed 24 consecutive isolated runs. The full rerun passed
  all 148 cases, including SSH and Git signing, with no skips. The cause
  of the first failure remains unknown.
- The same Linux fixture passed six Phase 2 client tests, four Phase 3
  client tests and sixteen private dispatch readback tests. All used
  synthetic inputs. No live workflow ran.

These results cover local regressions for A03 and task 5.2. Physical
sign-out, sign-in and unlock still need a fresh observation on the
isolated QA service.

#### Trusted-device sign-out and return

**December 16, 2026.** Local openPass code `2298b6eb5223efd547a16de2193e3d0ab06c046e`
exercised the standalone browser with the Android bridge simulated. The test
used a disposable HTTPS issuer, a separate sign-in browser, and the real vault
session endpoints. It passed in Chromium with openWallet absent and again
with the provider unreachable.

- A separate browser context held the original synthetic session. Its session
  check returned HTTP 200 before sign-out and 401 afterward. The app received
  a successful sign-out response, confirmed sign-out and hid device unlock.
- The fresh Android return redeemed successfully. The sign-in browser had
  no open vault session. The app offered device unlock with an empty
  passphrase field and made no enrollment or unlock request automatically.
- Cancelling local verification sent a challenge without a finish and
  exposed no items or protected fields. A later explicit unlock retrieved
  the original synthetic password at revision 1.

All 30 local QA profile, session and sign-out checks passed, including
one-use Android returns, app-only renewal, idle lock through renewal and
provider revocation.

Local type checking passed on Windows and Ubuntu 24.04. On Windows the
Node suite passed 146 tests and skipped the two Linux-only checks. On Ubuntu
all 148 tests passed, including Git signing and SSH. The disposable Linux
container had no external network during testing. All 347 tracked files
matched the candidate before and after the run. These are local results.
Hosted checks and physical acceptance remain separate.

**A03.4 browser storage isolation.** Local test revision
`f169936bce615ca5eadcdd50d6cb886a84e50eb7` added a second simulated phone
with its own keystore. The fixture transferred the enrolled phone's synthetic
browser state in memory, including cookies, local storage and IndexedDB.
While the session still returned HTTP 200, the enrolled phone offered device
unlock. The second phone offered an approval request, stayed locked and
showed no items, passphrase or protected fields. Sign-out then invalidated
the second phone's session. Both Chromium runs passed with openWallet absent
and unreachable respectively. This check used simulated hardware and did
not exercise a physical Android backup or restore.

The initial Samsung check captured a resumed session with both unlock choices.
It did not capture a sign-out or a fresh Android return. The [December 17
physical test](#samsung-sign-out-and-fingerprint-unlock-after-sign-in) tracked
the two unlocks on either side of an explicit sign-out.

#### Recovery after losing the only trusted Android phone

**December 16, 2026. A03.5, partial.** Local openPass code
`bc3ff906bcbb0abda7ec125813d1f58aafe2e6ff` passed all four Chromium cases in
`tests/browser/trusted-devices.mjs`. The tests used the app's sign-in return,
an isolated vault, simulated Android keys and separate browser contexts.
Both enrollment and recovery ran with openWallet absent and with an
unreachable provider. The latter run verified a failed provider lookup for
the saved item on both phones.

- Before kit activation, the recovery form was unavailable. Activating the
  kit cleared its displayed code and locked the vault. The owner unlocked
  again and enrolled the original phone as the sole trusted device.
- The replacement phone needed no action from the original phone. A wrong
  recovery code cleared the field and sent zero recovery requests. The saved
  code sent exactly one. The vault stayed locked and rejected the old
  passphrase without showing items or protected fields.
- The original phone's session returned HTTP 200 before recovery and 401
  afterward. Fresh sign-in on that phone offered an approval request. The
  retired device could no longer unlock, and the used kit was unavailable.
- The replacement unlocked with the new passphrase and showed no trusted
  devices. After explicit enrollment, it showed one device. A manual lock
  and device unlock reopened the same synthetic password at revision 1.

This exercise covers simulated device loss. Hardware enforcement, physical
recovery and the rest of A03.5 remain open.

#### Android device unlock after a passphrase change

On December 16, local Chromium tested code `e667fadefcc2a7e28f57a69d4d25020fc93bf43e`
with simulated Android keys and a disposable HTTPS vault. Both runs used
the vault and sign-in endpoints. One ran without openWallet and the other
with its lookup service unreachable.

The phone first unlocked the saved login at revision 1. The test held a
successful response from the next device unlock while the owner changed
the vault passphrase in a separate browser. When the phone received the
old device wrap, the final access check returned HTTP 401. The phone
showed sign-in and no items or protected fields. The device removal test
also required HTTP 401 after releasing the delayed response.

Fresh sign-in returned an empty device inventory. Device unlock was
unavailable and the previous passphrase failed. The new passphrase let
the owner explicitly enroll the phone again. Device unlock then opened the
original password at revision 1. All 12 trusted-device browser cases
passed locally. Hardware and hosted checks remain separate.

#### Trusted devices during personal and managed travel

**December 19, 2026. Local Chromium, task 3.9.** Code
`b119a0bd5d4bf31c98049fe15f776e15439dabd5` uses the vault's existing travel
handler for device checks and background inventory reads. Previously
the service returned HTTP 423, but the phone showed a generic device
error and did not show the travel restriction in the four managed
travel checks.

The ten cases in `tests/browser/trusted-devices.mjs` used separate
signed-in clients, the loopback vault and simulated Android keys.
Each row passed with openWallet absent and with an enrolled provider
unreachable.

| Policy and action | Observed result |
| --- | --- |
| Personal travel enabled before the signed unlock reached the service | The service refused completion with HTTP 423. Personal stayed closed. |
| Personal travel enabled during the inventory read after passphrase unlock | The denial closed the open vault and cleared the login and revealed fields. |
| Managed travel enabled before Reverify on locked Personal | The verification bar and unlock controls disappeared. The phone showed the travel restriction even when the policy refresh returned HTTP 503. |
| Managed travel enabled before the scheduled check on an open vault | Advancing the browser clock by 15.1 seconds triggered the check. The denial cleared the visible login and removed the one-item encrypted offline copy despite the failed policy refresh. |
| Personal travel enabled while the last successful access response was delayed | After the phone observed the restriction and its removal, the old response could neither restore verification nor open Personal. |

After each restriction lifted, the phone showed **Device registered**
with Personal locked. Choosing **Verify device** kept it locked.
A separate unlock opened the original password with only revision 1.
This verifies the simulated Android flow. Physical travel changes and
hosted qualification remain separate.


On Windows, all 61 trusted-device browser cases passed, including the
ten travel cases. The first combined run also included a service test
whose fixture could not start OpenSSL. The service and offline checks
passed 21/21 in a complete fixture with OpenSSL available.

On Linux the same code passed type checking, the synthetic pilot
workflow, all 25 browser accessibility suite cases and all five native
Chromium extension cases with Chrome for Testing 159.0.8154.6. The
extension checks included the toolbar fallback and refusal to fill after
navigation, a changed form, permission withdrawal or a stale revision.
These runs used loopback networking. No live pilot or hosted checks
were run for this change.

#### Trusted-device unlock during directory suspension

**December 16, 2026. A03.5, partial.** All six local Chromium cases passed at
`3f243bcc1ab29adfd0c50cce1065d09f9dcedb35`. The two suspension cases used a disposable
directory, the vault's directory API, an HTTPS sign-in fixture and simulated
Android keys. They ran with openWallet absent and with the provider unreachable.

- The enrolled phone opened the original password at revision 1 before
  suspension. The test held the next device proof until the directory
  confirmed suspension. The vault rejected that proof with HTTP 401,
  showed sign-in and displayed no items or protected fields.
- The existing web session went from HTTP 200 to 401. The sign-in callback
  also returned 401 for a new browser while the account was suspended.
- After reactivation, the web session remained invalid. Fresh app sign-in
  listed the former device as ineligible and offered a new approval request.
  The passphrase reopened the unchanged password at revision 1.

Physical hardware qualification and a managed directory deployment require
separate evidence.

#### Trusted-device unlock after replacing an SSO binding

**December 16, 2026. A03.5, partial.** Local openPass code
`d8613b1144bb70974fe0ed3c20cf7f1e29c97234` passed all eight Chromium cases in
`tests/browser/trusted-devices.mjs`. Each of the four scenarios ran with
openWallet absent and with a configured provider that failed the item
lookup. The outage checks observed the failed lookup in the vault UI.

The binding check used two disposable sign-in issuers, simulated Android
keys and one temporary vault database across service restarts.

- With the same issuer and subject, fresh app sign-in after a service
  restart preserved the phone's eligibility. Explicit device verification
  opened the original synthetic login.
- A second restart replaced the external subject bound to that same vault
  account. The old subject's sign-in callback returned HTTP 401.
- The replacement subject signed in on the same phone and saw the vault
  locked. The existing phone was ineligible. The app offered a new approval
  request and hid device unlock. Passphrase unlock preserved the password
  and its single revision.

These local checks used simulated device keys. The binding change affected
only the disposable service. Physical and hosted results remain separate.

#### Android re-enrollment after an authorization change

**December 19, 2026. A03.5.** Local code
`e9c7e46b381dde9b37aaf6b5167e71b74125c13f` extended the
[directory suspension](#trusted-device-unlock-during-directory-suspension)
and [SSO replacement](#trusted-device-unlock-after-replacing-an-sso-binding)
cases through re-enrollment. The simulated Android bridge now keeps an
identity per authorization scope, matching the client's key selection.

Both cases passed with openWallet absent and with lookup unreachable.

1. After directory reactivation or a change of SSO subject, the same
   phone could sign in. Its old enrollment was ineligible. The owner
   opened the original login by passphrase and explicitly approved
   the phone again.
2. The new scope received a different device identifier. The old
   registration was unchanged. The new one was eligible and unused.
3. Removing the old registration preserved the active session and
   left only the replacement. Verification kept Personal locked.
   A separate unlock reopened the same password at revision 1 and
   updated the replacement's last-use time.

All four focused cases passed. The combined local run of
`tests/browser/trusted-devices.mjs`,
`tests/acceptance/standalone-trusted-devices.test.ts` and
`tests/acceptance/standalone-vault-backup.test.ts` passed 58 tests
with zero skips on Windows using Node 24.21.0 and Chromium 159.
These tests used disposable services. Physical device approval after
a change of authorization remains unverified.

#### Signed QA 9 vault package custody

**December 19, 2026. A03.6.** The installed Samsung APK matched the
signed QA 9 file by SHA-256. The offline package check at the code
revision above verified its signature and alignment. Key Check was
private with no intent filter or activity alias. The compiled manifest
disabled backup, full backup and cleartext traffic. Debug and test modes
were off. Both cloud backup and device transfer excluded the app root,
shared preferences, databases and files. The check followed the
manifest's resource ID to the packaged XML.

Run `python3 tests/qualification/android-vault/check_package.py SIGNED_VAULT.apk`
with the Android SDK and JDK configured. An unsigned APK failed verification.
The local check also rejected 19 changes to decoded inputs in memory,
covering five application flags, three Key Check exposure cases, eight
missing exclusions and three invalid or ambiguous resource references.
The test did not change the installed app or transfer device data.
Physical transfer and per-use hardware enforcement remain separate checks.

#### Android device trust after backup and restore

**December 16, 2026. A03.4–A03.6, partial.** Local openPass code
`2aadaf1783aeab84dd65dd618d195b05614a2fd6` passed all ten Chromium cases in
`tests/browser/trusted-devices.mjs`. The two restore cases used disposable
vaults and simulated Android keys with openWallet absent and unreachable.

- The owner enrolled a phone through the app and used it to unlock the
  saved login. The backup fixture inspected the stored enrollment fields,
  created an encrypted backup and verified its digest. The decrypted
  snapshot and staged restore had zero device registrations. A byte scan of
  the archive and both database copies found none of the tested envelope
  fields, vault passphrase or login password. Audit records can retain the
  opaque device identifier.
- The original phone still unlocked the source vault. The restored database
  refused to open until release against the verified digest. Restore changed
  the key generation and set a travel hold. The app hid both unlock methods
  until the tester turned off personal travel on the disposable copy.
- After fresh sign-in with the same account, issuer, origin and simulated
  keystore, device inventory was empty. The app required approval for
  device unlock. The passphrase reopened the original password at revision
  1. A replacement phone enrolled explicitly and reopened that same login.

**Signed package inspection.** The local Android QA APK matched the recorded
version 4 digest and passed signing and alignment verification. Its compiled
manifest disabled backup, full backup and cleartext traffic. The referenced
extraction rules excluded the root, shared preferences, database and file
domains from cloud backup and device transfer. This verifies the package
configuration. Physical transfer and hardware enforcement remain open.

#### Android Vault backup and device transfer on the emulator

**December 19, 2026. Task 3.9, A03.6.** The Vault app used source
`9c7630178953804e6ec276d49e9333c156fb7199`. This check is separate
from the Android Autofill provider. The default `vault.invalid` release
built offline with Gradle 8.13 and passed lint and all three packaging
tests. The unsigned APK SHA-256 was
`fb7cfd0cc2bf0108adc3cf9af51acf2e37e78676f018f465ed5dcc9bc9929d0a`.

An account-free Android 14 Google APIs emulator (API 34, x86_64,
image revision 14) ran the [Android backup and transfer tests](https://developer.android.com/identity/data/testingbackup)
with disposable signing identities. Both Vault and a backup-enabled control
held four synthetic markers. The probe read them from the app root, files,
database directory and shared preferences before each backup. After removal
and reinstall it checked the same locations and compared the marker values.

| Transport | Per-package evidence | Control restored | Vault restored |
| --- | --- | --- | --- |
| Android local backup | Backup Manager explicitly refused Vault backup. | 4 of 4 | 0 of 4 |
| Google device-transfer test mode | The job succeeded overall. Google rejected the Vault package and logged that it had no backup data. The service recorded transfer restore completion. | 4 of 4 | 0 of 4 |

Both results repeated with a fresh test signature. The [revised probe](https://github.com/opensoft/openPass-code/blob/b5ac71c42b6f100fbbb40192f3a09db935843d93/tests/qualification/android-vault/test_backup_transport.py)
then restricted the control's backup and transfer rules to the four marker
paths. Two more runs on a fresh emulator reproduced both rows with the
same unsigned Vault APK. The Vault app and its exclusion rules were unchanged.
Separate target checks refused a shared server, a handset serial, an unrelated
AVD and a list with multiple targets. The test packages were removed, backup
settings restored and the disposable emulator and dedicated ADB server retired.
No phone, live account, real device unlock or wallet was used.

On that emulator a system dialog took focus during the first keyboard
check. After the dialog cleared, the full lifecycle rerun passed. The
passphrase field and Unlock button stayed above the keyboard both at first
unlock and after locking Personal with the padlock.
One tap recognized the synthetic approval while Personal stayed locked and
device verification remained pending.

The test checks Android app data. Physical handset migration, cloud restore
and hardware-backed verification remain separate.

#### Hosted Android qualification and approval checks

**December 20, 2026 UTC.** The [non-Apple workflow](https://github.com/opensoft/openPass-code/actions/runs/50557144342)
passed all eight selected jobs on [`b5ac71c`](https://github.com/opensoft/openPass-code/commit/b5ac71c42b6f100fbbb40192f3a09db935843d93).
Apple jobs were excluded. The [Android build](https://github.com/opensoft/openPass-code/actions/runs/50557144342/job/155999015229)
checked the compiled backup and transfer policy of the unsigned Vault APK.
The restore checks above ran locally on the emulator.

The [Linux job](https://github.com/opensoft/openPass-code/actions/runs/50557144342/job/155999015093)
passed all 83 Chromium tests with the simulated Android bridge, including the
short-screen feedback and delayed-approval checks. The initial hosted run
had failed the expired-request visibility assertion. The revised test puts
the requesting page in front, waits for layout, checks all four bounds in
device pixels and checks the center hit target without scrolling.
Firefox and [Microsoft Edge](https://github.com/opensoft/openPass-code/actions/runs/50557144342/job/155999014979)
each passed 20 owner approval cases with openWallet absent or unreachable.
These fixtures use synthetic identities and simulated phone keys.

#### Samsung trusted-device unlock and display changes

**December 16, 2026 - A03.2-A03.3 - partial.** The isolated Keycloak QA vault used a Galaxy Z Fold6 running Android 17 (API 37). The phone retained its enrollment across the signed openPass Vault update from version code 3 to 4. The installed APK matched the signed QA build from local code commit `2473be0faf393a7edc371480424374f529b3ed6f`. Android verified the HTTPS App Link and resolved the return path to the vault activity.

- **Enrollment and unlock.** The tester reported approving the device and unlocking with a fingerprint before the update. The audit confirmed enrollment, proof and approval, with one enrolled device. During the display tests, the audit recorded three successful unlock and finish pairs (HTTP 200). The audit establishes successful device verification. The tester identified the biometric method.
- **Rotation and unfolding.** The tester saw the vault stay unlocked while visible. Android recorded rotation and transitions to the open display on the same activity without recreating it. No extra unlock was recorded during those transitions.
- **Folding to Home.** Twice, closing the phone requested sleep, brought Home to the foreground and stopped the vault activity. The tester observed the lock. Each return was followed by a fresh successful device unlock. A fold that keeps the vault visible on the cover display remains untested on this phone.
- **Fingerprint prompt cancellation passed.** The tester cancelled the Android prompt and the vault stayed locked. The isolated audit recorded one challenge with no completion before a new request. The client requires a successful finish before it can open the vault.
- **Device PIN unlock passed.** The tester selected the Samsung screen-lock PIN on the next attempt and saw the vault open. That fresh challenge completed successfully five seconds later (HTTP 200). The audit confirms device verification. The tester identified the PIN method. The same device remained enrolled.
- **Initial idle observation, timing unconfirmed.** The tester reported a lock after five minutes. The phone showed "Vault locked." in the foreground 33 seconds after the PIN unlock and again after five minutes had elapsed. No further device unlock appeared in that interval. Android recorded no vault background transition. The hosted client shows "Vault locked after inactivity." for the timer. The observations confirm a locked vault but do not establish when or why it locked.
- **Timed foreground check.** The signed Samsung client passed the five-minute idle check on a fresh unlock. Android recorded user activity about 130 seconds after the successful device unlock. The vault stayed open five minutes after unlock. Measured from the last recorded activity, the foreground check at 4:54 to 4:56 showed the vault unlocked. The check at 5:01 to 5:03 showed "Vault locked after inactivity." and offered "Unlock with this device". The screen stayed awake with no vault stop, pause or Home transition. These samples bracket the timeout. The exact transition time was not measured.
- **Separate regression checks.** Version 3 failed the rotation test on a foldable emulator. Version 4 kept the same unlocked synthetic item through rotation and both display handoffs with the test window kept awake during folding. Backgrounding cleared the page and returning showed a locked vault. A simulated clock test of the idle timer with display events stayed unlocked at 299,999 ms and locked at 300,000 ms. Both hosted lock modules matched the locally tested files.

#### Samsung sign-out and fingerprint unlock after sign-in

**December 17, 2026. A03.3 sign-out and return passed on the Samsung.** The Galaxy Z Fold6
on Android 17 used signed openPass Vault QA build 4 with the isolated
vault web changes from [openPass code `f5d210e`](https://github.com/opensoft/openPass-code/commit/f5d210ef7ca5db9ab81e6003b3f0e1082c6b11a1).
All times below are UTC.

1. After sign-in the locked vault offered both "Unlock with this device"
   and "Vault passphrase". Device verification finished at 13:46:50.
   The phone showed "New item" and "Sign out".
2. After explicit sign-out the phone showed "Signed out of openPass.",
   "Open your vault" and "Sign in". At 13:49:52 and 13:50:16 neither
   device unlock nor "New item" was visible.
3. The tester signed in again and used a fingerprint. The next unlock
   challenge at 13:51:31 finished at 13:51:33. At 13:54:37 the phone
   again showed "Personal vault", "Sign out" and "New item".

The isolated QA gateway recorded HTTP 200 for sign-out at 13:48.
It then recorded a fresh SSO callback (303), Android return (200),
redemption (200) and session check (200) at 13:51. The app completed a separate
device check after sign-in.

The isolated audit recorded HTTP 200 for both challenge and
finish pairs. Both completions matched the one existing registration,
which predated the first unlock. The tester identified fingerprint use
on both attempts. The audit confirms device verification without identifying
the method. This test did not exercise the old session cookie or read a
saved password. The [hosted browser suite](https://github.com/opensoft/openPass-code/actions/runs/50062036253/job/154335041376)
passed 12 simulated trusted-device cases separately.

#### Samsung manual lock and passphrase fallback

**December 17, 2026. A03.3 manual test passed.** On the same signed
Samsung build the tester tapped "Lock vault", entered the isolated vault
passphrase and tapped "Unlock". The tester observed the lock and identified
the unlock method.

- At 14:12:04 UTC the isolated vault audit recorded one successful item
  list and one successful collection read (both HTTP 200).
- At 14:12:33 UTC the Samsung showed "Vault items", "New item", "Lock vault"
  and "Sign out". The one registration still showed 13:51:33 UTC as its
  last use. No new trusted-device challenge or completion appeared between
  the previous fingerprint unlock and this readback.
- The isolated vault had zero item revisions. This confirms the empty
  starting point for the saved-login test. The screen and audit corroborate
  the reopened vault. Neither captures the manual lock gesture or the
  passphrase itself.

#### Samsung saved login after fingerprint unlock

**December 17, 2026. A03.3 fingerprint retrieval passed.** On the same
signed build, the tester saved a synthetic login in the empty isolated
vault. The phone displayed the test title. The audit recorded one
successful write at 14:19:03 UTC (HTTP 201). At 14:20:17 UTC the vault
contained one item and one revision, version 1.

After locking the vault, the tester unlocked it with a fingerprint,
opened the original login and confirmed the revealed password matched.
The audit recorded a new challenge and completion on the same enrolled
device at 14:21:30 UTC, followed by a successful item list read (all
HTTP 200). At 14:22:12 UTC the vault still had one item and one
revision, version 1. No second write occurred.

The tester identified the authentication method and compared the password
on the phone. The read-only checks used audit events and revision metadata.
The earlier PIN test preceded the first save.

#### Samsung saved login after PIN unlock

**December 17, 2026. A03.3 PIN retrieval passed.** On the same signed
Samsung build, the tester used the screen-lock PIN and confirmed that
the original synthetic password still matched.

After the fingerprint test, the isolated QA audit recorded two more
successful device unlocks on the same registration. They completed at
14:28:41 and 14:29:04 UTC. Each challenge, completion and subsequent item
list read returned HTTP 200. The audit does not distinguish PIN from
biometric verification. The tester identified the method and compared
the password on the phone.

At 14:30:01 UTC the vault still contained one item at revision 1. Its
only write was the original save at 14:19:03 UTC. The read-only check
used counts and audit metadata without retrieving the password.

#### Samsung trusted device inventory

**December 17, 2026. Task 3.9 inventory check passed.** The tester
opened "Trusted devices" on the signed Samsung build and selected
"Refresh devices". The isolated QA gateway recorded successful list
requests at 14:37:05 and 14:37:25 UTC (HTTP 200).

The phone showed one entry with "Enrolled", "Last used" and one enabled
"Remove" button. Both displayed times matched the single registration
to the second after converting from UTC to the phone's local time.
The last use also matched a successful unlock on that registration.
The vault still contained one synthetic item at revision 1.

No device was removed in this check. Removing the current device and
testing removal during a pending unlock on another device are separate
checks.

#### Samsung removal of the current device

**December 17, 2026. Task 3.9 removal and visible sign-out passed.**
The tester removed the only registered device from the signed Samsung
app. At 14:42:44 UTC the isolated QA audit recorded one retirement
challenge and one completed removal, both HTTP 200. Both matched the
registration used for the last successful unlock at 14:35:33 UTC.

At 14:43:18 UTC the registration count had fallen from one to zero.
The vault still held one item with one populated revision, version 1.
The original save at 14:19:03 UTC was the only write to that item.
The read-only comparison used audit and revision metadata. It did not
retrieve the password.

The phone displayed "Device removed", "Open your vault" and an enabled
"Sign in" link. The tester also reported sign-out. This check did not
replay the prior session or attempt a new unlock after removal.

#### Samsung sign-in after device removal

**December 17, 2026. Task 3.9 passed for sign-in without automatic
re-enrollment.** After the tester removed the Samsung at 14:42:44 UTC,
the isolated QA service rolled out a new image at 14:53 UTC. Both
versions used the same storage claim. Its identity matched the
original bound claim, and the original save and removal events were
still present.

- The gateway recorded a session check returning 401 at 14:55:13 UTC,
  followed by a fresh SSO callback (303) and Android return and redemption
  (both 200). The session, vault and device-list requests succeeded at
  14:55:25 UTC (all 200).
- The Samsung showed "Unlock your vault", an enabled passphrase field,
  "Unlock" and "Ask another device to approve". The tester and the
  screen check confirmed that "Unlock with this device" was absent.
- At 14:57:35 UTC the isolated vault still had zero device registrations.
  The original login was the only item, with one populated revision at
  version 1. No new approval or device unlock appeared in the audit.

The sign-in left the vault locked. The session check alone cannot show
whether removal or the intervening restart invalidated the old session.
A controlled check of the prior session remains open.

#### Samsung passphrase access after device removal

**December 17, 2026. Task 3.9 passphrase fallback passed.** After
signing back in on the removed Samsung, the tester unlocked the isolated
vault with the vault passphrase and confirmed that the original synthetic
login password still matched.

At 15:01:14 UTC the isolated audit recorded successful item list and
collection reads (HTTP 200). At 15:01:58 UTC the original vault still
had zero trusted devices and one item at revision 1. The revision matched
the original save. No device unlock, approval or item write appeared in
the audit between removal and this check.

The tester verified the password on the phone. The read-only check used
counts and audit metadata. Opening the vault with the passphrase did
not restore device trust.

#### Samsung re-enrollment after removal

**December 17, 2026. Task 3.9 explicit re-enrollment passed.** Starting
with zero trusted devices, the tester approved the Samsung again in
the isolated vault. The audit recorded successful enrollment at 15:04:42,
proof at 15:04:44 and approval at 15:05:01 UTC (all HTTP 200).

- All three events matched the sole active registration. Its identifier
  differed from the one removed at 14:42:44 UTC. The removed registration
  remained absent. The comparison returned counts without exposing either
  identifier.
- The Samsung displayed the new test name, "This device" and "Never used".
  At 15:06:24 UTC the registration had no recorded unlock. The original
  vault still held one item at revision 1, matching the original save.

#### Samsung first unlock after re-enrollment

**December 17, 2026. First use of the replacement registration passed.**
The tester unlocked the isolated vault with a fingerprint and confirmed
on the phone that the original synthetic login password still matched.

- The audit recorded a challenge at 15:08:13 UTC and a successful finish
  at 15:08:15 UTC. Both events matched the sole registration approved at
  15:05:01 UTC. Its last-use timestamp advanced from unused to the finish
  time. The previously removed identifier was absent from the active
  registrations and matched neither event.
- The isolated gateway returned HTTP 200 for the online device checks.
  The vault audit recorded a successful item list read at 15:08:16 UTC.
- At 15:08:49 UTC the original vault still held one item and one
  populated revision, version 1, matching the original save. No item
  write occurred after removal.

The read-only checks establish which registration completed the unlock.
The tester identified the biometric method and compared the password.
The test did not attempt to reuse a revoked credential.

#### Samsung offline refusal and reconnect

**December 17, 2026. A03.4 locked-vault reconnect passed.** The tester
reported that device unlock was unavailable offline and that the vault
stayed locked when connectivity returned. The tester explicitly
authenticated before the vault reopened.

- The isolated gateway recorded a device list at 15:12:45 UTC. The
  audit recorded two new challenges at 15:14:18 and 15:14:32 UTC, one
  successful finish at 15:14:34 UTC and a successful item list read
  immediately afterward. Both challenges and the finish matched the
  replacement registration. The gateway confirmed online access checks.
- The later phone inspection showed an open vault. The server still
  held one registration and the original item at revision 1.
- The tester observed the offline and reconnect screens. The audit
  corroborates a fresh unlock but does not timestamp the network
  transition or explain why the first challenge lacked a finish.
  This test did not interrupt an in-flight response.

#### Samsung verification interface in Chromium

**December 17, 2026. Local browser evidence.** The Android verification
interface in code `1652cce9a9352d70b7f103f9dba7097e5655770e` passed with a
simulated device bridge at 360 CSS pixels in Chromium. Physical Samsung
acceptance of this interface is pending.

- Offline, the red **Not verified** bar explains that the server could
  not be reached. **Explain** opens connection tips with a close button
  and Escape support. After a failed reconnect, **Verify device** retried
  the registration lookup. The vault stayed locked. Cancelling the phone
  prompt also kept it locked.
- A fresh device unlock and online check showed green **Device verified**.
  **Reverify** and the next scheduled check both received HTTP 200 without
  a second unlock. The countdown measures the 15 seconds to the next
  server check. Routine checks kept focus and left the live region
  unchanged. A failed recheck locked the vault, removed protected fields
  and cleared the green state.
- The account button exposes shared and offline vault destinations and
  sign-out. Escape restored focus to the button. Sign-out cleared the
  verification bar and closed the menu.
- Local checks passed during development, including type checking, seven
  standalone vault tests, fourteen trusted-device tests, twenty-four
  mobile and sign-out tests and eight Chromium accessibility and navigation
  cases. The focused phone test passed again after the focus and
  announcement refinement. Hardware and screen-reader speech still need
  direct observation on the phone.

#### Android account registration and Personal permissions

A03 separates the phone’s account registration from its vault grants. The original QA 10 trial used a separate authorization form. The same-phone switch supersedes that form. An unlocked second client can still approve a request. The local Key Check result remains informational.

##### Same-phone unlock switch

Register once and review the suggested name. For an existing registration, verify the original app and keep the saved name. Open Personal and expand **Trusted devices for Personal**. Cancel the first attempt to turn on **Allow this phone to unlock Personal**. Check that no grant exists. Confirm the second attempt and verify a single grant using the account name with no further sign-in or passphrase. Lock, reopen by fingerprint and check the original login at revision 1. Turning the switch off ends linked sessions. Sign back in and verify that only the vault permission was removed. Leave physical acceptance open until the phone and service agree.

**Isolated QA rollout.** All 28 local browser cases and 11 service and backup checks passed. The Android QA 11 unsigned build and lint passed. The bundle prepared for the installed QA 10 app passed 11 browser cases with simulated device keys, including cancellation, a late response after lock, profile separation and removal of another phone. The eight files served over HTTPS and both deployed service modules matched the tested bundle. A read-only comparison before and after rollout confirmed the existing vault, revision 1 login and account registration were unchanged. No Personal grant was created.

**Samsung QA 10 switch enablement.** Passed on the original Test 3.9 app in the primary Android profile. The tester enabled **Allow this phone to unlock Personal** in the open vault and confirmed with a fingerprint. No second vault passphrase prompt appeared. A read-only check of isolated QA found exactly one new Personal permission linked to the existing account registration. The saved device name and vault scope matched. The account registration, vault and encrypted login were unchanged from the pre-test comparison. The login remained at revision 1. The new permission had no recorded unlock at that point.

**Samsung QA 10 fingerprint unlock.** Passed on the original Test 3.9 app. The tester unlocked Personal with a fingerprint and confirmed the saved password still matched. The only Personal permission had no recorded use before this test. Afterward, the service recorded a successful unlock proof after approval for the same account registration, device name and Personal scope. A read-only comparison with the pre-test baseline confirmed the vault, account registration and encrypted login were unchanged. The login remained at revision 1.

**Samsung QA 10 Personal permission removal.** Passed on the original Test 3.9 app. The tester turned off **Allow this phone to unlock Personal** and signed back in. The green **Device verified** bar remained visible, and Personal offered only the passphrase. A read-only check of isolated QA confirmed the Personal permission count fell from one to zero. The single Samsung account registration and the vault matched the pre-test baseline. The encrypted login was unchanged at revision 1.

**Samsung QA 10 cancelled enablement.** Passed on the original Test 3.9 app. The tester switched on **Allow this phone to unlock Personal** and cancelled the system fingerprint prompt. The switch stayed off, Personal stayed open and **Device verified** stayed green. A read-only check of isolated QA confirmed that Personal still had zero device unlock permissions. The single Samsung account registration, vault and encrypted login matched the pre-test baseline. The login remained at revision 1.

**Samsung QA 10 account device removal.** Passed on the original Test 3.9 app. Immediately before removal, isolated QA had one registered Samsung and one approved Personal unlock permission linked to that registration. The tester removed the Samsung from the account and saw the sign-in screen. A read-only check then found zero account registrations and zero Personal unlock permissions. The original vault and encrypted login matched the pre-test baseline. The login remained at revision 1.

**Samsung QA 10 passphrase access after removal.** Passed on the original Test 3.9 app. After signing back in, the tester saw **Device not registered**, unlocked Personal with the vault passphrase and confirmed the saved password still matched. A fresh read-only check after that unlock found zero account registrations and zero Personal device unlock permissions. The vault and encrypted login matched the pre-test baseline. The only login remained at revision 1.

**Samsung QA 10 device name preview and cancellation.** Passed on the original Test 3.9 app. The tester saw the Samsung model number as the suggested name, edited the field and tapped **Cancel**. The app showed **Device not registered**. A read-only check in isolated QA confirmed zero account registrations and zero Personal unlock permissions. The original vault and encrypted login matched the pre-test baseline. The only login remained at revision 1.

**Samsung QA 11 automatic device name.** Passed on the signed Test 3.9 app in the primary Android profile. Before submission, the editable name in **Register this device** exactly matched the Android system device name, which differed from the model number. The comparison ran in memory and the name was omitted from the evidence. A read-only check in isolated QA confirmed zero account registrations and zero Personal unlock permissions. The original vault and encrypted login matched the pre-test baseline. The only login remained at revision 1.

**Samsung QA 11 fresh account registration.** Passed on the original Test 3.9 app. The tester accepted the automatic name, confirmed with a fingerprint and saw only the passphrase option for Personal. The primary profile showed **Device verified**, **Reverify** and **Personal locked** on My vaults. A read-only comparison confirmed one fresh account registration with a label matching the Android system name and zero Personal unlock permissions. The previous permission did not return. The vault and encrypted login matched the pre-test baseline and the only login remained at revision 1. The comparison did not retain the device name.

**Samsung QA 11 Personal permission with automatic name.** Passed on the original Test 3.9 app. The tester saw the suggested phone name in **Trusted devices for Personal** and confirmed the switch with a fingerprint. A read-only check found exactly one approved Personal permission linked to the new account registration. The permission label, registered name and Android system name matched exactly. The name was omitted from the evidence. The original vault and encrypted login matched the pre-test baseline, with the only login still at revision 1. The service had recorded no unlock using this new permission at the time of the check.

Task 3.12 is complete for the primary Samsung profile across QA 10 and QA 11. The QA 10 clone-profile issue described below remains separate. Broader unlock and recovery qualification continues under tasks 3.8 and 3.9.

Local checks passed on the task 3.9 candidate.

- TypeScript and 15 targeted standalone tests covered SSO, pre-vault registration, account and provider isolation, replay, approval, independent key use, removal during unlock, backup and recovery. The new lifecycle checks exercised one Personal vault. No shared-vault unlock permission was issued.
- Five phone-width and Android browser cases passed with simulated platform keys. The new case registered while locked, required explicit Personal approval, verified after reload, unlocked separately, revoked the account registration and reopened the unchanged revision 1 login with the passphrase. The legacy flow retained Auth Tab, locked removal and offline recovery.
- Android release build and lint passed. The signed, isolated Test 3.9 APK passed signature, alignment, package, HTTPS return link, private activity and backup policy checks.

Isolated QA 10 deployment passed the signed app and HTTPS association checks. Android reported the installed package at version 10 with the expected APK digest in the primary profile. The hosted page, modules and styles matched the candidate and anonymous access returned HTTP 401. The original encrypted vault key record and single encrypted login at revision 1 matched before and after deployment. Both account registrations and Personal permissions were empty before the attended trial.

**Physical Samsung account registration passed on QA 10.** On the signed Test 3.9 app in the primary Android profile, the owner reported using a fingerprint and receiving no vault passphrase prompt during registration. Android recorded a successful platform prompt. The service accepted one account registration and one matching confirmation (both HTTP 200). The screen showed **Device verified**, **Reverify** and the next server check while Personal remained **Locked**. The owner observed the green bar. Local hardware qualification still showed **Device not tested** in this profile.

The isolated service held one account device and zero Personal device grants. No vault approval or device unlock occurred during registration. The encrypted vault key record and the existing encrypted login at revision 1 matched their pre-test values.

**Samsung profile follow-up on QA 10 (task 3.12).** The directory trial
ran in Android's clone profile. The primary profile retained its existing
account registration. In the clone, My vaults showed Device qualified,
Device not registered and Personal locked. On two attempts the service
issued a registration challenge (HTTP 200), Android reported successful
biometric authentication, then Keystore returned
`KEY_USER_NOT_AUTHENTICATED` when finishing the signing operation. Neither
attempt produced a confirmation in the service audit. Registration in
the clone remains unresolved. The earlier primary-profile test succeeded
with Personal locked. The service still had the same one account device,
zero Personal grants and the unchanged encrypted login at revision 1.
Continue the Personal approval test in the original Android profile.

**Primary-profile verification after signing back in passed.** On Test 3.9
QA 10 the owner opened the original Samsung app and reported confirming
with a fingerprint. The foreground activity belonged to the primary
profile. The service accepted both account verification and confirmation
(HTTP 200). Android showed Device verified, Reverify and Personal locked
on My vaults. The encrypted vault key record, single login at revision 1
and original account registration matched the pre-deployment baseline.
Personal still had zero device grants. No second registration was needed.

**Local profile and removal checks.** Two disposable browser profiles
used separate simulated account keys. When the second profile could
not sign, it showed an explanation and offered a registration check.
The service received no confirmation from that profile. Refreshing the
list preserved the original phone, which verified again while locked.
With openWallet absent and with the adapter unreachable, removing only
Personal access ended the vault session. Fresh account verification
succeeded, the Personal grant list was empty and the original passphrase
reopened the same login at revision 1. This checks the local candidate.
The updated copy guidance has not been deployed to the phone.

The profile change passed all 21 selected Android and vault navigation
checks in Chromium. Earlier runs timed out during fixture loading and
while awaiting post-removal sign-in. The removal check now verifies the
old session ended, the return succeeded and Personal is locked before
checking the next available action. Timeouts were unchanged. Type checking,
eight standalone device and backup checks and three QA header checks passed.

**Recovery and passphrase changes on the account candidate.** Disposable
Android profiles in Chromium passed four cases with openWallet absent
and with its provider unreachable. A replacement phone recovered Personal
while an unlock response was pending on the first phone. The first
phone discarded the late result and returned to sign-in. The replacement
returned focus to Personal in My vaults, with no active kit. Both required
fresh account verification. The old passphrase failed, the new one
worked and the previous Personal grant list was empty. An explicit new
approval issued a different grant and reopened the revision 1 login.

Changing the vault passphrase also ended the session of a peer that had
verified but never opened Personal. On the initiating phone the account
registration could be verified again, and device unlock worked only
after granting Personal access again. The synthetic login remained at
revision 1. No physical vault was recovered or rotated for these checks.

**Two-phone approval and account removal.** The owner authorized Personal
on the first simulated phone, then approved a second verified phone by
reviewing its name and pairing code. Each phone was eligible for its own
grant only. Opening Account refreshed the list while the owner stayed
signed in. Removing the second phone before its pending unlock completed
ended its session. The late response revealed no items. Fresh sign-in on
that phone offered registration again. The first phone retained its grant
and reopened the original revision 1 login. Both cases passed with
openWallet absent and with its adapter unreachable.

A failed inventory refresh hid removal controls. A delayed failure from an
earlier opening did not displace a newer list. Recovery focus returned to
the visible Personal button instead of the hidden passphrase field. The
expanded run passed 34 selected mobile, account, recovery and navigation
cases in local Chromium with disposable data and simulated Android keys.
These UI changes have not been deployed to the physical Samsung.

The candidate passed type checking and all 152 default Node tests. The
suite skipped one optional loopback SSH case. Both SSH tests then passed
in a disposable Ubuntu container disconnected from external networks.
The physical Samsung and its vault were outside these regression tests.

**First use and authorization failures.** Local Chromium used synthetic
Android keys with openWallet absent and with an enrolled adapter offline.

| Check | Observed result |
|---|---|
| Verify before Personal exists | Registration and cancellation of the first setup wrote no vault. A second attempt created one Personal vault with zero grants. Explicit approval enabled a separate unlock of the revision 1 login. |
| No supported hardware | The account bar originally reported an incomplete verification. It now explains the hardware limit and offers passphrase guidance without a retry. The passphrase opened the same login with no grant. |
| Account recheck and Personal recheck | A manual account check and a scheduled Personal check each returned HTTP 503 while the phone remained online. Both cleared the open login. The connection explanation now survives the lock. Checking registration and verifying again issued no unlock completion. |
| Restart and changed SSO binding | A fresh session with the same subject required verification again. A replacement subject saw no account registration. Its own registration left the prior grant ineligible. The passphrase still opened the revision 1 login. |
| Backup and restore | The source phone unlocked before and after backup. The decrypted snapshot and staged database held zero phone registrations and zero grants. Inspection of the underlying bytes found none of the tested registration, wrap, passphrase or password values. Reusing the same phone after release required a fresh registration and a different Personal grant to reopen the original login. |

The backup checks also passed for legacy vault-only enrollment in both
wallet states. The browser exercised the real backup and restore code
against temporary databases. These checks did not change a physical vault.

Personal approval, biometric vault unlock, removal in both scopes and
recovery remain open for attended acceptance. Earlier vault-only test receipts cover the previous flow.

#### Phone emergency kit setup

The owner needs a phone registered to the signed-in account and separately allowed to unlock Personal. Hardware qualification and a green verification status alone are insufficient. Manual acceptance covers both cancellations, saved-copy confirmation, renewal, passphrase fallback and unchanged item revisions. Use a disposable vault. Keep all codes and device identifiers private.

| Local check | Observed result |
| --- | --- |
| Eligibility and cancellation | Account registration alone offered no phone kit setup. Cancelling either system confirmation left the prior vault and grant intact. |
| Reopening Personal | Explicit saved-copy confirmation and a successful trial unlock yielded one new linked grant. Phone and existing passphrase each reopened the same revision 1 login. |
| Interrupted activation | Removing the account device or vault permission denied activation. A changed envelope was rejected. An unreadable replacement never submitted a commit. A forced grant insert failure rolled the key update back. |
| Recovery and retry | A repeated activation was refused. The saved code recovered the disposable vault with its original item. Losing the successful response still allowed phone unlock and a refreshed active badge. |

The local Chromium tests simulated the Android system prompt. Starting from phone unlock still required a fresh confirmation. Cancelling it revealed no code and a fresh retry successfully activated the kit. The first nine phone kit cases passed on the implementation and again using the staged isolated QA UI and service modules. The targeted browser runs passed 15 distinct cases, including account and recovery checks with openWallet absent and unreachable. The standalone vault, managed recovery, trusted-device and offline service suites passed 20 tests. Live device confirmation is pending. Keep task 3.13 open until the signed client passes.

The isolated Android QA rollout used the existing signed QA 11 client. The installed package matched the HTTPS app link. All 13 mounted files matched the staged bundle. The live index and three updated JavaScript assets returned HTTP 200 and matched the local candidate. Before and after the rollout, read-only comparisons matched the original vault, encrypted revision 1 login, account registration and Personal permission. No emergency kit was active. These deployment checks did not exercise a physical fingerprint, PIN or recovery code.

**Signed client handoff, December 22, 2026 UTC.** A second HTTPS read
returned 200 and matching SHA-256 digests for the QA 11 index and the
three updated scripts (`vault.mjs`, `device-controls.mjs`, `crypto.mjs`).
This check used the anonymous web assets only. For the signed phone
procedure see `clients/android-vault/README.md`. The [Samsung results and
final release steps](#samsung-kit-cancellation-activation-and-recovery)
below cover what to resume. Keep recovery codes out of the evidence.

#### Samsung kit cancellation, activation and recovery

**December 23, 2026 UTC. Task 3.13, partial physical acceptance.**
The isolated Test 3.9 service used the five changed application files
from [code 6fb939a](https://github.com/opensoft/openPass-code/commit/6fb939adee738c67f4f4d5d80960da6dc682429b)
on the signed QA 11 client. Both [regular](https://github.com/opensoft/openPass-code/actions/runs/51220273280)
and [expanded non-Apple](https://github.com/opensoft/openPass-code/actions/runs/51220329850)
workflows passed on their first attempt. The two simulated Android jobs
each passed all 123 tests, including the four foreground expiry cases.

- The Samsung operator reported cancelling the first system prompt.
  The screen showed **Phone confirmation incomplete**, kept Personal
  unlocked and displayed no recovery code. The operator then continued
  through activation and recovery before the service was checked. The
  audit contains one successful setup sequence and no separate record
  proving the earlier cancellation. There was no intermediate snapshot.
- The service recorded one kit activation. It retired the original
  Personal permission and issued one replacement in the same operation.
  Recovery consumed the kit and retired that exact replacement. No phone
  unlock completed with the renewed permission before recovery.
- The read-only comparison with the deployment baseline matched the
  encrypted login at revision 1, attachments and account registration.
  One account device remained, with zero Personal permissions and no
  active kit. Database integrity and foreign-key checks passed.

**Deferred to final release testing on December 23, 2026 UTC.** The release
owner deferred the remaining physical checks for task 3.13. Keep the
results above and resume on the signed Android release candidate using
the disposable test vault. No repeat of the completed recovery is needed.

1. Open Personal with the post-recovery passphrase and confirm the saved
   test login at revision 1. Verify the registered phone and enable its
   Personal permission again.
2. Prepare and privately save a fresh kit. Confirm the saved copy, then
   cancel the second system prompt for activation. Check that the saved-copy
   box clears, the active kit state stays unchanged and the existing
   Personal permission still works.
3. Confirm the saved copy again and approve activation. Compare the saved
   kit ID with the active ID. Keep the kit unused.
4. Lock and reopen Personal separately with the renewed phone permission
   and the passphrase in use immediately before activation. Confirm the
   same login and revision 1 after each unlock.

#### Phone recovery with two devices

**December 22, 2026 UTC. Tasks 2.9, 3.9 and 3.13.** All 12 cases
matching `^Android phone kit` in `tests/browser/trusted-devices.mjs`
passed locally in Chromium 159 on both the working tree and the staged
QA service and UI modules. These runs used disposable vaults and
simulated system prompts. The 12 include the initial nine cases above.

- With openWallet absent and again with it unreachable, two phones held
  current Personal permissions. Generating the kit kept both permissions
  and the peer session intact. Activation ended the peer session and
  retained only the new, tested permission on the initiating phone.
  The peer could sign in and verify its account device but could no
  longer unlock Personal by phone.
- The initiating phone reopened the revision 1 login. Actual recovery
  consumed the saved kit and removed the renewed permission. The old
  passphrase failed and the replacement reopened the original login.
  The unavailable provider received no extra requests during activation
  or recovery.
- When a replacement permission could not be written, the prior kit,
  vault and permission matched their pre-operation snapshots. Both the
  prior phone permission and the original saved code were exercised
  successfully. Physical Android acceptance is still open.

#### Android WebView emergency kit checks

**December 22, 2026 UTC. Tasks 2.9 and 3.13.** Two local cases passed on
Android 14 WebView 113.0.5672.136 with an isolated HTTPS service. One
ran without openWallet and one with the lookup adapter unreachable.
The test used Android WebView for the interface and simulated account
keys, vault keys on the device bridge, Auth Tab and system confirmations.
The service used a disposable vault, its own encrypted records and
the normal permission checks.

| Action | Observation |
| --- | --- |
| Register without granting Personal | The phone setup button stayed hidden until Personal authorized the phone. |
| Cancel generation | The confirmation message appeared, the code stayed unavailable and the encrypted vault matched its baseline. |
| Cancel activation after confirming a saved copy | The checkbox cleared. The vault and prior phone permission stayed unchanged. |
| Confirm the saved copy again and activate | The kit became active. The app cleared the displayed recovery code. The inspected API request bodies contained neither the recovery code nor the vault passphrase. |
| Verify and reopen with the phone, then lock and use the original passphrase | Exactly one renewed permission with the same name and a new ID showed use. Both unlock routes displayed the original login at revision 1 with the expected synthetic password. |

Both cases removed the emulator package and the temporary port mapping.
Run the `^Android WebView checks emergency kit ` cases in
`tests/browser/trusted-devices.mjs` using the isolated emulator instructions
in `tests/qualification/android-vault/README.md`. Physical biometric or
PIN confirmation on a signed phone remains open under task 3.13.

#### Phone kit expiry and idle lock

**December 22, 2026 UTC. Tasks 2.9, 3.13 and 5.2.** All 18
`^Android phone kit ` cases passed in Chromium 159 on the local source and
again against the staged isolated QA service and web modules. The test
used disposable stores and simulated Android prompts. The six new cases
used independent service and browser clocks. No system or hosted clock
changed. The local run also passed all four account verification checks
for manual lock and idle lock with and without Personal authorization,
with openWallet absent and unreachable.

| Case | Result |
| --- | --- |
| Initial setup proof | The service accepted the proof at 89,999 ms and refused it at 90,000 ms with HTTP 403. The late attempt displayed no code. Neither attempt activated a kit. |
| Saved-copy activation | The service accepted the confirmed request at 599,999 ms and refused it at 600,000 ms with HTTP 403. Rejection preserved the vault snapshot and original permission. Success left exactly one renewed permission. |
| Five-minute idle lock | At 301 seconds the original code was cleared, Personal locked and the account remained verified. Reopening required saved-copy confirmation again. Cancelling the prompt after reopening cleared confirmation without a commit. |
| Expired request after idle lock | At 601 seconds reopening discarded the saved request and offered fresh setup. No expired activation was sent. Only a newly generated and explicitly confirmed copy activated. |

After each service boundary check, both the phone and the original
passphrase reopened the same synthetic revision 1 login. Both idle
lock cases produced exactly one successful activation after explicit
confirmation, with the login unchanged. The 13 staged file digests
matched the deployment record. A separate anonymous HTTPS check
matched the page and the three updated scripts. Neither result counts
as a signed handset run. Task 3.13 remains open.

#### Identifying the active kit after an interruption

**December 22, 2026 UTC. Tasks 2.9 and 3.13.** Local Chromium 159 passed
all 24 phone kit cases in disposable vaults. The six additional cases
covered four interrupted replacements and two late confirmations.

| Operation | Observed outcome |
| --- | --- |
| Phone and passphrase replacement interrupted before commit | After a fresh unlock, the active ID matched the previous copy. That copy recovered the revision 1 login. |
| Phone and passphrase replacement interrupted after commit | The active ID matched the newly saved copy. It recovered the same revision 1 login. |
| Setup reply delayed by 12 seconds, then 590 seconds elapsed | After idle lock and unlock, the expired request was absent. The client sent no activation. |
| System confirmation completed after the deadline | The client discarded the request without sending it. Fresh setup succeeded in both expiry cases. |

Both interruption paths cleared the displayed code and the sealed
confirmation, locked Personal and directed the owner to compare IDs.
All eight local service tests and three Chromium recovery and
accessibility scenarios passed. Downloaded IDs matched the setup and
active IDs, including for managed recovery. The managed service kept
the recovery capsule private. Two more local mobile browser cases passed
with openWallet absent or unreachable. A separate local check removed
the ID field from a simulated older response. The screen asked the owner
to retain both copies. A request that expired before a new prompt sent
no activation and opened no prompt.

On [code 454acdb](https://github.com/opensoft/openPass-code/commit/454acdb7c75848f8d55038d5ef3e8d3fdcc60c99)
the [PR Android job](https://github.com/opensoft/openPass-code/actions/runs/51140554829/job/157934840335)
and [expanded Android job](https://github.com/opensoft/openPass-code/actions/runs/51140575393/job/157934908730)
each passed the same 119 simulated Android cases, including all 24
phone kit checks. The [account job](https://github.com/opensoft/openPass-code/actions/runs/51140554829/job/157934818010)
passed 36 other device cases and 14 service rollback cases. The
[code quality gate](https://github.com/opensoft/openPass-code/runs/157936248105)
passed. Both the [Firefox](https://github.com/opensoft/openPass-code/actions/runs/51140554829/job/157934819302)
and [Edge](https://github.com/opensoft/openPass-code/actions/runs/51140554829/job/157934818747)
PR jobs passed. The [first expanded attempt](https://github.com/opensoft/openPass-code/actions/runs/51140575393/attempts/1)
recorded Firefox approval focus, Edge capture and NVDA toolbar failures
outside the kit tests. A slow dependency install consumed 15 minutes
38 seconds of the 20-minute core job, which timed out.

The [regular workflow](https://github.com/opensoft/openPass-code/actions/runs/51140554829)
passed all eight jobs on its first attempt. The [expanded non-Apple workflow](https://github.com/opensoft/openPass-code/actions/runs/51140575393)
passed all twelve jobs across four attempts on the same commit. Firefox
passed on the second attempt. A Chrome 120 window lookup failed on that
attempt. The [core tests](https://github.com/opensoft/openPass-code/actions/runs/51140575393/job/157956211111)
and [NVDA capture](https://github.com/opensoft/openPass-code/actions/runs/51140575393/job/157956211595)
passed on the third. The Edge popup connection closed while tabbing
to Autofill. The [isolated Edge retry](https://github.com/opensoft/openPass-code/actions/runs/51140575393/job/157964759337)
passed on the fourth. Browser automation remains intermittent. Both
Android jobs passed on the first attempt. Signed Samsung confirmation
remains open under task 3.13.

#### Keeping Personal open past the kit deadline

**December 22, 2026 UTC. Tasks 2.9 and 3.13.** In local Chromium 159,
activity kept Personal open for 601 seconds on disposable vaults. Both
phone and passphrase setup cleared the code and saved confirmation,
removed Download and Activate, and returned keyboard focus to Emergency
kit. Starting again produced a different ID. A delayed timer could not
allow a late download. All three cases failed on code `454acdb` before
the fix.

A fourth case resumed a replacement after the five-minute idle lock.
Reopening Personal with the original passphrase preserved the earlier
deadline. The expiry notice remained visible, fresh setup was available,
and the active kit ID, item and phone permission were unchanged.

All 28 phone kit tests, three recovery and accessibility cases and two
mobile browser cases passed locally. Four additional checks delayed
the timer and tried View, Copy, saved-copy confirmation and Activate
in separate sessions. All four refused the expired operation without
an activation request or a change to the login or phone permission.

The four new cases and four idle-lock cases also passed against a local
copy of the isolated QA service with the five updated files. The live
QA service was unchanged. These tests use simulated phone prompts.
Signed Samsung acceptance under task 3.13 remains open.

#### Expiry on an Android screen kept open

**December 22, 2026 UTC. Tasks 2.9 and 3.13.** Android 14 WebView
113.0.5672.136 passed two local touch tests on the pending expiry fix.
One ran without a wallet adapter. The other observed an unavailable
openWallet lookup after each of the two unlocks.

- Activity kept Personal open while the isolated browser and service clocks
  advanced 601 seconds. The expiry notice fit on screen without scrolling or
  horizontal overflow. The old code, proposed ID, confirmation and sealed
  request were gone. The service received no activation. The encrypted login
  and phone permission matched their original values.
- Fresh setup generated a different ID and submitted one activation. One
  renewed, linked phone permission showed use. Both phone unlock and the
  original passphrase reopened the same revision 1 login with the expected
  synthetic password.

The test used the local web module with SHA-256
`e9ca9426699abb7a9a3affcad0ae6ec45c345d243e816240c74ba0de087976cb`
and Node 24.21.0. The Android WebView used the loopback service and simulated
account and device keys, Auth Tab and system prompts. The test package and
port mapping were removed. The disposable emulator and its dedicated ADB
server were retired. Hardware-backed confirmation on the signed Samsung
client is still required.

#### Chromium device test job

**December 22, 2026 UTC. Task 5.2.** The [earlier hosted code job](https://github.com/opensoft/openPass-code/actions/runs/50738707848/job/156568719258)
on `26e5618` used 17 minutes 35 seconds of a 20-minute job, including
about 399 seconds for 83 Chromium device cases. The expanded suite covers
149 cases, including 18 phone kit cases. The local workflow moves the
complete Chromium device step into its own job alongside the core tests.
Each job retains a 20-minute limit. The existing **openPass code tests**
check requires both results. Workflow triggers and permissions stay the same.

- The full suite passed locally with Node 24.21.0, npm 11.19.0 and
  Chromium 159 in 19 minutes 27 seconds. All 149 cases ran with the
  Employee picker enabled. There were no skips or cancellations.
- A concurrent compatibility run on Node 24.24.0 passed the same 149
  cases in 19 minutes 1 second. Both runs used simulated Android prompts
  and disposable vaults. The timings exclude hosted runner setup.
- Actionlint 1.7.9 passed. A local check exercised all 16 pairs of success,
  failure, cancellation and skip outcomes. Only two successes passed the gate.

The [hosted rerun](#hosted-checks-on-90a9a5e) measured job duration and
checked the required gate. Task 3.13 still needs signed Samsung prompts.

#### Device test groups and pinned rollback checks

**December 22, 2026 UTC. Task 5.2.** The local workflow splits the
earlier 149-case job using the Android name prefix and its complement.
Each group keeps the 20-minute limit. The accounts group runs the
[14 rollback cases](#phone-kit-activation-across-a-service-rollback)
separately against a fixed earlier commit. The required check still
depends on both core tests and the device job.

| Local command group | Cases passed | Duration |
| --- | ---: | ---: |
| Android, including all 18 kit tests | 113 | 12 min 33 s |
| Remaining browser approvals, offline and picker checks | 36 | 5 min 52 s |
| Account and kit rollback | 14 | 3 min 8 s |

Node 24.21.0, npm 11.19.0 and Chromium 159.0.8154.6 ran the two
groups concurrently. The 149 names matched the earlier full run exactly,
without overlap. All 163 cases passed without skips or cancellations.
Local timings exclude runner setup. Actionlint passed. The required
check accepted only two successes across 16 combinations of core and
device results. The rollback step refused an absent count, fewer than
14 passes and a failing test process with an otherwise passing count.
See [hosted checks on 90a9a5e](#hosted-checks-on-90a9a5e) for the runner timings.

| Local file | SHA-256 |
| --- | --- |
| `tests/browser/trusted-devices.mjs` | `e60d5bed0af2a1a3eba19be34e00977d193a62d27393680b23b4aca08ab4cb6a` |
| `.github/workflows/test.yml` | `db12c8ffdfb49108a1efb8c4bdd6043e739adde8b9c472ee184bf2d5b9f823ed` |

#### Hosted checks on 90a9a5e

**December 22, 2026 UTC. Task 5.2.** The
[expanded non-Apple run](https://github.com/opensoft/openPass-code/actions/runs/51127615557)
passed all 12 active jobs. The [required check](https://github.com/opensoft/openPass-code/actions/runs/51127615557/job/157900378277)
reported success for both the core and trusted device suites.
The [PR run](https://github.com/opensoft/openPass-code/actions/runs/51127586887)
passed all eight active jobs, including the
[PR gate](https://github.com/opensoft/openPass-code/actions/runs/51127586887/job/157904253686).
The [PR core job](https://github.com/opensoft/openPass-code/actions/runs/51127586887/job/157889382006)
took 19 min 27 s of its 20 min limit, including 7 min 25 s to install
the browsers. The job passed with 33 s to spare.
The [SonarCloud quality gate](https://github.com/opensoft/openPass-code/runs/157890695927)
passed for [code `90a9a5e`](https://github.com/opensoft/openPass-code/commit/90a9a5e9c2c62cc89f667312d5f30408a988d358).

On `a01df24`, [Chromium](https://github.com/opensoft/openPass-code/actions/runs/51124617652/job/157878975888)
and [Brave](https://github.com/opensoft/openPass-code/actions/runs/51124711400/job/157879310620)
timed out waiting for Lock. Closing the approval tab left the original
vault open without selecting it for the extension. The test now visits the
original tab, waits for the unlocked toolbar state, locks from the popup
and checks that the original vault hides protected content and writes no
login. The change touched only the test. Both local reproductions passed
after the fix.

The [Brave job](https://github.com/opensoft/openPass-code/actions/runs/51127615557/job/157889499460)
passed four native popup cases and 26 standalone cases. The
[Chromium job](https://github.com/opensoft/openPass-code/actions/runs/51127615557/job/157889499749)
passed seven native cases, the Chrome 120 fallback case and 26 standalone
cases, including the lock check. The expanded run also passed [Firefox](https://github.com/opensoft/openPass-code/actions/runs/51127615557/job/157889499724),
[Edge](https://github.com/opensoft/openPass-code/actions/runs/51127615557/job/157889499025)
and all three Edge NVDA jobs covering
[permission choices](https://github.com/opensoft/openPass-code/actions/runs/51127615557/job/157889499501),
[save and update](https://github.com/opensoft/openPass-code/actions/runs/51127615557/job/157889499651)
and [autofill](https://github.com/opensoft/openPass-code/actions/runs/51127615557/job/157889499387).
The [Android job](https://github.com/opensoft/openPass-code/actions/runs/51127586887/job/157889382086)
passed the build, lint and package checks for the unsigned vault.

The [first expanded run](https://github.com/opensoft/openPass-code/actions/runs/51124711400)
also hit time limits on Edge and simulated Android. Browser setup took
15 min 40 s of that Android job. The table reports the corrected commit
only. Times include setup and use each job's start and finish times.

| Check | PR | Expanded run |
| --- | --- | --- |
| Simulated Android, 113 passed | [9 min 39 s](https://github.com/opensoft/openPass-code/actions/runs/51127586887/job/157889382049) | [8 min 33 s](https://github.com/opensoft/openPass-code/actions/runs/51127615557/job/157889499565) |
| Accounts, 36 passed plus 14 rollback checks | [7 min 13 s](https://github.com/opensoft/openPass-code/actions/runs/51127586887/job/157889381312) | [6 min 46 s](https://github.com/opensoft/openPass-code/actions/runs/51127615557/job/157889499568) |

Both runs used a simulated Android bridge and disposable vaults. The 113
Android cases included 18 emergency kit cases. The accounts job also
checked account and kit rollback against code `ef0159c` from assembly
`6fa55df` with openWallet absent and unreachable. The
[hosted Windows launcher](../add-organization-vault-custody/picker-acceptance.md#hosted-windows-launcher)
ran the company switch in both conditions. Signed Android confirmation
remains open under [task 3.13](#phone-emergency-kit-setup). Apple tests
were deferred. These checks do not qualify a live pilot or a release.

#### Local broker and recovery regression

**December 22, 2026 UTC. Task 5.2.** The working tree based on
`64f71ba` passed TypeScript checking. With Node 24.24.0, the standard
`npm test` run passed 167 cases and skipped the optional SSH integration.
A separate disposable Ubuntu runner with only loopback networking and
OpenSSH 9.6 verified all 46 TypeScript test files against the working
tree, then ran the same suite with `OPENPASS_TEST_SSH_LOOPBACK=1`.
All 168 cases passed with zero skips, including contract, lifecycle,
broker, security, credential custody and SSH checks.

The first default-parallel run timed out four fixtures and reported a
loopback port collision. The default now runs two test files at a time.
The OIDC fixture retries only a port collision during startup, rebuilding
the exact callback origin before login. A regression occupies the first
port and checks the redirect and return on the second. No login,
authorization decision or assertion is retried. The workstation required
interactive elevation for the optional SSH fixture, so the full run used
the disposable runner. No host permissions changed. The [hosted checks](#hosted-checks-on-90a9a5e)
cover the combined draft. Release qualification remains open.

#### Local acceptance for the account and Personal changes

**December 22, 2026 UTC. Tasks 2.5, 2.9, 3.8, 3.9, 3.12 and 5.2.**
These local runs used Node 24.24.0 and disposable fixtures on the
development tree based on `64f71ba`. They cover the changes as tested
during implementation. They are separate from hosted CI, physical
acceptance and the release candidate.

| Suite | Checks passed | Coverage |
|---|---:|---|
| Chromium 159 with simulated Android bridges | 107 | The full trusted-device file ran in three disjoint groups. 46 with openWallet absent, 46 with it unreachable and 15 other checks. See [account and Personal results](#android-account-registration-and-personal-permissions). |
| Standalone Chromium 159 | 59 | Accessibility, provider session renewal, offline and online policy, migration, recovery, account isolation, incident restore and sign-out. |
| Firefox 159 | 69 | 20 approval cases using a simulated Android client, 15 wallet, recovery and policy checks, and 34 incident restore and sign-out checks. |
| Linux desktop | 6 | Two launcher and recovery checks. Four desktop approvals with recovery or removal while the phone was unlocking. The revision 1 login survived. |
| Android Home Screen in Pixel 7 emulation | 2 | Installation assets, background lock, recovery and sign-out. The Java 17 importer checked real browser downloads at revisions 1 and 3 in both wallet states. Its separate synthetic fixture passed two round trips and eight refusal cases. |
| Unpacked Chromium extension 0.1.1 | 6 | One Chrome 120.0.6099.109 case and five Chromium 159.0.8154.6 cases. Both opened the native picker, exercised toolbar fallback and refused stale autofill after navigation, route change, form replacement, grant withdrawal and revision change. Chromium 159 also verified explicit save, update, exact revision 2 fill without submitting, and cancellation of pending actions by peer recovery. |

The final runs above had zero skips. Two earlier Chromium fallback
cases waited for a second account's hidden unlock form. They now require
the first-use Personal option and the same denial of another owner's link.
The first Firefox approval environment left the simulated Android browser
offline. The corrected fixture confirmed the browser was online before
running all 20 cases. The network and approval checks remained enabled.

Type checking, eight targeted service and backup tests and three Android
header tests also passed. The physical phone, deployed QA service,
extension listing and pilot settings were unchanged by these runs.

#### Removal while Personal stays locked

**December 22, 2026 UTC. Tasks 3.9 and 3.12.** The local account
candidate initially returned HTTP 200 to the next registration check
after the desktop removed a Personal grant. The phone had signed in
again and verified its account without opening Personal. Its new session
held only the registration binding. Removing the grant now ends sessions
bound to the precise registration in the deleted record as well as
sessions bound to that Personal device. The account registration remains
available for fresh verification.

Each of the three cases below passed in local Chromium with openWallet
absent and again with its adapter unreachable. Each used two simulated
phones with separate keys, an independent desktop and a disposable vault.
The tests advanced the phone clock to the next 15-second check. The
affected phone received HTTP 401, returned to sign-in, hid verification
and cleared the account name, device list and pairing code.

| Action | Result |
|---|---|
| The desktop removed Personal access after a fresh sign-in and account verification | The other phone could still reverify with HTTP 200. After signing back in, the affected phone could verify its account again. Device unlock required a new grant. |
| A verified phone removed the other registration with an approved but unused Personal grant | The removing phone stayed locked and signed in. Only its registration remained. The other phone offered registration on its next sign-in. |
| A verified phone removed the requester after desktop review but before approval | The desktop received HTTP 403 when it tried to approve. The review closed, clearing the passphrase, checkbox and label. No grant was issued. |

In all six cases the desktop retained access. The affected phone reopened
the same login with its passphrase. The encrypted vault key record and
the sole revision 1 login matched their original digests. No registration,
item or account values are recorded here.

All 40 selected browser checks passed, including these six cases. All
eight additional [rollback checks](#account-device-approval-across-rollback)
passed against the service at `ef0159c`. Type checking passed. The Node
suite passed 154 tests and skipped the opt-in SSH session case. This
evidence covers the local service and simulated phones. The hosted
candidate and physical Android tests remain outstanding.

#### Account verification when My vaults locks

**December 22, 2026 UTC. Tasks 3.8 and 3.12.** Six local Chromium
tests passed with disposable vaults, a simulated Android bridge and an
independent desktop. The tests used a controlled browser clock. They did
not change the hosted service or exercise a physical fingerprint sensor.

Four tests covered both manual and five-minute idle locking after each
way of opening Personal. Each ran with openWallet absent and again with
its adapter unreachable.

| Access before locking | Result on returning to My vaults |
|---|---|
| Verified account, passphrase only | Personal stayed locked with no device unlock option. The passphrase still opened the same login. |
| Verified account and approved Personal access | The phone rechecked account and Personal access. Selecting Personal and explicitly confirming again completed a fresh unlock. |

Each lock cleared the passphrase field, item list and revealed fields,
returned focus to Personal, kept **Device verified** green and resumed
the 15-second countdown. The independent desktop saw the same Personal
permissions and last-use record across the lock and poll. The encrypted
vault key record and sole login at revision 1 were unchanged.

Two further tests delayed a successful response until the other check
returned HTTP 503 with the wallet adapter unreachable. Before the fix,
a late Personal response restored the device unlock button after account
verification failed. The vault stayed locked. The client now discards
that pending response. In both response orders the error stayed visible,
device unlock stayed hidden and the delayed response scheduled no poll.
**Check registration** followed by **Verify device** restored the option.
Only a separate unlock opened the original login.

The wider run passed 65 selected Chromium checks, including these six,
and eight separate rollback checks against the pinned service at
`ef0159c`. The Node suite passed 154 tests with the optional SSH test
skipped. Type checking and all three Android header tests passed. The
physical Samsung and hosted account-level flow still need verification.

#### Android WebView account and Personal checks

**December 22, 2026 UTC. Tasks 2.9, 3.8, 3.9 and 3.12.** All six
local cases passed across two runs on an Android 14 emulator with WebView
113.0.5672.136, Windows Node 24.21.0 and the development tree based on
`64f71ba`. The tests used the current vault service over loopback HTTPS
and separate browser sessions. Auth Tab callbacks, phone keys and user
verification were simulated. Each case ran with openWallet absent and
with an unreachable adapter.

| Case | Verified behavior in both wallet states |
|---|---|
| Account and Personal | Registration left Personal locked, with no passphrase field and zero grants. Explicit approval added one grant eligible only on the phone. Locking and verifying again after reload left last use empty. A separate unlock set last use and opened revision 1. Removing the phone from the account ended its session and cleared the grant. The same passphrase opened the unchanged login after sign-in. |
| Another app profile | A WebView with different keys showed the original-app guidance. Failed local signing sent no confirmation. Checking registration left Personal locked. The original client retained its one account registration and could still open revision 1. |
| Earlier vault-only approval | The first approval check found no grant. After desktop approval, one check registered the phone while locked. A separate unlock updated last use. Removal, re-enrollment and continued access from a second phone all passed. |

The first run on a Windows network path stopped before setup because the
local certificate script could not run there. The fixture now uses its
existing OpenSSL path on Windows shares. An early run timed out waiting for approval
status. Touch instrumentation then identified missed unlock taps. The helper waits for
a stable, unobscured center, sends one touch and checks for a trusted
touch and click on the target. It does not retry the tap.

The emulator runner verified removal of each temporary app and loopback
mapping. The dedicated bridge was stopped and the disposable Android
virtual device deleted. Host policy retained the temporary emulator
configuration and compiler cache. No hosted vault was used.
The 26 selected Chromium regressions passed. Type checking passed and
the Node run passed 153 tests with the opt-in SSH case skipped. Signed
phone, hardware and hosted release qualification remain separate.

#### Android device qualification and locked verification

- Android Vault QA version 5 built with the private diagnostic. App and library release lint reported no issues. The signing certificate and permissions match version 4.
- Local report tests covered completion, partial hardware support and cleanup. The trusted-device server suite rejected proof replay, session substitution and verification proofs presented to unlock.
- Simulated Android clients with openWallet absent and unreachable verified while locked. Tests covered cancellation, refusal to release keys, rechecks, connectivity loss, recovery without automatic unlock and a separate successful unlock.
- On the Samsung running the signed version 6 app, the tester saw the red retry step on unintended authentication during Test Cancel, the qualification result and five pulses. The phone exposed **Device qualified** on return. Qualification requires the cleanup check. No report was shared.
- The tester confirmed fingerprint verification, the manual countdown reset and cancellation of an unlock. A read-only inspection found **Device verified** and **Locked** together through two automatic countdown resets. The service recorded verification without an unlock. A separate device unlock then opened the existing login. The audit recorded one uncompleted challenge followed by completed unlocks for the same registration.
- Airplane mode with Wi-Fi off left Personal locked, removed the device unlock action and showed **Not verified** and **Can’t reach openPass**. The tester saw the help popup. Its contents were not independently read on hardware. After a workstation reboot the tester repeated the offline cycle and saw the prompt to verify on reconnect. A fresh confirmation restored the countdown while locked. One registered device and one login at revision 1 remained.
- Version 6 dropped the verification indicator on manual lock. Version 7 separates these states. On code `f35e878b1a96b6234e66d151cb367d56a9dba61d`, the existing manual and idle lock tests reproduced the issue with the previous runtime and the new expectations. The corrected runtime passed 35 local Chromium tests with simulated Android hardware and 2 server acceptance tests. Coverage includes a five-minute idle lock with session renewal, a manual lock, clearing protected fields, a new authorization check, scheduled polling while locked, denial followed by a delayed pre-lock success, a fresh authenticated unlock, connectivity loss, expiry and sign-out. The standalone cases cover both absent and unreachable openWallet. Typechecking, release build, app and library lint, APK alignment and signing identity checks passed.
- The isolated QA image matched all 139 runtime files. The health check and 14 HTTPS checks passed, including the web module hashes, app link, return route and unauthenticated session denial. The version 7 in-place Samsung install retained the original install metadata. The installed APK hash matched the signed package and Android verified the return link. Before and after checks matched the same storage, vault, registration and single login at revision 1.
- The Android workflow candidate at `93ef5feea8f97c27f37078b0c51b8814dfc7f60c` adds two checks for task 3.11. The extracted Java check passed locally on Linux with JDK 17 and on Windows with JDK 21, both targeting Java 11. It covered incorrect authentication during Test Cancel, retries, partial results, cleanup before qualification and a single return highlight.
- The packaged activity check passed locally on the unsigned version 7 vault APK using Linux Android Build Tools 35.0.0 and the installed SDK analyzer libraries. The Windows SDK also confirmed the private activity in both the signed and unsigned APKs. The check refused six altered manifests covering an exported activity, missing export declaration, missing or duplicate activity, intent filter and activity alias. These checks used the existing APKs and did not exercise new phone prompts or run on GitHub.
- Local follow-up on `fe175418edb13c747db4c967b963f679cf048f81` for A03. After approval by another unlocked browser, the locked phone now offers **Verify device** immediately. Registration alone leaves the bar unverified. A fresh sign-in that verifies without unlocking now ends on device removal. Previously the next device check failed while the signed-in session remained usable.
- The local server and Chromium suite passed 39 checks with simulated phone hardware, including both absent and unreachable openWallet. The next scheduled check after removal returned HTTP 401. The phone returned to sign-in with no visible items. After signing back in, it had no device unlock option. The other browser kept its session and could reopen the saved login. Verification alone could neither authorize a vault unlock nor update the last-unlock time.
- All 28 local Chromium sign-out and session checks passed. The same source passed typechecking, 26 workflow checks and the synthetic loopback exercise. The Linux suite passed 149 tests and skipped the optional SSH test. This follow-up has no hosted or physical-device result.
- On the version 7 source at `f35e878b1a96b6234e66d151cb367d56a9dba61d`, the Windows server test initially could not find OpenSSL. Both server checks passed with the installed OpenSSL 3.5.3 on the test process path. The checks covered enrollment, sign-in return, key access and removal. A verified Personal device gained no offline, operator or agent authority.
#### Samsung QA 7 manual and idle locks

The installed signed QA 7 APK matched the local build byte for byte. The
isolated service served the three lock and verification scripts from
`f35e878b1a96b6234e66d151cb367d56a9dba61d`. These observations apply to
that combination. The tester used the existing Personal vault.

| Action | Physical observation | Result |
| --- | --- | --- |
| Tap the open padlock | The phone showed “Vault locked.”, Personal locked, Device verified and a separate unlock action. Two observations 16 seconds apart showed 9 and 8 seconds until the next check. The New item action was absent. | Manual lock and continued verification passed. |
| Leave Personal visible and idle | The tester reported a green verification bar after five minutes. With the app still foregrounded and the screen awake, the phone showed “Vault locked after inactivity.”, Personal locked, Device verified, a separate unlock action and 2 seconds until the next check. | Idle lock and retained verification passed. |

The tester supplied the five-minute interval. The phone's display timeout was ten
minutes. The next read had no vault labels and the phone subsequently reported an idle display, so
the QA 7 readings alone did not establish continued polling after idle lock.
Neither read measured key erasure, checked the item revision or counted
registrations. See the later QA 9 [idle lock](#samsung-qa-9-idle-lock)
and [authorization loss](#samsung-qa-9-remote-removal-while-locked) checks.

The tester also reported choosing a browser twice during one sign-in.
This run did not establish why the first return failed.

#### Android QA 9 Auth Tab sign-in

Local Android 14 instrumentation used the reserved `vault.invalid` build
and a test-only browser activity. The probe checked the Auth Tab request,
its HTTPS host and finish path. A successful browser result launched once,
redeemed once with the original challenge and returned to locked Personal.
The simulated App Link fallback also returned to locked Personal.
Cancellation, failed or timed-out association checks, the wrong host and
wrong paths submitted no redemption. Host tests rejected invalid fragments
and a return at the five-minute deadline.

An early run exposed a fallback cancellation arriving before the App Link.
The corrected client passed the return tests. On two runs the keyboard
did not appear during a subsequent field test. A retry passed and the
probe now waits for document focus before the keyboard checks. The final
run passed keyboard layout, rotation, manual and background locking, and
sign-out. App and library release lint reported no findings.

The local candidate `f18bd58b77d5228b49921bdaf23411907d6264c2` passed
all 43 trusted-device browser cases on Windows using Node 24.21.0,
Playwright 1.65.2 and Chromium 159.0.8154.6. All 383 tracked files in the
test export matched the commit. TypeScript passed. The Node suite passed
148 tests and skipped the Linux Git signing and SSH session checks.

Two new cases used a loopback provider, the openPass callback and a
simulated phone. One ran without openWallet and one with an unreachable
wallet. The phone used the HTTPS finish redirect directly. A separate web
profile approved enrollment and read the server inventory.

- Advancing the browser clock by 301 seconds locked Personal and cleared
  the item and protected fields. The next scheduled check succeeded while
  Personal stayed locked and verification stayed green. The registration
  and last-unlock time were unchanged.
- An initial test incorrectly expected green after cancelling a new unlock.
  Cancellation showed **Verification incomplete**. The corrected test
  confirmed that the vault stayed locked, no completion was sent and the
  last-unlock time did not advance. Retrying with fresh authentication
  opened the original password at revision 1. Only the last-use time
  changed in the inventory.
- After a manual lock the web owner removed the simulated phone. Its next
  check returned HTTP 401. After sign-in the phone had no registration or
  device unlock action. The web owner kept access.

The emulator supplied synthetic results. The [Samsung QA 9 sign-in](#samsung-qa-9-keycloak-return)
covers the installed app and real provider. The QA 7 lock observations
above do not qualify this client.

#### One sign-in during Android browser return

On December 18 the local QA 9 test held the server exchange open after
the browser returned. Activating **Sign in** again started a second native
request. This reproduced a way to trigger a second prompt. The cause of
the earlier Samsung report is still unknown.

At `337cf334db6eb982b7b40cd6f9fda0447351c8d1`, the sign-in control
remained disabled through the exchange. A second activation started no
additional request. A service failure, an expired return and a cancelled
prompt each restored the action for an explicit retry. All 44 Chromium
trusted-device checks passed using a simulated phone. Five separate
standalone checks passed without the Android bridge, including recovery
with openWallet absent and unreachable, accessibility, unsupported wallet
lookup and provider session renewal and revocation.

The first Android 14 emulator run ended when Android stopped the app
after a system font provider failure. The unchanged rerun passed. The
WebView received a second touch while the exchange was pending. The probe
counted one browser launch, one redemption and a locked return. The App
Link fallback, keyboard, rotation, manual lock, background lock and
sign-out also passed. The probe used a test activity and local responses.
Both test packages and the disposable emulator were removed.

At the time of this probe, the QA association file and hosted device
controls matched QA 7. The busy state comes from the service. The
[Samsung QA 9 sign-in](#samsung-qa-9-keycloak-return) used the updated
page and signed app. The physical run did not test repeated taps.

#### Android QA 9 service compatibility

On December 18 the unsigned QA 9 release build passed both lint checks
and APK alignment. The package, permissions and HTTPS return route matched
Samsung QA 7. The compiled app used the isolated host. Backup and cleartext
traffic remained disabled. The association file matched the installed
signing certificate. The phone still ran QA 7.

The hosted HTML and three scripts matched `f35e878b1a96b6234e66d151cb367d56a9dba61d`
byte for byte. Public page checks cannot identify the running server code.
The following comparison used disposable local services and a simulated
phone. Each run used the same seven tests from
`337cf334db6eb982b7b40cd6f9fda0447351c8d1`.

| Local fixture | Passed | Observation |
| --- | --- | --- |
| Earlier service and page with just the repeat-tap guard | 3/7 | A second tap started no extra sign-in. The registration indicator did not appear after approval. Removing the verified, locked phone left its session active. |
| Earlier service with all four QA 9 page files | 5/7 | The registration indicator appeared. Both removal checks still failed. |
| Matching QA 9 page and service | 7/7 | Removing a verified, locked phone retired its session. The next check returned HTTP 401. The Auth Tab return, idle verification, fresh unlock and renewal checks also passed. |

The repeat-tap test ran once per fixture. The other three tests ran with
openWallet absent and again with it unreachable. All 267 source, test and
package files in the matched fixture were checked against the candidate.

For isolated QA, use the matching service and page together. The two
server files are already in the pinned code revision. This comparison
required no schema or Keycloak changes. The [Samsung QA 9 sign-in](#samsung-qa-9-keycloak-return)
followed this local comparison. Hosted removal remains open.

#### Returning to an enrolled phone after upgrading to Auth Tab

On December 18 the simulated Android phone used the **Work** sign-in
provider and the previous **Continue in openPass** flow to enroll.
The local rehearsal started the QA 7 service at
`f35e878b1a96b6234e66d151cb367d56a9dba61d`, stopped it and started
the QA 9 service at `337cf334db6eb982b7b40cd6f9fda0447351c8d1` on
the same disposable SQLite database. All 137 source files in each
service matched Git. The phone retained its simulated keys. The origin,
issuer and account binding stayed the same.

The first rehearsal timed out because the test helper watched the primary
callback. Selecting the configured provider's exact callback fixed the
test. Both the upgrade and a separate rollback rehearsal passed with
openWallet absent and with the enrolled lookup unreachable.

| Step | Observed result in both modes |
| --- | --- |
| Restart on QA 9 | The original phone and web sessions returned HTTP 401. The vault row, encrypted revision 1 and single enrollment matched their previous values. |
| Return through Auth Tab | One redemption returned the phone to locked Personal. The separate browser had no vault session. Device verification left the vault locked and all three rows unchanged. |
| Cancel, then unlock | Cancelling sent no unlock completion and left the rows unchanged. A fresh unlock showed the original password and only revision 1. Only the device's last-use time advanced. Manual lock kept verification green. |
| Restart the earlier service in the rollback rehearsal | The previous session ended. A fresh Auth Tab sign-in and device unlock still worked. The owner independently opened the same login with the original passphrase. The device remained enrolled. |

The regression at `9c88360d2008cd952d90b031b6c0e2f134c793db` uses the same candidate
service before and after restart. It runs in
`node --test tests/browser/trusted-devices.mjs`. All 46 cases passed
locally with Chromium on Windows and TypeScript passed. The cross-version
rehearsals additionally compared stored rows in the disposable database.
They do not qualify an APK update, a physical prompt or a real Keycloak
return. The earlier service still has the removal limitation described
in the [service comparison](#android-qa-9-service-compatibility).

#### Android sign-in notices and explicit retry

On December 18 the first browser regression reproduced a single
cancellation or expiry message for different native outcomes. The
local code at `71f4443d389f0f9d6e45c66462e52db73253fe88` distinguishes closing the
browser, link verification failure, a verification timeout, a rejected
return, browser launch failure and expiry. An earlier client without
a reason code still receives the general retry notice.

- All 47 Chromium trusted-device tests passed without skips. The new
  test checked the notices, including a silent browser reaching the
  five-minute deadline. The sign-in control became available again.
  No failed return started a redemption or opened Personal.
- The Android 14 probe initially stopped at the mismatched App Link
  check. A diagnostic retry passed without a product change. Waiting
  for document focus before the first tap then stalled at startup.
  The final probe waits for a visible page and uses Android touch
  events on **Sign in**. Two consecutive runs passed. The cause of
  the first failure remains unconfirmed.
- The probe exercised cancellation in both flows, failed and timed-out
  link verification, an unknown result and rejected redirect targets.
  It checked the notice, the available retry action and zero automatic
  launches or redemptions after each failure. A valid Auth Tab return
  still redeemed once after two taps. Both success paths ended locked.
- TypeScript, Java 17 return checks, both Android release lint reports
  and the unsigned isolated-host build passed. The package retained
  the QA 7 permissions. Test apps and the disposable emulator were removed.

These checks used a test activity and disposable browser profiles.
The signed phone still needs the cancellation and explicit retry checks.

#### Personal under an active Family

**December 22, 2026 UTC. Task 2.5 and the membership portion of
organization custody tasks 2.2 and 4.1.** The previous Android home
screen listed an accepted Family below Personal. The service returned
the current family ID but the Personal controls had no Family heading.
The local candidate now labels the existing controls in place, with a
privacy notice. A sample row never supplies that label.

In Chromium 159, an organizer invited the owner of a disposable vault
through the Family page. A separate desktop accepted the invitation
while a simulated Android client stayed verified. The test used the
running service's directory and two synthetic identities. It passed
with openWallet absent and again with its adapter unreachable.

| Check | Local result |
|---|---|
| Invitation pending | The owner could select Personal independently. |
| Invitation accepted | The phone displayed one Personal control under the named Family and kept the unrelated shared vault separate. The organizer's own vault lookup returned no vault and the organizer had no shared grant. |
| Navigate and resize | Enter selected Personal. The directory fit 320, 384 and 768 CSS pixels with a 64-character family ID. A separate automated accessibility scan of the 360-pixel view with a short name reported no violations on the checked WCAG rules. |
| Organizer removed the member | On return Personal stood alone. The session stayed verified and locked. The desktop saw unchanged Personal grants. A separate device unlock reopened the original login. The vault key record and encrypted revision 1 matched the original digests. |
| Directory failure, retry and sign-out | Chromium 159 and Firefox 159 kept Personal available on a failed lookup, preserved keyboard focus when the delayed retry arrived and cleared the Family name and control associations on sign-out. |

All 31 selected browser tests passed. These comprised 16 Android bridge
cases, two Pixel 7 emulation cases, six home and picker cases in each
browser and one Chromium organizer accessibility case. Type checking and
three header tests passed. The Node suite passed 154 tests, including
membership and sponsorship, and skipped the optional SSH test.

The grant in the directory check was independently shared. The separate
[Family custody checks](../add-organization-vault-custody/family-acceptance.md)
covered Family-owned logins, departure, key rotation and sponsorship.
Physical client qualification remains separate.

#### Household recovery with a configured approver

**December 22, 2026 UTC. Organization custody task 2.2.** Three synthetic
accounts used the local HTTPS service in separate Chromium sessions. The
Personal owner joined a Family and requested recovery. The Family organizer
and the configured household approver were different people.

| Action | Observed result |
|---|---|
| Attempt approval without authority | The organizer saw no pending request. Both organizer approval and self-approval returned HTTP 403. The owner could not retrieve recovery material before approval. |
| Approve as the designated reviewer | Approval succeeded. Both other accounts still received HTTP 403 for recovery material and neither saw the owner's vault. |
| Submit an incorrect kit after approval | The client rejected it and cleared the input. The stored key record and encrypted login were unchanged. |
| Use the owner's kit and a new passphrase | The service recorded one completion after two releases to the owner. The approval could no longer retrieve material. The kit was consumed and the previous Personal device grant retired. |
| Reopen Personal | The old passphrase failed. The new one restored the same password at revision 1. The key wrap changed and the encrypted item digest stayed identical. |

All six selected cases in `tests/browser/trusted-devices.mjs` passed.
The household recovery, Personal recovery during unlock and Family directory
flows each ran with openWallet absent and with its adapter unreachable.
The Android bridge was simulated. No phone, hosted QA vault or live pilot
participated.

#### My vaults and first Personal creation

**Android QA 10 candidate, task 2.5.** Nine local Chromium checks passed
with disposable data and a simulated Android account bridge. My vaults
kept the unlock form hidden until Personal was selected. Returning to the
list cleared the passphrase. Locking returned to the list. Account device
verification remained available on the home screen at 320, 384 and 768
CSS pixels. The isolated preview displayed one Family row, grouped
companies and organizations separately and gave samples no actions. A
family membership replaced the sample. A directory failure offered Retry
and showed no sample memberships. Three local header tests passed. The
packaged page and assets matched the tested files.

**Physical Samsung directory passed on Test 3.9, QA 10 (task 2.5).** The
owner saw the unlock form only after selecting Personal and returned to
My vaults. On return, Android showed Personal locked, Family, Company A
under Companies and Organization B under Organizations. The three sample
rows were marked Sample. No passphrase field or unlock form was visible.
The five hosted page assets matched the tested build. A read-only check
confirmed that the encrypted vault and its single login at revision 1
were unchanged. The separate [account registration check](#android-account-registration-and-personal-permissions)
below distinguishes the primary and cloned Android profiles.

**December 21, 2026. Tasks 2.5 and 3.9.** The final Chromium run passed
all 12 selected mobile, session, home and picker cases with disposable
accounts. The 320-pixel touch test opened setup from Add vault, cancelled
and confirmed that the passphrase cleared, then created Personal from the
empty state. The same checks covered independent eye buttons, a visible
inline mismatch warning, correction and exact confirmation on submit.

With setup open in two sessions, only the first session wrote a vault.
The stale form refused the second write. The original passphrase still
opened the vault. The returning owner saw Personal locked, Already added
in Add vault, and four non-interactive previews. Choosing a shared
membership opened the exact locked destination. Sign-out cleared the
directory. Earlier evidence describing Add vault as disabled applies
only to earlier builds.

The full Chromium keyboard and accessibility workflow passed in the
isolated browser container after two local page-load timeouts. The test
used its original assertions and deadlines.

**Isolated Samsung QA deployment.** The four UI assets served over HTTPS
matched the tested image byte for byte. The deployment and persistent
volume claim retained their identities. A read-only comparison confirmed
one unchanged vault identifier and encrypted key record with zero item
revisions before and after rollout. A request without a session was
rejected with HTTP 401. The installed Test 3.9 APK still matched the
signed build. No existing vault was reset for first-use testing.

**Physical Samsung follow-up, December 21, 2026.** The owner confirmed
My vaults, Personal marked Already added in Add vault, and a working
passphrase eye button. The connected Samsung had Test 3.9 in the
foreground. Its installed APK matched the signed 0.1.0-qa.9 artifact.
The four served UI assets still matched. A read-only check found the
same single vault identifier and encrypted key record, with zero item
revisions. No screen contents or passphrases were collected.

**Local mismatch rehearsal.** A separate 360-pixel Chromium touch
fixture used the same UI assets and a disposable account. With Current
vault passphrase empty, the repeat field stayed neutral for a matching
prefix, showed a red outline and text at the first differing character,
and cleared both when that character was deleted. Locking cleared all
three fields. The original passphrase reopened the vault. No vault write
occurred during the check.

**Samsung passphrase mismatch, December 21, 2026. Passed.** The owner
observed a red outline on the repeat field as soon as the first
mismatched character was typed. Deleting that character cleared the
outline. The owner then locked Personal without saving. A read-only
device check confirmed the signed Test 3.9 build in the foreground,
Personal locked and the device still unregistered. The isolated service
retained the same vault identifier and encrypted key record, with zero
item revisions and zero passphrase rotation entries in the audit.
This covers live mismatch feedback and safe exit. Device enrollment,
removal during unlock and recovery remain separate checks.

#### Samsung Test 3.9 login before enrollment

**December 21, 2026. Task 3.9. Save and reopen passed.** The owner
saved the synthetic login, reopened it and confirmed the password was
present. Read-only device checks confirmed the signed Test 3.9 build
in the foreground with Personal unlocked, the expected synthetic title
visible and the device unregistered. The isolated store contained one
item, exactly one revision at version 1 with an encrypted envelope,
and zero trusted-device registrations. The vault identifier and
encrypted key record matched the pre-save baseline. Password presence
was owner-confirmed. No password was collected in this evidence.

Use revision 1 as the reference for the enrollment and unlock checks.
Enrollment and device unlock remain unverified on this installation.

#### Samsung Test 3.9 first sign-in

**December 21, 2026. Task 3.9, A03.1.** The owner saw the version in
the header and **Create your personal vault** after signing in again.
The Samsung ran Test 3.9 (version 0.1.0-qa.9) in the foreground. Its
installed APK matched the isolated test build byte for byte by SHA-256.
The existing Android vault app remained installed under a separate
package.

The local package checker based on code `ef0159c` verified the signed
APK using `--isolated-qa` with the expected package and host. It passed
signature, alignment, private Key Check, backup and transfer policy
checks. It rejected the same APK in standard mode and with the wrong
host. Android reported the test host as verified for Test 3.9. The
original vault app did not list that host. These checks cover the
compiled rules and link association. Physical transfer remains open.

Eleven local tests passed, covering the isolated package and sign-in
return filter, backup exclusions and version header.

The isolated service recorded a successful Android callback and one
successful redemption. The session, vault and recovery request lookups
all returned HTTP 200. The only HTTP 400 during that return was for the
page icon. No vault write occurred during sign-in.

The owner then created the disposable personal vault and saw **New
item**. Test 3.9 was in the foreground on the Samsung. The isolated
service returned HTTP 201 for vault creation and HTTP 200 for both
the subsequent vault and item list reads. This confirms creation.
Device enrollment, removal during unlock and recovery still need
separate observations on this build.

**Local follow-up only.** In Chromium at 320 CSS pixels, the repeat
field flagged the first differing character and extra characters during
creation, passphrase changes and recovery. A matching prefix cleared
the warning. Submitting an incomplete match produced zero vault writes.
A complete match created one vault. The two eye buttons worked
independently with touch and keyboard. The input kept its caret on tap
and hid the text again on page hide and submission. The physical
Samsung creation above preceded these controls.

#### Android version header and account menu

**December 21, 2026. Tasks 2.5 and 3.9. Local candidate based on
`ef0159c`.** The version header rendered from the signed Test 3.9 APK
matched the paired page after line ending normalization. With enlarged
text, the account menu could open beyond the left edge when the account
button wrapped. The browser regression reproduced this at 360 CSS pixels
with 20-pixel text. At double text size the menu could also extend below
a short screen.

The local stylesheet keeps wrapped actions on the right and reserves
space for both header rows. Chromium 159 on Linux and Windows showed no
clipping in the header layout checks at 100%, 125%, 150% and 200% text
size. The Linux browser test opened the menu at seven width and text
size combinations. On a 360 by 575 viewport at 200%, keyboard navigation
reached Vaults, Offline Mode, Account and Sign out in order.

Fifteen selected Chromium tests passed on Linux using disposable vaults
and simulated Android devices. They covered sign-in return and retry,
approval feedback, verification, lock controls, device removal and
recovery. Recovery after losing the only phone preserved the login at
revision 1 after explicit re-enrollment, both with openWallet absent and
with lookup unreachable. Type checking and the eleven package, policy
and header unit tests passed. The corrected layout still needs hosted
and physical acceptance.

#### Trusted-device regression on the header candidate

**December 21, 2026. Tasks 2.9, 3.8, 3.9 and 5.2.** Local code
`64f71ba159ce603f822c52fd6d9aa5ba0291a292`. The complete
`tests/browser/trusted-devices.mjs` suite passed 84 of 84 cases with
zero skips in a disposable Linux container. The run used Node 24.24.0,
Playwright 1.65.2 and Chromium 159.0.8154.6 with read-only source mounts,
a temporary writable profile and loopback test services. The default
suite simulates Android. It does not opt in to the WebView emulator or
desktop launcher tests.

Two earlier runs on the Linux host passed 81 and 83 cases respectively.
The three failures in the first run involved account switching, an SSO
binding change and backup restoration. All three passed in isolation.
The second run timed out waiting for the saved login after enabling
offline access, before switching accounts. All six offline account-change
cases passed when repeated separately. The cause remains unconfirmed.
A container run without networking was stopped because Chromium reported
the browser offline and the app hid the approval action. The passing run
used standard container networking and unchanged test timeouts.

Separately, 29 service and security checks passed. These covered QA
session renewal, device isolation, provider binding, suspension, recovery,
backup, directory access, wallet lookup and broker authorization. The
default package check also accepted a previously built unsigned standard
QA 9 APK. This was a compatibility check on an existing artifact.

#### Samsung QA 9 Keycloak return

**December 18, 2026 (Pacific). Task 3.11. Direct return passed.** The
signed Samsung app was updated in place from QA 7 to QA 9. The installed
APK matched the signed build. Android verified the HTTPS association.
The isolated service and all four updated web files matched
[the QA 9 code](https://github.com/opensoft/openPass-code/commit/71f4443d389f0f9d6e45c66462e52db73253fe88).

- Chrome first-run setup offered a Google account before Keycloak. The
  earlier browser attempt exceeded the five-minute sign-in window. Its
  outcome and what started the later attempt were not established.
- On the successful attempt, Android activity events showed one Chrome
  tab followed by the vault activity. The tester reported a direct return
  without another sign-in. The app showed **Personal** locked, with
  **Verify device** and **Unlock with this device** available separately.
- A read-only comparison with the deployment receipt found the same
  database, one vault, two device records and one login at revision 1.
  Aggregate counts do not establish individual registration identity.

#### Samsung QA 9 verification while locked

**December 18, 2026 (Pacific). Task 3.11. Verification passed.** The
tester tapped **Verify device**, confirmed with a fingerprint and saw the
green **Device verified** bar while Personal stayed locked.

- The isolated service recorded one successful verification challenge
  and one successful confirmation for the same existing registration.
  Both returned HTTP 200. No device unlock request or completion was
  recorded between sign-in and the final audit check.
- On the signed QA 9 phone, **Device verified**, **Locked**, **Reverify**
  and **Unlock with this device** appeared together. During two automatic
  countdown resets the sampled values were 1s, 9s, 5s, 14s and 10s.
  Personal was locked at every sample. Successful periodic checks do
  not produce separate audit entries.
- Read-only checks found two registrations. Neither had an enrollment or
  last-unlock time since sign-in. The single login remained at revision 1.

**Manual Reverify passed on the same Samsung.** The tester tapped
**Reverify** and saw the countdown restart at 15 seconds without a new
fingerprint prompt. The bar stayed green and Personal stayed locked.

- Four subsequent phone readings showed **Device verified**, **Locked**
  and **Unlock with this device** together. The countdown read 12s, 7s,
  2s and 13s, spanning another automatic refresh.
- Manual and scheduled refreshes use the same authorization check. A
  successful check has no separate audit entry, so the tester supplied
  the timing of the tap. The audit still showed only the original
  verification challenge and confirmation, with no unlock request or
  completion. Both registrations remained and neither last-unlock time
  advanced. The single login stayed at revision 1.

#### Samsung QA 9 unlock cancellation

**December 18, 2026 (Pacific). Task 3.11. Cancellation passed.** The
tester tapped **Cancel** on the Samsung authentication prompt and
reported a red bar. A read-only check of the signed QA 9 app showed
**Not verified**, **Verification incomplete** and **Locked**. Personal
still offered an enabled **Unlock with this device** button. **New item**
was absent.

The isolated service recorded a successful device verification before
the unlock attempt. It then issued one unlock challenge for the same
registration and recorded no completed unlock. Neither registration's
last-unlock time advanced. Both registrations remained and the single
login stayed at revision 1.

#### Samsung QA 9 fingerprint retry

**December 18, 2026 (Pacific). Task 3.11. Retry passed.** The tester
reported using a fingerprint on the retry, seeing the green bar and
confirming the saved test password still matched. The password was
not collected. A read-only check of the signed Samsung app showed
**Device verified**, **Unlocked**, **New item**, the synthetic login
and an active server-check countdown.

The isolated service recorded two unlock challenges for the same
existing registration across cancellation and retry. Only the retry
completed. The service then returned the item list successfully. Both
registrations remained, no new registration appeared and only the
retrying device's last-unlock time advanced. The sole item still had
exactly one revision, version 1.

#### Samsung QA 9 manual lock

**December 18, 2026 (Pacific). Task 3.11. Manual lock passed.** After
the fingerprint retry the tester locked Personal and watched for 30
seconds. The tester reported a green verification bar, countdown resets
and no new fingerprint prompt.

- Eight read-only observations over a further 34 seconds showed
  **Device verified**, **Locked** and **Unlock with this device** together.
  The countdown reset twice. Neither the test item nor **New item**
  appeared in the sampled labels.
- The isolated service recorded no further verification or unlock
  challenges or completions after the retry. The registration's last
  unlock still matched that retry. Both registrations remained and the
  only login still had exactly one revision, version 1.

#### Samsung QA 9 idle lock

**December 18, 2026 (Pacific). Task 3.11. Idle lock passed.** The tester
reported a five-minute lock with the green verification bar still visible
and confirmed reopening Personal afterward. The service recorded that
unlock. The observer then followed the second session through its idle
timeout without touching the screen.

- With the signed app in the foreground, Personal changed from **Unlocked**
  to **Locked** about five minutes after the recorded unlock. The phone
  showed **Vault locked after inactivity.** The test login and **New item**
  disappeared. **Unlock with this device** became available.
- Nine locked readings over 37 seconds showed **Device verified** and a
  running countdown. The countdown reset twice while Personal stayed locked.
- Read-only checks before and after the timeout found the same last-unlock
  time on the registration. No new verification challenge or unlock was
  recorded during the observation. Both registrations remained and the only
  login was still at revision 1.

These phone checks cover the visible lock state and service metadata.
They do not measure key erasure in memory.

#### Samsung QA 9 fresh sign-in after browser setup

**December 18, 2026 (Pacific). Task 3.11. Fresh sign-in passed.** The
tester signed out and signed in again after Chrome setup. The tester
reported a direct return to locked Personal without a Google account
prompt, a browser choice or a second sign-in.

- Android activity events for this attempt showed one Chrome Custom Tab
  creation followed by the openPass vault activity resuming. There was
  no second tab launch, browser chooser or first-run activity in the
  observed sequence.
- The signed phone displayed **Locked**, **Device registered** and
  **Not verified**. **Verify device** and **Unlock with this device**
  were separate actions. The synthetic login and **New item** were absent
  from the sampled labels.
- The isolated service showed no new device challenge or completed unlock
  since the idle check. The last-unlock time was unchanged. Both device
  registrations remained and the single login was still at revision 1.

#### Samsung QA 9 remote removal while locked

**December 19, 2026 (Pacific). Tasks 3.9 and 3.11. Remote removal passed.**
The installed Samsung app matched the signed QA 9 package. Before removal,
Personal was locked with **Device verified**, a running countdown and
**Unlock with this device**. The isolated service had two registrations
and one saved login at revision 1.

- The owner removed the Samsung from the computer. The service recorded
  one successful removal for the same registration that had completed
  the verification challenge and the earlier device unlock.
- The foreground phone showed **Open your vault** and **Sign in**. The
  green verification status, countdown, device unlock action, saved login
  and **New item** were absent. The owner reported continued access on
  the computer.
- A read-only check found only the pre-existing Motorola registration.
  The vault still held one login with a single revision, version 1.
  No device unlock completed between verification and the follow-up check.

This completes task 3.11 across the signed Samsung builds. Verification
and locking preserved the enrollment until the owner explicitly removed it.
The phone observation establishes the return to sign-in. The response
code and exact delay below come from the simulations.

#### Samsung QA 9 sign-in after remote removal

**December 19, 2026 (Pacific). Task 3.9. Fresh sign-in passed.** The
owner signed back in on the removed Samsung. The installed package still
matched the signed QA 9 build.

- The phone showed **Locked**, **Device not registered** and **Not verified**.
  The **Vault passphrase** field and **Unlock** button were available.
  The device unlock action, countdown, login and **New item** were absent.
- The isolated service still had only the Motorola registration. The
  removed registration remained absent and the audit showed no new
  device verification or device unlock after removal. The only saved
  login remained at revision 1.

Sign-in did not restore device trust.

#### Samsung QA 9 passphrase access after remote removal

**December 19, 2026 (Pacific). Task 3.9. Passphrase fallback passed.**
The owner unlocked Personal with the existing vault passphrase and
confirmed that the synthetic login's password still matched.

- The signed QA 9 app showed **Unlocked**, **Device not registered** and
  **Not verified** together. The test login and **New item** were visible.
- A read-only check of the isolated service matched the removal to the
  Samsung's earlier verification and unlock. That registration remained
  absent. Only the pre-existing Motorola registration remained.
- The audit showed successful reads of collections and items after
  removal, with no new device approval, verification or device unlock.
  The vault still held one login with exactly one revision, version 1.

Passphrase access preserved the revocation.

#### Samsung QA 9 approval from the computer

**December 19, 2026 (Pacific). Tasks 3.8 and 3.9. Service approval passed.**
The signed Samsung app showed Personal locked and the replacement device
name before the request. Only the Motorola was enrolled. The owner
reported approving the request on the computer and tapping
**Check approval** on the phone.

- The isolated service recorded one enrollment request, proof, review
  and approval for the Samsung. All four succeeded. The request began
  after removal and the owner approved it within three minutes.
- The phone reused its device identifier. The earlier enrollment had
  been removed, as confirmed by the [check after removal](#samsung-qa-9-passphrase-access-after-remote-removal).
  The replacement record had the new name and an enrollment time matching
  the fresh approval. There was one current Samsung enrollment and the
  pre-existing Motorola enrollment. This check did not exercise an old
  session or establish that the phone rotated its keys.
- The replacement had no recorded unlock. The only login still had
  exactly one revision, version 1.
- The phone still displayed **Check approval** with Personal locked on
  repeated readings. Neither **Device registered** nor **Verify device**
  was visible. The service does not log successful device list reads, so
  the audit cannot establish when the phone checked for approval.

Read-only checks at 15:22 and 15:57 UTC found the Samsung asleep.
The removal at 14:28 UTC matched the previous successful unlock. The
new request started at 14:47 UTC and the computer approved it at 14:48
UTC. Only the replacement matched that device identifier. The previous
registration was absent and the Motorola remained enrolled. A later
cancel request returned HTTP 403 with no device reference. The approved
record remained active with no unlock, and the sole login still had
exactly one revision, version 1.

Read-only checks at 17:28, 18:45, 19:24 and 19:30 UTC confirmed one
current enrollment for the Samsung. The service retired and removed
the old registration at 14:28:00. It approved the replacement at
14:48:49. Both operations succeeded. Only the replacement matched the
phone identifier, the old name was absent and the other phone remained
enrolled. The vault still held one item with one retained revision,
version 1. No verification or unlock followed the new approval. The
connected phone was running QA 9 with its display asleep at 19:24.
The [packaged browser checks](#local-standalone-assessment-bundle-for-a15944f)
exercise delayed confirmation separately with a simulated phone.

Read-only checks at 21:13, 21:44 and 22:16 UTC matched the isolated QA 9 workload,
storage and database to the deployment record. The audit linked the
successful retirement and removal to the same phone identifier as the
later proof and approval. The replacement was the only current record
for that phone. The previous label was absent. The vault contained two
device registrations and one item with one retained revision, version 1.
The replacement still had no recorded use or successful verification.
The connected Samsung matched the signed QA 9 APK byte for byte at
21:13. At 22:16 the installed version was still 0.1.0-qa.9. The display was
asleep at all three checks. No screen or unlock result is inferred.

On return, check for **Device registered**. Use **Verify device** with
Personal locked before testing a separate unlock. Reopening the app
cannot establish what the original tap displayed. Keep that immediate
display check and the replacement's first unlock open.

#### Android WebView re-enrollment against the standalone service

**December 19, 2026. Tasks 3.8 and 3.9. Local integration passed.**
Code `5712d80e6c7d3a5a87d357102f2373778126be27` exercised the vault page
in Android 14 WebView 113.0.5672.136 against a disposable HTTPS vault.
The owner used desktop Chromium. The phone keys, local user verification,
Auth Tab callback and second phone were simulated.

Both cases passed with openWallet absent and with lookup unreachable.

- Approval registered the first phone. **Verify device** kept Personal
  locked. The immediate authorization check succeeded without setting
  last use. Only a separate unlock changed last use.
- After sign-out and fresh sign-in, removing the verified phone while
  locked caused HTTP 401 on the next authorization check. Signing in
  again showed only the other phone. The passphrase still worked.
- The owner approved a fresh request from the removed phone. One tap on
  **Check approval** displayed **Device registered** and **Verify device**
  on the existing page. The pairing code cleared and Personal stayed
  locked. The device identifier matched the previous enrollment, with a
  new enrollment time and no recorded use.
- Verification kept the replacement locked and unused. A separate unlock
  updated only its last-use time. Both clients opened the same synthetic
  password and showed exactly one version, revision 1.

Two WebView cases and eight focused Chromium cases passed with no skips.
The runner removed the test package and port mapping after each WebView
case. See `tests/qualification/android-vault/README.md` in the code leg to
repeat the test. Physical Samsung feedback and biometric use of the new
registration remain separate checks.

#### Android approval after signing back in on a removed phone

**December 19, 2026. Tasks 3.8 and 3.9. Local Chromium regression.**
The two-phone scenario in `tests/browser/trusted-devices.mjs` at code
`6f56a470980d26b96f00557b766f6585e3820bf8` used separate browser contexts for the web owner and
both simulated phones. It passed with openWallet absent and with an
enrolled adapter whose lookup was unreachable.

1. Remove a verified, locked phone. The next authorization check
   returned HTTP 401. Signing back in on the same client left the
   other phone as the only registration.
2. Unlock with the existing passphrase, check the original password at
   revision 1 and lock again. Device unlock remained unavailable.
3. Request approval from the computer with a different name. After
   approval, a single **Check approval** tap at 360 × 800 showed
   **Device registered** and **Verify device** in the same document.
   The pairing code cleared. The login stayed hidden.
4. Confirm the replacement used the same device identifier and a later
   enrollment time. Verification kept Personal locked. The owner's
   inventory showed the replacement had never unlocked the vault.
5. Unlock separately. Only the replacement's last-use time changed.
   Both phones opened the original password at revision 1.

TypeScript passed. The full trusted-device browser suite and the
standalone device and backup tests passed locally (56 tests, zero
skipped). To repeat the two focused cases with the locked dependencies
and Chromium installed, run the following from the code leg.

```sh
node --test --test-name-pattern="Android removal after fresh sign-in" tests/browser/trusted-devices.mjs
```

The tests exercised the service and web UI with a simulated Android
bridge. The [physical phone check](#samsung-qa-9-approval-from-the-computer)
still needs a direct observation of the registration screen and first unlock.

#### Check approval in Android WebView

**December 19, 2026. Task 3.8. Local Android 14 emulator.** Code
`aaf9a895bd10baa1bdaae1b2aade724b5df3f966` includes the test in
`tests/qualification/android-vault`. The reserved `vault.invalid` build
ran on WebView 113.0.5672.136 at 1080 × 2400 and 904 × 2316. The approval
step used a separate offline WebView with the vault page, synthetic
device and service responses, and Android touch events.

- With only another phone enrolled, **Check approval** reported no
  approval. Personal stayed locked and device unlock remained hidden.
- After the fixture added the requested phone, one tap read the list
  once, cleared the pairing code and displayed **Device registered**
  and **Not verified**. The page offered **Verify device** and
  **Unlock with this device** separately. No device verification,
  unlock or item read followed the approval.
- Two initial runs were interrupted by a system dialog and a Google
  services process failure. After startup settled, the full lifecycle
  suite passed at both sizes without changing the assertions. The
  runner removed both packages and the disposable emulator was retired.

This covers the WebView controls. The [signed Samsung observation](#samsung-qa-9-approval-from-the-computer)
still requires the phone and a separate local verification and unlock.

#### Browser approval and Android build checks

**December 19, 2026. Tasks 2.9, 3.8 and 3.9.** Local code
`2bf9fe0e201544047c67b7620fed709109dccda9` adds the Firefox and
Edge approval cases to the existing Linux and Windows jobs and checks
the compiled transfer rules after the unsigned Android build. The
workflow triggers, job permissions and timeouts are unchanged. The
[hosted follow-up](#hosted-desktop-and-device-checks-on-3727109) passed
the browser approval and package checks.

| Local owner browser | openWallet absent | Enrolled adapter unreachable |
| --- | --- | --- |
| Windows Edge 159.0.4402.55 | 6/6 | 6/6 |
| Windows Firefox 159.0 | 6/6 | 6/6 |
| Linux Firefox 159.0 | 6/6 | 6/6 |

All 36 cases passed without skips. The separate Chromium client
simulated Android. Each owner browser covered locking during approval,
two owner windows, a changed code, a pending lookup, expiry and phone
cancellation. See the [approval scenarios](#device-approval-from-chromium-edge-and-firefox)
for the expected results. The physical Samsung
[approval check](#samsung-qa-9-approval-from-the-computer) remains separate.

On Windows the unsigned vault release for `vault.invalid` built with
Gradle 8.13 and passed lint. Its APK SHA-256 was
`fb7cfd0cc2bf0108adc3cf9af51acf2e37e78676f018f465ed5dcc9bc9929d0a`.
All three packaging tests passed. The checker verified alignment,
release flags and private Key Check access, followed the manifest
reference to the shortened XML filename and checked both cloud backup
and device transfer. Each of the eight incomplete exclusion cases was
rejected, along with a wrong resource reference and ambiguous variants.

The signed-package command rejected that unsigned build. It accepted
the existing signed QA 9 APK that matched the Samsung installation.
These checks inspect packaged rules. A physical transfer and restore
still require separate evidence.

#### Confirming enrollment after the three-minute deadline

**December 19, 2026. Tasks 3.8 and 3.9, A03.2 and A03.5.** Six local
Windows cases on the [packaged candidate](#local-standalone-assessment-bundle-for-2bf9fe0)
used real service and browser clocks. These checks distinguish the time
to approve a request from the time to confirm an existing enrollment.
Each case used disposable accounts and a simulated Android bridge.

| Action | Result |
| --- | --- |
| Leave the owner's review open in Edge 159 or Firefox 159 | All four cases passed. Expiry closed the review, cleared the form and returned focus to the code field. No approval was sent. A new request succeeded. The first phone stayed locked. |
| Check the approved replacement in Chromium 159 after waiting 181.503 seconds with openWallet absent or 181.508 seconds with it unreachable | One tap on **Check approval** showed the new registration on the same page. The unrelated unanswered request showed an expiry notice, stayed locked and allowed a fresh start. |
| Verify the replacement, then unlock | **Verify device** kept Personal locked and left last use empty. A separate unlock updated only the replacement. Both enrolled phones opened the original password and its single revision, version 1. |

To reproduce the four owner cases, set `OPENPASS_TEST_APPROVAL_REALTIME=1`
and run the [expiry test](#reviewing-an-android-request-on-another-device)
with `OPENPASS_TEST_APPROVAL_BROWSER` set to `msedge` and then `firefox`.
The two phone cases used a supplemental test module on the same
packaged product files. The first rehearsal started the response wait
before the deliberate delay and hit the 7.5-second timeout. Moving
the delay before the response wait kept the original timeout and
assertions. The supplemental module SHA-256 was
`92178620785a71a005fcda4d7944e55b5d9e68cd9eab860e007897b3a9098617`.

The [physical Samsung approval display](#samsung-qa-9-approval-from-the-computer)
and first unlock still need observation. These local tests do not
establish hardware verification or hosted acceptance.

#### Device approval from Chromium, Edge and Firefox

**December 19, 2026. Tasks 2.9 and 3.8, A03.2.** Local code
`a15944f3c474c928433c6a3b91651652529402ea` extends the browser tests only. Each
owner signed in through the standalone web vault on Windows, created a
personal vault, saved a synthetic login and unlocked after a reload.
The requesting phone used a separate Chromium profile with a simulated
Android bridge and Auth Tab return. A second owner window used another
profile of the selected owner browser.

| Approving browser | No openWallet adapter | Unreachable enrolled adapter |
| --- | --- | --- |
| Chromium 159.0.8154.6 | 6/6 | 6/6 |
| Microsoft Edge 159.0.4402.55 | 6/6 | 6/6 |
| Playwright Firefox 159.0 | 6/6 | 6/6 |

The new lock case used Enter on **Lock vault** after the owner entered
the passphrase and ticked the confirmation. The form closed and cleared
the code, passphrase and consent. No approval was submitted. The phone
remained locked with no device unlock option. After reopening Personal,
the owner saw an empty device inventory, reviewed the still-current
request again and approved it once. The phone verified while locked.
A separate unlock showed the same password and only version 1 on both
clients.

The other five cases covered competing owner approvals, a code edit,
a second code entered before the first lookup returned, expiry and
cancellation on the phone. Each browser repeated the
[owner review checks](#reviewing-an-android-request-on-another-device)
with the same inventory and revision assertions. The expiry case used
the simulated browser clock in this matrix.

Run the following from the code leg with the matching browsers installed.
Replace `firefox` with `msedge` or `chromium` for the other owner profiles.

```sh
OPENPASS_TEST_APPROVAL_BROWSER=firefox node --test --test-name-pattern="Trusted device review " tests/browser/trusted-devices.mjs
```

These 36 local cases cover the approving web browser. They do not prove
a signed Android device can complete local verification or establish a
hosted release result.

#### Device approval when the reply is delayed or lost

**December 19, 2026. Task 3.8. Local code `9c7630178953804e6ec276d49e9333c156fb7199`.**
The computer can receive confirmation after the owner approved in time.
The three-minute deadline still applies to submission and the service
still checks the request. A successful reply now confirms approval even
if refreshing Trusted devices fails. When no reply arrives, the owner
is prompted to refresh before starting another request.

The original code at `2bf9fe0` failed all four targeted cases in Chromium
with openWallet absent. It showed expiry for late replies on the computer
and on the phone, and reported failure when the list refresh failed or
the reply was lost. The service had accepted each approval.

| Local acceptance check | Result after the change |
| --- | --- |
| The owner page advanced 172 seconds before submission and 10 seconds after service approval | A reply crossing the deadline confirmed approval. The simulated delay was within the 15-second HTTP timeout. |
| The first device list request after approval returned HTTP 503 | Approval stayed confirmed. Refresh devices showed the new phone. |
| The client lost the successful approval reply | The owner saw an uncertain result. Refresh devices showed the phone without another submission. |
| The owner locked Personal while the reply was in flight | Personal stayed locked. The old review stayed cleared. After explicit unlock the owner could see the new registration. |
| The same phone submitted approval and received a late reply | The phone showed approval and one registration. Locking, verifying and separately unlocking preserved the login. |

On Windows the first four cases passed with Chromium, Edge and Firefox
as the approving browser. Each ran with openWallet absent and unreachable
for 24 passes. Each submitted exactly once. The simulated Android phone
verified while locked and separately unlocked the original login at
revision 1. The two same-phone cases passed in Chromium. Seven local
device and backup checks also passed.

Run `tests/browser/trusted-devices.mjs` with the Node test name pattern
`^Trusted device review with |^Android receives late approval`. Use only
the first alternative for `OPENPASS_TEST_APPROVAL_BROWSER=msedge` or
`firefox`. These tests used disposable vaults with simulated phone keys.
They do not establish the cause of the earlier [Samsung display result](#samsung-qa-9-approval-from-the-computer)
or qualify a deployed build.

#### Reviewing an Android request on another device

**December 19, 2026. A03.2, task 3.8. Local code `2ad5e4f8f937f0209db2731306414de95916dce9`.**
A signed-in owner used a separate unlocked browser to review requests
from simulated Android phones. The tests used disposable accounts and
the standalone HTTPS vault in Windows Chromium. Each of the five cases
passed with openWallet absent and with its lookup service unreachable.

| Owner action | Observed result |
| --- | --- |
| Edit the pairing code after entering the passphrase and ticking the confirmation | The old name, code, passphrase and confirmation cleared. The owner had to review the next phone. |
| Switch codes while the first lookup was pending | The delayed first result did not restore that review. |
| Leave the review open past the three-minute deadline | The review closed without an approval request. An expiry notice appeared beside the code field and focus returned there. |
| Cancel on the requesting phone before the owner submits | The service refused approval with HTTP 403. The computer cleared the form and explained how to continue. |
| Approve one request from two owner windows | One approval succeeded, the other received HTTP 403, both forms closed and the inventory contained one enrollment. |

In the first four cases the owner confirmed an empty inventory before
approving a fresh request. In every case the approved phone verified
while Personal stayed locked. A separate device unlock opened the
original password and its single revision, version 1.

The original web UI left the first review visible after a code change
and lacked the expiry and cancellation notices. Four new cases failed
on that version while the existing delayed approval case passed.
The initial loopback-only Linux browser reported itself offline, so
the connected checks ran on Windows. The default expiry test advances
the owner clock. Both wallet configurations also passed using real
time on the same product files. To repeat the real-time cases with
the local fixtures from the code leg, run

```sh
OPENPASS_TEST_APPROVAL_REALTIME=1 node --test --test-name-pattern="Trusted device review after expiry" tests/browser/trusted-devices.mjs
```

An extra travel run exposed an intermittent countdown in the browser
test. Installing the simulated clock after verification left the initial
timer on the real clock. With a delay before rechecking registration,
both wallet modes reproduced the overwritten status. Installing the
clock before verification fixed both delayed checks. The final test
also advances past a countdown tick before checking registration.
All 71 distinct trusted-device browser cases passed on the final tree.

The same product files passed both Windows Edge app-mode cases,
both Linux desktop approval and recovery cases and all five native
Chromium extension cases. The final tree passed type checking, 26
workflow checks and the synthetic broker exercise. Of 150 Node tests,
149 passed and the optional attended SSH test was skipped. Physical
verification of the replacement Samsung enrollment and hosted checks
on this candidate remain open.

#### Approval feedback on short Android screens

**December 19, 2026. Task 3.8. Local code `e338250c54b2b6836585570330aea578b4037645`.**
The original page could pass a DOM visibility check while the result
was outside the viewport. At 360 × 800 the pending message began 533 CSS
pixels above the viewport. At 320 × 568, successful approval focused
**Unlock with this device**, leaving **Verify device** above the screen.
These measurements describe the reproduction. The cause of the earlier
[Samsung observation](#samsung-qa-9-approval-from-the-computer) is unknown.

- The page now announces progress and the result beside **Check approval**.
  At 320 × 568 the pending message occupied vertical pixels 477–547.
  A simulated HTTP 503 left the same code available for retry. A successful
  check cleared the code, focused **Verify device** at pixels 57–101 and
  left Personal locked. Neither verification nor unlock ran automatically.
- Two phones requested approval for one disposable account. The owner
  approved only one. In a separate timed run, both waited 183 seconds
  after approval before checking. The unapproved phone offered expiry
  guidance and cleared the request on cancellation. The approved phone
  recognized the enrollment and stayed locked until explicit unlock.
  It opened the original login at revision 1.
- Type checking and all 64 local browser and service cases passed. The
  additional expiry test also passed with client clocks advanced. To
  repeat the focused tests, run the following from the code leg.

```sh
node --test --test-name-pattern="Android keeps approval feedback|Android checks a delayed approval|Android removal after fresh sign-in" tests/browser/trusted-devices.mjs
```

The Android 14 WebView probe used the reserved host and synthetic
responses. A narrow run missed the enrollment button during a keyboard
resize. The probe now waits for matching Android and WebView sizes
before tapping. One retry timed out at the earlier App Link step. The
unchanged retry and the regular run passed at 840 × 1638 and
1080 × 2400, including focus and on-screen bounds before further scrolling.
Signed Samsung acceptance and hosted checks remain open.

#### QA 9 removal with a second phone enrolled

**December 19, 2026. Task 3.11. Two local simulations passed.** An
additional Chromium exercise used the [QA 9 service and test helpers](https://github.com/opensoft/openPass-code/blob/71f4443d389f0f9d6e45c66462e52db73253fe88/tests/browser/trusted-devices.mjs)
with a disposable vault, an independent web owner and two simulated
Android clients. It used the real server polling interval.

1. Enroll both phones. Sign out on one, return through the simulated Auth
   Tab and verify that phone while leaving Personal locked.
2. From the web owner, remove only the verified phone. Its next online
   check returned HTTP 401. From desktop removal confirmation to the
   sign-in screen took 14.872 seconds with openWallet absent and 14.852
   seconds with it unreachable. The phone hid verification, device
   unlock and item details.
3. Sign in again on the removed phone. Personal stayed locked and showed
   **Device not registered** with passphrase access. Only the other
   registration remained. The other phone and the owner kept their
   sessions and both reopened the original password at revision 1.

The simulations used two disposable vaults. The [physical Samsung check](#samsung-qa-9-remote-removal-while-locked)
used the isolated QA vault and left the other phone enrolled.

**Repeatable regression for tasks 3.9 and 3.11.** The test in
`tests/browser/trusted-devices.mjs` at code `a582552` first opens the
login on the target phone, locks Personal and signs out. After a fresh
sign-in and verification, the owner removes that phone. The test advances
the simulated clock through the next check and requires HTTP 401, a
return to sign-in, no item details and no device unlock. A subsequent
sign-in must expose the passphrase option and preserve exactly the
second registration. Both the other phone and the web owner must still
be able to open version 1 of the same login.

Run from the code leg with the locked dependencies and Chromium installed.

```sh
node --test --test-name-pattern="Android removal|Android Auth Tab return|trusted devices in Chromium" tests/browser/trusted-devices.mjs
node --test tests/acceptance/standalone-trusted-devices.test.ts tests/acceptance/standalone-vault-backup.test.ts
```

On Windows, all 12 selected browser cases passed across the two wallet
conditions. All seven device and backup checks and type checking passed.
This test-only update leaves the installed QA 9 client and service unchanged.

#### Motorola Android 12 compatibility mode

**Physical QA 7, tasks 3.8 and 3.9.** The managed Moto G Pure ran the
signed Android Vault build 0.1.0-qa.7 through the existing managed channel.
The installed package matched the QA build and the app return link verified.
Keystore feature version 41 lacked native hardware-backed P-256 agreement.
The tester completed the compatibility check and explicitly chose compatibility
mode for the isolated Personal vault. Management restrictions stayed in place.

| Check | Observed result |
| --- | --- |
| Enrollment and unlock | The owner approved the phone. Two fingerprint prompts opened Personal. The registration showed use and the verification bar turned green. |
| Cancel the second prompt | Personal stayed locked. No saved item was exposed. |
| Verify while locked | One fingerprint turned the verification bar green while Personal stayed locked. Opening it still required both prompts. |
| Disconnect and reconnect | With no active network, the vault locked, verification turned red and device unlock was unavailable. Restoring Wi-Fi left the vault locked. Deliberate two-prompt unlock succeeded. |
| Remote removal | Removal in a separate browser ended the phone session. Fresh sign-in offered only the passphrase. The Motorola registration was gone and the existing Samsung registration remained. |
| Fallback and replacement | The passphrase reopened Personal. The tester confirmed the synthetic password still matched. Explicit approval created a distinct Motorola registration. Only the replacement and the original Samsung remained. The replacement showed use after fingerprint unlock. |
| Sign-out and return | The approved phone returned to locked Personal. Two prompts restored access. |
| Force-stop and reboot | A fresh app process and a later increase in the phone boot count confirmed both restarts. The tester saw a locked vault after each. Approval survived and a fresh two-prompt unlock succeeded each time. After reboot the successful unlock count advanced from four to five. The one saved login remained at revision 1 and the tester confirmed its password matched. |
| Foreground idle lock | With the display awake and the last input unchanged, Personal was open at 296.7 seconds and locked by 302.2 seconds. The inactivity notice replaced the unlocked controls. Verification remained visible with the next check countdown and device unlock was available. |

**QA 7 defect.** After both restarts the qualification row reverted to
“Device not tested” even though the approval survived. A successful unlock
does not establish that the separate diagnostic was completed.

**QA 8 local candidate.** The unsigned placeholder-host build, release lint,
alignment and permission comparison with QA 7 passed. Separate Java processes
wrote and restored both kinds of qualification marker. Retest, cleanup, invalid
data, incompatible method and sealed agreement checks passed. The local
standalone lifecycle suite passed with its usual test peer and with a synthetic
Java agreement peer. These runs used simulated keys for the server tests.
All 41 local Chromium trusted-device tests passed with simulated Android
hardware. A restored success label after a page reload left Personal locked
without replaying the completion animation. The enrollment copy no longer
promises a PIN on every phone. The suite covered openWallet absent and
unreachable. A page reload cannot establish physical restart behavior.

#### Motorola QA 8 restart and fingerprint acceptance

**All three upgrade checks passed on the managed Moto G Pure running Android 12.**
The signed Android Vault app (0.1.0-qa.8) came from
[code #118 at 02686c1](https://github.com/opensoft/openPass-code/commit/02686c11def5cd944f83abff95ee0e8bdd87d553).
The [PR checks](https://github.com/opensoft/openPass-code/actions/runs/50333715208)
and [eight non-Apple jobs](https://github.com/opensoft/openPass-code/actions/runs/50333714738)
passed after retrying the Windows desktop and Edge NVDA permissions jobs.
The QA signing certificate and permissions matched QA 7. Intune updated the
existing one-phone assignment in place. The installed APK digest matched the
signed package and Android verified the app link.

The tester ran **Qualify device** once after the upgrade because QA 7 had
no saved result. The app showed **Device qualified** on the sign-in screen.

| Check | Evidence |
| --- | --- |
| Force-stop and reopen | A different app process started with the same OS boot count. **Device qualified** and **Check again** appeared alongside **Sign in**. The vault stayed closed. |
| Reboot and reopen | The OS boot count increased by one and startup completed. The reopened app still showed **Device qualified** and **Sign in**. No repeat diagnostic or automatic unlock occurred. |
| Fingerprint unlock after reboot | The tester completed both fingerprint prompts and confirmed that the synthetic password still matched. In the same post-reboot process, the device showed **Device qualified**, **Device verified** and the unlocked **New item** control. |

The isolated service recorded an unlock after reboot on the existing replacement
Motorola registration. Verification alone cannot update that timestamp. The
revoked registration remained absent and the Samsung registration remained
enrolled. The single saved item still had one revision, version 1. The service
check read only metadata. The tester compared the password on the phone.

**Scope.** The restart checks confirm the QA 7 label defect is fixed on this
phone. The no-repeat animation check used Chromium and the interrupted-retest
check used local Java tests. The physical remote-removal result above is from
QA 7. Broader A03 hardware coverage and security review remain open.

#### Android verification deadline and retry

On December 17, 2026, local test commit `9ba573cd7366eef9f669065358d9dafb8e798e2b` exercised the web
and server code from `b0ab6b0`. The two new test paths used synthetic
accounts and independent clocks.

- The HTTPS server issued verification challenges one millisecond apart.
  At the same instant it rejected the 90,000 ms proof with HTTP 403 and
  accepted the 89,999 ms proof. The expired proof permitted neither
  observation nor a device access check. Last use stayed empty.
- Chromium held both signed replies at the simulated Android boundary.
  After the first prompt timed out, the vault stayed locked and the bar
  reported **Verification incomplete**. Delivering that reply during a
  retry sent no confirmation. The fresh reply turned the bar green while
  Personal remained locked. A separate unlock returned the original login.
  This passed with openWallet absent and with its adapter unreachable.
- Moving the server check one millisecond earlier or later and delivering
  the current phone reply first each caused the expected assertion to fail
  in disposable copies. The original suite passed all 41 browser cases
  and both server checks on Windows. Type checking passed.

For task 5.2 the same 374-file source archive had SHA-256
`7f9abeaf08cf77b8bee26a04799271e3ac982bc8ab6ee49c5a07d8b81ff77d9b`. With only loopback networking, Linux passed type checking,
150 Node tests with no skips, 26 Python workflow tests and the synthetic
broker exercise. The run included the attended SSH and Git signing fixtures.
All source hashes matched afterward.

Physical version 7 confirmation, hosted checks for this commit, the
released wallet contracts and live pilot approval remain separate.

#### First authorization check after locking Personal

On December 18, 2026 UTC, four local Chromium runs passed with simulated
Android keys. Each runtime ran once without openWallet and once with its
adapter unreachable. We compared 198 tracked inputs per build with the
corresponding Git blobs before and after the runs.

| Runtime | Check after the owner tapped Lock |
| --- | --- |
| Samsung QA version 7 source `f35e878b1a96b6234e66d151cb367d56a9dba61d` | Both runs passed |
| Local candidate `32f20f0e242b6842cadfd90fccf0e06bd5851f21` | Both runs passed |

1. Hold the first successful access reply after locking. Personal immediately
   hid its items and cleared the protected fields. The green bar showed
   **Checking access…** while the reply was pending.
2. Disconnect, reconnect and release that reply. The bar stayed red. The
   old reply could neither verify the device nor reopen Personal.
3. Unlock again, lock and withhold the next reply until the request times
   out. After 15.197 to 15.226 seconds of real time, the bar turned red and
   showed **Can’t reach openPass**. Retrying the registration lookup
   left Personal locked and the device unverified.
4. Verify separately in each case. The session deadline, registration
   and last-use time stayed unchanged. Only a fresh device unlock showed
   the original password at revision 1.

Both revisions used identical Android Vault and Key Check sources. The
candidate changes the service and web client. For task 3.11, see the
[signed phone checks](#android-device-qualification-and-locked-verification),
[Samsung locks](#samsung-qa-7-manual-and-idle-locks) and
[remote removal](#samsung-qa-9-remote-removal-while-locked).
Use a separate disposable vault for removal and recovery drills.

#### Removing a phone while it unlocks

**December 17, 2026. A03.5 browser evidence.** Code `4ceb90b08c33f3c6f7fe5f4173e32c23d5ff0b7e`
passed both removal timings in Chromium with two simulated phone key
stores and the standalone HTTPS service. The suite ran with openWallet
absent and with an enrolled lookup adapter that could not reach it.

- Before submission, the test held a signed finish request from a fresh
  sign-in until the other phone confirmed removal. The server rejected
  the proof with HTTP 403. The first run exposed a stale unlock button
  even though the vault stayed locked. The fix cleared the cached device
  and the button. **Verify device** then showed **Device not registered**.
  A new sign-in listed only the surviving registration. The removed
  phone remained locked and displayed no item data.
- After acceptance, the test held the HTTP 200 finish response until
  removal. The subsequent access check received HTTP 401. The client
  returned to sign-in and exposed no item. Signing back in did not
  restore the removed phone's access.
- In both cases the other phone had a valid session and completed a fresh
  device unlock after locking. The original password matched and the
  history still contained only revision 1. The unavailable lookup stayed
  separate from password access.
- The phone-width test also interrupted an unlock request while
  the browser still reported connectivity. The connection explanation
  appeared, and checking the registration again sent no finish request
  and left the vault locked.

The local type check, 16 trusted-device browser cases and 7 standalone
HTTPS tests passed. These tests use simulated keys. The physical
two-device check still requires a second compatible phone.

#### Removing the last phone after a vault lock

On December 17, 2026, Chromium used a simulated Android client and the
standalone HTTPS service. The local test commit
`6048a768d679a48b1d6bcca76d031578e9fd06ea` used the unchanged runtime from `fe17541`.
All 39 trusted-device browser cases, both server checks and the TypeScript
check passed. The four removal cases also passed separately.

- With openWallet absent and with its enrolled adapter unreachable, the
  owner removed the last phone from a separate browser. One test kept
  Personal locked after verification. The other opened Personal and
  locked it again. In both cases, the next scheduled check returned
  HTTP 401. The phone returned to sign-in with no visible items or
  verification bar. The other session remained authorized.
- After sign-in, the removed phone listed zero registrations. The relock
  case had no emergency kit. An incorrect passphrase cleared the input
  and left Personal locked. The page offered neither recovery nor vault
  creation. The original passphrase opened the saved login at revision 1.
  Locking again showed an unregistered device with no device unlock option.

A separate local rehearsal used the same browser fixture with real timers
and two disposable vaults. Each stayed green through a scheduled check
after manual lock. After a fresh unlock, both locked automatically with
20 successful checks by the time the lock appeared. The measured waits
were 299.992 seconds without openWallet and 300.001 seconds with the
unreachable adapter. The next scheduled check succeeded while locked.
Neither the session deadline nor the last-use time changed during the wait.
Each subsequent unlock required a new challenge and completion and reopened
the original password at revision 1. Physical testing of the signed app remains open.

#### Personal organization navigation

**December 17, 2026. Local Chromium evidence.** Code `99ba42e19f16b823850f6a2df629f53e8d56e293`
used a synthetic signed-in name and a simulated Android device. The
menu showed the signed-in name above Vaults, Offline Mode, Account
and Sign out. The picker kept Personal selected and Add vault disabled.
The current-vault row stayed below device verification. The padlock
started local verification on an enrolled device, focused the passphrase
field without device access and locked the open vault. After another
device unlock the original test login still matched at revision 1.
A connection loss closed the account panel and locked the vault.
Sign-out cleared the displayed identity and hid the current vault.

Local checks passed across focused runs, including TypeScript, seven
standalone HTTPS tests, 17 trusted-device browser cases, 24 mobile and
sign-out cases and ten Chromium accessibility and integration cases.
The narrow keyboard checks covered both dialogs, Escape and return of
focus to the account menu. The order and label checks used a synthetic
provider and the existing subject fallback.
Physical confirmation of this navigation on the Samsung remains open.

#### Offline Mode after an account change

**December 17, 2026. Local standalone evidence for 2.9, 3.9 and 5.2.**
Code `ec0a2eb1ae46d37db01ae56b6622750356f20dde` used synthetic accounts with
different subjects and the same display name. The original account
saved an encrypted draft and revealed its test password in Offline
Mode. The second account signed in through another tab in the same
browser profile.

Before the fix, the first editor still showed the test password after
the browser confirmed the second account. Offline Mode now checks the
session that authorized the view. It keeps the session proof in memory
and clears it on lock. A notification prompts a service check. Opening
another tab with the same session kept the draft open.

Six Chromium cases passed. The tests ran with openWallet absent and
with the lookup service unreachable. Each configuration exercised
three paths.

- A sign-in notice prompted an immediate check.
- When the landing script did not run, the next 30-second poll
  detected the replacement.
- Selecting Sync before that poll checked access before sending any
  edits. Both missed-notice tests reported offline in the browser
  while the loopback service remained reachable.

The service rejected the prior proof with HTTP 401. The old view
locked and cleared the editor, item title, password, lists and expiry
label. The old tab sent no writes. Local unlock was suspended and
one encrypted draft remained. The second account stayed signed in.
After the original owner signed back in and unlocked, the pending
edit and original password were available. The online login still
had only revision 1.

The final Windows fixture passed all 31 Chromium trusted-device
cases in two runs with no overlapping test names. The six cases
above are included in that count. The offline and shared-vault
suite passed six cases each on Chromium, Edge and Firefox. Two
Chromium incident recovery tests passed with rekeyed backups and
rotation at synthetic relying services. The Android bridge was simulated.

TypeScript, all 150 Linux Node tests and 26 Python workflow tests
passed. The network-isolated Linux run included the opt-in loopback
SSH check. It used disposable keys and had no external interface.
These results cover local fixtures. Signed hardware, hosted checks,
independent acceptance and live pilot authorization remain separate.

#### Reconnect and clock rollback checks

**December 17, 2026. Local standalone checks for 2.9 and 5.2.**
Code `97460b4d32020c33545ec5b3646e419453068b70` changed test fixtures only.
All accounts, logins and organization data were synthetic.

- Keyboard tests wait for the target to appear, then use the same
  Tab, Shift+Tab and Enter interactions. On a loopback-only network,
  the test browser can report offline while it reaches the vault.
  The reconnect cases require an actual failed session fetch while
  disconnected and HTTP 200 after reconnection. Only the fixture
  supplies an online hint when the browser still reports offline.
- An interruption during Shared unlock must clear the unlock code
  and keep the vault locked after the successful response arrives.
  Separate checks suppress browser offline notifications and verify
  that an interaction clears both a revealed password and an edit.
  A missed Personal reconnect must lock without sending a write,
  losing the pending draft or extending its offline window.
- In a separate test a two-second backwards clock step while editing
  locked Personal and Shared, cleared both drafts and closed the
  Personal picker. Correcting the clock kept both vaults locked
  while the session remained valid. That test and the two-tab
  sign-in replacement check passed in Chromium, Edge and Firefox
  on Windows and Chromium on Linux.

Windows Chromium passed 27 of 27 in one run, including the two
Pixel 7 simulations, the web accessibility suite and QA renewal.
This includes all seven cases that previously timed out on Windows.
Edge and Firefox each passed all six offline and shared access cases.

On network-isolated Linux Chromium, 23 of 25 accessibility and QA
session cases passed together. Offline document sync timed out while
setting up an identity. The recovery and sharing test reached the
credential health step and timed out waiting for a request. Both
passed on Windows and both passed when rerun together on Linux from
the same tree with the same timeouts.

During a separate diagnostic run of the offline document test, the
browser clock moved backwards between keystrokes. The vault locked
and returned focus to the passphrase field. An 80-second Linux
measurement found three backward wall-clock steps of about 665 to
670 ms while monotonic time advanced. The two passing reruns also
experienced wall-clock reversals. The timing of a reversal matters.
The cause of the credential health timeout remains unconfirmed.

#### Browser qualification after the Offline Mode fix

**December 17, 2026. Task 5.2, local candidate `ec0a2eb1ae46d37db01ae56b6622750356f20dde`.**
Chrome for Testing 159.0.8154.6 ran the complete accessibility and
QA session suites with the standard timeouts. Windows passed all 25
cases plus two Pixel 7 simulations in one run. Linux passed 22 of 25
in one run. Recovery, travel, credential health and sharing passed
together on both systems.

The Linux run recorded ten backward wall-clock steps of roughly
0.7 seconds in 303 seconds. Three keyboard workflows timed out.
Each passed unchanged in a separate run during which the observer
recorded no backward step. The container had only loopback networking.
All 350 tracked inputs matched before and after the run.

| Linux case | Timeout in the full run | Separate diagnostic spanning a clock step |
| --- | --- | --- |
| Offline attachment conflict | Selecting the saved document in the other profile | Passed |
| Migration with an unreachable wallet | Waiting for the edited heading | Locked while awaiting the earlier import report |
| Directory suspension and offline expiry | Entering the initial password during setup | Passed |

A read-only browser observer in the migration diagnostic measured
158 ms backward between trusted inputs while monotonic time advanced
636 ms. Four milliseconds later the vault reported an inactivity lock.
The import report timed out. This demonstrates how a rollback can
interrupt editing. It does not establish the cause of every timeout.
No clock, product code, vault timeout or assertion was changed.

**December 17, 2026. Version 7 follow-up for task 5.2.** Both platforms
used the same source archive from `f35e878b1a96b6234e66d151cb367d56a9dba61d`,
Playwright 1.65.2 and Chrome for Testing 159.0.8154.6. Each ran both
suites serially with the original timeouts and synthetic accounts.

| Local environment | Combined result | Follow-up |
| --- | --- | --- |
| Windows, Node 24.21.0 | 25 of 25 passed | Both accessibility workflows and the idle lock during session renewal passed. |
| Linux, Node 24.24.0, loopback only | 23 of 25 passed | All eight offline vault tests passed separately, including the deadline and clock rollback checks. |

The Linux cases for attachment conflicts, migration and directory
suspension passed together. The item editor timed out waiting for its
first save response. The next fixture could not bind its loopback port.
A read-only monitor sampled four backward clock steps in 156 seconds,
the largest about 759 ms. In fresh containers the item workflow passed,
and the recovery workflow reached the managed travel step before timing
out waiting for its button. Clock steps occurred in both reruns, so the
observations alone cannot establish the cause. Source hashes matched
before and after the runs.

**Keyboard save and fixture cleanup, December 17, 2026.** A separate
diagnostic locked the disposable vault just before the keyboard save.
The response listener timed out while the test was still looking for
the button. Node reported an unhandled rejection and a second vault
could not bind the same port. This reproduced the sequence from the
combined run without establishing why the original save timed out.

Test-only change `252cb5c8ddb429856ae566df0800a00fa12b2010` reaches
the button by keyboard before waiting for the response. It observes
the response and the Enter key together. With the same forced lock,
the first test still failed at the missing Save item button and the
second vault bound successfully. The forced lock and bind probe ran
only in disposable test copies. The product, timeouts, encrypted write
assertions and clock rollback protection stayed unchanged.

The full Windows run passed 25 of 25. The full Linux run passed 23 of
25, including the save and subsequent recovery and travel steps. The
item test later timed out reopening an offline browser. The unsupported
lookup version test rejected an invalid reference, then timed out
entering the approved one. Both tests passed together on a focused Linux
replay. The monitor recorded nine backward clock steps during the full
run and two during the replay. All eight offline regressions passed.
The replay cannot qualify the complete Linux run.

This run left the combined Linux check open. See the
[subsequent hosted result](#combined-linux-browser-checks-on-the-december-18-assembly)
for the full rerun with the clock rollback test and five-minute lock retained.

These local checks do not qualify a signed device, replace hosted
checks or authorize a release.

#### Combined Linux browser checks on the December 18 assembly

The [Ubuntu 24.04 job](https://github.com/opensoft/openPass-code/actions/runs/50347464764/job/155324119827)
tested [code 5b623b2](https://github.com/opensoft/openPass-code/commit/5b623b2697f8c5dccca409cc67e2a34dcb1d045d)
pinned by [assembly 4dfb164](https://github.com/opensoft/openPass/commit/4dfb164512ff910064b1e206b3c1bf5af9396123).
One serial run of `standalone-accessibility.mjs` and
`standalone-qa-session.mjs` passed all 25 cases with zero skips. This
includes the item workflow and the unsupported wallet lookup version
that timed out locally. The separate backwards-clock and offline deadline
test also passed. This satisfies the combined Linux check for this pin.

The same job passed the native Chromium popup and Chrome 120 fallback,
41 simulated Android device checks and 29 incident recovery and sign-out
checks. These hosted results predate the Android Auth Tab changes.

#### Session replacement across open vault tabs

**December 17, 2026. Local browser checks for task 3.9.** Code
`5cfa6eddeb1793ab02e9634d3ba4e04af7770819` used synthetic accounts and disposable vaults.

- Before the fix, signing in again in another tab left drafts visible in
  the original Personal and Shared views. Both scheduled access checks
  succeeded under the replacement cookie.
- With the fix, opening a session sends a notification without account
  or vault details. Each existing view checks its session with the server.
  Replacing the session cleared the previous identity, picker and drafts.
  The new session stayed signed in and the vault stayed locked.
- When no tab sent a notification, the next Personal and Shared checks
  rejected the stale session proofs with HTTP 401. Both views closed
  without ending the replacement session. Neither view reopened from a
  delayed initial session response.
- A simulated phone received a delayed successful device check after
  switching to another account with the same display name. The old
  view stayed closed. The second account had no vault. The original
  owner could still open the unchanged login at revision 1. Both cases
  passed with openWallet absent and unreachable.

The sign-out suite passed 26 cases each in Chromium, Edge and Firefox.
The 26 Chromium trusted-device and session renewal cases passed.
TypeScript passed. The Linux Node suite passed 149 cases and skipped
the optional SSH loopback case because this image lacks an SSH server.

Two isolated Pixel 7 simulations in Linux Chromium passed with a second sign-in
while a successful export check was held. The old tab received HTTP 401
on recheck. No export was observed through delivery of the original
response, and the transfer passphrase was cleared. Permission withdrawal,
revision checks, recovery and sign-out passed in both wallet conditions.
One concurrent run timed out on the first download. Both full mobile
cases passed when run on their own.

**Initial combined browser run.** In Windows Chromium the
mobile and accessibility run passed 19 cases and timed out in seven.
A separate blank page also started a download without completing it
within the probe window. Linux Chromium passed the download cases
across focused runs. On isolated Linux two keyboard and disconnect
checks failed on both this build and its parent, at the passphrase
field after travel and at the interrupted Shared unlock. Both passed
in Windows Chromium. The full rerun follows.

#### Mobile downloads and accessibility on the Auth Tab candidate

On December 18, 2026 (Pacific time), the local candidate
`71f4443d389f0f9d6e45c66462e52db73253fe88` passed the same 27 cases on Windows and
Ubuntu 24.04. Both runs used Chromium 159.0.8154.6 and Playwright 1.65.2
with disposable accounts. Each ran the entire group serially with the
original timeouts and no skips or separate retries.

| Browser fixture | Windows, Node 24.21.0 | Isolated Ubuntu, Node 24.24.0 |
| --- | --- | --- |
| `mobile-vault.mjs` with Pixel 7 emulation | 2/2 | 2/2 |
| `standalone-accessibility.mjs` | 24/24 | 24/24 |
| `standalone-qa-session.mjs` | 1/1 | 1/1 |

- With openWallet absent and with an enrolled lookup unreachable,
  both mobile runs rejected a stale selection and exported the current
  password after reselection. Locking, withdrawing permission or changing
  the session during the final check prevented the download. Recovery
  retired the original session and sign-out persisted after reload.
- Windows also ran the Android Java importer on downloads from revisions
  1 and 3 in both wallet modes. Its separate transfer fixture passed two
  round trips and eight refusal cases. Linux checked the web export only.
- Keyboard input after travel and the interrupted Shared unlock passed
  in the same run. Session renewal kept an idle vault locked, and revoking
  the provider session ended active access.

This closes the earlier combined browser rerun for this candidate. It
does not establish why the original timeouts occurred. Signed hardware,
hosted qualification and release approval remain separate.

#### Waiting for the shared vault list

**December 19, 2026. Tasks 2.9 and 3.9, A03.4.** The locked page showed
an enabled code field and Unlock button before it had a vault to select.
Submitting the form at that point could leave the owner waiting for a
response. Holding the initial list request reproduced the premature
controls both without openWallet and with an unreachable adapter.

Local code `baff2d7eee5494b0e922648f15e6632331c031ce` starts both controls
disabled. The existing list handler enables them when a vault becomes
available. The regression keeps the first request pending, returns HTTP
503 and verifies that neither state permits code entry. The owner uses
**Refresh vault list** and sees an empty code field after a vault appears.
The personal passphrase fails and exposes no shared fields. The separate
code opens the shared login. Returning to Personal requires a new unlock.
Offline enrollment still requires its own opt-in.

- Linux Chromium passed both focused cases and all 73 distinct device
  cases across two runs. The device suite includes the focused cases.
  All 27 sign-out checks passed, including delayed shared lists.
- Windows Chromium passed six checks covering shared unlock, passphrase
  changes and late responses during and after sign-out. Edge and Firefox
  each passed all 29 incident recovery and sign-out checks.
- Linux Chromium passed 24 of 25 accessibility and session checks in one
  run. The offline wallet support test checked the URL immediately after
  pressing Enter on **Contact support** and failed at the expected
  `#contact` fragment. Both support cases passed on a focused rerun of
  the same tree. The timing of this check remains a follow-up.
- All 151 Node tests and 26 workflow checks passed. Type checking and the
  synthetic broker exercise passed. The 391 tracked files in the Windows
  test copy still matched the source tree after the runs.

These fixtures use synthetic identities and a simulated Android bridge.
They leave the [Samsung confirmation](#samsung-qa-9-approval-from-the-computer),
physical hardware coverage, hosted checks, independent assessment and
live pilot gates open.

#### Linux standalone approval and provider recovery

**December 19, 2026. Tasks 2.9, 3.8, 3.9 and 5.2.** The earlier
[assessment archive](#local-standalone-assessment-bundle-for-a15944f)
ran on an internal IPv4 network with no default route. Chromium reported
online without any browser override. The local HTTPS services used only
loopback. All 19 focused approval and session cases passed, including
delayed registration, verification while locked and re-enrollment with a
second phone. The earlier loopback-only result remains an offline check.

The archive passed 23 of 25 accessibility and session checks. Both provider
recovery cases timed out before the vault passphrase prompt. The disposable
provider listened on IPv6 while the Node HTTPS client resolved only IPv4.
A direct check reproduced the connection refusal. A separate run of the
device suite passed 72 of 73 cases. One page reload timed out before the
passphrase change test started its assertions. That case also passed in the
46-case Android and Personal run against the same archive.

Local code `dc5b42eaad524ed3f1ea94715fef2afe2f9d7199` changes only the
test issuer and its regression test. Both ends of the interactive fixture
use IPv4 loopback. The provider keeps its `localhost` WebAuthn origin and
the vault client checks the certificate. The new test reproduced the
refusal before the fix and reached the expected provider response afterward.

- Linux Chromium 159 passed all 25 accessibility and QA session checks.
  Recovery after provider sign-in worked with openWallet absent and
  unreachable. Windows passed both recovery cases and all three TLS tests.
- The device suite passed 72 of 73 cases. Both passphrase-change cases
  passed. A different case timed out waiting for the shared-vault error
  after submitting a personal passphrase. See [shared unlock readiness](#waiting-for-the-shared-vault-list).
- Node 24.21.0 passed all 151 tests with the attended SSH fixture enabled
  on a separate loopback-only runner. All 26 workflow checks, type checking
  and the synthetic broker exercise passed. Both platforms used Playwright
  1.65.2. The source files matched the tested tree after each run.

The original archive remains unchanged. The follow-up covers the test
provider. It does not add passkey storage to openPass.

#### Standalone checks after the Android approval display change

**December 19, 2026. Local candidate** `e338250c54b2b6836585570330aea578b4037645`.
These checks used disposable accounts and Node 24.21.0.

- On Windows, both simulated Android Home Screen tests passed in Chromium with openWallet
  absent and unreachable. The Java password provider importer opened the
  downloaded logins at revisions 1 and 3. Stale data, locking, permission
  withdrawal and a session change prevented export. Recovery retired the
  old session and passphrase. Sign-out persisted after reload.
- The Android sign-in return test passed. The separate Java transfer
  fixture passed two round trips and eight refusal cases.
- All 25 Chromium accessibility and QA session tests passed. They covered
  password access, recovery, offline policy, migration and loss of the
  provider session after renewal. On Windows the Node suite passed 148
  tests, including the synthetic broker checks. Git signing and attended
  SSH require Linux.
- In a disposable Ubuntu container with only loopback networking, the
  locked offline install and TypeScript check passed. All 150 Node
  tests passed with zero skips, including Git signing and the attended
  SSH fixture with OpenSSH 9.6. The fixture used its own temporary
  agent and keys. All 384 tracked files matched after testing.

**Hosted baseline.** Code `71f4443d389f0f9d6e45c66462e52db73253fe88`
passed [Linux and Chromium](https://github.com/opensoft/openPass-code/actions/runs/50417031538/job/155557569988),
[Windows](https://github.com/opensoft/openPass-code/actions/runs/50417031538/job/155557570038),
[Edge](https://github.com/opensoft/openPass-code/actions/runs/50417031538/job/155557569802)
and [Android](https://github.com/opensoft/openPass-code/actions/runs/50417031538/job/155557570054).
[Spec validation](https://github.com/opensoft/openPass-spec/actions/runs/50417037154/job/155557589762)
passed at `b58479cf2965aff162a47ac3f414414b258d779f`. SonarCloud passed on
both published revisions. These results predate the approval display
change. Hosted checks on the new candidate and physical verification on
the Samsung remain open. Apple testing is deferred.

#### Personal menu and padlock in Android WebView

**December 17, 2026. Local Android 14 emulator.** Code
`b94fff555adecd61f1d5a6e6db3a0cdbe9c94761` passed the offline release build and
lint. The unsigned `vault.invalid` APK had SHA-256
`24a4d7ca65f12e94ad042460ece9eb754a650eec108a7f1977b68dd69ae92269`.
The disposable test used WebView 113.0.5672.136, an in-memory sign-in
fixture and a generated encrypted item with no openWallet connection.

- Android touch events opened and closed the device explanation and
  Account dialog. The account menu displayed the provider's synthetic
  name above Vaults, Offline Mode, Account and Sign out, in that order.
  Only Personal was selected. Add vault was disabled. Selecting Personal
  left the vault locked below the device verification bar.
- Tapping either the input or the closed padlock displayed the keyboard
  with the passphrase field and Unlock button both visible. Both padlock unlocks
  succeeded with one tap on Unlock while the keyboard was still open.
  The test did not scroll the button into view before tapping it.
  After passphrase unlock the device still showed **Not verified**.
  The open padlock cleared the item list and passphrase. The second
  unlock displayed the same synthetic item.
- Rotation in both directions preserved the unlocked view. Leaving the
  app cleared it and returning required another unlock. Tapping Sign out
  from the visible menu ended the synthetic session, removed the displayed
  identity and hid the selected vault.

The previous probe used a hidden sign-out control directly. The revised
probe checks the visible touch target. An early check compared
adjoining edges exactly and failed on a difference below 0.00001 CSS
pixels. The test allows 0.001 CSS pixels for rounding. Early attempts
also missed taps around keyboard resizing. The probe now waits for the
WebView to draw, checks the hit target and requires a trusted click.
The same test passed at 1080 by 2400, then at 840 by 1840, then again
at the original size, all at 420 dpi. The runner removed both temporary
apps after each run. The test emulator and its dedicated bridge were
retired and its profile was deleted. This verifies the passphrase fallback. Live provider sign-in,
hardware-backed verification and the Samsung retest remain separate.

#### Android keyboard and lock after opening Personal

On December 17, 2026, local commit `b0ab6b070a91269d4bfe2a6e11b258e0704bad24` passed two consecutive
runs on a disposable Android 14 Pixel Fold emulator with WebView
113.0.5672.136. The test used a synthetic sign-in return and an encrypted
item. The unsigned version 7 APK for `vault.invalid` had SHA-256
`34e5d93853e5935e84c36d02a85524e656eedf58645259192c0e03ba604b359d`.
The test package supplied the candidate web modules.

- Before the focus change, Search reopened the keyboard and scrolled Lock
  out of view. The new focus assertion failed on the previous web code.
  In both final runs the probe tapped Unlock with the keyboard visible.
  Personal took focus, the keyboard closed, the WebView regained its full
  height and Lock worked without scrolling. The list and passphrase cleared.
  Reopening required the passphrase and left device verification off.
- Rotation and uninterrupted display changes preserved the open item.
  In one run Android hid the page while folding. The probe observed a
  locked vault and empty fields at that event and required a new unlock.
  In both runs leaving the app cleared the vault and returning showed it
  locked. The runner removed both test packages after each run.
- All 39 Chromium trusted-device cases passed, including the checks for
  locking and verification. The phone layout kept Lock visible after
  passphrase and simulated device unlock. Both Windows Edge keyboard
  cases retained Search focus.

An earlier cold run timed out on sign-in return and a diagnostic run
stopped with a process crash. Neither recurred in the two final runs.
The cause of those interruptions remains unconfirmed. These local tests
do not qualify the signed Samsung build or a real biometric prompt.

#### Personal vault in Windows Edge and QA session renewal

**December 17, 2026. Local evidence.** Code `bd297fcdba4e3c2af833d97ec330a9825dff7c17`
passed both Edge app-mode runs on Windows with openWallet absent and
unreachable respectively. Keyboard selection of Personal preserved the
lock state and returned focus to the menu. The closed padlock focused an
empty passphrase field. The open padlock hid protected content. Both runs
preserved the saved test password through recovery and cleared the
identity on sign-out. The packaged Windows launcher and physical Android
navigation still need qualification on this build.

A separate Chromium test used a simulated QA identity provider. After
301 seconds of simulated inactivity, session renewal closed the picker
and left Personal locked with the signed-in name visible. Refusing the
next renewal while Account was open closed the dialog, hid Personal and
cleared the account name. The session endpoint returned 401.

TypeScript passed. The Windows regression run passed 147 tests with
zero failures. The two Linux-only tests were skipped. The Linux run
passed the Git signing and certificate tests. The disposable TLS fixture
also passed on Windows without a machine-wide OpenSSL configuration.
The [attended SSH step](https://github.com/opensoft/openPass-code/actions/runs/50062034658/job/154335024622)
passed on the earlier draft head `f5d210e`. A fresh hosted run remains
open for this revision.

#### Android verification retry and session expiry

**December 17, 2026. A03.3–A03.5, local Chromium.** The tests used
disposable HTTPS services and simulated phone keys. Each phone case
passed with openWallet absent and with an enrolled lookup that failed.

- **Access check failure.** Before the fix, the vault locked but an
  automatic inventory lookup replaced the connection explanation.
  At `90c876912dfb294a8afb100559385cc708116ea3`, a dropped manual
  recheck and an HTTP 503 on the scheduled check each locked Personal,
  cleared the login and kept the red connection notice visible even
  while the browser reported connectivity. Explain gave connection
  steps. Verify device fetched the inventory without another proof.
  The vault stayed locked until an explicit unlock. Suspending the
  account in the test directory produced HTTP 401 at recheck and
  removed the session, verification bar and displayed identity.
- **Renewal and absolute expiry.** Test revision
  `832dd86ca639b47037c4a283e5b8d20121a0b704` exercised the QA renewal
  profile with separate app and external browser contexts. The external
  browser received no vault session. At 301 seconds of simulated idle
  time the app was locked. Renewal preserved the original deadline.
  Cancelling local verification sent no proof. Fresh verification
  recovered the same password at revision 1. Another renewal and a
  successful unlock one minute before the 24-hour deadline left that
  deadline unchanged. At expiry the service returned HTTP 401 without
  further renewal and the app cleared the identity and protected fields.
- **Regression scope.** At `90c8769`, type checking and 46 browser
  cases passed. The three packaged Windows checks still need a
  disposable Windows runner. All 149 Linux tests passed in a container
  without external networking, including Git signing and attended SSH.
  All 349 tracked inputs matched after testing. At the test-only
  follow-up, 22 trusted-device and QA session cases passed.

These runs used simulated time and local sign-in. Hosted Keycloak,
physical phone prompts and provider custody need separate evidence.

#### Personal device trust boundaries

**December 17, 2026. A03.4 and A03.6, local evidence.** Code
`90333206423a68d49b749a134872c7d8d90cd3ca` passed 24 Chromium device
and session tests and all 150 Linux regression tests with zero skips.
The phone simulations ran with openWallet both absent and unreachable.

- **Vaults.** After a device unlock of Personal, Shared vaults opened
  locked. The Personal passphrase failed. The separate shared code
  opened the expected login. Returning to Personal required a fresh
  unlock and preserved the original login at revision 1.
- **Offline Mode.** The device had no offline enrollment. An incorrect
  passphrase created no local copy and sent no enrollment request.
  Explicit opt-in with the correct passphrase enrolled one browser.
  The offline vault contained only the Personal login, required the
  passphrase and locked again when connectivity returned. Personal
  stayed locked until the user tapped the padlock.
- **Service checks.** The local offline service rejected the device
  proof and scope. The synthetic broker rejected the Personal session
  for operator access and the proof for both workload identity and
  wallet authorization. Denials triggered zero credential reads and
  zero upstream calls. Independent test credentials succeeded.
- **Storage checks.** The device record and offline copy matched the
  expected fields and contained none of the tested plaintext markers.
  The stored envelope failed to open with an unrelated agreement secret.

These tests used simulated keys and disposable local services.
Physical key protection and hosted qualification remain open.

**Remaining physical qualification.** Test interrupted verification on the phone and qualify the new status and retry controls. Confirm that [approval from the computer](#samsung-qa-9-approval-from-the-computer) offers verification on the locked phone without a reload and that the replacement enrollment unlocks the original item. Verify per-use hardware protection, isolation, removal during a pending unlock and recovery. Complete the A03 matrix below with openWallet absent and unreachable, including the unsupported-device fallback and redacted custody checks. Apple qualification remains deferred. Tasks 3.8 and 3.9 remain open.

| Case | Required evidence |
|---|---|
| A03.1 First use | A new owner sees setup. An existing owner sees the correct account and applicable unlock, approval and recovery choices. A failed lookup neither creates nor replaces a vault. |
| A03.2 Enrollment | Approve the first device after independent unlock and a second device from the first. Deny sign-in alone, wrong-device substitution, cancellation, expired approvals and concurrent replay. Verify one enrollment and unchanged item revisions. |
| A03.3 Return and lock | Verify the hosted SSO callback returns to the initiating app. Unlock the original synthetic item without a passphrase using each supported biometric or PIN method. Verify refusal and fallback, background and idle lock, manual lock, sign-out, expiry and renewal without silent unlock. |
| A03.4 Isolation | Reject cross-account, tenant, issuer, origin, device, session and generation substitutions, forbidden fallback and missing provider assurance. A copied profile, cookie or backup cannot unlock another device. Interrupt the last unlock check. Deliver the reply both offline and after reconnect. Require a fresh check in each case. Check offline, shared and broker boundaries separately. |
| A03.5 Loss and recovery | Remove one device during an unlock. Deny late completion and retry while a second device works. Test suspension, deprovisioning, binding removal, recovery with all devices lost, missing recovery, old wraps after rotation and explicit re-enrollment. |
| A03.6 Custody | Inspect redacted outcomes and storage boundaries. Verify that the provider and service cannot decrypt the vault alone, local verification material stays on the platform and no passkey material enters openPass. |

## Standalone directory lifecycle evidence

On December 4, 2026, local HTTPS acceptance provisioned a prebound identity, reconciled concurrent equivalent retries, rejected cross-scope and stale changes, and reduced shared-vault access after group removal. Suspension invalidated the existing session and trusted-browser proof. Reprovisioning required fresh sign-in and preserved the owner's vault. The backup drill retained the directory revision and retired active admission. [Implementation](https://github.com/opensoft/openPass-code/pull/37).

Chromium verified the previously issued disconnected window, refusal at its 24-hour deadline, and local lock when a suspended browser reconnected and observed the authentication denial. The standalone flow ran without openWallet. Passkey storage remains in openWallet.

On December 8, 2026, Chromium verified the configured 24-hour limit on an already unlocked
disconnected vault. At expiry the browser cleared the revealed field, kept the
renewal notice visible, and refused a second unlock. A different disconnected
browser kept its encrypted edit after reconnecting and receiving an authentication
denial. The HTTPS fixture verified that another tenant could keep its existing
session and sign in again during the suspension without access to the suspended
tenant's vault. The directory audit recorded the changes within their own connector
scope. [Offline and tenant boundary implementation](https://github.com/opensoft/openPass-code/pull/72) · [Hosted directory and Chromium acceptance](https://github.com/opensoft/openPass-code/actions/runs/48100509180/job/147601622390)

A04 remains partial for standard SCIM clients, directory discovery and live identity-provider integration.

### Sign-in after directory changes

On December 25, 2026 (Pacific), local A04 checks for task 2.9 used
disposable HTTPS providers, synthetic accounts and isolated SQLite vaults.
The starting points were
[assembly 17d2142](https://github.com/opensoft/openPass/commit/17d2142dea0927929e92aed41774d2d8d7923533)
and [code d412f81](https://github.com/opensoft/openPass-code/commit/d412f81b6eddf719b882505d773fbe312faeca5e).

Before the fix, the service accepted a browser callback started before
provisioning. It also accepted a pending Android return after suspension
and reactivation. The simulated phone reproduced the latter with openWallet
absent and unreachable.

- The corrected service refused the old callback, a sign-in begun during
  suspension and the old app return and its replay. Each returned HTTP 401
  without a vault session cookie. A suspended account received no app code.
  A second SQLite connection suspended and reactivated the account during
  token exchange. Only a new sign-in succeeded.
- A group removal, an identical retry and a rejected stale revision left a
  valid Android return usable once. Suspending one tenant's member left
  another tenant's pending sign-in usable. The connector tests verified
  group restrictions, audit counts, session invalidation and retirement of
  offline enrollment, shared access and item links.
- The browsers kept the encrypted offline edit when reconnection revealed
  the suspension. The previous 24-hour window expired both during use and
  on simulated resume. After reactivation the pending provider page showed
  **Could not sign in** and offered a fresh attempt.
- The simulated Android app held an approved Work return while the connector
  suspended and reactivated the user. The app explained how to restart.
  The external browser stayed signed out. On web and simulated Android,
  fresh sign-in reached locked Personal. A separate unlock recovered the
  original password and history showed only revision 1.

| Local Windows client | Coverage | Passed |
| --- | --- | --- |
| Chromium 159.0.8154.6 | Directory lifecycle, offline policy and configured SSO | 6/6 |
| Edge 159.0.4402.78 | Same web cases | 6/6 |
| Firefox 159.0 | Same web cases | 6/6 |
| Simulated Android bridge in Chromium 159.0.8154.6 | Work return, suspension, device recheck and SSO retry | 8/8 |

Node 24.21.0 and Playwright 1.65.2 ran each case without openWallet
and with an enrolled wallet unreachable. For the first command, set
`OPENPASS_TEST_OFFLINE_BROWSER` and `OPENPASS_TEST_WALLET_BROWSER` to
`chromium`, `msedge` and `firefox` in turn. Run the second with Chromium.

```sh
node --test --test-concurrency=1 \
  --test-name-pattern='enforces the offline window|approved SSO|online-only policy suspends' \
  tests/browser/standalone-accessibility.mjs
node --test --test-concurrency=1 \
  --test-name-pattern='Android rejects a pending Work|Android device trust across directory suspension|Android recheck failures and recovery|Android retries configured SSO' \
  tests/browser/trusted-devices.mjs
```

On Linux, Node 24.24.0 passed type checking and 180 tests with zero
failures. The opt-in SSH loopback case was skipped. The 70 focused
passes overlap with this suite and cover directory access, organization
policy, employee custody, backup, reporting, providers, OIDC, trusted
devices and the QA profile. The 416 tracked code files yielded
`142540e2f689d13ad37c3f836fbc0d961b1528563b0e3f18a9fe751958c31b2f`
using `git ls-files -z | xargs -0 sha256sum | sha256sum`.

Task 2.9 remains open for broader qualification. At RC1, repeat the
interrupted sign-in and explicit retry on a supported browser and a
physical Android phone with a disposable managed account. Confirm the
previous registration cannot unlock the vault and the fresh session
opens only the original account after separate unlock. Passkey storage
remains in openWallet.

## Standalone organization reporting evidence

On December 4, 2026, HTTPS acceptance read organization usage and access-health counts and refused member, cross-organization, and cross-tenant access. The subscriber retried from the same checkpoint and received the same event IDs. The feed included selected directory and organization actions and current managed-vault activity. The tests excluded private item activity, pre-policy shared-vault activity, credential payloads, and actor and resource identifiers. Backup acceptance preserved available event IDs and refused a cursor beyond the restored snapshot. [Implementation](https://github.com/opensoft/openPass-code/pull/38).

Chromium exercised the Reports page through Organization, confirmed aggregate counts and refusal for a regular member, and verified that sign-out cleared the report. The standalone workflow preserved browser-only credential health and openWallet passkey custody.

The standalone collector used the authenticated HTTPS feed and a disposable SQLite database. An interrupted fetch and a forced partial-page write failure left the prior checkpoint intact. Reopening the collector resumed from that checkpoint and stored each event once. It refused reuse of the database for another feed, a cursor rejected by the server, and an event with a value outside the redacted contract. The documented CLI ingested the scoped feed and reported counts. The tests found no bearer credentials or selected private values in the SQLite file or CLI output. [Collector acceptance](https://github.com/opensoft/openPass-code/pull/69), [hosted acceptance and Chromium report tests](https://github.com/opensoft/openPass-code/actions/runs/48093882266/job/147574611496).

A05 remains partial for organization-wide credential-health reporting, scheduled exports, and qualification with live SIEM providers.

### Reports after an account change

On December 26, 2026, an isolated A05 candidate based on assembly
989a191466caa14d42fc56536740a800969ca9b1 and [code PR #138](https://github.com/opensoft/openPass-code/pull/138)
(final code head 591f4d0776bdf2cebf34389569ad8522d5819246) used disposable
local accounts, vaults, identity providers and subscriber databases. The
report page had previously allowed a refresh after an account change
to display another tenant's figures, retained figures after expiry and
hid its retry control on a service error.

The candidate clears counts on a failed refresh, session expiry,
sign-out request or refused original session. It stops polling after
authorization fails, ignores a delayed response and keeps a
keyboard-accessible retry for a temporary service error. A Personal
login remained at revision 1, with unchanged encrypted data, during
report tests with openWallet absent and with its enrolled adapter
unreachable. The report contained five zero organization counts in
those Personal-only fixtures. Narrow reflow and automated
accessibility checks passed on the retry screen.

Seven focused report-page checks passed in each of Windows Chromium
159.0.8154.6, Edge 159.0.4402.78 and Firefox 159.0 (21 total).
The baseline Chromium organization policy test passed separately.
Linux browser execution did not reach assertions because the WSL
image lacks libnspr4.so; no Linux browser pass is claimed. User testing of
account changes, expiry and keyboard retry remains deferred to RC1.

### Daily organization activity exports

The isolated candidate's Linux collector tests used a disposable
HTTPS feed and SQLite database. Ten focused tests passed, including
date boundaries, a 21-page backlog, overlapping collectors,
conflicting event IDs, a regressive cursor, an incomplete feed,
a failed output write, a private mode 0600 report and an identical
retry. Type checking passed with Node 24.24.0. The full Linux core
suite passed 188 tests, with one optional test skipped and zero failures.
The scheduler wrapper
was invoked directly; no scheduler was installed and no live
subscriber was contacted.

The export contains only a completed UTC date and four scoped counts:
successful shared item-list reads, successful shared item writes,
denied shared access and directory suspensions. Personal vault data,
actor identifiers and credentials are excluded. An output error or
incomplete pull produces no report. The collector keeps its durable
checkpoint and the wrapper refuses a conflicting or more-permissive
existing file.

On December 27, [hosted code run 52074826846](https://github.com/opensoft/openPass-code/actions/runs/52074826846)
passed on code head 591f4d0776bdf2cebf34389569ad8522d5819246.
The required core, Windows desktop, Chromium account and simulated
Android, Edge, Firefox and Android provider jobs passed. The dedicated
A05 report steps in Edge and Firefox passed; Chromium's full
accessibility suite also passed. [Code SonarCloud](https://sonarcloud.io/dashboard?id=opensoft_openPass-code&pullRequest=138)
passed. Apple jobs were skipped under the current release policy.
The first Firefox run hit its ten-minute job limit; a later run
exposed two eight-second fixture waits in the existing SSO cases.
The final run passed after extending those waits without dropping
assertions. No live identity provider or SIEM was contacted.

Task 2.9 remains open. Organization-wide credential-health reporting,
a configured collector host, live SIEM provider qualification and
RC1 user testing remain open. No QA vault, live pilot or store
publication was involved.

### Linux daily report host template

On December 27, 2026, the isolated code candidate added a systemd
service and UTC timer template for one redacted subscriber feed per
instance. The service runs under a dedicated non-login account with a
private state directory and receives its token through systemd's
protected credential file. It does not put the token in the environment
or command line. The existing exporter retains its refusal to publish
an incomplete or conflicting daily report. `systemd-analyze verify`
accepted the service and timer, and `systemd-analyze calendar` resolved
the next 01:15 UTC trigger. This validates the template syntax only;
no host, token, live feed or SIEM was configured. Task 2.9 and A05
remain open for host installation, a completed scheduled run, backfill
and live SIEM qualification.

The published [code PR #139](https://github.com/opensoft/openPass-code/pull/139)
at `c42a3d7237cd1418e36cd838937ce81301856305` passed the full
[non-Apple hosted run 52078344964](https://github.com/opensoft/openPass-code/actions/runs/52078344964),
including the new Ubuntu systemd validation step. Core, Chromium
accounts and simulated Android, Edge, Firefox, Windows desktop and the
Android provider build passed. [Code SonarCloud](https://sonarcloud.io/dashboard?id=opensoft_openPass-code&pullRequest=139)
passed. The [spec draft #119](https://github.com/opensoft/openPass-spec/pull/119)
passed strict hosted OpenSpec validation and [spec SonarCloud](https://sonarcloud.io/dashboard?id=opensoft_openPass-spec&pullRequest=119)
on its first head. Apple jobs were skipped under the current release
policy. No physical user acceptance or live subscriber run is claimed.

## Standalone family sponsorship evidence

On December 4, 2026, scoped HTTPS tests use independent issuers and tenant namespaces. They exercise directory activation, a work offer, required personal acceptance, wrong-role and CSRF denial, cancellation, expired and stale offers, and replay-safe directory suspension. The personal organizer keeps the same session, encrypted record, and household roster after work admission ends. An encrypted snapshot restore clears sponsorship links and keeps the protected audit. Chromium verified offer and acceptance in separate profiles with keyboard operation and narrow reflow. The organizer unlocked the same vault after work offboarding. Signing out in a second tab then cleared the benefit page. [Implementation and checks](https://github.com/opensoft/openPass-code/pull/40)

On December 27, 2026, local acceptance added self-service pairing between separately configured accounts. The worker signs in through its configured provider and issues a one-use ten-minute code. A separately signed-in personal bootstrap organizer redeems it. Local tests cover code replacement, expiry, replay, wrong roles, CSRF denial, one-to-one pairing, a separate offer and acceptance, unlinking the pair after policy withdrawal, directory suspension, and preservation of the encrypted personal record. The encrypted backup test confirms restore retires the pairing along with sponsorship state. A Windows Chromium fixture exercised the actual pairing page through issue, redeem, offer, accept and removal controls. The local code suite passed 189 tests with one existing skip, and typecheck and strict OpenSpec validation passed. [Hosted run 52089568634](https://github.com/opensoft/openPass-code/actions/runs/52089568634) passed on code head `d382be8161e24d1fff80183c1d23592859faed02`, including core, Firefox, Edge, Windows desktop, Android build, and both trusted-device suites. SonarCloud passed with zero open new issues. The opt-in Apple, Brave and NVDA jobs were not run. User qualification remains deferred to RC1. [Implementation PR](https://github.com/opensoft/openPass-code/pull/140)

On December 27, 2026, the isolated Personal registration candidate passed local typecheck, strict OpenSpec validation, and the full code suite (190 passed, one existing skip). A scoped HTTPS OIDC acceptance test checks the explicit same-origin confirmation, wrong-origin rejection, ordinary sign-in refusal for an unregistered subject, issuer/audience/nonce refusal without a write, separate tenants for two subjects with the same email, repeated and concurrent registration idempotency, an empty encrypted vault until explicit creation, persistence across restart, encrypted backup and restore continuity, and refusal to register a protected subject. The restored vault remains subject to the normal post-restore travel hold. The [hosted non-Apple run 52141398362](https://github.com/opensoft/openPass-code/actions/runs/52141398362) passed on [code PR #141](https://github.com/opensoft/openPass-code/pull/141): core, Chromium account and Android bridge, Edge, Firefox, Windows desktop, and Android build jobs were successful. [Code SonarCloud](https://sonarcloud.io/dashboard?id=opensoft_openPass-code&pullRequest=141) passed. Apple, Brave and optional Edge NVDA jobs were skipped under the current policy. The provider and browser checks use synthetic fixtures; RC1 user testing and live provider qualification remain open.

A06 remains partial for family-plan billing and conversion, RC1 user testing, and qualification with live providers. openPass works standalone, and openWallet retains passkey custody.

## Standalone support and assurance evidence

On December 8, 2026, the standalone engineering candidate used assembly `3d9d81a043b36f3600187e7f6c346c99b172f04a`, code `e862aa840d97e10da3a4e493136ea03aa99923b2`, and spec `a183fa1079c6044d252b1a62a7b653ed49f640bb`. Windows build 26300 used Node 24.21.0, npm 11.19.0, and Playwright Chromium 159. The lockstep pin and strict OpenSpec validators passed. After installing the locked dependencies, typecheck passed, the code suite passed 125 tests with two SSH and Git signing cases skipped, and all 14 Chromium tests passed. The assessment still needs an independent reviewer and the remaining device and integrated release checks. [Pinned assembly](https://github.com/opensoft/openPass/tree/3d9d81a043b36f3600187e7f6c346c99b172f04a)

On December 4, 2026, the Chromium fixture checked the same-origin help page before sign-in, during provider failure, and when the vault is locked. It verifies keyboard operation, accessibility and 320-pixel reflow, standalone creation and unlock, private escalation guidance, and an explicit public issue navigation without a referrer or payload. The guide loads no vault data and has no support submission form. The release assurance runbook records the exact candidate, artifact identity, profile, control results, protected evidence references, and reviewer signoff. [Implementation and checks](https://github.com/opensoft/openPass-code/pull/41)

A07 remains partial until project-wide private intake is established, a deployment exercises its staffed private support route, and a reviewer independent of delivery and release approval signs an assessment for the released controls. openPass works standalone, and openWallet retains passkey custody.

### Device help while Personal is locked

**December 19, 2026. Tasks 2.9, 3.8 and 5.2. A03.1 and A07.** Local code
`00b167bca507f4b71025719e0dede5fefbb181e8` adds **Help → Device help**.
The guide explains why Personal can lock while the phone stays verified,
how to use the lock beside Personal and when to check the connection or
account. Recovery still requires a previously activated kit and any
configured approval. The guide has no account lookup or support form.

- The [previous run](#waiting-for-the-shared-vault-list) checked the
  address immediately after pressing Enter on **Contact support**.
  The keyboard tests now wait for the exact local address and the
  targeted heading for sign-in, contact, device and recovery help.
  With the vault locked, they check that the saved item is absent,
  return to the lock screen and unlock before reading the item again.
- Before sign-in, after provider refusal and while locked, the fixture
  allows only the guide and its local stylesheet. It checks that the
  callback sends no referrer. An explicit keypress on the public issue
  link opens a simulated project page. The fixture verifies a GET
  without a referrer or request body.
- Both wallet profiles failed to find **Device help** on the earlier
  page. Two separate disposable copies of the new page failed as
  expected. Removing the contact heading’s anchor failed the target
  check, and adding a stylesheet request with a query failed the
  traffic check. Neither modification is in the candidate.

| Local check | Result |
| --- | --- |
| Windows Chromium 159, Edge 159 and Firefox 159 | All six onboarding cases passed with openWallet absent and unreachable. Chromium also passed the work SSO failure and primary sign-in fallback case. |
| Linux Chromium 159 | All 25 accessibility and session tests passed together, including the earlier support failure. The guide reflowed at 320 CSS pixels. |
| Android Home Screen in Pixel 7 emulation | Both cases passed. After a sign-in refusal, tapping Device help reached the correct heading. The retry, background lock and recovery checks passed. |
| Linux desktop | Four cases passed across both wallet profiles. These covered the launcher, recovery and owner approval during a simulated phone unlock. |
| Native Chromium 159 popup | Five cases passed. Navigation, a route change during a read, form replacement, withdrawn permission and a stale revision blocked fill. Save and Update required confirmation and explicit fill matched revision 2. |
| Chrome 120.0.6099.109 | After a dependency download timed out before startup, a clean setup passed the separate Linux case. A simulated popup rejection led to the toolbar shortcut. Navigation, form replacement, stale revisions and permission withdrawal blocked fill. |
| Local service and workflow tests | Type checking, all 151 Node tests including attended SSH on loopback, 26 workflow checks and the synthetic broker exercise passed. |

The engineering runs used Node 24.21.0 and Playwright 1.65.2 with
synthetic accounts. The Android run used browser emulation. The
[Samsung approval display](#samsung-qa-9-approval-from-the-computer),
Windows executable sign-off, staffed support drill, independent release
assessment and hosted checks for this commit remain open.

### Local standalone assessment bundle for 2bf9fe0

**December 19, 2026. Tasks 2.9 and 5.2.** Two local builds from
[assembly base 4dfb164](https://github.com/opensoft/openPass/commit/4dfb164512ff910064b1e206b3c1bf5af9396123)
produced identical source archives. This candidate includes the revised
device help, shared vault readiness checks and Android package tests.
The evidence below was collected after packaging.

| Local input | Identifier |
| --- | --- |
| Untagged assembly object | `5d8e832fdc8112cc71355a707f59f4a09b134247` |
| Code | `2bf9fe0e201544047c67b7620fed709109dccda9` |
| Specification | `242cbc6ef70bf084adc4cd5d0d645f2a814de2f3` |
| Source archive SHA-256 | `a7a2fdd8c222f007496bcb0440481dc47a4448efd0bba0a4d6545170d090116e` |
| Eight-file checksum list SHA-256 | `abc9b8f6c0b3382fe6d88737a3e8c4ac54ad7188598bd11f12bdbf4ec37748e0` |

Both platforms verified the assembly tree, the two gitlinks, leg digests,
543 tracked files, license and manifest. The verifier rejected independent
changes to the archive, assembly commit and manifest. The pin validator,
13 assembly tests and five strict OpenSpec checks passed.

The [earlier Linux run](#local-standalone-assessment-bundle-for-a15944f)
left 18 simulated phone cases unresolved because Chromium reported
offline with only loopback. A private interface with no IPv4 or IPv6
default route let the browser report online without changing the vault's
offline behavior. All 18 cases and the QA renewal case passed in both
the Linux and Windows runs. The service tests used loopback only.

| Test entry point | Result on this archive |
| --- | --- |
| Linux service and broker | Type checking, 151 Node tests, 26 workflow tests and the synthetic broker exercise passed. The attended SSH test used a disposable loopback server. |
| Chromium 159 on Linux | 74 device and session cases passed, including delayed approval, expiry, owner lock, removal, second-phone continuity, travel, incident recovery and verification while locked. The Android bridge was simulated. |
| Web vault and mobile emulation | 55 cases passed across recovery, credential rotation, Home Screen backgrounding, accessible workflows, shared vaults, migration, provider fallback and delayed responses after sign-out. |
| Native toolbar | All five current Chromium cases passed. Chrome 120.0.6099.109 passed a separate toolbar shortcut check after simulated popup rejection. Navigation, form replacement, a stale revision and permission withdrawal prevented filling. |
| Linux desktop | All four launcher and approval cases passed with openWallet absent or unreachable. |
| Windows Chromium | Type checking and 23 focused tests passed, including the 19 common checks, two help cases and two emulated mobile cases. |

The service and client runs used Node 24.21.0 and Playwright 1.65.2.
The eight consumer files matched the archive. Replaying the
[development fixtures](../show-openwallet-passkey-availability/tasks.md#december-18-release-inventory-and-development-replay)
passed 27 lookup cases, the no-provider check, 18 reference cases and
10 handoff outcomes. The [wallet-v1.6 inventory](https://github.com/opensoft/openWallet/blob/b0af7c2ce53d63786a08a20aa3602a6f90345606/contracts/releases/wallet-v1.6.digests.yaml)
still lacks all three artifacts. Passkey custody remains in openWallet.

This local packet leaves the [physical Samsung confirmation](#samsung-qa-9-approval-from-the-computer),
Windows executable, hosted checks, released wallet integration,
independent assessment and staffed support drill open. It did not
change the published assembly or authorize a pilot or release.

### Local standalone assessment bundle for a15944f

**December 19, 2026. Task 5.2 and A07.** This local candidate includes
the travel and owner approval changes made after the previous bundle.
Two builds from [the same assembly base](https://github.com/opensoft/openPass/commit/4dfb164512ff910064b1e206b3c1bf5af9396123)
produced identical source archives. The local untagged assembly object
`d1bd6f3c95340dd4f01c555c69bd08059ad78560` used code
`a15944f3c474c928433c6a3b91651652529402ea` and spec
`48159ecd1e1342c523c13844e6dbd99f2f65d90b`. The source archive SHA-256
was `6a2bca08e2e441997fbb4ef574bbb09bcb4f01e82e34012954e09886f8b27c20`.
The eight-file checksum list had SHA-256
`cd34ce630959bfe66ac29c671c8a0989eea64f2069a6b6a43f68c7f8c0f59572`.

- Both platforms reconstructed the assembly tree and checked both pins,
  542 tracked files, the license, the manifest and all eight checksums.
  The verifier rejected separate changes to the archive, assembly commit
  and manifest. All 13 assembly unit tests and five strict OpenSpec checks
  passed.
- Windows Chromium 159 passed 19 focused checks. A simulated phone
  approved before the deadline found its registration after the pairing
  timer elapsed and stayed locked. An unapproved request expired.
  Removing and re-enrolling one phone preserved the second phone in
  both standalone profiles. Edge 159 and Firefox 159 each passed two
  owner lock cases with openWallet absent and unreachable.
- Linux passed type checking, 26 workflow tests and the synthetic broker
  exercise. Of 150 Node tests, 149 passed and the optional attended SSH
  case was skipped. In the loopback-only Chromium run, the QA session
  check passed and 18 phone cases timed out before enrollment. The
  browser reported offline, so the app hid the enrollment control.

These are local engineering results. The [Samsung confirmation](#samsung-qa-9-approval-from-the-computer)
still needs observation on the phone. Hosted qualification, independent
assessment and a staffed private support drill remain open. This rehearsal
changed no published pins and did not dispatch the pilot.

### Local standalone assessment bundle for 7729325

**December 19, 2026. Task 5.2 and A07.** Two local builds from the same
inputs produced identical source archives. The untagged assembly
`39745e5cf6f6fb2a99d7d93735f00874ddabebfe` was reconstructed in temporary
Git storage from [the assembly base](https://github.com/opensoft/openPass/commit/4dfb164512ff910064b1e206b3c1bf5af9396123)
with local code `7729325227dc68bca7f085ed7f89e0e827557951` and spec
`7bf4d45ff8bd5d1c0956a0918ceea52f4dca8541`. The archive SHA-256 was
`355f439baeb9f6e3bdc59913407260921c5465062364ba222d37dd3d150213f2`.
The offline verifier checked both pins, 542 tracked files, the license
and the manifest on Linux and Windows. It rejected changes to the
assembly commit, manifest or archive in separate tests.

- The packaged source passed strict OpenSpec validation (5/5), type
  checking, the synthetic broker run and all 25 Chromium checks without
  skips. Those checks included help before sign-in, after a provider
  failure and while locked, plus recovery and unsupported wallet versions.
- Two Pixel 7 emulation runs covered an absent and an unreachable
  openWallet. The Java importer checked revisions 1 and 3 in each
  run. The separate QA session renewal, idle lock and provider
  revocation test passed. These runs used synthetic accounts.
- Development fixtures passed 27 lookup, 18 reference and 10 handoff
  cases. The published `wallet-v1.6` inventory still lacks all three
  contract files. Integrated release qualification remains open.
  Passkey storage stays in openWallet.

The private review packet contains the source, verifier, engineering
results and an unsigned assessment form. The rehearsal did not publish
a release or change the assembly pins on main. A staffed private support
drill and independent assessment of the proposed release are still due.
The emulated checks cannot establish physical device or hosted installer
acceptance.

### Account device approval across rollback

**December 22, 2026 UTC. Task 5.2.** Eight local browser cases passed.
Each used the [pinned service](https://github.com/opensoft/openPass-code/commit/ef0159c71f70205274c3b10a43e5b90304580bdc)
and its own web assets, upgraded to the local account-device candidate,
rolled back to the pin, then upgraded again. Each phase used the same
disposable database, origin and Work identity. Two simulated Android
profiles held separate keys. All four cases passed with openWallet
absent and again with an unreachable adapter.

On rollback the earlier vault-only phone could still read its saved
login. The linked phone had no device unlock action. The service listed
its grant as ineligible unless already revoked. Every service switch
invalidated the checked session. On return, verifying a phone left
Personal locked.

| Decision | Result after upgrading again |
|---|---|
| Retain the Personal grant | Fresh verification made a separate device unlock possible. |
| Remove the grant during rollback | Account verification worked. Personal required its passphrase. |
| Recover with the emergency kit during rollback | Both grants retired. The replacement passphrase opened Personal. |
| Revoke the linked account device before rollback | The old grant stayed absent. Registering the phone again gave no Personal access. |

The single encrypted login stayed identical at revision 1. Only emergency
recovery changed the vault key record. A separate service test restarted
twice with a synthetic copy in the early preview format. The service
tagged the unmarked grant once and preserved its signed record. Existing
vault-only scopes remained unchanged.

All 26 selected browser regressions passed on the candidate, including
the separate-profile, backup, binding replacement and directory cases.
Type checking and three Android header tests passed. The full Node run
passed 153 tests and skipped the opt-in SSH session test. Physical
hardware, hosted qualification, backup restore and independent release
assessment have separate evidence requirements.

### Phone kit activation across a service rollback

**December 22, 2026 UTC. Tasks 2.9, 3.9 and 5.2.** All six kit cases
and eight existing [account rollback cases](#account-device-approval-across-rollback)
passed locally. Each used the service and web assets from the
[code pin](https://github.com/opensoft/openPass-code/commit/ef0159c71f70205274c3b10a43e5b90304580bdc)
in [assembly 6fa55df](https://github.com/opensoft/openPass/commit/6fa55dff3a14964be84a4a5218a1768abb25209f),
then the local candidate, the pin again and finally the candidate.
The tree digest matched all 398 Git entries. The 151 exported source,
extension and package files matched their Git blob IDs. The final run
installed the earlier service's own locked production dependencies.

Each disposable vault started with a passphrase kit, a vault-only phone
and one synthetic login at revision 1. A second simulated phone enrolled
on the candidate and received a separate Personal approval. Each decision
ran with openWallet absent and with its lookup unreachable.

| Decision | Result on rollback and return |
| --- | --- |
| Activate by phone and retain the kit | Only the renewed grant remained. The older service kept that grant ineligible and accepted the original passphrase. After upgrading again the phone needed a fresh sign-in, verification and a separate unlock. |
| Activate and recover on the older service | The superseded code failed before a write. The phone-generated code recovered the vault. Recovery ended the other session and consumed the kit. The old passphrase failed and the replacement worked. |
| Stop after confirming the saved copy but before activation | Generating the proposed kit preserved the original key record and both permissions. The older service rejected the proposed code before a write and recovered with the prior kit. |

The encrypted login stayed byte-identical at revision 1. After both
recoveries, upgrading again brought back neither the consumed kit nor
a retired Personal permission. The test used simulated device keys and
system prompts. It does not complete signed-phone task 3.13.

### Lost kit activation reply across rollback

**December 23, 2026 UTC. Task 5.2, standalone local regression.** The
candidate used [code 6fb939a](https://github.com/opensoft/openPass-code/commit/6fb939adee738c67f4f4d5d80960da6dc682429b)
with local changes to the browser tests and the workflow test count.
Each run used one disposable database across the earlier service, the
candidate, the earlier service again and finally the candidate. Each
version served its own client and used its own locked dependencies.

| Earlier version | Exported source, extension and package files matched to Git | Passed |
| --- | ---: | ---: |
| [Published beta](https://github.com/opensoft/openPass/releases/tag/v0.2.0-beta) at [5b623b2](https://github.com/opensoft/openPass-code/commit/5b623b2697f8c5dccca409cc67e2a34dcb1d045d) | 150 | 18/18 |
| [Assembly 6fa55df](https://github.com/opensoft/openPass/commit/6fa55dff3a14964be84a4a5218a1768abb25209f) at [ef0159c](https://github.com/opensoft/openPass-code/commit/ef0159c71f70205274c3b10a43e5b90304580bdc) | 151 | 18/18 |

All 161 corresponding candidate files matched. Each suite covered four
account decisions and five kit cases with openWallet absent and again
with its lookup unreachable. The four new cases in each suite interrupted
a phone replacement on either side of the activation commit.

- Before commit, the previous kit and both permissions survived. After
  commit, only the renewed Personal permission remained.
- Both earlier versions accepted the original passphrase and left the
  account-linked permission unavailable for phone unlock. After the
  upgrade, sign-in, verification and a separate phone unlock succeeded.
- The visible active ID matched the original copy before commit and the
  replacement after commit. Activation was no longer offered. The
  identified copy recovered the same encrypted login at revision 1.
  The old passphrase failed after recovery and the new passphrase worked.

Node 24.21.0 and Chromium 159 ran `tests/browser/trusted-devices.mjs`
with `OPENPASS_TEST_ROLLBACK_ROOT` set to each earlier version and the
filter `^Android (account|kit) rollback `. The four same-version
interruption tests, 20 service tests for device trust, assurance and
backup, and TypeScript checks also passed. The local workflow now
requires at least 18 passing rollback tests against the assembly pin.
This evidence uses simulated Android prompts. The [physical checks](#samsung-kit-cancellation-activation-and-recovery)
remain deferred to final release testing.

### Device approval across a beta upgrade and rollback

**December 19, 2026. Tasks 2.9, 3.8, 3.9 and 5.2.** Six local cases
passed on Windows with Node 24.21.0 and Chromium 159.0.8154.6. Each
started from the [published beta](#published-standalone-beta-source-verification),
switched to the [packaged candidate](#local-standalone-assessment-bundle-for-2bf9fe0)
and returned to the beta on the same disposable database. The origin,
account and provider stayed fixed. Separate browser profiles represented
the owner and a simulated Android phone.

The primary provider could not review the Work provider's request for
the same account (HTTP 403). An owner signed in through Work approved it.
The upgrade occurred **before the phone checked approval**. Both browser
sessions and the phone session ended. Tapping **Check approval** returned
the old page to sign-in. One Auth Tab redemption recovered the registration
with Personal locked. Verification and cancelling unlock preserved the
registration and its empty last-use time. A fresh unlock opened revision 1.

| Action before returning to the beta | Result with openWallet absent and with an unreachable enrolled adapter |
| --- | --- |
| Keep the approved phone | The same registration and last-use time survived. Verification kept Personal locked. A fresh unlock updated last use. |
| Remove the phone on the computer | The phone session ended. After rollback there were zero registrations. The original vault passphrase still worked. |
| Recover with the beta emergency kit on a second phone | Recovery ended the original sessions. Rollback preserved the replacement key wrap and zero registrations. The old passphrase failed and the new one worked. |

In every case the owner and phone opened the original password and saw
only revision 1. The encrypted item row matched throughout. The local
supplement compared the loaded device controls with the packaged files
and checked the vault, device and item rows across both restarts. Its
test module SHA-256 was
`55c4122a3c8625f6558f9beb9060b3af1bc9b5827357bef4549924b22a535dc4`.
The [Samsung screen check](#samsung-qa-9-approval-from-the-computer),
signed app updates and hosted qualification remain separate.

### Standalone upgrade from v0.2.0-alpha

On December 17, 2026 the [published alpha](https://github.com/opensoft/openPass/releases/tag/v0.2.0-alpha)
and local code `9ba573cd7366eef9f669065358d9dafb8e798e2b` were tested on
Windows using Node 24.21.0, Chromium and the simulated Android interface.
The [alpha tag](https://github.com/opensoft/openPass/tree/2206e7d3c39dfa1b9d78c3756a4fbb690efbaaf7)
resolved to the assembly with code `2350e72` and spec `7486c94`.
The downloaded source matched the GitHub digest and published checksum.
Repacking all 492 Git files in tree order with the verified modes, timestamps,
license and manifest reproduced the exact gzip bytes and SHA-256
`497c4755eb3c721591683b5b2701645503663dcdb000be0e4feff8a7ad5661a2`.

The local rehearsal used the released service and web files to save a
synthetic login, activate an emergency kit and approve a phone from a
separate browser. The candidate then opened the same stopped service's
SQLite database with the same origin, issuer and account. Two runs passed,
first with no openWallet adapter and then with an enrolled adapter whose
lookup was unreachable.

| Check | Observed on both runs |
| --- | --- |
| In-place startup | Both old sessions returned HTTP 401. The vault ID and wrapped key, encrypted item at revision 1, single enrollment and last-use timestamp matched before and after the restart. |
| Previous phone interface | Fresh sign-in returned to a locked vault. Cancelling authentication sent no completion and left last use unchanged. A fresh device unlock opened the original login without requesting a verification-only proof. |
| Updated phone interface | The same keys verified while Personal stayed locked. A manual recheck left the item, enrollment and last use unchanged. A separate authenticated unlock showed the same password at revision 1. Manual lock kept the green indicator. |
| Owner access and recovery | The original passphrase worked after the upgrade. Recovery with the alpha emergency kit retired registration and prior sessions. The old passphrase failed and the new one opened the original item. |
| Encrypted alpha backup | A restore to a separate database remained held at startup and after an incorrect release digest. With the trusted digest and the personal travel hold cleared, the snapshot passphrase opened revision 1. No trusted device was restored. |

The alpha and candidate used identical dependency manifests and lockfiles.
The operator procedure and client matrix are in `docs/standalone-vault.md`
at local documentation commit `32f20f0`. These checks cover a local
service upgrade with disposable profiles. They leave signed app updates,
physical prompts, other clients and hosted qualification open. No beta
descriptor or tag was created.

#### Shared rotation and migration across the alpha upgrade

On December 17, 2026 we upgraded the same published alpha to local code
`32f20f0e242b6842cadfd90fccf0e06bd5851f21` on Windows with Node 24.21.0.
All six local runs passed. Chromium 159.0.8154.6, Edge 159.0.4402.55
and Firefox 159.0 each ran once without openWallet and once with
it unreachable. Each run used two disposable accounts and browser profiles
restricted to loopback. Firefox accepted the test certificate in its
disposable context.

- **Removal before upgrade.** Removing the shared editor cleared the
  revealed password on the next access check. The editor lost read access
  and the owner could no longer write. We restarted on the same database
  before rotating the key. Both old sessions returned HTTP 401. After
  sign-in the removed editor still received HTTP 403 and the owner's
  write still returned HTTP 409.
- **Rotation after upgrade.** The replacement key opened the same item at
  revision 1. The old code failed to open the new key, the old key failed
  to decrypt the rotated summary and password, and a generation 1 write
  still returned HTTP 409. The owner's next edit reached revision 2 with
  the original password. The removed editor still had no access.
- **Migration.** Alpha imported a login and directed the synthetic passkey
  to openWallet. Retrying on the candidate preserved both Personal items
  at revision 1 and the single encrypted import receipt. Retrying after
  editing the title kept the edit. The passphrase-confirmed export held
  exactly the two expected logins and excluded the passkey marker.

The sampled browser request bodies, database and write-ahead log contained
none of the tested plaintext passwords, passphrase, shared codes or passkey
marker. Hosted checks and independent acceptance remain open.

### Standalone engineering review at 2206e7d

On December 16, 2026, two untagged builds of [assembly 2206e7d](https://github.com/opensoft/openPass/commit/2206e7d3c39dfa1b9d78c3756a4fbb690efbaaf7) produced source SHA-256
5e1df268b0f3cd161d9d1cfe3fb0236eaadce14da5e306be791316950c302f4b.
The archive reproduced all 492 tracked files and modes for the assembly, [code 2350e72](https://github.com/opensoft/openPass-code/commit/2350e7232529cb461443e05855d34908c71f8b70) and [spec 7486c94](https://github.com/opensoft/openPass-spec/commit/7486c940c14a6ec74c9eb63bf79587991e808d94). Verification reconstructed all three Git trees, both gitlinks and both manifest digests. The archive also includes the code license and a source manifest. All 393 extracted test inputs matched after the run.

- On Windows build 26300 with Node 24.21.0, the locked install, TypeScript and 145 Node tests passed. The [Ubuntu job](https://github.com/opensoft/openPass-code/actions/runs/49807331039/job/153466779340) passed Git signing and the dedicated loopback SSH test skipped on Windows.
- Chromium 159.0.8154.6 passed all 25 accessibility and session checks. The personal workflow timed out twice during offline enrollment in a restricted sandbox. The unchanged case passed in a normal disposable Windows profile, followed by the complete passing run. Two simulated Android cases passed with openWallet absent and unreachable.
- The tests covered the offline deadline and removal, shared-vault write suspension and key replacement, denial with the previous key after rotation, and another backup and restore with the new key. The synthetic broker exercise, 26 workflow fixtures, nine wallet release checks and five strict OpenSpec validations passed.

The checks used disposable accounts and fixtures. Task 5.2 still requires hosted and signed-device qualification, affected service retirement evidence, staffed support escalation and independent assessment. Integrated acceptance requires released wallet inputs. No live pilot was dispatched.

### Combined standalone checks before publication

On December 15, 2026, the local integration run combined the Android build
checks, QA launcher, recovery changes and wallet release checker against
[assembly f56a493](https://github.com/opensoft/openPass/commit/f56a49306510eebd1a81e9aaffa9aa195a484388).
The test used code tree `b9ec9e754bb9948b80e61ef4b7deaa820300d860`.
The cumulative code patch from [f66380e](https://github.com/opensoft/openPass-code/commit/f66380e44556fd439c10a4cf1f2dd0f2785af847)
had SHA-256 `392a4430b6020637258da46f1894e28e482923df3f90acfcc153ba732ad65c2b`.
All 470 tracked input files matched their original hashes after the tests.
This input has no release tag or updated assembly pins.

| Local check | Observed result |
| --- | --- |
| Windows, Node 24.21.0 | Type checking and 143 Node tests passed. The Linux Git signing and SSH cases were skipped. See the [separate Linux run](#linux-signing-and-synthetic-tls-checks) for the same runtime and Node test sources. |
| Chromium 159 on Windows | All 25 accessibility and vault cases passed, including offline access, sharing, independent recovery, QA renewal and provider denial. The 24 incident restore and sign-out cases passed, including retirement of the original offline browser. |
| Native extension on Linux | Three cases passed in Chrome 159.0.8154.6 and one passed in Chrome 120.0.6099.109 using the toolbar shortcut. Both versions refused fill after navigation, a same-document route change, a replaced form, a stale revision and permission withdrawal. |
| Capture on Chrome 159 | With openWallet absent and with an enrolled wallet offline, close and cancel attempted zero writes. Confirming Save and Update produced revisions 1 and 2 on the same item. Explicit Autofill used the exact revision 2 password with no form submission. |
| Android transfer and emulation | Two round trips and eight refusals passed. Both Pixel 7 emulation cases passed. The Java importer verified exports at revisions 1 and 3. A stale selection, lock or permission withdrawal blocked export. |
| Synthetic broker | Six Phase 2 client, four pilot client and 16 private dispatch checks passed. The loopback exercise confirmed versioned custody, request binding, grant loss and revocation, zero upstream contact on denial and correlated redacted audit. |
| Wallet contracts | Six release checker tests passed. The proposed [lookup](https://github.com/opensoft/openWallet-spec/pull/24) and [handoff](https://github.com/opensoft/openWallet-spec/pull/25) artifacts matched their Git blobs and passed 27 lookup vectors, the absent-provider check, 18 reference vectors and 10 handoff outcomes. The [tagged inventory](https://github.com/opensoft/openWallet/blob/b0af7c2ce53d63786a08a20aa3602a6f90345606/contracts/releases/wallet-v1.6.digests.yaml) still lacks all three artifacts. |

Task 5.2 remains open. These synthetic tests used the unpacked extension.
Hosted provider qualification, physical device acceptance, service credential
retirement, the staffed support drill and independent signoff require separate
evidence for the selected release. Integrated acceptance still needs released
openWallet contracts. The private pilot stayed closed.

### Android session retirement after mobile recovery

On December 15, 2026, the Pixel 7 touch fixture ran in Chromium 159.0.8154.6
on Windows with a disposable HTTPS vault and identity provider. It simulated
Home Screen mode and app switching. Each row ran once with no wallet adapter
and once with an enrolled adapter whose openWallet lookup was unreachable.

| Runtime | No adapter | Enrolled adapter offline |
| --- | --- | --- |
| [Pinned code f66380e](https://github.com/opensoft/openPass-code/commit/f66380e44556fd439c10a4cf1f2dd0f2785af847) from [assembly f56a493](https://github.com/opensoft/openPass/commit/f56a49306510eebd1a81e9aaffa9aa195a484388) | Passed | Passed |
| [Combined local candidate](#combined-standalone-checks-before-publication) | Passed | Passed |

Only `tests/browser/mobile-vault.mjs` changed for these checks. The tested
file had SHA-256 `2ae07ed38e3941933acdc45766cf1e9297be8078ca0784d53db5090bc0ed1554`.
The original profile locked in the background and retained HTTP 200 access
to the session and vault after the second profile signed in. Recovery in
the second profile returned HTTP 200. On resume, both reads in the original
profile returned HTTP 401. The original app required sign-in at its next
online check and after reload. The test advanced the browser clock for that
check. It did not measure elapsed revocation time on a handset.

The replacement profile rejected the old passphrase and opened the saved
revision 3 password with the new one. After background lock, explicit
sign-out returned HTTP 200. Reload required sign-in and both reads returned
HTTP 401. Neither signed-out view exposed items or protected fields.
The checked responses specified `no-store`. The fresh profiles had no
service worker registrations or Cache Storage entries. The Java importer
verified Android exports at revisions 1 and 3 in all four runs.

These local results support tasks 2.5, 2.9 and 5.2. Physical fresh installation,
an enrolled-provider outage on the phone and attended sign-out still need
separate evidence. Passkeys remain in openWallet.

### Original profile after emergency recovery

On December 15, 2026, local checks exercised both an absent openWallet
adapter and an enrolled adapter whose lookup service was unreachable.
The cumulative candidate patch against [code f66380e](https://github.com/opensoft/openPass-code/commit/f66380e44556fd439c10a4cf1f2dd0f2785af847)
had SHA-256 `2dfa70b22dd9fa7d4b39e7da43da41853914cb683c08b6eb10830b5f76e1727e`.

After the replacement profile signed in, reloading the original profile
returned HTTP 200 from the session endpoint and offered vault unlock.
After recovery with the active emergency kit, the same endpoint returned
HTTP 401 on reload. The original profile offered sign-in, hid unlock
and contained no login buttons or revealed fields. The replacement
rejected the old passphrase. The new passphrase unlocked the original
saved password exactly. Sign-out persisted after reload.

| Entry point | No wallet | Enrolled wallet offline |
| --- | --- | --- |
| Linux desktop launcher with Chromium 159 under a virtual display | 3 passed | 3 passed |
| Linux web vault in Chromium 159 and Brave 1.100.62 | 2 passed | 2 passed |
| Windows web vault in Chromium 159, Edge 159 and Firefox 159 | 3 passed | 3 passed |

The desktop runs also verified the exact app origin, private profile,
unsafe launch refusals, save, search, lock and unlock. Early attempts
missed the replacement window or recovery confirmation. A diagnostic
recorded 132 refusals at the container's 420-task limit. With room for
896 tasks, the run peaked at 488 with no refusals. The original launch
assertions and timeouts remained in place.

These local results cover online session revocation on reload. They do
not establish immediate revocation of a disconnected offline copy,
Windows executable behavior, system-wide Autofill or physical mobile
acceptance. Passkey storage stays in openWallet.

### Linux signing and synthetic TLS checks

#### Full Linux suite with attended SSH enabled

On December 17, 2026, all 150 Node tests passed with zero skips on the
local candidate `fe175418edb13c747db4c967b963f679cf048f81`. This run covers the
optional SSH case skipped in the earlier Android verification run. The Git
archive had SHA-256 `949823083b1a3798f8ae8246db40950c5937c9a8880d20a568b4a81afa97708b`.
All 374 tracked files matched after testing.

The disposable Ubuntu 24.04 container had only a loopback interface. With
Node 24.21.0 and OpenSSH 9.6, the tests refused unattended use, cancelled
before connecting, rejected a changed host key and opened one approved
session without agent forwarding. Removing the selected identity prevented
another connection even though the agent retained a second authorized key.
The test verified the audit outcomes and the absence of key material and
agent paths in the audit. Git signing required the approved tree and key.

Type checking, the 26 workflow checks and the synthetic broker exercise
also passed. This local task 5.2 result leaves the hosted checks, release
approval and live pilot gates unchanged.

#### Earlier Linux signing and TLS evidence

On December 15, 2026, the local QA candidate passed all 145 Node tests in
a disposable Ubuntu 24.04 container with only loopback networking. The
cumulative patch against [code f66380e](https://github.com/opensoft/openPass-code/commit/f66380e44556fd439c10a4cf1f2dd0f2785af847)
had SHA-256 `c321f9fd728dcfd32a8bd65b7c1a55d13d8ef0aa7f10c22dab5ae5536e67f8b5`.
The run verified all 325 source files before and after testing.

- Node 24.22.3, Git 2.43 and OpenSSH 9.6 verified approval for the exact
  Git tree and agent key. SSH refused a changed server key and refused a
  connection after removal of the selected identity, even with a second
  authorized identity still loaded. The session received no forwarded agent.
- Type checking and 143 tests passed on Windows with Node 24.21.0. The
  two skips were the Git signing and SSH cases covered on Linux.
- Earlier Linux attempts failed in different tests during TLS setup.
  A diagnostic recorded a clock rollback of about two seconds and five
  early-certificate rejections in 2,700 handshakes. An operator enrollment
  error and a synthetic broker timeout also occurred in earlier runs.
  Their cause remains unconfirmed. Both passed on the final run with
  the original timeouts.
- The disposable OpenSSL certificates now start one minute before issuance,
  matching the Windows OIDC fixture. All 2,700 repeat handshakes passed.
  A separate verification at simulated times accepted a three-second
  rollback and refused a two-minute rollback and expired certificates.
  Wrong-purpose and wrong-host checks also refused access. Production
  trust and certificate verification did not change.

This covers local regression checks for task 5.2. Hosted qualification,
independent assessment and release approval remain open.

### Native QA popup through session renewal

On December 15, 2026, a local Chromium 159.0.8154.6 rehearsal exercised the
native toolbar with the QA profile. It used a disposable browser profile,
a pinned loopback certificate, a synthetic provider and a simulated clock.
The fixture bound the extension to the synthetic vault and pregranted a
single synthetic login site in the test copy. The user-facing site approval
still went through the popup. The staged manifest had no pregranted sites.

Two runs with a copy of an older local QA package failed before the first
fill. A diagnostic run recorded an unlock notification followed 738 ms
later by an empty reply to an earlier state request. The reply overwrote
the new state. Replacing just the worker's state read and connection
handlers with the current implementation made the flow pass. The current
worker keeps newer state notifications. Rebuild the QA extension from
the reviewed source before the hosted run.

- The source fixture and the package generated by the QA builder both
  opened the native 480 CSS pixel popup without horizontal overflow.
  The vault editor saved and updated a synthetic login. The test confirmed
  revisions 2 and 1 before opening the toolbar.
- Successful renewal left the idle vault locked and the picker hidden.
  After unlock, toolbar Autofill matched the username and revision 2
  password exactly. The form recorded zero submissions.
- Revoking renewal cleared the badge, hid the picker and left both cleared
  fields empty. The staged package also passed a fresh sign-in followed by
  explicit sign-out. The session endpoint still refused access after reload.
- Type checking passed. The local Windows suite passed 142 tests and
  skipped Git signing and SSH. All nine staged runtime files matched the
  reference fixture byte for byte. The builder refused mismatched origins,
  an incorrect public key, reuse of the loopback identity and overwrite of
  existing output.

The synthetic run did not access the hosted provider, exercise a real
site permission dialog or load an item from the Chrome Web Store. Hosted
acceptance and release signoff remain open under task 5.2.

### Standalone QA session and restore checks

A local Windows run on December 15, 2026 combined the opt-in QA launcher,
the [shared restore check](#shared-writes-after-backup-restoration) and the
two separate accessibility cases. The base was [code f66380e](https://github.com/opensoft/openPass-code/commit/f66380e44556fd439c10a4cf1f2dd0f2785af847).
The local code patch had SHA-256
`748dcea5209237542838e746174e0f881cfd12bba4753674a17db15e761d92a6`. The pinned assembly does not include it.

- Node 24.21.0 passed type checking and 141 tests. Windows skipped the
  Git signing and SSH tests. The standalone session ended at its original
  deadline. A separate QA case refused a newly signed assertion when the
  required provider authentication was over five minutes old.
- Chromium 159.0.8154.6 passed all 24 standalone accessibility and vault
  cases, including recovery with no wallet and with an enrolled wallet
  unavailable. A separate run of the QA session test passed on the same
  browser. These are the two files selected by `npm run test:a11y`.
- A disposable provider first refused sign-in. The signed-out Help link
  worked and the protected session endpoint returned 401. A fresh sign-in
  allowed the owner to create a vault. After 301 seconds of simulated idle
  time, the session renewed, the vault remained locked and the passphrase
  field was empty. The owner unlocked it again. With keyboard activity
  keeping the vault open, provider refusal at the next renewal cleared the
  unlocked view, returned to sign-in and left the session endpoint at 401.

The test used loopback HTTPS, a browser-scoped certificate pin, a simulated
clock and a synthetic extension identity. It checked the browser binding.
It did not exercise the installed draft extension or the hosted identity
provider. The hosted deployment, private support drill and independent
assessment still require separate evidence for task 5.2.

### Local QA launcher rehearsal for standalone Help

On December 15, 2026, a local patch against
[code f66380e](https://github.com/opensoft/openPass-code/commit/f66380e44556fd439c10a4cf1f2dd0f2785af847)
exercised the QA launch and support paths on loopback. The tested code patch
had SHA-256 `4e5525f35042653f003891ab735b4f70df8b1061fe50ec5f15a237bd5c1d2e20`.
The pinned assembly did not include this patch.

- The packaged launcher refused the hosted configuration without a separate
  matching approval file. The synthetic QA host served Help before sign-in,
  returned 401 for protected access and served the configured extension binding.
- A simulated provider exercised concurrent renewal, rotation of the refresh
  token, outages, invalid assertions, account changes, denied renewal and
  sign-out during renewal. A simulated clock confirmed a fixed 24-hour QA
  session limit. Standalone access ended at the original assertion expiry even
  when the provider offered a refresh token. The vault lock policy did not change.
- Type checking passed. Windows passed 139 tests including five profile tests.
  The SSH and Git signing cases were skipped on that host. Six Chromium cases
  passed for session loss, provider fallback, onboarding and recovery with
  openWallet absent or an enrolled wallet offline as applicable.
- A separate Chromium 159 loopback check confirmed the signed-out guide at
  360 pixels, help after a refused provider sign-in, and recovery through a
  fresh synthetic sign-in to the vault creation screen. The test browser
  pinned a disposable certificate. No device trust change was needed.

The hosted guide still returned 401 before sign-in on the existing deployment.
Task 5.2 remains open. Verify the reviewed build in the authorized QA deployment
with the actual provider and draft extension. The private escalation drill,
independent assessment and integrated release checks still need separate evidence.

### Sign-in help with a single provider

The single-provider web vault at [4605b33](https://github.com/opensoft/openPass-code/commit/4605b339455ea1ea7ad230cea1208be9c4c5b581)
returned JSON on a refused browser sign-in. A local fix based on that commit
passed 13 checks on Windows with disposable accounts. The tested code patch
had SHA-256 `83823435a40d3b400f90baaeb1f6d476b7a7ffd60b5af3de15b010552a005bc8`.

| Browser | Sign-in help | Emergency-kit recovery | Additional check |
| --- | --- | --- | --- |
| Chromium 159.0.8154.6 | Both wallet states passed | Both passed | Configured provider and primary fallback passed |
| Edge 159.0.4402.55 | Both wallet states passed | Both passed | No additional case |
| Firefox 159.0 | Both wallet states passed | Both passed | No additional case |

Each browser ran with openWallet absent and with an enrolled adapter offline.
A refused sign-in (401) led to local help and private support guidance.
A provider outage (503) offered a fresh sign-in. Neither failure opened
the vault. The page omitted provider details, fit a 320-pixel viewport
and kept the callback URL out of the help page's referrer. A direct API
request still returned JSON. After retry, the user could create a vault,
save a login, lock, read recovery help and unlock again.

The Chromium fallback and Edge recovery cases each timed out once during
overlapping runs. Both passed separately and in the full serial rerun with
unchanged time limits. These are local engineering checks. The public issue
link used an intercepted destination. No support request was sent.

#### Recovery after a refused sign-in on two more clients

Four additional local checks used the same sign-in patch. Windows Edge
159.0.4402.55 ran headless in app mode with keyboard input. Chromium
159.0.8154.6 emulated a Pixel 7 touch browser. Both passed with openWallet
absent and with an enrolled adapter offline.

Each owner saved a synthetic login, activated an emergency kit, locked the
vault and closed the original profile. In a fresh profile, a refusal (401)
and an outage (503) left vault access closed. A retry reached the unlock
screen. The sign-in and recovery help pages requested only local static
content. The owner recovered with the activated kit, verified that the old
passphrase failed and reopened the exact login with the new passphrase.
Sign-out persisted across reload. No external page requests were observed.

The first probe stopped because its separate HTTP client did not trust the
temporary test certificate. The rerun verified both access denials through
the browser using the fixture's certificate pin. No product change was
needed for the rerun. Physical phone, packaged desktop launcher and staffed
escalation acceptance remain separate.

### Standalone code archive 93ef5fe

**December 17, 2026. Local task 5.2 checks.** The archive of
`93ef5feea8f97c27f37078b0c51b8814dfc7f60c` contained 374 tracked files.
Its SHA-256 was
`bb5ebd23d22d8045958eb818416f92e9392e27132ff3cfc242de8bbde8dfc366`.
Both environments used Node 24.21.0 and npm 11.19.0. Source hashes
matched after testing. The assembly still needs to pin a reviewed candidate.

| Local check | Result |
| --- | --- |
| Linux with external networking disabled | Typecheck, 26 workflow and verification tests and the synthetic loopback broker exercise passed. The Node suite passed 149 tests and skipped the opt-in SSH server test. |
| Windows Chromium with Android emulation and Java import | Both runs passed with openWallet absent or unreachable. Downloads at revisions 1 and 3 imported correctly. Lock, session replacement and permission withdrawal blocked export. Recovery rejected the old passphrase and sign-out survived reload. |
| Windows Chromium incident restore and sign-out | All 29 checks passed, including personal and shared vault views. |
| Linux Chromium accessibility and QA renewal | 21 of 25 passed. The failures involved account menu focus, health scan, recovery code and a delayed wallet reply. The stalled test worker needed manual cleanup. The clock monitor observed 14 backward steps, with a maximum of 654 ms. |

The [earlier hosted SSH check](https://github.com/opensoft/openPass-code/actions/runs/50159671593/job/154694055623)
passed on `c22c47b2f619e83bef5bf3aad75750a3d23f141b`. That result covers
the earlier revision only.

**Delayed wallet responses.** A disposable copy suppressed one refresh.
The original test reported an unhandled rejection at eight seconds and
was still waiting when a twelve-second watchdog interrupted it. Test
change `b5490e287ac5ab7281cd438db2cd40624a55d2c8` uses the existing
response deadline to end the wait for the intercepted lookup. The same
missing refresh failed at eight seconds and the fixture closed on its own.
The timeout, offline and item-switch assertions remain in place.

With the change, all 25 Windows Chromium checks passed. A focused Linux
rerun passed three of the four cases, including the delayed reply.
Recovery and travel timed out waiting for the managed travel button.
The monitor recorded no backward steps during that retry. See
[managed travel during sign-in](#managed-travel-during-sign-in) for the
reproduction and follow-up runs. Physical Samsung acceptance is tracked
[separately](#a03-trusted-device-acceptance).

### Managed travel during sign-in

**December 17, 2026. Local S07 and task 5.2 checks.** Before this fix,
an administrator could open Managed travel while the vault was loading.
The first lock then discarded a valid response listing the member.
A disposable browser reproduced the missing button by delaying the
vault response and delivering the member list after the lock.

Code `d5c318be139bd637ccfc66ba4320511e1eae3835` still applies travel
restrictions before requesting vault data. It waits for the locked or
restricted view and the session deadline before showing Travel settings.
The regression holds the first vault request. It failed on the previous
code. With the fix, the same diagnostic found the member on the first
expansion. The full workflow exercised personal and managed restrictions,
removal of offline copies and recovery of the original login.

The source archive had SHA-256
`a292e0c7e908d1e2bfb4c065aa94d0682487e33603e9c132108dc9ad5fb27822`.
All 374 file hashes matched. Both platforms ran Chromium 159.0.8154.6
with Node 24.21.0 and the original timeouts.

| Local check | Result |
| --- | --- |
| Windows accessibility and QA renewal | All 25 passed. |
| Linux accessibility and QA renewal | 24 of 25 passed initially, including managed travel. All 25 passed on the identical archive in a fresh container. |
| Windows trusted-device and sign-out fixtures | All 62 passed, including manual lock, rollback during editing and sign-out with delayed responses. Android hardware was simulated. |
| Linux typecheck, workflow tests and synthetic loopback broker | Typecheck, 26 workflow checks and the broker exercise passed. The Node suite passed 149 tests and skipped the opt-in SSH server test. |

The first Linux run lost the Show password button during the malformed
wallet capability test. A monitor saw one 376 ms backward clock step.
A separate Chromium page reproduced the lock with that rollback. It hid
the button and cleared protected fields. The workflow passed after a
fresh unlock. This shows a possible cause of the first failure.
The passing Linux run also saw a 432 ms backward step. The two runs
used the same command, cases and clock protections. The result covers
local Chromium. A stable hosted run, physical Samsung checks and release
approvals remain outstanding.

### Standalone source candidate f56a493

On December 15, 2026, an engineering rehearsal used [assembly
f56a493](https://github.com/opensoft/openPass/commit/f56a49306510eebd1a81e9aaffa9aa195a484388)
with [code f66380e](https://github.com/opensoft/openPass-code/commit/f66380e44556fd439c10a4cf1f2dd0f2785af847)
and [spec ce7bf6a](https://github.com/opensoft/openPass-spec/commit/ce7bf6ac4515794e01938c70fefcc3fbfb4822ee).
The [assembly validation](https://github.com/opensoft/openPass/actions/runs/49397697205/job/152038679447)
used the merged tree. Both leg digests recomputed locally. The unpublished
source archive had SHA-256
`04ca1453cc4f12b01b706346c24aba782b0a14718477cfa991ce439326d24c18`.
All 459 tracked files matched their Git blobs and modes. The assembly
builder included the code license and a source manifest. All 461 extracted
files matched the archive before and after testing.

Windows build 26300 ran Node 24.21.0, npm 11.19.0, Chromium 159.0.8154.6
and Java 21.0.7 targeting Java 17. The locked offline install, type check
after correcting the compiler path and strict validation of all five
OpenSpec items passed. Tests used disposable data.

| Extracted candidate check | Result |
| --- | --- |
| Core tests and broker | 134 tests passed. The [hosted Linux job](https://github.com/opensoft/openPass-code/actions/runs/49397275693/job/152041981642) passed Git signing and SSH, which Windows skipped. All 26 workflow fixture checks passed. After a sandbox process failure, the synthetic broker passed on the host. It verified zero custody reads and upstream calls on denial. |
| Signed-out help | The standalone entry point served the guide and linked to it from the landing page. Both protected APIs refused signed-out access. No provider token request occurred. The separate hosted QA readback returned 401 for the guide and the three public assets checked differed from the candidate. |
| Vault and accessibility | 22 of 23 passed on the initial run. The long temporary profile failed offline setup. Two long profiles rejected cache installation and two short profiles cached all 11 resources. A timed diagnostic on the short path completed offline verification but the combined case exceeded 120 seconds during item-link checks. Separating the personal and multi-account fixtures in a local test change preserved the assertions and allowed 120 seconds per case. The complete local suite then passed 24 of 24. |
| Recovery and sign-out | 19 of 24 passed initially. The five cases affected by process and navigation timeouts passed on an unchanged serial retry. Recovery with openWallet absent and with an enrolled adapter offline retired the previous browser and verified replacements at a synthetic relying service. |
| Android emulation and import | Both Pixel 7 emulation runs passed sign-in refusal, private help, retry, background lock and recovery. The Java importer verified revisions 1 and 3 in both runs. The separate transfer fixture passed two round trips and eight refusals. |

The [merged code workflow](https://github.com/opensoft/openPass-code/actions/runs/49397275693)
passed on its second attempt, including all 23 Chromium vault cases and
24 recovery and sign-out cases. The [expanded workflow](https://github.com/opensoft/openPass-code/actions/runs/49387720831)
passed on its third attempt. All eight enabled non-Apple jobs passed on
the same code tree, including Brave and the three Edge NVDA scenarios.

The pinned consumer passed all 27 lookup vectors, the absent-provider
check, 18 reference vectors and 10 handoff outcomes from the proposed
[lookup](https://github.com/opensoft/openWallet-spec/pull/24) and
[handoff](https://github.com/opensoft/openWallet-spec/pull/25) inputs.
Both Git blob IDs and SHA-256 values were checked. The
[wallet-v1.6 inventory](https://github.com/opensoft/openWallet/blob/0d2ff4a04ed75deafb96b9f5d84aa132ace30211/contracts/releases/wallet-v1.6.digests.yaml)
still omits these three artifacts. The replay cannot establish acceptance
of a released provider.

Tasks 2.5, 2.9 and 5.2 remain open. Keep hosted QA qualification,
physical device acceptance, operational credential rotation, the staffed
support drill, independent signoff and released openWallet integration
separate. No live pilot ran.

### Standalone source candidate 8174570

On December 14, 2026, the engineering rehearsal used [assembly
8174570](https://github.com/opensoft/openPass/commit/8174570b46803eb2284b438275b801d260ab2274)
with [code 5f69f7a](https://github.com/opensoft/openPass-code/commit/5f69f7a92ad214128cf9840231eca9af8944918e)
and [spec 8cd4fe8](https://github.com/opensoft/openPass-spec/commit/8cd4fe85646b0d5891c802b4ab86e6c62aa4a70f).
The [assembly check](https://github.com/opensoft/openPass/actions/runs/49336119686/job/151818304588)
recomputed both tree digests. The local source builder included the code
license and provenance manifest. All 461 extracted files matched the archive
before and after testing. The unpublished archive had SHA-256
`75f8b271fcff6f2ea1c0fd998bfe1f1354f1d46b4ebc9d6c169ffe9cba0e1b3a`.

Windows build 26300 used Node 24.21.0, npm 11.19.0 and Chromium 159.0.8154.6.
The locked offline install, type check and strict validation of all five
OpenSpec items passed. One Node test hit a loopback port conflict during
directory setup. The unchanged retry passed 134 tests with two Linux skips.
The [hosted Linux job](https://github.com/opensoft/openPass-code/actions/runs/49324935952/job/151784206779)
passed Git signing and the dedicated SSH check on the matching code tree.

| Extracted candidate check | Result |
| --- | --- |
| Chromium vault | 23 of 23 passed, including offline expiry, shared key replacement, migration, support guidance and recovery. |
| Incident recovery and sign-out | 24 of 24 passed. The rotation cases used a disposable HTTPS service with openWallet absent and with an enrolled adapter offline. Both cases retired all three credential types and verified the saved replacements after restart. |
| Mobile web and Android import | Both Pixel 7 emulation cases passed. The Java importer verified downloads at revisions 1 and 3 in both cases. Its separate fixture passed two round trips and eight refusal checks. |
| Broker regressions | Six workflow-client tests and the synthetic broker exercise passed with local fixtures. |

The [eight hosted non-Apple jobs](https://github.com/opensoft/openPass-code/actions/runs/49324935952)
passed on the matching PR tree after a dependency download retry. The PR
workflow also needed browser retries. The Android client source tree matches
the [Motorola QA revision](https://github.com/opensoft/openPass-code/commit/84660bd469cfb8051a70ef51092939a10ed7efa1).
The emulator results do not certify a production APK or repeat a device run.

Tasks 2.5, 2.9 and 5.2 remain open. Release qualification still needs the
selected platform artifacts, attended operations and external rotation,
staffed support evidence, independent signoff and separate integrated
acceptance against released wallet contracts. The live pilot stayed closed.

### Packaged source candidate

The December 8, 2026 local source bundle used assembly `d17469544c9609ff1aebc7d01fd26c1c13f3d1c5`, code `97eccd68fc7bf282ec02c35db8afe734e3bef6db`, and spec `405acd87a8ba35ac2d6514cfdaa8fde8260a79ac`. The assembly pin validator passed. The archive contained 389 files and its SHA-256 was `344fe997c6f53de1506887a51b8fba71442855ab3c6e1c561852fc4094af66a4`. This is an unpublished candidate. [Exact assembly](https://github.com/opensoft/openPass/tree/d17469544c9609ff1aebc7d01fd26c1c13f3d1c5) · [Assembly pin validation](https://github.com/opensoft/openPass/actions/runs/48182948940)

From the extracted bundle on Windows build 26300, using Node 24.21.0 and npm 11.19.0, type checking, strict OpenSpec validation, 125 Node tests, all six Phase 2 workflow-client tests, and the configured synthetic broker exercise passed. The broker exercise checked exact-version custody and request binding, grant loss and revocation, zero upstream calls on denial, and redacted audit correlation. Playwright Chromium 159.0.8154.6 passed all 14 browser tests and the separate emulated Home Screen install, background lock, and recovery fixture. The Windows Node suite skipped two Linux-only cases. At the same code commit, the hosted Linux suite passed 126 tests including Git signing and ran the attended SSH fixture in a dedicated step. The hosted Windows job built and exercised the desktop launcher. [Hosted Linux tests](https://github.com/opensoft/openPass-code/actions/runs/48182834412/job/147890055864) · [Hosted Windows tests](https://github.com/opensoft/openPass-code/actions/runs/48182834412/job/147890056205)

The extracted candidate also passed the Chromium lookup and handoff fixture using the disposable openWallet Python provider at `dc080049e2e87ec02704b7eb97403987ad049ffa`. The run covered exact-account linking, expired or retired wallet results, and continued password access. This is development-provider evidence. Task 5.2 remains open for the released integrated profile, remaining platform qualification, and independent assessment. [Pinned openWallet development assembly](https://github.com/opensoft/openWallet/tree/0d2ff4a04ed75deafb96b9f5d84aa132ace30211)

### Published standalone beta source verification

**December 19, 2026. Task 5.2.** The downloaded
[openPass v0.2.0-beta source bundle](https://github.com/opensoft/openPass/releases/tag/v0.2.0-beta)
matched the published checksum
`81c3a4d368a140cc5a5fb7f37a0062d126d67de430c58a19becec66f26c7a492`.
The [tagged assembly](https://github.com/opensoft/openPass/tree/a8cecd7ceb7c331475826693d6bdcdc03a8b7f39)
pins [code](https://github.com/opensoft/openPass-code/tree/5b623b2697f8c5dccca409cc67e2a34dcb1d045d)
and [spec](https://github.com/opensoft/openPass-spec/tree/7bfb4cba66fdf1cf0722db4f59a49be6fa7528a2).
The manifest, both tree digests, the added Apache license and the contents
and modes of all 529 tracked files matched Git.

- On Windows build 26300 with Node 24.21.0, npm 11.19.0 and the locked
  dependencies, `npm run typecheck` and 148 Node tests passed. Windows
  skipped Git signing and attended SSH. Initially npm could not locate
  TypeScript. A shortened search path omitted PowerShell and caused 30
  launch errors. Including both tools fixed the harness without changing
  the source. All five strict OpenSpec checks passed.
- Chromium 159.0.8154.6 passed all 25 web accessibility and session checks.
  The standalone owner could use help after failed sign-in, migrate items
  and recover a login with openWallet absent or unavailable. The tests
  also covered expired sessions in Personal and shared views, offline
  access policy, approved SSO and primary sign-in fallback.
- Both Pixel 7 emulations passed using the Android importer compiled
  from the bundle. With openWallet absent and unreachable, the Java
  importer checked the downloaded login at revisions 1 and 3. A stale
  export was refused. A lock, permission withdrawal or a session change
  blocked delivery. Recovery retired the prior session and the original
  passphrase failed. Sign-out survived reload.
- All 41 Chromium trusted-device checks passed with a simulated bridge.
  These covered removal while verified and locked, sign-in without trust,
  preservation of revision 1 and recovery with openWallet absent or
  unreachable. The beta predates the QA 9 Auth Tab changes.
- All 26 workflow client and dispatch readback tests passed under Linux.
  The synthetic loopback exercise verified grant loss, revocation, exact
  request binding, no upstream calls on denial and redacted audit records.
- The [hosted job at the pinned code](https://github.com/opensoft/openPass-code/actions/runs/50347464764/job/155324119827)
  also passed the Linux suite, attended SSH, native Chromium popup and
  Chrome 120 toolbar fallback steps.

All 529 tracked files still matched after the tests. Local review notes
identify the outputs, UTC times and nine evidence hashes. These engineering
results cover the published source and simulated clients. Signed physical
qualification, a staffed support drill, independent assessment, operational
credential retirement and released openWallet integration remain separate
gates. The pilot stayed closed.

#### Hosted client coverage for the beta source

**Tasks 2.5 and 2.9.** The [expanded run](https://github.com/opensoft/openPass-code/actions/runs/50333714738)
tested [02686c1](https://github.com/opensoft/openPass-code/commit/02686c11def5cd944f83abff95ee0e8bdd87d553).
Its Git tree `fcf537734d849d4a0c6a12c76b823f86e16ff9cd` also belongs to
[the code pinned by the beta](https://github.com/opensoft/openPass-code/commit/5b623b2697f8c5dccca409cc67e2a34dcb1d045d).
The first run failed in [Firefox recovery and sign-out](https://github.com/opensoft/openPass-code/actions/runs/50333714738/job/155267851472)
and [Edge permission announcements](https://github.com/opensoft/openPass-code/actions/runs/50333714738/job/155267852094).
All eight non-Apple jobs passed on the second attempt at the same commit.
The table describes that attempt. Both wallet conditions mean no adapter
and an enrolled but unreachable adapter.

| Entry point | Observed result |
| --- | --- |
| [Windows launcher and Edge app](https://github.com/opensoft/openPass-code/actions/runs/50333714738/job/155276521345) and [Linux launcher](https://github.com/opensoft/openPass-code/actions/runs/50333714738/job/155276593490) | Both wallet conditions passed standalone sign-in, saving and retrieving a login, locking, unlocking and emergency recovery. |
| [Chromium](https://github.com/opensoft/openPass-code/actions/runs/50333714738/job/155276593490), [Brave](https://github.com/opensoft/openPass-code/actions/runs/50333714738/job/155276583505), [Edge](https://github.com/opensoft/openPass-code/actions/runs/50333714738/job/155276624655) and [Firefox](https://github.com/opensoft/openPass-code/actions/runs/50333714738/job/155276521345) web vaults | All four passed migration, onboarding, support routing and login recovery in both wallet conditions. Chromium and Brave each passed 25 web accessibility and session checks. |
| Native browser popups in the same jobs | Chromium passed native popup and Chrome 120 fallback, save, update, fill and refusal of a stale fill after recovery. Brave passed keyboard and pointer confirmation. Edge passed updated-login fill and site permission removal. Firefox filled the updated password without submitting the form. |
| Edge with NVDA | Isolated [permission choices](https://github.com/opensoft/openPass-code/actions/runs/50333714738/job/155276522002), [save and update](https://github.com/opensoft/openPass-code/actions/runs/50333714738/job/155276630551) and [autofill](https://github.com/opensoft/openPass-code/actions/runs/50333714738/job/155276619762) jobs each passed one keyboard and announcement scenario. |
| [Android builds](https://github.com/opensoft/openPass-code/actions/runs/50333714738/job/155276525080) and [mobile browser](https://github.com/opensoft/openPass-code/actions/runs/50333714738/job/155276593490) | Key Check, the provider builds and the transfer input checks passed. Both simulated Home Screen scenarios passed. See the [local APK comparison](#android-autofill-from-the-published-beta) for the matching provider payloads. |

This matrix covers source-equivalent hosted builds. It does not establish
physical device support with an enrolled wallet offline or qualify a
released openWallet integration. The later QA 9 Auth Tab results have a
separate code revision.

### December 12 packaged source verification

Two local builds of the untagged [December 12 assembly](https://github.com/opensoft/openPass/tree/6619eeb282162eea731b1d5dc0ec025596c6ab50) produced identical source archives. The assembly pins [code](https://github.com/opensoft/openPass-code/tree/cc8f1f3c0bb9c4d6d65a45d36180b8a6f2c908f2) and [spec](https://github.com/opensoft/openPass-spec/tree/32da4d28e988b9ad3bf0ca3aa79155d2fc572cdd). The archive `openPass-review-6619eeb-source.tar.gz` had SHA-256 `e98ff9b4e19bd67927e53cd1a2011cda5eeb6c74545a2f72412799839284d74d`. All 445 tracked files matched Git by content and mode. The other two files were the source manifest and code license.

From that archive on Windows, type checking, strict OpenSpec validation, 133 Node tests, 26 workflow and dispatch verification tests, and the synthetic broker exercise passed. Incident restore accepted a replacement passphrase of 256 UTF-16 code units and refused 257, 15, or the original passphrase before leaving a staged database. The two cases skipped on Windows passed in the [hosted Linux job](https://github.com/opensoft/openPass-code/actions/runs/49030046300/job/150811624494) at the pinned code revision. Git signing ran in the main suite and attended SSH used a separate loopback step. The job also passed native popup and Chrome 120 toolbar fallback checks.

All 18 Chromium web checks, two mobile emulations, and operator checks in Chromium and Firefox passed from the archive. Standalone recovery preserved a saved login both without openWallet and with an enrolled provider unreachable. Five additional Chromium checks used the [development provider](https://github.com/opensoft/openWallet-code/commit/6543c62ab0bf87a9ebcea818008fdb7ff88147ac) for local use, sync, sharing, transfer, and recovery with simulated holder approval. Passkey custody stays in openWallet.

Task 5.2 remains open. This engineering run used synthetic data and an unpublished bundle. Released-provider integration, remaining platform and operational checks, a staffed support drill, and independent assessment still require their own evidence.

### Browser recovery from the December 12 assembly

[Assembly 1123483](https://github.com/opensoft/openPass/commit/11234833d60a4b2afd22204ca7d66d6d97dd6dc8)
pins [code 4605b33](https://github.com/opensoft/openPass-code/commit/4605b339455ea1ea7ad230cea1208be9c4c5b581)
and [spec 30575fc](https://github.com/opensoft/openPass-spec/commit/30575fc7018566037222b6f297918ff1071545b0).
Two untagged local source builds produced the same SHA-256,
`5f919f4581a33bba141785fcff75d0e1534664e8a3f8a4c24924a659e5359413`.
All 445 files matched Git bytes and modes. The source manifest and license
accounted for the other two files.

A separate browser fixture exercised the extracted code on Windows with
Chromium 159.0.8154.6, Edge 159.0.4402.55 and Firefox 159.0. Each browser
passed with openWallet absent and with the enrolled adapter offline.
The owner saved a synthetic password, backed up the live vault and changed the
password. The restore stayed on hold after a mismatched receipt. The correct
digest released it. A fresh browser profile showed the separate personal
travel hold. After the owner cleared it, an incorrect passphrase failed.
The snapshot passphrase recovered the original login, excluding the later
edit. Locking hid the login. All six cases used disposable loopback services.

Type checking and strict OpenSpec validation passed. The Windows Node suite
passed 134 tests. The [hosted Linux job](https://github.com/opensoft/openPass-code/actions/runs/49052234703/job/150883773197)
covered both Windows skips, Git signing and attended SSH. The synthetic
broker, 26 workflow tests, both operator browsers and both mobile emulations
passed. The isolated Chromium rerun passed all 22 cases. One case reached
the 120-second limit on the first run and passed unmodified in 105 seconds.

Fifteen development-provider checks passed across the same three browsers
with [openWallet-code 6543c62](https://github.com/opensoft/openWallet-code/commit/6543c62ab0bf87a9ebcea818008fdb7ff88147ac).
Each covered local use, eligible sync, sharing, transfer or recovery with
simulated holder approval. Passkeys stayed in openWallet. The released
contract, remaining device checks, support drill, operating procedures
and independent assessment remain open for task 5.2.

### Restoring a vault and replacing its emergency kit

[Assembly 3dd02f5](https://github.com/opensoft/openPass/commit/3dd02f5e2e7646f3fb3bf12e11c385feb234577a)
pins [code fccc1e5](https://github.com/opensoft/openPass-code/commit/fccc1e5de092da618dcba1f59600b347569e841a)
and [spec e3c5dbc](https://github.com/opensoft/openPass-spec/commit/e3c5dbcec3a59364db70d788543906b2f1f70769).
Two local builds of the untagged review archive produced SHA-256
`cb44561c940f47726de8eab6f1e029c7fcae6f2b83c993a6b160582e71f38991`.
All 445 source files matched the Git blobs and modes. Tests ran on the extracted source.

A separate disposable fixture exercised three new browser profiles per case
on Windows. Chromium 159.0.8154.6, Edge 159.0.4402.55 and Firefox 159.0
each passed with openWallet absent and with an enrolled adapter offline.
The fixture had SHA-256
`6d10796e7b47cd37dfed457527446b6ea1007195cdb07f96de5461e779d6dd14`.

1. The first profile saved a synthetic login, activated an emergency kit and
   changed the login after a live backup. Checks found none of the synthetic
   plaintext markers in the database, remaining sidecars or archive.
2. An incorrect receipt left the restore on hold. After release with the
   correct digest, a second profile reached local help after provider refusal,
   retried after an outage and encountered a separate personal travel hold.
   The owner cleared that hold. The restored vault had no active kit. The
   snapshot passphrase recovered the original login. The owner activated
   a new kit and locked the vault.
3. A third profile rejected the retired kit and accepted the new one.
   The previous passphrase failed. The replacement unlocked the exact
   snapshot revision. Sign-out persisted across reload.

The Windows Node suite passed 134 tests. The [Linux job](https://github.com/opensoft/openPass-code/actions/runs/49069203951/job/150938584509)
passed both platform-specific tests skipped on Windows. All 23 Chromium
checks, both operator browsers, two mobile emulations, the synthetic
broker exercise and 26 workflow fixtures passed. Sign-in help and recovery
also passed in headless Edge app mode and with Pixel 7 emulation, each with
openWallet absent and offline. These are development results.

A07 and task 5.2 still require independent assessment and a staffed
escalation drill. Signed device checks and released wallet integration
remain open. The [assembly PR scan](https://github.com/opensoft/openPass/runs/150939174594)
passed. The separate [main scan](https://github.com/opensoft/openPass/runs/150939674943)
was cancelled.

### Owner verification after incident recovery

A local test patch based on [code fccc1e5](https://github.com/opensoft/openPass-code/commit/fccc1e5de092da618dcba1f59600b347569e841a)
exercised the incident procedure in `tests/browser/incident-restore.mjs`.
The patch SHA-256 was
`1f24c72ae9c3bf32346ef57eb36dc0710b5557e91062a4c3a97e72233533673a`.
The production source was unchanged. Each case used three separate browser
profiles, disposable databases and a loopback identity provider.

| Windows browser | Without openWallet | Enrolled adapter offline |
| --- | --- | --- |
| Chromium 159.0.8154.6 | Passed | Passed |
| Edge 159.0.4402.55 | Passed | Passed |
| Firefox 159.0 | Passed | Passed |

The first profile created two logins, a collection, two versions of the
selected login with different files, and an emergency kit. The backup
library rotated the data key during restore. The test took another backup
from the held database and restored it at a separate verification path.

In the second profile the owner cleared the personal travel hold. The
previous kit was retired and the old passphrase failed. The new passphrase
opened the vault. The restored collection selected the intended login and
excluded the other one. The owner checked the current password and file,
restored version 1 as version 3, verified the earlier password and file,
and activated a fresh kit. After service restart, the third profile used
the replacement kit and verified version 3 and the file bytes again.

Twelve existing browser onboarding and recovery cases, four backup tests
and two Edge app keyboard cases also passed locally. The [hosted
candidate](#hosted-standalone-candidate-9eddb3f) passed the three browser
jobs. Task 5.2 still requires the attended deployment procedure, rotation
at affected relying services and independent assurance.

### Standalone credential rotation after incident recovery

On December 14, 2026, the Windows engineering run used a local test patch
on [assembly 8096bfa](https://github.com/opensoft/openPass/tree/8096bfafec4dfa52a693e1d6c24d79b4442f1cb1)
with [code fbdfb58](https://github.com/opensoft/openPass-code/tree/fbdfb58c521aab34ec006808f69cb0116e541854)
and [spec b5b45aa](https://github.com/opensoft/openPass-spec/tree/b5b45aa21f10deafdab330cd2f5e94fb1f2e33b7).
The production code was unchanged. Node 24.21.0 and npm 11.19.0 used the
locked dependencies. The following SHA-256 values identify the tested
UTF-8 files with LF line endings.

| File | SHA-256 |
| --- | --- |
| `tests/browser/incident-restore.mjs` | `17a26e6cacb15332a64f253b890651bf4df61881f8213dcca6132e4d7a7911d1` |
| `tests/fixtures/incident-service.mjs` | `64a6dbf0a6724596a483dd0cc050a3641fb5c7cd2795d41a929df46896a66567` |

| Browser | Without openWallet | Enrolled adapter offline |
| --- | --- | --- |
| Chromium 159.0.8154.6 | Passed | Passed |
| Edge 159.0.4402.55 | Passed | Passed |
| Firefox 159.0 | Passed | Passed |

Four fresh owner profiles exercised creation, verification of a rekeyed
backup, recovery with a replacement emergency kit and readback after
another vault restart. A separate HTTPS service on loopback kept its
own state through both restarts. The owner saved a synthetic login, an
API credential in a secure note and two recovery codes before backup.

The service accepted the restored credentials before rotation. One
recovery code worked once. After replacement at the service, the old
password, API credential and previously unused recovery code each
returned HTTP 401. The owner updated all three items in the editor.
After restart, the service accepted the replacements read from the vault
and still rejected the old values. The first replacement code also
worked only once.

Six local negative controls confirmed that each stale value failed
the current-credential check and each live value failed the retirement
check. A fresh positive control passed. TypeScript passed. The Windows
Node suite passed 134 tests and skipped the Linux Git signing and SSH tests.

The local CI command ran `tests/browser/incident-restore.mjs` and
`tests/browser/vault-sign-out.mjs` with test concurrency set to one.
Chromium and Firefox each passed 24 of 24. Edge passed both rotation cases
on the first attempt, but four sign-out cases failed in the PowerShell
TLS fixture. The unchanged Edge rerun passed all 24. These counts include
the six rotation cases above.

This evidence covers the standalone engineering rehearsal. Task 5.2
remains open for the attended deployment procedure, rotation at affected
services, a staffed support exercise, independent assessment and separate
integrated qualification against released openWallet contracts.

### Terminal recovery rehearsal at 8174570

On December 14, 2026, a local test change on the
[standalone candidate](#standalone-source-candidate-8174570) exercised
the backup command on Windows with Node 24.21.0. The SHA-256 of
`tests/browser/incident-restore.mjs` was
`d8c62f246155078f2bf6ad7873809497e2baa7d762b782dd1e58feb3b644404a`.
No product code changed. The sandbox initially denied the hard link
required to publish a backup. The tests below used a local directory
that permitted the original operation.

Each row includes one case without openWallet and one with an enrolled
adapter offline. The automated cases used the library for the incident
step. The terminal cases ran the actual incident command, with the test
driver entering synthetic values at its hidden prompts.

| Browser | Incident step | Result |
| --- | --- | --- |
| Chromium 159.0.8154.6 | Library | 2 of 2 passed |
| Edge 159.0.4402.55 | Library | 2 of 2 passed |
| Firefox 159.0 | Library | 2 of 2 passed |
| Chromium 159.0.8154.6 | Terminal | 2 of 2 passed |

In all eight cases the incident command refused non-terminal input
without creating a target database. The test checked both encrypted
archive digests against the bytes on disk. The incident receipt counted
five revisions, two attachments and one collection. It recorded one
retired emergency kit. The first archive's digest could not release the
verification copy. The replacement digest released that copy alone.
The original incident database still refused to open.

The local run of the combined CI command used the same test file with
`tests/browser/vault-sign-out.mjs` and test concurrency set to one.
Chromium, Edge and Firefox each passed 24 of 24 cases. The totals include
the two library cases per browser, ten personal and shared sign-out results
and twelve checks for delayed responses during or after sign-out. The two
terminal cases ran separately.

The owner checks and the [loopback rotation checks](#standalone-credential-rotation-after-incident-recovery)
passed after release and restart. No real account or service was changed.
Task 5.2 still requires the deployed procedure with the owner and recovery operator,
rotation at the affected services, a staffed escalation, independent
assessment and released openWallet integration.

### Offline browser retirement after incident restore

The December 14, 2026 follow-up to the [terminal rehearsal](#terminal-recovery-rehearsal-at-8174570)
used the [standalone candidate](#standalone-source-candidate-8174570)
with a local test change. The SHA-256 of `tests/browser/incident-restore.mjs`
was `72e3ced866d6450f2826da0e9103e07a0b14a7f08b1e34a456c05316f05ccce7`.
Production code was unchanged.

| Windows browser | Automated restore | Terminal restore |
| --- | --- | --- |
| Chromium 159.0.8154.6 | 2 of 2 passed on retry | 2 of 2 passed on retry |
| Edge 159.0.4402.55 | 2 of 2 passed on retry | 2 of 2 passed |
| Playwright Firefox 159.0 | 2 of 2 passed | 2 of 2 passed |

All 12 cases passed locally. Each pair covered openWallet absent and an enrolled adapter offline.
The terminal driver entered only synthetic values. The test kept one
browser profile across the restore in addition to the four fresh owner
profiles used to verify the backup and rotation.

1. Before backup, the owner enrolled the browser. With the network disabled,
   the service worker reloaded the offline vault and the saved password
   matched the second login revision.
2. The incident receipt recorded one retired offline enrollment and one
   retired emergency kit. Restoring the replacement archive found no
   further offline enrollment to retire.
3. The returning profile received HTTP 401 from the restored service.
   After disconnecting again, the browser could reload the offline page
   but could neither unlock nor display the login.
4. After fresh sign-in, the old passphrase failed without sending an
   enrollment request. One explicit unlock with the current passphrase
   created a different enrollment ID. Disconnected again, the same
   browser read the password restored from version 1.

The earlier combined recovery and sign-out run used test file SHA-256
`c3a3585d526bfcd0587e67fd3ae466fb5b85d60107e2b4cd865e78112170e74b`.
Each browser passed 24 cases before changes to fixture cleanup.

On the final test file, the same local command as the hosted workflow
passed all 72 cases across the three browsers, with no skips or cancellations.
Each browser ran the two automated restores in the table, ten personal
and shared sign-out scenarios and twelve checks for responses arriving
during or after sign-out. The six terminal restores ran separately.
For Firefox, the test releases request interception only while disconnected
so the service worker can reload the offline page.

Initial attempts included a backup failure in the sandbox, a timed-out
backup command and a Firefox offline navigation failure. One Chromium
terminal case failed before reporting a receipt. A later terminal case
timed out. Both Chromium and Edge exceeded 90 seconds with downloads
pending. A separate 96-byte download outside openPass also remained
pending after 12 seconds in both browsers. The cause of the delay was
not established. The final runs used the original 90-second automated
and 480-second terminal limits. Temporary browser and database files
from interrupted attempts were removed.

These checks establish suspension after the browser contacts the
restored service. A disconnected device can retain its existing offline
window until it learns of the change. Task 5.2 still needs the deployment
exercise, affected service owners, a staffed support drill, independent
assessment and released openWallet integration.

## Standalone developer environment evidence

On December 4, 2026, a synthetic subprocess exercise sealed an environment, resolved an exact reference, and verified the selected bytes inside the child without exposing them in the parent environment, terminal output, or plaintext files. It checks literal argument handling and propagates the child exit status. The CLI refuses cross-environment or missing references, duplicate assignments, incorrect passphrases, altered ciphertext, and replacement of an existing encrypted file. A mixed valid and invalid request started no child. [Implementation and checks](https://github.com/opensoft/openPass-code/pull/42)

D01 remains partial for shared environments, deployed CI credentials, centralized audit, and output redaction that preserves ordinary child output. The VS Code process task evidence is recorded under D03. The attended local profile uses no openWallet connection. openWallet retains passkey custody.

## Standalone application API evidence

On December 4, 2026, a synthetic HTTPS server and Node client verified one scoped read with the exact credential and refused unauthenticated, cross-application and cross-environment reads. During rotation both digests admitted the same scope. Removing the old digest denied its next request while the replacement and the unrelated application's credential kept working. Invalid policy denied reads and the audit omitted raw tokens and secret values. SDK tests covered reference validation, trusted-origin policy, redirect refusal, and response bounds. [Implementation and checks](https://github.com/opensoft/openPass-code/pull/43)

D02 remains partial for remote application and deployed CI service qualification, workload identity, persistent external audit delivery, additional language SDKs and distributable SDK packaging. openPass works standalone, and openWallet retains passkey custody.

## Attended developer task evidence

On December 4, 2026, the standalone task fixture verified that a sandbox can obtain the plan without script or vault access and cannot run the task through non-interactive input. A denied digest and a canceled approval started no child. After approval, the child received only the named variable and executed the bytes already verified before the prompt. The audit recorded scope, task digest, and exit status without the secret values. A Windows terminal smoke run verified hidden approval and checked that child output and audit contained no secret value. The runbook includes a VS Code process task and a shell entry point. [Implementation and checks](https://github.com/opensoft/openPass-code/pull/44)

On December 8, 2026, the Windows PowerShell terminal ran the documented task through its hidden approval prompt. The child verified exactly the selected value, no unselected variable or reference argument, and exit status zero. The approval and completion audit entries shared a request ID, script digest, and alias scope. Hosted Node and service account tests verified exact alias reads, rotation, staged and expired credentials, and revoked access. [Hosted CLI and SDK checks](https://github.com/opensoft/openPass-code/actions/runs/48095971600/job/147582050529)

On December 8, 2026, an isolated Windows VS Code 1.149.0 test host loaded the documented workspace process task and launched the openPass CLI from code commit `4423113a31e6e5f0332039d23a9ffd762bb3dffe`. The integrated terminal accepted a blank response as a decline, returned exit code 1, and never started the script. Entering the synthetic passphrase on a second invocation returned exit code 0. The reviewed script ran once, verified the exact selected value, and received no other secret variable. The audit recorded a distinct denial and paired approval and completion under the same request ID, scope, and script digest, with no credentials recorded. The Windows terminal check passed against the same CLI source.

The hosted Ubuntu job started the standalone HTTPS service through its CLI and used the Node SDK in a separate synthetic CI process. It verified the assigned alias, refused a neighboring alias, denied staged, expired, and revoked credentials, and preserved the unrelated application's access. It verified policy rotation, redacted audit decisions, and empty consumer stdout and stderr. [Hosted CLI, SDK, and CI checks](https://github.com/opensoft/openPass-code/actions/runs/48118592808/job/147662682239)

D03 remains partial for hosted coding-agent integration and broader IDE, shell, and platform coverage. The attended flow keeps openPass standalone and passkey custody in openWallet.

## Standalone service account evidence

The HTTPS acceptance suite uses a separate Node job on the same host to read an assigned alias and reject a neighboring alias. It rejects staged and expired credentials, removes the service account while the server stays online, and verifies that the next request is denied while an unrelated application retains access. Boundary tests cover issuance, exact expiry, invalid lifetimes, and duplicate digests. The test verifies timestamped audit decisions and keeps secret values and bearer tokens out of the audit and child output. [Implementation and checks](https://github.com/opensoft/openPass-code/pull/45)

D04 remains partial for deployed CI runners, Kubernetes and IaC delivery, and external audit retention. The local service account works without openWallet. openWallet retains passkey custody.

## Workload federation and time-limited access evidence

The synthetic GitHub Actions profile verifies the exact enrollment, signed grant snapshot and request-bound wallet proof. Concurrent retries of one request produce one successful result and one 409 with one exact-version custody read and one fixed upstream call total. A controlled clock checks workload assertion and wallet proof expiry with zero reads or calls on denial. The existing signed grant expiry, stale feed, and revocation cases remain in the suite. Admission and terminal audit entries correlate the same request, assignment and credential version without raw credentials. The HTTPS human vault continues to decrypt the owner's item through its standalone session and refuses workload credentials and agent use on that listener. [Implementation and checks](https://github.com/opensoft/openPass-code/pull/46)

The configured HTTPS broker acceptance verifies that authorized use reads the exact version returned by the custody backend and makes one fixed upstream call. Replay, a proof for another request, missing proof, grant source loss, and issuer withdrawal add zero custody reads and zero upstream calls. The admission and terminal entries carry the same request, holder, item, grant, and version. Denials remain auditable. The audit omits the credential, proof, grant assertion, and workload token. The same code revision passed the standalone HTTPS vault test, which refused workload authority and let the owner unlock and decrypt the versioned item without openWallet. [Authority acceptance](https://github.com/opensoft/openPass-code/pull/70) · [Hosted standalone and broker tests](https://github.com/opensoft/openPass-code/actions/runs/48095971600/job/147582050529)

D05 remains partial for live Phase 5 CI targets. The configured broker acceptance uses synthetic identities, signed grants, disposable TLS, and fixture Key Vault clients. Phase 2 private QA and the Phase 3 single-account pilot have their own acceptance. openWallet retains passkey custody.

## Standalone SSH agent-backed Git signing evidence

The fixture starts a disposable Linux OpenSSH agent with two synthetic keys. It checks unattended refusal and declined approval, verifies the exact commit tree, parent, message and signature, and confirms the selected key is required even when another key is still loaded. It checks that no ref moves and that the audit retains the scope and decision without private key material or commit message contents. [Implementation and checks](https://github.com/opensoft/openPass-code/pull/47)

The hosted Ubuntu SSH fixture uses a disposable loopback server and two synthetic client keys. It verifies the current OS caller, exact server, port, account, and both fingerprints at approval. A declined connection leaves no session and a mismatched host key prevents authentication. The server confirms that the selected key authenticated and the session receives no forwarded agent. Removing the selected key prevents another login while the second server-authorized key remains in the agent. The private audit correlates approval and exit without including key material or terminal contents. [SSH implementation](https://github.com/opensoft/openPass-code/pull/76) · [Hosted SSH, Git signing, and service credential tests](https://github.com/opensoft/openPass-code/actions/runs/48118592808/job/147662682239)

D06 remains partial for per-application agent authorization and Windows, macOS, and desktop integrations. The Linux SSH and Git workflows work standalone and openWallet retains passkey custody.

[business-reports]: https://support.1password.com/reports/
[events-reporting]: https://support.1password.com/events-reporting/
[automated-provisioning]: https://support.1password.com/provisioning/
[scim-protocol]: https://www.rfc-editor.org/info/rfc7644/
[configured-sso]: https://support.1password.com/sso-configure-generic/
[sso-security]: https://support.1password.com/sso-security/
[oauth-bcp]: https://www.rfc-editor.org/rfc/rfc9700.html
[organization-vault-permissions]: https://support.1password.com/create-share-vaults-teams/
[organization-groups]: https://support.1password.com/custom-groups/
[family-organizers]: https://support.1password.com/family-organizer/
[family-membership]: https://support.1password.com/add-remove-family-members/
[personal]: https://1password.com/pricing/personal
[oidc-core]: https://openid.net/specs/openid-connect-core-1_0.html
[auto-lock]: https://support.1password.com/auto-lock/
[secret-key]: https://support.1password.com/secret-key-security/
[security-model]: https://support.1password.com/1password-security/
[sqlite-backup]: https://www.sqlite.org/backup.html
[system-requirements]: https://support.1password.com/system-requirements/
[wcag22]: https://www.w3.org/TR/WCAG22/
[sync]: https://support.1password.com/sync/
[save-fill]: https://support.1password.com/save-fill-passwords/
[business]: https://1password.com/pricing/business
[vs-code-tasks]: https://code.visualstudio.com/docs/debugtest/tasks
[developer-sdks]: https://www.1password.dev/sdks
[developer-connect]: https://www.1password.dev/connect/api-reference
[developer-service-accounts]: https://www.1password.dev/service-accounts
[developer-ci]: https://www.1password.dev/ci-cd
[developer-ssh-agent]: https://www.1password.dev/ssh/agent
[developer-git-signing]: https://www.1password.dev/ssh/git-commit-signing
[d05-qa-baseline]: https://github.com/opensoft/openPass-spec/pull/3#issuecomment-7265164361
[secret-references]: https://www.1password.dev/cli/secret-references
[run-command]: https://www.1password.dev/cli/reference/commands/run
[developer-environments]: https://www.1password.dev/environments
[get-started]: https://support.1password.com/explore/get-started/
[contact-support]: https://1password.com/contact-support
[independent-audits]: https://support.1password.com/security-assessments/
[family-entitlement]: https://support.1password.com/link-family/
[family-offboarding]: https://support.1password.com/unlink-family/
[features]: https://1password.com/features
[archive-delete]: https://support.1password.com/archive-delete-items/
[files]: https://support.1password.com/files/
[item-categories]: https://support.1password.com/item-categories/
[developer]: https://www.1password.dev/
[developer-users]: https://www.1password.dev/users-api
[developer-events]: https://www.1password.dev/events-api/v3
[developer-partners]: https://www.1password.dev/partnership-api/reference
[security]: https://support.1password.com/account-security/
[watchtower]: https://support.1password.com/watchtower/
[travel]: https://support.1password.com/travel-mode/
[export]: https://support.1password.com/export/
[passkeys]: https://support.1password.com/save-use-passkeys/
[webauthn]: https://www.w3.org/TR/webauthn-3/
[fido]: https://fidoalliance.org/specifications-credential-exchange-specifications/

## Attended standalone browser handoff evidence

The disposable HTTPS and Chromium fixtures enroll a local agent for one exact
site and action. They verify that the signed-in owner can review and approve
the request through the browser, and that approval is required before any
navigation. The API refuses absent or foreign credentials, origin and path
mismatches, foreign owners, missing CSRF proof, repeated decisions and expired
requests or grants. The agent sees only a decision status. The protected audit
records the request and decision without bearer credentials.
[Implementation and checks](https://github.com/opensoft/openPass-code/pull/48)

Chromium also verified that absent agent authority, an unknown origin, a different
same-origin path, and a request to fill the password did not appear for owner review.
Declining an eligible request and trying to approve one after its deadline both
produced zero destination requests. A later current approval made one GET to the
exact fixture page without a referrer or request body and left the password blank.
[Browser denial acceptance](https://github.com/opensoft/openPass-code/pull/71) · [Hosted browser and HTTPS tests](https://github.com/opensoft/openPass-code/actions/runs/48098381512/job/147590652358)

D07 remains partial for agent-owned browser integration, isolated session
handling and live relying-party qualification. The attended flow requires no
openWallet connection. Passkey storage remains in openWallet.

## Standalone partner integration evidence

The development fixture configures a local partner for directory status and
redacted organization events with a distinct credential. The Chromium test
reviews the scope, approves access, and revokes it by keyboard. The API
fixture verifies that an unapproved partner, an administrator outside the
organization, and an operation outside the enrolled scope are denied. It
checks directory activation and suspension, event pagination and redaction,
revocation across restart, no inherited approval after a policy rollback, and fresh approval after credential rotation.
The backup drill confirms that restore retires the approval and preserves the
audit record. [Implementation and checks](https://github.com/opensoft/openPass-code/pull/49)

D08 remains partial. The evidence covers the standalone read-only profile.
Live partner onboarding, OAuth interoperability, user mutations, and the
partner billing lifecycle remain open. Passkey storage stays in openWallet.

## OpenWallet passkey ceremony reference evidence

The wallet development fixture registers an ES256 credential and verifies a
WebAuthn assertion against the registered public key after reopening the
wallet. It exercises exact origin, relying-party, challenge, account, tenant,
and user-handle bindings. It rejects a denied holder-verification decision and
a copied database opened under a different local storage key. The fixture
simulates the trusted adapter's user-verification decision. The wallet owns
the encrypted key and the relying party receives only public ceremony data.
[Reference implementation and checks](https://github.com/opensoft/openWallet-code/pull/10)

The [physical Android QA bridge](#physical-android-passkey-acceptance) verified
on-device user verification and both WebAuthn ceremonies against a disposable
relying party. W01 remains partial for production provider enrollment, other
platforms, and live relying-party qualification. Standalone openPass runs its
own vault workflows without the wallet. W03 still requires the released
handoff contract and consumer acceptance.

## OpenWallet eligible passkey sync evidence

The fixture enrolls two wallet devices for one tenant and account and gives
each device its own storage key. With holder approval simulated at both ends,
the receiving wallet imports an encrypted eligible credential and produces an
assertion accepted against the original relying-party public key. The fixture
checks backup flags, refuses device-bound sync even after metadata tampering,
and rejects wrong scope, missing approval, ciphertext modification, and
replayed imports. [Implementation and checks](https://github.com/opensoft/openWallet-code/pull/11)

W02 remains partial for native device enrollment, live transport and
acknowledgment, key recovery, and platform qualification. Standalone openPass
runs its vault without wallet sync. Passkey storage remains in openWallet.

## macOS desktop development evidence

Hosted arm64 macOS 15.8.2 built the app bundle from code `14866cc5ef52084d6891f14dcdace9d8ce8bcadd` and directly exercised its executable. The launcher opened Chromium on the selected HTTPS loopback origin, used a private origin-specific profile, and refused unsafe URLs and insecure profiles before starting the browser. The graphical path displayed a visible error window without launching Chromium for the rejected address. The app passed the browser's normal launch arguments without overriding certificate verification. The disposable test browser trusted the fixture certificate through a separate SPKI pin.

With openWallet absent, the app completed provider sign-in, vault creation, save and search, lock and unlock, and emergency-kit recovery from a fresh profile. The old passphrase was refused, the new passphrase unlocked the exact saved synthetic password, and sign-out persisted through reload. This contributes to tasks 2.5 and 2.9. Developer ID distribution, native autofill, OS-backed unlock, and broader macOS accessibility qualification remain open. [Implementation PR](https://github.com/opensoft/openPass-code/pull/99) · [Hosted macOS result](https://github.com/opensoft/openPass-code/actions/runs/48282104125/job/148227093806)

## Windows desktop development evidence

The Windows build publishes an openPass Desktop executable. The launcher
checks cover the default and alternate HTTPS loopback origins, refusal of
unsafe or noncanonical addresses, preserving argument boundaries, and choosing
a separate profile for each vault origin. [Implementation and hosted checks](https://github.com/opensoft/openPass-code/pull/50)

On hosted Windows, the published launcher started Edge and the browser
initiated TLS at the configured loopback origin. The probe stopped before
certificate validation and left the runner trust settings alone.

The separate Edge app-mode fixture verified provider sign-in, saving a login,
manual lock and unlock, and emergency kit recovery from a fresh profile.
After recovery, the old passphrase failed and the replacement passphrase
unlocked the original saved password. The fixture pinned its disposable TLS
certificate and allowed vault requests only to the standalone service and its
identity provider. [Windows test fixture](https://github.com/opensoft/openPass-code/pull/75) · [Hosted Windows run](https://github.com/opensoft/openPass-code/actions/runs/48115543335/job/147651833863)

The hosted Windows Edge app-mode test used the keyboard for sign-in, saving and searching, manual lock and unlock, and emergency-kit recovery in a fresh profile. It verified focus after save, lock, and recovery, and checked search, lock, and recovery status through the Edge accessibility tree. Browser requests stayed on the disposable standalone vault and identity provider. [Windows acceptance PR](https://github.com/opensoft/openPass-code/pull/82) · [Hosted Windows run](https://github.com/opensoft/openPass-code/actions/runs/48133150885/job/147714436296)

The unpublished source candidate at assembly
`d17469544c9609ff1aebc7d01fd26c1c13f3d1c5` also passed end-to-end through
the published `openPass.Desktop.exe`. The launcher opened the actual Edge
app window in the configured per-origin profile. The test prepared a
disposable Edge session with fixture certificate pinning and observed the
new app window after invoking the published executable. The executable
SHA-256 was
`247cd4bed7cbb6d664eadf94c36354bcc8fe60c519fdedc1b1c4f46920133c41`.

Keyboard sign-in, vault creation, save, search, lock and unlock, and
emergency-kit recovery in a fresh profile passed. The original passphrase
failed after recovery, and the replacement unlocked the exact saved
password. Closing the app window and relaunching through the executable
restored the provider session with the vault locked and the item hidden
until unlock. The vault and identity provider ran on loopback. App requests
stayed within those two origins with openWallet absent. The test removed
its disposable browser profiles.

A hosted Windows runner built the assembly-pinned
executable and drove the two Edge app windows it opened. The first session
passed keyboard sign-in, vault creation, save and search, lock and unlock,
and emergency-kit activation. The second launch established a fresh sign-in
in the disposable profile, rejected the original passphrase after recovery,
and revealed the exact saved password after unlock with the new passphrase.
Sign-out persisted after reload. The fixture kept its TLS pin and allowed
only the standalone vault and identity origins.
[Hosted executable test](https://github.com/opensoft/openPass-code/actions/runs/48270206895/job/148185822918) · [Pinned fixture](https://github.com/opensoft/openPass-code/blob/245fd786796e66fe3af132c78a6b88a236075408/tests/windows/desktop/vault.test.mjs)

Native autofill, OS-backed unlock, signed distribution, production identity
provider and accessibility qualification, and additional operating systems
remain open. Task 2.5 stays open for those platform slices, including mobile.
Passkey storage remains in openWallet.

### Windows executable replay on the combined candidate

On December 11, 2026, the local follow-up to [5758d93](https://github.com/opensoft/openPass-code/commit/5758d9300009d2f1c444b7267407eb2e08d03f96) restored the executable path from the [earlier Windows qualification](https://github.com/opensoft/openPass-code/actions/runs/48270206895/job/148185822918) alongside the fresh-profile test. The launcher argument and per-origin profile checks passed. A clean Windows Sandbox guest with networking and clipboard sharing disabled ran three tests on Edge 158.0.4370.61 with no skips. The vault and synthetic identity provider used loopback. No openWallet provider was configured.

- The published Windows launcher initiated TLS at the selected loopback origin.
- An Edge app using separate temporary profiles passed keyboard sign-in, vault creation, save, search, manual lock, unlock and emergency-kit recovery.
- The .NET executable opened two separate Edge app windows in a disposable per-origin profile. The test cleared cookies between launches for a fresh sign-in and exercised the same workflow through those windows.

Both recovery tests rejected the old passphrase and recovered the exact saved password with the replacement passphrase. Keyboard sign-out returned focus to Sign in, removed the password and item list from the page and persisted through reload. The local launcher EXE SHA-256 was `247cd4bed7cbb6d664eadf94c36354bcc8fe60c519fdedc1b1c4f46920133c41` and the application DLL SHA-256 was `0053043dca646e10f39068ba0443accb1c83e67ee8a895e9088e1cfe9e4763e7`. These are local development results. The [hosted follow-up](#hosted-follow-up-for-travel-wallet-validation-and-windows) exercised the launcher again. Signed distribution, Windows Hello and native autofill remain open.

## Linux desktop development evidence

The hosted Ubuntu 24.04 fixture directly executed the Linux desktop launcher from code `33b7541cdedfb895193f8a3f6c5744faaea41527`. It verified that Chromium opened the exact HTTPS loopback vault in app mode with a private profile for its origin. The launcher refused remote and malformed addresses, a profile accessible to other local users, and a symlinked profile before starting the browser. Its browser arguments kept standard certificate validation. The disposable test browser received a pin for the fixture certificate.

With no openWallet provider configured, the app completed identity-provider sign-in, vault creation, save and search, lock and unlock, and emergency-kit recovery from another fresh app profile. The old passphrase failed after recovery. The new passphrase unlocked the exact saved synthetic password, and sign-out persisted after reload. Linux system-wide autofill, OS-backed unlock, and signed distribution remain open. [Implementation PR](https://github.com/opensoft/openPass-code/pull/98) · [Hosted Linux result](https://github.com/opensoft/openPass-code/actions/runs/48278591807/job/148214806497)

## OpenWallet passkey reference and handoff preview evidence

A disposable Chromium vault and a trusted preview adapter demonstrate linking
an opaque wallet reference to an active personal login. The fixture rejects a
foreign account, a substituted relying-party origin, unsupported versions, and
unexpected fields. It confirms the stored reference and origin are encrypted,
and the browser disables handoff when the saved website changes. During a
wallet outage the owner can still reveal the password and unlink locally.
The backup drill retires the link during restore.
[Implementation and checks](https://github.com/opensoft/openPass-code/pull/51)

The browser fixture also exercised the handoff against the pinned openWallet development provider. A disposable relying party verified the resulting WebAuthn signature. openPass received only a status, and the provider denied a retired reference before the browser refreshed its stale availability result. The hosted run uses the synthetic provider fixture. [Handoff acceptance PR](https://github.com/opensoft/openPass-code/pull/84) · [Hosted Chromium run](https://github.com/opensoft/openPass-code/actions/runs/48136602210/job/147726684555)

Task 4.2 passed against openPass code `97eccd68fc7bf282ec02c35db8afe734e3bef6db` and the byte-verified openWallet development provider at `dc080049e2e87ec02704b7eb97403987ad049ffa`. One Chromium fixture used the preview adapter to verify cross-account and origin refusal and continued preview handoff when the lookup version was unsupported. A second fixture used the pinned development provider to verify holder approval and handoff. On a provider failure, the password remained available. Local unlink sent no provider request and blocked subsequent handoff with the former reference. The disposable relying party verified the successful assertion and the provider refused handoff after retirement. The standalone lookup test and all 26 provider lookup and reference cases also passed. Tasks 4.1 and 4.3 continue to track the released contract and integrated platform acceptance. [Pinned openPass code](https://github.com/opensoft/openPass-code/tree/97eccd68fc7bf282ec02c35db8afe734e3bef6db) · [Pinned openWallet development assembly](https://github.com/opensoft/openWallet/tree/0d2ff4a04ed75deafb96b9f5d84aa132ace30211)

Two Firefox 159.0 development tests on Windows exercised pinned openPass code `97eccd68fc7bf282ec02c35db8afe734e3bef6db` with the preview adapter and openWallet development provider `dc080049e2e87ec02704b7eb97403987ad049ffa`. With an unsupported lookup version, Firefox sent no lookup requests, completed preview handoff, and still revealed the saved password during provider outage. The connected fixture checked account selection, explicit linking, and handoff to the disposable relying party, which verified the WebAuthn assertion. Firefox refused handoff after retirement, and local unlink during outage made no provider call. Both flows also passed with Tab, Shift+Tab, and Enter on the main vault and wallet controls. In Firefox, Shift+Tab reached New item from the search field where the forward-only sequence stalled. The run verified wallet status messages in Firefox's ARIA representation and found no violations in the four applicable axe rules for button names, labels, and ARIA attributes on the linked-wallet disclosure. The tabindex rule was inapplicable. The broader axe scan crashed headless Firefox, including when scoped to that disclosure. Screen-reader and full accessibility acceptance remain open for this connected profile. [Pinned browser fixtures](https://github.com/opensoft/openPass-code/blob/97eccd68fc7bf282ec02c35db8afe734e3bef6db/tests/browser/standalone-accessibility.mjs#L2855) · [Pinned wallet provider](https://github.com/opensoft/openWallet-code/tree/dc080049e2e87ec02704b7eb97403987ad049ffa)

Installed Safari 27.2 on the hosted macOS 15.8.2 runner passed the connected preview against pinned openPass code `97eccd68fc7bf282ec02c35db8afe734e3bef6db` and the byte-verified openWallet development provider `dc080049e2e87ec02704b7eb97403987ad049ffa`. Safari saved and revealed the exact password before enrollment with zero provider requests. After enrollment, the fixture confirmed the account, required a separate link action, and handed off a WebAuthn assertion that the disposable relying party verified. The provider denied the retired reference, and unlinking while disconnected sent zero provider requests and preserved the saved password. The same browser run passed manual lock and unlock, offline sync and conflict recovery, emergency-kit recovery, and sign-out. The wallet verification decision was simulated inside the development provider. Released-contract, signed native client, and platform screen-reader acceptance remain open. [Hosted Safari job](https://github.com/opensoft/openPass-code/actions/runs/48228741057/job/148046917435) · [Pinned Safari fixture](https://github.com/opensoft/openPass-code/blob/41cac683ad48d4fd051afdaf1f65255cf0fb04ef/tests/browser/standalone-safari.mjs)

Installed Microsoft Edge 158.0.4370.45 on Windows passed both connected-preview browser tests on openPass code `97eccd68fc7bf282ec02c35db8afe734e3bef6db` and the pinned openWallet development provider `dc080049e2e87ec02704b7eb97403987ad049ffa`. An unsupported lookup version kept discovery disabled, made zero lookup requests, and preserved the existing handoff and saved-password reveal. With the supported development provider, account confirmation and explicit linking passed, the disposable relying party verified the WebAuthn assertion, and retirement and expired results disabled handoff. Edge exposed the wallet messages as polite, atomic accessibility status updates. Portable export, the link recipient, and the browser-handoff agent did not receive the holder's wallet binding or reference. [Pinned openPass fixture](https://github.com/opensoft/openPass-code/blob/97eccd68fc7bf282ec02c35db8afe734e3bef6db/tests/browser/standalone-accessibility.mjs#L2855) · [Pinned openWallet provider](https://github.com/opensoft/openWallet-code/tree/dc080049e2e87ec02704b7eb97403987ad049ffa)

On Windows Server 2025, NVDA 2026.3.2 announced the wallet status in installed Edge after the candidate moved announcements into a persistent polite live region. The marker-only probe recorded the available, no-match, wallet-locked, linked-but-unavailable, and retired-reference announcements with synthetic wallet responses. The browser test verified the spoken region cleared on vault lock and focus moved to **Refresh passkey link** before disabling the confirmation control. The three changed product files matched [code PR #94](https://github.com/opensoft/openPass-code/pull/94) at `55324541000b40df74f482a62c1ee96329aa9fa4` byte for byte. The separate connected-browser test used the pinned openWallet development provider. [Hosted NVDA qualification](https://github.com/opensoft/openPass-code/actions/runs/48247957871/job/148111027248)

W03 remains partial for the released openWallet contract, native handoff, and
live relying-party qualification. Standalone openPass works without openWallet.
The [physical Android QA bridge](#physical-android-passkey-acceptance) verified
the connected browser preview on a device.
Passkey storage remains in openWallet.

## Mobile Home Screen development evidence

The standalone development fixture uses a Chromium Pixel 7 touch profile with
a disposable HTTPS vault and configured identity provider. Chromium accepts
the manifest, same-origin install assets, and standalone launch metadata. The
fixture checks touch sign-in, item save, the lock on a simulated installed-app
background event, unlock, and emergency-kit recovery in a fresh profile. It also
verifies that the mobile entry point registers no root service worker. [Implementation and hosted checks](https://github.com/opensoft/openPass-code/pull/52) The app
uses the existing standalone vault with no openWallet connection.

A hosted installed-mode Chromium fixture simulated an Android device with touch input and a fine primary pointer. Backgrounding cleared the unlocked view, and the standalone vault unlocked and recovered using the emergency kit. The same-commit retry passed after the first run stopped at the Chrome 120 toolbar fixture. [Installed-mode lock fix](https://github.com/opensoft/openPass-code/pull/79) · [Hosted retry](https://github.com/opensoft/openPass-code/actions/runs/48172347726/attempts/2)

### Standalone recovery with an unavailable wallet

On December 12, a local Windows candidate based on [code d5ee1b1](https://github.com/opensoft/openPass-code/commit/d5ee1b1e02251d9b8b8f58a577afbfc1b2fdd4ea) passed four Chromium cases. Each profile ran once without a wallet adapter and once with an enrolled adapter whose supported lookup failed throughout the test. In both outage runs, the selected login showed **OpenWallet unavailable** before and after recovery. For the unlinked login, the lookup query fields were limited to operation, version, correlation ID and website origin. The tests observed no handoff attempt.

| Entry point | Checks in both cases |
| --- | --- |
| Chromium browser vault | A disposable sign-in provider verified the virtual authenticator. The owner saved a login, activated a kit, recovered in a fresh browser profile and revealed the original password. A different account could not use the kit. The old vault passphrase failed. |
| Chromium Pixel 7 touch profile | The owner signed in, saved a login, exported encrypted Android and iPhone transfers, locked on a simulated installed-app background event and unlocked again. A replacement profile recovered with the emergency kit, searched for the login and revealed the original password. Backgrounding cleared the recovered data. |

All 18 Chromium browser and simulated mobile cases passed together, including offline synchronization, expired personal and shared sessions, organization policy changes and provider fallback. These local tests cover browser workflows in tasks 2.5 and 2.9. They use disposable vaults and simulated provider failures. Signed native fill, physical devices, assistive technology and released openWallet contracts require separate evidence. Passkey storage remains in openWallet.

#### Web and desktop recovery when the wallet cannot help

The December 12 local Windows follow-up used the same synthetic HTTPS login
in both cases. Without a configured provider, the passkey section explained
that handoff was unavailable and the item displayed no match badge. With an
enrolled provider offline, the item displayed **OpenWallet unavailable**.
The tests checked both states after save and again after recovery. Neither
offered passkey use, selection, linking or manual reference entry.

| Entry point | No provider | Enrolled provider offline |
| --- | --- | --- |
| Chromium 159.0.8154.6 web vault | Passed | Passed |
| Firefox 159.0 web vault | Passed | Passed |
| Edge 159.0.4402.55 web vault | Passed | Passed |
| Windows Edge app mode, keyboard only | Passed | Passed |

All eight checks used a disposable sign-in provider. The owner created a vault,
saved and searched for a login, locked and unlocked, activated an emergency kit,
and recovered from a separate browser context or profile. The old passphrase
failed and the new one unlocked the exact saved password. Sign-out persisted
after reload. The clients made no unexpected web requests beyond the fixture
vault and identity provider. The simulated offline provider received only
origin-scoped lookup queries, with no handoff.

Each web browser also passed two development checks for unsupported lookup
versions and wallet-confirmed availability. These six checks used fixtures.
The local Edge app-mode run used headless Edge with temporary profiles.

#### Android mobile sign-in rehearsal at 8174570

On December 14, 2026, a local test-only change on the
[extracted assembly](#standalone-source-candidate-8174570) added a refused
provider sign-in, a return through the help page and a fresh interactive
retry to the mobile Chromium test. The changed
`tests/browser/mobile-vault.mjs` had SHA-256
`f85afc7afd452abb5c9ef7149359596190769bb9f3e6c7b83cc7092d7bfa542e`.
The product code was unchanged.

Windows Chromium 159.0.8154.6 passed both Pixel 7 emulation cases. One ran
without openWallet and one used an unreachable wallet. In each case, two
refused sign-ins returned HTTP 401. The vault stayed closed and the test
provider received no token request. The error response disabled caching
and referrers. The help link opened the local sign-in section with a GET
that carried neither callback parameters nor a referrer. The page showed
private operator guidance and kit recovery instructions. The test checked
the public issue link without visiting it. A fresh interactive retry
completed one valid exchange.

Both cases verified Java import at revisions 1 and 3, export refusal
after lock or permission withdrawal, and simulated background lock.
After kit recovery the old passphrase left the vault locked. The new
passphrase opened the saved login and its password matched.

A separate 360-pixel touch preflight used different loopback origins for
the provider and vault. The first run stopped during a separate
HTTP client check. Its log did not identify the cause. After the check
moved into the browser that received the refusal, both wallet states
passed. The new passphrase opened the saved login after recovery. The
old passphrase failed. Both listeners closed after each run.

These checks used disposable browser profiles and fixture TLS. They do
not establish Android certificate trust, installation or physical
background behavior. A device run is still needed on the selected build.

#### Hosted recovery with openWallet unavailable

See the [original profile check](#original-profile-after-emergency-recovery) for the later local verification of peer session revocation in tasks 2.5 and 2.9.

On December 12, 2026, the [expanded workflow](https://github.com/opensoft/openPass-code/actions/runs/49015917221/attempts/1)
ran recovery checks on [1993f4a](https://github.com/opensoft/openPass-code/commit/1993f4a127ecda9e3cb91d1f84738ce8ccb1824a).
Its Git tree matches [cc8f1f3](https://github.com/opensoft/openPass-code/commit/cc8f1f3c0bb9c4d6d65a45d36180b8a6f2c908f2),
pinned in [assembly 6619eeb](https://github.com/opensoft/openPass/commit/6619eeb282162eea731b1d5dc0ec025596c6ab50).
All ten client scenarios passed twice. One run omitted the wallet adapter, and the
other used an enrolled adapter whose lookup failed. Each row links to the
original job that executed those tests.

| Hosted job | Entry points | Passing cases |
| --- | --- | ---: |
| [Linux and Chromium](https://github.com/opensoft/openPass-code/actions/runs/49015917221/job/150765882130) | Linux launcher, Chromium web vault, Chromium with a test identity provider and virtual authenticator, simulated mobile web vault | 8 |
| [Windows and Firefox](https://github.com/opensoft/openPass-code/actions/runs/49015917221/job/150765882161) | Published Windows executable, keyboard-driven Edge app mode, Firefox web vault | 6 |
| [macOS](https://github.com/opensoft/openPass-code/actions/runs/49015917221/job/150765882207) | macOS launcher | 2 |
| [Edge](https://github.com/opensoft/openPass-code/actions/runs/49015917221/job/150765881890) | Edge web vault | 2 |
| [Brave](https://github.com/opensoft/openPass-code/actions/runs/49015917221/job/150765882083) | Brave web vault | 2 |

The desktop and web vault recovery tests used an activated emergency kit in a
fresh profile or context. They rejected the retired passphrase and verified
the saved password after recovery. The simulated mobile case checked that
backgrounding hid the recovered data. Passkey custody stayed in openWallet.

The separate Safari simulator scenario [missed the picker](https://github.com/opensoft/openPass-code/actions/runs/49015917221/job/150765882078)
and then [timed out checking the empty form](https://github.com/opensoft/openPass-code/actions/runs/49015917221/job/150805102173).
The [second retry](https://github.com/opensoft/openPass-code/actions/runs/49015917221/job/150808536050)
passed at the same revision. The released wallet contract and signed physical
client acceptance remain open.

The expanded Chromium and simulated mobile suite passed 20 of 20 in a fresh
Windows run. Four Chromium web checks overlap the focused results above.
The first sandboxed attempt passed 19 of 20 and timed out waiting for the
offline vault to unlock during enrollment. The same assertions and timeout
passed outside the sandbox. The initial failure's cause remains unconfirmed.

### Android emulator acceptance

On December 5, 2026, Android Chrome on a Pixel 8 emulator running Android 16
passed these checks with a disposable standalone HTTPS vault and synthetic
OpenID Connect sign-in. [Tested source](https://github.com/opensoft/openPass-code/commit/b81712c7c7f9c48b07d1adf7b47df8cc4d2df5c9)

- **Add to Home Screen.** Android displayed the openPass icon on its launcher.
  Tapping it opened the vault in standalone display mode.
- **Sign-in.** The disposable operator signed in and unlocked the vault.
- **Background lock.** Pressing Android Home with the debugger disconnected
  locked the vault. Relaunching the vault showed the unlock screen.
- **Emergency-kit recovery.** The operator downloaded and activated a kit,
  cleared the vault's browser data, and recovered after signing in again.
  Unlocking with the new passphrase decrypted the original saved item, and
  its password matched.

On December 8, 2026, an isolated Android 14 emulator running Chrome 113 opened the existing Home Screen shortcut against pinned openPass assembly `0317befb5632089f2b1eb1827ba7d716373bdaf0`. It signed in through a disposable identity provider, created the standalone vault, saved a synthetic login, locked on Android Home, and recovered that login with an emergency kit after a fresh sign-in. The previous passphrase was refused, the replacement passphrase decrypted the original password, and the vault contacted only the disposable vault and identity origins. The passing run followed a repair to the fixture loopback route and a cold boot of the emulator. [Pinned assembly](https://github.com/opensoft/openPass/tree/0317befb5632089f2b1eb1827ba7d716373bdaf0)

### Physical Android standalone vault acceptance

On December 6, 2026, a physical Samsung SM-F956U1 running Android 17 and
Chrome 151 passed all four standalone vault checks with a disposable HTTPS
vault and synthetic OpenID Connect account.
[Tested development build](https://github.com/opensoft/openPass-code/commit/2a7a4ad69ec1382f08819c3f83a1b46fdca685e2)

| Check | Result | Observed evidence |
| --- | --- | --- |
| Add to Home Screen | Pass | Installed the openPass web app, pinned the launcher icon, and opened it in standalone WebAPK mode from the Home Screen. |
| Sign-in | Pass | The synthetic operator signed in, opened the disposable vault, and saved a test login. |
| Background lock | Pass on retest | With DevTools disconnected, Android Home switched to the Samsung launcher. Returning through Recents showed the locked vault and the background-lock notice. The protected fields had cleared. |
| Emergency-kit recovery | Pass | Downloaded and activated the kit, cleared site data for the disposable origin, signed in again, and recovered with a new vault passphrase. The original saved login decrypted and its password matched. |

The run used standalone openPass with no openWallet connection. The test app
and handset trust certificate were removed after the run, along with the
temporary USB forwarding.

### Motorola Android 12 Home Screen acceptance

On December 15, 2026, the standalone vault passed the attended Home Screen
test on a physical Moto G Pure running Android 12 and Chrome 159.0.8154.58.
[Assembly f56a493](https://github.com/opensoft/openPass/commit/f56a49306510eebd1a81e9aaffa9aa195a484388)
pinned [code f66380e](https://github.com/opensoft/openPass-code/commit/f66380e44556fd439c10a4cf1f2dd0f2785af847)
and [spec ce7bf6a](https://github.com/opensoft/openPass-spec/commit/ce7bf6ac4515794e01938c70fefcc3fbfb4822ee).
The fixture checked all 316 tracked code files against that commit. It used
an in-memory vault, a synthetic OpenID Connect owner, trusted HTTPS over USB
and no openWallet adapter. Passkey storage stays in openWallet.

| Check | Result | Evidence |
| --- | --- | --- |
| Home Screen launch | Pass after upgrade | The tester added the icon on Chrome 102 but could not create the vault. After the managed Chrome update, the same icon launched the vault in Android’s `WebappActivity`. |
| Sign-in and vault creation | Pass | The server recorded three successful synthetic sign-ins during the run. The session and vault reads returned HTTP 200 and vault creation returned HTTP 201. |
| Save and reopen | Pass | The tester saved a synthetic login, reopened it and confirmed the revealed password matched. |
| Background lock and unlock | Pass | Android recorded the launcher taking focus and the standalone app resuming 21 seconds later. The tester saw the background lock, unlocked the vault and confirmed the password still matched. |
| Emergency-kit recovery on the same phone | Pass | The tester used the emergency kit, confirmed the old passphrase failed and the new one unlocked the vault, then verified the original saved password again. |

The server recorded sign-in and vault creation. It did not record individual
item writes or the recovery request. The tester verified those outcomes on
the phone. The evidence omits all passwords, passphrases and recovery codes.

**Automated cross-check.** Both [mobile vault tests](https://github.com/opensoft/openPass-code/blob/f66380e44556fd439c10a4cf1f2dd0f2785af847/tests/browser/mobile-vault.mjs)
passed on the same code in Chromium 159.0.8154.6 with Pixel 7 emulation.
One ran without a wallet adapter and the other simulated an enrolled adapter
that could not reach openWallet. In each case a fresh browser profile used
the emergency kit, rejected the previous passphrase, unlocked with the new
passphrase and verified the original password. These results are separate
from the physical phone test.

For tasks 2.5 and 2.9, a clean install on the target Chrome version and a
physical run with an enrolled but unreachable openWallet adapter remain open.
The physical run did not exercise a replacement browser, native Android Autofill or
production distribution.

**Cleanup.** On December 15 the two-hour timer stopped the in-memory
vault and test provider. A separate check found no running fixture or USB
bridge process, no test listeners and no test USB routes. Explicit sign-out
before shutdown was not observed. The operator matched all three public
certificate downloads to the test runs by SHA-256, removed the files and
verified that no matching downloads remained. The operator also checked
the subject, issuer and SHA-256 fingerprint of each installed certificate
against the three test certificates and removed each one individually.
Reopening Android’s **Trusted credentials → User** list confirmed all three
were absent. A final check found no matching downloads or test USB routes.

### Physical iPhone standalone vault acceptance

On December 7, 2026, a physical iPhone passed the four standalone vault
checks using a disposable HTTPS vault and synthetic OpenID Connect sign-in.
The phone opened the vault from its Home Screen icon with no openWallet
connection. [Tested source](https://github.com/opensoft/openPass-code/commit/e7eee9c03c21d6090e8c4e7fe5db54774b50e13f)

| Check | Result | Observed evidence |
| --- | --- | --- |
| Add to Home Screen | Pass | The test server recorded standalone display mode when the vault opened from the iPhone Home Screen icon. |
| Sign-in | Pass | The Home Screen app completed synthetic operator sign-in and opened the disposable vault. |
| Background lock | Pass | A run recorded a revealed test password, then background lock and cleared protected fields when the operator went Home. A separate run confirmed that returning from Home showed the locked vault and the background-lock notice. |
| Emergency-kit recovery | Pass | The operator saved and activated a fresh kit in the Home Screen wizard. Recovery succeeded, the vault unlocked with the replacement passphrase, and the saved login revealed the original test password. The kit was inactive after recovery. |

A short app switch left an unsaved New item form open. The full one-minute
boundary for item and recovery forms was checked in the mobile browser
regression. Task 2.5 remains open for native AutoFill acceptance, further
accessibility qualification, and mobile rollout.

### Mobile AutoFill export revalidation

On December 12, 2026, a local Windows test using two mobile Chromium profiles reproduced a stale iPhone export on the [pinned code](https://github.com/opensoft/openPass-code/commit/cc8f1f3c0bb9c4d6d65a45d36180b8a6f2c908f2). The test held the original item list response while the other signed-in profile committed revision 2. Decrypting the downloaded copy showed that it still contained the revision 1 password.

The local fix checks session continuity, platform permission and item revision before and after encryption. Both the absent-wallet and unreachable-wallet cases passed with a disposable vault and synthetic login.

| Change during export | Observed result |
| --- | --- |
| Another profile saved a new password | The iPhone export saw revisions 1 and 2. The Android export saw 2 and 3. Each refused the stale copy and cleared the transfer passphrase. |
| Owner unlocked again and reselected the active login | The new iPhone copy decrypted to the revision 3 password. |
| The owner locked the vault during the last iPhone session check | The vault locked and the export produced no download. |
| The server withdrew the selected platform's export permission | Both formats withheld the file and hid the affected control. The owner could still use the password in the vault. |
| Another tab signed in again during the iPhone export | The original tab cleared its unlocked view, requested sign-in and produced no download. |

These checks cover the web vault's encrypted exports. Signed native import and system picker qualification remain separate under task 2.5. The one-hour copy lifetime and openWallet passkey custody are unchanged.

#### Reselecting a changed login for Android and iPhone

A local Windows run used [assembly 3dd02f5](https://github.com/opensoft/openPass/commit/3dd02f5e2e7646f3fb3bf12e11c385feb234577a)
and the combined mobile transfer and incident recovery test patch on
[code fccc1e5](https://github.com/opensoft/openPass-code/commit/fccc1e5de092da618dcba1f59600b347569e841a).
The patch SHA-256 was
`e4c663c677da571adc89d2c11a552eda8857445ddd1e866738d04c036c80849f`.
Both tests used a synthetic login in a disposable HTTPS vault and two
Chromium profiles with Pixel 7 emulation. A third profile recovered the vault.

| Check | No wallet configured | Enrolled wallet unreachable |
| --- | --- | --- |
| Sign in, save the login and export revision 1 for both platforms | Passed | Passed |
| Refuse a stale iPhone download during the change to revision 2 and a stale Android download during the change to revision 3 | Passed | Passed |
| Reselect the login and match the latest password in both new downloads | Passed | Passed |
| Import the exact Android downloads in Java and verify revisions 1 and 3, username, password and one-hour lifetime | Passed | Passed |
| Refuse both downloads when locked during the final check or when permission is withdrawn | Passed | Passed |
| Recover on a replacement profile, verify the current password and lock on backgrounding | Passed | Passed |

The Java harness compiled the app's unchanged `PasswordTransfer` with
OpenJDK 21.0.7 targeting Java 17 and a test-only Android JSON library.
Each Android download passed the eight refusal checks for a wrong
passphrase, package or signer, a future issue time, expiry, corruption,
a different format and excess size. The fixed revision 2 fixture passed.
Changing only the expected revision, username or password made the
harness fail as intended. The browser-only run also passed both profiles.
Both formats contained only their expected password transfer fields.

Six incident recovery cases passed again on the combined patch in
Chromium, Edge and Firefox. [The earlier recovery run](#owner-verification-after-incident-recovery)
describes that procedure. These are local engineering checks for tasks
2.5, 2.9 and 5.2. The [hosted candidate](#hosted-standalone-candidate-9eddb3f)
adds Java and Swift import results. Signed device import and fill and
independent assessment remain open. Passkey custody remains in openWallet.

#### iPhone and Pixel mobile browser checks

Local Windows runs used [assembly 3dd02f5](https://github.com/opensoft/openPass/commit/3dd02f5e2e7646f3fb3bf12e11c385feb234577a)
and [code fccc1e5](https://github.com/opensoft/openPass-code/commit/fccc1e5de092da618dcba1f59600b347569e841a)
with the combined sign-out, recovery and mobile patch. Its SHA-256 was
`6ace9c79ee5a564208488b734c6a2904613762465122eedb0008a0bdc4a30caa`.
The profiles used synthetic values on a disposable HTTPS service.

| Entry point | Local passes | Scope |
| --- | ---: | --- |
| Playwright WebKit 27.2 with iPhone 16 emulation | 2 | Mobile manifest, touch icon, simulated iOS Home Screen mode and both download formats |
| Playwright Chromium 159.0.8154.6 with Pixel 7 emulation | 2 | Chromium installability, simulated installed display mode and both download formats |
| Same Pixel 7 checks with the Java importer enabled | 2 | Android importer exercised the exact browser files from the original and updated item |

Each pair ran without openWallet and with an enrolled but unreachable
wallet. The tests signed in, saved a login and checked that the password
in the iPhone download matched the original selection. The first WebKit
attempt stopped when a helper repeated a request and received a 401.
The revised fixture holds the exporting tab's original response while a
second profile edits the item. It excludes the editor's own refresh.
Both export controls rejected stale selections, a lock during the last
check and withdrawn permissions. A sign-in change also blocked export.
Reselecting revision 3 produced the updated password in both formats.
The iPhone file contains the login and its expiry. Revision numbers
identify the selected vault item in these tests.

In simulated installed mode, a background event hid the revealed fields.
A short switch preserved a draft, a 60-second interruption cleared it
and the five-minute idle limit still locked the vault. The tests
downloaded a disposable kit, restarted setup, activated its replacement
after reload and verified the updated password after recovery in a fresh
profile. Passkey custody stayed in openWallet.

The [hosted macOS jobs](#hosted-standalone-candidate-9eddb3f) compiled the
Swift transfer test and passed the unmodified WebKit downloads to it.
The mobile browser checks simulated elapsed time and the Home Screen
signal. Physical installation, app group access, system AutoFill and
VoiceOver on a phone require separate evidence.

### Android Password Autofill development

See the [Android 14 emulator results](#android-14-autofill-with-an-enrolled-wallet-offline)
for the standard build and the Android 12 QA package comparison under tasks 2.5 and 2.9.

The [Android provider job](https://github.com/opensoft/openPass-code/actions/runs/49052234703/job/150883773273)
passed lint and built the debug APK at code
`4605b339455ea1ea7ad230cea1208be9c4c5b581`, pinned by
[assembly 1123483](https://github.com/opensoft/openPass/commit/11234833d60a4b2afd22204ca7d66d6d97dd6dc8).
The job did not install or exercise the provider on a physical phone.

A development run on Android 16 used the debug provider APK from code
`5857bfbd418881b1e54b53d3b7e834dfad8d0681`. The APK SHA-256 was
`75607a3ee507adf08a41483ae933c136fa26a37e416c37311375c268c26cc720`.
The standalone Chromium vault signed in with a disposable identity, saved a
synthetic login, and downloaded the encrypted transfer for the test app's
package and signing fingerprint. The native app imported the copy, and the
system picker filled the exact username and password after the user entered
the transfer passphrase and confirmed. A separate framework probe refused
the wrong package, changed signing certificate, ambiguous fields, and a
WebView. [Android implementation](https://github.com/opensoft/openPass-code/pull/89)

A repeated fill required a fresh confirmation. A wrong transfer passphrase
followed by cancellation left both fields empty. The provider offered no
credentials for an ambiguous native form or a mixed WebView form. An expired
copy could not replace the installed login, and removing the imported copy
withheld the suggestion and values on the next request.

The browser fixture also verified that a concurrent item revision change
blocked an export. The Android 16 transfer verifier refused a wrong target
or passphrase, tampering, a different transfer format, an oversized copy,
and invalid issue time or expiry.

Android 16 with TalkBack 16.0.0.738667889 exercised debug APK
`5e5e66d601941a52965c4a60eb6f1000a5b9f9e29e11ab99ba672512f2d44ff3`
from code `f64e0da1b1dd4f733bc74230447bf6afe7abc6bc`. TalkBack announced
the import controls, import outcomes, system Autofill suggestion, approved
app, passphrase label, Fill and Cancel controls, and wrong-passphrase
feedback. Accessible confirmation filled the exact synthetic login. The
protected input exposed a password role, and the speech probe captured no
complete synthetic credential or transfer passphrase. At 200% font scale,
keyboard Tab navigation reached the enabled import and fill controls.
Keyboard cancellation left the target empty.

Android 14 exercised the same debug APK. The native provider imported a
standalone vault export, filled both exact synthetic fields after confirmation,
required fresh approval for another fill, and left the fields empty after
cancellation. Removing the imported copy withheld the next suggestion and left
the target empty.

A second Android 14 run exercised code
[`ff5c35686162f22db543e40adb59e4a47db1bfaa`](https://github.com/opensoft/openPass-code/commit/ff5c35686162f22db543e40adb59e4a47db1bfaa).
APK SHA-256
`bd3c91fb7b7df0aac15792e27e8326b63c777c687e02fd59b43dcc7d24ca4f65`.
It reimported the copy and filled both expected fields. The APK manifest
disabled backup and referenced packaged rules excluding all app storage domains
from both Android cloud backup and device-to-device transfer. Android Lint and
the debug build passed. Lint reported 11 warnings for localization, the
launcher icon, and the Gradle plugin version.

Android 13 (API 33, Google APIs x86_64 revision 17) exercised the same
backup-policy APK, covering the declared minimum OS version. The system
Settings consent selected openPass as the Autofill service. The standalone
vault export imported successfully, and explicit approval filled the exact
synthetic username and password. A second request required fresh approval.
The wrong transfer passphrase and cancellation left both fields blank. The
provider refused an expired export and retained the previous copy. Removing
the copy withheld the next suggestion and left both fields empty.

With a valid copy installed and Backup Manager enabled, Android's emulator
local backup transport returned `Backup is not allowed` for the provider
package. Handset-vendor device-to-device transfer remains unverified.

Android 16 exercised the same APK digest from current code PR head
[`8b7df0b9f7a2b190fca26ab73a7d604a49c322b0`](https://github.com/opensoft/openPass-code/commit/8b7df0b9f7a2b190fca26ab73a7d604a49c322b0).
It imported a new synthetic standalone vault export, stored the encrypted
envelope in the app's `no_backup` directory, and filled the exact synthetic
username and password after explicit confirmation. The local Android backup
transport refused ordinary backup for openPass. With the device-transfer flag
enabled, the control app's backup agent received that flag and the control file
restored byte for byte. The same transport rejected the openPass package.
After uninstalling and reinstalling the exact APK and explicitly restoring
from the local set, the app showed no active import and the transfer file was
absent. This exercised Android's local transport simulation. Phone-vendor
migration and cloud transport execution remain open. [Android backup and transfer testing](https://developer.android.com/identity/data/testingbackup)

On December 13, 2026, the local Android 12 QA candidate based on
`20a119971722e04246cd55c62d00f8bbf7eb8f7b` passed the standalone web export
and Java import tests. The synthetic login and revision survived the round
trip. The importer rejected the wrong passphrase, package or signer, a
future issue time, expiry, tampering, a different format and an oversized
copy. The bounded reader passed three short-read cases up to 16 KiB and
rejected missing, empty, oversized and stalled input.

Both standalone mobile Chromium tests passed in Pixel 7 emulation, with
openWallet absent and unreachable. The Java importer checked revisions 1
and 3. A password change in a second profile blocked a stale export.
Reselecting revision 3 exported the current password. Locking the vault,
withdrawing permission or changing the session blocked the download.

Both provider builds passed local Android Lint. The standard debug APK
retained API 33 as its minimum. The unsigned QA release build used API 31.
The new local CI checks verified each packaged minimum, target API 36,
disabled backup and disabled cleartext traffic. Five negative controls
rejected an incorrect expected value for each of the two minimums, target,
backup and cleartext settings.

A fresh Android 12 emulator (API 31, default x86_64 image revision 3)
installed the two signed QA APKs below. The installed bytes matched the
staged files, whose signatures verified for API 31 with distinct certificates.

| QA package | SHA-256 |
| --- | --- |
| Autofill provider | `f3f1f7bbcd962615b29db789f704ce4ea6438301ba36bb9409c40cbcfa6f3aed` |
| Synthetic login | `82de91cd8ad4fde4e69d9905cea0ae593a1998900066a0821c0f75581d0d98de` |

- The system picker selected openPass. A standalone Chromium vault saved a
  synthetic login and downloaded an encrypted transfer bound to the fixture
  package and signer. The provider imported it through the file picker.
- **Fill with openPass** appeared as white text on dark teal with Android
  night mode both off and on. Confirmation filled both expected fields.
  Cancellation left both fields empty. Clearing the fields within the
  same session and trying the suggestion again did not replay the login.
- A new request required fresh confirmation. The provider rejected a wrong
  passphrase. After a 92-second hold, confirming with the correct passphrase
  left both fields empty. The 90-second approval had expired.
- Ambiguous and mixed WebView forms received no suggestion. An expired
  import failed, and the original login still filled correctly. Removing
  the copy withheld the next suggestion and left both fields empty.

The local workflow also built an unsigned synthetic login APK from source.
Its launch activity, API 31 minimum, API 36 target, disabled backup and
disabled cleartext settings passed. Five separate test builds changed one
of these properties each. The workflow rejected all five and accepted the
unchanged control. These checks used the two existing local provider builds.

Both staged QA packages passed API 31 signature and alignment checks.
All 12 provider entries matched the unsigned release build. All three
synthetic app entries (executable, resources and manifest) matched the
new unsigned build byte for byte. Neither package contained native
libraries. The [Motorola run](#motorola-android-12-autofill) also verified
the installed copies against these same digests.

#### Android 14 Autofill with an enrolled wallet offline

On December 15, 2026, the standard provider ran on a disposable Android 14
emulator (API 34, Google APIs x86_64 revision 14). [Assembly f56a493](https://github.com/opensoft/openPass/commit/f56a49306510eebd1a81e9aaffa9aa195a484388)
pins [code f66380e](https://github.com/opensoft/openPass-code/commit/f66380e44556fd439c10a4cf1f2dd0f2785af847).
All 26 Android source and build files and the Android workflow matched their
pinned Git blobs. The Android tree also matched the revision used in the
[Motorola check](#motorola-android-12-autofill).

| Artifact | SHA-256 |
| --- | --- |
| Standard unsigned release build, minimum API 33 | `53af26d36594f8430c861b946750ce64874643499c06177d508d93b96f6232ca` |
| Same build with a disposable QA signature | `b541bba5ebff5d67214dd7d396106f765035edc201daa13b148b0860c3ca291f` |
| Signed synthetic target | `82de91cd8ad4fde4e69d9905cea0ae593a1998900066a0821c0f75581d0d98de` |

Both provider release variants passed lint. The Android 12 QA rebuild matched
all 12 payload entries of the signed Motorola provider. The synthetic app
rebuild matched all three entries of the signed target. The standard provider
differed from the QA variant in the manifest and two DEX files. Its 12 payload
entries were unchanged by test signing. The emulator's installed APK hashes
matched the signed files.

A standalone Chromium vault saved a synthetic login. The enrolled fixture
reported openWallet unavailable for that site. The browser exported an
encrypted copy for the selected app and signer without another wallet call.
Android Settings selected openPass through the provider consent screen.

| Check | Observed result |
| --- | --- |
| Import and fill | The importer required the target package. After import, **Fill with openPass** opened confirmation. The target verified both exact values. |
| Reuse and refusal | Clearing the fields within the same session and reselecting the suggestion left both empty. A new request required confirmation. Cancellation, an incorrect passphrase followed by cancellation, and confirmation after a 92-second hold each left both empty. |
| Unsupported forms | Neither a duplicate username nor a mixed WebView form received a suggestion. Both field checks returned empty. |
| Expiry and removal | The provider rejected an expired import and the previously valid login still filled exactly. Removing the copy withheld the suggestion and left both fields empty. |

The test key was discarded. The operator removed the temporary emulator,
test downloads and dedicated ADB server. The physical device was unchanged.
The result covers a QA-signed standard build on an emulator. Production
signing, distribution, a clean Home Screen install on current physical Chrome
and the physical enrolled-wallet outage case remain separate. Tasks 2.5 and
2.9 remain open. Passkey storage stays in openWallet.

#### Android Autofill from the published beta

**December 19, 2026. Tasks 2.5, 2.9 and 5.2.** The
[downloaded beta](#published-standalone-beta-source-verification) used
[the Android tree at 5b623b2](https://github.com/opensoft/openPass-code/tree/5b623b2697f8c5dccca409cc67e2a34dcb1d045d/clients/android).
Only its README had changed since the [earlier Android build](#android-14-autofill-with-an-enrolled-wallet-offline).
The separate Auth Tab change leaves the Autofill provider tree unchanged.

Both Gradle 8.13 offline builds ran `lintRelease assembleRelease` with
OpenJDK 21.0.7, Android SDK 36 and Build Tools 35.0.0. Both passed lint
with no findings. Each complete unsigned APK matched its earlier unsigned
build byte for byte.

| Build | Minimum API | SHA-256 of unsigned APK |
| --- | --- | --- |
| Standard | 33 | `53af26d36594f8430c861b946750ce64874643499c06177d508d93b96f6232ca` |
| `-Pandroid12Qa=true` | 31 | `1a8fa3207246e6b633bf2ac183f0e0643c8512511c970084909c9453fdce628b` |

- The retained signed standard emulator APK passed signature verification.
  All 12 payload entries matched the standard rebuild.
- The [Motorola QA](#motorola-android-12-autofill) comparison used the
  recorded entry hashes from the earlier signature checks. The QA rebuild
  matched all 12 provider entries. Rebuilding the synthetic target matched
  all three target entries. The earlier Android 12 signatures were not
  rechecked in this run.
- Both providers and the target passed alignment, package, launcher and
  manifest checks. Each targets API 36 with backup and cleartext disabled,
  no debugging and no Internet permission. Both providers declare the
  system Autofill binding permission. The transfer input test passed three
  chunked reads and four refusals.

This verifies the Autofill build inputs and outputs. The standard minimum
remains API 33. Production signing, distribution and a physical fill with
an enrolled wallet offline still need separate qualification.

#### Motorola Android 12 Autofill

On December 14, 2026, a fully managed Motorola moto g pure (Android 12,
API 31) passed five native Autofill checks for task 2.5. This run used the
[Android 12 QA code](https://github.com/opensoft/openPass-code/commit/84660bd469cfb8051a70ef51092939a10ed7efa1) in [draft #112](https://github.com/opensoft/openPass-code/pull/112).
The standard provider build still requires API 33 or later.

Both required apps were initially missing after three scheduled policy
cycles. After interactive Intune sign-in and a manual management policy
sync on the current device, Android Device Policy installed both packages.
The cause of the earlier delay was not established. Package verification
and restrictions on unknown sources stayed enabled. The installed provider
(`0.1.0-dev`) and synthetic login app (`0.1.0-qa`) matched the two APK
SHA-256 digests above. Android reported openPass as the selected service.

A disposable standalone Chromium vault saved a synthetic login and exported
revision 1 for the installed target package and signing certificate. The Java
importer verified the login and rejected a different package, a different
signer and an expired copy. On the phone, the provider confirmed import of
the fresh one-hour transfer. The following results combine the tester’s
observations with the synthetic app’s field checks and Android activity events.

| Physical check | Observed result |
| --- | --- |
| Approved fill | The tester could read **Fill with openPass**. After confirmation, **Check fields** reported `exact login` for the synthetic username and password. |
| Cancel after clearing | The tester cleared both fields without ending the session and cancelled the next prompt. The app reported `empty login`. |
| Incorrect passphrase | The tester saw the error and cancelled. The next check reported `empty login`. |
| Approval expiry | The approval activity stayed in front for 216.5 seconds, beyond the 90-second limit. The tester tapped **Fill password** and the app reported `empty login`. |
| Remove imported login | The provider showed **Imported login removed** and **No active imported login**. With openPass still selected, the tester saw no suggestion and two checks reported `empty login` before the transfer expired. |

The importer tested the one-hour transfer expiry separately from the
90-second approval timeout. Removing the import left the encrypted
download available for a second, controlled import.

After checking both installed APKs again, the operator reimported the same
synthetic transfer while it was still valid. The following checks used
the same signed pair and the system Autofill picker on the Motorola.

| Physical check | Observed result |
| --- | --- |
| Light and dark modes | Each mode exposed one enabled **Fill with openPass** text label. In both modes the row contained white text on dark teal (`#183e3a`), with a contrast ratio of 11.7:1 between those colors. The original light mode was restored. |
| Keyboard and accessibility | The confirmation identified the synthetic app, exposed a labeled password field and offered two enabled, focusable buttons. Tab reached **Transfer passphrase**, **Fill password** and **Cancel** in that order. Enter on **Cancel** returned to the fixture. After the reopened picker was dismissed, **Check fields** reported `empty login`. |
| Duplicate username | With two username fields, the request produced no Autofill window or suggestion. **Check fields** reported `empty login`. |
| Mixed WebView | With a WebView alongside native inputs, the request produced no Autofill window or suggestion. **Check fields** reported `empty login`. |

The ordinary two-field form offered the suggestion before and after the
unsupported cases. Android reported TalkBack active with the picker visible
over the fixture. The tester confirmed that touching the suggestion once
spoke “Fill with openPass”. This verifies speech on touch. Automatic
announcement when the picker opens remains unverified.

The operator verified the download against its SHA-256 and deleted that
file. After the spoken check, **Remove imported login** returned **Imported
login removed** and **No active imported login**. The download was absent
on a second check.

The [non-Apple hosted run](https://github.com/opensoft/openPass-code/actions/runs/49300465954)
passed all eight enabled jobs, including the Android build and three
Edge NVDA scenarios. The [PR workflow](https://github.com/opensoft/openPass-code/actions/runs/49300416396)
passed Android, Edge and Linux on its first attempt. The [first Windows run](https://github.com/opensoft/openPass-code/actions/runs/49300416396/job/151690950987)
failed a Firefox keyboard focus check and a page load. A [targeted retry](https://github.com/opensoft/openPass-code/actions/runs/49300416396/job/151698155887)
timed out in two Firefox sign-out tests. The [next Windows run](https://github.com/opensoft/openPass-code/actions/runs/49300416396/job/151703142997)
passed at the same commit without changes to the tests or timeouts.
The [SonarCloud quality gate](https://sonarcloud.io/dashboard?id=opensoft_openPass-code&pullRequest=112)
passed for the same code. The physical results cover the signed QA pair.
Home Screen, emulator and production distribution evidence remain separate.
The Motorola run used no openWallet service. Passkey storage stays in openWallet.

### iPhone Password AutoFill development

The [iPhone provider job](https://github.com/opensoft/openPass-code/actions/runs/49052234703/job/150883773279)
passed transfer and simulator import checks and built the unsigned arm64
device app and extension on code `4605b339455ea1ea7ad230cea1208be9c4c5b581`.
Separate [Safari](https://github.com/opensoft/openPass-code/actions/runs/49041017846/job/150850242025)
and [expiry](https://github.com/opensoft/openPass-code/actions/runs/49041017846/job/150850242503)
simulator checks passed before merge on `7643e39f65cf79b74a01422f0da18424901095ec`.
Both commits have Git tree `7a20d53d09d88862d855608dfa1e96887f99b189`.
Signed installation, shared app group access, Safari fill and refusal, and
VoiceOver on a physical iPhone remain open.

The development slice provides an iOS Password AutoFill extension for a
single encrypted personal login. The user selects a current HTTPS login in an
unlocked standalone vault, downloads an hour-limited encrypted copy and imports
it into the native iPhone app. The system fill requires the transfer passphrase,
an exact site match under the supplied identifier type, and an explicit
confirmation. The import and fill use only password credentials. Passkey
storage stays in openWallet.

Hosted macOS built the unsigned simulator app with its embedded extension.
The Swift test imported a Web Crypto export and refused the wrong passphrase,
tampered ciphertext, and an expired copy. It also checked exact host and port
matching and rejected an HTTP URL. [Hosted build and transfer tests](https://github.com/opensoft/openPass-code/actions/runs/47953581457).

The hosted Xcode 16.4 job built the unsigned arm64 Release app and verified the architecture of both the app and its embedded Password AutoFill provider. The simulator build and browser-export-to-Swift-import checks also passed on code `fe4f750ad3fe32ab0b434e1edd9ae9da07b2029f`. [Hosted iPhone build](https://github.com/opensoft/openPass-code/actions/runs/48179134255/job/147877053789)

The hosted simulator built and installed openPass AutoFill with its
embedded password provider, launched the native import screen, and
confirmed the same app process was still running after a second launch
request. The simulator resolved the app's shared AutoFill container.
The screenshot shows the encrypted-login chooser and remove control.
The build used an ad-hoc simulator signature and the iPhone runtime
matching the selected Xcode SDK. No distribution credentials were used.
The [simulator verification revision](https://github.com/opensoft/openPass-code/commit/68b0f73096c8bca93d582b4cf335677d1b421d4d)
uses the same application, provider, transfer logic, and entitlements as
the pinned source candidate. [Hosted simulator run](https://github.com/opensoft/openPass-code/actions/runs/48202346337/job/147957585702)
· [Screenshot artifact](https://github.com/opensoft/openPass-code/actions/runs/48202346337/artifacts/16235203826).

The iPhone 16 Pro simulator on iOS 18.5 also exercised the native Files
chooser, wrong-passphrase refusal, encrypted import, and removal. The
test exposed one synthetic export through the simulator's Files folder
and used the app's secure passphrase field. A failed unlock produced
the import error, and the correct passphrase produced the success
status. The test compared the stored app-group file byte for byte with
the original encrypted Web Crypto export. The remove action cleared
the file. File sharing was enabled only in the disposable simulator
build used to seed the fixture. [Hosted native import and removal](https://github.com/opensoft/openPass-code/actions/runs/48204297581/job/147964157701)
· [Code revision](https://github.com/opensoft/openPass-code/commit/a2238572a287d0164f061a6f05043f4594da4429).

A hosted iPhone 16 Pro simulator on iOS 18.5 imported a separate synthetic login scoped to a loopback HTTPS origin. The test checked the AutoFill capability and shared app group in both simulator executables, then enabled openPass using the nested system switch in Settings. Safari opened the system picker and the openPass extension. The extension rejected a wrong transfer passphrase. After the test selected **Cancel**, the loopback page confirmed both Safari login fields were empty. Safari then opened the same loopback host on a different HTTPS port. The extension rejected the fill even with the correct passphrase, and both fields remained empty after cancellation. Returning to the approved port and selecting **Fill password** with the correct passphrase filled both exact synthetic fields. The Safari XCTest and the encrypted import and removal checks passed in separate disposable simulators, avoiding the Files picker state shared by earlier combined runs. The import job also passed the unsigned arm64 device build. Signed physical fill and VoiceOver acceptance remain open. [Hosted Safari refusal and fill](https://github.com/opensoft/openPass-code/actions/runs/48236406353/job/148072501485) · [Hosted encrypted import, removal, and device build](https://github.com/opensoft/openPass-code/actions/runs/48236406353/job/148072501217) · [Simulator verification revision](https://github.com/opensoft/openPass-code/commit/bb3f85d59db1c9500c108a19839bd1c3426bf988)

A separate iPhone simulator imported a synthetic encrypted copy before its authenticated expiration time. The fixture retained the one-hour interval between issue and expiry and used the simulator's regular clock. After the deadline, Safari's openPass provider presented the expired-copy message when the correct transfer passphrase was entered. Following cancellation, the test page verified that both login fields were still empty. The same test revision also passed encrypted import, removal, and Safari fill. The unsigned arm64 device build passed on a same-commit retry after the first job timed out during that build. [Successful hosted run](https://github.com/opensoft/openPass-code/actions/runs/48238160506/attempts/2) · [Hosted expiry XCTest](https://github.com/opensoft/openPass-code/actions/runs/48238160506/job/148078310884) · [Simulator verification revision](https://github.com/opensoft/openPass-code/commit/0ee3ca4358e040730106a2a75bda5fed2949d86b)

#### Combined candidate coverage, December 12, 2026

[Code 506c983](https://github.com/opensoft/openPass-code/commit/506c983371fde0f386b35d8936414bdb319b17a9)
passed [all 12 expanded jobs](https://github.com/opensoft/openPass-code/actions/runs/49011000966)
on the first attempt and [all six applicable PR jobs](https://github.com/opensoft/openPass-code/actions/runs/49010999125/attempts/3)
after two Edge retries. In the PR run, Edge first [lost its browser session](https://github.com/opensoft/openPass-code/actions/runs/49010999125/job/150749971122),
then [timed out in the toolbar helper](https://github.com/opensoft/openPass-code/actions/runs/49010999125/job/150752745528).
[Edge passed on the same commit](https://github.com/opensoft/openPass-code/actions/runs/49010999125/job/150753518278)
without changes to the extension or the Windows helper.

- [iPhone import and removal](https://github.com/opensoft/openPass-code/actions/runs/49011000966/job/150749984299) compared the encrypted file in the shared app group with the original export, then confirmed removal. The unsigned arm64 device build also passed.
- [Safari AutoFill](https://github.com/opensoft/openPass-code/actions/runs/49011000966/job/150749984030) rejected the wrong transfer passphrase and a different port. The page checked that both fields stayed empty after each cancellation. The expected synthetic login then succeeded on the approved origin.
- [Expired copy](https://github.com/opensoft/openPass-code/actions/runs/49011000966/job/150749984348) imported a valid encrypted copy and waited for its authenticated expiry using the simulator clock. With the correct transfer passphrase the provider showed “This copy expired. Import a fresh login.” After cancellation the page verified both fields were empty.
- The isolated Edge NVDA jobs passed [capture](https://github.com/opensoft/openPass-code/actions/runs/49011000966/job/150749984073), [autofill](https://github.com/opensoft/openPass-code/actions/runs/49011000966/job/150749984028) and [permission announcements](https://github.com/opensoft/openPass-code/actions/runs/49011000966/job/150749984297) with no skips.

The offline openWallet fixture now checks the exact set of lookup fields
regardless of order. Local checks passed for all 24 orders and rejected
extra or missing fields, the wrong origin or operation, and a stale lookup.
[Hosted Chromium recovery](https://github.com/opensoft/openPass-code/actions/runs/49011000966/job/150749983733)
passed in the web and mobile web vaults with an unreachable wallet.
[SonarCloud](https://github.com/opensoft/openPass-code/runs/150750408073)
reported reliability A, zero bugs, zero vulnerabilities, 0.9% duplication
on new code and 99 code smells across the draft.

The local export check preserved the authenticated one-hour lifetime and
rejected a wrong passphrase. The loopback HTTPS fixture accepted the
expected synthetic login, rejected a wrong password and refused a POST
on the other port. Chromium verified the expiry marker and that the next
password focus clears the old empty-field result. The native tests above
used disposable iPhone simulators.

Earlier runs exposed three simulator setup failures. The [expiry test](https://github.com/opensoft/openPass-code/actions/runs/49002960378/job/150723815798)
missed the provider prompt, its [retry](https://github.com/opensoft/openPass-code/actions/runs/49002960378/job/150727168273)
missed the encrypted file, and [the next attempt](https://github.com/opensoft/openPass-code/actions/runs/49007713400/job/150739136083)
left the provider switch off. Expiry then passed on
[3261bd7](https://github.com/opensoft/openPass-code/actions/runs/49008640860/job/150742174594)
and [28f890b](https://github.com/opensoft/openPass-code/actions/runs/49009846579/job/150746078167).
On those revisions the separate Safari job missed the
[Files screen](https://github.com/opensoft/openPass-code/actions/runs/49008640860/job/150742174573)
and then the [provider prompt](https://github.com/opensoft/openPass-code/actions/runs/49009846579/job/150746078424).

The tests check each Files transition and require the openPass switch to
read back as enabled. If Safari returns to the form before the transfer
prompt appears, the test verifies both fields are blank before one more
request. Focusing the password field clears the earlier result so that
cancellation requires a fresh blank check.

Signed physical acceptance remains open. Enable openPass in the system
AutoFill settings, fill a disposable login in Safari and sign in, then verify
that a different site, cancellation, wrong passphrase, removal, and expiration
withhold the password. Check VoiceOver navigation through the native import
and provider screens. This is part of V11 and task 2.5. The physical Home
Screen results above cover the standalone web vault.

## OpenWallet approved passkey exchange evidence

The fixture authorizes a same-tenant recipient, a different reference
provider instance for the same holder, and a preauthorized replacement.
Each recipient imports the encrypted credential and produces a valid
WebAuthn assertion against the original registered public key. Recovery
works after the source wallet is removed. The tests refuse device-bound
credentials, missing approval, substituted scope, and tampered data. An
identical retry reports the existing import. A consumed grant cannot overwrite
or recreate a removed local copy.
[Implementation and checks](https://github.com/opensoft/openWallet-code/pull/12)

W04 remains partial for native local verification and key enrollment,
third-party Credential Exchange interoperability, and production recovery
and removal workflows. The reference keeps custody in openWallet and
requires no change to standalone openPass.

## OpenWallet passkey retirement and replacement evidence

The wallet reference requires an exact holder-approved removal. The fixture
confirms that a retired passkey cannot sign or issue fresh sync and exchange
packets, including after restarting the wallet. Previously issued packets
cannot recreate a retired copy in the same wallet. The replacement fixture
verifies a WebAuthn signature using the new registration's public key before
approving retirement of the old one. The wallet supplies the exact site and
old credential ID so the holder can remove the corresponding registration
in the site's security settings.
[Wallet implementation and checks](https://github.com/opensoft/openWallet-code/pull/13)

On standalone openPass, the Chromium fixture unlinks a vault reference while
the wallet provider is unavailable. It confirms that unlinking makes no provider
request and ordinary vault access continues. Passkey storage stays in
openWallet. [Consumer implementation and checks](https://github.com/opensoft/openPass-code/pull/51)

Chromium on Windows and hosted Linux tested the pinned openPass code with the
openWallet development provider. The disposable relying party verified an
assertion from the replacement before openWallet retired the old credential.
The old openPass reference was denied even while its earlier lookup was still
fresh. After a fresh sign-in, openPass still showed it as unavailable. The
holder unlinked it, confirmed the account, and saw the replacement match.
openPass offered the replacement handoff after explicit linking, using a
distinct opaque reference. Later, unlinking it with the provider disconnected left the
ordinary password usable and the wallet credential able to complete an
assertion. Separate wallet retirement stopped that assertion.
[Hosted Chromium rehearsal](https://github.com/opensoft/openPass-code/actions/runs/48268244821/job/148179064487) · [Pinned consumer test](https://github.com/opensoft/openPass-code/blob/f23238b23d663c7e2eb5234890cd9a0c2538a56b/tests/browser/standalone-accessibility.mjs) · [Pinned development provider](https://github.com/opensoft/openWallet-code/tree/dc080049e2e87ec02704b7eb97403987ad049ffa)

W05 remains partial for native wallet selection and removal controls, live
relying-party deregistration, and coordinated removal of separate wallet
copies.

## OpenWallet passkey availability development evidence

The Chromium fixture opens a standalone login, confirms the site account with
the disposable wallet, and shows the match before linking. The holder approves
linking in a separate step. Retirement makes the old link unavailable. The
fixture also rejects unexpected wallet response fields and discards a lookup
reply received after vault lock. The user can unlink during provider outage
and still reveal the saved password.
[OpenPass implementation](https://github.com/opensoft/openPass-code/pull/53) · [openWallet reference](https://github.com/opensoft/openWallet-code/pull/14)

W03 and W05 remain partial. The current tagged openWallet assembly release,
`wallet-v1.6`, lists workload and grant artifacts. Its digest inventory and pinned
code and spec trees contain no passkey handoff contract or provider. The current
development assembly pins the reference lookup and provider and carries the
handoff specification as an active change. Task 4.1 still requires a release
that publishes the passkey handoff contract. [Tagged contract inventory](https://github.com/opensoft/openWallet/blob/b0af7c2ce53d63786a08a20aa3602a6f90345606/contracts/releases/wallet-v1.6.digests.yaml) · [Development assembly](https://github.com/opensoft/openWallet/tree/0d2ff4a04ed75deafb96b9f5d84aa132ace30211)

### Wallet handoff qualification checks

On December 11, 2026, local checks using the test patch published in [5758d93](https://github.com/opensoft/openPass-code/commit/5758d9300009d2f1c444b7267407eb2e08d03f96) verified
the development inputs from [openWallet-spec #24](https://github.com/opensoft/openWallet-spec/pull/24)
and [openWallet-spec #25](https://github.com/opensoft/openWallet-spec/pull/25).
The lookup, handoff reference and handoff outcome suites passed 27, 18 and
10 vectors respectively. Without a wallet, lookup returned unavailable.

The original release check accepted a schema that declared an optional
account name despite rejecting extra fields at runtime. The revised check
requires exactly `provider`, `version`, `credentialRef` and `origin` as both
declared and required fields. It rejected an optional identity field, a
pattern-defined field, a repeated requirement, a missing origin definition
and a non-object schema. Each test used a digest matching its altered input.
A title-only change passed. A digest mismatch failed separately.
The [hosted Node suite](https://github.com/opensoft/openPass-code/actions/runs/48893116798/job/150364570405)
also passed the four schema regression tests. The vector replay used local development inputs.

These are development results. The `wallet-v1.6` inventory omits all three
artifacts. Task 4.1 still requires a released openWallet assembly and
qualification of its pinned provider, schema and fixtures.

## Physical Android passkey acceptance

On December 6, 2026, Chrome on a physical Samsung running Android 17 used the
openWallet QA credential provider and a disposable HTTPS relying party.

- **Registration.** Android Credential Manager sent the request to openWallet
  QA. After on-device verification, openWallet created an ES256 passkey in
  Android Keystore. The relying party verified the WebAuthn registration.
- **Discovery and linking.** The matching openPass login displayed
  **Passkey in openWallet** before linking. The QA bridge checked that the
  registered credential matched public metadata on the phone. The signing key
  stayed in Android Keystore. The clock-skew fix let the handset accept the
  normal 60-second lookup result when its clock lagged the host.
- **Sign-in.** The relying party issued a fresh WebAuthn challenge and
  accepted the assertion from the same registered key after on-device
  verification. It displayed the signed-in state for the test account.

The previous Android and Chrome provider settings were restored and verified.
The disposable credential, registration, vault, and USB forwarding were
removed. This qualifies the disposable Android provider and localhost site.
W01 and W03 remain partial for production provider enrollment, lookup and
handoff transport, and supported-site acceptance. See
[physical Android standalone vault acceptance](#physical-android-standalone-vault-acceptance)
for the four standalone vault checks in Task 2.5.

[openPass clock-skew fix](https://github.com/opensoft/openPass-code/pull/54) · [openWallet Android QA provider](https://github.com/opensoft/openWallet-code/pull/15)
