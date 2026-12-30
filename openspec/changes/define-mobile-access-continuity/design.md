## Context

Owners need to know which access survives a lost device, a trip or a period without connectivity. This proposal covers 5 workflows and 54 source previews. The [index](coverage.md) preserves the original labels and destinations. [Human password vault](../expand-openpass-password-manager/specs/human-password-vault/spec.md) supplies the existing constraints.

## Goals / Non-Goals

Give each mobile decision an entry, a visible result and a safe way back. Preserve the release boundaries in the catalog. This proposal does not activate a platform feature, issue a credential, expand a role or change a stored record.

## Decisions

Distinguish account proof from vault decryption. Offer established recovery methods and require an online authorization check before restoring ordinary access. Display local expiry separately. Preserve standalone use without a linked wallet. openWallet retains passkey custody.

### Approved design paths

| Start | Decisions and outcomes in the [acceptance scenarios](specs/mobile-access-continuity/spec.md) | Original release guidance |
| --- | --- | --- |
| [P31 Emergency Kit](coverage.md#p31) | Prepare a private copy · Activate a replacement · Resolve uncertainty · Recover access | See [Screen 28](#screen-28-emergency-kit-management) for kit IDs, private output, interrupted activation and recovery. |
| [P32 Lost device](coverage.md#p32) | Contain the selected phone · Report partial containment · Secure or return | Remove access and show partial results. Offline copy handling follows offline support. |
| [P33 Replacement phone](coverage.md#p33) | Establish account access · Restore Personal · Register deliberately | Give users who lose their only phone a complete account and vault recovery route. |
| [P34 Offline Mode](coverage.md#p34) | Prepare this phone · Use the local copy · Enforce expiration · Reconnect safely | See [Screen 30](#screen-30-offline-mode) for the opt-in Personal copy, 24-hour deadline and pending changes. Shared vaults stay online. |
| [P35 Travel Mode](coverage.md#p35) | Plan the trip · Use travel access · End the trip | See [Screen 31](#screen-31-travel-mode) for the safe list, phone cleanup and locked return. |

### Navigation and return

Start kit setup in an open vault or use recovery from the locked vault. A lost-phone report leads through online containment, remaining exposure and optional replacement. Offline and travel settings name the phone, vault and effective time. Returning online starts a permission check before restoring any data.

On return, recheck the account, authority and current record before displaying protected details. An interruption never advances a decision.

- Related paths include [P01 Welcome and onboarding](../define-mobile-onboarding/coverage.md#p01), [P02 Vault home and lock](../define-mobile-onboarding/coverage.md#p02), [P28 Trusted devices](../define-mobile-account-controls/coverage.md#p28), [P29 Account activity](../define-mobile-account-controls/coverage.md#p29), [P37 Automatic backups and sync](../define-mobile-data-portability/coverage.md#p37), [P39 Assisted recovery](../define-mobile-family-and-organization/coverage.md#p39).

### Screen 28 Emergency Kit management

[48 review states](../../../requirements/mobile-design-catalog.md#28-emergency-kit-management) · [Mobile coverage](coverage.md#screen-28-emergency-kit-management) · [P31-01 through P31-13](specs/mobile-access-continuity/spec.md#requirement-p31-emergency-kit)

**Design approved.** Open **Account → Security → Emergency Kit** with Personal unlocked. Return here after skipping [Screen 07](../../../requirements/mobile-design-catalog.md#07-set-up-your-emergency-kit). Use the shared setup steps and the same one-use kit for both the printed text and the QR. [Screen 27](../../../requirements/mobile-design-catalog.md#27-recovery-readiness) handles codes for individual services. Its readiness count is independent of this kit.

**Identify a copy safely.** Show the vault name, status and confirmed active kit ID. **Check my copy** asks the owner to compare the printed label without handing over the code. Explain why the ID alone cannot attest to the contents. For a missing copy, offer replacement while Personal is open. A used or absent kit offers setup. If the current ID is unknown, keep every copy and retry status online.

**Replace without losing access.** Choose **Save a PDF** or **Print a copy**. Confirm the current passphrase or use a fresh fingerprint or PIN on a verified phone authorized for Personal. Show the pending ID, **Not active** and the remaining time. Mask the code and recovery QR together. Each deliberate output carries the complete kit even when the preview is masked. Offer both formats under one ID and deadline. Never reconstruct or reprint an active secret from status.

**Confirm the switch.** Check the ID on the private copy, confirm that it is legible and available outside openPass, then choose **Activate kit**. On the phone route, test continued device access with a second fresh prompt. Recheck authority, the one-use request and its deadline. The service changes the active kit once. Show the confirmed ID before advising disposal of the retired copy. Replacement preserves the current passphrase and item revisions.

| Interruption | What the owner sees | Safe return |
| --- | --- | --- |
| Proof cancelled or private output failed | No new active kit | Retry an authorized choice or cancel. A failed print is never proof of possession. |
| First phone proof reaches 90 seconds or setup reaches its deadline | Setup expired | Discard the proposal. Count delivery time against the earlier of service expiry and ten minutes from challenge issue. |
| Lock before submission | Personal locked | Hide both formats. A same-session return with a copy already accessed may resume within the original deadline. Require fresh acknowledgment and any required fresh phone proof. |
| Reply lost after submission | Keep all copies | Lock, discard pending confirmation and check the active ID after authorized unlock. Either ID may be active. Never repeat activation automatically. |
| Status still unavailable | Keep all copies | Retry only the status lookup. Avoid a disposal recommendation or a claim of success. |

**Recover from locked Personal.** Start with account sign-in. Scan locally or use the printed text when the camera is unavailable. The existing [vault policy](../expand-openpass-password-manager/specs/human-password-vault/spec.md) governs authority. Route a required independent approval to the existing assisted recovery flow. No code is shared with an approver. If the kit is missing, explain available unlock methods. An invalid or consumed kit changes nothing.

**Review the consequences.** Repeat a new passphrase with separate visibility controls and inline mismatch feedback. Confirm once to consume the kit, preserve the items and versions, retire the old passphrase and Personal device permissions and end peer sessions and offline enrollments under policy. Require sign-in and a fresh unlock. Offer a new kit. Re-enable device unlock and offline access only by separate decisions.

**Review boundary.** These states refine P31.1–P31.11 in the original MVP inventory. The design uses sample labels, simulated prompts and a nonfunctional QR. It performs no file, printer, camera, account or vault operations. Standalone use requires no openWallet connection. Passkey custody remains in openWallet.

### Screen 30 Offline Mode

[54 review states](../../../requirements/mobile-design-catalog.md#30-offline-mode) · [Mobile coverage](coverage.md#screen-30-offline-mode) · [P34-01 through P34-14](specs/mobile-access-continuity/spec.md#requirement-p34-offline-mode)

**Design approved.** Open **Offline Mode** in the [Screen 09 profile menu](../../../requirements/mobile-design-catalog.md#09-my-vaults). Show the connection and phone above the Personal copy. A phone can be online with no offline copy, online with a ready copy or disconnected with a locked copy. [Trusted devices](../../../requirements/mobile-design-catalog.md#29-trusted-devices) can show possible offline exposure without enabling it. This remains an opt-in Beta workflow.

**Prepare Personal.** Start with no items selected. The example chooses Summit Travel, Hotel arrival and Travel card. The arrival map has its own checkbox and size. Removing its note deselects the file. Review the device, scope and limit, confirm with the Personal passphrase and wait for authorization and successful encrypted storage. Show the deadline only after success. Policy refusal, cancellation and insufficient space cannot produce a ready badge.

**Keep three clocks separate.** The profile shield concerns online verification. Offline unlock requires the Personal passphrase each time. Locking manually, leaving the app or reaching five idle minutes clears protected views. A shorter policy limit takes precedence. Neither the shield nor the idle timer renews the offline window.

| Moment in the example | What the owner sees |
| --- | --- |
| Tuesday at 9:30 AM | A confirmed refresh starts a maximum 24-hour window ending Wednesday at 9:30 AM. |
| Tuesday at 1:30 PM | Disconnecting leaves 20 hours. Personal is locked until the owner enters the passphrase. |
| Wednesday at 9:00 AM | An amber warning shows 30 minutes left and a reconnect action. The warning threshold is a design example. |
| Wednesday at 9:30 AM | Access expires. Clear visible data, refuse offline unlock and retain any encrypted pending changes. |
| After an authorized online refresh | Show the new confirmed deadline. A network change or completed sync alone never starts a new window. |

**Work offline.** Reveal and copy selected login and card fields deliberately. Open an included attachment explicitly. This proposal expands the original read-only sketch to include optional files and a secure-note edit. Keep draft status distinct from sync. Block unprepared records, shared vaults, autofill, sharing, code management and account actions. The [standalone offline profile](../expand-openpass-password-manager/design.md#standalone-offline-development-profile) and [enrollment policy](../expand-openpass-password-manager/design.md#standalone-browser-enrollment) inform the design. The browser evidence does not qualify a mobile client.

**Reconnect safely.** Lock the local view, then check the original owner, session, profile enrollment, vault and policy before any upload. Confirm current passphrase authority to review a draft. Compare the base revision and the online version. Reuse [P37 conflict review](../define-mobile-data-portability/coverage.md#p37) when another device changed the same note. Show the two values privately. Preserve both, review a new revision or defer. If a response is lost, look up the original operation before allowing another submission. Keep sync confirmation distinct from refreshing the offline copy.

**Handle loss of access.** A failed connection changes no deadline. Observed sign-out, account mismatch or removal blocks offline unlock, refresh and synchronization under the old authority. Preserve pending ciphertext for the rightful owner without exposing it to a replacement account. Ordinary removal needs confirmation and resolution of pending work. Warn before [Travel Mode](coverage.md#p35) takes effect. An excluded vault loses its offline copy and pending local drafts when the policy is observed. Lifting the restriction requires new opt-in.

**Review boundary.** The example uses a simulated clock, a fictional phone and one pending note to demonstrate the decisions. It sets no draft-count limit. The 54 states refine P34.1–P34.10. The proposal keeps standalone access independent of openWallet and leaves passkey storage in openWallet. No product, storage or device behavior changes here.

### Screen 31 Travel Mode

[42 review states](../../../requirements/mobile-design-catalog.md#31-travel-mode) · [Mobile coverage](coverage.md#screen-31-travel-mode) · [P35-01 through P35-14](specs/mobile-access-continuity/spec.md#requirement-p35-travel-mode)

**Design approved.** Open **Travel Mode** from the [Screen 09 account menu](../../../requirements/mobile-design-catalog.md#09-my-vaults). During a trip, the Travel Mode row on My vaults opens the same settings even when no vaults are available. The original nine destinations remain in Future.

**Choose what travels.** The sample starts halfway through a choice, with Family checked. No vault is implicitly safe on a new trip. The owner can select both eligible vaults, either one or neither. Show the phone, number checked, offline availability and organization restrictions. Offer an explanation for a managed rule. Selections are tentative until the owner reviews and confirms.

| Example vault | Selection | Result on this phone |
| --- | --- | --- |
| Personal | Unchecked | Remove its three offline items and included file. If checked instead, keep only the eligible prepared copy with its original deadline. |
| Family | Checked | Show a locked shared vault. A connection and current membership are still required. |
| Opensoft | Managed exclusion | Explain the rule before departure. The owner cannot override it. Check current policy again after the trip. |

**Protect unfinished work.** The review separates **Keep available** from **Remove from this phone**. If Personal has an unsynced edit, pause voluntary setup. Let the owner change the selection or use [Screen 30 Offline Mode](#screen-30-offline-mode) to review and resolve the edit. Return to a fresh review. Explain that an effective restriction removes excluded local drafts even if the owner cannot sync first. Ordinary expiry preserves encrypted pending work. Neither path deletes the online vault.

**Confirm on this phone.** Show the affected phone and how to return before **Confirm and enable**. Lock all vaults. Verify the policy decision and local removal independently. A missing response offers a status check for the original request. An acknowledged restriction with unfinished cleanup offers a local retry. Neither state is ready. Never claim that a different device or files outside openPass were cleaned.

**While away.** Only travel-safe vaults still authorized by current policy appear in My vaults or other entry points. Hide excluded names, counts and item suggestions. Selecting a safe vault uses its ordinary unlock route. An eligible offline Personal copy still requires its passphrase and expires on the original schedule. The [device shield](../../../requirements/mobile-design-catalog.md#29-trusted-devices) reports device verification separately. Travel Mode remains on until an authorized return.

**When home.** Tap **End Travel Mode** and sign in again online. Offline, offer reconnect and keep traveling. Reconnection never restores access by itself. On success, fetch current rights, retain any managed restrictions and show eligible vaults locked. If a membership ended, explain how to contact the owner without revealing the removed vault. A removed offline copy requires a fresh opt-in. A missing return reply keeps the protected view closed until reconciled.

**Mobile scope.** The adopted travel restriction applies to this phone. The [standalone browser policy](../expand-openpass-password-manager/design.md#standalone-travel-restrictions) can apply account-wide. A mobile client must not present an account-wide operation as phone-only or weaken managed policy. Require support for this narrower scope before offering it. No change to other devices, online vault contents, openWallet passkeys or application behavior is authorized by this design.

### Screen 42 Lost device

**Design approved** · [12 previews](../../../requirements/mobile-design-catalog.md#42-lost-device) · [Original destinations](coverage.md#p32) · [P32-01 through P32-09](specs/mobile-access-continuity/spec.md#requirement-p32-lost-device)

From another authorized device select the missing phone under Trusted devices, review the consequences and confirm containment. Return to the receipt before retrying anything.

**Dependencies and limits.** Screen 29 owns registration and grants, Screen 35 owns sessions and Screen 30 owns offline deadlines. If no independent sign-in is available, continue to replacement phone recovery.

| Decision | Views | Expected outcome |
| --- | --- | --- |
| [Target the missing registration](specs/mobile-access-continuity/spec.md#scenario-p32-04-target-the-missing-registration) | Lost or stolen device, Review access, Confirm removal | identify its profile, last use, online sessions and vault grants. Require fresh owner proof for that target. A stale selection or cancellation cannot change another registration. |
| [Separate containment results](specs/mobile-access-continuity/spec.md#scenario-p32-05-separate-containment-results) | Online access removed, Partial result | list sessions, account trust and bound vault permissions separately. Distinguish pending, failed and confirmed results. Check an unknown result before retrying just the incomplete step, without restoring revoked access. |
| [Describe residual exposure](specs/mobile-access-continuity/spec.md#scenario-p32-06-describe-residual-exposure) | Vault access, Offline copies | show affected vaults and the last known offline deadline or uncertainty. Explain that online denial cannot prove remote erasure and that previously revealed passwords may still need replacement. |
| [Continue with independent protection](specs/mobile-access-continuity/spec.md#scenario-p32-07-continue-with-independent-protection) | Secure my account, Other sessions, No other trusted device | reuse P29.1 for deliberate session review, offer sign-in hardening and route to an existing account recovery method when needed. Never depend on approval from the lost phone. |
| [Record the latest result](specs/mobile-access-continuity/spec.md#scenario-p32-08-record-the-latest-result) | Activity receipt | show the same targeted action, time, confirmed outcomes and outstanding work. Refresh privately without exposing keys or interpreting a missing response as completion. |
| [Reenroll a found phone](specs/mobile-access-continuity/spec.md#scenario-p32-09-reenroll-a-found-phone) | Found my device | leave old credentials and permissions retired. Require authorized sign-in, qualification, a new registration and separate vault grants. Finding the phone alone cannot cancel containment. |

### Screen 43 Replacement phone

**Design approved** · [12 previews](../../../requirements/mobile-design-catalog.md#43-replacement-phone) · [Original destinations](coverage.md#p33) · [P33-01 through P33-09](specs/mobile-access-continuity/spec.md#requirement-p33-replacement-phone)

Start with Lost my only device. Complete account recovery, regain the existing Personal vault and then choose whether to register this replacement. Each checkpoint can be resumed independently.

**Dependencies and limits.** Use established provider recovery, the active Emergency Kit and the Screen 06 qualification rules. Support cannot substitute for missing proof. Screen 42 owns lost-phone containment.

| Decision | Views | Expected outcome |
| --- | --- | --- |
| [Regain the original account](specs/mobile-access-continuity/spec.md#scenario-p33-04-regain-the-original-account) | Lost my only device, Verify identity, No sign-in factor | show the existing provider and eligible backup methods. Verify that the returning subject belongs to the same account. Without proof, stop at provider help without requesting the vault passphrase or kit from support. |
| [Contain the previous phone](specs/mobile-access-continuity/spec.md#scenario-p33-05-contain-the-previous-phone) | Remove lost phone | offer explicit targeted containment and retain incomplete outcomes on return. Do not claim that the old phone was removed merely because the replacement signed in. |
| [Locate the existing Personal vault](specs/mobile-access-continuity/spec.md#scenario-p33-06-locate-the-existing-personal-vault) | Unlock Personal, Use Emergency Kit | reuse P02.5 for normal unlock or P31.9 for eligible kit recovery. Keep the existing vault identity and never offer an empty replacement for a locked or temporarily unavailable vault. |
| [Check a recovered passphrase](specs/mobile-access-continuity/spec.md#scenario-p33-07-check-a-recovered-passphrase) | New passphrase, Access restored | confirm restoration of the original items and retirement of superseded recovery authority before success. Show the need for a replacement kit. A rejected or missing reply must be resolved before retry. |
| [Enroll only by choice](specs/mobile-access-continuity/spec.md#scenario-p33-08-enroll-only-by-choice) | Qualify phone, Register replacement, Vault permission | reuse P02.3 and P02.4 for qualification and registration. Explain compatibility limits, allow skipping and require a separate authorized Personal permission. Failed enrollment cannot remove existing passphrase access. |
| [Report remaining work](specs/mobile-access-continuity/spec.md#scenario-p33-09-report-remaining-work) | Recovery summary | show account access, old-device containment, vault access, kit renewal, new registration and vault permission separately. Resume unresolved work without rerunning completed recovery or granting new access. |

### Shared interaction rules

- Use the existing destination for a reused screen. Keep the calling workflow and back destination. Returning must not repeat a decision or count as consent.
- Keep controls and explanations readable with larger text and a screen reader. Give every icon a name and every color state a text equivalent. Restore focus after a sheet closes.
- Until submission, Back or Cancel leaves confirmed state unchanged. After a lost response, look up the decision before retrying. Show unresolved work separately from success.
- On lock or identity change, dismiss protected views, clear sensitive drafts and ignore late results for the retired context. Keep receipts and notifications free of secrets.

### W2-07 Offline deadlines and backgrounding

**Design approved in [wave two](../../../requirements/mobile-design-catalog.md#dependencies-for-wave-two).** Limit offline use to a prepared Personal copy for at most 24 hours after its last authorized refresh. Lock on backgrounding and recheck before rendering.

Require an explicit enrollment, protected local storage, reliable elapsed time and an offline passphrase. If any prerequisite fails, keep that phone online only. Show both the absolute deadline and time remaining. A shorter policy wins. A cancelled unlock, screen wake, time-zone change or successful sync cannot renew the copy. Keep pending encrypted edits unavailable after ordinary expiry. A received travel exclusion takes precedence and removes excluded local drafts.

**Before qualification.** Qualify reliable time across sleep and restart, protected storage, privacy on app switching and cleanup for each client. Keep Apple qualification deferred and show no promise of immediate removal on unreachable phones.

[P34-15 Resume with unreliable time](specs/mobile-access-continuity/spec.md#scenario-p34-15-resume-with-unreliable-time) · [P35-15 Receive a travel exclusion on reconnect](specs/mobile-access-continuity/spec.md#scenario-p35-15-receive-a-travel-exclusion-on-reconnect) · [P32-10 Show a disconnected phone separately](specs/mobile-access-continuity/spec.md#scenario-p32-10-show-a-disconnected-phone-separately)

### W2-10 Owner recovery and helper thresholds

**Design approved in [wave two](../../../requirements/mobile-design-catalog.md#dependencies-for-wave-two).** Keep standalone kit recovery available. For an enrolled assisted plan, require one designated household helper or two distinct designated organization approvers within 24 hours.

Screen 46 should show one current scope per owner, for example one accepted household contact or two of three eligible Northstar recovery administrators. A higher configured minimum wins. Recheck issuer, tenant, group, generation, roles, originating device and current decisions at completion. An explicit denial closes this attempt. Never fall back to one approver if two are required. Recovery on a replacement phone still needs account proof, the active kit and vault-key proof. Helpers cannot read the vault or take custody.

**Before qualification.** The existing [single-approver recovery path](../expand-openpass-password-manager/specs/human-password-vault/spec.md#requirement-household-and-organization-recovery-approval) supplies no evidence for multiple approvals. Keep organization plans requiring a quorum unavailable until the service can verify and consume that set together. Preserve independent company custody rules.

[P33-10 Distinguish a lost factor from a lost kit](specs/mobile-access-continuity/spec.md#scenario-p33-10-distinguish-a-lost-factor-from-a-lost-kit)

### W2-15 Supported files and kit recovery

**Design approved in [wave two](../../../requirements/mobile-design-catalog.md#dependencies-for-wave-two).** Use a versioned, per-client list of accepted formats. Start with local login CSV and verified kit output. Gate provider archives and typed restores separately.

Screen 08 and Screen 44 share the approved CSV profile v1. Accept UTF-8 with a header, comma separators and standard quoted fields, including escaped quotes. Map one login per row with website, username, password and optional title and notes. Permit dropping optional columns after review. Recognize browser and provider CSV by validated mappings. For 1PUX, unencrypted Bitwarden JSON or typed openPass JSON, enable only an explicitly qualified reader and matching version or field layout. Report unsupported entries individually. A kit PDF, its printed equivalent and its QR encode one recovery secret and cannot serve as a migration file or backup.

**Before qualification.** Qualify Android, Windows, Linux and non-Apple browser file pickers, PDF or print output, source profiles, size limits and representative good and rejected files separately. Retain passphrase setup and Start empty. Apple coverage stays deferred. Vendor names do not declare compatibility.

[P31-14 Identify the correct recovery material](specs/mobile-access-continuity/spec.md#scenario-p31-14-identify-the-correct-recovery-material)

## Risks / Trade-offs

A disconnected device may still have an eligible encrypted copy. Explain what can remain elsewhere. Enforce an acknowledged restriction immediately and withhold the ready message until required local retirement is confirmed.

A separate screen for every entry route would duplicate policy and allow conflicting decisions. The [coverage table](coverage.md) instead keeps route-specific checks alongside the common destination. When only part of a path is available, hide unsupported actions or explain the required capability without implying completion.

## Implementation handoff review

This task 3.1 review checks the [64 adopted P31–P35 scenarios](../../../requirements/mobile-spec-adoption.md#p31-p35) against the design decisions and [planned acceptance cases](../../../specs/010-mobile-access-continuity/acceptance.md). The 54 original previews retain their 34 MVP, 11 Beta and 9 Future release suggestions. In particular, the ten original Offline Mode destinations remain Beta and the nine original Travel Mode destinations remain Future. A specification review does not qualify a browser, signed Android app, physical phone or release.

| Path | Accessible names and effective outcomes | Safe cancellation | Interrupted or uncertain response | Loss of authorization |
| --- | --- | --- | --- | --- |
| [P31 Emergency Kit](specs/mobile-access-continuity/spec.md#requirement-p31-emergency-kit) · 14 scenarios | P31-05 names the vault and confirmed non-secret kit ID; P31-07 makes text and QR copies equivalent; P31-13 names controls, errors and focus return without announcing secrets or timer ticks. Website backup codes stay distinct. | P31-01 exposes no code after cancelled proof; P31-02 and P31-08 keep the old kit active until an explicit confirmed replacement; P31-11 leaves a failed recovery locked. | P31-03 and P31-10 keep both copies private and look up the active ID after an unknown activation, without replay. P31-09 enforces the original issue and setup deadlines. | P31-06 requires current authority for the exact open vault and a fresh permitted phone proof when used; P31-12 commits a current-generation recovery once and retires superseded access. Standalone passphrase recovery remains available without openWallet. |
| [P32 Lost device](specs/mobile-access-continuity/spec.md#requirement-p32-lost-device) · 10 scenarios | P32-04 identifies the selected registration beyond its editable name; P32-05 names confirmed, failed and pending session, account-trust and vault-grant results separately; P32-06 describes residual offline exposure. | P32-04 cancellation or a stale target cannot change another phone. Finding a phone does not reverse containment; P32-09 requires new enrollment and vault approval. | P32-02, P32-05 and P32-08 retain the original partial receipt, check an unknown step and retry only what is incomplete. | P32-01 removes the selected online sessions, registration and linked grants without touching another phone. P32-10 reports a disconnected copy's cutoff as known or Unknown and never claims remote erasure. |
| [P33 Replacement phone](specs/mobile-access-continuity/spec.md#requirement-p33-replacement-phone) · 10 scenarios | P33-09 reports account access, old-device containment, original Personal access, kit renewal, registration and vault permission independently; P33-08 names Skip and Enroll as separate actions. | P33-03 and P33-08 permit skipping or cancelling new phone enrollment without undoing confirmed account recovery or passphrase use. | P33-07 resolves a missing recovery reply against the original vault before retry; P33-09 resumes only incomplete steps. | P33-04 requires the original account subject and an established provider route; P33-06 never creates a blank replacement for a locked vault. P33-10 cannot treat a lost factor, missing kit or helper decision as proof it lacks. |
| [P34 Offline Mode](specs/mobile-access-continuity/spec.md#requirement-p34-offline-mode) · 15 scenarios | P34-05 distinguishes connection, enrollment, lock and remaining access; P34-07 names the last successful refresh and absolute deadline; P34-10 announces expiry and interrupted checks without per-tick speech. | P34-06 starts with an empty selection and creates no usable partial copy on cancellation; P34-09 preserves the prior version on cancelled local save; ordinary removal resolves pending edits first. | P34-12 compares base and current revisions before an explicit sync; P34-13 checks the original operation after a lost reply and never blind-resubmits or extends the lease. | P34-08 limits the passphrase-unlocked copy to selected Personal records; P34-10 and P34-15 lock on expiry or unreliable time; P34-11 rejects changed account, enrollment or key authority before sync. Shared vaults remain online only, with at most 24 hours from an authorized refresh. |
| [P35 Travel Mode](specs/mobile-access-continuity/spec.md#requirement-p35-travel-mode) · 15 scenarios | P35-04 and P35-14 name selected, excluded and managed scopes independently of color; P35-06 names affected copies, pending work and cleanup; P35-08 reports readiness only after policy and local cleanup both finish. | P35-04 selection alone changes nothing; P35-06 Back or Cancel leaves confirmed policy intact; P35-07 pauses voluntary activation for unresolved edits. | P35-09 holds protected views and checks the original decision after a lost reply without replay or premature readiness. | P35-05 cannot override managed restrictions; P35-10 blocks excluded entries through search, links and fill; P35-12 ends a trip only after fresh original-account online authority and P35-13 restores only currently eligible locked entries. |

Task 3.2 must recheck current 004 identity, P02 vault access, P28 device trust, P29 sessions, P36 backup and P38 ownership dependencies and map each selected scenario to evidence on both supported Android client modes. The owner must distinguish a hosted disposable browser or service pass from a signed Android build, attended RC1 phone observation and release acceptance. Task 3.3 still requires product and security review before implementation. Standalone openPass keeps the vault passphrase route; openWallet retains passkey custody. No review here enables offline enrollment, travel restriction or live pilot access.

## Review before adoption

[Approved Speckit handoff](../../../specs/010-mobile-access-continuity/spec.md) · [Dependency order](../../../requirements/mobile-speckit-handoff.md#order) · [Handoff decision](tasks.md#speckit-handoff)

**openPass · P31–P35 · 64 scenarios · Formally adopted by Brett on 2026-12-28 without exclusions**

The [Personal recovery contract](../expand-openpass-password-manager/specs/human-password-vault/spec.md#requirement-standalone-personal-emergency-recovery) governs the owner’s kit. P39 adds checks only for enrolled plans. Phone verification has no effect on offline deadlines. Received travel exclusions override pending edits. Browser enrollment alone confers no mobile authority.

Open [P31–P35 in the adoption record](../../../requirements/mobile-spec-adoption.md#p31-p35) for the approved scope and decision. Each row applies to the full linked range. The last column gives an example of evidence to collect later.

| Workflow | Adopted rule | Future check |
| --- | --- | --- |
| [P31 Emergency Kit](coverage.md#p31) · [P31-01…P31-14](specs/mobile-access-continuity/spec.md#requirement-p31-emergency-kit) | Only a confirmed activation replaces the active kit. Paper, PDF and QR represent one recovery secret, distinct from a backup. | Lose an activation reply and present a superseded copy. Check the active identifier, original deadlines and owner proof. |
| [P32 Lost device](coverage.md#p32) · [P32-01…P32-10](specs/mobile-access-continuity/spec.md#requirement-p32-lost-device) | Ending sessions, removing registration and revoking vault grants are different containment actions. Offline exposure has its own cutoff. | Disconnect the missing phone, confirm online removal and attempt renewal. Verify the last known cutoff or unknown status without a wipe claim. |
| [P33 Replacement phone](coverage.md#p33) · [P33-01…P33-10](specs/mobile-access-continuity/spec.md#requirement-p33-replacement-phone) | Replacement recovers the original Personal vault with owner proof. Enrollment on the new phone is optional and separately confirmed. | Omit each required proof in turn and decline enrollment after recovery. Check that no helper substitutes for owner proof or creates another vault. |
| [P34 Offline Mode](coverage.md#p34) · [P34-01…P34-15](specs/mobile-access-continuity/spec.md#requirement-p34-offline-mode) | Explicit Personal enrollment is bounded by the earlier of policy expiry and 24 hours from authorized refresh. Neither sync nor verification renews it. | Sleep through expiry, roll time back and reconnect with conflicting edits. Check the lock before display and reconcile each original write. |
| [P35 Travel Mode](coverage.md#p35) · [P35-01…P35-15](specs/mobile-access-continuity/spec.md#requirement-p35-travel-mode) | Travel exclusion takes priority over local edits and queued work. Ending travel restores only eligible access after an online check. | Reconnect an excluded phone with pending drafts. Check denial before sync, separate cleanup status and fresh offline enrollment. |

## Deferred MVP review

**Brett approved this design on 2026-12-29 as part of D1–D6. Delivery remains deferred.** Keep print separate from private save. For P31.3, warn about queued copies before opening the system sheet. Returning to the app leaves the proposed kit inactive and concealed. Require the owner to collect a readable copy, acknowledge it and activate separately. An unaccounted copy should lead to cancellation before submission. After an uncertain submission, lock Personal, retain both copies and check the original result. Never replay activation.

[Seven print decisions and Spec Kit mapping](../../../specs/010-mobile-access-continuity/deferred-mvp.md) · [Joint review D2](../../../requirements/mobile-deferred-mvp.md#decisions). These examples leave P31.2 and the existing deadlines intact. Printing remains deferred.
<!-- deferred-beta:start -->

## Deferred Beta review

**openPass · Beta 07 · Design approved by Brett · Delivery deferred · 2026-12-29**

**Offline Personal and lost-device limits.** Separate connection, enrollment, vault lock and time remaining. Recommend explicit selection on each phone with a maximum of 24 hours from its last successful authorized refresh, shortened by policy.

Show a fixed local cutoff beside time left. Backgrounding locks immediately. Five idle minutes or a shorter policy limit also locks. The three-minute device indicator cannot extend access. A passphrase can reopen a still-valid copy. At expiry or after clock uncertainty, require a new online refresh. Never include shared vaults, passkeys, two-factor or recovery codes, sharing, autofill or account controls.

**Dependencies.** Receive the menu from 004 and the device status from 009. Keep the 008 comparison separate from synchronization. Apply travel cleanup only on the effective P35 restriction. Do not infer that travel has been selected for delivery.

**Before wider use.** Require protected storage, a profile-bound enrollment, enforceable passphrase protection, reliable elapsed time, current authority and a specified cleanup result. If any prerequisite is unresolved, leave the client online-only. Review edits and attachment conflicts independently of read access.

[Review all 73 combinations](../../../specs/010-mobile-access-continuity/deferred-beta.md) · [Joint decisions](../../../requirements/mobile-deferred-beta.md#decisions) · [Source coverage](coverage.md)

The examples refine existing scenarios. They leave the selected clients, acceptance counts and implementation tasks unchanged.

<!-- deferred-beta:end -->
<!-- deferred-future:start -->

## Deferred Future review

**openPass · Future 07 · Design approved by Brett · Delivery deferred · 2026-12-29**

**Travel Mode on one phone.** Start with no vault implicitly safe. Let the owner review even an empty set. Confirm the exact local impact and require both an effective restriction and verified cleanup before showing readiness.

Block voluntary loss of pending work. An effective exclusion wins before disclosure or sync, including on reconnect. Retire affected copies, drafts, keys and entry points. Require a fresh online return and rebuild only eligible locked entries.

**Dependencies.** Carry 004 and 005 authority, 008 conflict status and 009 device scope into P35. Apply the approved P34 passphrase, maximum 24 hours from authorized refresh, earlier policy deadlines, immediate background lock and five-minute idle limit. No wallet link is needed.

**Before wider use.** Show an unknown operation as unresolved and look it up in the original context. A confirmed restriction persists through network loss. Do not infer cleanup on another device, erase outside exports or convert ordinary offline expiry into a travel exclusion.

[Review all 68 combinations](../../../specs/010-mobile-access-continuity/deferred-future.md) · [Joint decisions](../../../requirements/mobile-deferred-future.md#decisions) · [Source coverage](coverage.md)

The examples refine existing scenarios. They leave the selected clients, acceptance counts and implementation tasks unchanged.

<!-- deferred-future:end -->
