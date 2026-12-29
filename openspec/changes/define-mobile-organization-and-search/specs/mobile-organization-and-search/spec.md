## Purpose

Define how openPass handles collections, codes, history and search on mobile. People reach the same login through lists, shortcuts, collections and search. Duplicating the record would make edits and deletion unreliable.

## ADDED Requirements

### Requirement: P11 Collections

openPass SHALL let an authorized owner create, personalize and manage manual collections in one unlocked vault. A collection SHALL reference existing items by identity. Changing membership SHALL NOT duplicate, delete, share or transfer the items to another vault. Standalone use SHALL require no wallet link.

#### Scenario: P11-01 Create and edit

- **WHEN** the owner chooses New in Collections or Edit for a manual collection
- **THEN** openPass SHALL show the current vault, a name, icon and color controls and a live folder preview. Create SHALL start an empty collection only after confirmation. Save on an edit SHALL preserve its stable identity and all memberships.
- **AND** opening the editor, changing a preview or returning without saving SHALL NOT create or update any collection. Leaving a changed draft SHALL offer Keep editing or Discard changes.

#### Scenario: P11-02 Move selected items

- **WHEN** the owner selects one or more eligible items and reviews a move between writable manual collections in the same vault
- **THEN** openPass SHALL identify the vault, source, destination and exact selection and preview both counts before and after. Only an explicit final Move SHALL remove the selected source memberships and establish the destination memberships once.
- **AND** the operation SHALL preserve item identities, contents, history, tags, favorites, permissions and unrelated memberships. No unselected item SHALL change.

#### Scenario: P11-03 Remove or cancel

- **WHEN** the owner cancels a move or requests deletion of a collection
- **THEN** cancelling SHALL leave memberships unchanged. Before deletion openPass SHALL name the collection, show how many items will become unfiled and how many retain other memberships, and offer Keep collection and Delete collection.
- **AND** confirmation SHALL remove only that collection and its links. All underlying items SHALL remain in the same vault, with no trash or archive action. Cancellation SHALL preserve the collection and all its links.

#### Scenario: P11-04 Open Collections in Personal

- **WHEN** the owner opens Collections from Personal or switches between grid and list
- **THEN** openPass SHALL show the same authorized manual collections, icon, name, color and distinct item count in both layouts. The layout control SHALL change presentation only. Empty collections SHALL remain visible.
- **AND** opening a collection SHALL display the same authorized item identities as the corresponding Personal filter. Opening an item SHALL use its existing details view. Back SHALL restore the originating collection or Personal list and its authorized filters.

#### Scenario: P11-05 Choose a distinct name and appearance

- **WHEN** the owner types a name or chooses a different symbol or swatch
- **THEN** openPass SHALL update the preview and the selected icon and color names in place. A blank, duplicate or reserved name SHALL prevent submission and explain how to correct it.
- **AND** comparison SHALL disregard case and insignificant whitespace within the current vault. Reusing an icon or color SHALL be allowed. Renaming a collection SHALL update references in Personal filters and item editors without breaking the membership links.

#### Scenario: P11-06 File an item for the first time

- **WHEN** the owner opens Unfiled or a new empty collection
- **THEN** Unfiled SHALL contain only eligible items with no manual collection in this vault. A new empty collection SHALL offer Move items here when an eligible source exists, or explain how to add items to the vault first.
- **AND** a confirmed move from Unfiled SHALL add a destination membership and recompute Unfiled. Matching a Smart collection or being a favorite SHALL NOT count as a manual membership.

#### Scenario: P11-07 Choose either end of a move

- **WHEN** the owner starts with Move out, the move icon beside an item or Move here on a destination
- **THEN** openPass SHALL let the owner choose one source and one eligible destination. A row action SHALL preselect only that item. Selection controls SHALL show the count, allow deselection and restrict Select all to the eligible source list.
- **AND** changing source SHALL explain and clear the old selection. Changing destination SHALL keep eligible selections and refresh the review. The source, Smart collections, Unfiled, other vaults and read-only collections SHALL NOT be available as destinations.

#### Scenario: P11-08 Handle overlapping memberships

