# 010 · Offline Personal and lost-device limits

**openPass · Beta 07 · Design approved by Brett · Delivery deferred · 2026-12-29**

[Joint decisions](../../requirements/mobile-deferred-beta.md#decisions) · [OpenSpec design](../../openspec/changes/define-mobile-access-continuity/design.md#deferred-beta-review) · [Requirements](spec.md) · [Plan](plan.md) · [Acceptance](acceptance.md) · [Tasks](tasks.md) · [Scope](delivery-scope.md)

Separate connection, enrollment, vault lock and time remaining. Recommend explicit selection on each phone with a maximum of 24 hours from its last successful authorized refresh, shortened by policy.

**Predecessors** · [004](../004-mobile-onboarding/delivery-baseline.md), [005](../005-mobile-vault-items/delivery-baseline.md), [008](../008-mobile-data-portability/delivery-baseline.md), [009](../009-mobile-account-controls/delivery-baseline.md)

Receive the menu from 004 and the device status from 009. Keep the 008 comparison separate from synchronization. Apply travel cleanup only on the effective P35 restriction. Do not infer that travel has been selected for delivery.

**What stays separate.** P34-01 on P02.16 checks the receiving behavior from the 004 menu. Review P34.1 independently. Treat recovery kit activation, phone trust, the offline lease and travel exclusion as separate decisions. The stricter effective restriction applies.

## Screen index

73 deferred combinations · 18 scenarios · 12 source previews. Each review uses fictional inputs. Brett approved the suggested labels and expected outcomes for design and specification only. Every client remains outside delivery for these rows.

| Preview | Suggested label | Rows | Destination |
| --- | --- | ---: | --- |
| [P02.16 · Offline mode](#screen-p0216) | View Offline Mode | 1 | P34.1 · openPass |
| [P32.7 · Offline copies](#screen-p327) | Review remaining access on the missing phone | 3 | P32.7 · openPass |
| [P34.1 · Offline Mode](#screen-p341) | Prepare this phone | 7 | P34.1 · openPass |
| [P34.2 · Choose items](#screen-p342) | Choose Personal items | 6 | P34.2 · openPass |
| [P34.3 · Ready on this phone](#screen-p343) | Check what is ready on this phone | 12 | P34.3 · openPass |
| [P34.4 · Offline unlock](#screen-p344) | Unlock the prepared copy | 7 | P34.4 · openPass |
| [P34.5 · Personal offline](#screen-p345) | Use Personal offline | 8 | P34.5 · openPass |
| [P34.6 · Expires soon](#screen-p346) | Reconnect before this copy expires | 7 | P34.6 · openPass |
| [P34.7 · Expired](#screen-p347) | Reconnect to refresh | 5 | P34.7 · openPass |
| [P34.8 · Back online](#screen-p348) | Review changes after reconnecting | 8 | P34.8 · openPass |
| [P34.9 · Access removed](#screen-p349) | Access removed on this phone | 5 | P34.9 · openPass |
| [P34.10 · Connection interrupted](#screen-p3410) | Check the interrupted operation | 4 | P34.10 · openPass |

## How to read the checks

The combination ID links to the adopted scenario and its trigger. Apply the stated outcome on this screen only. The task order in each row is rule, view, flow, then feature close. A second criterion indicates an additional check. It adds no scenario. See the [row register](../../requirements/mobile-deferred-beta.csv) for exact source lines and return owners.

**When interrupted.** Require protected storage, a profile-bound enrollment, enforceable passphrase protection, reliable elapsed time, current authority and a specified cleanup result. If any prerequisite is unresolved, leave the client online-only. Review edits and attachment conflicts independently of read access. Return focus to the initiating control or a safe heading. Announce changes once in text, without reading protected values. On lost authority, redact the view and discard stale consent. Check the original operation before any retry.

### Screen P02.16

**Offline mode** · Suggested label “View Offline Mode”

Return to the same account menu on dismissal. Device verification alone cannot opt in.

**Return.** P02.16 → P34.1 · openPass · 010/US3 · Beta. Recheck at step 07. The source remains deferred Beta.

| Combination and visual | Observable result for this screen | Story and checks | Tasks |
| --- | --- | --- | --- |
| [010-US3-P34-01-P02.16](../../openspec/changes/define-mobile-access-continuity/specs/mobile-access-continuity/spec.md#scenario-p34-01-prepare-this-phone) · [View](../../requirements/mobile-design-catalog.md#09-my-vaults) | Open P34.1 for the current profile. Show the possible Personal scope without selecting items, preparing storage or setting a deadline. | US3 · SC-003 · [FR-004](../../specs/010-mobile-access-continuity/contracts/interactions.md#fr-004) | T016 · T017 · T021 · T022 |

[Screen index](#screen-index)

### Screen P32.7

**Offline copies** · Suggested label “Review remaining access on the missing phone”

Keep unresolved exposure separate from confirmed service actions. None of these results proves a remote wipe.

| Combination and visual | Observable result for this screen | Story and checks | Tasks |
| --- | --- | --- | --- |
| [010-US2-P32-10-P32.7](../../openspec/changes/define-mobile-access-continuity/specs/mobile-access-continuity/spec.md#scenario-p32-10-show-a-disconnected-phone-separately) · [View](../../requirements/mobile-previews/42-07.png) | Show confirmed online revocation immediately. Mark an unknown cutoff honestly and prohibit renewal on that removed registration. | US2 · SC-002 · [FR-002](../../specs/010-mobile-access-continuity/contracts/interactions.md#fr-002) | T011 · T012 · T014 · T022 |
| [010-US2-P32-02-P32.7](../../openspec/changes/define-mobile-access-continuity/specs/mobile-access-continuity/spec.md#scenario-p32-02-report-partial-containment) · [View](../../requirements/mobile-previews/42-07.png) | List each unconfirmed provider and the known cutoff beside it. Offer a targeted status check instead of repeating successful containment. | US2 · SC-002 · [FR-002](../../specs/010-mobile-access-continuity/contracts/interactions.md#fr-002) | T011 · T012 · T014 · T022 |
| [010-US2-P32-06-P32.7](../../openspec/changes/define-mobile-access-continuity/specs/mobile-access-continuity/spec.md#scenario-p32-06-describe-residual-exposure) · [View](../../requirements/mobile-previews/42-07.png) | Name affected vaults and explain why already revealed passwords might need replacement even after access ends. | US2 · SC-002 · [FR-002](../../specs/010-mobile-access-continuity/contracts/interactions.md#fr-002) | T011 · T012 · T014 · T022 |

[Screen index](#screen-index)

### Screen P34.1

**Offline Mode** · Suggested label “Prepare this phone”

Inspection is read-only. A missing copy, policy refusal and failed status check need different messages.

| Combination and visual | Observable result for this screen | Story and checks | Tasks |
| --- | --- | --- | --- |
| [010-US3-P34-14-P34.1](../../openspec/changes/define-mobile-access-continuity/specs/mobile-access-continuity/spec.md#scenario-p34-14-distinguish-removal-from-travel-cleanup) · [View](../../requirements/mobile-design-catalog.md#30-offline-mode) | Name the phone and vault before removal. Resolve pending edits first. Warn separately about loss of excluded local drafts under travel restrictions. | US3 · SC-003 · [FR-004](../../specs/010-mobile-access-continuity/contracts/interactions.md#fr-004) | T019 · T017 · T021 · T022 |
| [010-US3-P34-01-P34.1](../../openspec/changes/define-mobile-access-continuity/specs/mobile-access-continuity/spec.md#scenario-p34-01-prepare-this-phone) · [View](../../requirements/mobile-design-catalog.md#30-offline-mode) | Start online with a deliberate owner choice. Do not publish a deadline until the encrypted snapshot commits. | US3 · SC-003 · [FR-004](../../specs/010-mobile-access-continuity/contracts/interactions.md#fr-004) | T016 · T017 · T021 · T022 |
| [010-US3-P34-05-P34.1](../../openspec/changes/define-mobile-access-continuity/specs/mobile-access-continuity/spec.md#scenario-p34-05-review-the-phone-and-eligible-scope) · [View](../../requirements/mobile-design-catalog.md#30-offline-mode) | Label network, enrollment, lock and remaining access separately. An account registration cannot stand in for enrollment. | US3 · SC-003 · [FR-004](../../specs/010-mobile-access-continuity/contracts/interactions.md#fr-004) | T016 · T017 · T021 · T022 |
| [010-US3-P34-06-P34.1](../../openspec/changes/define-mobile-access-continuity/specs/mobile-access-continuity/spec.md#scenario-p34-06-choose-a-private-copy-deliberately) · [View](../../requirements/mobile-design-catalog.md#30-offline-mode) | Open an empty selection for a new setup. If storage protection or elapsed time is unsupported, explain why the profile stays online-only. | US3 · SC-003 · [FR-004](../../specs/010-mobile-access-continuity/contracts/interactions.md#fr-004) | T016 · T017 · T021 · T022 |
| [010-US3-P34-07-P34.1](../../openspec/changes/define-mobile-access-continuity/specs/mobile-access-continuity/spec.md#scenario-p34-07-show-the-last-successful-refresh) · [View](../../requirements/mobile-design-catalog.md#30-offline-mode) | Show last confirmed refresh, record count, local expiry and time remaining. Keep the earlier policy limit. | US3 · SC-003 · [FR-004](../../specs/010-mobile-access-continuity/contracts/interactions.md#fr-004) | T016 · T017 · T021 · T022 |
| [010-US3-P34-08-P34.1](../../openspec/changes/define-mobile-access-continuity/specs/mobile-access-continuity/spec.md#scenario-p34-08-unlock-only-the-prepared-records) · [View](../../requirements/mobile-design-catalog.md#30-offline-mode) | Explain that only the Personal passphrase reopens a valid copy. List online-only features before enrollment. | US3 · SC-003 · [FR-004](../../specs/010-mobile-access-continuity/contracts/interactions.md#fr-004) | T016 · T017 · T021 · T022 |
| [010-US3-P34-09-P34.1](../../openspec/changes/define-mobile-access-continuity/specs/mobile-access-continuity/spec.md#scenario-p34-09-save-an-encrypted-local-revision) · [View](../../requirements/mobile-design-catalog.md#30-offline-mode) | Show a pending-edit count separately from online confirmation. Conceal item details in a locked overview. | US3 · SC-003 · [FR-004](../../specs/010-mobile-access-continuity/contracts/interactions.md#fr-004) | T016 · T017 · T021 · T022 |

[Screen index](#screen-index)

### Screen P34.2

**Choose items** · Suggested label “Choose Personal items”

Cancel preserves any previous eligible copy with its original selection and deadline. Do not publish partial storage.

| Combination and visual | Observable result for this screen | Story and checks | Tasks |
| --- | --- | --- | --- |
| [010-US3-P34-01-P34.2](../../openspec/changes/define-mobile-access-continuity/specs/mobile-access-continuity/spec.md#scenario-p34-01-prepare-this-phone) · [View](../../requirements/mobile-design-catalog.md#30-offline-mode) | Require an open Personal vault and a named online profile. Confirm items and included files before preparing anything. | US3 · SC-003 · [FR-004](../../specs/010-mobile-access-continuity/contracts/interactions.md#fr-004) | T016 · T017 · T021 · T022 |
| [010-US3-P34-02-P34.2](../../openspec/changes/define-mobile-access-continuity/specs/mobile-access-continuity/spec.md#scenario-p34-02-use-the-local-copy) · [View](../../requirements/mobile-design-catalog.md#30-offline-mode) | Explain that only selected records and files will be available after passphrase entry. Selection cannot unlock them now. | US3 · SC-003 · [FR-004](../../specs/010-mobile-access-continuity/contracts/interactions.md#fr-004) | T016 · T017 · T021 · T022 |
| [010-US3-P34-05-P34.2](../../openspec/changes/define-mobile-access-continuity/specs/mobile-access-continuity/spec.md#scenario-p34-05-review-the-phone-and-eligible-scope) · [View](../../requirements/mobile-design-catalog.md#30-offline-mode) | Exclude shared and unauthorized vaults. Distinguish an empty eligible list from inability to load it. | US3 · SC-003 · [FR-004](../../specs/010-mobile-access-continuity/contracts/interactions.md#fr-004) | T016 · T017 · T021 · T022 |
| [010-US3-P34-06-P34.2](../../openspec/changes/define-mobile-access-continuity/specs/mobile-access-continuity/spec.md#scenario-p34-06-choose-a-private-copy-deliberately) · [View](../../requirements/mobile-design-catalog.md#30-offline-mode) | Require at least one item and separate attachment opt-ins. Removing an item drops its proposed attachments. Require current passphrase authority. | US3 · SC-003 · [FR-004](../../specs/010-mobile-access-continuity/contracts/interactions.md#fr-004) | T016 · T017 · T021 · T022 |
| [010-US3-P34-07-P34.2](../../openspec/changes/define-mobile-access-continuity/specs/mobile-access-continuity/spec.md#scenario-p34-07-show-the-last-successful-refresh) · [View](../../requirements/mobile-design-catalog.md#30-offline-mode) | Show the proposed maximum window as an estimate. Editing selection cannot extend the active deadline. | US3 · SC-003 · [FR-004](../../specs/010-mobile-access-continuity/contracts/interactions.md#fr-004) | T016 · T017 · T021 · T022 |
| [010-US3-P34-08-P34.2](../../openspec/changes/define-mobile-access-continuity/specs/mobile-access-continuity/spec.md#scenario-p34-08-unlock-only-the-prepared-records) · [View](../../requirements/mobile-design-catalog.md#30-offline-mode) | Exclude passkeys, second factors and recovery material. Recheck field eligibility before accepting the reviewed list. | US3 · SC-003 · [FR-004](../../specs/010-mobile-access-continuity/contracts/interactions.md#fr-004) | T016 · T017 · T021 · T022 |

[Screen index](#screen-index)

### Screen P34.3

**Ready on this phone** · Suggested label “Check what is ready on this phone”

Show Ready only for the last fully committed eligible copy. A failed update cannot earn a later cutoff.

| Combination and visual | Observable result for this screen | Story and checks | Tasks |
| --- | --- | --- | --- |
| [010-US3-P34-11-P34.3](../../openspec/changes/define-mobile-access-continuity/specs/mobile-access-continuity/spec.md#scenario-p34-11-recheck-access-before-sending) · [View](../../requirements/mobile-design-catalog.md#30-offline-mode) | On refresh, check original profile, account, session, generation and policy. A network connection alone cannot change the receipt. | US3 · SC-003 · [FR-004](../../specs/010-mobile-access-continuity/contracts/interactions.md#fr-004) | T020 · T017 · T021 · T022 |
| [010-US3-P34-12-P34.3](../../openspec/changes/define-mobile-access-continuity/specs/mobile-access-continuity/spec.md#scenario-p34-12-resolve-conflicting-revisions-explicitly) · [View](../../requirements/mobile-design-catalog.md#30-offline-mode) | Route a pending conflict to an authorized online comparison. Ready status never chooses a winning revision. | US3 · SC-003 · [FR-004](../../specs/010-mobile-access-continuity/contracts/interactions.md#fr-004) | T020 · T017 · T021 · T022 |
| [010-US3-P34-14-P34.3](../../openspec/changes/define-mobile-access-continuity/specs/mobile-access-continuity/spec.md#scenario-p34-14-distinguish-removal-from-travel-cleanup) · [View](../../requirements/mobile-design-catalog.md#30-offline-mode) | Before ordinary removal require explicit confirmation and resolved edits. A completed removal affects only this enrollment. | US3 · SC-003 · [FR-004](../../specs/010-mobile-access-continuity/contracts/interactions.md#fr-004) | T019 · T017 · T021 · T022 |
| [010-US3-P34-15-P34.3](../../openspec/changes/define-mobile-access-continuity/specs/mobile-access-continuity/spec.md#scenario-p34-15-resume-with-unreliable-time) · [View](../../requirements/mobile-design-catalog.md#30-offline-mode) | If elapsed time is suspect after restart, suppress Ready and protected previews until an authorized refresh succeeds. | US3 · SC-003 · [FR-004](../../specs/010-mobile-access-continuity/contracts/interactions.md#fr-004) | T016 · T017 · T021 · T022 |
| [010-US3-P34-01-P34.3](../../openspec/changes/define-mobile-access-continuity/specs/mobile-access-continuity/spec.md#scenario-p34-01-prepare-this-phone) · [View](../../requirements/mobile-design-catalog.md#30-offline-mode) | Confirm this phone, Personal, stored count and cutoff only after successful protected storage. | US3 · SC-003 · [FR-004](../../specs/010-mobile-access-continuity/contracts/interactions.md#fr-004) | T016 · T017 · T021 · T022 |
| [010-US3-P34-02-P34.3](../../openspec/changes/define-mobile-access-continuity/specs/mobile-access-continuity/spec.md#scenario-p34-02-use-the-local-copy) · [View](../../requirements/mobile-design-catalog.md#30-offline-mode) | Mark this as a prepared copy. Access still needs the vault passphrase. Show pending revisions apart from confirmed online items. | US3 · SC-003 · [FR-004](../../specs/010-mobile-access-continuity/contracts/interactions.md#fr-004) | T016 · T017 · T021 · T022 |
| [010-US3-P34-04-P34.3](../../openspec/changes/define-mobile-access-continuity/specs/mobile-access-continuity/spec.md#scenario-p34-04-reconnect-safely) · [View](../../requirements/mobile-design-catalog.md#30-offline-mode) | If reconnect fails, keep the original cutoff and encrypted pending work. A revoked enrollment gets no refresh. | US3 · SC-003 · [FR-004](../../specs/010-mobile-access-continuity/contracts/interactions.md#fr-004) | T020 · T017 · T021 · T022 |
| [010-US3-P34-05-P34.3](../../openspec/changes/define-mobile-access-continuity/specs/mobile-access-continuity/spec.md#scenario-p34-05-review-the-phone-and-eligible-scope) · [View](../../requirements/mobile-design-catalog.md#30-offline-mode) | Distinguish “Copy ready” from “Vault unlocked”. Never use device trust to infer availability. | US3 · SC-003 · [FR-004](../../specs/010-mobile-access-continuity/contracts/interactions.md#fr-004) | T016 · T017 · T021 · T022 |
| [010-US3-P34-06-P34.3](../../openspec/changes/define-mobile-access-continuity/specs/mobile-access-continuity/spec.md#scenario-p34-06-choose-a-private-copy-deliberately) · [View](../../requirements/mobile-design-catalog.md#30-offline-mode) | Compare committed items and files with the approved selection. If preparation failed, report the prior valid scope or no copy. | US3 · SC-003 · [FR-004](../../specs/010-mobile-access-continuity/contracts/interactions.md#fr-004) | T016 · T017 · T021 · T022 |
| [010-US3-P34-07-P34.3](../../openspec/changes/define-mobile-access-continuity/specs/mobile-access-continuity/spec.md#scenario-p34-07-show-the-last-successful-refresh) · [View](../../requirements/mobile-design-catalog.md#30-offline-mode) | Use the last successful authorized refresh to calculate an absolute deadline. A restart, edit, time-zone change or sync leaves it fixed. | US3 · SC-003 · [FR-004](../../specs/010-mobile-access-continuity/contracts/interactions.md#fr-004) | T016 · T017 · T021 · T022 |
| [010-US3-P34-08-P34.3](../../openspec/changes/define-mobile-access-continuity/specs/mobile-access-continuity/spec.md#scenario-p34-08-unlock-only-the-prepared-records) · [View](../../requirements/mobile-design-catalog.md#30-offline-mode) | Show the allowed scope before opening. Hide unprepared items and require deliberate access for each protected field or file. | US3 · SC-003 · [FR-004](../../specs/010-mobile-access-continuity/contracts/interactions.md#fr-004) | T016 · T017 · T021 · T022 |
| [010-US3-P34-09-P34.3](../../openspec/changes/define-mobile-access-continuity/specs/mobile-access-continuity/spec.md#scenario-p34-09-save-an-encrypted-local-revision) · [View](../../requirements/mobile-design-catalog.md#30-offline-mode) | Separate pending edit totals from stored item totals. Preserve file associations even where an online attachment was never selected. | US3 · SC-003 · [FR-004](../../specs/010-mobile-access-continuity/contracts/interactions.md#fr-004) | T016 · T017 · T021 · T022 |

[Screen index](#screen-index)

### Screen P34.4

**Offline unlock** · Suggested label “Unlock the prepared copy”

Remain locked on a wrong passphrase, expired authorization or unreliable time. Do not offer biometric substitution.

| Combination and visual | Observable result for this screen | Story and checks | Tasks |
| --- | --- | --- | --- |
| [010-US3-P34-10-P34.4](../../openspec/changes/define-mobile-access-continuity/specs/mobile-access-continuity/spec.md#scenario-p34-10-lock-on-expiry-or-uncertain-time) · [View](../../requirements/mobile-design-catalog.md#30-offline-mode) | After backgrounding, lock immediately and verify elapsed time before allowing another prompt. | US3 · SC-003 · [FR-004](../../specs/010-mobile-access-continuity/contracts/interactions.md#fr-004) | T016 · T017 · T021 · T022 |
| [010-US3-P34-15-P34.4](../../openspec/changes/define-mobile-access-continuity/specs/mobile-access-continuity/spec.md#scenario-p34-15-resume-with-unreliable-time) · [View](../../requirements/mobile-design-catalog.md#30-offline-mode) | Refuse an apparent extra interval after clock rollback. Suppress even search hints and fill suggestions. | US3 · SC-003 · [FR-004](../../specs/010-mobile-access-continuity/contracts/interactions.md#fr-004) | T016 · T017 · T021 · T022 |
| [010-US3-P34-02-P34.4](../../openspec/changes/define-mobile-access-continuity/specs/mobile-access-continuity/spec.md#scenario-p34-02-use-the-local-copy) · [View](../../requirements/mobile-design-catalog.md#30-offline-mode) | Require the Personal vault passphrase and restrict success to the stored selection. | US3 · SC-003 · [FR-004](../../specs/010-mobile-access-continuity/contracts/interactions.md#fr-004) | T016 · T017 · T021 · T022 |
| [010-US3-P34-03-P34.4](../../openspec/changes/define-mobile-access-continuity/specs/mobile-access-continuity/spec.md#scenario-p34-03-enforce-expiration) · [View](../../requirements/mobile-design-catalog.md#30-offline-mode) | Recheck expiry before and after the prompt. A correct passphrase received too late cannot display records. | US3 · SC-003 · [FR-004](../../specs/010-mobile-access-continuity/contracts/interactions.md#fr-004) | T016 · T017 · T021 · T022 |
| [010-US3-P34-07-P34.4](../../openspec/changes/define-mobile-access-continuity/specs/mobile-access-continuity/spec.md#scenario-p34-07-show-the-last-successful-refresh) · [View](../../requirements/mobile-design-catalog.md#30-offline-mode) | Display the original deadline without resetting it after a successful unlock. | US3 · SC-003 · [FR-004](../../specs/010-mobile-access-continuity/contracts/interactions.md#fr-004) | T016 · T017 · T021 · T022 |
| [010-US3-P34-08-P34.4](../../openspec/changes/define-mobile-access-continuity/specs/mobile-access-continuity/spec.md#scenario-p34-08-unlock-only-the-prepared-records) · [View](../../requirements/mobile-design-catalog.md#30-offline-mode) | After proof, open only the prepared records on this profile. Neither phone verification nor openWallet replaces the Personal passphrase. | US3 · SC-003 · [FR-004](../../specs/010-mobile-access-continuity/contracts/interactions.md#fr-004) | T016 · T017 · T021 · T022 |
| [010-US3-P34-09-P34.4](../../openspec/changes/define-mobile-access-continuity/specs/mobile-access-continuity/spec.md#scenario-p34-09-save-an-encrypted-local-revision) · [View](../../requirements/mobile-design-catalog.md#30-offline-mode) | Keep retained edits encrypted during a failed unlock. Never send them from the prompt. | US3 · SC-003 · [FR-004](../../specs/010-mobile-access-continuity/contracts/interactions.md#fr-004) | T016 · T017 · T021 · T022 |

[Screen index](#screen-index)

### Screen P34.5

**Personal offline** · Suggested label “Use Personal offline”

Leave the view or reach the idle limit and clear decrypted details, selections and transient editors immediately.

| Combination and visual | Observable result for this screen | Story and checks | Tasks |
| --- | --- | --- | --- |
| [010-US3-P34-10-P34.5](../../openspec/changes/define-mobile-access-continuity/specs/mobile-access-continuity/spec.md#scenario-p34-10-lock-on-expiry-or-uncertain-time) · [View](../../requirements/mobile-design-catalog.md#30-offline-mode) | Check time before each protected action. Lock on expiry or clock uncertainty. Keep eligible pending work encrypted. | US3 · SC-003 · [FR-004](../../specs/010-mobile-access-continuity/contracts/interactions.md#fr-004) | T016 · T017 · T021 · T022 |
| [010-US3-P34-15-P34.5](../../openspec/changes/define-mobile-access-continuity/specs/mobile-access-continuity/spec.md#scenario-p34-15-resume-with-unreliable-time) · [View](../../requirements/mobile-design-catalog.md#30-offline-mode) | On wake validate time before showing the last item, recent search, thumbnail or suggestion. | US3 · SC-003 · [FR-004](../../specs/010-mobile-access-continuity/contracts/interactions.md#fr-004) | T016 · T017 · T021 · T022 |
| [010-US3-P34-02-P34.5](../../openspec/changes/define-mobile-access-continuity/specs/mobile-access-continuity/spec.md#scenario-p34-02-use-the-local-copy) · [View](../../requirements/mobile-design-catalog.md#30-offline-mode) | Allow only supported local changes. Mark a confirmed local save Pending, without claiming service acceptance. | US3 · SC-003 · [FR-004](../../specs/010-mobile-access-continuity/contracts/interactions.md#fr-004) | T016 · T017 · T021 · T022 |
| [010-US3-P34-03-P34.5](../../openspec/changes/define-mobile-access-continuity/specs/mobile-access-continuity/spec.md#scenario-p34-03-enforce-expiration) · [View](../../requirements/mobile-design-catalog.md#30-offline-mode) | At cutoff close item sheets before releasing a value, even if the page was open before sleep. | US3 · SC-003 · [FR-004](../../specs/010-mobile-access-continuity/contracts/interactions.md#fr-004) | T016 · T017 · T021 · T022 |
| [010-US3-P34-06-P34.5](../../openspec/changes/define-mobile-access-continuity/specs/mobile-access-continuity/spec.md#scenario-p34-06-choose-a-private-copy-deliberately) · [View](../../requirements/mobile-design-catalog.md#30-offline-mode) | Show the saved selection only. Revising scope requires online preparation. An unselected file cannot be downloaded from this view. | US3 · SC-003 · [FR-004](../../specs/010-mobile-access-continuity/contracts/interactions.md#fr-004) | T016 · T017 · T021 · T022 |
| [010-US3-P34-07-P34.5](../../openspec/changes/define-mobile-access-continuity/specs/mobile-access-continuity/spec.md#scenario-p34-07-show-the-last-successful-refresh) · [View](../../requirements/mobile-design-catalog.md#30-offline-mode) | Retain the absolute expiry during edits and changes in connection. Never treat a local write as refresh. | US3 · SC-003 · [FR-004](../../specs/010-mobile-access-continuity/contracts/interactions.md#fr-004) | T016 · T017 · T021 · T022 |
| [010-US3-P34-08-P34.5](../../openspec/changes/define-mobile-access-continuity/specs/mobile-access-continuity/spec.md#scenario-p34-08-unlock-only-the-prepared-records) · [View](../../requirements/mobile-design-catalog.md#30-offline-mode) | Require individual reveal, copy or file-open decisions. Keep shared content, autofill, codes and device management unavailable. | US3 · SC-003 · [FR-004](../../specs/010-mobile-access-continuity/contracts/interactions.md#fr-004) | T016 · T017 · T021 · T022 |
| [010-US3-P34-09-P34.5](../../openspec/changes/define-mobile-access-continuity/specs/mobile-access-continuity/spec.md#scenario-p34-09-save-an-encrypted-local-revision) · [View](../../requirements/mobile-design-catalog.md#30-offline-mode) | Protect the new revision with the original owner, profile, item, base and attachment association. Cancel preserves the previous revision. | US3 · SC-003 · [FR-004](../../specs/010-mobile-access-continuity/contracts/interactions.md#fr-004) | T016 · T017 · T021 · T022 |

[Screen index](#screen-index)

### Screen P34.6

**Expires soon** · Suggested label “Reconnect before this copy expires”

Warn at meaningful changes with the precise cutoff and a reconnect action. Avoid speaking a countdown each second.

| Combination and visual | Observable result for this screen | Story and checks | Tasks |
| --- | --- | --- | --- |
| [010-US3-P34-10-P34.6](../../openspec/changes/define-mobile-access-continuity/specs/mobile-access-continuity/spec.md#scenario-p34-10-lock-on-expiry-or-uncertain-time) · [View](../../requirements/mobile-design-catalog.md#30-offline-mode) | If the clock becomes unreliable during the warning, close protected content immediately and offer an online check. | US3 · SC-003 · [FR-004](../../specs/010-mobile-access-continuity/contracts/interactions.md#fr-004) | T016 · T017 · T021 · T022 |
| [010-US3-P34-11-P34.6](../../openspec/changes/define-mobile-access-continuity/specs/mobile-access-continuity/spec.md#scenario-p34-11-recheck-access-before-sending) · [View](../../requirements/mobile-design-catalog.md#30-offline-mode) | A failed reconnect keeps the original time limit. Do not submit pending edits while authority is unresolved. | US3 · SC-003 · [FR-004](../../specs/010-mobile-access-continuity/contracts/interactions.md#fr-004) | T020 · T017 · T021 · T022 |
| [010-US3-P34-15-P34.6](../../openspec/changes/define-mobile-access-continuity/specs/mobile-access-continuity/spec.md#scenario-p34-15-resume-with-unreliable-time) · [View](../../requirements/mobile-design-catalog.md#30-offline-mode) | Replace an obsolete warning after sleep with the locked state if the deadline passed or time is unreliable. | US3 · SC-003 · [FR-004](../../specs/010-mobile-access-continuity/contracts/interactions.md#fr-004) | T016 · T017 · T021 · T022 |
| [010-US3-P34-03-P34.6](../../openspec/changes/define-mobile-access-continuity/specs/mobile-access-continuity/spec.md#scenario-p34-03-enforce-expiration) · [View](../../requirements/mobile-design-catalog.md#30-offline-mode) | Allow the remaining eligible interval only. Dismissing the warning or restarting cannot extend it. | US3 · SC-003 · [FR-004](../../specs/010-mobile-access-continuity/contracts/interactions.md#fr-004) | T016 · T017 · T021 · T022 |
| [010-US3-P34-07-P34.6](../../openspec/changes/define-mobile-access-continuity/specs/mobile-access-continuity/spec.md#scenario-p34-07-show-the-last-successful-refresh) · [View](../../requirements/mobile-design-catalog.md#30-offline-mode) | Show remaining time relative to the confirmed refresh. Reformat local time without moving the instant. | US3 · SC-003 · [FR-004](../../specs/010-mobile-access-continuity/contracts/interactions.md#fr-004) | T016 · T017 · T021 · T022 |
| [010-US3-P34-08-P34.6](../../openspec/changes/define-mobile-access-continuity/specs/mobile-access-continuity/spec.md#scenario-p34-08-unlock-only-the-prepared-records) · [View](../../requirements/mobile-design-catalog.md#30-offline-mode) | Keep the copy’s allowed features unchanged while warning. Lock on background or idle even if time remains. | US3 · SC-003 · [FR-004](../../specs/010-mobile-access-continuity/contracts/interactions.md#fr-004) | T016 · T017 · T021 · T022 |
| [010-US3-P34-09-P34.6](../../openspec/changes/define-mobile-access-continuity/specs/mobile-access-continuity/spec.md#scenario-p34-09-save-an-encrypted-local-revision) · [View](../../requirements/mobile-design-catalog.md#30-offline-mode) | Explain that pending revisions may survive ordinary expiry in encrypted form but cannot extend access. | US3 · SC-003 · [FR-004](../../specs/010-mobile-access-continuity/contracts/interactions.md#fr-004) | T016 · T017 · T021 · T022 |

[Screen index](#screen-index)

### Screen P34.7

**Expired** · Suggested label “Reconnect to refresh”

Use a locked state with no private rows. Never offer a local extension or a phone-verification bypass.

| Combination and visual | Observable result for this screen | Story and checks | Tasks |
| --- | --- | --- | --- |
| [010-US3-P34-10-P34.7](../../openspec/changes/define-mobile-access-continuity/specs/mobile-access-continuity/spec.md#scenario-p34-10-lock-on-expiry-or-uncertain-time) · [View](../../requirements/mobile-design-catalog.md#30-offline-mode) | Close any editor and protected sheet at the deadline before displaying this view. Announce the lock once. | US3 · SC-003 · [FR-004](../../specs/010-mobile-access-continuity/contracts/interactions.md#fr-004) | T016 · T017 · T021 · T022 |
| [010-US3-P34-11-P34.7](../../openspec/changes/define-mobile-access-continuity/specs/mobile-access-continuity/spec.md#scenario-p34-11-recheck-access-before-sending) · [View](../../requirements/mobile-design-catalog.md#30-offline-mode) | Authenticate the original owner before an online draft review. A different signed-in account gets no access to the retained work. | US3 · SC-003 · [FR-004](../../specs/010-mobile-access-continuity/contracts/interactions.md#fr-004) | T020 · T017 · T021 · T022 |
| [010-US3-P34-15-P34.7](../../openspec/changes/define-mobile-access-continuity/specs/mobile-access-continuity/spec.md#scenario-p34-15-resume-with-unreliable-time) · [View](../../requirements/mobile-design-catalog.md#30-offline-mode) | On reboot with uncertain elapsed time, say “Time could not be verified” without manufacturing an exact expiry. | US3 · SC-003 · [FR-004](../../specs/010-mobile-access-continuity/contracts/interactions.md#fr-004) | T016 · T017 · T021 · T022 |
| [010-US3-P34-03-P34.7](../../openspec/changes/define-mobile-access-continuity/specs/mobile-access-continuity/spec.md#scenario-p34-03-enforce-expiration) · [View](../../requirements/mobile-design-catalog.md#30-offline-mode) | Require online authorization and a successful new snapshot before offline use can resume. | US3 · SC-003 · [FR-004](../../specs/010-mobile-access-continuity/contracts/interactions.md#fr-004) | T016 · T017 · T021 · T022 |
| [010-US3-P34-09-P34.7](../../openspec/changes/define-mobile-access-continuity/specs/mobile-access-continuity/spec.md#scenario-p34-09-save-an-encrypted-local-revision) · [View](../../requirements/mobile-design-catalog.md#30-offline-mode) | Preserve eligible unresolved edits encrypted. Show no private values and distinguish online resolution from reopening offline access. | US3 · SC-003 · [FR-004](../../specs/010-mobile-access-continuity/contracts/interactions.md#fr-004) | T016 · T017 · T021 · T022 |

[Screen index](#screen-index)

### Screen P34.8

**Back online** · Suggested label “Review changes after reconnecting”

Reconnection itself does not unlock the vault, refresh the window or send edits.

| Combination and visual | Observable result for this screen | Story and checks | Tasks |
| --- | --- | --- | --- |
| [010-US3-P34-10-P34.8](../../openspec/changes/define-mobile-access-continuity/specs/mobile-access-continuity/spec.md#scenario-p34-10-lock-on-expiry-or-uncertain-time) · [View](../../requirements/mobile-design-catalog.md#30-offline-mode) | If time is suspect, require current online authority and a successful refresh before offline access resumes. | US3 · SC-003 · [FR-004](../../specs/010-mobile-access-continuity/contracts/interactions.md#fr-004) | T016 · T017 · T021 · T022 |
| [010-US3-P34-11-P34.8](../../openspec/changes/define-mobile-access-continuity/specs/mobile-access-continuity/spec.md#scenario-p34-11-recheck-access-before-sending) · [View](../../requirements/mobile-design-catalog.md#30-offline-mode) | Check the original session, profile proof, owner, generation and policy on return and periodically while open. Never sign out another account. | US3 · SC-003 · [FR-004](../../specs/010-mobile-access-continuity/contracts/interactions.md#fr-004) | T020 · T017 · T021 · T022 |
| [010-US3-P34-12-P34.8](../../openspec/changes/define-mobile-access-continuity/specs/mobile-access-continuity/spec.md#scenario-p34-12-resolve-conflicting-revisions-explicitly) · [View](../../requirements/mobile-design-catalog.md#30-offline-mode) | For a matching base offer explicit sync. On divergence offer a separate copy, a reviewed revision or deferral. Recheck both revisions and commit any corresponding attachment together. | US3 · SC-003 · [FR-004](../../specs/010-mobile-access-continuity/contracts/interactions.md#fr-004) | T020 · T017 · T021 · T022 |
| [010-US3-P34-13-P34.8](../../openspec/changes/define-mobile-access-continuity/specs/mobile-access-continuity/spec.md#scenario-p34-13-reconcile-a-lost-sync-reply) · [View](../../requirements/mobile-design-catalog.md#30-offline-mode) | Resolve a lost reply against the original operation and attachment. Clear only a matching confirmed entry once. A confirmed non-commit requires a new review. | US3 · SC-003 · [FR-004](../../specs/010-mobile-access-continuity/contracts/interactions.md#fr-004) | T020 · T017 · T021 · T022 |
| [010-US3-P34-03-P34.8](../../openspec/changes/define-mobile-access-continuity/specs/mobile-access-continuity/spec.md#scenario-p34-03-enforce-expiration) · [View](../../requirements/mobile-design-catalog.md#30-offline-mode) | Recheck whether the old interval expired while offline. Require refresh before using an expired copy again. | US3 · SC-003 · [FR-004](../../specs/010-mobile-access-continuity/contracts/interactions.md#fr-004) | T016 · T017 · T021 · T022 |
| [010-US3-P34-04-P34.8](../../openspec/changes/define-mobile-access-continuity/specs/mobile-access-continuity/spec.md#scenario-p34-04-reconnect-safely) · [View](../../requirements/mobile-design-catalog.md#30-offline-mode) | Validate the original enrollment and current owner before showing sync actions. Suspend and conceal on revocation. | US3 · SC-003 · [FR-004](../../specs/010-mobile-access-continuity/contracts/interactions.md#fr-004) | T020 · T017 · T021 · T022 |
| [010-US3-P34-07-P34.8](../../openspec/changes/define-mobile-access-continuity/specs/mobile-access-continuity/spec.md#scenario-p34-07-show-the-last-successful-refresh) · [View](../../requirements/mobile-design-catalog.md#30-offline-mode) | Advance the deadline only when an authorized snapshot refresh finishes. A successful edit upload alone cannot do it. | US3 · SC-003 · [FR-004](../../specs/010-mobile-access-continuity/contracts/interactions.md#fr-004) | T016 · T017 · T021 · T022 |
| [010-US3-P34-09-P34.8](../../openspec/changes/define-mobile-access-continuity/specs/mobile-access-continuity/spec.md#scenario-p34-09-save-an-encrypted-local-revision) · [View](../../requirements/mobile-design-catalog.md#30-offline-mode) | Let the owner review retained pending edits separately from the latest online values. Keep omitted online files intact. | US3 · SC-003 · [FR-004](../../specs/010-mobile-access-continuity/contracts/interactions.md#fr-004) | T016 · T017 · T021 · T022 |

[Screen index](#screen-index)

### Screen P34.9

**Access removed** · Suggested label “Access removed on this phone”

Distinguish ordinary removal, remote revocation and an effective travel exclusion. Never claim cleanup on an unreachable device.

| Combination and visual | Observable result for this screen | Story and checks | Tasks |
| --- | --- | --- | --- |
| [010-US3-P34-11-P34.9](../../openspec/changes/define-mobile-access-continuity/specs/mobile-access-continuity/spec.md#scenario-p34-11-recheck-access-before-sending) · [View](../../requirements/mobile-design-catalog.md#30-offline-mode) | A removed profile cannot sync. Require the original owner for resolution and an explicit new enrollment where permitted. | US3 · SC-003 · [FR-004](../../specs/010-mobile-access-continuity/contracts/interactions.md#fr-004) | T020 · T017 · T021 · T022 |
| [010-US3-P34-14-P34.9](../../openspec/changes/define-mobile-access-continuity/specs/mobile-access-continuity/spec.md#scenario-p34-14-distinguish-removal-from-travel-cleanup) · [View](../../requirements/mobile-design-catalog.md#30-offline-mode) | After a prior warning, apply the received travel exclusion to copies and drafts. Lifting it never restores enrollment automatically. | US3 · SC-003 · [FR-004](../../specs/010-mobile-access-continuity/contracts/interactions.md#fr-004) | T019 · T017 · T021 · T022 |
| [010-US3-P34-04-P34.9](../../openspec/changes/define-mobile-access-continuity/specs/mobile-access-continuity/spec.md#scenario-p34-04-reconnect-safely) · [View](../../requirements/mobile-design-catalog.md#30-offline-mode) | Stop future refresh and submission on revoked proof. Clear visible data without touching the online vault. | US3 · SC-003 · [FR-004](../../specs/010-mobile-access-continuity/contracts/interactions.md#fr-004) | T020 · T017 · T021 · T022 |
| [010-US3-P34-05-P34.9](../../openspec/changes/define-mobile-access-continuity/specs/mobile-access-continuity/spec.md#scenario-p34-05-review-the-phone-and-eligible-scope) · [View](../../requirements/mobile-design-catalog.md#30-offline-mode) | Name the affected profile. Registration status on another phone cannot restore this enrollment. | US3 · SC-003 · [FR-004](../../specs/010-mobile-access-continuity/contracts/interactions.md#fr-004) | T016 · T017 · T021 · T022 |
| [010-US3-P34-09-P34.9](../../openspec/changes/define-mobile-access-continuity/specs/mobile-access-continuity/spec.md#scenario-p34-09-save-an-encrypted-local-revision) · [View](../../requirements/mobile-design-catalog.md#30-offline-mode) | Ordinary removal discovered remotely conceals and retains eligible encrypted edits. An effective travel exclusion removes the excluded drafts. | US3 · SC-003 · [FR-004](../../specs/010-mobile-access-continuity/contracts/interactions.md#fr-004) | T016 · T017 · T021 · T022 |

[Screen index](#screen-index)

### Screen P34.10

**Connection interrupted** · Suggested label “Check the interrupted operation”

Show whether interruption preceded or followed submission. Preserve unresolved encrypted work under the applicable policy.

| Combination and visual | Observable result for this screen | Story and checks | Tasks |
| --- | --- | --- | --- |
| [010-US3-P34-11-P34.10](../../openspec/changes/define-mobile-access-continuity/specs/mobile-access-continuity/spec.md#scenario-p34-11-recheck-access-before-sending) · [View](../../requirements/mobile-design-catalog.md#30-offline-mode) | Retry only the authorized check for the same owner. If the service rejects the session, suspend access and conceal the review. | US3 · SC-003 · [FR-004](../../specs/010-mobile-access-continuity/contracts/interactions.md#fr-004) | T020 · T017 · T021 · T022 |
| [010-US3-P34-12-P34.10](../../openspec/changes/define-mobile-access-continuity/specs/mobile-access-continuity/spec.md#scenario-p34-12-resolve-conflicting-revisions-explicitly) · [View](../../requirements/mobile-design-catalog.md#30-offline-mode) | Preserve both revisions on an interrupted comparison. Reopen against current versions and keep the item and file together. | US3 · SC-003 · [FR-004](../../specs/010-mobile-access-continuity/contracts/interactions.md#fr-004) | T020 · T017 · T021 · T022 |
| [010-US3-P34-13-P34.10](../../openspec/changes/define-mobile-access-continuity/specs/mobile-access-continuity/spec.md#scenario-p34-13-reconcile-a-lost-sync-reply) · [View](../../requirements/mobile-design-catalog.md#30-offline-mode) | Block resubmission after a lost reply. Unrelated receipts cannot clear an edit. Reconcile the original result before any new write. | US3 · SC-003 · [FR-004](../../specs/010-mobile-access-continuity/contracts/interactions.md#fr-004) | T020 · T017 · T021 · T022 |
| [010-US3-P34-04-P34.10](../../openspec/changes/define-mobile-access-continuity/specs/mobile-access-continuity/spec.md#scenario-p34-04-reconnect-safely) · [View](../../requirements/mobile-design-catalog.md#30-offline-mode) | If authority checking was interrupted, send nothing. Preserve the existing deadline without extending it. | US3 · SC-003 · [FR-004](../../specs/010-mobile-access-continuity/contracts/interactions.md#fr-004) | T020 · T017 · T021 · T022 |

[Screen index](#screen-index)
