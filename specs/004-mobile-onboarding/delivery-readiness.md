# 004 · Sign in and open Personal

**openPass · Step 1 of 14 · Brett approved the written criteria · 2026-12-28 · Design and specification only · Implementation on hold**

[Combined approval](../../requirements/mobile-delivery-readiness.md#approved-decisions) · [Feature order](../../requirements/mobile-delivery-readiness.md#feature-order) · [Reviewer checklist](checklists/delivery-readiness.md) · [Delivery plan](delivery-plan.md) · [Approved scope](spec.md) · [OpenSpec](../../openspec/changes/define-mobile-onboarding/design.md)

**Independent entry for design review.** The approved plan covers 3 stories, 22 open tasks and 79 primary cases. It leaves the exact delivery revision, responsible owner, client selection and execution decision open.

## First story

**Reach Personal without optional services** · T001–T014 including setup and foundation · 55 primary cases

Show the same Personal identity after a lost creation reply, with the vault locked until a separate unlock. Start empty must remain available without a wallet or a readable file.

**Scope to settle** · The approved work sign-in design still needs the deployment’s enabled provider, tenant, fallback and enrollment rules. The file matrix needs a client and version for private kit output and each import reader.

| MVP only | Beta only | Future only | Multiple tiers |
| --- | --- | --- | --- |
| 43 | 10 | 0 | 2 |

These are first-story case counts by original preview tier. A single tier cannot cover every original route in this first story. Use the [case evidence map](../../requirements/mobile-delivery-readiness/case-evidence.csv) for the exact routes and the [approved acceptance map](acceptance.md) for the full conditions.

| Criterion | Story | Primary task | Route tiers |
| --- | --- | --- | --- |
| [M05-04 · Lose a creation response](../../openspec/changes/define-mobile-onboarding/specs/mobile-onboarding/spec.md#scenario-m05-04-lose-a-creation-response) | US1 | T009 | MVP |
| [M08-10 · Check the local format list](../../openspec/changes/define-mobile-onboarding/specs/mobile-onboarding/spec.md#scenario-m08-10-check-the-local-format-list) | US1 | T012 | MVP, Beta |
| [M06-09 · Expire a verification during a silent check](../../openspec/changes/define-mobile-onboarding/specs/mobile-onboarding/spec.md#scenario-m06-09-expire-a-verification-during-a-silent-check) | US1 | T010 | MVP |

## Open decisions

| Open item | When it matters | Evidence still needed |
| --- | --- | --- |
| 2.2 | Before a provider support claim | Allowed provider, tenant, fallback, enrollment and remaining restrictions for M02 through M04 on the chosen deployment. |
| 2.3 | Before a file capability claim | Client, version and format evidence for M07 and M08 separately. Unsupported paths remain unavailable. |
| 2.4 | At authorized handoff | Final feature identity, client list and coverage for every screen and MX case. No implementation authorization is recorded. |
| 2.5 | Final release testing | Observed non-Apple client outcomes including accessibility, interruption and standalone use. Untested cases remain open. |

[OpenSpec 2.2, 2.3, 2.4, 2.5](../../openspec/changes/define-mobile-onboarding/tasks.md#2-reconcile-and-hand-off-before-implementation) · [Proposed reviewer roles](../../requirements/mobile-delivery-readiness/open-reviews.csv). No person has been assigned by this review. These items remain open after design approval.

## Dependency evidence

004 has no earlier mobile feature. Its account attempt can use fictional provider responses. The optional wallet path still needs an authorized result for that exact account. Import and kit illustrations cannot certify file compatibility, a committed import or an active recovery kit.

### Later returns

| Entry | Feature order | Condition still to prove |
| --- | --- | --- |
| P01.12 → P31.1 | 004 → 010 | Keep kit setup unconfirmed until the owner returns its receipt. |
| P02.10 → P04.1 | 004 → 005 | Recheck the unlocked item and revision before opening details. |
| P02.11 | 004 → 005 | Keep the draft unavailable in 004 until 005 confirms P04-03 for the original login revision. |
| P02.13 → P31.1 | 004 → 010 | Keep kit setup unconfirmed until the owner returns its receipt. |
| P02.14 → P31.9 | 004 → 010 | Recovery still requires the owner proofs for the original vault. |
| P02.15 → P28.1 | 004 → 009 | Read current registrations without inferring session closure. |
| P02.16 → P34.1 | 004 → 010 | No local access before separate offline enrollment. |

## Evidence limits

| Story | Cases | Primary tasks | View | Flow | Cases spanning tiers |
| --- | --- | --- | --- | --- | --- |
| US1 | 55 | T006, T008, T009, T010, T011, T012, T013 | T007 | T014 | 2 |
| US2 | 12 | T016 | T017 | T018 | 3 |
| US3 | 12 | T019 | T020 | T021 | 0 |

The approved coverage table gives 9 tasks primary cases. The other 13 support setup, records, views, flows or the final check. Keep the view and flow observations separate from the rule result. Retain [T022](tasks.md#phase-6--polish-and-cross-cutting-concerns) after the last story.

The final selectors cover 7 planned TypeScript files and 7 browser files by name. The default package test pattern omits the browser files. Retain a distinct browser result for the affected stories.

**Native scope** · [T010](tasks.md#phase-3--user-story-1--reach-personal-without-optional-services-p1) `clients/android-vault` · [T014](tasks.md#phase-3--user-story-1--reach-personal-without-optional-services-p1) `clients/android-vault` · [T022](tasks.md#phase-6--polish-and-cross-cutting-concerns) `clients/android-vault`. Build evidence must match each task’s resulting revision. A debug build cannot establish physical client behavior.

## Stop and resume

Keep the wallet method optional where policy permits. A cancelled ceremony supplies no session. A silent reply at expiry gives no fresh verification. Preserve the open 3.15 clock qualification.

**Minimum record** · Record a fictional creation reference, vault identity and absolute verification deadline. Compare a silent check, an explicit reverify and a late reply. No account address, kit content or live session belongs in the record.

[Planned task coverage](tasks.md#acceptance-coverage) · [Later qualification](quickstart.md#later-qualification) · [Approved baseline](delivery-baseline.md) · [Evidence rules](../../requirements/mobile-delivery-readiness.md#e05)
