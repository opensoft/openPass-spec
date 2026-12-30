# Collections, codes, history and search

[Catalog](../../../requirements/mobile-design-catalog.md#workflow-coverage) · [Proposal](proposal.md) · [Design](design.md) · [Tasks](tasks.md) · [Adoption review](design.md#review-before-adoption) · [Speckit checks](../../../specs/006-mobile-organization-and-search/acceptance.md)

**28 previews · 23 original destinations · 5 reused routes · 67 acceptance scenarios owned here**

Each row keeps its original inventory ID and release suggestion. A different destination points to a reused screen. The scenario links describe the behavior required in this context. One scenario can apply to several states. Brett [adopted the requirements](../../../requirements/mobile-spec-adoption.md#p11-p16) on 2026-12-28 without exclusions. These mappings describe the target behavior. Product test results remain separate.

## P11

**Collections** · Vaults / My vaults · [12 scenarios](specs/mobile-organization-and-search/spec.md#requirement-p11-collections)

[Screen 15](../../../requirements/mobile-design-catalog.md#15-collections) adds twelve review states to this one destination. The [collection flow](design.md#screen-15-collections) keeps manual membership separate from the saved rules in P12.

| Preview | Original state | Proposed release | Destination | Acceptance |
| --- | --- | --- | --- | --- |
| P11.1 | Manage collections | Beta | P11.1 | [P11-01](specs/mobile-organization-and-search/spec.md#scenario-p11-01-create-and-edit) · [P11-02](specs/mobile-organization-and-search/spec.md#scenario-p11-02-move-selected-items) · [P11-03](specs/mobile-organization-and-search/spec.md#scenario-p11-03-remove-or-cancel) · [P11-04](specs/mobile-organization-and-search/spec.md#scenario-p11-04-open-collections-in-personal) · [P11-05](specs/mobile-organization-and-search/spec.md#scenario-p11-05-choose-a-distinct-name-and-appearance) · [P11-06](specs/mobile-organization-and-search/spec.md#scenario-p11-06-file-an-item-for-the-first-time) · [P11-07](specs/mobile-organization-and-search/spec.md#scenario-p11-07-choose-either-end-of-a-move) · [P11-08](specs/mobile-organization-and-search/spec.md#scenario-p11-08-handle-overlapping-memberships) · [P11-09](specs/mobile-organization-and-search/spec.md#scenario-p11-09-undo-the-confirmed-move) · [P11-10](specs/mobile-organization-and-search/spec.md#scenario-p11-10-keep-automatic-views-separate) · [P11-11](specs/mobile-organization-and-search/spec.md#scenario-p11-11-recheck-access-and-interrupted-changes) · [P11-12](specs/mobile-organization-and-search/spec.md#scenario-p11-12-use-collections-without-relying-on-color) |

## P12

**Smart collections** · Vaults / My vaults · [12 scenarios](specs/mobile-organization-and-search/spec.md#requirement-p12-smart-collections)

[Screen 16](../../../requirements/mobile-design-catalog.md#16-smart-collections) adds twelve states to P12.1. The [rule editor and preview](design.md#screen-16-smart-collections) keep saved rules separate from manual membership in P11.

| Preview | Original state | Proposed release | Destination | Acceptance |
| --- | --- | --- | --- | --- |
| P12.1 | Smart collections | Future | P12.1 | [P12-01](specs/mobile-organization-and-search/spec.md#scenario-p12-01-combine-filters) · [P12-02](specs/mobile-organization-and-search/spec.md#scenario-p12-02-refresh-membership) · [P12-03](specs/mobile-organization-and-search/spec.md#scenario-p12-03-narrow-visibility) · [P12-04](specs/mobile-organization-and-search/spec.md#scenario-p12-04-create-a-smart-collection) · [P12-05](specs/mobile-organization-and-search/spec.md#scenario-p12-05-choose-a-filter) · [P12-06](specs/mobile-organization-and-search/spec.md#scenario-p12-06-group-related-filters) · [P12-07](specs/mobile-organization-and-search/spec.md#scenario-p12-07-explain-each-result) · [P12-08](specs/mobile-organization-and-search/spec.md#scenario-p12-08-distinguish-empty-and-unavailable-results) · [P12-09](specs/mobile-organization-and-search/spec.md#scenario-p12-09-edit-or-duplicate-a-rule) · [P12-10](specs/mobile-organization-and-search/spec.md#scenario-p12-10-delete-only-the-rule) · [P12-11](specs/mobile-organization-and-search/spec.md#scenario-p12-11-protect-competing-changes) · [P12-12](specs/mobile-organization-and-search/spec.md#scenario-p12-12-make-the-rule-accessible) |

## P13

**Two-factor setup and fill** · Vaults / My vaults · [12 scenarios](specs/mobile-organization-and-search/spec.md#requirement-p13-two-factor-setup-and-fill)

[Screen 20](../../../requirements/mobile-design-catalog.md#20-two-factor-authentication) adds twenty-one review states to P13.1–P13.4. The [two-factor flow](design.md#screen-20-two-factor-authentication) returns to P04.1 for the saved login. It separates setup confirmation, one code fill and recovery code storage. P14 owns the cross-vault list.

| Preview | Original state | Proposed release | Destination | Acceptance |
| --- | --- | --- | --- | --- |
| P13.1 | Set up 2FA | Beta | P13.1 | [P13-01](specs/mobile-organization-and-search/spec.md#scenario-p13-01-pair-the-right-account) · [P13-02](specs/mobile-organization-and-search/spec.md#scenario-p13-02-reject-incomplete-setup) · [P13-05](specs/mobile-organization-and-search/spec.md#scenario-p13-05-scan-or-enter-a-key) · [P13-06](specs/mobile-organization-and-search/spec.md#scenario-p13-06-commit-after-service-acceptance) · [P13-12](specs/mobile-organization-and-search/spec.md#scenario-p13-12-protect-private-views) |
| P13.2 | Saved login | Beta | [P04.1](../define-mobile-vault-items/coverage.md#p04) | [P13-01](specs/mobile-organization-and-search/spec.md#scenario-p13-01-pair-the-right-account) · [P13-02](specs/mobile-organization-and-search/spec.md#scenario-p13-02-reject-incomplete-setup) · [P13-06](specs/mobile-organization-and-search/spec.md#scenario-p13-06-commit-after-service-acceptance) · [P13-07](specs/mobile-organization-and-search/spec.md#scenario-p13-07-return-to-the-saved-login) · [P13-10](specs/mobile-organization-and-search/spec.md#scenario-p13-10-add-or-defer-recovery-codes) · [P13-12](specs/mobile-organization-and-search/spec.md#scenario-p13-12-protect-private-views) |
| P13.3 | Autofill code | Beta | P13.3 | [P13-03](specs/mobile-organization-and-search/spec.md#scenario-p13-03-fill-a-current-code) · [P13-07](specs/mobile-organization-and-search/spec.md#scenario-p13-07-return-to-the-saved-login) · [P13-08](specs/mobile-organization-and-search/spec.md#scenario-p13-08-bind-the-code-to-the-login) · [P13-09](specs/mobile-organization-and-search/spec.md#scenario-p13-09-leave-submission-to-the-owner) · [P13-12](specs/mobile-organization-and-search/spec.md#scenario-p13-12-protect-private-views) |
| P13.4 | Recovery codes | Beta | P13.4 | [P13-04](specs/mobile-organization-and-search/spec.md#scenario-p13-04-protect-recovery-codes) · [P13-10](specs/mobile-organization-and-search/spec.md#scenario-p13-10-add-or-defer-recovery-codes) · [P13-11](specs/mobile-organization-and-search/spec.md#scenario-p13-11-record-one-use) · [P13-12](specs/mobile-organization-and-search/spec.md#scenario-p13-12-protect-private-views) |

## P14

**Two-factor codes** · Vaults / My vaults · [12 scenarios](specs/mobile-organization-and-search/spec.md#requirement-p14-two-factor-codes)

[Screen 21](../../../requirements/mobile-design-catalog.md#21-two-factor-codes) adds eighteen review states to P14.1–P14.3. The [codes view](design.md#screen-21-two-factor-codes) reuses Quick access and covers duplicate services, private search, one reveal, masked copy, expiry and immediate loss of access.

| Preview | Original state | Proposed release | Destination | Acceptance |
| --- | --- | --- | --- | --- |
| P14.1 | Quick access | MVP | [P03.1](../define-mobile-onboarding/coverage.md#p03) | [P14-01](specs/mobile-organization-and-search/spec.md#scenario-p14-01-open-codes-from-quick-access) · [P14-03](specs/mobile-organization-and-search/spec.md#scenario-p14-03-lose-visibility) · [P14-11](specs/mobile-organization-and-search/spec.md#scenario-p14-11-return-after-lock) · [P14-12](specs/mobile-organization-and-search/spec.md#scenario-p14-12-support-assistive-technology) |
| P14.2 | All codes | Beta | P14.2 | [P14-01](specs/mobile-organization-and-search/spec.md#scenario-p14-01-open-codes-from-quick-access) · [P14-02](specs/mobile-organization-and-search/spec.md#scenario-p14-02-search-and-copy) · [P14-03](specs/mobile-organization-and-search/spec.md#scenario-p14-03-lose-visibility) · [P14-04](specs/mobile-organization-and-search/spec.md#scenario-p14-04-filter-by-one-vault) · [P14-05](specs/mobile-organization-and-search/spec.md#scenario-p14-05-distinguish-accounts) · [P14-06](specs/mobile-organization-and-search/spec.md#scenario-p14-06-reveal-one-code) · [P14-07](specs/mobile-organization-and-search/spec.md#scenario-p14-07-handle-rollover) · [P14-08](specs/mobile-organization-and-search/spec.md#scenario-p14-08-respect-clipboard-policy) · [P14-10](specs/mobile-organization-and-search/spec.md#scenario-p14-10-distinguish-empty-states) · [P14-11](specs/mobile-organization-and-search/spec.md#scenario-p14-11-return-after-lock) · [P14-12](specs/mobile-organization-and-search/spec.md#scenario-p14-12-support-assistive-technology) |
| P14.3 | Private search | Beta | P14.3 | [P14-02](specs/mobile-organization-and-search/spec.md#scenario-p14-02-search-and-copy) · [P14-03](specs/mobile-organization-and-search/spec.md#scenario-p14-03-lose-visibility) · [P14-04](specs/mobile-organization-and-search/spec.md#scenario-p14-04-filter-by-one-vault) · [P14-05](specs/mobile-organization-and-search/spec.md#scenario-p14-05-distinguish-accounts) · [P14-09](specs/mobile-organization-and-search/spec.md#scenario-p14-09-keep-search-private) · [P14-10](specs/mobile-organization-and-search/spec.md#scenario-p14-10-distinguish-empty-states) · [P14-12](specs/mobile-organization-and-search/spec.md#scenario-p14-12-support-assistive-technology) |

## P15

**History, archive and trash** · Vaults / My vaults · [10 scenarios](specs/mobile-organization-and-search/spec.md#requirement-p15-history-archive-and-trash)

Ship recovery from deletion with item editing. Add password comparison and archive later.

[Screen 37 approved design](../../../requirements/mobile-design-catalog.md#37-history-archive-and-trash) · [Decisions and return path](design.md#screen-37-history-archive-and-trash)

| Preview | Original state | Proposed release | Destination | Acceptance |
| --- | --- | --- | --- | --- |
| P15.1 | Item history | Beta | P15.1 | [P15-01](specs/mobile-organization-and-search/spec.md#scenario-p15-01-compare-and-restore) · [P15-05](specs/mobile-organization-and-search/spec.md#scenario-p15-05-inspect-the-selected-revision) · [Preview](../../../requirements/mobile-previews/37-01.png) |
| P15.2 | Compare passwords | Beta | P15.2 | [P15-01](specs/mobile-organization-and-search/spec.md#scenario-p15-01-compare-and-restore) · [P15-05](specs/mobile-organization-and-search/spec.md#scenario-p15-05-inspect-the-selected-revision) · [Preview](../../../requirements/mobile-previews/37-02.png) |
| P15.3 | Restore a version | Beta | P15.3 | [P15-01](specs/mobile-organization-and-search/spec.md#scenario-p15-01-compare-and-restore) · [P15-06](specs/mobile-organization-and-search/spec.md#scenario-p15-06-restore-without-rewriting-history) · [Preview](../../../requirements/mobile-previews/37-03.png) |
| P15.4 | Archive | Beta | P15.4 | [P15-02](specs/mobile-organization-and-search/spec.md#scenario-p15-02-archive-and-unarchive) · [P15-07](specs/mobile-organization-and-search/spec.md#scenario-p15-07-move-an-item-into-or-out-of-archive) · [Preview](../../../requirements/mobile-previews/37-04.png) |
| P15.5 | Archived item | Beta | P15.5 | [P15-02](specs/mobile-organization-and-search/spec.md#scenario-p15-02-archive-and-unarchive) · [P15-07](specs/mobile-organization-and-search/spec.md#scenario-p15-07-move-an-item-into-or-out-of-archive) · [Preview](../../../requirements/mobile-previews/37-05.png) |
| P15.6 | Trash | MVP | P15.6 | [P15-03](specs/mobile-organization-and-search/spec.md#scenario-p15-03-recover-from-trash) · [P15-08](specs/mobile-organization-and-search/spec.md#scenario-p15-08-recover-a-trashed-item) · [Preview](../../../requirements/mobile-previews/37-06.png) |
| P15.7 | Restore an item | MVP | P15.7 | [P15-03](specs/mobile-organization-and-search/spec.md#scenario-p15-03-recover-from-trash) · [P15-08](specs/mobile-organization-and-search/spec.md#scenario-p15-08-recover-a-trashed-item) · [Preview](../../../requirements/mobile-previews/37-07.png) |
| P15.8 | Delete permanently | MVP | P15.8 | [P15-04](specs/mobile-organization-and-search/spec.md#scenario-p15-04-confirm-permanent-deletion) · [P15-09](specs/mobile-organization-and-search/spec.md#scenario-p15-09-verify-permanent-removal) · [Preview](../../../requirements/mobile-previews/37-08.png) |
| P15.9 | Deletion receipt | MVP | P15.9 | [P15-04](specs/mobile-organization-and-search/spec.md#scenario-p15-04-confirm-permanent-deletion) · [P15-09](specs/mobile-organization-and-search/spec.md#scenario-p15-09-verify-permanent-removal) · [Preview](../../../requirements/mobile-previews/37-09.png) |
| P15.10 | Quick access | MVP | [P03.1](../define-mobile-onboarding/coverage.md#p03) | [P15-02](specs/mobile-organization-and-search/spec.md#scenario-p15-02-archive-and-unarchive) · [P15-10](specs/mobile-organization-and-search/spec.md#scenario-p15-10-clear-stale-shortcuts) · [Preview](../../../requirements/mobile-previews/37-10.png) |

## P16

**Search and shortcuts** · Search / Global search · [9 scenarios](specs/mobile-organization-and-search/spec.md#requirement-p16-search-and-shortcuts)

One search experience with vault filters, locked states and no results.

[Screen 38 approved design](../../../requirements/mobile-design-catalog.md#38-search-and-shortcuts) · [Decisions and return path](design.md#screen-38-search-and-shortcuts)

| Preview | Original state | Proposed release | Destination | Acceptance |
| --- | --- | --- | --- | --- |
| P16.1 | Quick access | MVP | [P03.1](../define-mobile-onboarding/coverage.md#p03) | [P16-01](specs/mobile-organization-and-search/spec.md#scenario-p16-01-choose-scope) · [P16-04](specs/mobile-organization-and-search/spec.md#scenario-p16-04-name-the-searchable-scope) · [Preview](../../../requirements/mobile-previews/38-01.png) |
| P16.2 | Global search | MVP | P16.2 | [P16-01](specs/mobile-organization-and-search/spec.md#scenario-p16-01-choose-scope) · [P16-04](specs/mobile-organization-and-search/spec.md#scenario-p16-04-name-the-searchable-scope) · [Preview](../../../requirements/mobile-previews/38-02.png) |
| P16.3 | Filter items | MVP | P16.3 | [P16-01](specs/mobile-organization-and-search/spec.md#scenario-p16-01-choose-scope) · [P16-05](specs/mobile-organization-and-search/spec.md#scenario-p16-05-combine-type-and-scope-filters) · [Preview](../../../requirements/mobile-previews/38-03.png) |
| P16.4 | Favorites | MVP | P16.4 | [P16-02](specs/mobile-organization-and-search/spec.md#scenario-p16-02-act-on-a-result) · [P16-06](specs/mobile-organization-and-search/spec.md#scenario-p16-06-distinguish-favorites-from-recents) · [Preview](../../../requirements/mobile-previews/38-04.png) |
| P16.5 | Recent items | MVP | P16.5 | [P16-02](specs/mobile-organization-and-search/spec.md#scenario-p16-02-act-on-a-result) · [P16-06](specs/mobile-organization-and-search/spec.md#scenario-p16-06-distinguish-favorites-from-recents) · [Preview](../../../requirements/mobile-previews/38-05.png) |
| P16.6 | Quick actions | MVP | P16.6 | [P16-02](specs/mobile-organization-and-search/spec.md#scenario-p16-02-act-on-a-result) · [P16-07](specs/mobile-organization-and-search/spec.md#scenario-p16-07-run-an-eligible-shortcut) · [Preview](../../../requirements/mobile-previews/38-06.png) |
| P16.7 | My vaults | MVP | [P02.1](../define-mobile-onboarding/coverage.md#p02) | [P16-01](specs/mobile-organization-and-search/spec.md#scenario-p16-01-choose-scope) · [P16-08](specs/mobile-organization-and-search/spec.md#scenario-p16-08-resolve-a-locked-source) · [Preview](../../../requirements/mobile-previews/38-07.png) |
| P16.8 | Locked vault | MVP | P16.8 | [P16-03](specs/mobile-organization-and-search/spec.md#scenario-p16-03-handle-no-matches) · [P16-08](specs/mobile-organization-and-search/spec.md#scenario-p16-08-resolve-a-locked-source) · [Preview](../../../requirements/mobile-previews/38-08.png) |
| P16.9 | No results | MVP | P16.9 | [P16-03](specs/mobile-organization-and-search/spec.md#scenario-p16-03-handle-no-matches) · [P16-09](specs/mobile-organization-and-search/spec.md#scenario-p16-09-explain-no-matches) · [Preview](../../../requirements/mobile-previews/38-09.png) |
