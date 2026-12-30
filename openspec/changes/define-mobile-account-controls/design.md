## Context

Signing in, trusting a phone, opening a vault and acknowledging an alert have different consequences. This proposal covers 4 workflows and 45 source previews. The [index](coverage.md) preserves the original labels and destinations. [Human password vault](../expand-openpass-password-manager/specs/human-password-vault/spec.md) supplies the existing constraints.

## Goals / Non-Goals

Give each mobile decision an entry, a visible result and a safe way back. Preserve the release boundaries in the catalog. This proposal does not activate a platform feature, issue a credential, expand a role or change a stored record.

## Decisions

Show the current account and target device on each sensitive action. Route alerts to an authenticated details screen. Treat account sign-out, permission removal and device removal as distinct actions. Preserve standalone use without a linked wallet. openWallet retains passkey custody.

### Approved design paths

| Start | Decisions and outcomes in the [acceptance scenarios](specs/mobile-account-controls/spec.md) | Original release guidance |
| --- | --- | --- |
| [P27 Account and settings](coverage.md#p27) | Update sign-in methods · Review settings · Review account deletion | See [Screen 34](#screen-34-account-and-settings). Show ownership handoff only when required. |
| [P28 Trusted devices](coverage.md#p28) | Register this phone · Grant one permission · Remove only a permission · Revoke account trust | See [Screen 29](#screen-29-trusted-devices) for profile selection, verification, session review, vault permissions and removal. Offline exposure follows Offline Mode. |
| [P29 Account activity](coverage.md#p29) | Identify a session · Investigate an attempt · End selected sessions | Let the owner inspect and end sessions. Location views are optional enhancements. |
| [P30 Notification Center](coverage.md#p30) | Review an alert · Manage delivery · Clear unread counts | Expose sign-in warnings and private lock-screen delivery from day one. Consolidate other alerts later. |

### Navigation and return

The profile menu opens Account. A device row opens its registration and per-vault permissions. An alert opens the related session or invitation after authentication. Keep Sign out, Remove from account and Delete account visibly distinct and identify which device or account each action affects.

On return, recheck the account, authority and current record before displaying protected details. An interruption never advances a decision.

- Related paths include [P02 Vault home and lock](../define-mobile-onboarding/coverage.md#p02), [P31 Emergency Kit](../define-mobile-access-continuity/coverage.md#p31), [P32 Lost device](../define-mobile-access-continuity/coverage.md#p32), [P34 Offline Mode](../define-mobile-access-continuity/coverage.md#p34), [P38 Family and organizations](../define-mobile-family-and-organization/coverage.md#p38).

### Screen 29 Trusted devices

[54 review states](../../../requirements/mobile-design-catalog.md#29-trusted-devices) · [Mobile coverage](coverage.md#screen-29-trusted-devices) · [P28-01 through P28-14](specs/mobile-account-controls/spec.md#requirement-p28-trusted-devices)

**Design approved.** Start in **Account → Trusted devices**. Put **This phone** first, with its suggested or registered name, protection level and verification status. Open the centered shield for the same verification details as [My vaults](../../../requirements/mobile-design-catalog.md#09-my-vaults). Place Personal directly below it with a separate lock and fingerprint. List other registered devices by name, last use and permission. Distinguish profiles even if names match. A label never identifies a registration on its own.

**Add a device.** Start on the intended phone after sign-in. Reuse [Screen 06](../../../requirements/mobile-design-catalog.md#06-set-up-this-phone) for optional Key Check, a suggested editable name and fresh platform verification. Explain compatibility mode before opt-in, including key exposure in memory and two strong biometric prompts at unlock. Unsupported phones keep the passphrase path. A successful registration leaves Personal locked and phone unlock off.

**Verify independently.** The shield indicates qualification using its outline and current readiness using its fingerprint and text. Use the [approved three-minute ring](../define-mobile-onboarding/design.md#reconcile-the-verification-display), amber in the last 36 seconds, with silent 15-second authorization checks. An eligible early recheck may restart it. Explain loss of contact and require explicit verification after reconnect. Manual lock, leaving the app and five minutes of vault inactivity or a shorter limit clear protected material. Manual and idle lock preserve valid account verification. The proposed Android scenarios use the same deadline. Historical countdown evidence does not qualify this display.

**Set one permission.** Tap Personal to inspect the switch. Enable editing on this phone only with current verification and the vault open. Confirm once locally for that vault without repeating its name or passphrase. Use a closed or open shackle for lock state and an empty, crossed or usable fingerprint for unlock readiness. Opening Personal later requires fresh proof. Other devices have a review and withdrawal path. Remote enrollment remains a separate reviewed request.

| Action | What ends | What stays |
| --- | --- | --- |
| Sign out a session | The selected session | Registration, permissions and other sessions |
| Turn off Personal unlock | That grant and affected bound sessions | Registration, passphrase access and unrelated grants |
| Remove from account | The target registration, all its linked grants, pending proofs and bound sessions | Other registrations, independent sessions, vault contents and revisions |

**Review before removal.** Device activity leads to [session review](coverage.md#p29). Identify the owner, target profile, last use and consequences before fresh authentication. Removing this phone returns it to sign-in. Removing another leaves an independent current session intact. If the response is lost, show an unresolved status and look up the result without sending the action again. Never count a pending operation as success.

**Review boundary.** P28.1–P28.9 are original MVP destinations. P28.10 follows [Offline Mode](../define-mobile-access-continuity/coverage.md#p34) in Beta. A possible offline copy has its own deadline. Do not promise remote erasure. [Lost device](../define-mobile-access-continuity/coverage.md#p32) owns the wider containment flow. All devices and actions here are simulated. Standalone openPass remains independent of openWallet, which retains passkey custody.

### Screen 34 Account and settings

**Design approved** · [78 preview states](../../../requirements/mobile-design-catalog.md#34-account-and-settings) · [State mapping](coverage.md#screen-34-account-and-settings) · [Acceptance P27-01 through P27-19](specs/mobile-account-controls/spec.md#requirement-p27-account-and-settings)

**Entry and profile.** Start from the avatar on [My vaults](../../../requirements/mobile-design-catalog.md#09-my-vaults). The profile card shows a verified address and opens name, picture and email controls. Save presentation changes explicitly. An address change needs proof from the current account and verification at the new address. Keep the old address until both succeed. The sample uses preset names and addresses and never sends mail.

**Sign-in.** Preserve [Screen 04](../define-mobile-onboarding/specs/mobile-onboarding/spec.md#requirement-04-set-up-your-sign-in-method). Start with email link or code. A connected password or optional [openWallet passkey](../define-mobile-wallet-handoffs/coverage.md#x01) can become preferred. Keep required work sign-in separate. Block removal without a verified fallback for both sign-in and recovery. A second factor for the account is independent of [website codes](../define-mobile-organization-and-search/coverage.md#p13) and the [Personal Emergency Kit](../define-mobile-access-continuity/coverage.md#p31).

**This phone.** Reuse [Screen 29](#screen-29-trusted-devices). Verify the phone, open the selected vault and confirm its specific permission independently. Leaving the app locks vaults immediately. Timers can shorten the five-minute inactivity limit and the [30-second clipboard limit](../define-mobile-vault-items/specs/mobile-vault-items/spec.md#scenario-p04-05-respect-clipboard-ownership). The notification example keeps required security email on, explains system denial, and shows the public preview before exposing device and event type. [P30](coverage.md#p30) owns the inbox.

**Sessions.** Security → Active sessions reuses [P29.1](coverage.md#p29). Retain the calling screen when returning. A partial result names the outstanding session. Sign out of this phone ends its session without deregistering it. Account deletion is under Profile, separated from routine sign-out.

**Deletion checklist.** Before any irreversible decision, show the account, ownership obligations, retained copies and records and a route to [encrypted export](../define-mobile-data-portability/coverage.md#p36). A standalone account skips the handoff. Use [Screen 33](../define-mobile-family-and-organization/design.md#screen-33-family-and-organization-management) for Morgan household → Riley Chen and Northstar → Taylor Lee. Each has a separate owner check, recipient decision and result. Alex becomes a household Member and an ordinary Northstar Admin. Taylor appoints Jamie before Alex can leave as the last company admin. A transfer never disposes of a separately owned vault. Unresolved ownership blocks deletion.

**Final review.** Keep my account stops the deletion request without rolling back accepted handoffs. Present the applicable retention terms before acknowledgement. Recheck all obligations, obtain fresh proof and require a distinct final decision. A lost response opens status lookup. A changed account requires another review. The preview cannot delete anything.

**Approval scope.** Approval covers the interaction design. The examples illustrate the original flow. [W2-01](#w2-01-one-verification-clock), [W2-02](#w2-02-deletion-and-retained-records), [W2-04](#w2-04-session-receipts-and-private-alerts) and [W2-12](#w2-12-work-sign-in-and-account-discovery) set the approved conditions for verification, deletion, alerts and authentication. No retention period or platform capability is assumed. P27.1–P27.9 and P27.11 are MVP routes, including the P29.1 reuse. P27.10 is Beta. The sample company path depends on Future company controls and does not change their release tier.

### Screen 35 Account activity

**Design approved** · [12 previews](../../../requirements/mobile-design-catalog.md#35-account-activity) · [Original destinations](coverage.md#p29) · [P29-01 through P29-09](specs/mobile-account-controls/spec.md#requirement-p29-account-activity)

Open Security → Active sessions from Screen 34 or follow a sign-in alert from Notification Center. Select the exact session or historical attempt and return to the caller with its updated state.

**Dependencies and limits.** Screen 29 owns trusted-device changes. Location is an optional estimate. A history entry alone cannot authorize session removal.

| Decision | Views | Expected outcome |
| --- | --- | --- |
| [Separate sessions from attempts](specs/mobile-account-controls/spec.md#scenario-p29-04-separate-sessions-from-attempts) | Active sessions, Sign-in history | mark this phone, client, profile and last activity on active rows. Retain the outcome and time of each historical attempt after sign-out without presenting it as a live session. |
| [Disambiguate devices and estimates](specs/mobile-account-controls/spec.md#scenario-p29-05-disambiguate-devices-and-estimates) | By location, Session details, Location estimate | distinguish session identifiers through safe device and time details, label approximate or unavailable locations and offer the same actions without a map. A location change cannot establish compromise. |
| [Review an unfamiliar success](specs/mobile-account-controls/spec.md#scenario-p29-06-review-an-unfamiliar-success) | Review sign-in, Unrecognized sign-in | resolve the current account and attempt before showing the associated session. Offer targeted sign-out and account protection when unrecognized. Acknowledging or going back cannot terminate a session. |
| [Explain a blocked attempt](specs/mobile-account-controls/spec.md#scenario-p29-07-explain-a-blocked-attempt) | Blocked sign-in | show when the attempt failed and how to review protection. Offer no fictitious session to end and preserve the history after dismissal. |
| [Freeze the sign-out targets](specs/mobile-account-controls/spec.md#scenario-p29-08-freeze-the-sign-out-targets) | Sign out one session, Sign out others | list the exact targets and exclude this session for the others action. A newly arrived session requires a new decision. Cancelling makes no change. |
| [Reconcile a partial sign-out](specs/mobile-account-controls/spec.md#scenario-p29-09-reconcile-a-partial-sign-out) | After sign-out, This phone | show confirmed results individually, refresh unknown targets before retry and retain registrations. On confirmed local sign-out lock vaults and return to sign-in. Otherwise return to the caller with remaining sessions. |

### Screen 36 Notification Center

**Design approved** · [12 previews](../../../requirements/mobile-design-catalog.md#36-notification-center) · [Original destinations](coverage.md#p30) · [P30-01 through P30-10](specs/mobile-account-controls/spec.md#requirement-p30-notification-center)

Open the bell or a private notification. Choose a category, inspect the current event and return with the same filter. Open delivery preferences through Screen 34.

**Dependencies and limits.** P29 owns sign-in response, P21 owns security findings and the Sharing Center owns invitations and links. Read markers do not change those records.

| Decision | Views | Expected outcome |
| --- | --- | --- |
| [Filter the authenticated inbox](specs/mobile-account-controls/spec.md#scenario-p30-04-filter-the-authenticated-inbox) | Notification Center | scope counts and results to this account, show time and status without secrets and distinguish an empty list from unavailable delivery. Refresh must not mark unseen alerts read. |
| [Route a sign-in alert](specs/mobile-account-controls/spec.md#scenario-p30-05-route-a-sign-in-alert) | New sign-in, Unrecognized sign-in | require the correct signed-in account before revealing details. Resolve the original event and reuse P29.7 for an unrecognized attempt. Returning preserves the event even after the session ends. |
| [Reopen a current finding](specs/mobile-account-controls/spec.md#scenario-p30-06-reopen-a-current-finding) | Security alert | open its authorized current state through the dashboard. Show a resolved or unavailable result without repeating mitigation or exposing a locked item. |
| [Separate alert from sharing consent](specs/mobile-account-controls/spec.md#scenario-p30-07-separate-alert-from-sharing-consent) | Sharing invitation, Expiring link, Sharing notifications | show direction and the live invitation or link status. Route to the correct decision without consuming a view, accepting membership or extending a deadline. Expired actions remain unavailable. |
| [Report effective delivery](specs/mobile-account-controls/spec.md#scenario-p30-08-report-effective-delivery) | Notification settings, Delivery options | reuse Screen 34 preferences with required security delivery identified. Explain a system-level block, retain the saved choice and recheck actual permission on return. |
| [Preview quiet delivery](specs/mobile-account-controls/spec.md#scenario-p30-09-preview-quiet-delivery) | Quiet hours, Lock screen | display local start, end, time zone and exceptions. Preview public text without credentials, codes or item names. Muting a delivery cannot defer a security deadline. |
| [Apply read status to reviewed events](specs/mobile-account-controls/spec.md#scenario-p30-10-apply-read-status-to-reviewed-events) | All read | update only the reviewed set, keep new events unread and reconcile failed updates. Announce the remaining count without resolving incidents or clearing activity history. |

### Shared interaction rules

- Use the existing destination for a reused screen. Keep the calling workflow and back destination. Returning must not repeat a decision or count as consent.
- Keep controls and explanations readable with larger text and a screen reader. Give every icon a name and every color state a text equivalent. Restore focus after a sheet closes.
- Until submission, Back or Cancel leaves confirmed state unchanged. After a lost response, look up the decision before retrying. Show unresolved work separately from success.
- On lock or identity change, dismiss protected views, clear sensitive drafts and ignore late results for the retired context. Keep receipts and notifications free of secrets.

### W2-01 One verification clock

**Design approved in [wave two](../../../requirements/mobile-design-catalog.md#dependencies-for-wave-two).** Show three minutes of device verification with silent checks every 15 seconds. Keep vault inactivity independent.

On Screens 06, 09, 29 and 34, show “Device verified” and remaining time in words as well as the ring. Give a text warning at 36 seconds remaining. Only fresh verification or a successful deliberate Reverify while still valid can start another three minutes. Never let a late check reopen the window. If time or authorization cannot be established, show “Verify again”. Backgrounding locks vaults immediately. On return, account for elapsed time and check authorization before showing readiness.

**Before qualification.** Compare Android display, expiry and manual lock against the revised human vault scenarios. Preserve qualification of the earlier countdown as historical evidence only.

[P28-15 Lock without resetting verification](specs/mobile-account-controls/spec.md#scenario-p28-15-lock-without-resetting-verification)

### W2-02 Deletion and retained records

**Design approved in [wave two](../../../requirements/mobile-design-catalog.md#dependencies-for-wave-two).** Require a current, account-specific retention summary before final deletion. Separate loss of access from removal of retained records.

Screen 34 should group the checklist into “Removed with this account”, “Kept under policy” and “Copies outside openPass”. Identify each retained category, responsible service, reason and deadline or specific release condition. Show company custody separately from Personal, exported files, recipient copies and wallet credentials. When the policy cannot be loaded, offer Retry and Keep my account. Use the same review version through acknowledgement and proof. Never promise a universal purge date.

**Before qualification.** The service owner must supply the retention schedule, change identifier and authoritative completion status for each account type. The design selects no legal or storage duration.

[P27-20 Require an applicable retention schedule](specs/mobile-account-controls/spec.md#scenario-p27-20-require-an-applicable-retention-schedule) · [P27-21 Reopen a changed disclosure](specs/mobile-account-controls/spec.md#scenario-p27-21-reopen-a-changed-disclosure) · [P27-22 Distinguish account closure from purge](specs/mobile-account-controls/spec.md#scenario-p27-22-distinguish-account-closure-from-purge)

### W2-03 Ownership and mandatory removal

**Design approved in [wave two](../../../requirements/mobile-design-catalog.md#dependencies-for-wave-two).** Require a current ownership inventory for voluntary exit. Keep immediate company removal available independently of any transfer.

On Screen 34, distinguish “No transfer needed” from “Couldn’t check ownership”. If the company editor is unavailable, route to an authorized management surface for the same company or offer Try again later. Never mark the obligation complete on return alone. Keep the Screen 33 active organizer or admin rule and the outgoing Member or Admin roles. Default to seven days for a new membership invitation and 24 hours for a handoff. Show the authoritative deadline in both accounts, use shorter policy limits and require a new request on expiry.

**Before qualification.** Confirm the directory can return current role versions, pending requests and minimum coverage at commit. Company administration remains Future. The [company offboarding rule](../add-organization-vault-custody/specs/organization-vault-custody/spec.md#requirement-offboarding-without-orphaned-items) governs involuntary removal.

[P27-23 Handle an unavailable ownership check](specs/mobile-account-controls/spec.md#scenario-p27-23-handle-an-unavailable-ownership-check)

### W2-04 Session receipts and private alerts

**Design approved in [wave two](../../../requirements/mobile-design-catalog.md#dependencies-for-wave-two).** Use confirmed service results for each session. Keep required security notices available when optional notifications are disabled.

Screen 35 should show “Ended”, “Still active” or “Checking status” for each reviewed session. Include the last confirmed time and keep newly created sessions outside the old selection. Screen 36 starts with generic lock-screen text and optional push off until consent. Required email is independent of push and quiet hours. Opening an alert after lock or account change resolves its event again. Reading it does not end a session.

**Before qualification.** Confirm the service can correlate a signed-in decision with its original targets, report partial outcomes and distinguish required delivery from optional channels. A location estimate is only a hint.

[P29-10 Resolve a disconnected sign out](specs/mobile-account-controls/spec.md#scenario-p29-10-resolve-a-disconnected-sign-out) · [P30-11 Follow a stale private alert](specs/mobile-account-controls/spec.md#scenario-p30-11-follow-a-stale-private-alert)

### W2-06 Optional export before deletion

**Design approved in [wave two](../../../requirements/mobile-design-catalog.md#dependencies-for-wave-two).** Offer encrypted Personal export only where the Beta workflow is eligible. Keep deletion independently available when that export is unsupported.

Screen 34 should show “Export Personal” with the eligible destination, or explain why it is unavailable. Open Screen 44 separately. Require an unlocked Personal vault, its current passphrase, policy permission and a fresh revision check. Do not substitute a plaintext file. Offer Retry or Continue without export after an unsuccessful attempt. On return refresh the account and checklist. Require fresh deletion proof later, even when an export succeeded.

**Before qualification.** Require destination confirmation and a verifiable output receipt for the same account and snapshot. The owner must understand that deleting the account cannot retrieve an external copy.

[P27-24 Decline an unavailable export](specs/mobile-account-controls/spec.md#scenario-p27-24-decline-an-unavailable-export)

### W2-12 Work sign-in and account discovery

**Design approved in [wave two](../../../requirements/mobile-design-catalog.md#dependencies-for-wave-two).** Confirm the email before showing a company. Require an explicit provider identity binding and current membership before opening work access.

Use the same pre-verification response for new, existing and managed addresses. Show only permitted exact verified domains after proof. If multiple work contexts qualify, require an explicit choice. Separate “Request to join” from “Sign in to work”. Recheck the account’s allowed methods when returning from a provider or changing an email. Keep Personal available only through an independently authorized account. Default to an email link or code for standalone sign-in. Never silently downgrade required work sign-in.

**Before qualification.** Confirm the configured [provider binding](../expand-openpass-password-manager/specs/password-manager-integrations/spec.md#requirement-standalone-configured-provider-sign-in), allowed fallback, tenant and enrollment authority. An unsupported provider or uncertain membership must not open a work session.

[P27-25 Keep the last approved sign in route](specs/mobile-account-controls/spec.md#scenario-p27-25-keep-the-last-approved-sign-in-route)

### W2-16 Breach reports that lose their source

**Design approved in [wave two](../../../requirements/mobile-design-catalog.md#dependencies-for-wave-two).** Require a current eligible report before an actionable breach alert. Preserve prior work when the source loses eligibility.

Screens 22 and 24B–24D should show “Source needs review” with the last successful check when an incident becomes unverified, retired or missing from a complete refresh. Keep a partial scan distinct from evidence of removal. Disable recommendations based solely on the held report. Preserve completed work and ordinary manual account care. An eligible later revision can restore review and reopen only the affected actions. Keep external messages generic and never interpret dismissal as mitigation.

**Before qualification.** Confirm alignment with the separately proposed S08-B01–B06, C01–C04 and D01–D03 at the reviewed revision. Qualify feed eligibility, complete refresh signals and cross-device duplicate suppression before enabling monitoring. The 13 S08 scenarios remain in the other proposal.

[P30-12 Deduplicate private incident alerts](specs/mobile-account-controls/spec.md#scenario-p30-12-deduplicate-private-incident-alerts)

## Risks / Trade-offs

Location estimates and alerts can be misleading. Show source and time, provide an unrecognized activity path and keep private details off the lock screen.

A separate screen for every entry route would duplicate policy and allow conflicting decisions. The [coverage table](coverage.md) instead keeps route-specific checks alongside the common destination. When only part of a path is available, hide unsupported actions or explain the required capability without implying completion.

## Implementation handoff review

This task 3.1 review checks the [62 adopted P27–P30 scenarios](../../../requirements/mobile-spec-adoption.md#p27-p30) against the decisions above and the [acceptance map](../../../specs/009-mobile-account-controls/acceptance.md). It is a specification review, not evidence that either Android client implements these paths. The 45 original previews retain their 33 MVP and 12 Beta release suggestions; reused routes and deferred reviews do not promote a Beta path or change the adopted scenario set.

| Path | Accessible names and effective outcomes | Safe cancellation | Interrupted or uncertain response | Loss of authorization |
| --- | --- | --- | --- | --- |
| [P27 Account and settings](specs/mobile-account-controls/spec.md#requirement-p27-account-and-settings) · 25 scenarios | P27-04 identifies the signed-in account; P27-19 names controls, effective state and errors without secrets and restores focus. Deletion review names retained categories and unresolved obligations. | P27-05 discards an unsaved profile draft; P27-17 leaves the account intact after Cancel; P27-24 allows declining optional export without bypassing the other checks. | P27-18 reconciles the original scoped decision before another attempt; P27-21 reopens a changed retention disclosure. Pending email or factor replacement leaves the prior viable method in place. | P27-07 and P27-25 preserve a policy-approved sign-in route; P27-15, P27-16, P27-20 and P27-23 block voluntary deletion on unknown ownership, admin coverage or retention. Lock and return clear sensitive drafts. |
| [P28 Trusted devices](specs/mobile-account-controls/spec.md#requirement-p28-trusted-devices) · 15 scenarios | P28-05 distinguishes identical device names by registration and profile; P28-08 names qualification, registration, verification and the original three-minute deadline without per-second speech; P28-09 labels each vault permission separately from lock state. | P28-01 and P28-02 create no registration or permission after cancellation; P28-12 changes nothing on Back or Cancel. Qualification alone grants no access. | P28-13 looks up the original result before retry and ignores a late reply for a retired context. P28-15 retains the original verification deadline across vault lock. | P28-04 removes the selected registration with its linked grants and bound sessions; P28-11 removes only the selected vault grant and affected sessions. Verification, grant and session authority remain separate; P28-14 reports possible offline exposure without promising remote erasure. |
| [P29 Account activity](specs/mobile-account-controls/spec.md#requirement-p29-account-activity) · 10 scenarios | P29-04 and P29-05 distinguish live sessions from historical attempts, duplicate device labels and location estimates. P29-09 names each Ended, Still active or Checking status result. | P29-03 and P29-08 freeze exact targets before confirmation; Cancel ends no session and a new session needs a new decision. | P29-09 and P29-10 reconcile the original missing sign-out result per session before retry and exclude a newly arrived session. | P29-06 resolves a current unfamiliar attempt before action. A blocked attempt has no fictitious session to end; confirmed sign-out retains registration and unrelated sessions. |
| [P30 Notification Center](specs/mobile-account-controls/spec.md#requirement-p30-notification-center) · 12 scenarios | P30-02 and P30-04 name channel, permission, account, category, time and effective state without private lock-screen text; P30-09 labels local quiet hours and exceptions; P30-10 announces the remaining count. | P30-02 Cancel retains confirmed preferences; P30-07 merely opening a sharing notice consumes no view or invitation and grants no membership. | P30-10 marks only the reviewed event set read; P30-11 resolves a stale alert against its original account and current state; P30-12 deduplicates a material incident revision. | P30-01, P30-05 and P30-06 authenticate and recheck target authority before detail or action. A denied push permission does not suppress required security email; read state never changes access. |

The implementation owner must recheck current 004 identity, P32 lost-device, P34 offline, P36 export and P38 ownership dependencies before task 3.2. The S08 incident source and private delivery are separate dependencies for P30 security alerts. Standalone openPass cannot require a linked wallet; private passkeys remain in openWallet. Task 3.3 still requires product and security approval before implementation. Hosted browser or service tests, signed Android builds, physical RC1 observations and release acceptance must be recorded as different evidence.

## Review before adoption

[Approved Speckit handoff](../../../specs/009-mobile-account-controls/spec.md) · [Dependency order](../../../requirements/mobile-speckit-handoff.md#order) · [Handoff decision](tasks.md#speckit-handoff)

**openPass · P27–P30 · 62 scenarios · Formally adopted by Brett on 2026-12-28 without exclusions**

Use the [same verification clock](../define-mobile-onboarding/design.md#w2-01-one-verification-clock) and the [company offboarding boundary](../add-organization-vault-custody/specs/organization-vault-custody/spec.md#requirement-offboarding-without-orphaned-items). P38 resolves voluntary ownership obligations, P36 handles optional export and P32 contains a missing phone. Unavailable management blocks voluntary deletion without delaying mandatory removal.

Open [P27–P30 in the adoption record](../../../requirements/mobile-spec-adoption.md#p27-p30) for the approved scope and decision. Each row applies to the full linked range. The last column gives an example of evidence to collect later.

| Workflow | Adopted rule | Future check |
| --- | --- | --- |
| [P27 Account and settings](coverage.md#p27) · [P27-01…P27-25](specs/mobile-account-controls/spec.md#requirement-p27-account-and-settings) | Voluntary deletion requires a complete ownership check, current retention disclosure and fresh proof. Encrypted export is optional. Work sign-in still follows provider policy. | Change the retention version, withhold a company response, skip export and lose a closure reply. Verify separate closure and retention results. |
| [P28 Trusted devices](coverage.md#p28) · [P28-01…P28-15](specs/mobile-account-controls/spec.md#requirement-p28-trusted-devices) | The account phone and each vault grant have independent lifetimes. Only deliberate verification can renew readiness. | Check the 36-second warning, lock with 35 seconds left and return after expiry. Compare trust, grant and session outcomes. |
| [P29 Account activity](coverage.md#p29) · [P29-01…P29-10](specs/mobile-account-controls/spec.md#requirement-p29-account-activity) | Ending selected sessions leaves registration intact. A new session cannot join a previous retry set. | Interrupt one of several sign-outs and create a new session. Check the original identities, dates and unresolved result. |
| [P30 Notification Center](coverage.md#p30) · [P30-01…P30-12](specs/mobile-account-controls/spec.md#requirement-p30-notification-center) | The authenticated inbox resolves events afresh. Push starts off, public text stays generic and required security email remains independent. | Deny push, cross quiet hours, repeat an alert and switch accounts. Verify redaction, delivery choices and no action on read. |

## Deferred MVP review

**Brett approved this design on 2026-12-29 as part of D1–D6. Delivery remains deferred.** On P27.11, keep **Keep my account** available before submission. If the account service cannot describe each retention rule or confirm owner and administrator coverage, identify the missing check and withhold final deletion. In the full design, bind a fresh review and proof to the exact decision. After submission replace the action with a check of the same request. Show closure and category-specific disposal independently. A signed-out receipt omits private data.

[Three decision examples and Spec Kit mapping](../../../specs/009-mobile-account-controls/deferred-mvp.md) · [Joint review D1](../../../requirements/mobile-deferred-mvp.md#decisions). These examples preserve the approved P27-17, P27-18 and P27-22 requirements and current delivery exclusions.
<!-- deferred-beta:start -->

## Deferred Beta review

**openPass · Beta 06 · Design approved by Brett · Delivery deferred · 2026-12-29**

**Account exit, offline exposure and private alerts.** Keep ownership, account trust, session location and notification delivery as separate decisions. A saved preference may differ from what the phone permits.

The deletion checklist returns to each unresolved responsibility after a handoff. The device page separates online removal from possible offline access. Alert previews start generic, and estimated locations always have a list alternative.

**Dependencies.** Use the signed-in account from 004. A 007 grant, 008 export or 011 ownership transfer settles only its own effect. Carry offline uncertainty to 010. Preserve D1 for final deletion and retained records.

**Before wider use.** Require current ownership and administrator information, authoritative registration results and per-client permission reporting. Keep company-specific controls unavailable pending the Future roster. A policy-approved manual route can still be explained.

[Review all 22 combinations](../../../specs/009-mobile-account-controls/deferred-beta.md) · [Joint decisions](../../../requirements/mobile-deferred-beta.md#decisions) · [Source coverage](coverage.md)

The examples refine existing scenarios. They leave the selected clients, acceptance counts and implementation tasks unchanged.

<!-- deferred-beta:end -->
