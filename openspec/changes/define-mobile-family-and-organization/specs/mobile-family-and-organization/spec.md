## Purpose

Define how openPass handles family, organizations and emergency access on mobile. A membership, a recovery approval and a beneficiary designation are easy to confuse. None should silently confer the other two.

## ADDED Requirements

### Requirement: P38 Family and organizations

openPass SHALL distinguish household and organizational membership from vault access and administrative authority.

#### Scenario: P38-01 Invite a family member

- **WHEN** a household owner invites a person
- **THEN** openPass SHALL show pending status until verified acceptance and permit withdrawal. Joining grants no access to another person's Personal vault.

#### Scenario: P38-02 Discover an organization

- **WHEN** an administrator verifies control of a domain and a matching user requests to join
- **THEN** openPass SHALL show the verified organization and required membership checks. Domain matching alone creates neither membership nor access.

#### Scenario: P38-03 Manage groups and administrators

- **WHEN** an authorized manager revises membership or roles
- **THEN** openPass SHALL preview effective permissions and scope, prevent self-elevation and preserve the last required administrator. Cancelling applies no change.

#### Scenario: P38-04 Transfer ownership

- **WHEN** the owner names an eligible successor
- **THEN** openPass SHALL require verified acceptance, retain the existing owner on expiry or rejection and show both parties the confirmed handoff without transferring unrelated vaults.

#### Scenario: P38-05 Open the current directory

- **WHEN** a signed-in person opens Family & organizations from Account
- **THEN** openPass SHALL show only authorized active households and companies for the current service, issuer, tenant, provider binding and subject. Name each scope, current role, active count, pending work visible to that role and a permitted next action.
- **AND** Separate invitations and join requests from members. Preserve vault lock state and standalone Personal use with no organization or wallet. A verified phone SHALL NOT confer authority to manage a roster.

#### Scenario: P38-06 Review a household invitation

- **WHEN** a household owner chooses an eligible account
- **THEN** openPass SHALL show the household, sender, intended account, role, deadline and limits before confirmation. Exclude existing members and duplicate pending invitations. Cancelling creates no invitation.
- **AND** A confirmed invitation SHALL appear once under Pending. Neither issue nor membership alone SHALL add vault access, organizer powers, recovery approval or emergency access.
- **AND** A new membership invitation SHALL default to seven days or the shorter policy limit. Both people SHALL see the service deadline. Expiry requires a new request.

#### Scenario: P38-07 Resolve the original invitation once

- **WHEN** an owner withdraws a pending invitation or a recipient responds
- **THEN** openPass SHALL verify the actor, current household, invitation revision, eligibility, status and service deadline. Only explicit acceptance by the verified intended recipient may add that person. Update active and pending counts together.
- **AND** Withdrawal, decline and expiry SHALL close an outstanding invitation without adding a member. Reject a stale link or replay. Hide protected details from the wrong account. If acceptance won a race, show the existing membership instead of reporting withdrawal.

#### Scenario: P38-08 Review household removal

- **WHEN** an authorized owner selects a member for removal
- **THEN** openPass SHALL preview the household, person, affected rights, remaining independent grants and any required key update. Require confirmation against the current record. Back or cancellation leaves the roster unchanged.
- **AND** After removal deny all access derived from that membership. Preserve the household’s shared items, the person's own Personal vault, original keys and recovery path, and unrelated eligible permissions. Never remove the only owner through this action.

#### Scenario: P38-09 Prove control of one company domain

- **WHEN** an authorized administrator starts or retries verification
- **THEN** openPass SHALL show the named organization, exact domain, DNS record name, type and proof value. Show pending for incomplete proof and a corrective action on failure. Neither state enables discovery.
- **AND** Require a current matching proof for that organization and exact domain before marking it verified. A verified parent domain does not cover subdomains. Verification alone SHALL NOT add people, roles or vault access.

#### Scenario: P38-10 Offer optional discovery after sign-in

