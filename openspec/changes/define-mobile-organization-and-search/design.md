## Context

People reach the same login through lists, shortcuts, collections and search. Duplicating the record would make edits and deletion unreliable. This proposal covers 6 workflows and 28 source previews. The [index](coverage.md) preserves the original labels and destinations. [Human password vault](../expand-openpass-password-manager/specs/human-password-vault/spec.md) supplies the existing constraints.

## Goals / Non-Goals

Give each mobile decision an entry, a visible result and a safe way back. Preserve the release boundaries in the catalog. This proposal does not activate a platform feature, issue a credential, expand a role or change a stored record.

## Decisions

Resolve views to the same item identity. Keep collection membership, favorite state, archival and deletion distinct. Search defaults to its entry scope with an explicit switch to other unlocked vaults. Preserve standalone use without a linked wallet. openWallet retains passkey custody.

### Approved design paths

| Start | Decisions and outcomes in the [acceptance scenarios](specs/mobile-organization-and-search/spec.md) | Original release guidance |
| --- | --- | --- |
| [P11 Collections](coverage.md#p11) | Create and edit · Move selected items · Remove or cancel | See [Screen 15](#screen-15-collections) for folder choices, moving items, overlap and Undo. |
| [P12 Smart collections](coverage.md#p12) | Combine filters · Refresh membership · Narrow visibility | See [Screen 16](#screen-16-smart-collections) for All and Any, grouped conditions and preview. Preserve the Future label. |
| [P13 Two-factor setup and fill](coverage.md#p13) | Pair the right account · Reject incomplete setup · Fill a current code · Protect recovery codes | See [Screen 20](#screen-20-two-factor-authentication) for enrollment, six-digit code fill and recovery codes on the chosen login. |
| [P14 Two-factor codes](coverage.md#p14) | Open codes from Quick access · Search and copy · Lose visibility | See [Screen 21](#screen-21-two-factor-codes) for cross-vault search, masked codes and clipboard behavior. |
| [P15 History, archive and trash](coverage.md#p15) | Compare and restore · Archive and unarchive · Recover from trash · Confirm permanent deletion | Ship recovery from deletion with item editing. Add password comparison and archive later. |
| [P16 Search and shortcuts](coverage.md#p16) | Choose scope · Act on a result · Handle no matches | One search experience with vault filters, locked states and no results. |

### Navigation and return

Tap a collection to see its members in All items. A manual collection offers Move, while a Smart collection offers Edit filters. Open the codes shortcut across all authorized unlocked vaults and filter there. Archive and Trash have their own views. Returning from item history preserves the source list and filters while authorized.

On return, recheck the account, authority and current record before displaying protected details. An interruption never advances a decision.

- Related paths include [P03 Vault contents](../define-mobile-onboarding/coverage.md#p03), [P04 Saved login](../define-mobile-vault-items/coverage.md#p04), [P17 Sharing Center](../define-mobile-sharing/coverage.md#p17), [P21 Security overview](../define-mobile-security-fixes/coverage.md#p21).

### Screen 15 collections

[Screen 15 previews](../../../requirements/mobile-design-catalog.md#15-collections) · [P11 acceptance](specs/mobile-organization-and-search/spec.md#requirement-p11-collections) · [Original preview ID](coverage.md#p11)

**Screen 15 design approved.** Keep the folder grid and list, icon and color choices, move review and Undo. Product qualification remains open.

**One vault, several ways to find an item.** The Collections shortcut on [Personal](../../../requirements/mobile-design-catalog.md#10-personal-vault-contents) opens the organizer. Filter and sort still applies a collection directly to the existing list. Both routes use the same item identities. Keep the centered device shield independent of the vault lock.

| Owner action | Visible feedback | Effect |
| --- | --- | --- |
| Browse | Two-column grid by default, list toggle, distinct counts, Unfiled and a separate Smart collections section. | Switch layouts without changing membership. Open a row for the existing item details. |
| New | Name, live folder preview, a named icon and a named color. | Create an empty collection in Personal. Offer Move items here. |
| Edit | Tap the folder menu or open the collection and tap Edit. | Save name, icon and color together. Keep membership and filter references intact. |
| Move out | Tap a row’s move icon for one item or select several and choose a destination. | Review the selection and both counts before confirming. |
| Move here | Choose a source, including Unfiled, then select the items. | Use the same review as Move out. Switching sources clears the old selection. |
| Undo | After confirmation, open the destination with a result and an Undo action. | Restore only the affected links after checking current state. |
| Delete collection | Show how many items become unfiled and how many remain in other collections. | Remove the collection only. Keep all records and their history in Personal. |

**Folder palette.** The preview offers Home, Work, Travel, Finance, Shopping, Keys, Devices, Health, Car, Family, School and Folder. Colors are Amber, Ocean, Jade, Iris, Rose and Slate. Announce the selected names and mark choices visually. A folder’s name remains the primary identifier. Use a distinct name after trimming, Unicode normalization, case folding and collapsing whitespace. Reserve names used by built-in views.

**Overlapping collections.** Travel contains Visa Platinum and Cabin check-in. Finance already contains the same Visa. Moving both items from Travel to Finance changes Travel from 2 to 0 and Finance from 1 to 2. Undo restores both original Travel links and keeps the original Finance link. A count is per collection. Adding the counts together can overstate the number of distinct vault items.

**Manual and automatic views.** Unfiled is computed from the absence of manual links. Favorites and Secure notes are built-in examples of [P12](coverage.md#p12). Keep filter editing in the Smart collections workflow. A collection is an organizational aid inside one vault and confers no sharing rights.

**Review scope.** The [V07 standalone evidence](../expand-openpass-password-manager/parity-checklist.md#standalone-vault-organization-evidence) covers saved views in the web vault. The mobile requirements cover manual memberships, palette, confirmation and Undo. Mobile qualification remains open. P11.1 retains its Beta label. The preview uses fictional records and resets on lock.

### Screen 16 smart collections

[Screen 16 previews](../../../requirements/mobile-design-catalog.md#16-smart-collections) · [P12 acceptance](specs/mobile-organization-and-search/spec.md#requirement-p12-smart-collections) · [Original preview ID](coverage.md#p12)

**Save the question once.** Under Smart collections on [Screen 15](#screen-15-collections), **Manage** opens custom rules and built-in views. **New** starts an empty editor in Personal. The review opens with a sample draft named Work logins so the effect of switching matching modes is visible immediately. The sparkle marks a saved rule. Manual folders keep their own icon and color.

| Step | Decision | Feedback |
| --- | --- | --- |
| Name | Enter a distinct name and choose **All** or **Any**. | Show the vault, selected mode and a sentence explaining it. Use AND or OR between rows. |
| Add filter | Choose the field, condition and value. Tap a row to edit it or use its minus button to remove it. | Apply updates the draft. Dismissing the sheet leaves it unchanged. Keep Save unavailable until the draft is complete. |
| Add group | Create the group with one filter. **Add to group** places the next test inside it. Each group has its own mode, initially Any. | Indent and label the group. Show parentheses in the full preview. Allow several groups at the same level. |
| Preview | Show the distinct count and up to two sample rows for a simple rule. Keep the count and **Preview all** for grouped rules. | Tap a result for **Why this matches**. The sheet names matches and misses. Switching the overall mode here also updates the editor. |
| Save | Save the reviewed rule even if it currently has zero matches. | The saved view opens the same items as Personal. Recalculate the list on return and when relevant item data changes. |
| Manage | Edit the name or filters, duplicate under a new name, or confirm deletion. | The saved view stays intact until Save. Deletion removes only the definition. Built-in Favorites and Secure notes stay read-only. |

**Examples for review**

- **Work logins** uses Collection is Work AND Item type is Login. Microsoft and GitHub match. Switching to Any also includes Gmail, Amazon, Dropbox and the studio address. Preview counts the two work logins once each.
- **Home addresses** uses Collection is Home AND (Address use is Billing OR Address use is Physical). Keep the overall control on All and the inner control on Any. A physical address also used for shipping appears once. A shipping-only address and a studio outside Home stay out. Switching the inner group to All produces a valid empty result in this sample.

**What the filters can read.** Use manual collection identity or Unfiled, item type, tag, favorite state, an existing security finding, address use, current attachment presence or item title. Support Is and Is not for discrete choices, Yes or No for flags and Contains or Doesn’t contain for title text. Billing, Physical and Shipping refer to the [address uses in P09](../define-mobile-vault-items/coverage.md#p09). Avoid evaluating unknown findings as negative results. Do not scan passwords, card details, secure note bodies or attachment contents. Sample findings are fictional.

**Recovery and privacy.** Distinguish a valid empty result from an unavailable filter. If a referenced folder is deleted, hide results until the owner replaces or removes that filter. Recheck authority and revision before saving or deleting. A conflict requires fresh review. Clear private data on loss of access. The review resets its fictional vault on lock. The proposed product retains saved rules for the owner to open after unlocking.

**Review scope.** The twelve states expand P12.1 within its existing Future label. **Screen 16 design approved.** Keep the mobile editor, one level of filter groups and the live preview. Product qualification remains separate.

### Screen 20 two-factor authentication

[Screen 20 previews](../../../requirements/mobile-design-catalog.md#20-two-factor-authentication) · [P13 acceptance](specs/mobile-organization-and-search/spec.md#requirement-p13-two-factor-setup-and-fill) · [Original preview IDs](coverage.md#p13)

**Screen 20 design approved.** Retain the separate setup, service confirmation and recovery decisions, six-digit display and pause in the final five seconds. Platform acceptance remains separate.

**Start with one saved login.** Open Two-factor authentication from [Full details](../define-mobile-vault-items/design.md#screen-11-saved-login). The example stays with Fieldtrail · Work in Personal throughout. This protects an account at a third-party service. It does not change the owner's openPass sign-in method, phone verification or vault passphrase.

| Step | What the owner sees | What changes |
| --- | --- | --- |
| 1 · Connect | On Fieldtrail, choose Authenticator app. Scan the QR code displayed on another screen or enter the long setup key when working on one phone. Check the service and account. | Stage a candidate locally. Scanning never replaces a saved method. |
| 2 · Verify | Enter the first six digits on Fieldtrail. Use **Confirm & save setup** only after Fieldtrail accepts the code. | Store the setup key on the reviewed login after checking authority and revision again. A rejected code leaves setup pending. |
| 3 · Back up | Add the recovery codes that Fieldtrail issued, review the masked set and tap **Save 8 recovery codes**, or defer. | Save the reviewed set separately. Eight is the example count. Deferral leaves **Add codes** available on the same login. |

**Show one clock for the current code.** For this mobile profile the number has six digits, grouped three and three for reading. The ring drains over 30 seconds and shows the remaining seconds. In the final five seconds, amber and a text countdown explain why Copy and Fill are paused. A new interval makes the controls available again without acting for the owner. The first code is visible for review. Saved codes and fill previews start masked. A reveal lasts up to 20 seconds in this design. The code interval, visibility interval, device verification and vault lock are independent.

**Fill after password sign-in.** Continue from [Screen 19](../define-mobile-vault-items/design.md#screen-19-login-autofill) using the same authorized account and destination. Show the origin or verified app in the sheet. The owner can tap **Fill code** while the digits stay masked. Fill only the current value into the matched challenge and leave **Verify** to the user. If the request changes, release nothing. If digits expire after filling, require an explicit refill. The sample destination demonstrates this result. Actual service responses are outside openPass control.

**Keep recovery independent.** These single-use codes come from Fieldtrail. Explain the value of retaining a separate safe copy. Let the owner reveal one entry and hide the previous one. Copying leaves its status unchanged. **Mark used** asks whether Fieldtrail accepted the selected code before reducing the local count. Replacing an existing set and assessing missing backups belong to [recovery readiness](../define-mobile-security-fixes/coverage.md#p26). The openPass Emergency Kit recovers vault access separately.

**Failure and exit.** A denied camera permission leads to manual entry. An unreadable code, unsupported format or mismatch prompts correction. If verification fails, check the account and phone time before trying a new code. If the site accepted enrollment but the vault save is uncertain, keep the site session open, preserve independent recovery options and reconcile the write. Never discard an existing method on a failed replacement. Clear sensitive drafts on exit or lock.

**Scope.** Twenty-one review states refine P13.1–P13.4 within the original Beta label. P13.2 returns to P04.1. [P14](coverage.md#p14) owns the cross-vault shortcut and [P25](../define-mobile-security-fixes/coverage.md#p25) covers external authenticators. The demo uses synthetic values and simulates scanning, clipboard actions, service responses and saving. There is no real camera input or enrollment. Standalone openPass retains these passwords and codes. Passkeys remain in openWallet.

### Screen 21 two-factor codes

[Screen 21 previews](../../../requirements/mobile-design-catalog.md#21-two-factor-codes) · [P14 acceptance](specs/mobile-organization-and-search/spec.md#requirement-p14-two-factor-codes) · [Original preview IDs](coverage.md#p14)

**Screen 21 design approved.** Retain the cross-vault shortcut, local search, masked copy, single reveal and the five-second pause. Keep implementation and release qualification separate.

**Enter from Quick access.** Reuse [the Screen 10 shortcut](../define-mobile-onboarding/specs/mobile-vault-contents/spec.md#scenario-m10-08-open-the-two-factor-shortcut) with an eligible count. Open **All unlocked vaults** directly. The ordinary Personal list and search stay scoped to Personal. Back leads to the same Quick access home while it remains authorized. [Screen 20](#screen-20-two-factor-authentication) owns setup, destination-bound autofill and recovery codes.

**Find the right account.** Put the service and account beside a labeled vault badge. The example has two GitHub logins, alex-dev in Personal and alex-studio in Opensoft. Searching “GitHub” keeps both. Searching “studio” leaves one. Match locally within the active scope. Tap **All unlocked vaults** to choose a single vault. A miss offers clearing the query or deliberately expanding the search. Show only eligible counts and never carry a query into history.

**Copy without revealing.** Each row has an eye and a separate Copy action. Reveal one six-digit value for up to 20 seconds, grouped in threes. Copy writes only digits, hides a reveal and briefly acknowledges the selected account in place. Follow the [clipboard rule](../define-mobile-vault-items/specs/mobile-vault-items/spec.md#scenario-p04-05-respect-clipboard-ownership) even when the user never revealed the digits. If Copy is unavailable, explain why and retain permitted viewing.

**Keep time explicit.** Use the same 30-second example and five-second pause as Screen 20. A text countdown accompanies the ring. Wait for a fresh interval before copying. At rollover refresh an active reveal without extending its deadline. Never copy on the user's behalf. This timer is independent of device verification and vault idle lock.

**Close access immediately.** Use the lock control to explore closing Opensoft during a GitHub search. In the combined list only Personal remains. In a search limited to Opensoft, clear the query and show **Selected vault locked** until the owner changes scope or unlocks. Apply the same removal rules on permission loss. Invalidate pending actions before showing updated results or feedback. The last lock clears the view. Unlocking Personal restores only its current masked entries.

**Scope.** Eighteen review states refine P14.1–P14.3. The original inventory keeps the shared Quick access entry in MVP and code browsing and private search in Beta. This design uses fictional accounts, simulated vault access, timers and copy feedback. It reads no real credentials and leaves the system clipboard untouched.

### Screen 37 History, archive and trash

**Design approved** · [10 previews](../../../requirements/mobile-design-catalog.md#37-history-archive-and-trash) · [Original destinations](coverage.md#p15) · [P15-01 through P15-10](specs/mobile-organization-and-search/spec.md#requirement-p15-history-archive-and-trash)

From an authorized item open History to compare a prior revision, or use Archive and Trash from its source vault. Return to the same item or Quick access after refreshing its status.

**Dependencies and limits.** P04 owns reveal and copy limits. P03 owns Quick access. Company custody, retention and current role limits still apply even when a prior revision was once readable.

| Decision | Views | Expected outcome |
| --- | --- | --- |
| [Inspect the selected revision](specs/mobile-organization-and-search/spec.md#scenario-p15-05-inspect-the-selected-revision) | Item history, Compare passwords | identify the item, vault, revision times and permitted changed fields. Mask both values independently and clear reveals on lock, exit or withdrawal of access. Browsing cannot overwrite the current item. |
| [Restore without rewriting history](specs/mobile-organization-and-search/spec.md#scenario-p15-06-restore-without-rewriting-history) | Restore a version | preview the selected differences and require the reviewed current revision. On conflict show the newer head and require another decision. Record one new revision on success and retain earlier attribution. |
| [Move an item into or out of Archive](specs/mobile-organization-and-search/spec.md#scenario-p15-07-move-an-item-into-or-out-of-archive) | Archive, Archived item | explain the effect on shortcuts and fill, update every eligible view of the same item and keep history available to authorized readers. Unarchive restores ordinary eligibility under current policy. |
| [Recover a trashed item](specs/mobile-organization-and-search/spec.md#scenario-p15-08-recover-a-trashed-item) | Trash, Restore an item | identify the original vault and permitted destination, remaining retention where known and any conflict. Block a lost grant, expired record or changed destination without silently making a Personal copy. |
| [Verify permanent removal](specs/mobile-organization-and-search/spec.md#scenario-p15-09-verify-permanent-removal) | Delete permanently, Deletion receipt | keep the operation unresolved until the original decision is checked. Report denial or retention restrictions explicitly. On success show a redacted receipt and explain separately retained backups without offering undo. |
| [Clear stale shortcuts](specs/mobile-organization-and-search/spec.md#scenario-p15-10-clear-stale-shortcuts) | Quick access | reuse P03.1, refresh eligibility in favorites, recents, search and fill and remove unavailable previews. Returning cannot reopen a deleted item or repeat a restoration. |

### Screen 38 Search and shortcuts

**Design approved** · [9 previews](../../../requirements/mobile-design-catalog.md#38-search-and-shortcuts) · [Original destinations](coverage.md#p16) · [P16-01 through P16-09](specs/mobile-organization-and-search/spec.md#requirement-p16-search-and-shortcuts)

Start from Quick access or global Search. Choose the visible scope, refine results and open a record in its own vault. Keep the caller and safe filters on return.

**Dependencies and limits.** P02 owns switching and unlocking. Screen 10 owns the Quick access layout. Global results never widen permission or include locked vault contents.

| Decision | Views | Expected outcome |
| --- | --- | --- |
| [Name the searchable scope](specs/mobile-organization-and-search/spec.md#scenario-p16-04-name-the-searchable-scope) | Quick access, Global search | show the current source and offer eligible unlocked vaults explicitly. Group same-named results by vault. Keep secrets, clipboard contents and hidden vaults out of suggestions and recent query text. |
| [Combine type and scope filters](specs/mobile-organization-and-search/spec.md#scenario-p16-05-combine-type-and-scope-filters) | Filter items | show applied filters, refresh counts within current authorization and offer a visible reset. Clearing filters cannot silently unlock or add another vault. |
| [Distinguish favorites from recents](specs/mobile-organization-and-search/spec.md#scenario-p16-06-distinguish-favorites-from-recents) | Favorites, Recent items | update the chosen record across favorites without copying it. Change recency only on intentional open. Remove archived, trashed or newly restricted results from both lists. |
| [Run an eligible shortcut](specs/mobile-organization-and-search/spec.md#scenario-p16-07-run-an-eligible-shortcut) | Quick actions | recheck the source item and role before showing or invoking it. Use the existing reveal, copy, fill or edit controls. Dismissal or a changed role cancels the action. |
| [Resolve a locked source](specs/mobile-organization-and-search/spec.md#scenario-p16-08-resolve-a-locked-source) | My vaults, Locked vault | reuse P02.1 and the chosen vault’s unlock flow. Hide protected results until success. Cancel returns without switching, and loss of prior authorization clears query context and previews. |
| [Explain no matches](specs/mobile-organization-and-search/spec.md#scenario-p16-09-explain-no-matches) | No results | distinguish an empty authorized scope, no matches and unavailable sources. Offer filter reset or deliberate unlock without revealing hidden names, matching counts or snippets. |

### Shared interaction rules

- Use the existing destination for a reused screen. Keep the calling workflow and back destination. Returning must not repeat a decision or count as consent.
- Keep controls and explanations readable with larger text and a screen reader. Give every icon a name and every color state a text equivalent. Restore focus after a sheet closes.
- Until submission, Back or Cancel leaves confirmed state unchanged. After a lost response, look up the decision before retrying. Show unresolved work separately from success.
- On lock or identity change, dismiss protected views, clear sensitive drafts and ignore late results for the retired context. Keep receipts and notifications free of secrets.

## Risks / Trade-offs

A cross-vault search can expose names after locking. Recompute results, counts and history before redisplaying the view.

A separate screen for every entry route would duplicate policy and allow conflicting decisions. The [coverage table](coverage.md) instead keeps route-specific checks alongside the common destination. When only part of a path is available, hide unsupported actions or explain the required capability without implying completion.

## Review before adoption

[Approved Speckit handoff](../../../specs/006-mobile-organization-and-search/spec.md) · [Dependency order](../../../requirements/mobile-speckit-handoff.md#order) · [Handoff decision](tasks.md#speckit-handoff)

**openPass · P11–P16 · 67 scenarios · Formally adopted by Brett on 2026-12-28 without exclusions**

Use [versioned items](../expand-openpass-password-manager/specs/human-password-vault/spec.md#requirement-encrypted-vaults-and-versioned-items) and the [Personal contents view](../define-mobile-onboarding/specs/mobile-vault-contents/spec.md) as the source of item identity. P13–P14 add no standing fill consent to P06. P15 cannot restore fields barred by P08.

Open [P11–P16 in the adoption record](../../../requirements/mobile-spec-adoption.md#p11-p16) for the approved scope and decision. Each row applies to the full linked range. The last column gives an example of evidence to collect later.

| Workflow | Adopted rule | Future check |
| --- | --- | --- |
| [P11 Collections](coverage.md#p11) · [P11-01…P11-12](specs/mobile-organization-and-search/spec.md#requirement-p11-collections) | Manual collections reference existing item identities. Filing changes neither custody nor effective access. | Move overlapping selections, undo the move and revoke access. Compare item counts, memberships and visibility. |
| [P12 Smart collections](coverage.md#p12) · [P12-01…P12-12](specs/mobile-organization-and-search/spec.md#requirement-p12-smart-collections) | Smart collections evaluate rules within one authorized vault. Deleting a rule leaves its original items intact. | Change a rule dependency and lose access mid-refresh. Distinguish unavailable results from an empty match and verify no extra copies. |
| [P13 Two-factor setup and fill](coverage.md#p13) · [P13-01…P13-12](specs/mobile-organization-and-search/spec.md#requirement-p13-two-factor-setup-and-fill) | Service acceptance enables the chosen login’s authenticator. Code fill, service submission and recovery-code storage are distinct decisions. | Reject the first code, allow a later code to roll over and defer recovery storage. Verify the exact login and independent outcomes. |
| [P14 Two-factor codes](coverage.md#p14) · [P14-01…P14-12](specs/mobile-organization-and-search/spec.md#requirement-p14-two-factor-codes) | The codes shortcut lists only eligible unlocked logins. A displayed code has no authority after access ends. | Filter same-named accounts, cross a rollover and lock one source. Verify private search, current copy and removal of inaccessible results. |
| [P15 History, archive and trash](coverage.md#p15) · [P15-01…P15-10](specs/mobile-organization-and-search/spec.md#requirement-p15-history-archive-and-trash) | Restore creates a new authorized revision under current field policy. Archive, trash and final deletion retain distinct consequences. | Conflict a restore, deny a restricted revision and lose a deletion reply. Compare history, retention status and shortcuts against the confirmed result. |
| [P16 Search and shortcuts](coverage.md#p16) · [P16-01…P16-09](specs/mobile-organization-and-search/spec.md#requirement-p16-search-and-shortcuts) | Search and shortcuts resolve current scope through My vaults and reuse each original action’s permission checks. | Cancel an unlock and change a role while a shortcut is open. Check that protected results disappear and no stale action runs. |

## Implementation handoff review · 2026-12-30

This completes the specification and authority review in task 3.1. The
[acceptance map](../../../specs/006-mobile-organization-and-search/acceptance.md)
contains 67 distinct P11–P16 cases, with no adopted case excluded. The
[shared interaction rules](#shared-interaction-rules) apply to each route,
including reused destinations. They require named controls, text equivalents,
focus restoration, no-write cancellation, reconciliation of uncertain effects
and dismissal of protected state on access loss. These are design obligations,
not observations from a supported client.

| Path | Accessible result | Cancellation and uncertain response | Loss of authorization |
| --- | --- | --- | --- |
| P11 manual collections | P11-12 names icon, color, selection, count and move result without relying on color. | P11-01 and P11-03 leave drafts and cancelled moves unchanged; P11-11 reconciles an interrupted move before retry or success. | P11-09 and P11-11 recheck current memberships and access; a late move or Undo cannot alter another vault or restricted item. |
| P12 Smart collections | P12-12 names group controls, filter actions, counts and errors; P12-07 explains a match without opening its item. | P12-05, P12-09 and P12-10 preserve the saved rule on Cancel; P12-11 reconciles an interrupted save and blocks a competing revision. | P12-03 and P12-11 clear disallowed results and drafts and refuse stale writes; restricted items contribute no hints or counts. |
| P13 factor setup and fill | P13-12 labels actions, expiry and non-secret status without speaking hidden values or every timer tick. | P13-02 and P13-10 discard or defer uncommitted setup; P13-06 reconciles a lost save reply, while P13-09 never submits or retries a filled code for the owner. | P13-08 and P13-12 recheck the exact login, caller, form, revision and current request; lock or permission loss retires pending fill and setup. |
| P14 code list | P14-12 names scope and per-login Show, Hide and Copy and restores focus when a row disappears. | P14-07 never queues a copy across rollover; P14-08 reports a failed copy without claiming success. | P14-03 and P14-04 remove rows, counts, query and pending copy when a source locks or access ends; a narrowed scope never widens silently. |
| P15 history and lifecycle | P15-05 names the item, vault, selected versions and permitted changed fields; P15-09 announces pending or final disposition without values. | P15-04 preserves the item on Cancel; P15-06 blocks a conflicting restore; P15-09 resolves a lost deletion reply before a final receipt. | P15-05, P15-06 and P15-08 enforce current field and destination policy, hide restricted historical values and refuse a restore after grant loss. |
| P16 search and shortcuts | P16-04 labels source and scope; P16-09 distinguishes an empty authorized result from unavailable sources in text. | P16-07 cancels a dismissed or changed-role action; P16-08 returns after a cancelled unlock without switching scope. | P16-03, P16-07 and P16-08 clear protected results and reject late shortcuts after lock or role change. |

The original [route inventory](coverage.md) has 15 MVP, 12 Beta and one Future
preview. P12 remains Future; the mixed P14 and P15 routes retain their source
labels. This review does not promote a route to release readiness. The
[006 feature plan](../../../specs/006-mobile-organization-and-search/plan.md)
depends on 004 sign-in and 005 saved item authority. Current openPass-code main
[`c3ac81f`](https://github.com/opensoft/openPass-code/tree/c3ac81fc74636b75d7a1d8fee90a23eded0c23ab)
contains vault, item and TOTP code paths; file presence does not establish
P11–P16 behavior on responsive web or signed Android. Standalone code use
requires no openWallet connection, and passkey custody remains in openWallet.

For task 3.2, assign each case in the acceptance map to its corresponding
delivery package: P11-01–12 manual membership and Undo; P12-01–12 rule
evaluation and explanation; P13-01–12 site-confirmed factor setup, code fill
and separate recovery storage; P14-01–12 current code list, rollover and copy;
P15-01–10 history, archive, trash and uncertain deletion; P16-01–09 scoped
search and shortcuts. Record the supported client and build, source vault and
role, action, observed effect, denial or interruption and redacted result for
each case. Responsive web checks, signed Android checks and release acceptance
are separate evidence. Apple testing is deferred, and physical user testing
waits for RC1. The delivery owner and client builds are not selected, so task
3.2 remains open; task 3.3 still needs product and security review.
<!-- deferred-future:start -->

## Deferred Future review

**openPass · Future 03 · Design approved by Brett · Delivery deferred · 2026-12-29**

**Smart collections that explain each match.** Propose a private, live rule per vault. Begin in Manage on Screen 15. Preview changes immediately and persist only on Save.

Use named controls for type, collection including Unfiled, tag, favorite, finding, address use, attachments and title. Explain All and Any with text and parentheses. Allow sibling groups at one depth. Keep results distinct by item identity. Never inspect private bodies, codes or contents.

**Dependencies.** Use 004 for the active vault and 005 for authorized item summaries. Recompute after a change, on return and on loss of access. The rule creates no data or authority for sharing.

**Before wider use.** Discard an outdated calculation. A deleted collection cannot be replaced by one of the same name. Keep built-ins immutable, prevent smart-to-smart references and reject names reserved by built-in or manual collections.

[Review all 12 combinations](../../../specs/006-mobile-organization-and-search/deferred-future.md) · [Joint decisions](../../../requirements/mobile-deferred-future.md#decisions) · [Source coverage](coverage.md)

The examples refine existing scenarios. They leave the selected clients, acceptance counts and implementation tasks unchanged.

<!-- deferred-future:end -->
