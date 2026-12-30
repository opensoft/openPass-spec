# 013 · Connect passkey and agent sign-ins

**openPass · Step 14 of 14 · Scope approved by Brett · 2026-12-28 · Design and specification only**

[Scope guide](../../requirements/mobile-delivery-scope.md) · [Approved handoff](delivery-handoff.md) · [Open decisions](delivery-readiness.md#open-decisions) · [Contracts](contracts/interactions.md) · [Task list](tasks.md)

Keep standalone openPass usable first. Keep X01 as a separate conditional follow-on with the passkey retained in openWallet. Select no X02 operation.

**Review boundary** · Require a compatible lookup and provider, verified caller, exact login and separate consent. Keep consumer 1.1, lookup fixtures 3.1 and the 13 provider items open. No wallet reference test qualifies Android.

**Interruption to preserve** · Expire a lookup or change the caller. Discard the stale result, never infer absence and never provide an automatic fallback password.

<a id="proposed-scope"></a>

## Approved scope

Counts are preview and case combinations. Clients overlap. First and Next are separate sets of rows. A limit covers only a restraint, refusal or safe return. Defer keeps the original requirement outside both groups.

| Group | Behavior | Limit | Out | Clients and applicable rows |
| --- | --- | --- | --- | --- |
| First | 0 | 15 | 0 | Web 14 · Android vault 15 |
| Next | 31 | 0 | 0 | Web 26 · Android vault 22 |
| Defer | 0 | 0 | 54 | None |

[Rows](../../requirements/mobile-delivery-scope/selection.csv) · [Cases](../../requirements/mobile-delivery-scope/cases.csv) · [Task effects](../../requirements/mobile-delivery-scope/tasks.csv) · [Dependencies](../../requirements/mobile-delivery-scope/dependencies.csv) · [Returns](../../requirements/mobile-delivery-scope/returns.csv) · [File comparisons](../../requirements/mobile-delivery-scope/shared-files.csv)

Filter the selection table by case feature `013-mobile-wallet-handoffs`. The lists below identify source previews. A preview can occur in several groups because different actions at the same surface have different scope. Use the row ID to identify the exact decision.

## Story decisions

### [US1 · Check before linking a passkey](delivery-handoff.md#us1)

First tests only unavailability, local exit and stale references. Next adds compatible account checks, separate registration and binding. Keep the 60-second ceiling. Defer replacement and removal.

| Group | Rows | Source previews |
| --- | --- | --- |
| First | 15 | X01.1–X01.5, X01.13, X01.16–X01.18 |
| Next | 16 | X01.1–X01.8 |
| Defer | 6 | X01.13–X01.15 |

**Limits only on the indicated rows** · [X01-05](../../openspec/changes/define-mobile-wallet-handoffs/specs/mobile-wallet-handoffs/spec.md#scenario-x01-05-continue-independently), [X01-12](../../openspec/changes/define-mobile-wallet-handoffs/specs/mobile-wallet-handoffs/spec.md#scenario-x01-12-continue-without-a-connection), [X01-13](../../openspec/changes/define-mobile-wallet-handoffs/specs/mobile-wallet-handoffs/spec.md#scenario-x01-13-distinguish-a-lookup-failure-from-absence)

**Example** · First limit · [X01-05 Continue independently](../../openspec/changes/define-mobile-wallet-handoffs/specs/mobile-wallet-handoffs/spec.md#scenario-x01-05-continue-independently) · X01.16 MVP · rule T005, view T006, flow T008, close T022. Exercise unavailable or stale status and independent exit only. Never infer absence or perform sign-in.

### [US2 · Return only to the original requester](delivery-handoff.md#us2)

Next distinguishes a website from an Android app, requires fresh wallet confirmation and returns only to the verified original request. No unconditional provider support.

| Group | Rows | Source previews |
| --- | --- | --- |
| Next | 15 | X01.6–X01.12 |

**Example** · Next · [X01-03 Sign in to a site or app](../../openspec/changes/define-mobile-wallet-handoffs/specs/mobile-wallet-handoffs/spec.md#scenario-x01-03-sign-in-to-a-site-or-app) · X01.9 MVP · rule T010, view T011, flow T012, close T022. Conditional passkey design only. Require compatible lookup, separate login consent and a verified requester before a ceremony.

### [US3 · Authorize a single enrolled agent operation](delivery-handoff.md#us3)

Defer agent sign-in. No enrolled operation is selected and no picker contents, credentials or provider contact are authorized.

| Group | Rows | Source previews |
| --- | --- | --- |
| Defer | 32 | X02.1–X02.12 |

**Example** · Defer · [X02-01 Select an eligible login](../../openspec/changes/define-mobile-wallet-handoffs/specs/mobile-wallet-handoffs/spec.md#scenario-x02-01-select-an-eligible-login) · X02.1 Beta · rule T015, view T016, flow T018, close T022. No enrolled operation or current dual authority is selected. Retain the entire independent agent workflow.

### [US4 · Account for a revocation in flight](delivery-handoff.md#us4)

Defer live revocation and result handling with X02. Preserve the rule against a second debit or dispatch and retain outstanding provider sign-out.

| Group | Rows | Source previews |
| --- | --- | --- |
| Defer | 16 | X02.9–X02.10, X02.13–X02.16 |

**Example** · Defer · [X02-04 End agent use](../../openspec/changes/define-mobile-wallet-handoffs/specs/mobile-wallet-handoffs/spec.md#scenario-x02-04-end-agent-use) · X02.13 Beta · rule T019, view T020, flow T021, close T022. No enrolled operation or current dual authority is selected. Retain the entire independent agent workflow.

## Dependencies

The labels compare the original producer and receiving examples across all their routes. The second comparison includes First and Next. Even a paired example still requires evidence.

| From | Examples | First | Through Next | Consequence |
| --- | --- | --- | --- | --- |
| 004 | M10-11 → X01-07 | Absent | Paired | In Next discard the lookup if Personal locked or the selected revision changed while away. |
| 005 | P06-05 → X01-14 | Absent | Paired | In Next reject a changed caller without using a password. Verify web and Android callers independently. |
| 009 | P27-08 → X01-12 | Limit | Limit | Check standalone exit only. Account-method approval supplies no link or sign-in authority. |
| 026 | W01-12 → X01-13 | Limit | Limit | Keep the unsupported-version response. Withhold positive X01 until compatible provider and lookup fixtures are independently established. |
| 027 | W04-14 → X02-07 | Absent | Absent | No agent operation is selected. A personal wallet link cannot establish workload identity or a grant. |
| 028 | W10-05 → X02-12 | Absent | Absent | No agent operation is selected. Keep policy, ancestor and hold checks independent of personal lookup. |
| 029 | W12-15 → X02-13 | Absent | Absent | No agent operation is selected. A human choice cannot grant admission or clear an outstanding provider result. |

**Joint checks** · Verify the original route and return on compatible revisions. An additional check can belong to a different case owner on the same surface.

| Source | Destination | Last feature | Required result |
| --- | --- | --- | --- |
| W01.13 | X01.1 | 013 | Account confirmation cannot link a credential or sign in. |
| W12.9 | X02.3 | 013 | A private selection gives no broker authority. |

## Task impact

The selected rows touch the tasks below. A task can contain out-of-scope work. Include only the named branches and their safeguards. Preserve the approved task order and review any gap before implementation. A close task is a regression obligation.

| Group | Task references | Affected |
| --- | --- | --- |
| First | T001–T006, T008, T022 | 8 |
| Next additions and repeats | T001–T012, T022 | 13 |
| Outside both | T013–T021 | 9 |

**Reconcile before use** · The nearest local tasks are comparison points. They do not replace a required input. Confirm a narrower check for each gap or hold the affected result. A missing partner cannot run in parallel.

| Scope | At | Outside scope | Nearest local tasks | File to compare or action |
| --- | --- | --- | --- | --- |
| First | T008 | 012/T018, 013/T007 | 013/T005 013/T006 | 010/T010 → vault.mjs |
| First | T022 | 013/T021 | 013/T008 | Check omitted input |
| Through Next | T008 | 012/T018 | 013/T007 | 012/T013 → vault.mjs |
| Through Next | T022 | 013/T021 | 013/T012 | Check omitted input |

[Independent evidence for X01 and X02](../../requirements/mobile-delivery-readiness.md#e06) remains due even where a limited lookup failure can be shown with fictional inputs.

**Android evidence** · T012 clients/android-vault. Match each selected revision separately. Keep browser, signer and device results independent.

## Decision status

Brett approved this scope on 2026-12-28 as part of [DS01–DS06](../../requirements/mobile-delivery-scope.md#approved-decisions) for design and specification only. No person, build or delivery revision is assigned. [3.1](../../openspec/changes/define-mobile-wallet-handoffs/tasks.md), [3.2](../../openspec/changes/define-mobile-wallet-handoffs/tasks.md), [3.3](../../openspec/changes/define-mobile-wallet-handoffs/tasks.md) remain open. Keep the [decision template](../../requirements/mobile-delivery-handoff/record.md) blank until a separate authorized review. Implementation, product testing and release remain on hold.
