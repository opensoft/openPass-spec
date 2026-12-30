## Context

Opening a saved item, using it on a site and saving an edit have different disclosure risks. Keep each action tied to the selected vault, item revision and destination. This proposal covers 7 workflows and 11 source previews. The [index](coverage.md) preserves the original labels and destinations. [Human password vault](../expand-openpass-password-manager/specs/human-password-vault/spec.md) supplies the existing constraints.

## Goals / Non-Goals

Give each mobile decision an entry, a visible result and a safe way back. Preserve the release boundaries in the catalog. This proposal does not activate a platform feature, issue a credential, expand a role or change a stored record.

## Decisions

Use Full details as the default. The quick sheet offers shortcuts to the same actions. Confirm a proposed write once with its destination visible. Never auto-submit a filled form. Preserve standalone use without a linked wallet. openWallet retains passkey custody.

### Paths under review

| Start | Decisions and outcomes in the [acceptance scenarios](specs/mobile-vault-items/spec.md) | Original release guidance |
| --- | --- | --- |
| [P04 Saved login](coverage.md#p04) | Read a login · Reveal or copy privately · Edit the saved version | Use Full details for the item. Treat Quick sheet as a shortcut to it. |
| [P05 New login and generator](coverage.md#p05) | Generate to fit a site · Save one login · Leave without a write | Generate a password and save it once. Keep the generator available in Edit. |
| [P06 Login autofill](coverage.md#p06) | Choose a matching login · Confirm once · Invalidate the request | See [Screen 19](#screen-19-login-autofill) for destination checks, account selection, fingerprint confirmation and distinct save and update decisions. |
| [P07 Secure notes](coverage.md#p07) | Create and read a note · Revise a note · Interrupt a file change | See [Screen 14](#screen-14-secure-notes) for protected fields, private previews and revision handling. |
| [P08 Payment cards](coverage.md#p08) | Save a card · Reveal copy and edit · Reject unsafe storage | See [Screen 13](#screen-13-payment-cards) for billing, masking, single-field copy and protected edits. |
| [P09 Identity and addresses](coverage.md#p09) | Link addresses · Change a shared address · Handle missing data | See [Screen 17](#screen-17-identity-and-addresses) for profile details, address links and shared edits. Keep verified credentials in openWallet. |
| [P10 Checkout autofill](coverage.md#p10) | Review and fill · Stop on destination changes | See [Screen 18](#screen-18-checkout-autofill) for source selection, omissions and approval. |

### Navigation and return

From Quick access, choosing a row opens Full details. Choose Edit to reuse the new-login editor and its generator. Save returns to the same item. The plus menu creates an item in the named vault. A website or app starts a separate picker that returns only the requested fields to that caller. Checkout composes address and card choices in one review.

On return, recheck the account, authority and current record before displaying protected details. An interruption never advances a decision.

- Related paths include [P03 Vault contents](../define-mobile-onboarding/coverage.md#p03), [P11 Collections](../define-mobile-organization-and-search/coverage.md#p11), [P13 Two-factor setup and fill](../define-mobile-organization-and-search/coverage.md#p13), [P15 History, archive and trash](../define-mobile-organization-and-search/coverage.md#p15), [X01 Passkey sign-in](../define-mobile-wallet-handoffs/coverage.md#x01).

### Screen 11 saved login

[Screen 11 previews](../../../requirements/mobile-design-catalog.md#11-saved-login) · [P04 acceptance](specs/mobile-vault-items/spec.md#requirement-p04-saved-login) · [Original preview IDs](coverage.md#p04)

**Entry and return.** The owner taps a login on Screen 10. Open Full details, keeping the source vault, selected item and list context. Back returns to the same authorized list. The optional quick sheet is a shortcut to these details. The phone shield still controls device verification, and the open shackle locks Personal.

| Owner action | Visible response | What changes |
| --- | --- | --- |
| Reveal or Hide | The password replaces the mask and the eye changes to Hide. A short countdown appears. | Only visibility changes. The draft eye follows the same rule. |
| Copy password | The password stays hidden or becomes hidden. The button shows Copied and the field shows the supported clearing interval. | Only the chosen value goes to the clipboard. The username has a separate labeled copy icon. |
| Edit | Cancel and Save stay at the top. Show the username, password, website and notes in one editor. | No revision changes until a valid, deliberate Save. |
| Generate password | Open the [Screen 12 generator](#screen-12-new-login). After Use, show Generated · Unsaved, the masked entry and Undo. | Only the password draft changes. |
| Save | A successful return shows masked details, a confirmation and updated history. | Save once to the reviewed revision. The owner changes their password at the website separately. |
| Cancel or Back | Offer Keep editing or Discard changes when dirty. | Neither option writes a revision. Lock clears the draft even while the sheet is displayed. |
| Newer revision | Show This login changed with the saved version and private draft identified separately. | Preserve the newer version. Keeping a draft grants no permission to overwrite it. |

**Independent timers.** Propose a 20-second reveal and a 30-second interval for clearing an unchanged clipboard entry on supported platforms. A shorter policy limit wins. Neither action renews device verification. The three-minute verification ring, silent 15-second checks and five-minute vault inactivity lock keep their existing purposes. Timer ticks do not count as activity.

**Review boundary.** The preview only simulates the clipboard, save, conflict and website transitions with fictional data. A preview lock resets the sample. Product lock must preserve the confirmed vault revision and clear private drafts. The Screen 11 design review selected these controls and intervals. Verify platform clipboard guarantees before implementation. No passkey material enters these fields.

### Screen 12 new login

[Screen 12 previews](../../../requirements/mobile-design-catalog.md#12-new-login) · [P05 acceptance](specs/mobile-vault-items/spec.md#requirement-p05-new-login-and-generator) · [Original preview ID](coverage.md#p05)

**Navigation.** From Screen 10, choose **+ → Login**. Keep Personal visible below the editable title. The star changes the favorite choice for this draft. Website and account identify the login. Group the password, eye and generator together, followed by optional collection and notes. The owner can type a password and skip generation entirely.

**Screen 12 design approved.** The generator interactions and defaults are selected for the design. Product and security acceptance remain open.

**One generator for two editors.** A bottom sheet keeps the login underneath. A new item returns to Screen 12. Editing a saved login returns to the Screen 11 editor with its original revision. The proposed starting values follow the earlier mobile generator concept. Site or organization restrictions may narrow the available choices.

| Mode | Starting choice | Controls |
| --- | --- | --- |
| Random | 20 characters | 8–64 characters. Choose uppercase, lowercase, digits and symbols independently. Keep at least one class. Avoid look-alikes starts on. |
| Passphrase | Four words joined by hyphens | 3–8 words. Choose the separator. Capitalize each word and Add a number start on. |
| PIN | Six digits | 4–12 digits. Keep leading zeros. Reserve this for numeric credentials. |

**Three separate decisions.** Regenerate changes the sample. Use inserts a masked value and offers Undo. Save writes the reviewed login once. This keeps inspecting a possible password independent of changing the draft or creating a vault record. Copying a candidate never performs either operation.

| Event | Expected return |
| --- | --- |
| Close or Back in the generator | Same editor, unchanged prior password, no write. |
| Cancel a changed draft | Keep editing or discard and return to the source. |
| Save accepted | Screen 11 for the newly created login, password masked and destination confirmed. |
| Possible duplicate | Keep the draft or discard it and inspect the existing login. Editing the existing record is a separate action. |
| Write outcome unknown | Reconcile the original save before retrying. Never count an unconfirmed operation as a success. |
| Vault locks or access ends | Close the generator and editor, clear unsaved values and preserve confirmed items. |

**Privacy and review.** Apply the [Screen 11 reveal and copy rules](#screen-11-saved-login), including the 20-second reveal limit and conditional 30-second clipboard clearing. Generated samples are fictional, with optional colors for numbers and symbols. The interactive design simulates copy and save, resets on lock and provides no production password generation or strength assurance. The real client must use an approved local generator and never send candidates to the site during setup.

### Screen 13 payment cards

[Screen 13 previews](../../../requirements/mobile-design-catalog.md#13-payment-cards) · [P08 acceptance](specs/mobile-vault-items/spec.md#requirement-p08-payment-cards) · [Original preview ID](coverage.md#p08)

**Screen 13 design approved.** Keep separate field actions, scoped billing choices and masked card details. The initial storage profile is approved in [W2-13](#w2-13-card-storage-and-checkout). Product acceptance remains separate.

**One record, two entry points.** From Personal, choose **+ → Payment card** to create or select a saved card to see its details. **Add card** on the detail toolbar starts another blank card in the same vault. The review example prepopulates a fictional travel card so the owner can try Save immediately. A real new draft starts empty. The original P08.1 release suggestion remains Beta.

| Action | What the owner sees | What changes |
| --- | --- | --- |
| View a card | A recognizable card face with its name, brand, favorite star and last four digits. Name on card, expiration, optional security code and billing address follow. | The vault stays selected. Both protected fields start hidden. |
| Reveal or hide | A labeled action on the card face and a separate eye for the security code. Hide and a countdown appear for the revealed field. | Reveal one value for up to 20 seconds. Remask before revealing another, copying, opening a sheet or leaving. |
| Copy | Copy number on the face and a field-specific copy icon on each eligible row. Feedback names the field. | Follow [the clipboard rule](specs/mobile-vault-items/spec.md#scenario-p04-05-respect-clipboard-ownership). Clear only the unchanged copy, where supported, within 30 seconds or on lock. |
| Add or edit | One editor names the vault. The number and code stay masked. Give inline corrections and show when policy blocks a field. | Save creates a new item or updates the selected revision. Discard leaves both card and address unchanged. |
| Choose billing | Show the current address, saved choices, No billing address and Add address for this card. | Stage one link, one card-only address or no address. Only Save commits that choice. |
| Review exceptions | Identify an existing match by name and last four digits. Explain a newer revision, a missing address or an unconfirmed save. | No automatic overwrite, address substitution or duplicate submission. Recheck access and the outcome before continuing. |

**Address ownership.** Link only an available address in this vault. The card editor may change its link or maintain a private address. [Screen 17](#screen-17-identity-and-addresses) covers editing a shared address and reviewing the affected roles. Selecting a billing address here leaves physical and shipping roles alone. [P10](coverage.md#p10) requires separate consent to fill a checkout.

**Scope for review.** The optional code controls illustrate a policy that explicitly permits them. The approved initial profile below omits those controls. Restricted storage removes those actions and explains why. The mockup uses fictional values, simulates copy and save, and resets on lock. No payment integration, storage approval or platform qualification is implied.

### Screen 14 secure notes

[Screen 14 previews](../../../requirements/mobile-design-catalog.md#14-secure-notes) · [P07 acceptance](specs/mobile-vault-items/spec.md#requirement-p07-secure-notes) · [Original preview ID](coverage.md#p07)

**Screen 14 design approved.** Keep the scoped copy actions and the single-attachment flow. Product qualification remains open.

**Separate the instructions from the secrets.** The sample cabin note has an arrival time, a gate code and a Wi-Fi password. Copy text takes just the instructions. Each protected field has its own eye and copy control. A file needs a separate tap. Use the existing Personal toolbar, favorite star, vault lock and history shortcut.

| Action | What the owner sees | What changes |
| --- | --- | --- |
| Add note | Personal → + → Secure note or Add note from details. The title and body start blank. | Save requires a title and some content. A file or protected field alone counts as content. |
| Hide note text on open | On by default for new notes. The title, labels and file name stay visible in unlocked details. | Save stores this display choice. Turning it off leaves each protected field masked. |
| Protect selection | Select a short value in the body, give it a label and review the masked value. Add protected text also works without a selection. | Use moves that exact selection into a separate draft field. Closing the sheet cancels the move. Save commits it. Earlier versions can retain the old text. |
| Reveal and copy | Show one hidden value for up to 20 seconds. Offer Copy selection within the body and a separate copy control beside each protected field. | Apply the [conditional clipboard rule](specs/mobile-vault-items/spec.md#scenario-p04-05-respect-clipboard-ownership) with a 30-second ceiling. Neither reveal nor copy saves the note. |
| Attach or replace | The editor lists the pending file with its size. Review the old and new file before a replacement or removal. | Undo restores the draft’s original attachment. Only the final confirmation saves the complete revision. |
| Preview a file | Open a verified preview inside the vault. Save a copy outside openPass explains the effect of exporting. | Returning from preview creates no copy. A separately exported file can outlive a vault lock. |
| Edit or cancel | Show concealed fields and unchanged attachments. Explain a failed save or version conflict. | Keep editing or discard changes. Reconcile an uncertain result before retrying. |

**File limits.** Follow [V06 standalone attachment evidence](../expand-openpass-password-manager/parity-checklist.md#standalone-document-and-attachment-evidence). The current profile supports one attachment per version, up to 1 MiB, with a 16 MiB retained ciphertext quota. History and trash can still consume space. Keep multiple attachments per version and larger files for later qualification. [P15](../define-mobile-organization-and-search/coverage.md#p15) owns history and deletion.

**Review scope.** Screen 14 keeps P07.1 in Beta and proposes field-level protection alongside whole-body hiding. This review uses fictional text and a simulated picker, preview, clipboard, export and save. The secure-note design adds no platform or security qualification evidence.

### Screen 17 identity and addresses

[Screen 17 previews](../../../requirements/mobile-design-catalog.md#17-identity-and-addresses) · [P09 acceptance](specs/mobile-vault-items/spec.md#requirement-p09-identity-and-addresses) · [Original preview ID](coverage.md#p09)

**Screen 17 design approved.** Keep independent role links, reuse and shared address review. Product qualification remains separate.

**One profile with three optional roles.** From [Personal](../../../requirements/mobile-design-catalog.md#10-personal-vault-contents), open Identities or use **+ → Identity**. An existing profile offers **Add identity** for a fresh draft in the same vault. The review opens on fictional Alex Morgan. The name and initials describe this item. The account avatar and verification shield belong to the signed-in account and phone. Device verification makes no claim about this identity.

| Decision | What the owner sees | What changes |
| --- | --- | --- |
| Add or edit | Name, email, phone, favorite, collections and **Add field**. Middle name, date of birth, company and job title are optional. | Require at least a first or last name. Keep address roles optional. Save returns to Full details. |
| View | A profile header, individual contact actions and three labeled rows. The house marks Physical, card marks Billing and parcel marks Shipping. | Tap a row for the full address and the roles using it. Count distinct available addresses, even if several roles share one. |
| Change link | Current choice, other saved addresses in Personal, **New address** and **Unlink**. Billing and Shipping offer **Same as physical** when applicable. | Stage one link in the identity draft. Unlink keeps the address record. Save commits the reviewed links. |
| Reuse | **Use one for all** previews the address and lists all three roles. | **Link all three** stages one reference per role to the same address. Allow a different choice for any role before Save. |
| Create an address | Label, street, unit, city, region, postal code and country. | Stage a new address for the intended role. Discard drops provisional data. Save retains each referenced address once. |
| Edit the record | **Edit address** shows affected uses, an option for this role alone and a choice to update all linked uses. | Review the revised address and its scope before the separate address confirmation. Refresh affected views on return. |

**How shared addresses behave.** Alex uses Home for Physical and Shipping and Mailbox for Billing. Those three links resolve to two addresses. The Visa Platinum from [Screen 13](#screen-13-payment-cards) independently uses Home for billing. If Alex chooses a different physical address, Shipping keeps its existing Home link and the “Same as physical” label disappears. Editing the contents of Home instead requires an explicit choice. **Only shipping** creates a separate record and relinks just Shipping. **All 3 linked uses** updates the original for both roles and the Visa. A private card address stays on the card.

**Safety and scope.** A missing link prompts repair or unlinking. Do not display a cached street or choose a fallback. Block a shared update if its affected uses cannot be reviewed safely. Identity edits leave the openPass account and verified openWallet credentials unchanged. A [Smart collection](../define-mobile-organization-and-search/design.md#screen-16-smart-collections) can use address roles and counts an address once. [Checkout](coverage.md#p10) requires its own field review for the specific destination.

**Review scope.** Fifteen states expand P09.1, which retains the Beta label. The preview uses fictional data and simulated copy and save actions. It resets on lock. Real persistence, accessibility, clipboard behavior and device testing remain separate.

### Screen 18 checkout autofill

[Screen 18 previews](../../../requirements/mobile-design-catalog.md#18-checkout-autofill) · [P10 acceptance](specs/mobile-vault-items/spec.md#requirement-p10-checkout-autofill) · [Original preview ID](coverage.md#p10)

**Screen 18 design approved.** Retain the separate shipping and billing choices, field review, manual card security code entry and explicit approval for one fill. Platform acceptance remains separate.

**One review at the merchant.** A checkout invokes openPass over the requesting page. Show the actual destination and the source vault together. The owner can close the sheet without filling. The openPass review, local confirmation and merchant order review are separate decisions. The sample merchant and all records are fictional.

| Choice | Suggested source | Effect of a change |
| --- | --- | --- |
| Identity | An eligible [saved profile](#screen-17-identity-and-addresses) in Personal. | Refresh dependent suggestions and discard the previous profile's choices. Riley has contact fields only. Never mix in the previous person's addresses or card. |
| Shipping address | The selected profile's Shipping link. | Choose a saved address for this checkout or leave it blank. An independent billing selection stays put. |
| Credit card | A permitted [payment card](#screen-13-payment-cards) associated with the selected profile in the sample. | Show brand and last four, expiration and the proposed billing address. Changing cards proposes the new card's billing link. Skipping payment drops billing derived solely from that card. |
| Billing address | The card's linked address, labeled **From card**. | Offer the profile's billing address, other eligible saved addresses, **Same as shipping** or **Leave blank**. Keep card-only addresses private to their card. |

**Equal values can have independent sources.** Alex Morgan ships to Home. Alex's profile bills to Mailbox. Visa Platinum ending in 4821 uses Home for its own billing. The review initially shows 18 Juniper Lane twice, with separate source labels. Changing shipping to Studio leaves Visa billing at Home. Selecting Travel card ending in 7314 suggests Mailbox and leaves shipping alone.

**Same as shipping is an explicit choice.** Within this checkout only, that choice follows shipping changes. Studio can serve both roles. In this example the parcel locker is shipping-only. If selected while billing follows shipping, clear billing and offer another choice. Neither action changes a saved link. The fixture illustrates eligibility for this form and establishes no universal postal rule.

**Review only what goes to the form.** The example lists 16 compatible fields. Name and email are selected, and phone starts off. Each address has five fields. The card contributes number, name and expiration. The owner can omit any field or group. **Done** updates the summary. The masked card row explains when the full number will fill. Enter a security code separately if requested. No physical address, date of birth, company or other profile field is added just because it exists.

**Confirm the destination.** **Verify & fill** requests confirmation for this selection. The review simulates fingerprint and standalone passphrase confirmation without collecting either. Cancel returns to the current review while it remains valid. A changed form, stale record or loss of vault access requires a new review. The merchant receives approved fields only after confirmation and revalidation. A payment processor receiving fields separately needs its own visible recipient identification.

**Return to checkout.** Show the fill result and leave the order unsubmitted. When supported, clearing a fill affects unchanged fields from the most recent fill. It cannot retract values already received by the merchant. The sample order button stays disabled.

**Review scope.** Eighteen states refine P10.1 within its existing Beta label. Browser and native integration, payment policy and physical-device acceptance remain separate.

### Screen 19 login autofill

[Screen 19 previews](../../../requirements/mobile-design-catalog.md#19-login-autofill) · [P06 acceptance](specs/mobile-vault-items/spec.md#requirement-p06-login-autofill) · [Original preview IDs](coverage.md#p06)

**Screen 19 design approved.** Preserve the shared picker, separate website and app checks, explicit confirmation and distinct save and update decisions. A later [two-factor challenge](../define-mobile-organization-and-search/design.md#screen-20-two-factor-authentication) needs its own fill decision.

**One chooser, two ways to establish the destination.** The bottom sheet keeps the source vault, destination and selected account visible. The fictional Fieldtrail site and Android app have separate approved bindings in this example. Opening the destination row explains the source of the match.

| Entry | Required evidence | What the owner sees |
| --- | --- | --- |
| Website · P06.1 | Browser-supplied approved HTTPS origin including port and one supported top-level sign-in form. | Domain, expandable full origin and eligible accounts. A lookalike host or changed form cannot inherit the decision. |
| Android app · P06.2 | System-provided package and current signer match the approved native app. | App name, verified app label and expandable package details. A failed match hides all accounts. |
| Save login · P06.3 | Authorized manual entry for an account with no matching saved record. | Destination, username, masked password, target vault and **Save login** or **Not now**. |
| Update password · P06.4 | Authorized changed password for a particular account and current record. | Named target and vault, masked replacement and **Update password** or **Not now**. Two matches require a choice first. |

**Pick once, confirm once.** The sample Personal vault contains Personal, Work and Trail club logins. A star marks a favorite without selecting it. Tapping Work goes directly to confirmation with its username and the destination. An authorized fingerprint confirms this fill. A permitted vault passphrase is an alternative. Cancel returns to the choices while the request remains valid. Success fills the compatible fields and returns to the website or app. The owner still taps **Sign in**.

**Separate manual entry from autofill.** With no matches, offer **Use another login** at a verified destination. The sample chooser for a new account or changed password is a design aid standing in for manual typing. The product returns control to the original sign-in form. Capture requires an authorized request for that form. An unchanged fill creates no save prompt. No screen requests real credentials in the preview.

**Write only after review.** A new login starts at revision 1. The Work example changes from revision 1 to 2. A second login with the same username requires an explicit choice using the title and collection. Let the owner change that choice before the one write action. **Not now** leaves the vault alone. The [saved login](#screen-11-saved-login) owns item details and history. The [new login editor](#screen-12-new-login) owns manual creation and generation. Neither needs to open for a routine capture.

**Stop and restart safely.** A destination change, stale item, withdrawn permission, timeout or vault lock retires the pending decision. Explain the reason. Offer a fresh request on the same page when eligible. Never reuse a prior fingerprint result. If a write was sent and its reply was lost, reconcile that write before offering a retry.

**Scope.** Eighteen review states refine the four original MVP entries. This proposes a vault-backed provider. The [existing imported Android transfer](../expand-openpass-password-manager/specs/human-password-vault/spec.md#scenario-fill-an-imported-openpass-password-in-an-android-app) retains its own passphrase and eligibility checks. The sample fingerprint path grants no exception to that flow. Native capture support, platform qualification and actual authentication remain separate. Passwords work standalone. Passkeys stay in openWallet.

### Shared interaction rules

- Use the existing destination for a reused screen. Keep the calling workflow and back destination. Returning must not repeat a decision or count as consent.
- Keep controls and explanations readable with larger text and a screen reader. Give every icon a name and every color state a text equivalent. Restore focus after a sheet closes.
- Until submission, Back or Cancel leaves confirmed state unchanged. After a lost response, look up the decision before retrying. Show unresolved work separately from success.
- On lock or identity change, dismiss protected views, clear sensitive drafts and ignore late results for the retired context. Keep receipts and notifications free of secrets.

### W2-13 Card storage and checkout

**Design approved in [wave two](../../../requirements/mobile-design-catalog.md#dependencies-for-wave-two).** Do not save card security codes in the initial mobile profile. Permit card details only in an authorized vault with an explicit storage policy.

Screen 13 should show card name, cardholder, number, expiry and optional billing address where permitted. Keep numbers masked except on deliberate reveal. Hide the code controls shown in the earlier optional variant. Never redirect codes to notes, backup, import or history. If an older record contains a restricted field, block disclosure, copying and propagation. Explain any separately authorized cleanup without silently rewriting the saved card. Screen 18 keeps manual code entry at the merchant.

**Before qualification.** Obtain an applicable field policy for each vault, including import, offline copies, history, restore and export. If storing full numbers is unavailable, explain the restriction before entry and leave manual merchant entry available. Future optional controls require a new policy decision.

[P08-12 Apply the restricted card profile](specs/mobile-vault-items/spec.md#scenario-p08-12-apply-the-restricted-card-profile) · [P08-13 Protect a preexisting restricted field](specs/mobile-vault-items/spec.md#scenario-p08-13-protect-a-preexisting-restricted-field) · [P10-13 Keep checkout independent](specs/mobile-vault-items/spec.md#scenario-p10-13-keep-checkout-independent)

## Risks / Trade-offs

An extra review step costs time at checkout. Preserve the selection while the destination is unchanged and clear it when the page changes.

A separate screen for every entry route would duplicate policy and allow conflicting decisions. The [coverage table](coverage.md) instead keeps route-specific checks alongside the common destination. When only part of a path is available, hide unsupported actions or explain the required capability without implying completion.

## Review before adoption

[Approved Speckit handoff](../../../specs/005-mobile-vault-items/spec.md) · [Dependency order](../../../requirements/mobile-speckit-handoff.md#order) · [Handoff decision](tasks.md#speckit-handoff)

**openPass · P04–P10 · 83 scenarios · Formally adopted by Brett on 2026-12-28 without exclusions**

The [human vault](../expand-openpass-password-manager/specs/human-password-vault/spec.md#requirement-human-capture-autofill-and-device-continuity) controls item revisions and permissions. The [Chromium contract](../../specs/chromium-vault-interaction/spec.md) remains specific to that client. X01 owns the optional handoff. P36 cannot bypass card restrictions.

Open [P04–P10 in the adoption record](../../../requirements/mobile-spec-adoption.md#p04-p10) for the approved scope and decision. Each row applies to the full linked range. The last column gives an example of evidence to collect later.

| Workflow | Adopted rule | Future check |
| --- | --- | --- |
| [P04 Saved login](coverage.md#p04) · [P04-01…P04-10](specs/mobile-vault-items/spec.md#requirement-p04-saved-login) | A login opens masked. Field disclosure and edits require their own permission against the same item revision. Wallet availability is optional. | Expire a reveal, change clipboard ownership and conflict a save. Verify that a stale response can neither expose a field nor overwrite a newer revision. |
| [P05 New login and generator](coverage.md#p05) · [P05-01…P05-11](specs/mobile-vault-items/spec.md#requirement-p05-new-login-and-generator) | The generator serves new and existing logins. A candidate becomes a draft only on selection and becomes an item only on a confirmed write. | Cancel generation, change the target vault and lose a duplicate-save response. Compare the retained login and the single confirmed receipt. |
| [P06 Login autofill](coverage.md#p06) · [P06-01…P06-12](specs/mobile-vault-items/spec.md#requirement-p06-login-autofill) | Fill approval covers the verified web origin or Android caller and one selected account. Submission and a later vault write need independent decisions. | Switch the origin or caller after selection, then interrupt an approved update. Check that no fill crosses contexts and no write repeats. |
| [P07 Secure notes](coverage.md#p07) · [P07-01…P07-12](specs/mobile-vault-items/spec.md#requirement-p07-secure-notes) | Notes, protected fields and attachments have separate disclosure and export controls within the selected vault. | Lock during a private preview and interrupt file replacement. Verify redaction, the surviving revision and a safe return to the note. |
| [P08 Payment cards](coverage.md#p08) · [P08-01…P08-13](specs/mobile-vault-items/spec.md#requirement-p08-payment-cards) | The initial card profile omits security codes. Earlier optional controls remain outside this profile, including for legacy records and restore. | Open an older restricted record, change policy during editing and attempt import and restore. Check that no code is exposed, propagated or silently deleted. |
| [P09 Identity and addresses](coverage.md#p09) · [P09-01…P09-12](specs/mobile-vault-items/spec.md#requirement-p09-identity-and-addresses) | Address roles reuse records in one vault. A locally entered identity supplies no verified wallet claim. | Reuse one address across roles, detach one role and edit a conflicting record. Check the affected identities and retained links. |
| [P10 Checkout autofill](coverage.md#p10) · [P10-01…P10-13](specs/mobile-vault-items/spec.md#requirement-p10-checkout-autofill) | Checkout previews one set of permitted fields for one destination. The owner enters any card security code at the merchant and decides whether to order. | Change shipping, remove a billing grant and switch merchant before fill. Confirm cancellation and absence of code transfer or automatic submission. |
<!-- deferred-beta:start -->

## Deferred Beta review

**openPass · Beta 02 · Design approved by Brett · Delivery deferred · 2026-12-29**

**Cards, addresses and checkout.** Review the exact payment and address fields for each recipient. Leave order submission with the owner.

Keep a private billing address on its card unless the owner explicitly chooses a reusable record. Show the source beside each checkout suggestion. Expose a masked field list before the single fill decision, then return control to the merchant.

**Dependencies.** Start with the authorized Personal vault from 004. Preserve P08-12 import restrictions in Next. P08-13 also constrains 006 restore and 008 output even though its standalone operation remains deferred.

**Before wider use.** Require per-field policy and current vault rights. Qualify browser origin, frame and form separately from Android package, signer and target. A failure on one client gives no authority on another.

[Review all 37 combinations](../../../specs/005-mobile-vault-items/deferred-beta.md) · [Joint decisions](../../../requirements/mobile-deferred-beta.md#decisions) · [Source coverage](coverage.md)

The examples refine existing scenarios. They leave the selected clients, acceptance counts and implementation tasks unchanged.

<!-- deferred-beta:end -->
