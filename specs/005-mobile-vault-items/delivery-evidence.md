# 005 · Save and use private items

**openPass · Step 02 of 14 · Evidence plan approved by Brett · 2026-12-28 · Design and specification only**

[Evidence guide](../../requirements/mobile-delivery-evidence.md) · [Approved scope](delivery-scope.md) · [Dependency decisions](delivery-dependencies.md) · [Examples](delivery-handoff.md) · [Criteria](acceptance.md) · [Tasks](tasks.md)

**Fictional setup** · Use one login at studio.example and a different form at shop.example. In Next add a private note and a prohibited column in a fictional CSV.

**Sources to check** · Vault revision service and the requesting browser or app. Check both vault access and the original destination immediately before returning data. A different app signature or form needs a new choice even on the same phone.

## Evidence by scope

| Review | Cases touched | Route and case rows | Behavior | Safeguards | Client observations |
| --- | --- | --- | --- | --- | --- |
| First | 33 | 57 | 96 | 0 | 96 |
| Through Next | 46 | 70 | 108 | 1 | 109 |

| Client | First | Next additions | Required distinction |
| --- | --- | --- | --- |
| WEB | 48 | 13 | Record browser and service separately. Include focus and status after the return. |
| VAULT | 29 | 0 | Require a matching Vault build and separate device evidence. |
| FILL | 19 | 0 | Require the distinct Autofill build and original requesting app identity. |

**Build reference needed** · 29 Vault observations have no Vault build check directly linked by their setup, foundation, record, rule, view, flow or close tasks. Identify a matching build before relying on them. A browser or Autofill result cannot qualify the Vault client.

## Story observations

Counts below use original route and case rows before separating clients. Each linked example illustrates one selected row. Follow every applicable condition in [cases.csv](../../requirements/mobile-delivery-evidence/cases.csv) within the exact [client boundary](../../requirements/mobile-delivery-evidence/observations.csv). The full story title can include excluded work.

### US1 · Save a login and fill it once

**First** · 57 behavior · [P05-02](../../openspec/changes/define-mobile-vault-items/specs/mobile-vault-items/spec.md#scenario-p05-02-save-one-login) on P05.1 · **Next additions** · —

**Record** · Match the saved revision to one accepted operation. Distinguish creating a new login from updating the selected one. **Interruption** · Switch the site or Android caller after confirmation. Record zero fields delivered to the new caller. Reconcile a lost save by its original alias.

Separate browser, Vault and Autofill records. No site submission. Review T006, T007, T008, T009, T010, T011 for FILL, VAULT, WEB only where the row matches.

### US2 · Keep a note’s private fields private

**First** · — · **Next additions** · 12 behavior · [P07-01](../../openspec/changes/define-mobile-vault-items/specs/mobile-vault-items/spec.md#scenario-p07-01-create-and-read-a-note) on P07.1

**Record** · For a protected note compare field visibility before reveal and after timeout. Confirm the attachment set belongs to one revision. **Interruption** · Lock during file choice. Compare the old revision and staged count after the late callback. Neither partial publication nor export is allowed.

No file contents, private text or unverified reader claim. Review T012, T013, T014, T015 for WEB only where the row matches.

### US3 · Review a checkout before filling

**First** · — · **Next additions** · 1 limit · [P08-12](../../openspec/changes/define-mobile-vault-items/specs/mobile-vault-items/spec.md#scenario-p08-12-apply-the-restricted-card-profile) on P08.1

**Safeguard only** · At browser import map a forbidden value through an auxiliary field. Require its omission and a safe omission count. **Interruption** · Retry mapping on a renamed column. Compare field categories and storage effect only. No value may appear in a preview or receipt.

P08-12 is a restriction only. No checkout, card editor or purchase. Review T016, T017, T020 for WEB only where the row matches.

## Dependencies and returns

| From | Producer → entry → joint case | First / through Next | Required comparison |
| --- | --- | --- | --- |
| [004](../004-mobile-onboarding/delivery-evidence.md) | M09-05 → P05-02 → P05-02 | Paired / Paired | Require a current Personal identity and fresh unlock before saving. Cancel the capture if either changes. |

**Return records** · P02.10 → P04.1 (004 to 005), P02.11 → P02.11 (004 to 005). Check both the original and stale return. The originating product holds the plan.

Use [joint.csv](../../requirements/mobile-delivery-evidence/joint.csv) for separate entry, client and authority results. A local return leaves the joint outcome open. Revisit earlier records if permissions, operation or revision change.

## Required comparisons

| Review | Tasks | Distinct TS / browser / Python paths | Direct decisions | Earlier decisions to repeat | File transitions in scope |
| --- | --- | --- | --- | --- | --- |
| First | 12 | 4 / 3 / 0 | F005-T021 | — | 4 |
| Through Next | 19 | 6 / 7 / 0 | N005-T020 | T021 | 4 |

**Independent branch** · If the separate incident revision enters a future comparison, recheck src/human-vault/server.ts at T011, T015, T020. Limit the claim to the applicable tasks and repeat affected later checks. No branch evidence is imported.

Trace each [task](../../requirements/mobile-delivery-evidence/checks.csv) to its retained predecessors and peer, including inherited restrictions. For each [recheck](../../requirements/mobile-delivery-evidence/rechecks.csv), compare the accepted input and receiving revision. Keep earlier results separate. A missing original result prevents credit for the dependent effect.

## Review status

| Open item | Timing | Proposed reviewer |
| --- | --- | --- |
| [3.1](../../openspec/changes/define-mobile-vault-items/tasks.md) | Scope review | Product and design reviewers |
| [3.2](../../openspec/changes/define-mobile-vault-items/tasks.md) | Before implementation | Delivery owner to be named |
| [3.3](../../openspec/changes/define-mobile-vault-items/tasks.md) | Before implementation | Product and security reviewers |

Brett approved this evidence plan on 2026-12-28 under [EP01–EP06](../../requirements/mobile-delivery-evidence.md#approved-decisions) for design and specification only. Preserve every [open obligation](../../requirements/mobile-delivery-evidence/reviews.csv). No candidate, owner or product result is recorded. Keep the [observation worksheet](../../requirements/mobile-delivery-evidence/observation.md) blank.

Previous [004](../004-mobile-onboarding/delivery-evidence.md) · Next feature [006](../006-mobile-organization-and-search/delivery-evidence.md)
