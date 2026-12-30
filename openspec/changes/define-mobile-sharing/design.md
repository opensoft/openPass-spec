## Context

A time-limited link, an independent copy and membership of a shared vault give recipients different rights after revocation. This proposal covers 4 workflows and 46 source previews. The [index](coverage.md) preserves the original labels and destinations. [Human password vault](../expand-openpass-password-manager/specs/human-password-vault/spec.md) supplies the existing constraints.

## Goals / Non-Goals

Give each mobile decision an entry, a visible result and a safe way back. Preserve the release boundaries in the catalog. This proposal does not activate a platform feature, issue a credential, expand a role or change a stored record.

## Decisions

Show the sharing method and audience before confirmation. Open invitations in the existing review flow and record each decision under the original share. Confirm revocation at the authority for that share. Preserve standalone use without a linked wallet. openWallet retains passkey custody.

### Approved design paths

| Start | Decisions and outcomes in the [acceptance scenarios](specs/mobile-sharing/spec.md) | Original release guidance |
| --- | --- | --- |
| [P17 Sharing Center](coverage.md#p17) | Find expiring access · Revoke from the center · Follow an invitation | Use one inbox for sent and received links, pending invites and expiry. |
| [P18 Share one item](coverage.md#p18) | Review scope · Open a verified share · Enforce the limit · End access | Use the existing vault home. Add one-item links with verification, limits and revocation together. |
| [P19 Receive an item](coverage.md#p19) | Review before viewing · Save to a vault · Handle duplicates · Reject unavailable shares | Verify the recipient and preview a vault copy before saving it. |
| [P20 Shared vaults](coverage.md#p20) | Create and invite · Review effective permissions · Remove a key holder | See [Screen 32](#screen-32-shared-vaults) for owner-managed roles, invitation decisions and revocation. Organization groups remain in Future. |

### Navigation and return

Choose a recipient from the item share action, confirm the link and manage it in Sent. The recipient enters through the invitation and sees a view decision before a copy decision. Shared-vault invitations follow a membership review instead. Return to the original list with the current invitation or link status.

On return, recheck the account, authority and current record before displaying protected details. An interruption never advances a decision.

- Related paths include [P04 Saved login](../define-mobile-vault-items/coverage.md#p04), [P15 History, archive and trash](../define-mobile-organization-and-search/coverage.md#p15), [P28 Trusted devices](../define-mobile-account-controls/coverage.md#p28), [P30 Notification Center](../define-mobile-account-controls/coverage.md#p30), [P38 Family and organizations](../define-mobile-family-and-organization/coverage.md#p38).

### Screen 32 Shared vaults

[48 review states](../../../requirements/mobile-design-catalog.md#32-shared-vaults) · [Mobile coverage](coverage.md#screen-32-shared-vaults) · [P20-01 through P20-15](specs/mobile-sharing/spec.md#requirement-p20-shared-vaults)

**Design approved.** The approval covers the Screen 32 interaction design only. Policy, implementation and release remain separate. Enter from [Sharing Center](coverage.md#p17) or the authorized vault’s member settings. Use the same decision when opening a pending invitation from a notification. Return to the originating list after rechecking status. Preserve [My vaults](../../../requirements/mobile-design-catalog.md#09-my-vaults) and its standalone MVP scope. P20.1–P20.9 are Beta proposals. P20.10 is a separate Future example.

**Create a vault.** Name it, choose an icon and check the owner before creating it. The sample uses *Home essentials*. The shared vault starts empty with Alex Morgan as its only member. Personal stays private. Creating a vault does not create a family, business or individual share link. Keep the list of members separate from pending invitations.

**Invite someone.** Choose a person from the eligible directory. Start with Viewer. Review the vault, named account, role, scope and acceptance deadline before sending. The example offers one, three or seven days. These example durations leave the release policy open. The deadline applies to joining. Once accepted, the role continues subject to membership and policy. Recommend [sharing one item](coverage.md#p18) if the recipient needs just one login.

| Role or account type | Shared logins | Membership actions |
| --- | --- | --- |
| Owner | View, add and edit | Invite, change direct roles and revoke. No self-removal of the only owner. |
| Editor | View, add and edit | None |
| Viewer | View | None |
| Configured guest | View in one shared vault at a time | None. No promotion here. |

The owner-only rule in [standalone shared login vaults](../expand-openpass-password-manager/specs/human-password-vault/spec.md#requirement-standalone-shared-login-vaults) takes precedence over the earlier sketch’s Manager role. The role covers the current and future shared logins in this vault. Naming a vault, account registration and device verification confer no additional authority.

**Accept or decline.** A confirmed invitation appears under **Pending**. A resend replaces it without extending its deadline. Cancel before acceptance or review membership if the person has already joined. **Preview as Jamie** switches between fictional people for design review only. In the product the invited account reviews its own invitation. Acceptance adds a locked vault. The invitation never carries an unlock code. Use a separate approved unlock method to view contents.

**Change permissions.** Choose a member and review the current and proposed rights before saving. On a conflicting update, fetch the new role and require another decision. In the Future example, Jamie has Editor directly and Viewer through Design team. Removing the direct assignment leaves Viewer access. Link the group source to [Screen 33](../define-mobile-family-and-organization/design.md#screen-33-family-and-organization-management) for an authorized group manager. That review starts from the same two grants and removes group membership instead. The direct Editor grant survives. Following the link grants no management authority.

**Revoke access.** Review who will lose access and which vault is affected. After confirmation, distinguish three outcomes.

| What the service confirms | What the owner sees and can do |
| --- | --- |
| No definitive removal reply | **Removal unconfirmed**. Check the original request before retrying. |
| Last access removed, key update unfinished | **Access revoked. Writes paused.** Retry only the key update. Access remains blocked. |
| Revocation and required key update complete | The member is gone, remaining roles still apply and authorized edits can resume. Review passwords the former member may have saved. |

Follow the [approved standalone release policies](../expand-openpass-password-manager/design.md#approved-standalone-release-policies) for removal of a key holder. Access denial does not recall old copies. A new vault key does not change passwords on websites. Use the [password change flow](../define-mobile-security-fixes/coverage.md#p22) for affected logins. Any vault update must wait for writes to resume.

**Boundaries.** Shared vaults stay online under [Offline Mode](../define-mobile-access-continuity/coverage.md#p34) and observe [Travel Mode](../define-mobile-access-continuity/coverage.md#p35). Keep identity checks and access changes scoped to this vault. Names, invitation delivery, rotation and the group example are part of the adopted mobile design. The [existing standalone browser design](../expand-openpass-password-manager/design.md#standalone-shared-login-vaults) describes the separate implementation limits. All preview outcomes are simulated.

### Screen 39 Sharing Center

**Design approved** · [12 previews](../../../requirements/mobile-design-catalog.md#39-sharing-center) · [Original destinations](coverage.md#p17) · [P17-01 through P17-09](specs/mobile-sharing/spec.md#requirement-p17-sharing-center)

Open Sharing Center and choose Shared by me, Shared with me or Pending. Inspect the original share, invite or activity and return to the originating list with its filter intact.

**Dependencies and limits.** P18 controls link issue and revocation. P19 controls receipt and independent copies. Screen 32 controls shared-vault membership.

| Decision | Views | Expected outcome |
| --- | --- | --- |
| [Identify the sharing relationship](specs/mobile-sharing/spec.md#scenario-p17-04-identify-the-sharing-relationship) | Shared by me, Shared with me, Pending invitations | show direction, method, other party and current status. Separate a single-item link from a shared-vault invitation and a saved copy. No share content or key may appear in a row. |
| [Locate the affected recipient](specs/mobile-sharing/spec.md#scenario-p17-05-locate-the-affected-recipient) | Expiring soon, Recipients | show the effective deadline with time zone, individual scope and remaining use limits. Identify different links to the same person independently. Navigation cannot extend access. |
| [Revoke only the selected link](specs/mobile-sharing/spec.md#scenario-p17-06-revoke-only-the-selected-link) | Link details, Revoke access, Link revoked | route through P18.10, identify the exact recipient and link, and refresh both Sent and Expiring after confirmation. Keep other shares intact. A missing reply requires status lookup before any retry. |
| [Open a received invitation deliberately](specs/mobile-sharing/spec.md#scenario-p17-07-open-a-received-invitation-deliberately) | Received item, Invitation received | resolve current identity and status before routing to P19 or P20. Require a separate view or acceptance. A wrong or expired target shows no protected preview. |
| [Manage a pending invitation](specs/mobile-sharing/spec.md#scenario-p17-08-manage-a-pending-invitation) | Invitation sent | show the current version and deadline before withdrawal or replacement. A concurrent acceptance routes to current membership rather than claiming withdrawal. |
| [Review sharing history privately](specs/mobile-sharing/spec.md#scenario-p17-09-review-sharing-history-privately) | Sharing history | show event direction, time, method and result without credential values, complete links or verification material. Opening history consumes no view and cannot reinstate access. |

### Screen 40 Share one item

**Design approved** · [12 previews](../../../requirements/mobile-design-catalog.md#40-share-one-item) · [Original destinations](coverage.md#p18) · [P18-01 through P18-10](specs/mobile-sharing/spec.md#requirement-p18-share-one-item)

Start at the unlocked login or Sharing Center. Choose one recipient and snapshot, review the allowed fields and limits, then issue or cancel. Manage the resulting link from Sent.

**Dependencies and limits.** P19 owns an independent recipient copy. A shared-vault membership is a different decision. Use the vault owner’s sharing policy and current authorization for the selected item.

| Decision | Views | Expected outcome |
| --- | --- | --- |
| [Limit the shared snapshot](specs/mobile-sharing/spec.md#scenario-p18-05-limit-the-shared-snapshot) | Share an item, Choose fields | show the exact vault, item revision, intended recipient and included fields. Exclude unchecked or forbidden data, history and unrelated attachments. Never widen scope when the source changes. |
| [Review access limits](specs/mobile-sharing/spec.md#scenario-p18-06-review-access-limits) | Expiration & views, Review link | validate a future deadline with time zone and a positive policy-permitted limit. Explain what a recipient can retain. Require a fresh review if the recipient, revision or policy changes. |
| [Recover an interrupted issue](specs/mobile-sharing/spec.md#scenario-p18-07-recover-an-interrupted-issue) | Link ready | check the original issue operation before offering a retry. Show the ready link only after confirmation. Keep complete link material out of history, logs and notifications. |
| [Deliver one authorized view](specs/mobile-sharing/spec.md#scenario-p18-08-deliver-one-authorized-view) | Verify recipient, Shared item | require the complete link, matching authenticated account and explicit view. Recheck expiry and budget at delivery. Allow the last view once, release only selected snapshot fields and charge no budget for a failed check. |
| [Read status without delivery](specs/mobile-sharing/spec.md#scenario-p18-09-read-status-without-delivery) | Manage links, Link activity | show the selected recipient, deadline, remaining views and confirmed delivery history. A status refresh or inspection cannot consume a view or expose values. |
| [Confirm the end of access](specs/mobile-sharing/spec.md#scenario-p18-10-confirm-the-end-of-access) | Revoke access, Access ended, Quick access | deny further deliveries, clear the active recipient view on observing invalidation and refresh P03.1 on return. Retain the source item and describe independent copies and unrelated links separately. |

### Screen 41 Receive an item

**Design approved** · [12 previews](../../../requirements/mobile-design-catalog.md#41-receive-an-item) · [Original destinations](coverage.md#p19) · [P19-01 through P19-10](specs/mobile-sharing/spec.md#requirement-p19-receive-an-item)

Open the invitation with the intended account. Verify, decide whether to view, then separately review any independent copy. Return to the original invitation or the confirmed saved item.

**Dependencies and limits.** P18 enforces the link budget. P02.5 supplies Personal unlock. P04 owns the saved login. Authentication, delivery and saving have independent outcomes.

| Decision | Views | Expected outcome |
| --- | --- | --- |
| [Check the intended recipient](specs/mobile-sharing/spec.md#scenario-p19-05-check-the-intended-recipient) | Secure invitation, Email verification, openPass verification | verify the current link, challenge and signed-in subject. A partial, expired or mismatched proof cannot open a login or consume a view. Avoid naming the intended recipient to another account. |
| [Decide whether to use a view](specs/mobile-sharing/spec.md#scenario-p19-06-decide-whether-to-use-a-view) | Before viewing, Shared login | show the deadline, remaining views, approved scope and whether copying is permitted. Require explicit View. A successful delivery decrements the budget once and exposes only allowed fields. |
| [Unlock a destination separately](specs/mobile-sharing/spec.md#scenario-p19-07-unlock-a-destination-separately) | Save a copy, Unlock Personal | reuse P02.5. Cancel without writing. Recheck recipient, share, permission and destination on return. Unlocking cannot count as save confirmation or consume another share view. |
| [Resolve a possible duplicate](specs/mobile-sharing/spec.md#scenario-p19-08-resolve-a-possible-duplicate) | Review copy, Possible duplicate | identify the source and destination without revealing either secret. Offer skip or a deliberate permitted resolution. Never overwrite an existing record merely because names or addresses match. |
| [Confirm the independent copy](specs/mobile-sharing/spec.md#scenario-p19-09-confirm-the-independent-copy) | Saved to Personal, My saved login | resolve the original write before retry. On confirmed success link to exactly one new or deliberately updated record. Explain that subsequent source changes or link revocation do not update this copy. |
| [Handle loss of authority](specs/mobile-sharing/spec.md#scenario-p19-10-handle-loss-of-authority) | Link unavailable | clear displayed fields and pending copy data, reject later actions and give a safe route to request a new share. Leave any previously confirmed independent copy alone. |

### Shared interaction rules

- Use the existing destination for a reused screen. Keep the calling workflow and back destination. Returning must not repeat a decision or count as consent.
- Keep controls and explanations readable with larger text and a screen reader. Give every icon a name and every color state a text equivalent. Restore focus after a sheet closes.
- Until submission, Back or Cancel leaves confirmed state unchanged. After a lost response, look up the decision before retrying. Show unresolved work separately from success.
- On lock or identity change, dismiss protected views, clear sensitive drafts and ignore late results for the retired context. Keep receipts and notifications free of secrets.

### W2-05 Shared links and independent copies

**Design approved in [wave two](../../../requirements/mobile-design-catalog.md#dependencies-for-wave-two).** Let the service decide whether delivery, saving or revocation won. Keep the saved copy separate from the source and its link.

On Screens 39–41, distinguish “Link closed”, “Checking delivery” and “Saved to Personal”. A revoke receipt names the single link and effective time. It explains that a recipient may already have saved or seen the item without disclosing the recipient’s vault inventory. Do not convert a missing response into an extra view. A shared vault grant still follows Screen 32, including any required key rotation.

**Before qualification.** Require correlated delivery, copy and revocation results and an authoritative last-view check. If a service cannot confirm the result, withhold further disclosure or duplicate writes until it can.

[P17-10 Reconcile link status across lists](specs/mobile-sharing/spec.md#scenario-p17-10-reconcile-link-status-across-lists) · [P18-11 Order the last view against revocation](specs/mobile-sharing/spec.md#scenario-p18-11-order-the-last-view-against-revocation) · [P19-11 Settle a copy at closure](specs/mobile-sharing/spec.md#scenario-p19-11-settle-a-copy-at-closure)

## Risks / Trade-offs

People may expect revocation to erase copies. Explain its limits before sharing and again on the receipt. Keep dependent writes paused during key rotation.

A separate screen for every entry route would duplicate policy and allow conflicting decisions. The [coverage table](coverage.md) instead keeps route-specific checks alongside the common destination. When only part of a path is available, hide unsupported actions or explain the required capability without implying completion.

## Implementation handoff review

**Task 3.1 · specification review only.** The [47 adopted scenarios](specs/mobile-sharing/spec.md) and [46 preview mappings](coverage.md) describe target behavior, not a qualified mobile build. The original inventory has one MVP reused route ([P18.12 Quick access](coverage.md#p18)), 44 Beta previews and one Future organization-group preview ([P20.10](coverage.md#p20)). Reusing the MVP Quick access screen does not promote link sharing to MVP. Keep the Future group path separate from standalone shared-vault delivery. The [007 plan](../../../specs/007-mobile-sharing/plan.md#source-boundaries) names proposed code boundaries; recheck the selected code base before implementing them.

| Path | Authority and safe return | Accessible decision, cancellation and uncertainty | Loss of authorization |
| --- | --- | --- | --- |
| [P17 Sharing Center](specs/mobile-sharing/spec.md#requirement-p17-sharing-center) | Project the current link or invitation decision; identify a selected link independently from other links to the same recipient. Status and history reads never deliver a view. | Name direction, method, recipient, deadline and selected link in rows and revocation confirmation. Cancel returns focus to that link with no change. A lost revoke reply shows Checking status in Sent and Expiring until the original operation is reconciled ([P17-06](specs/mobile-sharing/spec.md#scenario-p17-06-revoke-only-the-selected-link), [P17-10](specs/mobile-sharing/spec.md#scenario-p17-10-reconcile-link-status-across-lists)). | Recheck account and link status before routing. A wrong or expired invitation reveals no protected preview ([P17-07](specs/mobile-sharing/spec.md#scenario-p17-07-open-a-received-invitation-deliberately)). |
| [P18 One-item link](specs/mobile-sharing/spec.md#requirement-p18-share-one-item) | The Personal owner reviews one active item revision, eligible same-issuer and same-tenant recipient, selected fields, deadline and view budget. Only the service can order final delivery against closure. | Label selected fields and limits for screen readers; focus the invalid field. Cancel before issue creates no link. A lost issue or delivery reply requires lookup of that operation; status cannot consume a view ([P18-06](specs/mobile-sharing/spec.md#scenario-p18-06-review-access-limits), [P18-07](specs/mobile-sharing/spec.md#scenario-p18-07-recover-an-interrupted-issue), [P18-11](specs/mobile-sharing/spec.md#scenario-p18-11-order-the-last-view-against-revocation)). | Recheck recipient, expiry, budget and closure at delivery. Deny later releases after closure, clear a recipient's active view on observing invalidation and explain that prior disclosure or an independent copy cannot be recalled ([P18-08](specs/mobile-sharing/spec.md#scenario-p18-08-deliver-one-authorized-view), [P18-10](specs/mobile-sharing/spec.md#scenario-p18-10-confirm-the-end-of-access)). |
| [P19 Recipient copy](specs/mobile-sharing/spec.md#requirement-p19-receive-an-item) | Prove the intended account, then require a separate View decision and a separately unlocked, authorized save destination. A confirmed copy is independent of the source and link. | Give View and Save distinct accessible names. Dismissal before View consumes no view; cancel of destination unlock or save writes nothing. A lost save reply resolves the exact write before retry and cannot reread a closed link ([P19-06](specs/mobile-sharing/spec.md#scenario-p19-06-decide-whether-to-use-a-view), [P19-07](specs/mobile-sharing/spec.md#scenario-p19-07-unlock-a-destination-separately), [P19-11](specs/mobile-sharing/spec.md#scenario-p19-11-settle-a-copy-at-closure)). | On wrong account, revoked/exhausted link or changed permission, clear displayed fields and pending copy data. Preserve only a previously confirmed independent copy ([P19-05](specs/mobile-sharing/spec.md#scenario-p19-05-check-the-intended-recipient), [P19-10](specs/mobile-sharing/spec.md#scenario-p19-10-handle-loss-of-authority)). |
| [P20 Shared vault](specs/mobile-sharing/spec.md#requirement-p20-shared-vaults) | Only the vault owner manages direct membership; compute every effective access path before a change. An invitation is not membership, and accepted membership does not unlock content. Group management remains Future. | Name vault, member, role, deadline, permitted actions and confirmation. Announce outcomes and restore focus after a sheet closes. Cancel leaves the roster unchanged; a lost reply reconciles the original operation before retry ([P20-07](specs/mobile-sharing/spec.md#scenario-p20-07-confirm-an-invitation-with-an-acceptance-deadline), [P20-14](specs/mobile-sharing/spec.md#scenario-p20-14-recover-from-uncertainty-without-duplicate-changes), [P20-15](specs/mobile-sharing/spec.md#scenario-p20-15-communicate-roles-and-outcomes-privately)). | Recheck identity, online status, travel policy, membership revision and effective grants at each decision. Final-path removal denies access before rotation completes; writes stay paused until the remaining members' key access is confirmed. Clear affected protected views and keys on notice ([P20-12](specs/mobile-sharing/spec.md#scenario-p20-12-revoke-the-last-access-path), [P20-13](specs/mobile-sharing/spec.md#scenario-p20-13-complete-rotation-before-resuming-writes)). |

The authority boundary is the standalone [personal login link](../expand-openpass-password-manager/specs/human-password-vault/spec.md#requirement-recipient-scoped-personal-login-links), [shared-vault role](../expand-openpass-password-manager/specs/human-password-vault/spec.md#requirement-standalone-shared-login-vaults) and [organization custody](../add-organization-vault-custody/specs/organization-vault-custody/spec.md) contracts. Account sign-in, email address, domain, device verification and vault display name confer no sharing authority. The design keeps passkeys in openWallet; no linked wallet is required to share a supported login. This local specification review completes task 3.1; the separately proposed product/design reviewer gate is unassigned and does not become an approval by checking that task. Delivery ownership, current service contract checks and product/security review remain in tasks 3.2–3.3. No build, device or release result is asserted here.

## Review before adoption

[Approved Speckit handoff](../../../specs/007-mobile-sharing/spec.md) · [Dependency order](../../../requirements/mobile-speckit-handoff.md#order) · [Handoff decision](tasks.md#speckit-handoff)

**openPass · P17–P20 · 47 scenarios · Formally adopted by Brett on 2026-12-28 without exclusions**

Apply the [personal login link](../expand-openpass-password-manager/specs/human-password-vault/spec.md#requirement-recipient-scoped-personal-login-links) to P17–P19. Apply [shared vault roles](../expand-openpass-password-manager/specs/human-password-vault/spec.md#requirement-standalone-shared-login-vaults) to P20. [Organization custody](../add-organization-vault-custody/specs/organization-vault-custody/spec.md) remains separate from who may administer an individual vault.

Open [P17–P20 in the adoption record](../../../requirements/mobile-spec-adoption.md#p17-p20) for the approved scope and decision. Each row applies to the full linked range. The last column gives an example of evidence to collect later.

| Workflow | Adopted rule | Future check |
| --- | --- | --- |
| [P17 Sharing Center](coverage.md#p17) · [P17-01…P17-10](specs/mobile-sharing/spec.md#requirement-p17-sharing-center) | The center projects current link or invitation state. Revocation targets the selected link, including when rows appear in several lists. | Revoke one of two links, interrupt the response and compare Sent, Expiring and history against the same receipt. |
| [P18 Share one item](coverage.md#p18) · [P18-01…P18-11](specs/mobile-sharing/spec.md#requirement-p18-share-one-item) | One same-tenant named recipient receives only the reviewed Personal login snapshot within the link deadline and view budget. | Race final delivery with revocation and refresh status. Verify a single authoritative ordering and no extra view charge. |
| [P19 Receive an item](coverage.md#p19) · [P19-01…P19-11](specs/mobile-sharing/spec.md#requirement-p19-receive-an-item) | A deliberate view and an authorized save to another vault are separate. A committed recipient copy survives link closure. | Interrupt saving at expiry and compare the exact save receipt with the destination. Verify no reread or duplicate item. |
| [P20 Shared vaults](coverage.md#p20) · [P20-01…P20-15](specs/mobile-sharing/spec.md#requirement-p20-shared-vaults) | Only the vault owner manages shared roles. Recompute direct and group paths first. Final removal stops access and pauses writes through required rotation. | Remove a redundant path, then that member’s final path. Interrupt rotation and verify denial, a paused write and a targeted retry. |
<!-- deferred-future:start -->

## Deferred Future review

**openPass · Future 04 · Design approved by Brett · Delivery deferred · 2026-12-29**

**One member with several access paths.** Show each source and the effective result before and after a change. Preserve independent rights. Viewer and Guest cannot write. Editor cannot manage members.

Keep direct grants under the vault owner. Link group changes to authorized company management. Refuse stale proposals and cancel cleanly. A final revocation ends online access immediately, including existing sessions. On notice lock affected views and clear keys, editors, previews, revealed values and fill candidates.

**Dependencies.** Use the current account, vault and member identities from 004 and 005. Pass the same comparison to the company roster at 011. No group editing enters standalone Beta sharing.

**Before wider use.** Protect unrelated members and data. A changed grant requires another review. Permit no writes while required key replacement remains incomplete. Never imply remote erasure of copies.

[Review all 5 combinations](../../../specs/007-mobile-sharing/deferred-future.md) · [Joint decisions](../../../requirements/mobile-deferred-future.md#decisions) · [Source coverage](coverage.md)

The examples refine existing scenarios. They leave the selected clients, acceptance counts and implementation tasks unchanged.

<!-- deferred-future:end -->