- **WHEN** a selected item already belongs to the destination
- **THEN** the review SHALL identify the overlap and count that item once at the destination. Confirmation SHALL remove its source link without adding a duplicate or deleting the existing destination link.
- **AND** with two selected source items and one already present in a destination containing only that item, the source count SHALL change from two to zero and the destination count from one to two.

#### Scenario: P11-09 Undo the confirmed move

- **WHEN** a move succeeds and the owner selects Undo on the result
- **THEN** openPass SHALL recheck current access and affected memberships, then restore the exact prior membership sets, including pre-existing destination links. The owner SHALL return to the source with refreshed counts.
- **AND** if the relevant state changed or the owner lost access, Undo SHALL NOT overwrite newer work or report success. It SHALL offer a fresh authorized view where possible.

#### Scenario: P11-10 Keep automatic views separate

- **WHEN** the owner opens Favorites, Secure notes or another Smart collection
- **THEN** openPass SHALL label it as automatic, explain which items appear and omit manual membership, rename and delete controls for built-in views. Rule editing belongs to P12.
- **AND** moving, renaming or deleting a manual collection SHALL NOT change an item's favorite flag or type to alter these views.

#### Scenario: P11-11 Recheck access and interrupted changes

- **WHEN** the source, destination, authorization or item set changes during review, or the response to a submitted change is lost
- **THEN** openPass SHALL prevent a stale or partial move, require fresh review when the selection changes and reconcile uncertain outcomes before retrying or claiming success. Repeated confirmation SHALL NOT repeat the operation.
- **AND** view-only access SHALL offer no mutation controls. Lock, revocation or account change SHALL dismiss private views, clear names, counts, drafts, selections and undo state and ignore late results from the retired context.

#### Scenario: P11-12 Use collections without relying on color

- **WHEN** the owner navigates by touch, keyboard or screen reader on a narrow display or with larger text
- **THEN** openPass SHALL name every icon and swatch, show selection independently of color, allow each move without dragging and announce selection and before-and-after counts. Focus SHALL return to the invoking control or a logical replacement when a sheet closes.
- **AND** item rows SHALL use only authorized summaries. Collection organization SHALL NOT reveal passwords, protected note text or full card numbers. Notifications, logs and receipts outside the unlocked view SHALL omit collection names and item data.

### Requirement: P12 Smart collections

openPass SHALL let an authorized owner save a named rule over eligible items in one unlocked vault. The rule SHALL reference existing item and collection identities and grant no access. It SHALL work in standalone openPass without a wallet link.

#### Scenario: P12-01 Combine filters

- **WHEN** the owner combines filters and switches between All and Any
- **THEN** openPass SHALL apply All as every direct condition or group matching and Any as at least one matching. It SHALL change the visible AND or OR connectors, explanation, distinct count and preview together, retaining each filter.
- **AND** in the Work logins sample, Work AND Login SHALL return the two work logins. Work OR Login SHALL return all five logins plus the studio address, counting each work login once.

#### Scenario: P12-02 Refresh membership

- **WHEN** the owner saves an edited rule or an eligible item, favorite, finding or manual membership changes
- **THEN** openPass SHALL recompute the saved view and its count against the current authorized items. Matching and ceasing to match SHALL leave the underlying items, revisions and manual links untouched.
- **AND** opening a saved result SHALL lead to the existing item. Returning SHALL refresh the view even if that item no longer qualifies. A filter on a renamed manual collection SHALL follow its identity.

#### Scenario: P12-03 Narrow visibility

- **WHEN** an item becomes inaccessible, the vault locks, the account changes or the owner deletes a rule
- **THEN** openPass SHALL remove unavailable results and counts immediately. Losing the vault context SHALL also clear rule names, filter values, drafts, explanations and pending results. Late replies SHALL NOT repopulate the previous context.
- **AND** removing the rule SHALL leave all items intact. Restricted items SHALL contribute no names, choices, counts or hints to any view.

#### Scenario: P12-04 Create a smart collection

- **WHEN** the owner chooses Manage under Smart collections on Screen 15 and taps New
- **THEN** openPass SHALL identify the current vault, start a blank draft with All selected and require a distinct name and at least one complete filter to save. It SHALL reject blank, reserved and conflicting names across manual, built-in and custom collections after normalizing case and whitespace.
- **AND** only an explicit Save SHALL persist the reviewed name and rule. A successful save SHALL open the calculated results and make the rule available in that vault's Smart collections list.

