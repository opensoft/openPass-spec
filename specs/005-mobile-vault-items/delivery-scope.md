# 005 · Save and use private items

**openPass · Step 02 of 14 · Scope approved by Brett · 2026-12-28 · Design and specification only**

[Scope guide](../../requirements/mobile-delivery-scope.md) · [Approved handoff](delivery-handoff.md) · [Open decisions](delivery-readiness.md#open-decisions) · [Contracts](contracts/interactions.md) · [Task list](tasks.md)

Give a Personal owner one usable login. Saving and filling are separate decisions bound to a revision and the actual recipient.

**Review boundary** · Require the browser origin and form separately from the Android package and signer. A web run cannot qualify Autofill. Keep edited or unsupported fields out of the response.

**Interruption to preserve** · Retire the request if the form, app, grant or revision changes. A repeated save must resolve to one initial revision.

<a id="proposed-scope"></a>

## Approved scope

Counts are preview and case combinations. Clients overlap. First and Next are separate sets of rows. A limit covers only a restraint, refusal or safe return. Defer keeps the original requirement outside both groups.

| Group | Behavior | Limit | Out | Clients and applicable rows |
| --- | --- | --- | --- | --- |
| First | 57 | 0 | 0 | Web 48 · Android vault 29 · Android Autofill 19 |
| Next | 12 | 1 | 0 | Web 13 |
| Defer | 0 | 0 | 37 | None |

[Rows](../../requirements/mobile-delivery-scope/selection.csv) · [Cases](../../requirements/mobile-delivery-scope/cases.csv) · [Task effects](../../requirements/mobile-delivery-scope/tasks.csv) · [Dependencies](../../requirements/mobile-delivery-scope/dependencies.csv) · [Returns](../../requirements/mobile-delivery-scope/returns.csv) · [File comparisons](../../requirements/mobile-delivery-scope/shared-files.csv)

Filter the selection table by case feature `005-mobile-vault-items`. The lists below identify source previews. A preview can occur in several groups because different actions at the same surface have different scope. Use the row ID to identify the exact decision.

## Story decisions

### [US1 · Save a login and fill it once](delivery-handoff.md#us1)

Keep the generator, masked detail, save, update and one confirmed fill. Split website and Android requests even when the preview is shared.

| Group | Rows | Source previews |
| --- | --- | --- |
| First | 57 | P02.10–P02.11 · P04.1–P04.2 · P05.1 · P06.1–P06.4 |

**Example** · First · [P04-01 Read a login](../../openspec/changes/define-mobile-vault-items/specs/mobile-vault-items/spec.md#scenario-p04-01-read-a-login) · P02.10 MVP · rule T006, view T007, flow T011, close T021. Save one login revision or fill for the same verified caller. A save grants no fill permission.

### [US2 · Keep a note’s private fields private](delivery-handoff.md#us2)

Add protected notes in Next. An interrupted file selection cannot publish a partial attachment. Limit the client to files it can validate.

| Group | Rows | Source previews |
| --- | --- | --- |
| Next | 12 | P07.1 |

**Example** · Next · [P07-01 Create and read a note](../../openspec/changes/define-mobile-vault-items/specs/mobile-vault-items/spec.md#scenario-p07-01-create-and-read-a-note) · P07.1 Beta · rule T012, view T013, flow T015, close T021. Add private notes after masked login storage. Hold a file until its type and transfer are verified.

### [US3 · Review a checkout before filling](delivery-handoff.md#us3)

Retain P08-12 only as an import restriction in Next. Reject security codes in all fields. Defer cards, addresses, checkout and orders.

| Group | Rows | Source previews |
| --- | --- | --- |
| Next | 1 | P08.1 |
| Defer | 37 | P08.1 · P09.1 · P10.1 |

**Limits only on the indicated rows** · [P08-12](../../openspec/changes/define-mobile-vault-items/specs/mobile-vault-items/spec.md#scenario-p08-12-apply-the-restricted-card-profile)

**Example** · Next limit · [P08-12 Apply the restricted card profile](../../openspec/changes/define-mobile-vault-items/specs/mobile-vault-items/spec.md#scenario-p08-12-apply-the-restricted-card-profile) · P08.1 Beta · rule T016, view T017, flow T020, close T021. Apply the storage restriction at import. Omit security codes even in auxiliary fields. No card editor.

## Dependencies

The labels compare the original producer and receiving examples across all their routes. The second comparison includes First and Next. Even a paired example still requires evidence.

| From | Examples | First | Through Next | Consequence |
| --- | --- | --- | --- | --- |
| 004 | M09-05 → P05-02 | Paired | Paired | Require a current Personal identity and fresh unlock before saving. Cancel the capture if either changes. |

**Later consumers** · 006 via P04-08, 007 via P04-03, 008 via P08-12, 010 via P07-03, 012 via P06-03, 013 via P06-05. Only a matching confirmed result can satisfy the receiving check.

**Joint checks** · Verify the original route and return on compatible revisions. An additional check can belong to a different case owner on the same surface.

| Source | Destination | Last feature | Required result |
| --- | --- | --- | --- |
| P02.10 | P04.1 | 005 | Recheck the unlocked item and revision before opening details. |
| P02.11 | Additional check | 005 | Keep the draft unavailable in 004 until 005 confirms P04-03 for the original login revision. |

## Task impact

The selected rows touch the tasks below. A task can contain out-of-scope work. Include only the named branches and their safeguards. Preserve the approved task order and review any gap before implementation. A close task is a regression obligation.

| Group | Task references | Affected |
| --- | --- | --- |
| First | T001–T011, T021 | 12 |
| Next additions and repeats | T001–T002, T012–T017, T020–T021 | 10 |
| Outside both | T018–T019 | 2 |

**Reconcile before use** · The nearest local tasks are comparison points. They do not replace a required input. Confirm a narrower check for each gap or hold the affected result. A missing partner cannot run in parallel.

| Scope | At | Outside scope | Nearest local tasks | File to compare or action |
| --- | --- | --- | --- | --- |
| First | T021 | 005/T020 | 005/T011 | Check omitted input |
| Through Next | T020 | 005/T019 | 005/T016 005/T017 | Check omitted input |

**Android evidence** · T009 clients/android, T011 clients/android. Match each selected revision separately. Keep browser, signer and device results independent.

## Decision status

Brett approved this scope on 2026-12-28 as part of [DS01–DS06](../../requirements/mobile-delivery-scope.md#approved-decisions) for design and specification only. No person, build or delivery revision is assigned. [3.1](../../openspec/changes/define-mobile-vault-items/tasks.md), [3.2](../../openspec/changes/define-mobile-vault-items/tasks.md), [3.3](../../openspec/changes/define-mobile-vault-items/tasks.md) remain open. Keep the [decision template](../../requirements/mobile-delivery-handoff/record.md) blank until a separate authorized review. Implementation, product testing and release remain on hold.
