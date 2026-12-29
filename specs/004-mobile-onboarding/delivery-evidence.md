# 004 · Sign in and open Personal

**openPass · Step 01 of 14 · Evidence plan approved by Brett · 2026-12-28 · Design and specification only**

[Evidence guide](../../requirements/mobile-delivery-evidence.md) · [Approved scope](delivery-scope.md) · [Dependency decisions](delivery-dependencies.md) · [Examples](delivery-handoff.md) · [Criteria](acceptance.md) · [Tasks](tasks.md)

**Fictional setup** · Start with a signed-out phone, no wallet and a new fictional owner. Keep a second fixture with an existing Personal vault and a current phone verification.

**Sources to check** · Personal creation and vault authorization service. Compare the returned vault identity and session generation with the directory before enabling a protected action. If either changes, discard the old callback.

## Evidence by scope

| Review | Cases touched | Route and case rows | Behavior | Safeguards | Client observations |
| --- | --- | --- | --- | --- | --- |
| First | 67 | 99 | 173 | 8 | 181 |
| Through Next | 77 | 111 | 185 | 8 | 193 |

| Client | First | Next additions | Required distinction |
| --- | --- | --- | --- |
| WEB | 82 | 12 | Record browser and service separately. Include focus and status after the return. |
| VAULT | 99 | 0 | Require a matching Vault build and separate device evidence. |

## Story observations

Counts below use original route and case rows before separating clients. Each linked example illustrates one selected row. Follow every applicable condition in [cases.csv](../../requirements/mobile-delivery-evidence/cases.csv) within the exact [client boundary](../../requirements/mobile-delivery-evidence/observations.csv). The full story title can include excluded work.

### US1 · Reach Personal without optional services

**First** · 54 behavior · [M05-04](../../openspec/changes/define-mobile-onboarding/specs/mobile-onboarding/spec.md#scenario-m05-04-lose-a-creation-response) on P01.6 and 3 limit · [M04-03](../../openspec/changes/define-mobile-onboarding/specs/mobile-onboarding/spec.md#scenario-m04-03-use-an-openwallet-passkey) on P01.5 · **Next additions** · 12 behavior · [M08-09](../../openspec/changes/define-mobile-onboarding/specs/mobile-onboarding/spec.md#scenario-m08-09-start-empty) on P01.14

**Record** · Resume Personal after a missing creation reply. Compare vault count and original identity before allowing a new request. **Interruption** · Lock while setup is incomplete. Keep only confirmed progress. Next adds a separate CSV receipt from 008. A skipped picker produces no import.

No address-based membership, wallet enrollment or extra vault. Review T006, T007, T008, T009, T010, T011, T012, T013, T014 for VAULT, WEB only where the row matches.

### US2 · Choose a vault independently of phone trust

**First** · 19 behavior · [M09-03](../../openspec/changes/define-mobile-onboarding/specs/mobile-vault-directory/spec.md#scenario-m09-03-read-the-remaining-time) on P02.4 and 1 limit · [M09-08](../../openspec/changes/define-mobile-onboarding/specs/mobile-vault-directory/spec.md#scenario-m09-08-group-entries-without-granting-access) on P02.1 · **Next additions** · —

**Record** · Compare the verification deadline with the chosen vault’s lock. A silent check 15 seconds later must leave the original three-minute deadline unchanged. **Interruption** · Cancel unlock between selection and return. Record focus on the permitted directory and zero newly opened vaults.

No extension of phone proof or automatic vault access. Review T016, T017, T018 for VAULT, WEB only where the row matches.

### US3 · Resume browsing without leaking the last view

**First** · 22 behavior · [M10-06](../../openspec/changes/define-mobile-onboarding/specs/mobile-vault-contents/spec.md#scenario-m10-06-combine-filters-and-return) on P03.2 · **Next additions** · —

**Record** · Use two fictional items. Compare the masked list, search scope and selected revision with the current vault. **Interruption** · Lock after search and before a late reply. Record disappearance of rows, query and pending selection. Recheck the edit with 005.

No protected labels or values in the evidence. Review T019, T020, T021 for VAULT, WEB only where the row matches.

## Dependencies and returns

Independent start. Record local authority and interruption behavior without relying on any later integration.

**Return records** · P01.8 → P02.3 (004 to 004), P01.10 → P02.4 (004 to 004), P01.12 → P31.1 (004 to 010), P01.17 → P02.1 (004 to 004), P01.18 → P03.1 (004 to 004), P02.7 → P01.6 (004 to 004), P02.9 → P03.1 (004 to 004), P02.10 → P04.1 (004 to 005), P02.11 → P02.11 (004 to 005), P02.13 → P31.1 (004 to 010), P02.14 → P31.9 (004 to 010), P02.15 → P28.1 (004 to 009), P02.16 → P34.1 (004 to 010). Check both the original and stale return. The originating product holds the plan.

Use [joint.csv](../../requirements/mobile-delivery-evidence/joint.csv) for separate entry, client and authority results. A local return leaves the joint outcome open. Revisit earlier records if permissions, operation or revision change.

## Required comparisons

| Review | Tasks | Distinct TS / browser / Python paths | Direct decisions | Earlier decisions to repeat | File transitions in scope |
| --- | --- | --- | --- | --- | --- |
| First | 21 | 7 / 7 / 0 | F004-T013 | — | 0 |
| Through Next | 22 | 7 / 7 / 0 | — | T013 | 0 |

**Independent branch** · If the separate incident revision enters a future comparison, recheck src/human-vault/server.ts at T014, T018, T021. Limit the claim to the applicable tasks and repeat affected later checks. No branch evidence is imported.

Trace each [task](../../requirements/mobile-delivery-evidence/checks.csv) to its retained predecessors and peer, including inherited restrictions. For each [recheck](../../requirements/mobile-delivery-evidence/rechecks.csv), compare the accepted input and receiving revision. Keep earlier results separate. A missing original result prevents credit for the dependent effect.

## Review status

| Open item | Timing | Proposed reviewer |
| --- | --- | --- |
| [2.2](../../openspec/changes/define-mobile-onboarding/tasks.md) | Before a provider support claim | Identity policy reviewer |
| [2.3](../../openspec/changes/define-mobile-onboarding/tasks.md) | Before a file capability claim | Client and file capability reviewers |
| [2.4](../../openspec/changes/define-mobile-onboarding/tasks.md) | At authorized handoff | Delivery owner to be named |
| [2.5](../../openspec/changes/define-mobile-onboarding/tasks.md) | Final release testing | Client qualification reviewer |

Brett approved this evidence plan on 2026-12-28 under [EP01–EP06](../../requirements/mobile-delivery-evidence.md#approved-decisions) for design and specification only. Preserve every [open obligation](../../requirements/mobile-delivery-evidence/reviews.csv). No candidate, owner or product result is recorded. Keep the [observation worksheet](../../requirements/mobile-delivery-evidence/observation.md) blank.

Next feature [005](../005-mobile-vault-items/delivery-evidence.md)