#### Scenario: P12-05 Choose a filter

- **WHEN** the owner adds or edits a condition
- **THEN** openPass SHALL offer applicable operators and authorized values for collection including Unfiled, item type, tag, favorite, security finding, address use, attachment presence and item name. Changing the field SHALL clear incompatible choices. Cancel SHALL leave the prior rule unchanged.
- **AND** an empty text value or equivalent duplicate in the same group SHALL block applying the filter. Name matching SHALL inspect titles only. Filters SHALL NOT inspect secret values, note bodies, file contents or recovery codes.

#### Scenario: P12-06 Group related filters

- **WHEN** the owner chooses Add group, adds the first condition and sets the group's own All or Any control
- **THEN** openPass SHALL treat the group as one child of the outer rule and show its boundaries in the editor and with parentheses in Preview. It SHALL allow sibling groups and one level of grouping. Removing the last child SHALL remove the empty group.
- **AND** Home AND (Billing OR Physical) SHALL include the Home billing and physical addresses, excluding a shipping-only address in Home and the billing and physical studio address outside Home.

#### Scenario: P12-07 Explain each result

- **WHEN** the owner previews the draft and selects a match
- **THEN** openPass SHALL show the effective rule, a count of distinct matching items and only authorized summaries. Selecting a preview row SHALL explain which tests matched and which did not without revealing private fields or opening the item.
- **AND** changing All or Any in Preview SHALL update the same draft. Returning to Filters SHALL preserve the draft, and neither action SHALL save changes.

#### Scenario: P12-08 Distinguish empty and unavailable results

- **WHEN** a complete rule matches no items, a required reference disappears or a criterion cannot be evaluated for an item
- **THEN** openPass SHALL allow saving a valid zero-match rule, show zero and offer to adjust the filters. An empty rule SHALL show no results and disable Save. A missing collection reference SHALL suppress the count and results and require repair or removal before saving, even with Any selected.
- **AND** a missing security assessment or inapplicable address role SHALL satisfy neither a positive nor a negative test for that property. A rule SHALL NOT reference another Smart collection or silently substitute a new folder of the same name.

#### Scenario: P12-09 Edit or duplicate a rule

- **WHEN** the owner edits, duplicates or abandons a custom Smart collection
- **THEN** openPass SHALL stage edits independently of the saved rule. Duplicate SHALL require a distinct name and create a separate rule identity only on Save. Leaving a changed draft SHALL offer Keep editing and Discard changes.
- **AND** editing or duplicating rules SHALL NOT copy, move, share or modify the matched items. Built-in views SHALL remain separate and omit edit and delete actions.

#### Scenario: P12-10 Delete only the rule

- **WHEN** the owner requests deletion of a custom Smart collection
- **THEN** openPass SHALL name the collection, explain that its items stay in the vault and require explicit confirmation. Cancel SHALL preserve the rule and its results. Confirmation SHALL remove only the selected rule.
- **AND** Smart collections SHALL never appear as manual move destinations or accept manual additions and removals.

#### Scenario: P12-11 Protect competing changes

- **WHEN** access is read-only or the saved rule, permission or vault context changes before confirmation
- **THEN** openPass SHALL omit unauthorized actions, recheck write access and the target revision at confirmation and refuse a stale edit or deletion. It SHALL explain the conflict and offer the latest authorized state for review.
- **AND** an interrupted save SHALL reconcile the original operation before retrying. It SHALL NOT silently overwrite a concurrent change or create a second rule.

#### Scenario: P12-12 Make the rule accessible

- **WHEN** a person navigates with touch, large text, a keyboard or a screen reader
- **THEN** openPass SHALL distinguish overall and group matching controls, expose their selected state, label edit and remove actions with the affected filter and announce updated counts and errors without relying on color. Closing an editor SHALL return focus to its control or a logical successor.
- **AND** the summary and reason for a match SHALL remain readable without dragging or hovering. Logs, notifications and external receipts SHALL omit names, queries, filter values, results and counts.

### Requirement: P13 Two-factor setup and fill

