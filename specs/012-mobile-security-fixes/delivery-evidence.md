# 012 · Review and fix security findings

**openPass · Step 09 of 14 · Evidence plan approved by Brett · 2026-12-28 · Design and specification only**

[Evidence guide](../../requirements/mobile-delivery-evidence.md) · [Approved scope](delivery-scope.md) · [Dependency decisions](delivery-dependencies.md) · [Examples](delivery-handoff.md) · [Criteria](acceptance.md) · [Tasks](tasks.md)

**Fictional setup** · Use one fictional login in two categories, a second login with unknown coverage and a corrected report for the first. The owner alone submits changes at the site.

**Sources to check** · Current finding source, website acceptance evidence and vault save receipt. Reconcile the report revision, current authority, original site and login. Keep a website change and its vault save as two different results.

## Evidence by scope

| Review | Cases touched | Route and case rows | Behavior | Safeguards | Client observations |
| --- | --- | --- | --- | --- | --- |
| First | 7 | 7 | 0 | 14 | 14 |
| Through Next | 41 | 105 | 96 | 16 | 112 |

| Client | First | Next additions | Required distinction |
| --- | --- | --- | --- |
| WEB | 7 | 98 | Record browser and service separately. Include focus and status after the return. |
| VAULT | 7 | 0 | Require a matching Vault build and separate device evidence. |

**Build reference needed** · 7 Vault observations have no Vault build check directly linked by their setup, foundation, record, rule, view, flow or close tasks. Identify a matching build before relying on them. A browser or Autofill result cannot qualify the Vault client.

## Story observations

Counts below use original route and case rows before separating clients. Each linked example illustrates one selected row. Follow every applicable condition in [cases.csv](../../requirements/mobile-delivery-evidence/cases.csv) within the exact [client boundary](../../requirements/mobile-delivery-evidence/observations.csv). The full story title can include excluded work.

### US1 · Count the accounts needing attention

**First** · — · **Next additions** · 31 behavior · [P21-01](../../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#scenario-p21-01-count-affected-accounts) on P21.1

**Record** · Compare eligible login count and overlapping reasons with the selected source revisions. **Interruption** · Lose one source during a scan. Require incomplete status and no credit for lost visibility.

No all-clear from incomplete evidence. Review T004, T005, T006 for WEB only where the row matches.

### US2 · Replace one password at a time

**First** · — · **Next additions** · 45 behavior · [P22-26](../../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#scenario-p22-26-resume-only-the-original-pending-change) on P22.3

**Record** · Separate owner action at the verified site, confirmation of acceptance, vault save and later reassessment. **Interruption** · Switch origin or lose a save receipt. Suppress the old candidate and resolve only the outstanding operation. Count a change at most once.

No automatic submission, assistant campaign or shared Autofill proof. Review T008, T009, T013 for WEB only where the row matches.

### US3 · Distinguish a protection gap from missing information

**Deferred in both scopes** · Guided factor and recovery-code changes remain deferred. Do not turn missing evidence into a finding or a completed enrollment. No code storage or guided repair credit.

### US4 · Resume the same incident after a correction

**First** · 7 limit · [P21-13](../../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#scenario-p21-13-build-the-response-checklist) on P30.4 · **Next additions** · 20 behavior · [P21-26](../../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#scenario-p21-26-hold-a-previously-eligible-report) on P21.1 and 2 limit · [P21-15](../../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#scenario-p21-15-revoke-selected-service-sessions) on P21.3

**Record** · First compare private alert text and stale-return handling only. Next compare the incident alias, source version and independently confirmed steps. **Interruption** · Repeat a withdrawn report and a material correction. Keep one history, invalidate only affected steps and preserve unknown external results.

No site change or session revocation from notification delivery. Review T020, T021, T022, T023 for VAULT, WEB only where the row matches.

## Dependencies and returns

| From | Producer → entry → joint case | First / through Next | Required comparison |
| --- | --- | --- | --- |
| [005](../005-mobile-vault-items/delivery-evidence.md) | P06-03 → P21-04 → P22-04 | Absent / Paired | In Next invalidate an unverified site return before displaying any proposed login update. |
| [006](../006-mobile-organization-and-search/delivery-evidence.md) | P13-02 → P21-08 → P25-04 | Absent / Absent | Unknown enrollment stays unknown. Leave guided remediation and its positive result open. |
| [009](../009-mobile-account-controls/delivery-evidence.md) | P30-12 → P21-02 → P21-26 | Absent / Paired | First limits public text and replay. Verify eligibility and report corrections separately in Next. |
| [010](../010-mobile-access-continuity/delivery-evidence.md) | P34-15 → P21-10 → P24-11 | Absent / Absent | Do not persist a resumable offline draft. Without trusted time, retire the candidate and query the original decision. |

**Return records** · P30.1 → P30.1 (009 to 012), P30.4 → P30.4 (009 to 012), P30.11 → P30.11 (009 to 012), P22.7 → P21.1 (012 to 012), P24.8 → P21.1 (012 to 012), P25.6 → P13.4 (012 to 012), P25.9 → P21.1 (012 to 012), P26.9 → P21.1 (012 to 012). Check both the original and stale return. The originating product holds the plan.

Use [joint.csv](../../requirements/mobile-delivery-evidence/joint.csv) for separate entry, client and authority results. A local return leaves the joint outcome open. Revisit earlier records if permissions, operation or revision change.

## Required comparisons

| Review | Tasks | Distinct TS / browser / Python paths | Direct decisions | Earlier decisions to repeat | File transitions in scope |
| --- | --- | --- | --- | --- | --- |
| First | 8 | 4 / 3 / 0 | F012-T002, F012-T019, F012-T023, F012-T024 | — | 4 |
| Through Next | 16 | 8 / 7 / 0 | N012-T002, N012-T006, N012-T013, N012-T019 | T023, T024 | 7 |

**Independent branch** · If the separate incident revision enters a future comparison, recheck src/human-vault/server.ts at T006, T013, T018, T023. Limit the claim to the applicable tasks and repeat affected later checks. No branch evidence is imported.

Trace each [task](../../requirements/mobile-delivery-evidence/checks.csv) to its retained predecessors and peer, including inherited restrictions. For each [recheck](../../requirements/mobile-delivery-evidence/rechecks.csv), compare the accepted input and receiving revision. Keep earlier results separate. A missing original result prevents credit for the dependent effect.

## Review status

| Open item | Timing | Proposed reviewer |
| --- | --- | --- |
| [3.1](../../openspec/changes/define-mobile-security-fixes/tasks.md) | Scope review | Product and design reviewers |
| [3.2](../../openspec/changes/define-mobile-security-fixes/tasks.md) | Before implementation | Delivery owner to be named |
| [3.3](../../openspec/changes/define-mobile-security-fixes/tasks.md) | Before implementation | Product and security reviewers |

Brett approved this evidence plan on 2026-12-28 under [EP01–EP06](../../requirements/mobile-delivery-evidence.md#approved-decisions) for design and specification only. Preserve every [open obligation](../../requirements/mobile-delivery-evidence/reviews.csv). No candidate, owner or product result is recorded. Keep the [observation worksheet](../../requirements/mobile-delivery-evidence/observation.md) blank.

Previous [011](../011-mobile-family-and-organization/delivery-evidence.md) · Next feature openWallet 026
