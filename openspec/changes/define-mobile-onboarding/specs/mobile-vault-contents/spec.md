## Purpose

Give the owner of an unlocked Personal vault a predictable place to return to favorite and recent items, search and filter saved records, and choose a next action without exposing protected values.

## ADDED Requirements

### Requirement: 10 Personal vault contents

The mobile client SHALL open Personal in Quick access after an authorized unlock or explicit entry into the open vault. Quick access, filtered results and the full list SHALL be views of the same authorized items. The owner SHALL be able to browse Personal without openWallet.

#### Scenario: M10-01 Enter from My vaults

- **WHEN** the owner selects an open Personal vault or successfully completes its unlock from 09
- **THEN** the client SHALL show the selected vault, its open lock, vault settings, the account shield and the account menu. The title and Vaults menu action SHALL return to 09 without changing the actual lock state.
- **AND** a cancelled or unsuccessful unlock SHALL leave all protected rows, counts and search data unavailable. A verified phone alone SHALL NOT enter this screen.
- **AND** reentry from setup, codes, history, search, sharing, account settings or optional wallet sign-in SHALL recheck the current account and vault, use only the refreshed authorized rows and never repeat the source action. A changed identity SHALL discard the old destination.

#### Scenario: M10-02 Show Quick access without duplicate rows

- **GIVEN** Personal has seven active items, including three favorites
- **WHEN** the default view opens
- **THEN** the client SHALL show up to three favorite tiles in saved order and up to three recently used items below them, excluding the visible favorite IDs and filling from the next eligible items.
- **AND** the full-list action SHALL count unique active items once, including favorites. Items sharing a title SHALL remain distinct by identity. Archived, trashed, restricted and inaccessible items SHALL be absent.

#### Scenario: M10-03 Control what counts as recent

- **WHEN** an eligible item is deliberately opened or successfully used
- **THEN** the client SHALL move its identity to the newest position, retain only one entry for it and omit it from the recent display while it occupies a favorite tile.
- **AND** displaying a result, editing favorites, opening the actions menu or cancelling an operation SHALL NOT count as using the item.

#### Scenario: M10-04 Edit favorites

- **WHEN** the owner chooses Edit or opens all favorites and edits the selection
- **THEN** the editor SHALL show the selected items, keep changes pending until Done and preserve the prior selection on dismissal. Removing a favorite SHALL preserve the item and its other memberships.
- **AND** zero favorites SHALL offer Choose favorites. Four or more SHALL keep three tiles and provide access to the complete favorites list. Failed writes SHALL expose a retry without claiming success.

#### Scenario: M10-05 Search Personal

- **WHEN** the owner types a search or changes the All, Logins, Cards or Notes selection
- **THEN** the client SHALL search the current authorized Personal scope locally and show the matching count. Match case-insensitively on permitted display fields, titles, tags and collections.
- **AND** passwords, full card numbers, codes, recovery secrets and note bodies SHALL NOT be search keys or snippets. An empty result SHALL offer a clear action without implying the vault itself is empty.

#### Scenario: M10-06 Combine filters and return

- **WHEN** the owner combines a query, type, favorites, collection or tag
- **THEN** results SHALL satisfy every active restriction. Show which restrictions are active and allow removing one without clearing the others.
- **AND** All items SHALL offer the complete list sorted by name or recency. Sorting SHALL preserve scope and selection. Returning to Quick access SHALL reset the query and filters without changing stored items.

#### Scenario: M10-07 Select an item or its actions

- **WHEN** the owner selects a favorite tile, recent row or search result
- **THEN** the client SHALL route to the authorized item by its stable identity. Returning SHALL preserve the applicable query, filters and source context while access remains valid.
- **AND** the separate actions control SHALL support viewing details, changing favorite status and opening the item's collection. Opening the menu SHALL NOT reveal, copy or edit a credential.
- **AND** cards SHALL show at most their last four digits in this view. Secure notes SHALL show their type without a body excerpt. A login may show its permitted account label.

#### Scenario: M10-08 Open the two-factor shortcut

- **WHEN** the owner selects Two-factor codes
- **THEN** the client SHALL open the separate codes view for all currently unlocked and authorized vaults, labeling that scope and showing the source vault for each eligible login.
- **AND** the shortcut SHALL contain only the eligible count, never a code or seed. An ineligible vault SHALL contribute nothing. Recheck access before display and immediately remove a vault's results on lock or loss of access.

#### Scenario: M10-09 Choose a destination for a new item

- **WHEN** the owner taps the plus button
- **THEN** the client SHALL name Personal as the destination and offer Login, Payment card and Secure note. A choice SHALL lead to the corresponding editor without saving anything.
- **AND** cancellation SHALL preserve the current list and filters. A stale destination or failed authorization SHALL NOT create an item in another vault. First-party passkey creation and storage remain in openWallet.

#### Scenario: M10-10 Distinguish an empty vault from an error

- **WHEN** the service confirms an unlocked Personal has no active items
- **THEN** the client SHALL offer Add an item and Import passwords using the existing 08 route without inventing samples or requiring an import.
- **AND** a loading, failed or stale lookup SHALL NOT imply an empty vault. An unresolved failure SHALL show a safe retry and never reuse another account's results.

#### Scenario: M10-11 Lock and retire the view

- **WHEN** the owner taps the open shackle, backgrounds the app, reaches the idle limit or loses effective access
- **THEN** the client SHALL immediately discard the sensitive view, search text, results, counts, pending selections and item dialogs and reject late results. Return to the locked directory if still authorized, otherwise to sign-in.
- **AND** manual and idle lock SHALL preserve independently valid device verification. The three-minute account ring and silent checks SHALL NOT extend the five-minute vault idle limit. A new unlock SHALL require fresh authority.

#### Scenario: M10-12 Navigate accessibly and privately

- **WHEN** the owner uses enlarged text, keyboard navigation or a screen reader
- **THEN** the client SHALL distinguish the device shield, Personal picker, vault settings, lock, item rows and their separate actions. It SHALL announce selected filters, result counts and favorite changes without reading a secret or every countdown tick.
- **AND** closing a sheet SHALL restore focus to its trigger or a meaningful fallback if that row disappeared. Search terms and protected item metadata SHALL stay out of logs, analytics, persisted navigation and third-party icon requests.