openPass SHALL enable a time-based code only for the chosen login after the owner confirms that the service accepted a first code. Setup, verification code fill and recovery code storage SHALL be separate decisions. These actions SHALL work in the standalone vault without linking openWallet. Passkeys SHALL remain in openWallet.

#### Scenario: P13-01 Pair the right account

- **WHEN** the owner scans a supported QR code or enters a setup key from a saved login
- **THEN** openPass SHALL show the service, account, target vault and login, require confirmation that the service accepted a generated code and store the secret only on the selected login.
- **AND** a scan or key entry SHALL stage a candidate without activating it. The owner SHALL review the account and code format before requesting the first code. The time-based code and its setup secret SHALL remain distinct.

#### Scenario: P13-02 Reject incomplete setup

- **WHEN** the QR is invalid, the owner cancels, verification fails or the setup no longer matches the chosen login
- **THEN** openPass SHALL explain how to retry, discard provisional material on exit and leave any existing configuration in place. It SHALL NOT claim that the site enabled two-factor authentication.
- **AND** a rejected first code SHALL allow another attempt with a fresh code while the same authorized setup remains open. A conflicting account SHALL require correction and renewed review before continuing.

#### Scenario: P13-03 Fill a current code

- **WHEN** the owner chooses a code for a matching verified form
- **THEN** openPass SHALL check the target and remaining validity again at fill, refresh an expired code and fill only the requested verification field without submitting.
- **AND** for the proposed six-digit, 30-second profile, the final five seconds SHALL pause Fill and Copy with a visible countdown. At rollover the new code SHALL become available for a fresh action. An earlier tap SHALL NOT automatically release the next code.

#### Scenario: P13-04 Protect recovery codes

- **WHEN** the owner saves a reviewed recovery set
- **THEN** openPass SHALL mask codes, reveal one on request and reduce the remaining count only after explicit use confirmation.
- **AND** recovery codes SHALL stay separate from rotating codes and the openPass Emergency Kit. They SHALL NOT appear as automatic suggestions in a verification code field.

#### Scenario: P13-05 Scan or enter a key

- **WHEN** the owner selects Scan QR code or Enter setup key for an authorized, writable login
- **THEN** openPass SHALL request camera access only for the scan, end camera use after scanning or leaving, and offer manual setup when the camera is unavailable, denied or in use. Manual entry SHALL support setup on the same phone without a screenshot.
- **AND** openPass SHALL validate the input locally, reject unsupported formats without opening arbitrary links and avoid retaining camera images. A setup key SHALL be masked. The owner SHALL explicitly supply any pasted value.

#### Scenario: P13-06 Commit after service acceptance

- **WHEN** the owner confirms that the service accepted the first code
- **THEN** openPass SHALL recheck the same account, writable vault, active login and current revision before saving the encrypted configuration exactly once. Any previous configuration SHALL remain intact until the change succeeds.
- **AND** generating, revealing or copying the first code SHALL NOT count as confirmation. A stale revision, failed save or unknown outcome SHALL prevent a success message. A lost reply SHALL be reconciled before retry. When the site may already have enabled protection, the owner SHALL be told to keep the site session open and retain an independent recovery option.

#### Scenario: P13-07 Return to the saved login

- **WHEN** the owner reopens the original login in an authorized unlocked vault
- **THEN** openPass SHALL show its saved two-factor state, masked code, time remaining and recovery status on the existing login details screen. Reveal SHALL show exactly six digits for the supported profile, including leading zeros, and Hide SHALL mask them again.
- **AND** Copy SHALL take only the current digits after an explicit request, omit display spacing, mask the display and acknowledge without repeating the value. Rollover SHALL refresh the display without copying a second time. Time left SHALL be distinguishable from vault lock and device verification timers.

#### Scenario: P13-08 Bind the code to the login

- **WHEN** a mobile website or Android app asks for a verification code after password entry
- **THEN** openPass SHALL identify the verified destination and matched login before offering Fill code. It SHALL revalidate the approved HTTPS origin and form or approved Android package and signing identity, the selected account, record revision and active request at release.
- **AND** password approval alone SHALL NOT release a code. No match, conflicting accounts, changed destinations, ambiguous fields, a canceled request or withdrawn access SHALL prevent release. A new request SHALL require an explicit choice again.

#### Scenario: P13-09 Leave submission to the owner

