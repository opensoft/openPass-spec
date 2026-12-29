# 012 · Review and fix security findings

**openPass · Step 9 of 14 · Brett approved the written criteria · 2026-12-28 · Design and specification only · Implementation on hold**

[Combined approval](../../requirements/mobile-delivery-readiness.md#approved-decisions) · [Feature order](../../requirements/mobile-delivery-readiness.md#feature-order) · [Reviewer checklist](checklists/delivery-readiness.md) · [Delivery plan](delivery-plan.md) · [Approved scope](spec.md) · [OpenSpec](../../openspec/changes/define-mobile-security-fixes/design.md)

**Dependent on 005, 006, 009, 010.** The approved plan covers 4 stories, 24 open tasks and 99 primary cases. It leaves the exact delivery revision, responsible owner, client selection and execution decision open.

## First story

**Count the accounts needing attention** · T001–T006 including setup and foundation · 12 primary cases

Count a login once in the eligible scope and label partial coverage. Unknown support cannot count as a confirmed protection gap or justify an all-clear result.

**Scope to settle** · Identify the approved source revision, private alert identity and eligibility rules. Separate the first overview from the later corrected incident, owner-submitted password change and authorized local draft.

| MVP only | Beta only | Future only | Multiple tiers |
| --- | --- | --- | --- |
| 0 | 12 | 0 | 0 |

These are first-story case counts by original preview tier. All first-story cases map to Beta previews. Client support still requires separate evidence. Use the [case evidence map](../../requirements/mobile-delivery-readiness/case-evidence.csv) for the exact routes and the [approved acceptance map](acceptance.md) for the full conditions.

| Criterion | Story | Primary task | Route tiers |
| --- | --- | --- | --- |
| [P21-03 · Handle incomplete checks](../../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#scenario-p21-03-handle-incomplete-checks) | US1 | T004 | Beta |
| [P21-08 · Separate missing and unknown protection](../../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#scenario-p21-08-separate-missing-and-unknown-protection) | US1 | T004 | Beta |
| [P22-26 · Resume only the original pending change](../../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#scenario-p22-26-resume-only-the-original-pending-change) | US2 | T008 | Beta |

## Open decisions

| Open item | When it matters | Evidence still needed |
| --- | --- | --- |
| 3.1 | Scope review | Review of trade-offs, current authority and tiers, accessible names, cancellation, interrupted results and loss of access. |
| 3.2 | Before implementation | Named owner, revision, clients, tiers, dependencies, selected cases, evidence mapping and explicit exclusions. |
| 3.3 | Before implementation | Separate recorded product and security decisions for the selected scope. Build, device and release results remain independent. |

[OpenSpec 3.1, 3.2, 3.3](../../openspec/changes/define-mobile-security-fixes/tasks.md#3-prepare-a-separate-implementation-handoff) · [Proposed reviewer roles](../../requirements/mobile-delivery-readiness/open-reviews.csv). No person has been assigned by this review. These items remain open after design approval.

## Dependency evidence

| Prior example | US1 reference | Boundary at entry | Approved receiving example |
| --- | --- | --- | --- |
| 005 · [P06-03](../../openspec/changes/define-mobile-vault-items/specs/mobile-vault-items/spec.md#scenario-p06-03-invalidate-the-request) | [P21-04](../../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#scenario-p21-04-choose-a-vault-scope) · T004 | Count only current permitted logins. Re-resolve the exact login and site before offering a change in the next story. | [P22-04](../../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#scenario-p22-04-bind-the-change-to-one-login) · US2 |
| 006 · [P13-02](../../openspec/changes/define-mobile-organization-and-search/specs/mobile-organization-and-search/spec.md#scenario-p13-02-reject-incomplete-setup) | [P21-08](../../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#scenario-p21-08-separate-missing-and-unknown-protection) · T004 | Keep missing evidence distinct from confirmed lack of protection. Do not turn uncertainty into a gap. | [P25-04](../../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#scenario-p25-04-count-only-confirmed-gaps) · US3 |
| 009 · [P30-12](../../openspec/changes/define-mobile-account-controls/specs/mobile-account-controls/spec.md#scenario-p30-12-deduplicate-private-incident-alerts) | [P21-02](../../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#scenario-p21-02-inspect-a-finding) · T004 | An alert can locate a finding but cannot authorize a fix. Recheck the named account and source vault. | [P21-26](../../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#scenario-p21-26-hold-a-previously-eligible-report) · US4 |
| 010 · [P34-15](../../openspec/changes/define-mobile-access-continuity/specs/mobile-access-continuity/spec.md#scenario-p34-15-resume-with-unreliable-time) | [P21-10](../../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#scenario-p21-10-reconcile-a-change) · T004 | Count only confirmed progress. Do not promise a resumable replacement from a finding or a previous device session. | [P24-11](../../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#scenario-p24-11-retire-an-expired-replacement) · US2 |

The first-story references explain the earliest scope. Keep each later example at its assigned story. An early check cannot discharge it. [Handoffs with task references](../../requirements/mobile-delivery-readiness/handoffs.csv).

### Later returns

| Entry | Feature order | Condition still to prove |
| --- | --- | --- |
| P30.1 | 009 → 012 | An inbox read can change unread status only. Recheck report eligibility and correction history in 012. |
| P30.4 | 009 → 012 | Require authenticated review of the current site and revision before opening 012. A notification never authorizes a change. |
| P30.11 | 009 → 012 | Expose only a generic public notice. After unlock recheck the active scope and retire stale results in 012. |

## Evidence limits

| Story | Cases | Primary tasks | View | Flow | Cases spanning tiers |
| --- | --- | --- | --- | --- | --- |
| US1 | 12 | T004 | T005 | T006 | 0 |
| US2 | 49 | T008, T010, T011, T012 | T009 | T013 | 0 |
| US3 | 23 | T015, T017 | T016 | T018 | 0 |
| US4 | 15 | T020, T022 | T021 | T023 | 7 |

The approved coverage table gives 9 tasks primary cases. The other 15 support setup, records, views, flows or the final check. Keep the view and flow observations separate from the rule result. Retain [T024](tasks.md#phase-7--polish-and-cross-cutting-concerns) after the last story.

The final selectors cover 10 planned TypeScript files and 9 browser files by name. The default package test pattern omits the browser files. Retain a distinct browser result for the affected stories.

### Shared files outside direct dependencies

The following earlier features change a common file without supplying a direct product prerequisite. Reconcile the last accepted file revision before the receiving task and identify the earlier behavior needing another check.

| Path | Earlier task | Receiving task | When |
| --- | --- | --- | --- |
| `src/human-vault/server.ts` | 011/T024 | 012/T006 | US1 |
| `src/human-vault/web/vault-lock.mjs` | 011/T025 | 012/T024 | Close |
| `src/human-vault/web/vault.mjs` | 011/T024 | 012/T006 | US1 |

[Complete shared file order](../../requirements/mobile-delivery-planning/shared-files.csv).

## Stop and resume

Keep site acceptance and the vault save separate. Reconcile an eligible draft only on its original device and within the original limit. The separate S08 branch supplies no approval for automatic submission.

**Minimum record** · Record private scope and revision aliases, separate site and save states, reassessment and generic notice counts. Compare a duplicate correction and an expired candidate. Exclude candidate values, site identifiers and external recovery data.

[Planned task coverage](tasks.md#acceptance-coverage) · [Later qualification](quickstart.md#later-qualification) · [Approved baseline](delivery-baseline.md) · [Evidence rules](../../requirements/mobile-delivery-readiness.md#e05)
