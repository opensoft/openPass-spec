# 004 · Sign in and open Personal

**openPass · Step 01 of 14 · Scope approved by Brett · 2026-12-28 · Design and specification only**

[Scope guide](../../requirements/mobile-delivery-scope.md) · [Approved handoff](delivery-handoff.md) · [Open decisions](delivery-readiness.md#open-decisions) · [Contracts](contracts/interactions.md) · [Task list](tasks.md)

Establish one Personal vault. Email link or code and the independent account password let the owner reach a locked directory without a wallet, employer or file.

**Review boundary** · Confirm provider policy and private output per client. The receipt for kit activation belongs to 010. Work SSO and positive wallet linking stay out of this setup decision.

**Interruption to preserve** · On lost creation response, look up the original vault before another write. After lock, discard the query, results and any pending proof.

<a id="proposed-scope"></a>

## Approved scope

Counts are preview and case combinations. Clients overlap. First and Next are separate sets of rows. A limit covers only a restraint, refusal or safe return. Defer keeps the original requirement outside both groups.

| Group | Behavior | Limit | Out | Clients and applicable rows |
| --- | --- | --- | --- | --- |
| First | 95 | 4 | 0 | Web 82 · Android vault 99 |
| Next | 12 | 0 | 0 | Web 12 |
| Defer | 0 | 0 | 6 | None |

[Rows](../../requirements/mobile-delivery-scope/selection.csv) · [Cases](../../requirements/mobile-delivery-scope/cases.csv) · [Task effects](../../requirements/mobile-delivery-scope/tasks.csv) · [Dependencies](../../requirements/mobile-delivery-scope/dependencies.csv) · [Returns](../../requirements/mobile-delivery-scope/returns.csv) · [File comparisons](../../requirements/mobile-delivery-scope/shared-files.csv)

Filter the selection table by case feature `004-mobile-onboarding`. The lists below identify source previews. A preview can occur in several groups because different actions at the same surface have different scope. Use the row ID to identify the exact decision.

## Story decisions

### [US1 · Reach Personal without optional services](delivery-handoff.md#us1)

Keep MX-03 progress and a usable empty Personal in First. The import picker, explicit M08-09 skip on that picker and import counts move together to Next with 008.

| Group | Rows | Source previews |
| --- | --- | --- |
| First | 57 | P01.1–P01.3, P01.5–P01.13, P01.16 · P02.2–P02.4, P02.7, P02.13–P02.14 |
| Next | 12 | P01.14–P01.16 |
| Defer | 3 | P01.4 |

**Limits only on the indicated rows** · [M04-03](../../openspec/changes/define-mobile-onboarding/specs/mobile-onboarding/spec.md#scenario-m04-03-use-an-openwallet-passkey), [M04-07](../../openspec/changes/define-mobile-onboarding/specs/mobile-onboarding/spec.md#scenario-m04-07-require-a-bound-work-identity)

**Example** · First · [M01-01 Start a new account](../../openspec/changes/define-mobile-onboarding/specs/mobile-onboarding/spec.md#scenario-m01-01-start-a-new-account) · P01.1 MVP · rule T006, view T007, flow T014, close T022. Use one Personal identity, separate phone proof and vault unlock, and a clear empty or resumed state.

### [US2 · Choose a vault independently of phone trust](delivery-handoff.md#us2)

Offer the passphrase route separately from Android verification. The three-minute clock and idle lock remain independent. No extra vault creation or offline enrollment.

| Group | Rows | Source previews |
| --- | --- | --- |
| First | 20 | P01.9, P01.17 · P02.1–P02.7, P02.12, P02.15, P02.17 |
| Defer | 3 | P02.8, P02.16 |

**Limits only on the indicated rows** · [M09-08](../../openspec/changes/define-mobile-onboarding/specs/mobile-vault-directory/spec.md#scenario-m09-08-group-entries-without-granting-access)

**Example** · First · [M09-01 Enter or return to the directory](../../openspec/changes/define-mobile-onboarding/specs/mobile-vault-directory/spec.md#scenario-m09-01-enter-or-return-to-the-directory) · P01.17 MVP · rule T016, view T017, flow T018, close T022. Use one Personal identity, separate phone proof and vault unlock, and a clear empty or resumed state.

### [US3 · Resume browsing without leaking the last view](delivery-handoff.md#us3)

Keep search, filters and masked browsing. Recheck P02.10 and P02.11 against 005 before accepting an item return.

| Group | Rows | Source previews |
| --- | --- | --- |
| First | 22 | P01.18 · P02.9–P02.10, P02.12 · P03.1–P03.2 |

**Example** · First · [M10-01 Enter from My vaults](../../openspec/changes/define-mobile-onboarding/specs/mobile-vault-contents/spec.md#scenario-m10-01-enter-from-my-vaults) · P01.18 MVP · rule T019, view T020, flow T021, close T022. Use one Personal identity, separate phone proof and vault unlock, and a clear empty or resumed state.

## Dependencies

Independent starting point. Personal must remain usable with no wallet or import.

**Later consumers** · 005 via M09-05, 006 via M10-11, 007 via M09-05, 008 via M08-07, 009 via M06-09, 010 via M07-07, 013 via M10-11. Only a matching confirmed result can satisfy the receiving check.

**Joint checks** · Verify the original route and return on compatible revisions. An additional check can belong to a different case owner on the same surface.

| Source | Destination | Last feature | Required result |
| --- | --- | --- | --- |
| P01.12 | P31.1 | 010 | Keep kit setup unconfirmed until the owner returns its receipt. |
| P02.10 | P04.1 | 005 | Recheck the unlocked item and revision before opening details. |
| P02.11 | Additional check | 005 | Keep the draft unavailable in 004 until 005 confirms P04-03 for the original login revision. |
| P02.13 | P31.1 | 010 | Keep kit setup unconfirmed until the owner returns its receipt. |
| P02.14 | P31.9 | 010 | Recovery still requires the owner proofs for the original vault. |
| P02.15 | P28.1 | 009 | Read current registrations without inferring session closure. |
| P02.16 | P34.1 | 010 | No local access before separate offline enrollment. |

## Task impact

The selected rows touch the tasks below. A task can contain out-of-scope work. Include only the named branches and their safeguards. Preserve the approved task order and review any gap before implementation. A close task is a regression obligation.

| Group | Task references | Affected |
| --- | --- | --- |
| First | T001–T011, T013–T022 | 21 |
| Next additions and repeats | T001–T005, T007, T012, T014, T022 | 9 |
| Outside both | — | 0 |

**Reconcile before use** · The nearest local tasks are comparison points. They do not replace a required input. Confirm a narrower check for each gap or hold the affected result. A missing partner cannot run in parallel.

| Scope | At | Outside scope | Nearest local tasks | File to compare or action |
| --- | --- | --- | --- | --- |
| First | T013 | 004/T012 | 004/T011 | Check omitted input |

**Android evidence** · T010 clients/android-vault, T014 clients/android-vault, T022 clients/android-vault. Match each selected revision separately. Keep browser, signer and device results independent.

## Decision status

Brett approved this scope on 2026-12-28 as part of [DS01–DS06](../../requirements/mobile-delivery-scope.md#approved-decisions) for design and specification only. No person, build or delivery revision is assigned. [2.2](../../openspec/changes/define-mobile-onboarding/tasks.md), [2.3](../../openspec/changes/define-mobile-onboarding/tasks.md), [2.4](../../openspec/changes/define-mobile-onboarding/tasks.md), [2.5](../../openspec/changes/define-mobile-onboarding/tasks.md) remain open. Keep the [decision template](../../requirements/mobile-delivery-handoff/record.md) blank until a separate authorized review. Implementation, product testing and release remain on hold.