- **WHEN** the owner confirms a current code for one compatible field or one unambiguous group of six digit boxes
- **THEN** openPass SHALL fill just the six digits in order, preserve other values, avoid the clipboard and return control to the service. Only the owner SHALL decide whether to submit.
- **AND** expiry after filling SHALL NOT silently change the form, retry sign-in or report success. A replacement SHALL require a fresh request and a new validity check.

#### Scenario: P13-10 Add or defer recovery codes

- **WHEN** setup succeeds and the service issues recovery codes
- **THEN** openPass SHALL offer to add them to this login or defer. Deferral SHALL keep two-factor setup active and show Add codes on that login without claiming recovery readiness.
- **AND** before saving, openPass SHALL show the target and count, support reviewing one masked entry at a time and reject empty or duplicate entries without echoing them. Only explicit confirmation on an authorized current revision SHALL save the encrypted set. Canceling or replacing a draft SHALL preserve any saved set.

#### Scenario: P13-11 Record one use

- **WHEN** the owner reveals or copies a saved recovery code and chooses Mark used
- **THEN** openPass SHALL ask whether the service accepted that specific code. Reveal, copy, dismiss and Keep unused SHALL leave the count unchanged. Confirming SHALL mark only that entry used once and exclude it from future use.
- **AND** the status SHALL describe the vault record and SHALL NOT claim that openPass invalidated anything at the service. An exhausted set SHALL direct the owner to obtain a new set from the service. A stale or repeated confirmation SHALL NOT consume a different code.

#### Scenario: P13-12 Protect private views

- **WHEN** the owner uses assistive technology, backgrounds the view, loses access or locks the vault during setup, fill or recovery
- **THEN** openPass SHALL provide labeled actions, a text equivalent for expiry and non-secret status announcements without reading every timer tick. Only deliberate reveal SHALL expose the selected digits to the owner. Hidden values SHALL remain absent from accessible names, notices, receipts and telemetry.
- **AND** backgrounding SHALL hide revealed content. Lock, sign-out or permission loss SHALL clear protected views, pending confirmations and uncommitted secrets. Late callbacks SHALL have no effect. Resuming SHALL require a fresh authorized view without replaying a fill or write.

### Requirement: P14 Two-factor codes

openPass SHALL offer a single searchable list of current two-factor codes for eligible logins in unlocked vaults. Every view, reveal and copy depends on the current account, vault access and saved login.

#### Scenario: P14-01 Open codes from Quick access

- **WHEN** the owner taps Two-factor codes on the existing Quick access home
- **THEN** openPass SHALL open All unlocked vaults with codes masked and identify the service, account, vault and time remaining for each result.
- **AND** the shortcut shows only an eligible count. Include confirmed time-based codes and exclude locked or unauthorized vaults, unfinished setups, archived or trashed logins and recovery codes.

#### Scenario: P14-02 Search and copy

- **WHEN** the owner searches by part of a service or account and taps Copy on a masked or revealed result
- **THEN** openPass SHALL recheck access, the selected login and the current interval before copying just its current digits, preserving leading zeros and omitting visual spaces.
- **AND** hide any revealed value and briefly show Copied on the selected row only after success. Keep the code out of the message.

#### Scenario: P14-03 Lose visibility

- **WHEN** a contributing vault locks or access to a login, vault or code is withdrawn
- **THEN** openPass SHALL immediately remove affected rows, identifiers, counts, filter choices and feedback, cancel pending copies and ignore stale results.
- **AND** in All unlocked vaults, rerun the same query over remaining eligible logins. If the last vault locks, clear the query and scope and return to a protected view without counts or login details.

#### Scenario: P14-04 Filter by one vault

- **WHEN** the owner selects one unlocked vault and that vault subsequently locks or becomes inaccessible
- **THEN** openPass SHALL clear the narrowed results and query and explain that the selected vault is unavailable.
- **AND** require an explicit choice to show results from other unlocked vaults. Never widen a narrowed search silently.

#### Scenario: P14-05 Distinguish accounts

- **WHEN** two authorized logins match the same service or have identical display names
- **THEN** openPass SHALL keep each login separate and label each action by account and source vault.
- **AND** bind actions to the selected vault and login identity. If the record changes before completion, discard the action and require a fresh selection.

