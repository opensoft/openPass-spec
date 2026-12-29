# Items and autofill

[Catalog](../../../requirements/mobile-design-catalog.md#workflow-coverage) · [Proposal](proposal.md) · [Design](design.md) · [Tasks](tasks.md) · [Adoption review](design.md#review-before-adoption) · [Speckit checks](../../../specs/005-mobile-vault-items/acceptance.md)

**11 previews · 11 original destinations · 0 reused routes · 83 acceptance scenarios owned here**

Each row keeps its original inventory ID and release suggestion. A different destination points to a reused screen. The scenario links describe the behavior required in this context. One scenario can apply to several states. Brett [adopted the requirements](../../../requirements/mobile-spec-adoption.md#p04-p10) on 2026-12-28 without exclusions. These mappings describe the target behavior. Product test results remain separate.

## P04

**Saved login** · Vaults / My vaults · [10 scenarios](specs/mobile-vault-items/spec.md#requirement-p04-saved-login)

[Screen 11](../../../requirements/mobile-design-catalog.md#11-saved-login) uses Full details for the item. The quick sheet leads to the same record and follows the same disclosure rules. The [editor and failure states](design.md#screen-11-saved-login) stay within this workflow.

| Preview | Original state | Proposed release | Destination | Acceptance |
| --- | --- | --- | --- | --- |
| P04.1 | Full details | MVP | P04.1 | [P04-01](specs/mobile-vault-items/spec.md#scenario-p04-01-read-a-login) · [P04-02](specs/mobile-vault-items/spec.md#scenario-p04-02-reveal-or-copy-privately) · [P04-03](specs/mobile-vault-items/spec.md#scenario-p04-03-edit-the-saved-version) · [P04-04](specs/mobile-vault-items/spec.md#scenario-p04-04-limit-a-reveal) · [P04-05](specs/mobile-vault-items/spec.md#scenario-p04-05-respect-clipboard-ownership) · [P04-06](specs/mobile-vault-items/spec.md#scenario-p04-06-generate-into-the-draft) · [P04-07](specs/mobile-vault-items/spec.md#scenario-p04-07-discard-or-keep-editing) · [P04-08](specs/mobile-vault-items/spec.md#scenario-p04-08-handle-concurrent-or-uncertain-saves) · [P04-09](specs/mobile-vault-items/spec.md#scenario-p04-09-lose-authorization) · [P04-10](specs/mobile-vault-items/spec.md#scenario-p04-10-use-accessible-controls) |
| P04.2 | Quick sheet | MVP | P04.2 | [P04-01](specs/mobile-vault-items/spec.md#scenario-p04-01-read-a-login) · [P04-02](specs/mobile-vault-items/spec.md#scenario-p04-02-reveal-or-copy-privately) · [P04-04](specs/mobile-vault-items/spec.md#scenario-p04-04-limit-a-reveal) · [P04-05](specs/mobile-vault-items/spec.md#scenario-p04-05-respect-clipboard-ownership) · [P04-09](specs/mobile-vault-items/spec.md#scenario-p04-09-lose-authorization) · [P04-10](specs/mobile-vault-items/spec.md#scenario-p04-10-use-accessible-controls) |

## P05

**New login and generator** · Vaults / My vaults · [11 scenarios](specs/mobile-vault-items/spec.md#requirement-p05-new-login-and-generator)

[Screen 12](../../../requirements/mobile-design-catalog.md#12-new-login) covers the new login form and generator. The same [generator options](design.md#screen-12-new-login) return to Edit on Screen 11. The eight review states share one original destination.

| Preview | Original state | Proposed release | Destination | Acceptance |
| --- | --- | --- | --- | --- |
| P05.1 | New login & password generator | MVP | P05.1 | [P05-01](specs/mobile-vault-items/spec.md#scenario-p05-01-generate-to-fit-a-site) · [P05-02](specs/mobile-vault-items/spec.md#scenario-p05-02-save-one-login) · [P05-03](specs/mobile-vault-items/spec.md#scenario-p05-03-leave-without-a-write) · [P05-04](specs/mobile-vault-items/spec.md#scenario-p05-04-review-a-new-draft) · [P05-05](specs/mobile-vault-items/spec.md#scenario-p05-05-choose-random-characters) · [P05-06](specs/mobile-vault-items/spec.md#scenario-p05-06-configure-a-passphrase) · [P05-07](specs/mobile-vault-items/spec.md#scenario-p05-07-configure-a-numeric-pin) · [P05-08](specs/mobile-vault-items/spec.md#scenario-p05-08-inspect-and-apply-a-candidate) · [P05-09](specs/mobile-vault-items/spec.md#scenario-p05-09-review-a-possible-duplicate) · [P05-10](specs/mobile-vault-items/spec.md#scenario-p05-10-protect-unfinished-work) · [P05-11](specs/mobile-vault-items/spec.md#scenario-p05-11-operate-the-generator-accessibly) |

## P06

**Login autofill** · Vaults / My vaults · [12 scenarios](specs/mobile-vault-items/spec.md#requirement-p06-login-autofill)

[Screen 19](../../../requirements/mobile-design-catalog.md#19-login-autofill) adds eighteen review states to P06.1–P06.4. The [login flow](design.md#screen-19-login-autofill) distinguishes a confirmed fill from saving or updating a password. Website and Android app requests have separate matching rules.

| Preview | Original state | Proposed release | Destination | Acceptance |
| --- | --- | --- | --- | --- |
| P06.1 | Website | MVP | P06.1 | [P06-01](specs/mobile-vault-items/spec.md#scenario-p06-01-choose-a-matching-login) · [P06-03](specs/mobile-vault-items/spec.md#scenario-p06-03-invalidate-the-request) · [P06-04](specs/mobile-vault-items/spec.md#scenario-p06-04-verify-the-website) · [P06-06](specs/mobile-vault-items/spec.md#scenario-p06-06-confirm-the-chosen-account) · [P06-07](specs/mobile-vault-items/spec.md#scenario-p06-07-return-to-the-requesting-form) · [P06-08](specs/mobile-vault-items/spec.md#scenario-p06-08-handle-no-matches) · [P06-12](specs/mobile-vault-items/spec.md#scenario-p06-12-preserve-privacy-and-accessibility) |
| P06.2 | Android app | MVP | P06.2 | [P06-01](specs/mobile-vault-items/spec.md#scenario-p06-01-choose-a-matching-login) · [P06-03](specs/mobile-vault-items/spec.md#scenario-p06-03-invalidate-the-request) · [P06-05](specs/mobile-vault-items/spec.md#scenario-p06-05-verify-the-android-app) · [P06-06](specs/mobile-vault-items/spec.md#scenario-p06-06-confirm-the-chosen-account) · [P06-07](specs/mobile-vault-items/spec.md#scenario-p06-07-return-to-the-requesting-form) · [P06-08](specs/mobile-vault-items/spec.md#scenario-p06-08-handle-no-matches) · [P06-12](specs/mobile-vault-items/spec.md#scenario-p06-12-preserve-privacy-and-accessibility) |
| P06.3 | Save login | MVP | P06.3 | [P06-02](specs/mobile-vault-items/spec.md#scenario-p06-02-confirm-once) · [P06-03](specs/mobile-vault-items/spec.md#scenario-p06-03-invalidate-the-request) · [P06-04](specs/mobile-vault-items/spec.md#scenario-p06-04-verify-the-website) · [P06-05](specs/mobile-vault-items/spec.md#scenario-p06-05-verify-the-android-app) · [P06-08](specs/mobile-vault-items/spec.md#scenario-p06-08-handle-no-matches) · [P06-09](specs/mobile-vault-items/spec.md#scenario-p06-09-save-a-new-login) · [P06-12](specs/mobile-vault-items/spec.md#scenario-p06-12-preserve-privacy-and-accessibility) |
| P06.4 | Update password | MVP | P06.4 | [P06-02](specs/mobile-vault-items/spec.md#scenario-p06-02-confirm-once) · [P06-03](specs/mobile-vault-items/spec.md#scenario-p06-03-invalidate-the-request) · [P06-04](specs/mobile-vault-items/spec.md#scenario-p06-04-verify-the-website) · [P06-05](specs/mobile-vault-items/spec.md#scenario-p06-05-verify-the-android-app) · [P06-10](specs/mobile-vault-items/spec.md#scenario-p06-10-update-a-password) · [P06-11](specs/mobile-vault-items/spec.md#scenario-p06-11-disambiguate-and-reconcile-writes) · [P06-12](specs/mobile-vault-items/spec.md#scenario-p06-12-preserve-privacy-and-accessibility) |

## P07

**Secure notes** · Vaults / My vaults · [12 scenarios](specs/mobile-vault-items/spec.md#requirement-p07-secure-notes)

[Screen 14](../../../requirements/mobile-design-catalog.md#14-secure-notes) adds twelve review states to this one destination. The [note flow](design.md#screen-14-secure-notes) separates text and field copies, attachment changes and export.

| Preview | Original state | Proposed release | Destination | Acceptance |
| --- | --- | --- | --- | --- |
| P07.1 | Secure note | Beta | P07.1 | [P07-01](specs/mobile-vault-items/spec.md#scenario-p07-01-create-and-read-a-note) · [P07-02](specs/mobile-vault-items/spec.md#scenario-p07-02-revise-a-note) · [P07-03](specs/mobile-vault-items/spec.md#scenario-p07-03-interrupt-a-file-change) · [P07-04](specs/mobile-vault-items/spec.md#scenario-p07-04-protect-a-selection-or-add-a-field) · [P07-05](specs/mobile-vault-items/spec.md#scenario-p07-05-hide-the-note-on-open) · [P07-06](specs/mobile-vault-items/spec.md#scenario-p07-06-reveal-one-value) · [P07-07](specs/mobile-vault-items/spec.md#scenario-p07-07-copy-only-the-requested-text) · [P07-08](specs/mobile-vault-items/spec.md#scenario-p07-08-attach-or-replace-a-file) · [P07-09](specs/mobile-vault-items/spec.md#scenario-p07-09-preview-and-export-separately) · [P07-10](specs/mobile-vault-items/spec.md#scenario-p07-10-resolve-a-conflicting-or-uncertain-save) · [P07-11](specs/mobile-vault-items/spec.md#scenario-p07-11-respect-access-and-disclosure-boundaries) · [P07-12](specs/mobile-vault-items/spec.md#scenario-p07-12-use-the-note-with-assistive-technology) |

## P08

**Payment cards** · Vaults / My vaults · [13 scenarios](specs/mobile-vault-items/spec.md#requirement-p08-payment-cards)

[Screen 13](../../../requirements/mobile-design-catalog.md#13-payment-cards) adds nine review states to this one destination. The [card flow](design.md#screen-13-payment-cards) uses P09 for linked addresses and leaves checkout to P10.

[W2-13 Card storage and checkout](design.md#w2-13-card-storage-and-checkout) · Design approved · Adopted criteria [P08-12](specs/mobile-vault-items/spec.md#scenario-p08-12-apply-the-restricted-card-profile) · [P08-13](specs/mobile-vault-items/spec.md#scenario-p08-13-protect-a-preexisting-restricted-field)

| Preview | Original state | Proposed release | Destination | Acceptance |
| --- | --- | --- | --- | --- |
| P08.1 | Payment card | Beta | P08.1 | [P08-01](specs/mobile-vault-items/spec.md#scenario-p08-01-save-a-card) · [P08-02](specs/mobile-vault-items/spec.md#scenario-p08-02-reveal-copy-and-edit) · [P08-03](specs/mobile-vault-items/spec.md#scenario-p08-03-reject-unsafe-storage) · [P08-04](specs/mobile-vault-items/spec.md#scenario-p08-04-validate-and-check-for-duplicates) · [P08-05](specs/mobile-vault-items/spec.md#scenario-p08-05-choose-a-billing-address) · [P08-06](specs/mobile-vault-items/spec.md#scenario-p08-06-keep-a-private-billing-address) · [P08-07](specs/mobile-vault-items/spec.md#scenario-p08-07-reveal-one-field-temporarily) · [P08-08](specs/mobile-vault-items/spec.md#scenario-p08-08-copy-one-field-while-masked) · [P08-09](specs/mobile-vault-items/spec.md#scenario-p08-09-save-or-discard-an-edit) · [P08-10](specs/mobile-vault-items/spec.md#scenario-p08-10-interrupt-a-card-operation) · [P08-11](specs/mobile-vault-items/spec.md#scenario-p08-11-operate-card-controls-accessibly) · [P08-12](specs/mobile-vault-items/spec.md#scenario-p08-12-apply-the-restricted-card-profile) · [P08-13](specs/mobile-vault-items/spec.md#scenario-p08-13-protect-a-preexisting-restricted-field) |

## P09

**Identity and addresses** · Vaults / My vaults · [12 scenarios](specs/mobile-vault-items/spec.md#requirement-p09-identity-and-addresses)

[Screen 17](../../../requirements/mobile-design-catalog.md#17-identity-and-addresses) adds fifteen states to P09.1. The [identity and address flow](design.md#screen-17-identity-and-addresses) covers individual links, shared edits and separate card billing. A saved address is user-entered data. A verified credential remains a wallet concern.

| Preview | Original state | Proposed release | Destination | Acceptance |
| --- | --- | --- | --- | --- |
| P09.1 | Identity & addresses | Beta | P09.1 | [P09-01](specs/mobile-vault-items/spec.md#scenario-p09-01-link-addresses) · [P09-02](specs/mobile-vault-items/spec.md#scenario-p09-02-change-a-shared-address) · [P09-03](specs/mobile-vault-items/spec.md#scenario-p09-03-handle-missing-data) · [P09-04](specs/mobile-vault-items/spec.md#scenario-p09-04-start-a-new-identity) · [P09-05](specs/mobile-vault-items/spec.md#scenario-p09-05-view-and-edit-contact-details) · [P09-06](specs/mobile-vault-items/spec.md#scenario-p09-06-choose-an-existing-address) · [P09-07](specs/mobile-vault-items/spec.md#scenario-p09-07-use-one-address-for-all-roles) · [P09-08](specs/mobile-vault-items/spec.md#scenario-p09-08-create-a-linked-address) · [P09-09](specs/mobile-vault-items/spec.md#scenario-p09-09-inspect-and-copy-one-value) · [P09-10](specs/mobile-vault-items/spec.md#scenario-p09-10-save-or-discard-a-draft) · [P09-11](specs/mobile-vault-items/spec.md#scenario-p09-11-respect-authority-and-revisions) · [P09-12](specs/mobile-vault-items/spec.md#scenario-p09-12-navigate-roles-accessibly) |

## P10

**Checkout autofill** · Vaults / My vaults · [13 scenarios](specs/mobile-vault-items/spec.md#requirement-p10-checkout-autofill)

[Screen 18](../../../requirements/mobile-design-catalog.md#18-checkout-autofill) adds eighteen review states to P10.1. The [checkout flow](design.md#screen-18-checkout-autofill) uses P09 profiles and addresses and P08 payment cards. P10 owns field selection, approval for the reviewed destinations and form, and return to checkout. Order submission stays with the merchant.

[W2-13 Card storage and checkout](design.md#w2-13-card-storage-and-checkout) · Design approved · Adopted criteria [P10-13](specs/mobile-vault-items/spec.md#scenario-p10-13-keep-checkout-independent)

| Preview | Original state | Proposed release | Destination | Acceptance |
| --- | --- | --- | --- | --- |
| P10.1 | Checkout autofill | Beta | P10.1 | [P10-01](specs/mobile-vault-items/spec.md#scenario-p10-01-review-and-fill) · [P10-02](specs/mobile-vault-items/spec.md#scenario-p10-02-stop-on-destination-changes) · [P10-03](specs/mobile-vault-items/spec.md#scenario-p10-03-enter-and-leave-checkout) · [P10-04](specs/mobile-vault-items/spec.md#scenario-p10-04-switch-identities) · [P10-05](specs/mobile-vault-items/spec.md#scenario-p10-05-choose-shipping) · [P10-06](specs/mobile-vault-items/spec.md#scenario-p10-06-choose-a-card) · [P10-07](specs/mobile-vault-items/spec.md#scenario-p10-07-choose-billing-independently) · [P10-08](specs/mobile-vault-items/spec.md#scenario-p10-08-review-individual-fields) · [P10-09](specs/mobile-vault-items/spec.md#scenario-p10-09-protect-the-payment-source) · [P10-10](specs/mobile-vault-items/spec.md#scenario-p10-10-confirm-or-cancel-once) · [P10-11](specs/mobile-vault-items/spec.md#scenario-p10-11-lose-authorization-during-review) · [P10-12](specs/mobile-vault-items/spec.md#scenario-p10-12-return-to-the-merchant) · [P10-13](specs/mobile-vault-items/spec.md#scenario-p10-13-keep-checkout-independent) |
