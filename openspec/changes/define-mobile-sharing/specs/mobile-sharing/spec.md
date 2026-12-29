## Purpose

Define how openPass handles sharing, invitations and membership on mobile. A time-limited link, an independent copy and membership of a shared vault give recipients different rights after revocation.

## ADDED Requirements

### Requirement: P17 Sharing Center

openPass SHALL distinguish sent shares, received shares and invitations in one Sharing Center.

#### Scenario: P17-01 Find expiring access

- **WHEN** the owner filters by direction, pending status or expiry
- **THEN** openPass SHALL show the correct recipient or sender, method, effective end time and status without exposing shared values.

#### Scenario: P17-02 Revoke from the center

- **WHEN** a sender reviews recipients and confirms revocation of a specific link
- **THEN** openPass SHALL reuse the link revocation decision, reflect the confirmed status in sent and expiring lists and keep a failed attempt visible for retry.

#### Scenario: P17-03 Follow an invitation

- **WHEN** the user opens a received item, pending invitation or history entry
- **THEN** openPass SHALL route to the current authorized view, show direction and activity and require a separate decision before accepting or viewing. Browsing history consumes no view.

#### Scenario: P17-04 Identify the sharing relationship

- **WHEN** the user opens the sent, received or pending list
- **THEN** openPass SHALL show direction, method, other party and current status. Separate a single-item link from a shared-vault invitation and a saved copy. No share content or key may appear in a row.

#### Scenario: P17-05 Locate the affected recipient

- **WHEN** the sender reviews expiring access or multiple recipients
- **THEN** openPass SHALL show the effective deadline with time zone, individual scope and remaining use limits. Identify different links to the same person independently. Navigation cannot extend access.

#### Scenario: P17-06 Revoke only the selected link

- **WHEN** the sender reviews revocation from link details
- **THEN** openPass SHALL route through P18.10, identify the exact recipient and link, and refresh both Sent and Expiring after confirmation. Keep other shares intact. A missing reply requires status lookup before any retry.
- **AND** On confirmed revocation the receipt SHALL identify the effective time and explain that a previous delivery or saved copy can survive closure. It SHALL disclose no recipient vault contents.
- **AND** The confirmation SHALL name the link and recipient accessibly. Cancel before submission SHALL return focus to that link without revoking it.

#### Scenario: P17-07 Open a received invitation deliberately

- **WHEN** the user follows a received item or vault invitation
- **THEN** openPass SHALL resolve current identity and status before routing to P19 or P20. Require a separate view or acceptance. A wrong or expired target shows no protected preview.

#### Scenario: P17-08 Manage a pending invitation

- **WHEN** the sender reviews an unanswered vault invitation
- **THEN** openPass SHALL show the current version and deadline before withdrawal or replacement. A concurrent acceptance routes to current membership rather than claiming withdrawal.

#### Scenario: P17-09 Review sharing history privately

- **WHEN** an authorized user inspects past activity
- **THEN** openPass SHALL show event direction, time, method and result without credential values, complete links or verification material. Opening history consumes no view and cannot reinstate access.

#### Scenario: P17-10 Reconcile link status across lists

- **WHEN** the owner loses the reply while revoking one of two links to the same recipient
- **THEN** openPass SHALL show Checking status for that link in Sent and Expiring, resolve the original decision and update both lists and history once. Keep the other link independent.

### Requirement: P18 Share one item

openPass SHALL limit a personal login link to one reviewed revision, authorized recipient, permitted fields, expiry and view budget.

#### Scenario: P18-01 Review scope

- **WHEN** an unlocked owner selects a login and eligible recipient in the same issuer and tenant
- **THEN** openPass SHALL preview the permitted fields, expiry with time zone, positive view limit and consequences of saving a copy. Cancellation creates no link.

#### Scenario: P18-02 Open a verified share

- **WHEN** a recipient follows a newly issued link
- **THEN** openPass SHALL require the complete link, matching authenticated identity and explicit view, then release only the approved snapshot. A forwarded URL alone provides no access.

#### Scenario: P18-03 Enforce the limit

- **WHEN** two independent requests compete for the final view
- **THEN** openPass SHALL allow only one delivery, attribute it once in activity and deny further deliveries. Link previews and failed authentication consume no views.

#### Scenario: P18-04 End access

- **WHEN** the sender confirms revocation or the deadline passes
- **THEN** openPass SHALL reject pending and new opens, clear the active view on observing invalidation or resuming after expiry and preserve the original item. Explain that saved copies remain independent.

#### Scenario: P18-05 Limit the shared snapshot