#### Scenario: P14-06 Reveal one code

- **WHEN** the owner chooses Show code on an eligible login
- **THEN** openPass SHALL display only that code, hide any earlier reveal and allow immediate hiding.
- **AND** mask the value within 20 seconds or sooner on a search or scope change, copy, departure, backgrounding or access loss. A new code interval does not extend the reveal.

#### Scenario: P14-07 Handle rollover

- **WHEN** a six-digit code reaches the last five seconds of the 30-second example interval
- **THEN** openPass SHALL display a text countdown, pause Copy for that row and explain the wait.
- **AND** at rollover, retire the old value, refresh any still-authorized reveal for its remaining time and enable an eligible new copy. Never queue a tap or replace clipboard contents automatically.

#### Scenario: P14-08 Respect clipboard policy

- **WHEN** the platform or policy blocks copying, a write fails or an owned copy reaches its clearing deadline
- **THEN** openPass SHALL explain any copy failure without announcing success and keep separately permitted viewing available.
- **AND** follow the saved login clipboard rule. Clear only an unchanged copy owned by openPass when supported. Never erase a later copy or promise clearing the platform cannot confirm.

#### Scenario: P14-09 Keep search private

- **WHEN** the owner types a query, changes it or leaves Two-factor codes
- **THEN** openPass SHALL match locally on service and account text within the chosen scope, ignoring case and surrounding whitespace. Exclude code values, setup keys, recovery codes and unrelated fields from matching.
- **AND** discard the query on exit. Keep queries and secret values out of search history, diagnostics, persistent view state and notifications.

#### Scenario: P14-10 Distinguish empty states

- **WHEN** no results can be shown
- **THEN** openPass SHALL distinguish no matching results, an unlocked scope with no eligible codes, a closed selection and all vaults locked.
- **AND** allow clearing the search or explicitly expanding a narrow search while keeping its query. Do not infer or disclose what a locked vault contains.

#### Scenario: P14-11 Return after lock

- **WHEN** the owner unlocks one vault after all vaults locked or returns to Quick access
- **THEN** openPass SHALL recompute eligible counts and results from current access. Start a reopened list masked with no previous search, pending copy or reveal.
- **AND** leave all other locked vaults closed and require the ordinary vault unlock flow. Device verification alone cannot open a vault.

#### Scenario: P14-12 Support assistive technology

- **WHEN** the owner uses a screen reader, large text or keyboard navigation
- **THEN** openPass SHALL give the scope, Show, Hide and Copy controls meaningful names and identify their associated service, account and vault without speaking masked digits.
- **AND** expose time remaining on demand without announcing every tick. Announce status changes without secrets, describe the waiting state in text and restore focus when a sheet closes or a result disappears.

### Requirement: P15 History, archive and trash

openPass SHALL separate revision restoration, archival, trash and irreversible deletion.

#### Scenario: P15-01 Compare and restore

- **WHEN** an authorized owner compares two versions and confirms restoration
- **THEN** openPass SHALL mask both passwords until individually revealed, show changed fields and create a new current revision without rewriting history. A changed head requires a new comparison.

#### Scenario: P15-02 Archive and unarchive

- **WHEN** the owner archives an active item and returns to Quick access
- **THEN** openPass SHALL hide it from normal search, favorites and fill, allow access through Archive and restore the same item on unarchive.

#### Scenario: P15-03 Recover from trash

- **WHEN** an item enters Trash and is restored within the displayed retention window
- **THEN** openPass SHALL exclude it from fill and ordinary results while trashed and return it only to an authorized destination after review.

#### Scenario: P15-04 Confirm permanent deletion

- **WHEN** the owner selects permanent deletion
- **THEN** openPass SHALL identify the item and irreversible scope, require explicit confirmation and show a redacted receipt only after success. Cancel preserves the item and retained backups are described separately.

#### Scenario: P15-05 Inspect the selected revision

- **WHEN** a person opens history and compares two revisions
- **THEN** openPass SHALL identify the item, vault, revision times and permitted changed fields. Mask both values independently and clear reveals on lock, exit or withdrawal of access. Browsing cannot overwrite the current item.

#### Scenario: P15-06 Restore without rewriting history