- **WHEN** a person completes the required sign-in with a verified email
- **THEN** openPass MAY offer a request only for a current exact verified domain match with discovery enabled. Unverified addresses, lookalikes, unmatched subdomains and disabled discovery SHALL reveal no private suggestion.
- **AND** Show the organization and identity being disclosed. Require an explicit request, list it once as pending and let the person skip without joining. Never bypass a provider, merge accounts or grant vault rights on an address match.

#### Scenario: P38-11 Decide a named join request

- **WHEN** a company reviewer opens a pending request
- **THEN** openPass SHALL show the named applicant, verified address, exact organization, checks and proposed membership. Recheck reviewer authority, policy, domain, applicant and request version at decision time. Block self-approval, replay and an approval after eligibility changes.
- **AND** Confirmed approval SHALL add just that person as a member without group, admin or vault grants. Confirmed denial SHALL close only that request without enrollment. Show the outcome to both parties and refresh the counts. Leaving before deciding keeps the request pending.

#### Scenario: P38-12 Compare effective group permissions

- **WHEN** an authorized manager proposes adding or removing an active member of the same company from a group
- **THEN** openPass SHALL preview each affected vault, direct and inherited paths, current restrictions and resulting effective permissions. Require confirmation with current group and grant revisions. A changed result needs a fresh review.
- **AND** Adding Riley to Design team can confer its existing Viewer grant. Removing Jamie Reed from Design team SHALL end the group Viewer path to Northstar studio while keeping the independent eligible Editor grant. No full revocation may be reported for Jamie. Only the vault owner may change vault grants.

#### Scenario: P38-13 Remove the final group path

- **WHEN** confirmed removal ends a key holder's last effective path to a vault
- **THEN** openPass SHALL deny further online access immediately, including stale sessions, and clear affected client working state on notice. Show access denial, required key rotation and write availability separately. Block affected writes until the required rotation is confirmed.
- **AND** A failed rotation SHALL keep access revoked and writes paused. Retry only the key update. Resume authorized writes under current grants after confirmation. Explain that old copies can persist and website credentials may need replacement.

#### Scenario: P38-14 Protect admin duties and minimum coverage

- **WHEN** a company owner reviews appointment or removal of an ordinary administrator
- **THEN** openPass SHALL compare management duties before and after, identify affected pending transfers and require current authority and explicit confirmation. Block self-promotion and ineligible targets. Require at least one active company admin in addition to the owner after role changes, transfers and voluntary departures. Recheck concurrent demotions. This rule SHALL NOT delay immediate access revocation on company offboarding.
- **AND** Show the confirmed role and invalidate requests relying on lost eligibility. Ordinary administration SHALL grant no item access, vault management, Super Admin recovery, assisted recovery or beneficiary rights.

#### Scenario: P38-15 Confirm an ownership request

- **WHEN** the current owner initiates a household or company transfer
- **THEN** openPass SHALL identify the exact scope and eligible active successors. Limit successors to active organizers of that household or active admins of that company respectively. Show both parties’ current and resulting roles, management powers and unaffected grants. Reject self-selection, cross-scope or inactive targets and changes that violate minimum coverage.
- **AND** Require fresh owner confirmation bound to that scope, successor and current roles. A failed check or cancellation sends nothing. Show a confirmed request as pending with a deadline. Preserve the current owner and prevent conflicting live requests for that scope.
- **AND** A new ownership request SHALL default to 24 hours or the shorter policy limit. Both accounts SHALL show the same service deadline. A successor cannot accept an expired request.

#### Scenario: P38-16 Verify the intended successor independently

- **WHEN** the named successor opens an ownership request
- **THEN** openPass SHALL verify the intended account before showing the sender, scope, deadline, duties and resulting access for both parties. Require a separate explicit acceptance with fresh successor verification. The owner cannot accept for the successor.
- **AND** Recheck both identities, roles, membership, policy, scope, version and deadline at acceptance. Only a confirmed handoff SHALL change the two management roles together with one owner, matching receipts and updated controls. The outgoing household owner SHALL become a Member and the outgoing company owner an ordinary Admin. Preserve vault ownership, grants, data, custody, keys, recovery and unrelated scopes.

