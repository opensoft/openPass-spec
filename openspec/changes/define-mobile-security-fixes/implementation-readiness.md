# P21–P26 implementation handoff review

This is a specification review for task 3.1. It confirms that the adopted
requirements state the controls a later implementation must preserve. It is not
evidence that a mobile client implements or passes those controls.

The [adoption record](../../../requirements/mobile-spec-adoption.md#p21-p26)
covers all 99 P21–P26 scenarios without exclusions. The [original route
inventory](../../../requirements/mobile-design-catalog.md#workflow-index)
assigns all 44 P21–P26 routes to Beta (zero MVP and zero Future). The
[design trade-offs](design.md#risks--trade-offs) require unresolved or
unverified work to remain visible and shared destinations to retain their
route-specific checks. No green status follows from a screen visit, an alert
dismissal, an owner report labelled as such, or a partial result.

| Path | Accessible names and outcomes | Safe cancellation | Interrupted or uncertain response | Loss of authorization |
| --- | --- | --- | --- | --- |
| [P21 Security overview](specs/mobile-security-fixes/spec.md#requirement-p21-security-overview) | P21-12 names scope, counts, rows and actions; P21-17 and P21-18 announce non-secret progress. | P21-15 cancels selected service-session revocation without ending sessions; P21-24 keeps notice dismissal separate from mitigation. | P21-10 reconciles a pending change; P21-22 applies a material update once; P21-27 reopens only affected work. | P21-11 removes inaccessible rows, counts and late results; P21-25 protects incident history; P21-26 holds an ineligible source. |
| [P22 Compromised passwords and optional navigation](specs/mobile-security-fixes/spec.md#requirement-p22-compromised-passwords) | P22-12 names steps, controls and recovery choices and restores focus; P22-24 announces handoffs without secrets. | P22-07 permits declining fill; P22-09 requires a separate vault approval; P22-22 permits pause or exit. | P22-02 handles site rejection; P22-03 reconciles a missing vault reply; P22-08 holds an unknown website result. P22-10 and P22-26 bind a bounded draft and receipt to the original login and operation. | P22-12 and P22-24 dismiss protected views and late assistant replies; P22-25 warns before an unresumable change. |
| [P23 Reused passwords](specs/mobile-security-fixes/spec.md#requirement-p23-reused-passwords) | P23-12 gives badges, progress and actions text equivalents and restores focus. | P23-05 leaves every saved login and progress unchanged after a cancelled or rejected change. | P23-06 retains a single-login pending result; P23-07 reconciles the original operation and rejects duplicate credit. | P23-10 recomputes only authorized, unlocked members and rejects late results. The per-login change also inherits P22 controls. |
| [P24 Weak passwords](specs/mobile-security-fixes/spec.md#requirement-p24-weak-passwords) | P24-04 labels weakness without disclosing the password; P24-10 labels controls and outcomes and restores focus. | P24-10 cancels a fill approval without a submission or save. | P24-07 resumes only the original pending update; P24-08 reruns a failed reassessment without rewriting; P24-11 retires an expired replacement. | P24-10 conceals findings and invalidates approvals on lock or permission loss. Website submission and vault update inherit P22 controls. |
| [P25 Missing two-factor protection](specs/mobile-security-fixes/spec.md#requirement-p25-missing-two-factor-protection) | P25-04 labels unknown versus confirmed gaps; P25-11 announces non-secret outcomes without reading countdown ticks. | P25-02 and P25-10 keep recovery separate from factor setup; P25-11 clears provisional secrets on cancellation. | P25-08 reconciles a pending setup; P25-11 retains only permitted non-secret pending status. | P25-11 clears stale approvals and late callbacks on lock, sign-out or permission loss. External protection stays labelled as owner-reported under P25-09. |
| [P26 Service recovery readiness](specs/mobile-security-fixes/spec.md#requirement-p26-recovery-readiness) | P26-12 names progress and outcomes without exposing codes. | P26-05 discards an unsubmitted draft; P26-09 gives no credit for an unconfirmed or cancelled outside report. | P26-08 reconciles a lost save against the original operation and current revision; P26-10 prevents repeated use credit. | P26-07 checks identity, write access, vault, login and revision; P26-12 clears exposed values and late callbacks after access loss. Service codes remain distinct from the Personal Emergency Kit. |

## Authority and release boundary

- A selected login and the current unlocked vault scope control the P21–P24
  review. The website accepts a password change; the owner separately approves
  the saved vault revision. Optional navigation receives no authentication
  secrets. A change to one reused login grants no authority over another.
- P25 distinguishes an openPass factor, an external method confirmed by the
  owner, and service recovery codes. P26 stores service codes on the selected
  login or labels an outside backup as owner-reported. Neither grants vault
  Emergency Kit recovery authority.
- The [S08 breach source and delivery policy](coverage.md#breach-response-supplement)
  is a separate dependency. Its 13 cases are outside the 99 P21–P26 mobile
  cases. No live catalog, notification channel or incident completion is
  established by this review.
- All original P21–P26 routes remain Beta. The deferred Beta review refines
  those cases; that review alone does not promote any route to MVP or approve
  this implementation handoff.

## Current dependency and client check

Checked on 2026-12-30 against openPass-code main
[`c3ac81f`](https://github.com/opensoft/openPass-code/commit/c3ac81fc74636b75d7a1d8fee90a23eded0c23ab).
Its [hosted main run](https://github.com/opensoft/openPass-code/actions/runs/52143622636)
passed the ordinary non-Apple code jobs. That run is a baseline health check,
not P21–P26 acceptance. The [Android vault client](https://github.com/opensoft/openPass-code/blob/c3ac81fc74636b75d7a1d8fee90a23eded0c23ab/clients/android-vault/README.md)
wraps the configured personal HTTPS vault; a browser Home Screen install uses
the shared web vault. Neither is qualified for these 99 mobile scenarios.

| Predecessor | Current main building block | Still needed for this feature |
| --- | --- | --- |
| [005 mobile vault items](../../../specs/005-mobile-vault-items/plan.md) | [Item controls](https://github.com/opensoft/openPass-code/blob/c3ac81fc74636b75d7a1d8fee90a23eded0c23ab/src/human-vault/web/item-controls.mjs) and [password generator](https://github.com/opensoft/openPass-code/blob/c3ac81fc74636b75d7a1d8fee90a23eded0c23ab/src/human-vault/web/password-generator.mjs) exist. | Bind the selected login, account, vault and revision to each website and saved-vault decision. Qualify mobile fill and review separately. |
| [006 organization and search](../../../specs/006-mobile-organization-and-search/plan.md) | The web vault has [TOTP controls](https://github.com/opensoft/openPass-code/blob/c3ac81fc74636b75d7a1d8fee90a23eded0c23ab/src/human-vault/web/totp.mjs) and a [vault picker](https://github.com/opensoft/openPass-code/blob/c3ac81fc74636b75d7a1d8fee90a23eded0c23ab/src/human-vault/web/vault-picker.mjs). | Recompute findings over currently authorized, unlocked scopes and keep service-code, factor and finding states distinct. |
| [009 account controls](../../../specs/009-mobile-account-controls/plan.md) | [Account device controls](https://github.com/opensoft/openPass-code/blob/c3ac81fc74636b75d7a1d8fee90a23eded0c23ab/src/human-vault/web/account-devices.mjs) and [sign-out controls](https://github.com/opensoft/openPass-code/blob/c3ac81fc74636b75d7a1d8fee90a23eded0c23ab/src/human-vault/web/vault-sign-out.mjs) exist. | Check each protected action after session, membership or device authorization changes; do not credit a cancelled service-session action. |
| [010 access continuity](../../../specs/010-mobile-access-continuity/plan.md) | [Lock](https://github.com/opensoft/openPass-code/blob/c3ac81fc74636b75d7a1d8fee90a23eded0c23ab/src/human-vault/web/vault-lock.mjs), [offline](https://github.com/opensoft/openPass-code/blob/c3ac81fc74636b75d7a1d8fee90a23eded0c23ab/src/human-vault/web/offline-page.mjs) and [managed recovery](https://github.com/opensoft/openPass-code/blob/c3ac81fc74636b75d7a1d8fee90a23eded0c23ab/src/human-vault/web/managed-recovery.mjs) paths exist. | Prove that pending site and vault operations resume only under the original scope and that lock, expiry and offline transitions conceal protected values. |
| Separate S08 source and password-change work | [Incident draft #143](https://github.com/opensoft/openPass-code/pull/143) and [password-change draft #142](https://github.com/opensoft/openPass-code/pull/142) are not merged or pinned. | Recheck their final heads and gates before using them as dependencies. No recurring live feed, real-site change adapter, physical Android notice delivery or RC1 result is qualified here. |

For planning, select the shared mobile web vault in Android Chrome Home Screen
mode and the Android vault app's WebView as separate clients. Hosted disposable
browser and service checks can qualify policy and UI behavior; the signed
Android build and attended physical-device checks at RC1 must qualify device
behavior. Apple testing stays deferred to a future release and its cases stay
unverified. No adopted P21–P26 scenario is excluded. The delivery owner and
product/security reviewer for this feature are Brett, as designated in the
current planning discussion on 2026-12-30. Brett then approved the product
and security implementation handoff. This approval permits implementation
planning against the adopted scenarios; it is not a client, device, live
source, site-adapter or release acceptance result.

## Planned evidence for all adopted scenarios

The [acceptance map](../../../specs/012-mobile-security-fixes/acceptance.md)
holds each case's complete trigger and expected result. The ranges below are
disjoint and cover all 99 selected IDs once (27 + 26 + 12 + 11 + 11 + 12).
Each row needs a case-level result for each supported client; a passing shared
module test cannot substitute for a mobile observation.

| Scenario IDs | Planned evidence and client gate |
| --- | --- |
| P21-01–P21-12 (12) | Disposable multi-vault findings prove distinct login counts, selected scope, incomplete and unknown status, priority, authorization loss and no secret disclosure. Hosted browser UI and accessibility checks precede Android Chrome Home Screen and vault-app checks at RC1. |
| P21-13–P21-27 (15) | Synthetic source revisions and incident records prove response steps, changed and retracted reports, protected history, neutral notification return, selective reopening and source loss. Hosted scoped browser checks precede physical Android notice/return and accessibility checks at RC1; draft S08 evidence is not a mobile pass. |
| P22-01–P22-12 (12) | A disposable HTTPS site and encrypted pending record prove separate site acceptance, saved-vault revision and reassessment, with rejection, missing replies and permission loss. Hosted browser and contract checks precede mobile fill and review. A real-site adapter needs its own qualification before release. |
| P22-13–P22-24 (12) | Optional assistant handoffs use simulated, untrusted replies to prove no secret transfer, exact account and origin binding, manual fallback, cancellation and late-reply refusal. Hosted browser/contract checks precede Android focus and speech checks; no assistant provider or real site is selected by this map. |
| P22-25–P22-26 (2) | Simulated-clock and interrupted-transaction checks enforce the bounded private draft, one original operation and no second site submission. Repeat the expiry and resume path on Android at RC1. |
| P23-01–P23-12 (12) | Disposable same-password groups across authorized vaults prove one-login-at-a-time changes, independent pending states, recomputation and no stale group credit. Hosted browser/contract checks precede both Android client modes. |
| P24-01–P24-11 (11) | Generator, weakness and revision fixtures prove non-secret explanations, a qualified site rule, protected draft expiry and reassessment after confirmed save. Hosted browser/contract checks precede Android generator, fill and accessibility checks. |
| P25-01–P25-11 (11) | Provider simulations distinguish confirmed 2FA from unknown and owner-reported external protection; test QR denial, same-phone setup key, provisional secret disposal, first-code confirmation and interrupted setup. Hosted tests precede physical Android camera, PIN/biometric boundary and TalkBack checks at RC1. |
| P26-01–P26-12 (12) | Disposable service-code sets prove the two-code threshold, separate outside-report credit, protected preview, site-first replacement, revision-bound save and interrupted reconciliation. Hosted checks precede Android masking, copy/reveal, focus and lock checks. Service codes never become the Personal Emergency Kit. |

## Remaining handoff gates

The existing [feature plan](../../../specs/012-mobile-security-fixes/plan.md#review-sequence)
names 005, 006, 009 and 010 as direct predecessors. The
[acceptance map](../../../specs/012-mobile-security-fixes/acceptance.md) already
assigns a planned observation to each of the 99 scenarios. Those are planned
checks, not observed results. The dependency and case map above rechecks the
current baseline, names the delivery owner and assigns evidence to all 99
scenarios without an exclusion; this closes the planning work in task 3.2.
Source presence and ordinary main CI are insufficient to claim predecessor
behavior on either selected Android client. That qualification remains a
delivery gate, and the S08 source and delivery dependency must be reviewed
separately at its then-current head.

Task 3.3 records Brett's product and security handoff approval on 2026-12-30.
Later qualification must record client, version, scenario and observed result,
including denied, interrupted and unknown outcomes. Keyboard, enlarged-text
and screen-reader checks remain product evidence, not a result of this
document review.

## Initial P21 implementation evidence (partial)

The [Personal credential-health PR](https://github.com/opensoft/openPass-code/pull/144)
at `6f6f58ba9686795e81425a82d3e3504a2ae9ded8` separates an empty
Personal login set from no findings and explicitly names checks left
incomplete with and without a selected site catalog. Its browser regression
covers empty, clean and finding states. At that commit, P21-03 was not
complete: it did not preserve an earlier known finding through a partial
scan, show a last successful check time, or
qualify retry and scope on both Android clients. It also does not verify a
live breach source, account 2FA or recovery readiness.

Local type checking and syntax checks passed. The local Chromium run could
not launch because this WSL image lacks `libnspr4.so`. The
[hosted non-Apple run](https://github.com/opensoft/openPass-code/actions/runs/52850510168)
passed at the exact code head, including the [Chromium accessibility
step](https://github.com/opensoft/openPass-code/actions/runs/52850510168/job/163606676063)
covering the new empty, clean and finding states, core tests, Firefox, Edge,
Windows, trusted-device and Android build jobs. The
[SonarCloud PR check](https://sonarcloud.io/dashboard?id=opensoft_openPass-code&pullRequest=144)
also passed. The skipped Apple, Brave and Edge NVDA jobs are outside this
evidence claim. Physical Android and user testing remain at RC1. No P21
scenario is marked complete by this partial change.

## P21 scan recovery follow-up (partial)

The [credential-health recovery PR](https://github.com/opensoft/openPass-code/pull/145)
at `198bed645f062820c7161e4e20055640ccd34964` retains earlier findings
when catalog validation or the latest scan fails, labels and disables those
earlier rows, shows the last completed scan time when available, and offers a
retry. A denied vault read locks and clears the protected report. The browser
regression covers a failed first
check, a failed refresh with earlier findings, a successful retry, lock during
an in-flight scan and denied vault access. Local type checking, syntax and
diff checks passed. The [hosted code run](https://github.com/opensoft/openPass-code/actions/runs/52859461622)
passed at that exact head: the [Chromium accessibility job](https://github.com/opensoft/openPass-code/actions/runs/52859461622/job/163636988503)
passed the new regression, and the aggregate, Edge, Firefox, trusted-device,
Windows, Android build and Chrome 120 fallback checks passed. SonarCloud passed
for code PR #145. Apple, Brave and Edge NVDA jobs were skipped and are not
part of this evidence claim.

This is still not a full P21-03 result. The cross-vault dashboard, all-locked
state, source-specific partial coverage, and both Android client observations
remain unverified. Physical Android and user testing remain at RC1. This
partial browser result does not mark any P21 scenario complete.

## P21 scoped assessment model (partial)

The [scoped security model PR](https://github.com/opensoft/openPass-code/pull/146)
at `e089b3dd774edbb9f0c7aeddabfbe1922c0bf523` builds a protected
assessment from stable vault and item identities. It counts overlapping
findings once, limits reuse relationships to the chosen unlocked and permitted
scope, excludes archived, trashed and restricted logins, and returns no names
or counts if all vaults or the selected vault are locked or lose permission.
It excludes inaccessible items before opening their secrets and represents
unchecked categories as unknown rather than zero. The existing Personal scan
uses the model for completed weak and reused counts and gives a non-secret
reason for a weak password. Returned rows include only checked categories and
authorized scope fields; narrowing to one vault removes any reuse member from
another vault. Local type, syntax and focused model checks passed.
The [hosted code run](https://github.com/opensoft/openPass-code/actions/runs/52870445848)
passed at that exact head on attempt 2. Its [Chromium accessibility job](https://github.com/opensoft/openPass-code/actions/runs/52870445848/job/163680971230)
passed the model and Personal scan assertions, and the aggregate,
Firefox, trusted-device, Windows, Android build and Chrome 120 fallback checks
passed. The first Edge attempt timed out waiting for a popup save response;
the [Edge retry](https://github.com/opensoft/openPass-code/actions/runs/52870445848/job/163680968644)
passed on the same head. SonarCloud passed for code PR #146. Apple, Brave and
Edge NVDA jobs were skipped and are outside this evidence claim.

This is a model and Personal-page result, not a cross-vault dashboard or a
completed P21-01, P21-03, P21-04 or P21-07 scenario. The current pages still
hold Personal, Employee and shared vault sessions separately; they do not yet
feed one authorized, live multi-vault review. A site-breach hint is not proof
of a compromised password, and account 2FA and service recovery readiness
have no confirmed source here. No cross-vault password comparison value is
persisted. Physical Android and user testing remain at RC1.

## P21–P26 implementation foundation (partial)

The [foundation draft](https://github.com/opensoft/openPass-code/pull/147)
at `bf9d8e8aba42bc8c6c212a67727ae82a26880574` adds the T001
current-scope join and a pure T002 progress reducer. The join carries vault
and item identity, scope and source revisions,
scan completeness, breach-source eligibility, service evidence and
original-device recovery capability. It excludes locked, unpermitted,
archived, trashed and restricted logins, holds ambiguous evidence as unknown,
and copies no password value into the joined result. The reducer keeps site,
save and reassessment confirmations separate, rejects late results from a
retired scope, and does not treat a dismissed notice or hidden view as a
completed action. Local focused acceptance tests passed (7/7), as did
TypeScript checking. The [hosted non-Apple code run](https://github.com/opensoft/openPass-code/actions/runs/52877167143)
passed at that exact head. Its [core job](https://github.com/opensoft/openPass-code/actions/runs/52877167143/job/163696719225)
ran all seven new T001 and T002 tests successfully. The aggregate,
Chrome 120 fallback, Firefox, Edge, trusted-device, Windows desktop and
Android build jobs passed, as did [SonarCloud](https://sonarcloud.io/dashboard?id=opensoft_openPass-code&pullRequest=147).
Apple, Brave and Edge NVDA jobs were skipped and are outside this evidence
claim. The [OpenSpec validation job](https://github.com/opensoft/openPass-spec/actions/runs/52877784078/job/163698773765)
and SonarCloud check passed on the evidence draft.

Local review found that a confirmed save advancing a login revision made
its progress disappear from the current-revision view. A follow-up also
found that one login could start duplicate operations in the same scope.
Current code head `f064673cd5cf895bc5957ca29ba91b7aa05a6b84` fixes both,
rejects ambiguous current listings and adds regression assertions for the
saved and later revisions and duplicate operations. Focused tests (7/7),
TypeScript and diff checks passed locally at this head. The
[hosted code run](https://github.com/opensoft/openPass-code/actions/runs/52879589609)
passed at this exact head on attempt 3. The [core job](https://github.com/opensoft/openPass-code/actions/runs/52879589609/job/163704758985)
ran the T001 and T002 tests and passed, as did SonarCloud, Chrome 120,
trusted-device, Windows desktop and Android build jobs. The first Firefox
attempt missed native popup keyboard focus, and its [retry](https://github.com/opensoft/openPass-code/actions/runs/52879589609/job/163711743381)
passed. Edge first timed out awaiting a popup save response, then missed a
browser-owned permission prompt; its [attempt 3](https://github.com/opensoft/openPass-code/actions/runs/52879589609/job/163715984768)
passed on the unchanged head. These retries qualify the code checks but do
not establish physical Android behavior. Apple, Brave and Edge NVDA jobs
were skipped and are outside this evidence claim.

T001 still needs integration with the live authorized inputs. T002 still
needs protected persistence in `store.ts` and mobile flow integration. Both
implementation task boxes in `specs/012-mobile-security-fixes/tasks.md` remain
open. The 99 adopted scenarios, physical Android qualification and RC1 user
testing remain open. This increment does not enable the S08 source, a real
site adapter, the live pilot or a release.

## T002 sealed progress storage increment (partial)

[Code draft #148](https://github.com/opensoft/openPass-code/pull/148) at
`db5f0a7aa05b002cbde7b068321f3eabce11f958` adds an opaque, owner-scoped
Personal progress row and HTTPS
read/write endpoint. The client seal binds ciphertext to the vault ID and
storage version; concurrent or stale writes return a conflict. The row is
included in an encrypted backup, supports an older snapshot without the row,
and is re-encrypted during incident restore. The format accepts action
metadata and rejects unexpected fields that could carry a password or code.

Local focused progress-storage tests passed (2/2), including encrypted backup restore, restart,
owner isolation, stale writes and incident rekey. The standalone HTTPS vault
test passed (7/7) with the new endpoint, the backup/restore test passed
(16/16), and TypeScript and diff checks passed.
[SonarCloud](https://sonarcloud.io/dashboard?id=opensoft_openPass-code&pullRequest=148) and the [hosted code run](https://github.com/opensoft/openPass-code/actions/runs/52889984636) passed at the exact head.
The [core job](https://github.com/opensoft/openPass-code/actions/runs/52889984636/job/163739381393) ran both new T002 tests.
Chrome 120, Firefox, Edge, trusted-device, Windows desktop and Android build jobs passed.
Apple, Brave and Edge NVDA were skipped and are outside this evidence claim.
T002 remains open:
mobile client integration must seal and persist actual confirmed actions,
reconcile conflicts and uncertain replies, and verify lock, revocation and
bounded resumption. T001 live-input integration and all scenario and device
acceptance remain open. No QA deployment or pilot activation followed.

## P21 finding record and summary model (partial)

[Code draft #149](https://github.com/opensoft/openPass-code/pull/149) at
`34b799bf206c10cac654cb2f507eebfdb364d212` adds a Finding record bound
to scope and login revision and a summary that counts each affected login once
across overlapping reasons. Incomplete scans retain an earlier known weak or
reused finding as stale, keep the last successful check time, and cannot claim
an all-clear. A permission withdrawal removes the affected login from the
current projection without crediting a fix. Confirmed gaps, unknown evidence,
held breach reports, external protection and unsupported services stay
distinct. A login can retain references to multiple confirmed incidents while
still counting once. The record carries no password or recovery code.

Local focused T001–T004 acceptance tests passed (19/19), including a
two-vault permission withdrawal and partial scan. TypeScript and staged diff
checks passed. The [hosted non-Apple run](https://github.com/opensoft/openPass-code/actions/runs/52895354450)
passed at the exact code head. Its [core job](https://github.com/opensoft/openPass-code/actions/runs/52895354450/job/163757081249)
ran every new T003 and T004 case successfully. Chrome 120, Firefox, Edge,
trusted-device, Windows desktop and Android build jobs passed, as did
[SonarCloud](https://sonarcloud.io/dashboard?id=opensoft_openPass-code&pullRequest=149).
Apple, Brave and Edge NVDA jobs were skipped and are outside this evidence
claim. The [OpenSpec validation job](https://github.com/opensoft/openPass-spec/actions/runs/52895459372/job/163757426078)
and spec SonarCloud check passed on the draft evidence before this run-link
update; both must pass again on the final evidence head.

This is a pure model increment. T001 and T002 still need live authorized
inputs and client progress integration. T003 and T004 remain open until the
Finding record is wired to those inputs, reuse groups and affected account
review are integrated, and their scenario-level checks pass. No P21–P26
scenario, Android device result or RC1 user test is marked complete here. The
S08 source, real-site adapters, Chrome Web Store listing and live pilot remain
at their separate gates.

## P21 browser security review (partial)

[Code draft #150](https://github.com/opensoft/openPass-code/pull/150) at
`9c3bd1e09de3f7a6e0faebd98da85c595053e547` connects the scoped overview to the standalone Personal scan. The
view shows one distinct affected-login total, five reason groups, selected
scope and last completed check. Categories without a confirming source say
“Not checked” instead of zero. A finding can open its current login; reason
actions focus the matching finding. An incomplete scan retains the previous
check time, marks earlier counts and disables review actions while offering
retry. Locking and permission loss clear protected rows. A synthetic browser
test also renders an authorized two-vault model result with overlapping
reasons, partial coverage, an interrupted source and a withdrawn selection.

Local syntax, TypeScript and diff checks passed; the 12 focused T003–T004
model tests passed. The new browser view test passed (1/1) in local Windows
Chromium. WSL could not launch Chromium because this host lacks `libnspr4.so`.
The [first hosted run](https://github.com/opensoft/openPass-code/actions/runs/52900646281)
passed the existing 53 browser accessibility tests but failed the new test
before execution because it requested Playwright's headless shell, which the
workflow does not install. Code head `9c3bd1e09de3f7a6e0faebd98da85c595053e547` uses the already installed full
Chromium channel. Its [hosted rerun](https://github.com/opensoft/openPass-code/actions/runs/52902075940)
passed the [core job](https://github.com/opensoft/openPass-code/actions/runs/52902075940/job/163778992871),
including the new P21 browser test and all 54 Chromium accessibility cases.
The Chrome 120, Edge, trusted-device, Windows and Android build jobs and
SonarCloud passed on that exact code head. Firefox first timed out opening
an unrelated item-link fixture, then in a sign-out visibility assertion.
Its [attempt 3 job](https://github.com/opensoft/openPass-code/actions/runs/52902075940/job/163792561607)
passed on the unchanged head. The aggregate code check and all required
non-Apple jobs are green. Apple, Brave and Edge NVDA jobs were skipped and
are outside this evidence claim.

T005 is complete for the view and hosted browser check. This is not the live
cross-vault T006 flow: the current page still scans Personal only. T001–T004,
T006 and all P21 scenario checkboxes stay open until current authorized
sources, client progress and complete cross-vault acceptance are joined.
The S08 source and real-site adapters remain separate;
the Chrome Web Store listing stays draft, the live pilot closed, and physical
Android and user testing deferred to RC1.

## P21 reduced-scope review warning (partial T006)

[Code PR #151](https://github.com/opensoft/openPass-code/pull/151) at
`4e15b3867983f91de6fb40651a6363f3ff277cf9` adds a browser warning when an all-vault review loses a vault through
locking or withdrawn permission. The remaining eligible count and reuse groups
are recomputed from permitted vaults, the unavailable vault's protected name
and row are removed, and the review says that changing access is not a fix.
When a source is interrupted, earlier counts are marked incomplete and no
all-clear is shown. A narrowed selection of a withdrawn vault closes to a
protected state.

The focused browser flow passed in local Windows Chromium (1/1), the existing
P21 browser view passed (1/1), and the P21 setup, record and summary model
tests passed (15/15). Browser syntax and diff checks passed. Local review
found three SonarCloud issues in the test and summary expression; the current
head removes them. Repeated Edge failures terminated the desktop keyboard
helper after eight seconds, so its subprocess limit is now twenty seconds
without changing foreground, fill or no-write assertions. The final
[hosted run 52918338752](https://github.com/opensoft/openPass-code/actions/runs/52918338752)
passed the [core job](https://github.com/opensoft/openPass-code/actions/runs/52918338752/job/163832190939),
including both P21 browser checks. Chrome 120, Firefox, Edge, trusted-device,
Windows desktop, Android build and SonarCloud passed. SonarCloud reports zero
open issues. The aggregate code check and all required non-Apple jobs are
green. Apple, Brave and Edge NVDA were skipped and are outside this evidence
claim.

This does not complete T006. The standalone Personal page still lacks live
shared and Employee source acquisition and cross-vault lifecycle handlers.
T001–T004 remain open until their existing models are bound to current
authorized inputs and scenario-level checks. No QA deployment or pilot
activation followed; user and physical Android testing remain deferred to RC1.

## P21 per-source scan guard (partial T006)

[Code draft #152](https://github.com/opensoft/openPass-code/pull/152) at
`5b67953d0c93180bde42f2d73ad3ed0d5e2ade16` adds an authorization check
before and after the browser decrypts each source for a security review. The
current Personal scan uses the guard and discards a candidate result if its
vault identity or key generation changed. The scanner assigns each login to
its verified source, so the same item ID in two vaults remains distinct. It
does not persist password comparison values. A source change clears the prior
Personal review instead of presenting stale findings as a current result.

The focused local browser flow passed 2/2 in Windows Chromium. Its new case
combines two authorized sources with matching passwords, then withdraws one
source before and after decryption. Both withdrawn candidates are discarded;
the remaining authorized scope has no reuse finding and receives no fix
credit. TypeScript, the 13 focused P21 setup, foundation and finding-rule
tests, and the staged diff check passed. The real Personal health, recovery,
travel and sharing browser test passed locally (1/1) in Windows Chromium. The
first hosted run rejected the two newly authorized `GET /v1/vault` checks in
its request-boundary assertion. The follow-up requires exactly those two
same-origin GETs and keeps the no-write and no-external-request assertions.
The local integrated rerun passed at the follow-up head. Hosted checks on
that head passed in [run 52924567136](https://github.com/opensoft/openPass-code/actions/runs/52924567136).
The [core job](https://github.com/opensoft/openPass-code/actions/runs/52924567136/job/163852454823)
passed the affected standalone Chromium accessibility test and the full core
suite. Firefox, Edge, Chrome 120, both trusted-device jobs, Windows desktop,
Android build and SonarCloud also passed at the exact follow-up commit. The
code aggregate check is green. Apple, Brave and Edge NVDA jobs were skipped
and are outside this evidence claim. OpenSpec draft #148 passed validation
and SonarCloud on its evidence branch.

T006 stays open. The two-source test uses controlled browser sources; the
standalone page still acquires only Personal. Shared and Employee vaults need
live source acquisition and access-loss handlers before P21-01, P21-04 or
P21-11 can claim cross-vault acceptance. T001–T004 remain open for the same
live-input and client-progress dependencies. No QA deployment, pilot
activation, store publication or release follows this increment. Physical
Android and user testing remain deferred to RC1.

## P21 live Personal and shared review (partial T006)

[Code draft #152](https://github.com/opensoft/openPass-code/pull/152) at
`930677d3641cef12d9b20dc290d12012aa59acfe` adds an opt-in shared-vault
source to the standalone Personal security review. The page acquires the
current shared directory assignment, unlocks one selected shared vault for
the review, and checks its server authorization and key generation before
and after decrypting its items. Results keep vault identity, so equal item
IDs cannot cross scopes. The Personal list retains only Personal items.
Grant withdrawal, key rotation or loss of the shared source clears its
findings and shared key reference, reruns the available Personal scan, and
shows an unavailable-vault warning instead of an all-clear. The shared
unlock code is cleared from the form after use. No password comparison value
is persisted.

The real service and Windows Chromium test passed locally: the reviewer
scanned one authorized Personal login and one authorized shared login with
the same synthetic password, saw two reused findings, then lost the shared
grant. The browser removed the shared finding, reduced reuse to zero in the
available scope, kept Personal available, and displayed the incomplete-scope
warning. The focused two-source withdrawal tests passed 2/2, including
withdrawal during decryption. The focused review browser test, TypeScript,
JavaScript syntax and diff checks passed. Hosted
[run 52929796841](https://github.com/opensoft/openPass-code/actions/runs/52929796841)
passed at this exact code head. The
[core job](https://github.com/opensoft/openPass-code/actions/runs/52929796841/job/163869533585)
passed the integrated standalone browser test and the full core suite.
Chrome 120, Firefox, Edge, both trusted-device jobs, Windows desktop, the
Android build and SonarCloud passed. Apple, Brave and Edge NVDA were skipped
and are outside this evidence claim. No QA deployment or physical-device
result follows from hosted tests.

T006 remains open. This is one live shared source on the standalone page;
Employee vaults and a complete authorized multi-vault view are not integrated.
The three-second shared-source poll and on-action authorization checks limit
stale results, but do not establish every P21 loss-of-authorization timing
case. T001–T004 and the client and scenario acceptance cases remain open.
S08's source and real-site adapters remain separate, the Chrome Web Store
listing stays draft, the live pilot stays closed, and user and physical
Android testing remain deferred to RC1.

## P21 time-limited Employee review source (partial T006)

[Code draft #152](https://github.com/opensoft/openPass-code/pull/152) at
`e467031345e956b5c857bb2096040b1d7b2e2604` adds an explicit Employee
company choice to the Personal security review. The selected company uses
its existing server authorization, session handle and five-minute sign-in
assurance deadline. The browser checks the permitted item list before and
after the review, reads each current revision under that handle, and keeps
decrypted password values only in the transient scan. It does not renew the
assurance window. Closing the section or locking Personal ends that review
handle and clears Employee findings. A changed or withdrawn membership
removes Employee findings, keeps authorized Personal results, and shows the
reduced-scope warning. The existing Employee server continues to enforce
the deadline and item permissions for every read.

The real service and Windows Chromium test passed locally. One Personal
login and one authorized Employee login with the same synthetic password
produced two reuse findings. Closing Employee removed its result; reopening
required a fresh review. Removing the employee's company membership then
removed the Employee finding, left Personal unlocked and displayed the
incomplete-scope warning. The existing standalone recovery, travel, health
and sharing browser test also passed with this code. TypeScript, JavaScript
syntax and diff checks passed. Local Firefox could not launch in the Windows
sandbox before reaching app code; it is not counted as a Firefox result.
[Hosted run 52935250693](https://github.com/opensoft/openPass-code/actions/runs/52935250693)
passed for this exact head. Its
[core job](https://github.com/opensoft/openPass-code/actions/runs/52935250693/job/163887695080)
passed the Employee browser cases in both Linux Chromium and Firefox and
the standalone accessibility suite. The server test confirming that
Employee activity and repeated unlocks do not restart the original
five-minute assurance window also passed locally. Chrome 120, Edge, Firefox
extension, both trusted-device jobs, Windows desktop, Android build and
SonarCloud passed. Apple, Brave and Edge NVDA were skipped and are outside
this evidence claim.

T006 remains open: the page can include one shared and one Employee source,
but selection of all unlocked vaults, multiple companies, complete category
coverage, and mobile scenario acceptance are not qualified. The browser's
three-second source checks limit stale display but do not prove every
permission-loss timing case. T001–T004 remain open. No QA deployment, store
publication, live pilot or release follows this increment; user and physical
Android testing remain deferred to RC1.

## P21 selected review scope (partial P21-04 and T006)

[Code draft #152](https://github.com/opensoft/openPass-code/pull/152) at
`c1e001eca71de6ad8acffe3d1d2b39e0664149d3` adds a Review scope selector
to the standalone browser credential review. It offers all currently included
unlocked vaults or one included vault. The selected scope recomputes eligible
and affected login counts and reuse groups from the current candidate. A
password match across Personal and another vault disappears from each
single-vault review without claiming that either login was fixed. A rescan
retains the selected scope only while that vault is still available. The
Personal item list remains Personal-only. During a scope change, prior
findings and counts are concealed while the shared and Employee source
authorizations are checked again; a withdrawn source retires its findings.

The focused real-service Employee browser case passed in local Windows
Chromium (1/1): combined review showed two reused logins, Personal-only and
Employee-only each showed zero, a rescan preserved Personal-only, and the
combined result returned when reselected. The integrated shared-vault
browser case also passed (1/1): narrowing to Personal or the shared vault
removed the cross-vault reuse finding. JavaScript syntax, TypeScript and
diff checks passed. A test-only follow-up gives Firefox and Edge sign-out
fixtures 20 seconds for local navigation under hosted load; sign-out and
no-write assertions remain unchanged. The final
[hosted code run 52944131232](https://github.com/opensoft/openPass-code/actions/runs/52944131232)
passed at the exact code head after a failed-jobs-only Firefox retry. Its
[core job](https://github.com/opensoft/openPass-code/actions/runs/52944131232/job/163924385822)
passed the Employee case in Linux Chromium and Firefox and the integrated
shared-vault accessibility case in Chromium. Chrome 120, Edge, Firefox,
both trusted-device jobs, Windows desktop, Android build and SonarCloud
passed. The first Firefox attempt timed out waiting eight seconds for an
unrelated Organization reports sign-in link; that case passed on the
unchanged-head retry. An earlier run's Edge popup and Firefox sign-out
timeouts also passed on subsequent checks. Apple, Brave and Edge NVDA
jobs were skipped and are outside this evidence claim.

This is not full P21-04 acceptance. The browser review currently includes at
most Personal, one selected shared vault and one selected Employee company;
it does not acquire every authorized unlocked vault. Priority-action
recomputation, all categories, physical Android behavior and the remaining
scenario cases are still unqualified. T006 and T001–T004 stay open. No QA
deployment, store publication, live pilot or release follows this draft;
user and physical Android testing remain deferred to RC1.

## P21 scan publication revision guard (partial T001 and T006)

[Code draft #152](https://github.com/opensoft/openPass-code/pull/152) at
`b207885ad635f6e1bc8d44514b1f995857e83331` compares each included
source's item revisions before and after a combined scan. A changed or removed
item discards the whole candidate result before it can publish a stale finding
or cross-vault reuse link. The Employee check also binds the effective role and
audience, because group membership can change while the item revision stays
the same. Only item identifiers and non-secret revision metadata enter the
comparison; passwords remain inside the existing one-scan comparison.

The first [hosted run 52949968275](https://github.com/opensoft/openPass-code/actions/runs/52949968275)
failed its integrated Employee browser case: its display snapshot did not carry
the revision and audience metadata required by the new guard. The follow-up
carried those fields through that snapshot. Local JavaScript syntax, TypeScript
and diff checks passed. Local WSL Chromium could not start because
`libnspr4.so` was absent, so it is not counted as a local browser result.

The corrected [hosted run 52951070365](https://github.com/opensoft/openPass-code/actions/runs/52951070365)
passed at the exact code head. Its
[core job](https://github.com/opensoft/openPass-code/actions/runs/52951070365/job/163940596196)
passed the integrated Employee review in Chromium and Firefox, the existing
grant-withdrawal regression, and the new changed-item, changed-audience and
removed-login regression in Chromium. Chrome 120, Edge, Firefox, both
trusted-device jobs, Windows desktop, Android build and SonarCloud passed.
Apple, Brave and Edge NVDA jobs were skipped and are outside this claim.

This guard checks revisions at scan publication; it does not provide an atomic
service snapshot or complete every authorization-loss timing case. The review
still includes at most Personal, one shared vault and one Employee company,
and lacks complete category and physical Android acceptance. T001–T004 and
T006 remain open. No QA deployment, store publication, live pilot or release
follows this draft; user and physical Android testing remain deferred to RC1.

## P21 multi-company Employee session prerequisite (partial T006)

[Code draft #152](https://github.com/opensoft/openPass-code/pull/152) at
`d5841aaed6f23a737c3d86acad51f797f50bd364` gives each Employee
company its own session review handle. Previously, opening a second
company invalidated the first company's handle in the same signed-in
session. The server now validates and locks each handle by company, while
all handles retain the original five-minute sign-in assurance deadline.
The focused service regression checks two company handles, rejects a
cross-company handle, locks and reopens one company without changing the
other, rejects the earlier handle, and expires both on the original deadline.
The focused Employee suite passed locally (11/11), as did TypeScript and
diff checks.

The first [hosted run 52954152447](https://github.com/opensoft/openPass-code/actions/runs/52954152447)
had a repeatable Edge native popup failure across two attempts: a capture
popup closed before its confirmation sent a vault write. The other enabled
non-Apple jobs and SonarCloud passed. A test-only follow-up at
`2e1eddf8b217fdfe32d1519291bf1c90786d43cc` reopens a fresh Edge
review only when the popup has closed and the fixture observed no write.
It still requires an explicit confirmed save and update, exact revisions,
one item and autofill of the updated login. The
[full hosted rerun 52957144129](https://github.com/opensoft/openPass-code/actions/runs/52957144129)
passed at that exact head. Its core job ran the new multi-company Employee
service regression, and its Edge job passed the native popup confirmation,
revision and autofill checks. Firefox, Chrome 120, both trusted-device jobs,
Windows desktop, Android build and SonarCloud passed. Apple, Brave and Edge
NVDA jobs were skipped and are outside this evidence claim.

This is a server prerequisite, not a completed all-unlocked browser scope.
The client still selects at most one Employee and one shared source. T006,
T001–T004, scenario acceptance, and physical Android qualification remain
open. No QA deployment, store publication, live pilot or release follows.

## P21 multi-company Employee browser review (partial T006)

[Code draft #152](https://github.com/opensoft/openPass-code/pull/152) at
`69d46e659cf2620ac272f5ee18be141b559ed0e1` retains an authorized
review handle for each selected Employee company. Adding another company
does not discard the first; the All unlocked vaults choice recomputes
findings across Personal and both companies, and one-company scope excludes
cross-vault reuse. Locking the Employee section ends its included handles.
If one company loses access, its findings are removed while another
permitted company remains in scope, and the review shows unavailable
coverage rather than treating lost visibility as a fix.

The focused Windows Chromium browser case passed locally (1/1). It saved
disposable matching logins in Personal, Studio and Other, observed three
affected logins in the combined review and zero reuse in Other-only scope,
then withdrew Studio access while Other stayed selected. The remaining
Personal and Other reuse findings remained visible alongside an unavailable
vault warning. JavaScript syntax, TypeScript and diff checks passed. The
[hosted non-Apple run 52962575522](https://github.com/opensoft/openPass-code/actions/runs/52962575522)
passed SonarCloud, Chrome 120, Firefox, Windows desktop, Android build and
both trusted-device jobs and aggregate core. Its Edge job failed an
existing native autofill case after the popup closed and the form stayed
blank; the separate Edge save/update case passed. This increment alone
has no complete hosted-suite claim.

T006 remains open: the client still includes at most one shared vault,
not every unlocked shared source. The remaining source interruption,
priority-action and full scenario cases, T001–T004 integration and RC1
physical Android qualification also remain open. No QA deployment,
Chrome Web Store publication, live pilot or release follows this draft.

## P21 multi-shared browser review (partial T006)

[Code draft #152](https://github.com/opensoft/openPass-code/pull/152) at
`4d321096bfeea150a75fa288cb04deb3ad7cff8e` retains each selected
shared vault's separate unlocked review key. Choosing another shared vault
does not discard the first. The combined review recomputes findings across
Personal and two shared vaults; selecting one vault excludes cross-vault
reuse. Closing the shared section removes its review keys. A withdrawn
shared-vault grant removes only that source's findings, keeps another
permitted shared vault available and warns that the overall scope is
incomplete.

The focused Windows Chromium integration case passed locally (1/1). It
created two disposable shared vaults and matching logins, observed three
affected logins in the combined review and zero reuse in one-vault scope,
then withdrew access to one vault. Personal and the other shared vault
retained their reuse findings with an unavailable-vault warning. JavaScript
syntax, TypeScript and diff checks passed. The
[hosted non-Apple run 52964420760](https://github.com/opensoft/openPass-code/actions/runs/52964420760)
passed at this exact head. The core job ran the two-company Employee case
in Chromium and Firefox and the multi-shared case in Chromium. Edge,
Firefox extension, Chrome 120, both trusted-device jobs, Windows desktop,
Android build and SonarCloud passed. Apple, Brave and Edge NVDA jobs were
skipped and are outside this evidence claim.

T006 remains open pending combined source interruption checks,
priority-action and full scenario acceptance, and
physical Android qualification at RC1. T001–T004 integration also remains
open. No QA deployment, store publication, live pilot or release follows.

The P21-04 follow-up at code head
`4bcef6a4edf85b1d56714e43098cf9fd6f986c7f` orders the review action by confirmed
reason: compromised, reused, weak, missing two-factor and recovery. Its
disposable browser case passed (1/1): the all-vault review chose a confirmed
compromised Work login ahead of a weak Personal login, and Personal-only
scope chose the Personal login without exposing Work. TypeScript, syntax
and diff checks passed. The
[hosted non-Apple run 52966573515](https://github.com/opensoft/openPass-code/actions/runs/52966573515)
has Edge and Firefox extension failures in their existing popup cases. Edge
did not fill the approved form from its native popup, and Firefox did not
move visible keyboard focus to the approval control. These failures are
not counted as passed, and this follow-up does not qualify a real breach
source.

At code head `e4956d7f05497bca9b3df4b06cdb734ec8dc0bc1`, an additional
shared review guard clears the unlock-code input after every scan, including
when the selected shared source was already included. The focused Windows
Chromium integration case passed locally (1/1): a disposable code entered
after a three-vault scan was cleared, and the three reuse findings remained.
JavaScript syntax and diff checks passed. The
[final hosted non-Apple run 52967240215](https://github.com/opensoft/openPass-code/actions/runs/52967240215)
passed at that exact code head. Aggregate core, Edge, Firefox, Chrome 120,
both trusted-device jobs, Windows desktop, Android build and SonarCloud
passed. Apple, Brave and Edge NVDA were skipped and are outside this claim.
This is still partial T006 evidence. The draft does not deploy to QA,
publish the store listing, open the live pilot or release the app.

## P21 overlapping live findings and interrupted source (partial T006)

[Code draft #152](https://github.com/opensoft/openPass-code/pull/152) at
`47a82433d1c28538aee150ebc2dc9774330b15fd` extends the live
Personal and shared-vault browser case with a disposable weak password
reused across three authorized logins. The combined review shows three
eligible and three affected logins, with three weak and three reused
reasons: overlapping reasons do not inflate the affected total. Each
single-vault scope shows one affected login and no cross-vault reuse.

The case interrupts one shared-vault item read. The page labels the scan
incomplete, retains the earlier three weak and three reused findings as
earlier results, disables their actions and offers a retry. After the
source is available again, a fresh scan restores the three-current-login
review. Withdrawing one shared-vault grant then removes that vault's
finding; the remaining two eligible logins still show their weak and
reused reasons alongside an unavailable-vault warning. No lost source is
credited as a fix.

The focused Windows Chromium live browser case passed locally (1/1), as
did JavaScript syntax and diff checks. The
[hosted non-Apple run 52971374761](https://github.com/opensoft/openPass-code/actions/runs/52971374761)
passed at that exact head. The aggregate core job ran the expanded
standalone Chromium case; Edge, Firefox, Chrome 120, both trusted-device
jobs, Windows desktop, Android build and SonarCloud also passed. Apple,
Brave and Edge NVDA were skipped and are outside this claim.
T006 remains open until the Finding and progress models are
bound to current authorized inputs and the complete scenario-level
acceptance is verified. T001–T004 integration and RC1 physical Android
qualification also remain open. The S08 breach source and real-site
adapters stay in their separate gates; this draft does not deploy to QA,
publish the store listing, open the live pilot or release the app.

## P21 live Finding projection (partial T001, T003, T004 and T006)

[Code draft #152](https://github.com/opensoft/openPass-code/pull/152) at
`2e0127875b3c39403c6a4d93afd9bbebc98f36b7` now serves the browser
review from the same typed Finding scope, record and summary modules used
by the mobile model tests. The existing browser scan still validates the
vault and item revisions before publishing. The projection includes only
currently authorized eligible logins and their current weak or reused
results. It leaves breach matches, two-factor status and recovery status
unknown. Changing to a single-vault selection recomputes reuse within
that selection. The model supplies the displayed eligible, affected,
weak and reused counts; disagreement with the scanner clears the review.

The model loads only when a security review starts. A disposable browser
case denied the model asset: the ordinary Personal vault remained usable
while the review reported incomplete. The live Personal and two-shared-vault
Chromium case and the two-company Employee Chromium case passed locally
(1/1 each). The focused QA startup test and TypeScript check passed. The
earlier hosted run
[52977064130](https://github.com/opensoft/openPass-code/actions/runs/52977064130)
failed because its startup test treated Node's experimental warning as the
readiness line; the test now waits for stdout and passed locally. The
corrected [non-Apple hosted run 52977779963](https://github.com/opensoft/openPass-code/actions/runs/52977779963)
passed on attempt 2 at the exact code head. Its first attempt had a
native Edge popup mouse-event timeout; the Edge job alone passed on retry
without a code change. Core, Firefox, Chrome 120, both Chromium
trusted-device jobs, Windows desktop, Android build and SonarCloud passed.
Apple, Brave and Edge NVDA were skipped and are outside this claim. Local
Firefox failed to launch before loading the product (`NS_ERROR_FAILURE`);
the hosted Firefox job passed.

T001–T004 and T006 remain open. The scan-local revision is not durable
source history, the protected progress model is not wired, and the full
P21–P26 scenario acceptance is unfinished. S08 and real-site adapters
remain separate gates, with RC1 physical Android qualification pending.
This draft does not deploy to QA, publish the store listing, open the live
pilot or release the app.

## T002 Personal progress client reconciliation (partial)

[Code draft #152](https://github.com/opensoft/openPass-code/pull/152) at
`e7f839d6e709d763244f6e5ebc62c2ab5942c3c3` adds a client for the
existing owner-only, versioned and sealed Personal progress row. It reads
the protected ledger before applying a model transition, seals the next
version and writes with the expected version. When a write reply is lost,
it rereads the original envelope. Only an exact readback confirms that
write; a competing version is returned for reconciliation without an
automatic replay. If access or the reread is unavailable, the client
returns no protected ledger and awards no progress. Dismissal leaves the
ledger unchanged. The browser asset allowlist serves the client and the
shared progress model; it does not start an action on its own.

Ten focused progress model, client and sealed-store tests passed locally,
including lost reply, competing version, access withdrawal, secret-field
rejection, restart, backup and incident rekey. The local core command
passed with 216 tests, zero failures and one skip after using the Linux
Node binary on the child-script PATH. TypeScript and the QA asset-serving
test passed. [Hosted non-Apple run 52983486823](https://github.com/opensoft/openPass-code/actions/runs/52983486823)
passed on attempt 2 at this exact head. The first Firefox attempt timed
out while navigating to the initial Organization reports page before
product behavior began; that job alone passed on retry without a code
change. Core, Edge, Chrome 120, both Chromium trusted-device jobs,
Windows desktop, Android build and SonarCloud passed on attempt 1.
Apple, Brave and Edge NVDA were skipped and are outside this claim.

T002 remains open: guided actions are not yet bound to this client, and
Employee and shared-vault progress still need custody-compatible storage
and acceptance. Current login revision, authority, service evidence and
original-device capability must be rechecked before showing resumed
progress. This increment does not deploy to QA, publish the store listing,
open the live pilot or release the app.

## P21 source-checked finding detail (partial P21-02)

[Code draft #152](https://github.com/opensoft/openPass-code/pull/152) at
9c5aafc1e180409af00378e85f3d54e52dd942f4 adds a protected,
read-only detail for a selected current finding. It names the saved login,
service or website, account, source vault and each checked reason without
rendering the saved password. It states that viewing or editing a vault item
does not prove the website accepted a change. Closing the detail returns
focus to the originating review row. No progress or mitigation credit follows
from opening or closing it.

Opening the detail or its source action rechecks the current Personal item
revision, the shared-vault grant and item revision, or the Employee review
session and item listing. A changed Personal or shared item retires the
current scan. A failed source recheck conceals the detail, disables earlier
finding actions and offers a new scan. Withdrawal of a shared grant removes
its visible detail and result. The browser renders saved fields as text.

Focused local Windows Chromium cases for the Personal/shared review and the
two-company Employee review passed (1/1 each). The shared case covered
service/account/vault/reason labels, absence of password text, focus return,
a failed source recheck, a fresh scan and grant withdrawal. JavaScript syntax,
TypeScript and diff checks passed. The
[non-Apple hosted run 52991424287](https://github.com/opensoft/openPass-code/actions/runs/52991424287)
passed at this exact code head: aggregate core, Edge, Firefox, Chrome 120,
both Chromium trusted-device jobs, Windows desktop and Android build passed.
SonarCloud passed. Apple, Brave and Edge NVDA were skipped and are outside
this claim. Local strict OpenSpec validation passed all 16 items with no
failures.

P21-02 remains open: there is no per-reason guided action or verified website
change, and navigating to a separate shared or Employee vault does not yet
preserve the originating combined review. Android Home Screen and app behavior
remain for RC1 physical qualification. S08 live source, real-site adapters,
the Chrome Web Store listing, the live pilot and release remain separate.

## P21 selected-vault withdrawal (partial P21-11)

[Code draft #152](https://github.com/opensoft/openPass-code/pull/152) at
3dc0e58df7412b7db58380b47a0c2575c512513d closes a narrowed
security review when the selected shared or Employee vault becomes
unavailable. It immediately removes protected rows, counts and finding
details, disables the ordinary scan action, and offers an explicit Review
all available vaults action. A still-unlocked Personal item save cannot
silently turn that held state into a broader review. Closing the selected
source section follows the same rule. Ordinary combined reviews still
recompute from currently available sources and mark the missing vault as
unavailable rather than counting withdrawal as a fix.

Focused local Windows Chromium shared and Employee browser cases passed
(1/1 each). They covered loss of the selected source, no protected rows
before the explicit action, a disabled ordinary scan, an intentional
broader review and recomputation from remaining permitted vaults. The
shared case also saved a disposable Personal item while the scope was
held and confirmed that this did not bypass the explicit choice.
TypeScript, JavaScript syntax and diff checks passed. The
[non-Apple hosted run 52996484631](https://github.com/opensoft/openPass-code/actions/runs/52996484631)
passed at this exact code head: aggregate core, Edge, Firefox, Chrome 120,
both Chromium trusted-device jobs, Windows desktop and Android build passed.
SonarCloud passed. Apple, Brave and Edge NVDA were skipped and are outside
this claim. Local strict OpenSpec validation passed all 16 items.

This is partial P21-11 evidence. Other lock, session-loss and late-result
paths across both Android clients still require scenario-level
qualification at RC1. This increment did not change temporary QA access, the existing QA vault,
the store listing, the live pilot or release state.

## P21 late-response rejection after access loss (partial P21-11)

[Code draft #152](https://github.com/opensoft/openPass-code/pull/152) at
c313652 adds live browser and service regressions for a successful item
response arriving after its authority has changed. A shared-vault scan holds
a successful response, revokes the reviewer's real grant, then delivers the
response. The withdrawn vault's finding and action do not reappear; the
remaining authorized result is recomputed and the report is not an all-clear.
A Personal scan holds a successful response, signs out in the same tab, then
delivers it. The signed-out view has no finding actions, summary, coverage or
detail. The same-tab action isolates session loss from background-tab locking.
The existing Personal test also covers locking during an in-flight scan and
refusal of a denied item response.

The focused local Windows Chromium case passed (1/1). JavaScript syntax and
diff checks passed. The
[non-Apple hosted run 53001445052](https://github.com/opensoft/openPass-code/actions/runs/53001445052)
passed at code head c313652d7d5689ce971cb209345d8fda6fcdaaaa: aggregate
code tests, core, Edge, Firefox, Chrome 120, both trusted-device jobs,
Windows desktop, Android provider build and SonarCloud passed. Apple,
Brave and Edge NVDA were skipped and are outside this claim. Strict local
OpenSpec validation passed all 16 items. This is test-only evidence for
the browser paths; it does
not close P21-11 across Android Home Screen and app clients. Physical Android
qualification remains at RC1. No QA vault, store listing, pilot or release
state changed.

## P21 accessible security review (partial P21-12)

[Code draft #152](https://github.com/opensoft/openPass-code/pull/152) at
65abfaa2385823e2c642c00b75ab2b4cd9b263e4 labels each protected
finding row by its permitted vault, saved site hostname (or title fallback),
account and saved login title. The priority action names the selected login,
site when distinct, vault and account. The existing review names its active
scope, distinct affected and eligible totals, checked versus unchecked
category counts, and incomplete or reduced-scope state in text. The generic
status announcement does not repeat the synthetic account or password.

The focused local Windows Chromium vault case passed (1/1): a 360 px
viewport at 200% root text size had no horizontal review-panel overflow;
Tab and Enter dismissed the detail and returned focus to its caller; a real
rescan retired a focused detail and moved focus to the visible Credential
health summary. The P21 browser fixtures passed (4/4); the focused
Employee and shared-vault browser cases each passed (1/1). Linux
TypeScript, JavaScript syntax and diff checks passed. The initial
[hosted run 53009633275](https://github.com/opensoft/openPass-code/actions/runs/53009633275)
failed core because an Employee test expected the previous finding name.
That selector and two potentially vacuous withdrawal assertions were
corrected. The
[final non-Apple run 53011867642](https://github.com/opensoft/openPass-code/actions/runs/53011867642)
passed on code head 65abfaa2385823e2c642c00b75ab2b4cd9b263e4:
aggregate code tests, core, Edge, Firefox, Chrome 120, both trusted-device
jobs, Windows desktop, Android provider build and SonarCloud passed.
Apple, Brave and Edge NVDA were skipped and are outside this claim.

This is browser evidence only. It does not claim Android Chrome Home Screen
or vault-app behavior, TalkBack speech, notification return or a live
security source. Those client checks remain at RC1; Apple stays deferred.
The QA vault, Chrome Web Store draft, live pilot and release state were not
changed.

## P21 protected incident checklist (partial P21-13)

The [S08 code draft #143](https://github.com/opensoft/openPass-code/pull/143)
at `85d392421ccd4331362b0502fe06b74ce42ae08f` exposes a copy of
validated incident matches only while the selected vault is unlocked. The
protected Personal history names the source, notice, report date and
revision, shows independent response steps with guidance and outstanding
versus resolved totals, and now labels a saved-service match separately
from a login linked only by password reuse. The site-match label explicitly
says the source has not confirmed account exposure. Relationship wording
describes the recorded match in the past tense, including when a source is
later held or retracted.

A disposable Chromium case stored two distinct incident IDs for the same
reported service and two saved logins, one site match and one reuse-only
link. It checked both labels and the report date, then confirmed that
opening the checklist left both saved items and both encrypted incident
records at revision 1. An owner-reported session review changed only the
chosen incident; the other stayed outstanding after refresh. The incident
model file passed 20/20 local tests, the focused Chromium case passed 1/1,
and Linux TypeScript and diff checks passed. The
[hosted non-Apple run 53018350949](https://github.com/opensoft/openPass-code/actions/runs/53018350949)
passed at the exact code head: aggregate core and Chromium accessibility,
Brave, Firefox, Edge, Windows desktop, Android provider build, both trusted
device jobs and all three Edge NVDA jobs passed. SonarCloud also passed.
The one-shot live HIBP audit and Apple jobs were skipped, outside this
evidence claim.

This remains partial P21-13 evidence. The present HIBP catalog supplies
a service match, not a verified account-exposure claim; no confirmed
account-exposure variant or live-source result is asserted. The two
physical Android clients, TalkBack and notice-return paths remain RC1
gates. The S08 draft and this mobile evidence draft remain separate; no
vault, store listing, pilot or release state changed.

## P21 bound password-change handoff (partial P21-14)

The [S08 incident code draft #143](https://github.com/opensoft/openPass-code/pull/143)
at `f8cefd9476328a219dda7851eac11c07f2976375` binds an active
password step to one current login ID, saved revision, HTTPS origin, account,
incident identity and vault. Opening the login re-reads the vault inventory
before selecting it; changed, archived, mismatched-site, missing-account,
source-held and cross-vault targets are refused. The handoff tells the owner
to confirm the intended site's acceptance before a separate saved update.
It does not submit a website change or mark the incident step complete.

The incident model acceptance passed 21/21 locally. A disposable Chromium
test passed 1/1: two distinct notices and a reused login kept separate
outstanding password steps; opening the affected login left both saved items
and both encrypted incident records at revision 1. TypeScript, JavaScript
syntax and diff checks passed. The
[non-Apple hosted run 53023430199, attempt 2](https://github.com/opensoft/openPass-code/actions/runs/53023430199/attempts/2)
completed successfully on that exact code head. Aggregate core and Chromium
accessibility, Brave, Firefox, Microsoft Edge, Windows desktop, Android
provider build, both trusted-device jobs, all three Edge NVDA jobs, and
SonarCloud passed. On attempt 1, Edge NVDA autofill timed out loading the
disposable local vault page before exercising this change; only that failed
job was rerun and passed on attempt 2. Apple and the one-shot live HIBP
audit were skipped and are outside this claim.

This is partial P21-14 evidence. The separate S08 automatic-upgrade draft
[#142](https://github.com/opensoft/openPass-code/pull/142) has a synthetic
site-verification and saved-revision promotion protocol, but no production
site adapter is registered. The incident handoff has not been joined to a
verified site outcome and cannot credit a changed password. Unknown site
outcomes, a newer edit, separate saved update, independent reuse results,
physical Android clients and accessibility remain open. User testing waits
for RC1; live-source and real-site qualification have separate gates.

## P21 verified password result reconciliation (partial P21-14)

The separate [S08 upgrade draft #142](https://github.com/opensoft/openPass-code/pull/142)
at `b90f4ccf73b6c5e4756fec6371e36da45d569487` now returns the
vault, HTTPS origin, account and prior saved revision only after its
qualified synthetic site flow verifies the new password and atomically
promotes the saved login. The changed exact-result tests passed 22/22
locally; TypeScript and diff checks passed. The new required hosted
synthetic browser job runs site change, pending recovery and linked
one-time-code checks. It passed in
[run 53029345376](https://github.com/opensoft/openPass-code/actions/runs/53029345376);
the full non-Apple run passed on attempt 2 after a targeted rerun of
an unrelated Edge popup confirmation timeout. The required synthetic
upgrade browser job and the Edge popup passed on the exact head.
SonarCloud passed.

The [S08 incident draft #143](https://github.com/opensoft/openPass-code/pull/143)
at `f08a2b2b303c203948a6458f17c6ae58c5c2f525` adds an encrypted
compare-and-swap path for that result. It re-reads exactly one saved
login in the unlocked vault, requires the same incident, report revision,
login, account and site, and requires the saved revision to advance by
one. Only then does it reconcile and credit that one password action.
Another login linked by reuse stays outstanding. Independently completed
non-password work on the changed login stays complete. An uncertain,
stale, cross-vault or repeated result writes no incident completion.
The focused incident model passed 23/23 locally; TypeScript and diff
checks passed. Its
[non-Apple run 53028659861](https://github.com/opensoft/openPass-code/actions/runs/53028659861)
passed on the exact head. SonarCloud passed.

This is a contract and persistence check across two draft branches.
The incident UI does not call the verified upgrade path, and no
production site adapter is registered. The separate guided S08-C02
route still needs owner-handled website sign-in, challenges and
deliberate submission, site acceptance, and a later separate saved
update. It must never start automatic upgrades implicitly. An
uncertain result still needs protected reconciliation. Do not treat
the synthetic outcome as a live website change, Android client
acceptance or a completed P21-14 scenario. Real-site qualification
and physical client checks remain separate RC1 gates.