- **WHEN** an authorized owner chooses a login and fields
- **THEN** openPass SHALL show the exact vault, item revision, intended recipient and included fields. Exclude unchecked or forbidden data, history and unrelated attachments. Never widen scope when the source changes.
- **AND** For a standalone personal link, selection SHALL be limited to permitted title, username, website and password fields of one active login. The link SHALL confer no vault membership.

#### Scenario: P18-06 Review access limits

- **WHEN** the owner selects an expiration and view budget
- **THEN** openPass SHALL validate a future deadline with time zone and a positive policy-permitted limit. Explain what a recipient can retain. Require a fresh review if the recipient, revision or policy changes.
- **AND** The review SHALL identify both limits to a screen reader and return focus to an invalid field without exposing login values.

#### Scenario: P18-07 Recover an interrupted issue

- **WHEN** the sender requests a link but the reply is delayed
- **THEN** openPass SHALL check the original issue operation before offering a retry. Show the ready link only after confirmation. Keep complete link material out of history, logs and notifications.

#### Scenario: P18-08 Deliver one authorized view

- **WHEN** a recipient follows a forwarded link or competing final-view attempts arrive
- **THEN** openPass SHALL require the complete link, matching authenticated account and explicit view. Recheck expiry and budget at delivery. Allow the last view once, release only selected snapshot fields and charge no budget for a failed check.

#### Scenario: P18-09 Read status without delivery

- **WHEN** the sender inspects links and activity
- **THEN** openPass SHALL show the selected recipient, deadline, remaining views and confirmed delivery history. A status refresh or inspection cannot consume a view or expose values.

#### Scenario: P18-10 Confirm the end of access

- **WHEN** the sender revokes or the link expires during review
- **THEN** openPass SHALL deny further deliveries, clear the active recipient view on observing invalidation and refresh P03.1 on return. Retain the source item and describe independent copies and unrelated links separately.

#### Scenario: P18-11 Order the last view against revocation

- **WHEN** delivery of the last view races a revocation
- **THEN** openPass SHALL honor only the authoritative ordering. If closure came first, reveal nothing. Otherwise charge the completed delivery once, prohibit another release and explain that prior disclosure cannot be undone.
- **AND** An uncertain delivery SHALL remain pending until checked against the original request. A status check SHALL neither deliver the item again nor consume another view.

### Requirement: P19 Receive an item

openPass SHALL separate recipient verification, viewing and saving an independent copy.

#### Scenario: P19-01 Review before viewing

- **WHEN** the named recipient opens an invitation
- **THEN** openPass SHALL show sender, expiry and remaining views, verify the required account and any email challenge and wait for an explicit view decision. Email possession alone cannot replace the required account.

#### Scenario: P19-02 Save to a vault

- **WHEN** the share permits saving and the recipient chooses Personal
- **THEN** openPass SHALL request unlock if necessary, show fields and destination, recheck share authority and save only on confirmation. Cancelling unlock writes nothing.

#### Scenario: P19-03 Handle duplicates

- **WHEN** the saved login matches an existing record
- **THEN** openPass SHALL offer skip or deliberate resolution, never silently overwrite and link the receipt to the independently saved item. A repeated save request cannot duplicate that copy.

#### Scenario: P19-04 Reject unavailable shares

- **WHEN** the account changes or the link expires, is exhausted or is revoked before delivery
- **THEN** openPass SHALL clear previous content, block save and explain how to request a new share without identifying an unintended recipient.

#### Scenario: P19-05 Check the intended recipient

- **WHEN** the recipient opens a link requiring email and account proof
- **THEN** openPass SHALL verify the current link, challenge and signed-in subject. A partial, expired or mismatched proof cannot open a login or consume a view. Avoid naming the intended recipient to another account.

#### Scenario: P19-06 Decide whether to use a view

- **WHEN** the verified person reviews the sender and limits
- **THEN** openPass SHALL show the deadline, remaining views, approved scope and whether copying is permitted. Require explicit View. A successful delivery decrements the budget once and exposes only allowed fields.
- **AND** The view control SHALL have an accessible name distinct from Save. Dismissing the review before delivery consumes no view.

#### Scenario: P19-07 Unlock a destination separately

- **WHEN** the recipient selects Save a copy with Personal locked
- **THEN** openPass SHALL reuse P02.5. Cancel without writing. Recheck recipient, share, permission and destination on return. Unlocking cannot count as save confirmation or consume another share view.

#### Scenario: P19-08 Resolve a possible duplicate

- **WHEN** a candidate matches a saved record
- **THEN** openPass SHALL identify the source and destination without revealing either secret. Offer skip or a deliberate permitted resolution. Never overwrite an existing record merely because names or addresses match.

#### Scenario: P19-09 Confirm the independent copy