#### Scenario: P38-17 Close or invalidate a handoff

- **WHEN** the sender cancels, the successor declines, the deadline passes or a material prerequisite changes before acceptance
- **THEN** openPass SHALL distinguish cancellation, decline, expiry and stale authority. Invalidate the outstanding request without transferring ownership. Block a delayed acceptance, including one from a previous revision. Require a new eligible review before trying again.
- **AND** A mismatched account SHALL see no protected details and cannot consume the intended recipient's request. If acceptance already succeeded, show that confirmed outcome instead of claiming cancellation.

#### Scenario: P38-18 Reconcile an interrupted decision

- **WHEN** a membership, permission or handoff response is missing
- **THEN** openPass SHALL mark the outcome unknown and show only the last confirmed state until the original scoped decision is resolved. Check its authoritative result before any retry. Pending or indeterminate status SHALL block duplicate submission.
- **AND** On confirmed success refresh both affected views once. After confirmed noncompletion recheck authority, version and eligibility before offering another decision. Returning to the screen alone is never confirmation.

#### Scenario: P38-19 Lose access during a review

- **WHEN** connectivity, account, issuer, organization, lock state or required authority changes
- **THEN** openPass SHALL withhold protected details and block new management decisions while authorization is unavailable. Clear abandoned drafts and reject late responses from the prior context. Recheck current access and outstanding results after reconnecting without replaying an action or unlocking a vault.

#### Scenario: P38-20 Navigate and announce decisions privately

- **WHEN** a person uses a keyboard, assistive technology or enlarged text to review a decision
- **THEN** openPass SHALL name each action, show roles and outcomes in text, keep controls reachable, announce results and errors and restore focus after a sheet closes. Back SHALL return to the caller without confirming anything.
- **AND** Keep private item details, verification values and keys out of notifications, logs and automatic announcements. Use the current authorized view for scoped receipts. Keep passkey storage in openWallet.

#### Scenario: P38-21 Resolve the transfer deadline

- **WHEN** an invitation or transfer is opened at its service deadline or after an earlier policy cutoff
- **THEN** openPass SHALL treat the request as expired for both parties. Reject late acceptance and retain existing roles. Refreshing, resending or changing a local clock cannot prolong the same request.

#### Scenario: P38-22 Recheck a departing administrator

- **WHEN** Taylor accepts ownership but Jamie loses eligibility before Alex can leave voluntarily
- **THEN** openPass SHALL count only confirmed active admins other than the owner at commit. Keep Alex in place until coverage exists. If Northstar instead removes Alex, immediately end company authority, invalidate pending actions and route uncovered work to the authorized recovery queue without exposing Personal.

### Requirement: P39 Assisted recovery

openPass SHALL require an eligible independent recovery approval alongside the owner's active kit and vault-key proof.

#### Scenario: P39-01 Configure helpers

- **WHEN** the owner chooses household contacts or an administrator configures organization recovery
- **THEN** openPass SHALL show eligible helpers and policy, track invitation acceptance and exclude the requester from approving their own recovery. Helpers gain no vault contents.
- **AND** Standalone kit recovery SHALL remain available without an assisted plan. An enrolled plan SHALL cover one current scope and require one designated, accepted household helper or two distinct designated organization approvers, subject to a higher configured minimum. A service unable to enforce the threshold SHALL refuse that plan.

#### Scenario: P39-02 Decide a request

- **WHEN** a signed-in owner requests help for the current vault generation
- **THEN** openPass SHALL show outstanding approvals and deadline, require a distinct authorized approver in the same issuer, tenant and group and count each decision once. Denial releases no key material.

#### Scenario: P39-03 Restore with proof

- **WHEN** the owner meets the policy threshold
- **THEN** openPass SHALL require current kit and vault-key proof before setting a new passphrase, retire superseded device rights and restore original items without revealing values to approvers.

#### Scenario: P39-04 Reject stale authority