- **WHEN** an authorized editor confirms a prior version
- **THEN** openPass SHALL preview the selected differences and require the reviewed current revision. On conflict show the newer head and require another decision. Record one new revision on success and retain earlier attribution.
- **AND** A restore SHALL apply current field permissions and storage restrictions, including P08-13. It SHALL block a disallowed revision without exposing its restricted values or rewriting history.

#### Scenario: P15-07 Move an item into or out of Archive

- **WHEN** the owner changes archive status
- **THEN** openPass SHALL explain the effect on shortcuts and fill, update every eligible view of the same item and keep history available to authorized readers. Unarchive restores ordinary eligibility under current policy.

#### Scenario: P15-08 Recover a trashed item

- **WHEN** the owner chooses Restore from Trash
- **THEN** openPass SHALL identify the original vault and permitted destination, remaining retention where known and any conflict. Block a lost grant, expired record or changed destination without silently making a Personal copy.

#### Scenario: P15-09 Verify permanent removal

- **WHEN** the owner confirms permanent deletion and the reply is lost
- **THEN** openPass SHALL keep the operation unresolved until the original decision is checked. Report denial or retention restrictions explicitly. On success show a redacted receipt and explain separately retained backups without offering undo.
- **AND** The client SHALL announce the pending or final disposition in text and restore focus to the surviving item or list without reading a deleted value.

#### Scenario: P15-10 Clear stale shortcuts

- **WHEN** the owner returns to Quick access after a lifecycle change
- **THEN** openPass SHALL reuse P03.1, refresh eligibility in favorites, recents, search and fill and remove unavailable previews. Returning cannot reopen a deleted item or repeat a restoration.

### Requirement: P16 Search and shortcuts

openPass SHALL use one navigation model for global search, favorites, recent items and quick actions.

#### Scenario: P16-01 Choose scope

- **WHEN** the owner enters search from a vault or the directory
- **THEN** openPass SHALL label the scope, offer all unlocked vaults, apply the selected item types and preserve the query and filters only while the context remains authorized.

#### Scenario: P16-02 Act on a result

- **WHEN** the owner favorites an item or opens a recent item shortcut
- **THEN** openPass SHALL resolve the existing record in its source vault, show only permitted actions and update recents only after an intentional open.

#### Scenario: P16-03 Handle no matches

- **WHEN** filters exclude every accessible result or a contributing vault locks
- **THEN** openPass SHALL distinguish no matches from locked scope, offer reset or deliberate unlock and disclose no private titles, counts or snippets from a locked vault.

#### Scenario: P16-04 Name the searchable scope

- **WHEN** the owner opens Search from P03.1
- **THEN** openPass SHALL show the current source and offer eligible unlocked vaults explicitly. Group same-named results by vault. Keep secrets, clipboard contents and hidden vaults out of suggestions and recent query text.

#### Scenario: P16-05 Combine type and scope filters

- **WHEN** the owner narrows item types or clears filters
- **THEN** openPass SHALL show applied filters, refresh counts within current authorization and offer a visible reset. Clearing filters cannot silently unlock or add another vault.

#### Scenario: P16-06 Distinguish favorites from recents

- **WHEN** the owner pins, unpins or browses a result
- **THEN** openPass SHALL update the chosen record across favorites without copying it. Change recency only on intentional open. Remove archived, trashed or newly restricted results from both lists.

#### Scenario: P16-07 Run an eligible shortcut

- **WHEN** a quick action is selected for a result
- **THEN** openPass SHALL recheck the source item and role before showing or invoking it. Use the existing reveal, copy, fill or edit controls. Dismissal or a changed role cancels the action.
- **AND** A late result after the source locks SHALL leave shortcuts and protected previews hidden.

#### Scenario: P16-08 Resolve a locked source

- **WHEN** the owner chooses a locked vault or switches through My vaults
- **THEN** openPass SHALL reuse P02.1 and the chosen vault’s unlock flow. Hide protected results until success. Cancel returns without switching, and loss of prior authorization clears query context and previews.

#### Scenario: P16-09 Explain no matches

- **WHEN** a query returns no usable rows
- **THEN** openPass SHALL distinguish an empty authorized scope, no matches and unavailable sources. Offer filter reset or deliberate unlock without revealing hidden names, matching counts or snippets.