- **WHEN** the selected write completes or its result is missing
- **THEN** openPass SHALL resolve the original write before retry. On confirmed success link to exactly one new or deliberately updated record. Explain that subsequent source changes or link revocation do not update this copy.

#### Scenario: P19-10 Handle loss of authority

- **WHEN** the link becomes unavailable before a view or save
- **THEN** openPass SHALL clear displayed fields and pending copy data, reject later actions and give a safe route to request a new share. Leave any previously confirmed independent copy alone.

#### Scenario: P19-11 Settle a copy at closure

- **WHEN** the recipient confirms saving as the link closes and the write result is lost
- **THEN** openPass SHALL look up that exact save without rereading the share. Show a single independently saved item only on confirmed commit. Otherwise clear the pending copy and deny further use of the closed link.

### Requirement: P20 Shared vaults

openPass SHALL enforce current membership and vault-specific roles on every shared-vault action.

#### Scenario: P20-01 Create and invite

- **WHEN** an eligible owner creates a shared vault and invites a same-tenant member
- **THEN** openPass SHALL preview the role and expiry, show pending until the named member accepts and prevent content access for cancelled, expired or mismatched invitations.

#### Scenario: P20-02 Review effective permissions

- **WHEN** an owner changes a direct or group assignment
- **THEN** openPass SHALL show effective access including other memberships, restrict management to the owner and prevent viewer or guest writes. An editor can save logins without managing members.

#### Scenario: P20-03 Remove a key holder

- **WHEN** an owner revokes a member's last access path
- **THEN** openPass SHALL end future access, pause writes until remaining members receive the rotated data key and show a recoverable paused state on failure. Never represent removal as erasing prior copies.

#### Scenario: P20-04 Create an empty shared vault

- **WHEN** an eligible signed-in owner opens Shared vaults from Sharing Center and chooses to create a vault online
- **THEN** openPass SHALL identify the owner, explain the online requirement, accept a nonblank vault name and a named icon, and require an explicit creation action. On confirmed success show the new empty vault with exactly that owner and no invitations. The name and icon are labels, never identifiers for granting access.
- **AND** Back, cancellation and invalid input SHALL leave the roster unchanged. Creation SHALL NOT move Personal items, add another member, change another vault or require openWallet. A personal vault, organization and one-item share remain separate.

#### Scenario: P20-05 Choose an eligible recipient and role

- **WHEN** the owner starts an invitation or inspects a member
- **THEN** openPass SHALL resolve an eligible account under the same issuer and tenant, bind the decision to its verified identity and this vault, and prevent duplicate invitations or memberships. Never confer rights from a display name, email domain or address alone. Show enough identity context to distinguish recipients without exposing unrelated accounts.
- **AND** Default a new ordinary invitation to Viewer. A Viewer may read shared logins. An Editor may also add and edit them. Only the owner may manage membership. Show that the role covers existing and future shared logins in this vault and grants no access to Personal. Prevent self-removal of the only owner and role-based ownership transfer.

#### Scenario: P20-06 Apply guest limits at each decision

- **WHEN** a configured guest is selected, accepts an invitation or appears on the roster
- **THEN** openPass SHALL restrict the guest to read-only access in at most one shared vault. Recheck eligibility on send, acceptance and access. A competing assignment, attempted promotion or second active guest membership SHALL fail without disclosing another vault’s identity or contents.
- **AND** The guest SHALL NOT receive private vault, editing or member management rights. A regular Viewer remains distinct from a guest.

#### Scenario: P20-07 Confirm an invitation with an acceptance deadline

- **WHEN** the owner reviews a proposed invitation
- **THEN** openPass SHALL show the recipient, vault, role, allowed and denied actions, and a precise local acceptance deadline. Distinguish the invitation deadline from the duration of membership. Require explicit confirmation after any recipient, permission or deadline change.
- **AND** After confirmed issue, list one pending invitation separately from active members. Opening, sending or previewing it SHALL NOT grant membership, disclose a login, release a key or place an unlock code in the invitation. Cancelling the draft SHALL NOT issue anything.

#### Scenario: P20-08 Manage pending invitations

- **WHEN** the owner reviews an outstanding invitation, chooses resend or confirms cancellation
- **THEN** openPass SHALL recheck owner authority, vault, current invitation version and deadline. On confirmed resend replace the old invitation, invalidate its use and retain the reviewed deadline without duplicating pending entries. A new deadline requires a new review.
- **AND** On cancellation prevent acceptance. If acceptance won the race, show the active member and require a separate removal decision. Expired, declined, cancelled and superseded invitations SHALL NOT grant access. Reconcile the roster, pending list and Sharing Center using the same decision.