- **WHEN** 24 hours elapse, the vault generation changes or an approver loses eligibility
- **THEN** openPass SHALL block stale approvals, explain the status and route the owner to a new eligible request without weakening recovery requirements.

#### Scenario: P39-05 Enroll an independent helper

- **WHEN** the owner selects a family contact
- **THEN** openPass SHALL name the vault, account and approval duty before inviting. Require verified acceptance by a distinct eligible person. Pending, declined or withdrawn invitations count for no recovery authority.

#### Scenario: P39-06 Define a scoped approver set

- **WHEN** an authorized organization configures recovery
- **THEN** openPass SHALL identify the issuer, tenant, group, protected scope, threshold and eligible designated approvers. Exclude the requester and prevent an impossible threshold. A recovery role adds no ordinary item access.

#### Scenario: P39-07 Start one recovery request

- **WHEN** an authenticated owner requests assistance for the current generation
- **THEN** openPass SHALL bind the initiating phone, account, vault, generation, current policy and deadline. Display independent decisions still needed. Refresh and resend cannot duplicate a request or extend its deadline.

#### Scenario: P39-08 Count only eligible decisions

- **WHEN** a family helper or recovery admin reviews a request
- **THEN** openPass SHALL show the requester, intended phone, scope and time without any vault secret. Require independent verification. Reject self-approval, duplicate, cross-tenant or stale decisions. A denial releases no recovery material.
- **AND** The review SHALL identify the requested scope and independent approval count in accessible text without revealing recovery material.

#### Scenario: P39-09 Restore only with owner proof

- **WHEN** the current request reaches its approval threshold
- **THEN** openPass SHALL keep the vault locked until the owner supplies the active kit and vault-key proof. Require a confirmed replacement passphrase. Restore the original records and retire superseded rights without exposing contents to helpers.

#### Scenario: P39-10 Expire outstanding authority

- **WHEN** 24 hours pass or eligibility, policy or vault generation changes
- **THEN** openPass SHALL invalidate outstanding approvals, identify why the old request cannot proceed and offer a fresh eligible request. No late decision can reopen the retired request.

#### Scenario: P39-11 Refuse a plan without enough approvers

- **WHEN** the requester is among the proposed approvers or the authority supports only one approval for a two-person plan
- **THEN** openPass SHALL exclude the requester and duplicate identities, display the actual eligible count and prevent activation below the required threshold. Preserve the last valid plan and never weaken an active requirement.

#### Scenario: P39-12 Resolve the helper window once

- **WHEN** a replacement phone requests recovery and one person responds twice or an approver loses eligibility
- **THEN** openPass SHALL count each eligible independent identity once, close a denied or invalidated request without releasing material and expire it exactly 24 hours after issue or earlier by policy. Retrying cannot extend the deadline.

#### Scenario: P39-13 Consume one approved recovery

- **WHEN** all independent decisions are valid and the owner supplies both remaining proofs
- **THEN** openPass SHALL recheck the complete set against the same replacement, consume it once with the active kit and show the original records only to the owner after confirmation. Keep helper access empty and require fresh device enrollment.
- **AND** Completion SHALL require current owner sign-in and revalidation of issuer, tenant, group, generation, roles, originating device and all decisions. An expired, denied or invalidated request cannot be reused.

### Requirement: P40 Emergency Access

openPass SHALL limit beneficiary access to explicitly eligible vaults and a reviewed waiting policy.

#### Scenario: P40-01 Designate a beneficiary

- **WHEN** an owner chooses a verified person, scoped vaults and waiting period
- **THEN** openPass SHALL preview rights and alert routes before invitation, require explicit acceptance and keep all access inactive until a valid request completes.

#### Scenario: P40-02 Start a waiting period

- **WHEN** an accepted beneficiary requests access
- **THEN** openPass SHALL verify the beneficiary, show the owner and beneficiary the same deadline, notify the owner and deny early access. Retrying the request cannot shorten the wait.

#### Scenario: P40-03 Cancel before release

