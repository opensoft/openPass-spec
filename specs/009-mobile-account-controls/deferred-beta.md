# 009 · Account exit, offline exposure and private alerts

**openPass · Beta 06 · Design approved by Brett · Delivery deferred · 2026-12-29**

[Joint decisions](../../requirements/mobile-deferred-beta.md#decisions) · [OpenSpec design](../../openspec/changes/define-mobile-account-controls/design.md#deferred-beta-review) · [Requirements](spec.md) · [Plan](plan.md) · [Acceptance](acceptance.md) · [Tasks](tasks.md) · [Scope](delivery-scope.md)

Keep ownership, account trust, session location and notification delivery as separate decisions. A saved preference may differ from what the phone permits.

**Predecessors** · [004](../004-mobile-onboarding/delivery-baseline.md), [007](../007-mobile-sharing/delivery-baseline.md), [008](../008-mobile-data-portability/delivery-baseline.md)

Use the signed-in account from 004. A 007 grant, 008 export or 011 ownership transfer settles only its own effect. Carry offline uncertainty to 010. Preserve D1 for final deletion and retained records.

**What stays separate.** P27.10 can show a prerequisite even while final deletion is unavailable. Distinguish a confirmed transfer from the coverage check required for exit. A late device result never establishes current offline cleanup.

## Screen index

22 deferred combinations · 15 scenarios · 7 source previews. Each review uses fictional inputs. Brett approved the suggested labels and expected outcomes for design and specification only. Every client remains outside delivery for these rows.

| Preview | Suggested label | Rows | Destination |
| --- | --- | ---: | --- |
| [P27.10 · Ownership handoff](#screen-p2710) | Review responsibilities before leaving | 5 | P27.10 · openPass |
| [P28.10 · Offline status](#screen-p2810) | What this phone may still access | 4 | P28.10 · openPass |
| [P29.3 · By location](#screen-p293) | Group sessions by approximate location | 2 | P29.3 · openPass |
| [P29.5 · Location estimate](#screen-p295) | How location is estimated | 2 | P29.5 · openPass |
| [P30.8 · Notification settings](#screen-p308) | Preview notification settings | 3 | P30.8 · openPass |
| [P30.9 · Delivery options](#screen-p309) | Check delivery on this device | 3 | P30.9 · openPass |
| [P30.10 · Quiet hours](#screen-p3010) | Preview quiet hours | 3 | P30.10 · openPass |

## How to read the checks

The combination ID links to the adopted scenario and its trigger. Apply the stated outcome on this screen only. The task order in each row is rule, view, flow, then feature close. A second criterion indicates an additional check. It adds no scenario. See the [row register](../../requirements/mobile-deferred-beta.csv) for exact source lines and return owners.

**When interrupted.** Require current ownership and administrator information, authoritative registration results and per-client permission reporting. Keep company-specific controls unavailable pending the Future roster. A policy-approved manual route can still be explained. Return focus to the initiating control or a safe heading. Announce changes once in text, without reading protected values. On lost authority, redact the view and discard stale consent. Check the original operation before any retry.

### Screen P27.10

**Ownership handoff** · Suggested label “Review responsibilities before leaving”

Incomplete ownership checks block voluntary closure. “Keep my account” exits safely and preserves completed transfers.

| Combination and visual | Observable result for this screen | Story and checks | Tasks |
| --- | --- | --- | --- |
| [009-US3-P27-15-P27.10](../../openspec/changes/define-mobile-account-controls/specs/mobile-account-controls/spec.md#scenario-p27-15-resolve-each-ownership-obligation) · [View](../../requirements/mobile-design-catalog.md#34-account-and-settings) | List each household and company by name. Require a current eligible organizer or admin, fresh owner proof and separate successor acceptance before clearing each obligation. | US3 · SC-003 · [FR-001](../../specs/009-mobile-account-controls/contracts/interactions.md#fr-001) | T017 · T018 · T020 · T021 |
| [009-US3-P27-16-P27.10](../../openspec/changes/define-mobile-account-controls/specs/mobile-account-controls/spec.md#scenario-p27-16-preserve-company-admin-coverage-on-exit) · [View](../../requirements/mobile-design-catalog.md#34-account-and-settings) | If the departing person becomes the sole remaining non-owner admin, require the new owner to confirm another eligible admin. Never appoint silently or delay mandatory revocation. | US3 · SC-003 · [FR-001](../../specs/009-mobile-account-controls/contracts/interactions.md#fr-001) | T017 · T018 · T020 · T021 |
| [009-US1-P27-19-P27.10](../../openspec/changes/define-mobile-account-controls/specs/mobile-account-controls/spec.md#scenario-p27-19-keep-settings-private-and-accessible) · [View](../../requirements/mobile-design-catalog.md#34-account-and-settings) | Return focus to the changed obligation. On account switch or lock, clear sensitive drafts and announce only a safe status. | US1 · SC-001 · [FR-001](../../specs/009-mobile-account-controls/contracts/interactions.md#fr-001) | T007 · T006 · T010 · T021 |
| [009-US3-P27-23-P27.10](../../openspec/changes/define-mobile-account-controls/specs/mobile-account-controls/spec.md#scenario-p27-23-handle-an-unavailable-ownership-check) · [View](../../requirements/mobile-design-catalog.md#34-account-and-settings) | Mark a partial directory “Ownership check incomplete”. Offer retry or an authorized management route without reporting zero obligations. | US3 · SC-003 · [FR-001](../../specs/009-mobile-account-controls/contracts/interactions.md#fr-001) | T017 · T018 · T020 · T021 |
| [009-US3-P27-03-P27.10](../../openspec/changes/define-mobile-account-controls/specs/mobile-account-controls/spec.md#scenario-p27-03-review-account-deletion) · [View](../../requirements/mobile-design-catalog.md#34-account-and-settings) | Separate loss, retention and outstanding scopes on the checklist. Returning from transfer requires a new deletion decision. | US3 · SC-003 · [FR-001](../../specs/009-mobile-account-controls/contracts/interactions.md#fr-001) | T017 · T018 · T020 · T021 |

[Screen index](#screen-index)

### Screen P28.10

**Offline status** · Suggested label “What this phone may still access”

Show a separate deadline or “Last deadline unknown”. Never imply an offline copy was wiped.

| Combination and visual | Observable result for this screen | Story and checks | Tasks |
| --- | --- | --- | --- |
| [009-US1-P28-12-P28.10](../../openspec/changes/define-mobile-account-controls/specs/mobile-account-controls/spec.md#scenario-p28-12-remove-an-account-device-deliberately) · [View](../../requirements/mobile-design-catalog.md#29-trusted-devices) | Name the exact registration, permissions and sessions before fresh verification. Local sign-out is a separate choice. Back leaves access unchanged. | US1 · SC-001 · [FR-002](../../specs/009-mobile-account-controls/contracts/interactions.md#fr-002) | T009 · T006 · T010 · T021 |
| [009-US1-P28-13-P28.10](../../openspec/changes/define-mobile-account-controls/specs/mobile-account-controls/spec.md#scenario-p28-13-reconcile-uncertain-device-changes) · [View](../../requirements/mobile-design-catalog.md#29-trusted-devices) | Suppress late results for a changed account or target. Offer a read-only authorized status check before allowing a new decision. | US1 · SC-001 · [FR-002](../../specs/009-mobile-account-controls/contracts/interactions.md#fr-002) | T009 · T006 · T010 · T021 |
| [009-US1-P28-14-P28.10](../../openspec/changes/define-mobile-account-controls/specs/mobile-account-controls/spec.md#scenario-p28-14-report-offline-exposure-separately) · [View](../../requirements/mobile-design-catalog.md#29-trusted-devices) | Explain that only an already prepared Personal copy may last until reconnect or expiry, at most 24 hours from authorized refresh. Inspection cannot extend it. | US1 · SC-001 · [FR-002](../../specs/009-mobile-account-controls/contracts/interactions.md#fr-002) | T009 · T006 · T010 · T021 |
| [009-US1-P28-04-P28.10](../../openspec/changes/define-mobile-account-controls/specs/mobile-account-controls/spec.md#scenario-p28-04-revoke-account-trust) · [View](../../requirements/mobile-design-catalog.md#29-trusted-devices) | Distinguish revoked trust, ended sessions and possible residual access. Reuse requires fresh registration, without altering saved items or other devices. | US1 · SC-001 · [FR-002](../../specs/009-mobile-account-controls/contracts/interactions.md#fr-002) | T008 · T006 · T010 · T021 |

[Screen index](#screen-index)

### Screen P29.3

**By location** · Suggested label “Group sessions by approximate location”

Unknown locations stay in the list. A region alone cannot establish compromise or authorize sign-out.

| Combination and visual | Observable result for this screen | Story and checks | Tasks |
| --- | --- | --- | --- |
| [009-US2-P29-01-P29.3](../../openspec/changes/define-mobile-account-controls/specs/mobile-account-controls/spec.md#scenario-p29-01-identify-a-session) · [View](../../requirements/mobile-previews/35-03.png) | Identify this phone and current session status. Keep old attempts separate from active sessions grouped by estimated region. | US2 · SC-002 · [FR-003](../../specs/009-mobile-account-controls/contracts/interactions.md#fr-003) | T012 · T013 · T015 · T021 |
| [009-US2-P29-05-P29.3](../../openspec/changes/define-mobile-account-controls/specs/mobile-account-controls/spec.md#scenario-p29-05-disambiguate-devices-and-estimates) · [View](../../requirements/mobile-previews/35-03.png) | Distinguish two identical device names with safe device and activity times. Allow the same session review without a map. | US2 · SC-002 · [FR-003](../../specs/009-mobile-account-controls/contracts/interactions.md#fr-003) | T012 · T013 · T015 · T021 |

[Screen index](#screen-index)

### Screen P29.5

**Location estimate** · Suggested label “How location is estimated”

If the estimate is missing, retain the session detail and time. Never invent coordinates.

| Combination and visual | Observable result for this screen | Story and checks | Tasks |
| --- | --- | --- | --- |
| [009-US2-P29-01-P29.5](../../openspec/changes/define-mobile-account-controls/specs/mobile-account-controls/spec.md#scenario-p29-01-identify-a-session) · [View](../../requirements/mobile-previews/35-05.png) | Show “Approximate” or “Unknown” beside the location for this session, independent of its last activity. | US2 · SC-002 · [FR-003](../../specs/009-mobile-account-controls/contracts/interactions.md#fr-003) | T012 · T013 · T015 · T021 |
| [009-US2-P29-05-P29.5](../../openspec/changes/define-mobile-account-controls/specs/mobile-account-controls/spec.md#scenario-p29-05-disambiguate-devices-and-estimates) · [View](../../requirements/mobile-previews/35-05.png) | Explain that a location change is one signal only. Return to the same identified session for any separately authorized action. | US2 · SC-002 · [FR-003](../../specs/009-mobile-account-controls/contracts/interactions.md#fr-003) | T012 · T013 · T015 · T021 |

[Screen index](#screen-index)

### Screen P30.8

**Notification settings** · Suggested label “Preview notification settings”

Cancel leaves the saved preferences intact. Required security email remains available regardless of optional push.

| Combination and visual | Observable result for this screen | Story and checks | Tasks |
| --- | --- | --- | --- |
| [009-US2-P30-11-P30.8](../../openspec/changes/define-mobile-account-controls/specs/mobile-account-controls/spec.md#scenario-p30-11-follow-a-stale-private-alert) · [View](../../requirements/mobile-previews/36-08.png) | Authenticate before opening private alert details. A stale link cannot reissue a decision from notification history. | US2 · SC-002 · [FR-004](../../specs/009-mobile-account-controls/contracts/interactions.md#fr-004) | T014 · T013 · T015 · T021 |
| [009-US2-P30-02-P30.8](../../openspec/changes/define-mobile-account-controls/specs/mobile-account-controls/spec.md#scenario-p30-02-manage-delivery) · [View](../../requirements/mobile-previews/36-08.png) | Start optional push off and public text generic. Name mandatory categories before presenting choices. | US2 · SC-002 · [FR-004](../../specs/009-mobile-account-controls/contracts/interactions.md#fr-004) | T014 · T013 · T015 · T021 |
| [009-US2-P30-08-P30.8](../../openspec/changes/define-mobile-account-controls/specs/mobile-account-controls/spec.md#scenario-p30-08-report-effective-delivery) · [View](../../requirements/mobile-previews/36-08.png) | Reuse the Account preferences record. Distinguish saved choices from effective delivery when permission is blocked. | US2 · SC-002 · [FR-004](../../specs/009-mobile-account-controls/contracts/interactions.md#fr-004) | T014 · T013 · T015 · T021 |

[Screen index](#screen-index)

### Screen P30.9

**Delivery options** · Suggested label “Check delivery on this device”

On return from system settings read the actual permission again. A denied permission cannot disable required email.

| Combination and visual | Observable result for this screen | Story and checks | Tasks |
| --- | --- | --- | --- |
| [009-US2-P30-11-P30.9](../../openspec/changes/define-mobile-account-controls/specs/mobile-account-controls/spec.md#scenario-p30-11-follow-a-stale-private-alert) · [View](../../requirements/mobile-previews/36-09.png) | If the alert concerns another account, suppress details. For an ended session show the current result without offering sign-out again. | US2 · SC-002 · [FR-004](../../specs/009-mobile-account-controls/contracts/interactions.md#fr-004) | T014 · T013 · T015 · T021 |
| [009-US2-P30-02-P30.9](../../openspec/changes/define-mobile-account-controls/specs/mobile-account-controls/spec.md#scenario-p30-02-manage-delivery) · [View](../../requirements/mobile-previews/36-09.png) | Preview each channel with safe lock-screen text. No code, credential or private item name belongs in the example. | US2 · SC-002 · [FR-004](../../specs/009-mobile-account-controls/contracts/interactions.md#fr-004) | T014 · T013 · T015 · T021 |
| [009-US2-P30-08-P30.9](../../openspec/changes/define-mobile-account-controls/specs/mobile-account-controls/spec.md#scenario-p30-08-report-effective-delivery) · [View](../../requirements/mobile-previews/36-09.png) | Label a requested but blocked channel “Saved · Blocked by phone”. Offer system settings without claiming delivery. | US2 · SC-002 · [FR-004](../../specs/009-mobile-account-controls/contracts/interactions.md#fr-004) | T014 · T013 · T015 · T021 |

[Screen index](#screen-index)

### Screen P30.10

**Quiet hours** · Suggested label “Preview quiet hours”

Keep time-sensitive security actions and mandatory channels independent of optional notification schedules.

| Combination and visual | Observable result for this screen | Story and checks | Tasks |
| --- | --- | --- | --- |
| [009-US2-P30-11-P30.10](../../openspec/changes/define-mobile-account-controls/specs/mobile-account-controls/spec.md#scenario-p30-11-follow-a-stale-private-alert) · [View](../../requirements/mobile-previews/36-10.png) | Revalidate the target after delayed delivery. Suppress a wrong-account alert and route an ended session to its current state. | US2 · SC-002 · [FR-004](../../specs/009-mobile-account-controls/contracts/interactions.md#fr-004) | T014 · T013 · T015 · T021 |
| [009-US2-P30-02-P30.10](../../openspec/changes/define-mobile-account-controls/specs/mobile-account-controls/spec.md#scenario-p30-02-manage-delivery) · [View](../../requirements/mobile-previews/36-10.png) | Show the effective muted interval and exceptions before Save. Discard a cancelled preview without altering current delivery. | US2 · SC-002 · [FR-004](../../specs/009-mobile-account-controls/contracts/interactions.md#fr-004) | T014 · T013 · T015 · T021 |
| [009-US2-P30-09-P30.10](../../openspec/changes/define-mobile-account-controls/specs/mobile-account-controls/spec.md#scenario-p30-09-preview-quiet-delivery) · [View](../../requirements/mobile-previews/36-10.png) | Show local dates, time zone and overnight rollover. Quiet hours do not move a security deadline. Keep a locked preview generic. | US2 · SC-002 · [FR-004](../../specs/009-mobile-account-controls/contracts/interactions.md#fr-004) | T014 · T013 · T015 · T021 |

[Screen index](#screen-index)
