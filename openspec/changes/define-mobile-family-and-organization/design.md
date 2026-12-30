## Context

A membership, a recovery approval and a beneficiary designation are easy to confuse. None should silently confer the other two. This proposal covers 3 workflows and 40 source previews. The [index](coverage.md) preserves the original labels and destinations. [Human password vault](../expand-openpass-password-manager/specs/human-password-vault/spec.md) supplies the existing constraints.

## Goals / Non-Goals

Give each mobile decision an entry, a visible result and a safe way back. Preserve the release boundaries in the catalog. This proposal does not activate a platform feature, issue a credential, expand a role or change a stored record.

## Decisions

Display issuer, group and role before a decision. Separate membership invitations, co-approval of recovery and delayed beneficiary access into independent records. Preserve standalone use without a linked wallet. openWallet retains passkey custody.

### Approved design paths

| Start | Decisions and outcomes in the [acceptance scenarios](specs/mobile-family-and-organization/spec.md) | Original release guidance |
| --- | --- | --- |
| [P38 Family and organizations](coverage.md#p38) | Invite a family member · Discover an organization · Manage groups and administrators · Transfer ownership | See [Screen 33](#screen-33-family-and-organization-management) for the Beta household and handoff proposals and the Future company controls. |
| [P39 Assisted recovery](coverage.md#p39) | Configure helpers · Decide a request · Restore with proof · Reject stale authority | Requires verified helpers, separation of roles and a recovery approval policy. |
| [P40 Emergency Access](coverage.md#p40) | Designate a beneficiary · Start a waiting period · Cancel before release · Release or revoke narrowly | Beneficiary grants need waiting periods, cancellation and a tested revocation path. |

### Navigation and return

Choose the household or organization before editing its roster. Open recovery policy to choose eligible contacts and review requests. Beneficiary access starts from a separate invitation and waiting-period view. Never route a recovery helper directly into the owner's vault.

On return, recheck the account, authority and current record before displaying protected details. An interruption never advances a decision.

- Related paths include [P20 Shared vaults](../define-mobile-sharing/coverage.md#p20), [P27 Account and settings](../define-mobile-account-controls/coverage.md#p27), [P31 Emergency Kit](../define-mobile-access-continuity/coverage.md#p31), [P33 Replacement phone](../define-mobile-access-continuity/coverage.md#p33).

### Screen 33 Family and organization management

**Design and ownership policy approved** · [75 preview states](../../../requirements/mobile-design-catalog.md#33-family-and-organization-management) · [State mapping](coverage.md#screen-33-family-and-organization-management) · [Acceptance P38-01 through P38-20](specs/mobile-family-and-organization/spec.md#requirement-p38-family-and-organizations)

**Entry and return.** From [My vaults](../../../requirements/mobile-design-catalog.md#09-my-vaults), open the avatar, then **Account → Family & organizations**. Keep the central shield for device status. Show a household and a company only within the signed-in person's current directory. Each card names the scope, role, active people and separate outstanding requests. Open a card or review the named request queue. Back returns to the parent list or calling screen. Dismissal never submits a draft. Reopen a pending decision from its scope. A lost reply needs a status check, even after navigating away.

**Household · Beta.** Open Morgan household. Alex Morgan owns it, Riley Chen helps organize it and Jamie Reed is a member. Casey Park is invited and excluded from the active count. Pick Ali Reyes, review the account, sender, household, Member role, acceptance deadline and limits, then send or cancel. The owner can withdraw while pending. Only the intended verified recipient can accept. A decline, withdrawal or expiry closes that invitation. Refresh both lists. A wrong account sees no protected details.

Before removing a member, preview all membership-dependent rights and remaining independent access. A person keeps their own Personal vault and its recovery path. The household keeps its shared items. Joining alone confers no vault grant, [assisted recovery](coverage.md#p39) or [emergency access](coverage.md#p40). See [private Personal and Family shared vaults](../add-organization-vault-custody/specs/organization-vault-custody/spec.md#requirement-private-personal-and-family-shared-vaults).

**Company discovery · Future.** Northstar has verified `northstar.example`. The subdomain `studio.northstar.example` needs separate proof. The example displays a fictional TXT name and value. Pending and failed checks leave discovery inactive. Retry a corrected proof or return later. A successful check establishes control of that exact domain alone. Offer Morgan Hall a request only when discovery is allowed, the verified email domain matches exactly and required company sign-in succeeds. Do not disclose a private directory to a nonmatch. The signed-in person chooses whether to request membership. An authorized reviewer decides the named request after checking current policy. Approval adds a member. Groups and vault access are separate decisions. Follow the [active organization directory](../add-organization-vault-custody/specs/organization-vault-custody/spec.md#requirement-active-organization-directory).

**Groups and administrators · Future.** Review effective access with current restrictions before editing a team. Only the [Screen 32 vault owner](../define-mobile-sharing/design.md#screen-32-shared-vaults) controls that vault's grants. P38 manages membership in an existing group. No group editor can assign a vault role here.

| Review at Northstar studio | Result after confirmation |
| --- | --- |
| Add Riley to Design team without a direct grant | The existing group grant supplies Viewer. Riley cannot edit items or manage the vault. |
| Remove Jamie from Design team | The inherited Viewer path ends. The independent direct Editor grant survives. Screen 32 shows the inverse starting from the same two grants. |
| Remove Sam West, whose only path is the team | Deny online access at removal. Require the affected key update before writes resume. A failed update never restores membership. Retry the key update alone. Past copies and website passwords may still need attention. |

Before changing an admin role, show who can manage people and groups afterward. Protect the last required admin, block self-promotion and review any pending transfer affected by a demotion. Administration does not add item access or [Super Admin recovery](../add-organization-vault-custody/specs/organization-vault-custody/spec.md#requirement-scoped-super-admin-recovery). Removing a group role is distinct from business offboarding. Apply [independent custody and item access](../add-organization-vault-custody/specs/organization-vault-custody/spec.md#requirement-independent-custody-and-item-access) to every remaining path.

**Transfer ownership · Beta handoff.** Choose the exact household or organization before naming an eligible active successor. The company example exercises the same two handoff destinations. Its company management entry remains Future. Show the prior and resulting duties of both parties, the unchanged grants and any required admin minimum. Alex confirms identity afresh for this specific request. The device shield alone cannot send or accept it. One pending request leaves Alex in charge. Only the named successor can review, decline or separately verify and accept the current request.

| Outcome | What each party can rely on |
| --- | --- |
| Alex cancels, the successor declines or time runs out | Close the pending request. Keep the current owner and reject later acceptance. |
| Wrong account, expired authority or changed membership | Withhold unauthorized details. Block the old decision. Recheck eligibility and start a fresh review where appropriate. |
| A reply is missing | Display the last confirmed owner and an unresolved result. Check the original decision without resubmitting. A pending or unknown response never counts as success. |
| A handoff is confirmed | Show the same scope and roles to both people. Update their controls together. Vault owners, keys, grants, data, custody, recovery and unrelated memberships stay unchanged. |

**Approved ownership policy.** Limit household successors to active organizers and company successors to active admins of the same organization. On confirmed acceptance, the outgoing household owner becomes a Member and the outgoing company owner becomes an ordinary Admin. Preserve at least one active company admin besides the owner, including on departure. If Alex becomes the last admin after a transfer to Taylor, Taylor must ensure another active admin is in place before Alex can leave through [account deletion](../define-mobile-account-controls/design.md#screen-34-account-and-settings). Do not delay the separate revocation of company access during offboarding.

Approval covers the design and these role rules. The original simulated previews show the recommendations as presented for review. [W2-03](#w2-03-ownership-and-mandatory-removal) sets the approved defaults for the invitation and handoff deadlines. No release decision follows from this approval.

**Preview limits.** The named account switches, retry controls, simulated checks and receipts are design aids. No messages, DNS requests, credentials or account changes occur. The original P38.1–P38.3 and P38.11–P38.12 are Beta proposals. P38.4–P38.10 are Future proposals. Neither label authorizes a release.

### Screen 46 Assisted recovery

**Design approved** · [13 previews](../../../requirements/mobile-design-catalog.md#46-assisted-recovery) · [Original destinations](coverage.md#p39) · [P39-01 through P39-10](specs/mobile-family-and-organization/spec.md#requirement-p39-assisted-recovery)

Open Recovery plans to configure helpers or request support from a replacement phone. Track each decision on the initiating request, then use the owner’s current kit and vault proof to restore.

**Dependencies and limits.** Membership or routine administration never appoints a helper. Family and organization examples represent different requests. Approval alone cannot unlock a vault, even where the earlier sketch abbreviates owner proof.

| Decision | Views | Expected outcome |
| --- | --- | --- |
| [Enroll an independent helper](specs/mobile-family-and-organization/spec.md#scenario-p39-05-enroll-an-independent-helper) | Recovery plans, Family contacts, Contact invitation | name the vault, account and approval duty before inviting. Require verified acceptance by a distinct eligible person. Pending, declined or withdrawn invitations count for no recovery authority. |
| [Define a scoped approver set](specs/mobile-family-and-organization/spec.md#scenario-p39-06-define-a-scoped-approver-set) | Organization policy, Assign administrators | identify the issuer, tenant, group, protected scope, threshold and eligible designated approvers. Exclude the requester and prevent an impossible threshold. A recovery role adds no ordinary item access. |
| [Start one recovery request](specs/mobile-family-and-organization/spec.md#scenario-p39-07-start-one-recovery-request) | Request help, Approval progress | bind the initiating phone, account, vault, generation, current policy and deadline. Display independent decisions still needed. Refresh and resend cannot duplicate a request or extend its deadline. |
| [Count only eligible decisions](specs/mobile-family-and-organization/spec.md#scenario-p39-08-count-only-eligible-decisions) | Family approval, Admin approval | show the requester, intended phone, scope and time without any vault secret. Require independent verification. Reject self-approval, duplicate, cross-tenant or stale decisions. A denial releases no recovery material. |
| [Restore only with owner proof](specs/mobile-family-and-organization/spec.md#scenario-p39-09-restore-only-with-owner-proof) | Ready to restore, New passphrase, Access restored | keep the vault locked until the owner supplies the active kit and vault-key proof. Require a confirmed replacement passphrase. Restore the original records and retire superseded rights without exposing contents to helpers. |
| [Expire outstanding authority](specs/mobile-family-and-organization/spec.md#scenario-p39-10-expire-outstanding-authority) | Expired request | invalidate outstanding approvals, identify why the old request cannot proceed and offer a fresh eligible request. No late decision can reopen the retired request. |

### Screen 47 Emergency Access

**Design approved** · [15 previews](../../../requirements/mobile-design-catalog.md#47-emergency-access) · [Original destinations](coverage.md#p40) · [P40-01 through P40-11](specs/mobile-family-and-organization/spec.md#requirement-p40-emergency-access)

Invite a verified beneficiary to an explicit set of eligible vaults. A later access request starts a separate waiting period. Review from either account and cancel before release or revoke afterward.

**Dependencies and limits.** Emergency access does not establish recovery authority or ownership. The private-vault example excludes Family and company vaults. The approved waiting and access windows are defined in [W2-11](#w2-11-emergency-waiting-and-access-windows).

| Decision | Views | Expected outcome |
| --- | --- | --- |
| [Identify a beneficiary and scope](specs/mobile-family-and-organization/spec.md#scenario-p40-05-identify-a-beneficiary-and-scope) | Emergency Access, Add beneficiary, Choose vaults | name each selected vault, view-only access and inclusion of all current and future items in that vault. Reject self-selection and ineligible shared or work data. Recommend a dedicated vault for a smaller audience. |
| [Check waiting and alert policy](specs/mobile-family-and-organization/spec.md#scenario-p40-06-check-waiting-and-alert-policy) | Waiting period, Notifications | show the applicable delay, release limits and owner notification channels. Require an explicit review after any scope change. An undeliverable alert follows policy without accelerating release. |
| [Accept the designation independently](specs/mobile-family-and-organization/spec.md#scenario-p40-07-accept-the-designation-independently) | Review invitation, Accept invitation | verify the exact recipient and current invitation before displaying terms. Acceptance records eligibility only. Decline, expiry or withdrawal yields no access. |
| [Start a single waiting period](specs/mobile-family-and-organization/spec.md#scenario-p40-08-start-a-single-waiting-period) | Request access, Waiting for access | verify identity and current scope and show both parties the same service deadline and time zone. Retries must resolve the original request. Never shorten the waiting period or disclose items early. |
| [Stop a pending release](specs/mobile-family-and-organization/spec.md#scenario-p40-09-stop-a-pending-release) | Owner notification, Review request, Cancel request, Cancellation receipt | record the authoritative cancellation, notify both parties and prevent late release. If access already started, show that state and route to revocation without falsely claiming cancellation. |
| [Release narrowly after the deadline](specs/mobile-family-and-organization/spec.md#scenario-p40-10-release-narrowly-after-the-deadline) | Beneficiary access | recheck identity, unchanged scope, eligibility, available key authority and policy. Show the access deadline and permit only viewing until the deadline. Exclude editing, resharing, export, recovery and offline use. |
| [End beneficiary access](specs/mobile-family-and-organization/spec.md#scenario-p40-11-end-beneficiary-access) | Revoke access | deny future opens, clear protected views on notice and show a scoped receipt. Preserve ownership, unrelated grants and history. Explain that previously observed information cannot be recalled. |

### Shared interaction rules

- Use the existing destination for a reused screen. Keep the calling workflow and back destination. Returning must not repeat a decision or count as consent.
- Keep controls and explanations readable with larger text and a screen reader. Give every icon a name and every color state a text equivalent. Restore focus after a sheet closes.
- Until submission, Back or Cancel leaves confirmed state unchanged. After a lost response, look up the decision before retrying. Show unresolved work separately from success.
- On lock or identity change, dismiss protected views, clear sensitive drafts and ignore late results for the retired context. Keep receipts and notifications free of secrets.

### W2-03 Ownership and mandatory removal

**Design approved in [wave two](../../../requirements/mobile-design-catalog.md#dependencies-for-wave-two).** Require a current ownership inventory for voluntary exit. Keep immediate company removal available independently of any transfer.

On Screen 34, distinguish “No transfer needed” from “Couldn’t check ownership”. If the company editor is unavailable, route to an authorized management surface for the same company or offer Try again later. Never mark the obligation complete on return alone. Keep the Screen 33 active organizer or admin rule and the outgoing Member or Admin roles. Default to seven days for a new membership invitation and 24 hours for a handoff. Show the authoritative deadline in both accounts, use shorter policy limits and require a new request on expiry.

**Before qualification.** Confirm the directory can return current role versions, pending requests and minimum coverage at commit. Company administration remains Future. The [company offboarding rule](../add-organization-vault-custody/specs/organization-vault-custody/spec.md#requirement-offboarding-without-orphaned-items) governs involuntary removal.

[P38-21 Resolve the transfer deadline](specs/mobile-family-and-organization/spec.md#scenario-p38-21-resolve-the-transfer-deadline) · [P38-22 Recheck a departing administrator](specs/mobile-family-and-organization/spec.md#scenario-p38-22-recheck-a-departing-administrator)

### W2-10 Owner recovery and helper thresholds

**Design approved in [wave two](../../../requirements/mobile-design-catalog.md#dependencies-for-wave-two).** Keep standalone kit recovery available. For an enrolled assisted plan, require one designated household helper or two distinct designated organization approvers within 24 hours.

Screen 46 should show one current scope per owner, for example one accepted household contact or two of three eligible Northstar recovery administrators. A higher configured minimum wins. Recheck issuer, tenant, group, generation, roles, originating device and current decisions at completion. An explicit denial closes this attempt. Never fall back to one approver if two are required. Recovery on a replacement phone still needs account proof, the active kit and vault-key proof. Helpers cannot read the vault or take custody.

**Before qualification.** The existing [single-approver recovery path](../expand-openpass-password-manager/specs/human-password-vault/spec.md#requirement-household-and-organization-recovery-approval) supplies no evidence for multiple approvals. Keep organization plans requiring a quorum unavailable until the service can verify and consume that set together. Preserve independent company custody rules.

[P39-11 Refuse a plan without enough approvers](specs/mobile-family-and-organization/spec.md#scenario-p39-11-refuse-a-plan-without-enough-approvers) · [P39-12 Resolve the helper window once](specs/mobile-family-and-organization/spec.md#scenario-p39-12-resolve-the-helper-window-once) · [P39-13 Consume one approved recovery](specs/mobile-family-and-organization/spec.md#scenario-p39-13-consume-one-approved-recovery)

### W2-11 Emergency waiting and access windows

**Design approved in [wave two](../../../requirements/mobile-design-catalog.md#dependencies-for-wave-two).** Default to a seven-day wait followed by at most 24 hours of view-only access to explicitly selected private vaults.

Screen 47 offers 3, 7, 14 or 30 days where permitted, subject to stricter policy. Use elapsed 24-hour days with service timestamps and show exact local deadlines to both people. Disclose that all current and future items in selected vaults are included. Suggest a dedicated vault. Invite acceptance starts no clock. Send required inbox and verified-email notices on request, 24 hours and one hour before release, and on release or closure. Push remains optional. A failed required notice blocks release and requires a new request after repair.

**Before qualification.** Require reliable server time, durable required-channel dispatch and narrow enforceable read authority. Until available, show setup as unavailable. A new policy or changed designated scope invalidates outstanding requests. Beneficiary access never enables recovery, edit, copy controls, export or sharing.

[P40-12 Set both service deadlines](specs/mobile-family-and-organization/spec.md#scenario-p40-12-set-both-service-deadlines) · [P40-13 Resolve notice failure or cancellation](specs/mobile-family-and-organization/spec.md#scenario-p40-13-resolve-notice-failure-or-cancellation) · [P40-14 Close a beneficiary view](specs/mobile-family-and-organization/spec.md#scenario-p40-14-close-a-beneficiary-view)

## Risks / Trade-offs

A recent role change or a cancellation may invalidate a pending decision. Resolve current policy and membership before releasing any authority.

A separate screen for every entry route would duplicate policy and allow conflicting decisions. The [coverage table](coverage.md) instead keeps route-specific checks alongside the common destination. When only part of a path is available, hide unsupported actions or explain the required capability without implying completion.

## Implementation handoff review

This task 3.1 review checks the [49 adopted P38–P40 scenarios](../../../requirements/mobile-spec-adoption.md#p38-p40) against the design and [planned acceptance cases](../../../specs/011-mobile-family-and-organization/acceptance.md). The 40 original previews retain five Beta and 35 Future release suggestions, with no MVP destination in this group. Reviewing these rules does not promote a Future route or prove that a browser, signed Android app, physical phone or release implements it.

| Path | Accessible names and effective outcomes | Safe cancellation | Interrupted or uncertain response | Loss of authorization |
| --- | --- | --- | --- | --- |
| [P38 Family and organizations](specs/mobile-family-and-organization/spec.md#requirement-p38-family-and-organizations) · 22 scenarios | P38-05 names each current household or company, role and pending action; P38-12 explains direct and inherited group permissions; P38-20 names decisions and restores focus without disclosing private values. | P38-06 cancellation creates no invitation; P38-08 Back or Cancel leaves a member in place; P38-15 failed or cancelled owner proof sends no transfer request. A decline or withdrawal confers no membership. | P38-18 checks the original scoped decision before retry; P38-21 expires the same request at its service deadline even if a device clock changes. | P38-19 conceals details and rejects late replies on account, issuer, tenant, lock or role change. P38-13 ends a removed key holder's final access and holds writes pending key rotation; P38-14 preserves required independent admin coverage without delaying mandatory offboarding. |
| [P39 Assisted recovery](specs/mobile-family-and-organization/spec.md#requirement-p39-assisted-recovery) · 13 scenarios | P39-05 names the vault and independent helper duty; P39-06 names issuer, tenant, group and threshold; P39-08 shows the eligible independent approval count without exposing recovery material. | Pending, declined or withdrawn helper invitations count for no authority. P39-08 denial releases no key material; P39-11 refuses a plan that cannot meet the threshold instead of weakening it. | P39-07 binds one request and its original deadline; P39-12 counts each independent approver once and expires the original window without extension on retry. | P39-04 and P39-10 retire stale approvals after deadline, policy, eligibility or generation changes. P39-09 and P39-13 still require the owner's active kit and vault-key proof before one confirmed recovery; helpers never receive vault contents. |
| [P40 Emergency Access](specs/mobile-family-and-organization/spec.md#requirement-p40-emergency-access) · 14 scenarios | P40-05 names the exact beneficiary and eligible private vaults; P40-06 labels waiting and viewing deadlines separately; P40-14 announces the effective end without claiming previously seen data was recalled. | P40-03 and P40-09 let the owner cancel or beneficiary withdraw before release; an invitation or designation alone never grants access. If release already occurred, the action becomes revocation rather than a false cancellation. | P40-08 resolves retries against the original waiting request; P40-12 uses fixed elapsed deadlines; P40-13 withholds release when mandatory notice delivery or cancellation is uncertain. | P40-10 rechecks beneficiary identity, unchanged scope, key authority and policy after the wait and permits view only. P40-11 and P40-14 end future disclosure on revocation or expiry, while preserving unrelated grants and ownership. |

Task 3.2 must recheck the current P20 shared-vault, P27 voluntary-exit, P31 kit, organization-custody and account-identity boundaries and map every selected case to evidence for the chosen clients. Membership grants no Personal access, ordinary administration grants no item access, recovery approval grants no read access, and beneficiary viewing grants neither ownership nor recovery. Task 3.3 still requires product and security review before implementation. Hosted policy checks, signed Android builds, attended RC1 observations and release acceptance must be reported separately. Standalone Personal use remains available without openWallet; passkey custody stays in openWallet.

## Review before adoption

[Approved Speckit handoff](../../../specs/011-mobile-family-and-organization/spec.md) · [Dependency order](../../../requirements/mobile-speckit-handoff.md#order) · [Handoff decision](tasks.md#speckit-handoff)

**openPass · P38–P40 · 49 scenarios · Formally adopted by Brett on 2026-12-28 without exclusions**

[Organization custody](../add-organization-vault-custody/specs/organization-vault-custody/spec.md) governs company property and explicitly assigned Super Admin powers. P20 governs the shared vault owner. The [existing recovery approval](../expand-openpass-password-manager/specs/human-password-vault/spec.md#requirement-household-and-organization-recovery-approval) cannot stand in for two independent approvals. P40 grants no ownership or recovery authority.

Open [P38–P40 in the adoption record](../../../requirements/mobile-spec-adoption.md#p38-p40) for the approved scope and decision. Each row applies to the full linked range. The last column gives an example of evidence to collect later.

| Workflow | Adopted rule | Future check |
| --- | --- | --- |
| [P38 Family and organizations](coverage.md#p38) · [P38-01…P38-22](specs/mobile-family-and-organization/spec.md#requirement-p38-family-and-organizations) | Membership, group paths, vault control and company custody remain distinct. A transfer changes management only after the intended successor accepts. | Expire invitations and transfers, preserve a direct Editor grant after group removal and compare both parties’ roles after acceptance and mandatory removal. |
| [P39 Assisted recovery](coverage.md#p39) · [P39-01…P39-13](specs/mobile-family-and-organization/spec.md#requirement-p39-assisted-recovery) | An enrolled plan adds one household helper or two designated organization approvers to owner proof. A stricter minimum wins. Unsupported thresholds stay unavailable. | Count duplicate identities, deny a request and expire one at 24 hours. Check independent approval, a single consumption and no helper access. |
| [P40 Emergency Access](coverage.md#p40) · [P40-01…P40-14](specs/mobile-family-and-organization/spec.md#requirement-p40-emergency-access) | A beneficiary gets a timed view of selected private vaults only. Acceptance starts no wait. Required notices and the service clock govern release. | Fail a notice, cancel near release and open late across a clock change. Verify the original end time, view-only controls and immediate revocation. |
<!-- deferred-beta:start -->

## Deferred Beta review

**openPass · Beta 08 · Design approved by Brett · Delivery deferred · 2026-12-29**

**Ownership transfer and the last administrator.** Keep the two company cases behind the Future company roster even on Beta ownership screens. Household succession retains its distinct approved behavior.

Use Northstar as a fictional organization. Alex transfers to Taylor. If Jamie ceases to qualify, show why Alex cannot leave voluntarily. An enforced company removal still takes effect immediately.

**Dependencies.** Read the confirmed handoff and current administrator coverage separately. Return the result to 009 and D1. Preserve 007 direct grants and owner-only vault decisions, and keep 010 account recovery independent.

**Before wider use.** Require current company membership and owner authority at each decision plus an authorized route for unattended responsibilities. A household transfer or a pending appointment cannot establish company coverage.

[Review all 2 combinations](../../../specs/011-mobile-family-and-organization/deferred-beta.md) · [Joint decisions](../../../requirements/mobile-deferred-beta.md#decisions) · [Source coverage](coverage.md)

The examples refine existing scenarios. They leave the selected clients, acceptance counts and implementation tasks unchanged.

<!-- deferred-beta:end -->
<!-- deferred-future:start -->

## Deferred Future review

**openPass · Future 08 · Design approved by Brett · Delivery deferred · 2026-12-29**

**Company administration, recovery help and emergency viewing.** Keep three entries with independent eligibility. Ordinary administrators manage the company. A recovery helper supplies a decision only. A beneficiary can receive temporary, narrowly scoped viewing only.

For Northstar verify the exact domain and review each applicant. Separate management duties from effective item rights. Require an owner and another active admin after voluntary changes. Preserve the approved household and company ownership policy.

**Dependencies.** Recheck the 007 path comparison and the 009 exit gate using the current roster. Under 010 an eligible phone and current owner proof remain necessary. Neither plan bypasses managed limits or changes passkey custody.

**Before wider use.** Use one authoritative result for each invitation, approval, cancellation and release. Withhold data on unknown identity, notice status, scope, policy, key authority or time. Do not disclose a protected roster to an unmatched person.

[Review all 110 combinations](../../../specs/011-mobile-family-and-organization/deferred-future.md) · [Joint decisions](../../../requirements/mobile-deferred-future.md#decisions) · [Source coverage](coverage.md)

The examples refine existing scenarios. They leave the selected clients, acceptance counts and implementation tasks unchanged.

<!-- deferred-future:end -->