- **WHEN** the owner denies or the beneficiary withdraws a pending request
- **THEN** openPass SHALL record cancellation, notify both parties and prevent a delayed approval from releasing anything.

#### Scenario: P40-04 Release or revoke narrowly

- **WHEN** the wait ends without cancellation
- **THEN** openPass SHALL recheck identity, policy, current scope and available key authority before access. Limit use to authorized vaults, deny future use after revocation and never grant account ownership or unapproved recovery.

#### Scenario: P40-05 Identify a beneficiary and scope

- **WHEN** the owner chooses a verified person and eligible private vaults
- **THEN** openPass SHALL name each selected vault, view-only access and inclusion of all current and future items in that vault. Reject self-selection and ineligible shared or work data. Recommend a dedicated vault for a smaller audience.

#### Scenario: P40-06 Check waiting and alert policy

- **WHEN** the owner reviews waiting time and contact routes
- **THEN** openPass SHALL show the applicable delay, release limits and owner notification channels. Require an explicit review after any scope change. An undeliverable alert follows policy without accelerating release.
- **AND** The client SHALL default to seven days and offer 3, 7, 14 or 30 elapsed 24-hour days where policy permits. Stricter limits apply. Viewing SHALL end no later than 24 hours after the scheduled release.
- **AND** The waiting interval and the end of viewing SHALL have distinct accessible labels. A countdown alone is insufficient.

#### Scenario: P40-07 Accept the designation independently

- **WHEN** the intended beneficiary opens the invitation
- **THEN** openPass SHALL verify the exact recipient and current invitation before displaying terms. Acceptance records eligibility only. Decline, expiry or withdrawal yields no access.

#### Scenario: P40-08 Start a single waiting period

- **WHEN** the designated person requests access
- **THEN** openPass SHALL verify identity and current scope and show both parties the same service deadline and time zone. Retries must resolve the original request. Never shorten the waiting period or disclose items early.
- **AND** The service SHALL send required inbox and verified-email notices on request, 24 hours and one hour before release, and at release or closure. Push is optional. Failed required dispatch SHALL block release and require a new request after repair.

#### Scenario: P40-09 Stop a pending release

- **WHEN** an owner reviews or denies a request or the beneficiary withdraws it
- **THEN** openPass SHALL record the authoritative cancellation, notify both parties and prevent late release. If access already started, show that state and route to revocation without falsely claiming cancellation.

#### Scenario: P40-10 Release narrowly after the deadline

- **WHEN** the waiting period ends without a valid cancellation
- **THEN** openPass SHALL recheck identity, unchanged scope, eligibility, available key authority and policy. Show the access deadline and permit only viewing in the selected private vaults. Editing, resharing, export, recovery and offline access SHALL remain unavailable.

#### Scenario: P40-11 End beneficiary access

- **WHEN** the owner revokes or the access period expires
- **THEN** openPass SHALL deny future opens, clear protected views on notice and show a scoped receipt. Preserve ownership, unrelated grants and history. Explain that previously observed information cannot be recalled.

#### Scenario: P40-12 Set both service deadlines

- **WHEN** a verified beneficiary requests a seven-day plan and the time zone changes
- **THEN** openPass SHALL start one 168-hour wait on the confirmed request, then bound viewing to the following 24 hours. Show both local dates and offsets. Retries, daylight changes and a late first open cannot extend access.

#### Scenario: P40-13 Resolve notice failure or cancellation

- **WHEN** a mandatory notification cannot be confirmed or the owner cancels near release
- **THEN** openPass SHALL withhold disclosure until the authoritative result is known. A missing required dispatch closes this attempt without release. A cancellation committed before release wins. If already released, offer immediate revocation.

#### Scenario: P40-14 Close a beneficiary view

- **WHEN** the authorized user is viewing the designated vault when time expires or access is revoked
- **THEN** openPass SHALL stop further disclosure, clear protected views, deny offline access and leave unrelated data and ownership intact. Show the effective end time without claiming that previously viewed details were recalled.