#### Scenario: P20-09 Accept with the invited identity

- **WHEN** a recipient opens the invitation from Sharing Center or a notification
- **THEN** openPass SHALL verify the current recipient and pending invitation before showing protected details. Show the sender, destination, effective rights and deadline. Only an explicit accept by that account before the service deadline and after current eligibility checks may create the reviewed membership once. A decline, stale version, wrong account or replay SHALL create no membership or key delivery.
- **AND** On acceptance show the vault locked. Require normal authorization and a separate approved unlock before content access. A link, invitation preview, phone verification or account sign-in alone SHALL NOT open it. The owner cannot decide on behalf of the recipient. A denied view SHALL withhold unrelated identities and vault details.

#### Scenario: P20-10 Review a direct permission change

- **WHEN** the owner reviews or changes a member’s direct role
- **THEN** openPass SHALL identify the vault, member, existing and proposed roles, other applicable grants and the effective rights after the change. Require confirmation, current owner authority and current membership revision. A cancelled or stale choice SHALL NOT overwrite a newer decision.
- **AND** On confirmation update the roster and enforce the effective role on every key, item, write and membership request. An Editor reduced to Viewer with no other edit path SHALL lose write authority even in an existing session. Keep membership and unrelated vaults intact. Reject attempted membership management by any non-owner.

#### Scenario: P20-11 Distinguish direct and group access

- **WHEN** a future organization vault permits access through multiple paths
- **THEN** openPass SHALL identify applicable direct and group grants, effective permissions and stronger policy restrictions. When removing a direct role leaves group rights, disclose the remaining rights before confirmation and on the receipt. Retain a single roster entry and route group changes to authorized organization management.
- **AND** Removing one path SHALL NOT claim full revocation while another authorized path remains. Removing a final path SHALL apply the same revocation safeguards regardless of its source. A client unable to establish effective access SHALL show an unresolved result. Organization group management remains outside the standalone Beta flow.

#### Scenario: P20-12 Revoke the last access path

- **WHEN** the owner chooses to revoke a member’s final effective access
- **THEN** openPass SHALL show the member, vault, resulting access, effect on writes and risk of retained copies. Require one explicit final confirmation. Cancellation leaves access unchanged. Recheck the owner, member, revision and remaining access paths at commit. If the result would differ, require a new review.
- **AND** On confirmed removal deny subsequent online access immediately, including previously signed-in sessions and stale writes. Affected clients SHALL lock and clear working keys, revealed values, editors, cached previews and fill candidates when they learn of removal. Preserve the online items, other members’ rights and unrelated vaults. Never promise deletion of previously obtained data.

#### Scenario: P20-13 Complete rotation before resuming writes

- **WHEN** a removed member had or may have held the shared data key
- **THEN** openPass SHALL keep writes paused until the retained current items are protected under a fresh vault data key, only currently authorized remaining members have received their required key access, and the change is confirmed. Do not release the new key to a removed account, pending invite or obsolete grant. Recheck membership before resuming writes.
- **AND** Report online denial, key update and write availability separately. Interrupted rotation SHALL keep access revoked and offer a targeted retry without repeating removal or reinstating membership. Verified completion SHALL permit writes only under current permissions. History, backups and prior copies remain in the exposure review. A vault key update SHALL NOT imply that any website password changed.

#### Scenario: P20-14 Recover from uncertainty without duplicate changes

- **WHEN** the connection fails, a reply is lost, the account changes or a service rejects a stale decision
- **THEN** openPass SHALL conceal protected shared views on lost authority, enforce online-only access, refuse offline changes and recheck the current session, vault, travel policy and membership before restoring the view. Do not open vault contents automatically. Ignore late results for an obsolete context.
- **AND** If a submission may have committed, retain a non-secret reference and reconcile the original operation before permitting another change. A pending result SHALL NOT imply successful creation, delivery, acceptance, revocation or rotation. Distinguish unconfirmed removal from confirmed denial with rotation outstanding. After a confirmed non-commit recheck current state before retry.

#### Scenario: P20-15 Communicate roles and outcomes privately

- **WHEN** an owner or recipient navigates a shared-vault decision or receives its result
- **THEN** openPass SHALL label each icon, role, selection, allowed action, pending state and failure with accessible text. Keep deadlines, confirmations and recovery actions reachable at narrow widths and with larger text. Announce material changes and restore focus after closing a sheet.
- **AND** Record confirmed membership changes with their scoped audit outcome. Keep shared secrets, plaintext items, unlock codes and key material out of invitations, notifications, status receipts, logs and automatic announcements. Provide an authorized route to review potentially exposed logins and change credentials at their services. Keep passkey custody in openWallet.
