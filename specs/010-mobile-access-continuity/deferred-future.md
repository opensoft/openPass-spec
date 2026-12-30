# 010 · Travel Mode on one phone

**openPass · Future 07 · Design approved by Brett · Delivery deferred · 2026-12-29**

[Joint decisions](../../requirements/mobile-deferred-future.md#decisions) · [OpenSpec design](../../openspec/changes/define-mobile-access-continuity/design.md#deferred-future-review) · [Requirements](spec.md) · [Plan](plan.md) · [Acceptance](acceptance.md) · [Tasks](tasks.md) · [Scope](delivery-scope.md)

Start with no vault implicitly safe. Let the owner review even an empty set. Confirm the exact local impact and require both an effective restriction and verified cleanup before showing readiness.

**Predecessors** · [004](../004-mobile-onboarding/delivery-baseline.md), [005](../005-mobile-vault-items/delivery-baseline.md), [008](../008-mobile-data-portability/delivery-baseline.md), [009](../009-mobile-account-controls/delivery-baseline.md)

Carry 004 and 005 authority, 008 conflict status and 009 device scope into P35. Apply the approved P34 passphrase, maximum 24 hours from authorized refresh, earlier policy deadlines, immediate background lock and five-minute idle limit. No wallet link is needed.

**What stays separate.** Keep stricter managed restrictions in force. A voluntary exclusion pauses for a pending edit. An effective exclusion removes affected drafts before any sync and reports cleanup separately. Ending the trip never recreates a discarded copy. A personal trip does not affect another device or grant access to recovery, shared offline data or a passkey.

## Screen index

68 deferred combinations · 15 scenarios · 9 source previews. Each review uses fictional inputs. Brett approved the suggested labels and expected outcomes for design and specification only. Every client remains outside delivery for these rows.

| Preview | Suggested label | Rows | Destination |
| --- | --- | ---: | --- |
| [P35.1 · Safe for travel](#screen-p351) | Choose safe vaults on this phone | 6 | P35.1 · openPass |
| [P35.2 · Trip review](#screen-p352) | Review this trip | 10 | P35.2 · openPass |
| [P35.3 · Ready to travel](#screen-p353) | Ready to travel | 9 | P35.3 · openPass |
| [P35.9 · Setup interrupted](#screen-p359) | Finish a trip change | 9 | P35.9 · openPass |
| [P35.4 · My vaults on the trip](#screen-p354) | My vaults while traveling | 9 | P35.4 · openPass |
| [P35.7 · Offline return](#screen-p357) | Connect to end Travel Mode | 6 | P35.7 · openPass |
| [P35.5 · End Travel Mode](#screen-p355) | End Travel Mode | 6 | P35.5 · openPass |
| [P35.6 · Access restored](#screen-p356) | Review restored access | 8 | P35.6 · openPass |
| [P35.8 · Access changed](#screen-p358) | Access has changed | 5 | P35.8 · openPass |

## How to read the checks

The combination ID links to the adopted scenario and its trigger. Apply the stated outcome on this screen only. The task order in each row is rule, view, flow, then feature close. A second criterion indicates an additional check. It adds no scenario. See the [row register](../../requirements/mobile-deferred-future.csv) for exact source lines and return owners.

**When interrupted.** Show an unknown operation as unresolved and look it up in the original context. A confirmed restriction persists through network loss. Do not infer cleanup on another device, erase outside exports or convert ordinary offline expiry into a travel exclusion. Return focus to the initiating control or a safe heading. Announce changes once in text, without reading protected values. On lost authority, redact the view and discard stale consent. Check the original operation before any retry.

### Screen P35.1

**Safe for travel** · Suggested label “Choose safe vaults on this phone”

Draft selections have no effect until confirmed. Show this option only when phone-specific enforcement is available.

| Combination and visual | Observable result for this screen | Story and checks | Tasks |
| --- | --- | --- | --- |
| [010-US3-P35-01-P35.1](../../openspec/changes/define-mobile-access-continuity/specs/mobile-access-continuity/spec.md#scenario-p35-01-plan-the-trip) · [View](../../requirements/mobile-design-catalog.md#31-travel-mode) | Show the current phone and trip state. Mark the safe list and excluded copies before Review trip. | US3 · SC-003 · [FR-005](../../specs/010-mobile-access-continuity/contracts/interactions.md#fr-005) | T018 · T017 · T021 · T022 |
| [010-US3-P35-04-P35.1](../../openspec/changes/define-mobile-access-continuity/specs/mobile-access-continuity/spec.md#scenario-p35-04-choose-travel-safe-vaults-on-this-phone) · [View](../../requirements/mobile-design-catalog.md#31-travel-mode) | Start with nothing selected on the first trip. Permit an empty list and individual changes without granting access. | US3 · SC-003 · [FR-005](../../specs/010-mobile-access-continuity/contracts/interactions.md#fr-005) | T018 · T017 · T021 · T022 |
| [010-US3-P35-05-P35.1](../../openspec/changes/define-mobile-access-continuity/specs/mobile-access-continuity/spec.md#scenario-p35-05-respect-managed-restrictions) · [View](../../requirements/mobile-design-catalog.md#31-travel-mode) | Explain managed exclusions in text. Disable changes that would weaken them or affect another phone. | US3 · SC-003 · [FR-005](../../specs/010-mobile-access-continuity/contracts/interactions.md#fr-005) | T018 · T017 · T021 · T022 |
| [010-US3-P35-06-P35.1](../../openspec/changes/define-mobile-access-continuity/specs/mobile-access-continuity/spec.md#scenario-p35-06-review-the-exact-effects-before-activation) · [View](../../requirements/mobile-design-catalog.md#31-travel-mode) | Summarize remaining vaults, affected local files and the need for online sign-in to return, even with zero selections. | US3 · SC-003 · [FR-005](../../specs/010-mobile-access-continuity/contracts/interactions.md#fr-005) | T018 · T017 · T021 · T022 |
| [010-US3-P35-11-P35.1](../../openspec/changes/define-mobile-access-continuity/specs/mobile-access-continuity/spec.md#scenario-p35-11-keep-offline-limits-independent) · [View](../../requirements/mobile-design-catalog.md#31-travel-mode) | Label prepared Personal separately from shared online-only vaults. Selecting a vault never prepares it. | US3 · SC-003 · [FR-005](../../specs/010-mobile-access-continuity/contracts/interactions.md#fr-005) | T019 · T017 · T021 · T022 |
| [010-US3-P35-14-P35.1](../../openspec/changes/define-mobile-access-continuity/specs/mobile-access-continuity/spec.md#scenario-p35-14-communicate-travel-status-privately) · [View](../../requirements/mobile-design-catalog.md#31-travel-mode) | Name each toggle and announce the selected count. Return focus to the initiating vault after a detail sheet closes. | US3 · SC-003 · [FR-005](../../specs/010-mobile-access-continuity/contracts/interactions.md#fr-005) | T019 · T017 · T021 · T022 |

[Screen index](#screen-index)

### Screen P35.2

**Trip review** · Suggested label “Review this trip”

Back or dismissal preserves existing access and copies. Recheck the entire comparison if authority, pending work or selections change.

| Combination and visual | Observable result for this screen | Story and checks | Tasks |
| --- | --- | --- | --- |
| [010-US3-P35-01-P35.2](../../openspec/changes/define-mobile-access-continuity/specs/mobile-access-continuity/spec.md#scenario-p35-01-plan-the-trip) · [View](../../requirements/mobile-design-catalog.md#31-travel-mode) | Group what stays available and what will be cleared here. Require explicit consent to both effects. | US3 · SC-003 · [FR-005](../../specs/010-mobile-access-continuity/contracts/interactions.md#fr-005) | T018 · T017 · T021 · T022 |
| [010-US3-P35-04-P35.2](../../openspec/changes/define-mobile-access-continuity/specs/mobile-access-continuity/spec.md#scenario-p35-04-choose-travel-safe-vaults-on-this-phone) · [View](../../requirements/mobile-design-catalog.md#31-travel-mode) | Name this phone and count only currently visible, eligible selections. Make zero remaining vaults explicit. | US3 · SC-003 · [FR-005](../../specs/010-mobile-access-continuity/contracts/interactions.md#fr-005) | T018 · T017 · T021 · T022 |
| [010-US3-P35-05-P35.2](../../openspec/changes/define-mobile-access-continuity/specs/mobile-access-continuity/spec.md#scenario-p35-05-respect-managed-restrictions) · [View](../../requirements/mobile-design-catalog.md#31-travel-mode) | Separate managed policy from this voluntary change. Preserve other members, devices and encrypted online records. | US3 · SC-003 · [FR-005](../../specs/010-mobile-access-continuity/contracts/interactions.md#fr-005) | T018 · T017 · T021 · T022 |
| [010-US3-P35-06-P35.2](../../openspec/changes/define-mobile-access-continuity/specs/mobile-access-continuity/spec.md#scenario-p35-06-review-the-exact-effects-before-activation) · [View](../../requirements/mobile-design-catalog.md#31-travel-mode) | Show included files, pending work, original offline cutoff and online return requirement. Explain that exported files remain outside cleanup. | US3 · SC-003 · [FR-005](../../specs/010-mobile-access-continuity/contracts/interactions.md#fr-005) | T018 · T017 · T021 · T022 |
| [010-US3-P35-07-P35.2](../../openspec/changes/define-mobile-access-continuity/specs/mobile-access-continuity/spec.md#scenario-p35-07-protect-pending-work-before-a-voluntary-trip) · [View](../../requirements/mobile-design-catalog.md#31-travel-mode) | Pause voluntary activation for unsent edits. Offer keeping an eligible vault or resolving the revision in P34, then recompute the review. | US3 · SC-003 · [FR-005](../../specs/010-mobile-access-continuity/contracts/interactions.md#fr-005) | T018 · T017 · T021 · T022 |
| [010-US3-P35-08-P35.2](../../openspec/changes/define-mobile-access-continuity/specs/mobile-access-continuity/spec.md#scenario-p35-08-confirm-activation-and-local-cleanup-separately) · [View](../../requirements/mobile-design-catalog.md#31-travel-mode) | On online confirmation recheck owner, phone, permissions, policy version and reviewed effects. Lock affected views during transition. | US3 · SC-003 · [FR-005](../../specs/010-mobile-access-continuity/contracts/interactions.md#fr-005) | T018 · T017 · T021 · T022 |
| [010-US3-P35-09-P35.2](../../openspec/changes/define-mobile-access-continuity/specs/mobile-access-continuity/spec.md#scenario-p35-09-reconcile-an-interrupted-trip-change) · [View](../../requirements/mobile-design-catalog.md#31-travel-mode) | A lost reply leads to “Checking this trip” for the original request. Disable a second submission. | US3 · SC-003 · [FR-005](../../specs/010-mobile-access-continuity/contracts/interactions.md#fr-005) | T018 · T017 · T021 · T022 |
| [010-US3-P35-11-P35.2](../../openspec/changes/define-mobile-access-continuity/specs/mobile-access-continuity/spec.md#scenario-p35-11-keep-offline-limits-independent) · [View](../../requirements/mobile-design-catalog.md#31-travel-mode) | Show the retained copy’s original deadline and passphrase requirement without promising shared offline access. | US3 · SC-003 · [FR-005](../../specs/010-mobile-access-continuity/contracts/interactions.md#fr-005) | T019 · T017 · T021 · T022 |
| [010-US3-P35-14-P35.2](../../openspec/changes/define-mobile-access-continuity/specs/mobile-access-continuity/spec.md#scenario-p35-14-communicate-travel-status-privately) · [View](../../requirements/mobile-design-catalog.md#31-travel-mode) | Read both sections in order at large text. Give the confirm action the phone’s accessible name. | US3 · SC-003 · [FR-005](../../specs/010-mobile-access-continuity/contracts/interactions.md#fr-005) | T019 · T017 · T021 · T022 |
| [010-US3-P35-15-P35.2](../../openspec/changes/define-mobile-access-continuity/specs/mobile-access-continuity/spec.md#scenario-p35-15-receive-a-travel-exclusion-on-reconnect) · [View](../../requirements/mobile-design-catalog.md#31-travel-mode) | On reconnect enforce any newly effective exclusion before syncing drafts. Replace the outdated comparison with cleanup status. | US3 · SC-003 · [FR-005](../../specs/010-mobile-access-continuity/contracts/interactions.md#fr-005) | T019 · T017 · T021 · T022 |

[Screen index](#screen-index)

### Screen P35.3

**Ready to travel** · Suggested label “Ready to travel”

Reserve readiness for an effective trip and completed local cleanup. Keep excluded names out of receipts and notifications.

| Combination and visual | Observable result for this screen | Story and checks | Tasks |
| --- | --- | --- | --- |
| [010-US3-P35-01-P35.3](../../openspec/changes/define-mobile-access-continuity/specs/mobile-access-continuity/spec.md#scenario-p35-01-plan-the-trip) · [View](../../requirements/mobile-design-catalog.md#31-travel-mode) | Show separate confirmations for the phone restriction and local cleanup before the readiness heading. | US3 · SC-003 · [FR-005](../../specs/010-mobile-access-continuity/contracts/interactions.md#fr-005) | T018 · T017 · T021 · T022 |
| [010-US3-P35-02-P35.3](../../openspec/changes/define-mobile-access-continuity/specs/mobile-access-continuity/spec.md#scenario-p35-02-use-travel-access) · [View](../../requirements/mobile-design-catalog.md#31-travel-mode) | Remove excluded copies and suppress every entry point including search, shortcuts and fill before exposing the restricted list. | US3 · SC-003 · [FR-005](../../specs/010-mobile-access-continuity/contracts/interactions.md#fr-005) | T018 · T017 · T021 · T022 |
| [010-US3-P35-04-P35.3](../../openspec/changes/define-mobile-access-continuity/specs/mobile-access-continuity/spec.md#scenario-p35-04-choose-travel-safe-vaults-on-this-phone) · [View](../../requirements/mobile-design-catalog.md#31-travel-mode) | Confirm the eligible count on this phone only. Safe vaults still require normal unlock. | US3 · SC-003 · [FR-005](../../specs/010-mobile-access-continuity/contracts/interactions.md#fr-005) | T018 · T017 · T021 · T022 |
| [010-US3-P35-08-P35.3](../../openspec/changes/define-mobile-access-continuity/specs/mobile-access-continuity/spec.md#scenario-p35-08-confirm-activation-and-local-cleanup-separately) · [View](../../requirements/mobile-design-catalog.md#31-travel-mode) | Check removal of affected keys, snapshots, attachments, drafts and indexes. Keep unfinished cleanup locked. | US3 · SC-003 · [FR-005](../../specs/010-mobile-access-continuity/contracts/interactions.md#fr-005) | T018 · T017 · T021 · T022 |
| [010-US3-P35-09-P35.3](../../openspec/changes/define-mobile-access-continuity/specs/mobile-access-continuity/spec.md#scenario-p35-09-reconcile-an-interrupted-trip-change) · [View](../../requirements/mobile-design-catalog.md#31-travel-mode) | A known activation survives an unavailable follow-up check. Preserve the restriction while checking any unfinished work. | US3 · SC-003 · [FR-005](../../specs/010-mobile-access-continuity/contracts/interactions.md#fr-005) | T018 · T017 · T021 · T022 |
| [010-US3-P35-10-P35.3](../../openspec/changes/define-mobile-access-continuity/specs/mobile-access-continuity/spec.md#scenario-p35-10-limit-every-route-during-travel) · [View](../../requirements/mobile-design-catalog.md#31-travel-mode) | Open only currently permitted travel-safe entries. An empty set still offers settings and sign-out. | US3 · SC-003 · [FR-005](../../specs/010-mobile-access-continuity/contracts/interactions.md#fr-005) | T019 · T017 · T021 · T022 |
| [010-US3-P35-11-P35.3](../../openspec/changes/define-mobile-access-continuity/specs/mobile-access-continuity/spec.md#scenario-p35-11-keep-offline-limits-independent) · [View](../../requirements/mobile-design-catalog.md#31-travel-mode) | Display the retained Personal deadline unchanged. Shared access continues to require connectivity. | US3 · SC-003 · [FR-005](../../specs/010-mobile-access-continuity/contracts/interactions.md#fr-005) | T019 · T017 · T021 · T022 |
| [010-US3-P35-14-P35.3](../../openspec/changes/define-mobile-access-continuity/specs/mobile-access-continuity/spec.md#scenario-p35-14-communicate-travel-status-privately) · [View](../../requirements/mobile-design-catalog.md#31-travel-mode) | Announce readiness once using text. Describe the phone’s result without implying erasure elsewhere. | US3 · SC-003 · [FR-005](../../specs/010-mobile-access-continuity/contracts/interactions.md#fr-005) | T019 · T017 · T021 · T022 |
| [010-US3-P35-15-P35.3](../../openspec/changes/define-mobile-access-continuity/specs/mobile-access-continuity/spec.md#scenario-p35-15-receive-a-travel-exclusion-on-reconnect) · [View](../../requirements/mobile-design-catalog.md#31-travel-mode) | For reconnect cleanup show a separate completion after queued excluded edits are removed, with no upload. | US3 · SC-003 · [FR-005](../../specs/010-mobile-access-continuity/contracts/interactions.md#fr-005) | T019 · T017 · T021 · T022 |

[Screen index](#screen-index)

### Screen P35.9

**Setup interrupted** · Suggested label “Finish a trip change”

Keep protected views locked while the result is unknown. Check the same owner, phone, policy and request before any repeat.

| Combination and visual | Observable result for this screen | Story and checks | Tasks |
| --- | --- | --- | --- |
| [010-US3-P35-01-P35.9](../../openspec/changes/define-mobile-access-continuity/specs/mobile-access-continuity/spec.md#scenario-p35-01-plan-the-trip) · [View](../../requirements/mobile-design-catalog.md#31-travel-mode) | Name the incomplete stage as activation or local cleanup. Do not show readiness for either failure. | US3 · SC-003 · [FR-005](../../specs/010-mobile-access-continuity/contracts/interactions.md#fr-005) | T018 · T017 · T021 · T022 |
| [010-US3-P35-03-P35.9](../../openspec/changes/define-mobile-access-continuity/specs/mobile-access-continuity/spec.md#scenario-p35-03-end-the-trip) · [View](../../requirements/mobile-design-catalog.md#31-travel-mode) | An uncertain end request keeps the trip restricted until current online confirmation and permission refresh. | US3 · SC-003 · [FR-005](../../specs/010-mobile-access-continuity/contracts/interactions.md#fr-005) | T018 · T017 · T021 · T022 |
| [010-US3-P35-05-P35.9](../../openspec/changes/define-mobile-access-continuity/specs/mobile-access-continuity/spec.md#scenario-p35-05-respect-managed-restrictions) · [View](../../requirements/mobile-design-catalog.md#31-travel-mode) | Retain effective managed limits even if voluntary setup failed. Explain which change is unavailable. | US3 · SC-003 · [FR-005](../../specs/010-mobile-access-continuity/contracts/interactions.md#fr-005) | T018 · T017 · T021 · T022 |
| [010-US3-P35-08-P35.9](../../openspec/changes/define-mobile-access-continuity/specs/mobile-access-continuity/spec.md#scenario-p35-08-confirm-activation-and-local-cleanup-separately) · [View](../../requirements/mobile-design-catalog.md#31-travel-mode) | For confirmed activation retry only unfinished cleanup. Keep excluded data inaccessible throughout. | US3 · SC-003 · [FR-005](../../specs/010-mobile-access-continuity/contracts/interactions.md#fr-005) | T018 · T017 · T021 · T022 |
| [010-US3-P35-09-P35.9](../../openspec/changes/define-mobile-access-continuity/specs/mobile-access-continuity/spec.md#scenario-p35-09-reconcile-an-interrupted-trip-change) · [View](../../requirements/mobile-design-catalog.md#31-travel-mode) | A verified non-commit restores the prior policy and requires a new decision. Ignore replies for older sessions. | US3 · SC-003 · [FR-005](../../specs/010-mobile-access-continuity/contracts/interactions.md#fr-005) | T018 · T017 · T021 · T022 |
| [010-US3-P35-12-P35.9](../../openspec/changes/define-mobile-access-continuity/specs/mobile-access-continuity/spec.md#scenario-p35-12-end-a-trip-with-fresh-online-authority) · [View](../../requirements/mobile-design-catalog.md#31-travel-mode) | After cancellation of return verification offer Keep traveling or a fresh online attempt as the original owner. | US3 · SC-003 · [FR-005](../../specs/010-mobile-access-continuity/contracts/interactions.md#fr-005) | T019 · T017 · T021 · T022 |
| [010-US3-P35-13-P35.9](../../openspec/changes/define-mobile-access-continuity/specs/mobile-access-continuity/spec.md#scenario-p35-13-restore-only-currently-eligible-entries) · [View](../../requirements/mobile-design-catalog.md#31-travel-mode) | A confirmed return with unavailable permissions waits for a current list. Never repopulate from cache. | US3 · SC-003 · [FR-005](../../specs/010-mobile-access-continuity/contracts/interactions.md#fr-005) | T019 · T017 · T021 · T022 |
| [010-US3-P35-14-P35.9](../../openspec/changes/define-mobile-access-continuity/specs/mobile-access-continuity/spec.md#scenario-p35-14-communicate-travel-status-privately) · [View](../../requirements/mobile-design-catalog.md#31-travel-mode) | Announce the unresolved stage and focus the relevant repair action without speaking excluded names. | US3 · SC-003 · [FR-005](../../specs/010-mobile-access-continuity/contracts/interactions.md#fr-005) | T019 · T017 · T021 · T022 |
| [010-US3-P35-15-P35.9](../../openspec/changes/define-mobile-access-continuity/specs/mobile-access-continuity/spec.md#scenario-p35-15-receive-a-travel-exclusion-on-reconnect) · [View](../../requirements/mobile-design-catalog.md#31-travel-mode) | If removal is incomplete on reconnect, suspend disclosure and draft sync. Retry clearing only affected material. | US3 · SC-003 · [FR-005](../../specs/010-mobile-access-continuity/contracts/interactions.md#fr-005) | T019 · T017 · T021 · T022 |

[Screen index](#screen-index)

### Screen P35.4

**My vaults on the trip** · Suggested label “My vaults while traveling”

Apply the trip filter before fetching a list or handling a shortcut. A different unlock, restart or sign-in cannot lift it.

| Combination and visual | Observable result for this screen | Story and checks | Tasks |
| --- | --- | --- | --- |
| [010-US3-P35-02-P35.4](../../openspec/changes/define-mobile-access-continuity/specs/mobile-access-continuity/spec.md#scenario-p35-02-use-travel-access) · [View](../../requirements/mobile-design-catalog.md#31-travel-mode) | Only authorized safe vaults appear. Remove excluded search hits, previews, quick actions, fill candidates and local copies. | US3 · SC-003 · [FR-005](../../specs/010-mobile-access-continuity/contracts/interactions.md#fr-005) | T018 · T017 · T021 · T022 |
| [010-US3-P35-03-P35.4](../../openspec/changes/define-mobile-access-continuity/specs/mobile-access-continuity/spec.md#scenario-p35-03-end-the-trip) · [View](../../requirements/mobile-design-catalog.md#31-travel-mode) | Keep End Travel Mode behind fresh online verification even for an empty list. | US3 · SC-003 · [FR-005](../../specs/010-mobile-access-continuity/contracts/interactions.md#fr-005) | T018 · T017 · T021 · T022 |
| [010-US3-P35-04-P35.4](../../openspec/changes/define-mobile-access-continuity/specs/mobile-access-continuity/spec.md#scenario-p35-04-choose-travel-safe-vaults-on-this-phone) · [View](../../requirements/mobile-design-catalog.md#31-travel-mode) | Show locked eligible entries and label prepared Personal versus shared online-only access. | US3 · SC-003 · [FR-005](../../specs/010-mobile-access-continuity/contracts/interactions.md#fr-005) | T018 · T017 · T021 · T022 |
| [010-US3-P35-10-P35.4](../../openspec/changes/define-mobile-access-continuity/specs/mobile-access-continuity/spec.md#scenario-p35-10-limit-every-route-during-travel) · [View](../../requirements/mobile-design-catalog.md#31-travel-mode) | Intersect safe choices, live rights and policy. With zero matches retain settings and sign-out without hidden totals. | US3 · SC-003 · [FR-005](../../specs/010-mobile-access-continuity/contracts/interactions.md#fr-005) | T019 · T017 · T021 · T022 |
| [010-US3-P35-11-P35.4](../../openspec/changes/define-mobile-access-continuity/specs/mobile-access-continuity/spec.md#scenario-p35-11-keep-offline-limits-independent) · [View](../../requirements/mobile-design-catalog.md#31-travel-mode) | Require the Personal passphrase for a valid prepared copy. Lock at the original deadline or earlier policy limit. | US3 · SC-003 · [FR-005](../../specs/010-mobile-access-continuity/contracts/interactions.md#fr-005) | T019 · T017 · T021 · T022 |
| [010-US3-P35-12-P35.4](../../openspec/changes/define-mobile-access-continuity/specs/mobile-access-continuity/spec.md#scenario-p35-12-end-a-trip-with-fresh-online-authority) · [View](../../requirements/mobile-design-catalog.md#31-travel-mode) | The verified-device shield opens device status only. It grants no authority to end the trip. | US3 · SC-003 · [FR-005](../../specs/010-mobile-access-continuity/contracts/interactions.md#fr-005) | T019 · T017 · T021 · T022 |
| [010-US3-P35-13-P35.4](../../openspec/changes/define-mobile-access-continuity/specs/mobile-access-continuity/spec.md#scenario-p35-13-restore-only-currently-eligible-entries) · [View](../../requirements/mobile-design-catalog.md#31-travel-mode) | On observed revocation immediately remove the old reference. A safe designation cannot restore membership. | US3 · SC-003 · [FR-005](../../specs/010-mobile-access-continuity/contracts/interactions.md#fr-005) | T019 · T017 · T021 · T022 |
| [010-US3-P35-14-P35.4](../../openspec/changes/define-mobile-access-continuity/specs/mobile-access-continuity/spec.md#scenario-p35-14-communicate-travel-status-privately) · [View](../../requirements/mobile-design-catalog.md#31-travel-mode) | Use a text trip banner and accessible status per row. Keep excluded names out of activity history. | US3 · SC-003 · [FR-005](../../specs/010-mobile-access-continuity/contracts/interactions.md#fr-005) | T019 · T017 · T021 · T022 |
| [010-US3-P35-15-P35.4](../../openspec/changes/define-mobile-access-continuity/specs/mobile-access-continuity/spec.md#scenario-p35-15-receive-a-travel-exclusion-on-reconnect) · [View](../../requirements/mobile-design-catalog.md#31-travel-mode) | Check restrictions before sending any queued change on reconnect. Suppress excluded work pending removal. | US3 · SC-003 · [FR-005](../../specs/010-mobile-access-continuity/contracts/interactions.md#fr-005) | T019 · T017 · T021 · T022 |

[Screen index](#screen-index)

### Screen P35.7

**Offline return** · Suggested label “Connect to end Travel Mode”

A network change never authorizes return. Preserve the trip and provide an explicit retry once online.

| Combination and visual | Observable result for this screen | Story and checks | Tasks |
| --- | --- | --- | --- |
| [010-US3-P35-02-P35.7](../../openspec/changes/define-mobile-access-continuity/specs/mobile-access-continuity/spec.md#scenario-p35-02-use-travel-access) · [View](../../requirements/mobile-design-catalog.md#31-travel-mode) | Allow only a retained eligible Personal copy within its existing limits. Keep excluded material absent. | US3 · SC-003 · [FR-005](../../specs/010-mobile-access-continuity/contracts/interactions.md#fr-005) | T018 · T017 · T021 · T022 |
| [010-US3-P35-03-P35.7](../../openspec/changes/define-mobile-access-continuity/specs/mobile-access-continuity/spec.md#scenario-p35-03-end-the-trip) · [View](../../requirements/mobile-design-catalog.md#31-travel-mode) | Explain that offline verification cannot restore hidden entries and offer Keep traveling. | US3 · SC-003 · [FR-005](../../specs/010-mobile-access-continuity/contracts/interactions.md#fr-005) | T018 · T017 · T021 · T022 |
| [010-US3-P35-10-P35.7](../../openspec/changes/define-mobile-access-continuity/specs/mobile-access-continuity/spec.md#scenario-p35-10-limit-every-route-during-travel) · [View](../../requirements/mobile-design-catalog.md#31-travel-mode) | Block cached and deep-linked excluded content before lookup, including while reconnecting. | US3 · SC-003 · [FR-005](../../specs/010-mobile-access-continuity/contracts/interactions.md#fr-005) | T019 · T017 · T021 · T022 |
| [010-US3-P35-11-P35.7](../../openspec/changes/define-mobile-access-continuity/specs/mobile-access-continuity/spec.md#scenario-p35-11-keep-offline-limits-independent) · [View](../../requirements/mobile-design-catalog.md#31-travel-mode) | Keep the original expiry and five-minute idle lock or stricter limit. Reconnecting sends no edit and unlocks nothing. | US3 · SC-003 · [FR-005](../../specs/010-mobile-access-continuity/contracts/interactions.md#fr-005) | T019 · T017 · T021 · T022 |
| [010-US3-P35-12-P35.7](../../openspec/changes/define-mobile-access-continuity/specs/mobile-access-continuity/spec.md#scenario-p35-12-end-a-trip-with-fresh-online-authority) · [View](../../requirements/mobile-design-catalog.md#31-travel-mode) | When online offer fresh sign-in for the same account. Local phone verification cannot substitute. | US3 · SC-003 · [FR-005](../../specs/010-mobile-access-continuity/contracts/interactions.md#fr-005) | T019 · T017 · T021 · T022 |
| [010-US3-P35-15-P35.7](../../openspec/changes/define-mobile-access-continuity/specs/mobile-access-continuity/spec.md#scenario-p35-15-receive-a-travel-exclusion-on-reconnect) · [View](../../requirements/mobile-design-catalog.md#31-travel-mode) | Apply an exclusion received at reconnect before conflict handling. Discard affected drafts and show cleanup separately. | US3 · SC-003 · [FR-005](../../specs/010-mobile-access-continuity/contracts/interactions.md#fr-005) | T019 · T017 · T021 · T022 |

[Screen index](#screen-index)

### Screen P35.5

**End Travel Mode** · Suggested label “End Travel Mode”

Keep traveling cancels cleanly. A different account, local biometric or expired challenge leaves restrictions effective.

| Combination and visual | Observable result for this screen | Story and checks | Tasks |
| --- | --- | --- | --- |
| [010-US3-P35-03-P35.5](../../openspec/changes/define-mobile-access-continuity/specs/mobile-access-continuity/spec.md#scenario-p35-03-end-the-trip) · [View](../../requirements/mobile-design-catalog.md#31-travel-mode) | Require online identity proof and a fresh access list before restoring any entry. | US3 · SC-003 · [FR-005](../../specs/010-mobile-access-continuity/contracts/interactions.md#fr-005) | T018 · T017 · T021 · T022 |
| [010-US3-P35-09-P35.5](../../openspec/changes/define-mobile-access-continuity/specs/mobile-access-continuity/spec.md#scenario-p35-09-reconcile-an-interrupted-trip-change) · [View](../../requirements/mobile-design-catalog.md#31-travel-mode) | If the return reply disappears, check this end request without submitting a second one. | US3 · SC-003 · [FR-005](../../specs/010-mobile-access-continuity/contracts/interactions.md#fr-005) | T018 · T017 · T021 · T022 |
| [010-US3-P35-11-P35.5](../../openspec/changes/define-mobile-access-continuity/specs/mobile-access-continuity/spec.md#scenario-p35-11-keep-offline-limits-independent) · [View](../../requirements/mobile-design-catalog.md#31-travel-mode) | Explain that ending a trip cannot extend or recreate an offline copy. | US3 · SC-003 · [FR-005](../../specs/010-mobile-access-continuity/contracts/interactions.md#fr-005) | T019 · T017 · T021 · T022 |
| [010-US3-P35-12-P35.5](../../openspec/changes/define-mobile-access-continuity/specs/mobile-access-continuity/spec.md#scenario-p35-12-end-a-trip-with-fresh-online-authority) · [View](../../requirements/mobile-design-catalog.md#31-travel-mode) | Ask the original owner to sign in again. Time, location and an existing session are insufficient. | US3 · SC-003 · [FR-005](../../specs/010-mobile-access-continuity/contracts/interactions.md#fr-005) | T019 · T017 · T021 · T022 |
| [010-US3-P35-13-P35.5](../../openspec/changes/define-mobile-access-continuity/specs/mobile-access-continuity/spec.md#scenario-p35-13-restore-only-currently-eligible-entries) · [View](../../requirements/mobile-design-catalog.md#31-travel-mode) | Preview a locked list based on current rights. Omit any promise that all previous vaults will return. | US3 · SC-003 · [FR-005](../../specs/010-mobile-access-continuity/contracts/interactions.md#fr-005) | T019 · T017 · T021 · T022 |
| [010-US3-P35-14-P35.5](../../openspec/changes/define-mobile-access-continuity/specs/mobile-access-continuity/spec.md#scenario-p35-14-communicate-travel-status-privately) · [View](../../requirements/mobile-design-catalog.md#31-travel-mode) | Keep both actions reachable at enlarged text and return focus to the trip control on cancel. | US3 · SC-003 · [FR-005](../../specs/010-mobile-access-continuity/contracts/interactions.md#fr-005) | T019 · T017 · T021 · T022 |

[Screen index](#screen-index)

### Screen P35.6

**Access restored** · Suggested label “Review restored access”

Require a confirmed return and current authorization. Never restore a prior draft, enrollment or withdrawn right from the trip snapshot.

| Combination and visual | Observable result for this screen | Story and checks | Tasks |
| --- | --- | --- | --- |
| [010-US3-P35-03-P35.6](../../openspec/changes/define-mobile-access-continuity/specs/mobile-access-continuity/spec.md#scenario-p35-03-end-the-trip) · [View](../../requirements/mobile-design-catalog.md#31-travel-mode) | Rebuild My vaults from current permissions and show every eligible entry locked. | US3 · SC-003 · [FR-005](../../specs/010-mobile-access-continuity/contracts/interactions.md#fr-005) | T018 · T017 · T021 · T022 |
| [010-US3-P35-05-P35.6](../../openspec/changes/define-mobile-access-continuity/specs/mobile-access-continuity/spec.md#scenario-p35-05-respect-managed-restrictions) · [View](../../requirements/mobile-design-catalog.md#31-travel-mode) | Retain any managed exclusions after the personal trip ends. Disclose no protected names. | US3 · SC-003 · [FR-005](../../specs/010-mobile-access-continuity/contracts/interactions.md#fr-005) | T018 · T017 · T021 · T022 |
| [010-US3-P35-09-P35.6](../../openspec/changes/define-mobile-access-continuity/specs/mobile-access-continuity/spec.md#scenario-p35-09-reconcile-an-interrupted-trip-change) · [View](../../requirements/mobile-design-catalog.md#31-travel-mode) | Match a recovered success to the original return before loading the current directory once. | US3 · SC-003 · [FR-005](../../specs/010-mobile-access-continuity/contracts/interactions.md#fr-005) | T018 · T017 · T021 · T022 |
| [010-US3-P35-10-P35.6](../../openspec/changes/define-mobile-access-continuity/specs/mobile-access-continuity/spec.md#scenario-p35-10-limit-every-route-during-travel) · [View](../../requirements/mobile-design-catalog.md#31-travel-mode) | Retire prior deep links and cached suggestions. Require ordinary unlock for each restored vault. | US3 · SC-003 · [FR-005](../../specs/010-mobile-access-continuity/contracts/interactions.md#fr-005) | T019 · T017 · T021 · T022 |
| [010-US3-P35-11-P35.6](../../openspec/changes/define-mobile-access-continuity/specs/mobile-access-continuity/spec.md#scenario-p35-11-keep-offline-limits-independent) · [View](../../requirements/mobile-design-catalog.md#31-travel-mode) | Keep an eligible retained copy’s existing cutoff. Offer new P34 setup for a removed copy. | US3 · SC-003 · [FR-005](../../specs/010-mobile-access-continuity/contracts/interactions.md#fr-005) | T019 · T017 · T021 · T022 |
| [010-US3-P35-12-P35.6](../../openspec/changes/define-mobile-access-continuity/specs/mobile-access-continuity/spec.md#scenario-p35-12-end-a-trip-with-fresh-online-authority) · [View](../../requirements/mobile-design-catalog.md#31-travel-mode) | Show account verification as complete while vault contents remain locked. | US3 · SC-003 · [FR-005](../../specs/010-mobile-access-continuity/contracts/interactions.md#fr-005) | T019 · T017 · T021 · T022 |
| [010-US3-P35-13-P35.6](../../openspec/changes/define-mobile-access-continuity/specs/mobile-access-continuity/spec.md#scenario-p35-13-restore-only-currently-eligible-entries) · [View](../../requirements/mobile-design-catalog.md#31-travel-mode) | Report changed eligibility without restoring removed membership, device rights or drafts. Leave online versions untouched. | US3 · SC-003 · [FR-005](../../specs/010-mobile-access-continuity/contracts/interactions.md#fr-005) | T019 · T017 · T021 · T022 |
| [010-US3-P35-14-P35.6](../../openspec/changes/define-mobile-access-continuity/specs/mobile-access-continuity/spec.md#scenario-p35-14-communicate-travel-status-privately) · [View](../../requirements/mobile-design-catalog.md#31-travel-mode) | Announce only the available count and next action on this phone. Never publish an excluded list. | US3 · SC-003 · [FR-005](../../specs/010-mobile-access-continuity/contracts/interactions.md#fr-005) | T019 · T017 · T021 · T022 |

[Screen index](#screen-index)

### Screen P35.8

**Access changed** · Suggested label “Access has changed”

Do not name inaccessible vaults. Keep unaffected authorized work separate and link only to actions the owner can still take.

| Combination and visual | Observable result for this screen | Story and checks | Tasks |
| --- | --- | --- | --- |
| [010-US3-P35-03-P35.8](../../openspec/changes/define-mobile-access-continuity/specs/mobile-access-continuity/spec.md#scenario-p35-03-end-the-trip) · [View](../../requirements/mobile-design-catalog.md#31-travel-mode) | If online verification failed, distinguish a continuing trip from a confirmed return with fewer entries. | US3 · SC-003 · [FR-005](../../specs/010-mobile-access-continuity/contracts/interactions.md#fr-005) | T018 · T017 · T021 · T022 |
| [010-US3-P35-05-P35.8](../../openspec/changes/define-mobile-access-continuity/specs/mobile-access-continuity/spec.md#scenario-p35-05-respect-managed-restrictions) · [View](../../requirements/mobile-design-catalog.md#31-travel-mode) | Explain the applicable managed restriction without offering a bypass or changing another device. | US3 · SC-003 · [FR-005](../../specs/010-mobile-access-continuity/contracts/interactions.md#fr-005) | T018 · T017 · T021 · T022 |
| [010-US3-P35-13-P35.8](../../openspec/changes/define-mobile-access-continuity/specs/mobile-access-continuity/spec.md#scenario-p35-13-restore-only-currently-eligible-entries) · [View](../../requirements/mobile-design-catalog.md#31-travel-mode) | Remove obsolete references. Offer a current permission review or fresh offline setup only where eligible. | US3 · SC-003 · [FR-005](../../specs/010-mobile-access-continuity/contracts/interactions.md#fr-005) | T019 · T017 · T021 · T022 |
| [010-US3-P35-14-P35.8](../../openspec/changes/define-mobile-access-continuity/specs/mobile-access-continuity/spec.md#scenario-p35-14-communicate-travel-status-privately) · [View](../../requirements/mobile-design-catalog.md#31-travel-mode) | Use a neutral change notice and restore focus to the allowed list, including its empty state. | US3 · SC-003 · [FR-005](../../specs/010-mobile-access-continuity/contracts/interactions.md#fr-005) | T019 · T017 · T021 · T022 |
| [010-US3-P35-15-P35.8](../../openspec/changes/define-mobile-access-continuity/specs/mobile-access-continuity/spec.md#scenario-p35-15-receive-a-travel-exclusion-on-reconnect) · [View](../../requirements/mobile-design-catalog.md#31-travel-mode) | Report local exclusion cleanup independently. Require a new online return check and fresh enrollment for removed copies. | US3 · SC-003 · [FR-005](../../specs/010-mobile-access-continuity/contracts/interactions.md#fr-005) | T019 · T017 · T021 · T022 |

[Screen index](#screen-index)
