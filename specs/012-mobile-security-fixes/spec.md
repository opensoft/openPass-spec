# Feature Specification — Review and fix security findings

**openPass · P21–P26 · 6 requirements · 99 scenarios**

**Handoff approved by Brett** · 2026-12-28 · Provisional feature `012-mobile-security-fixes` · Design and specification only

**Input** · Adopted `define-mobile-security-fixes` requirements. Guided changes reuse the saved login, codes, private alerts and interruption rules.

[Adoption](../../requirements/mobile-spec-adoption.md#p21-p26) · [OpenSpec](../../openspec/changes/define-mobile-security-fixes/proposal.md) · [Design](../../openspec/changes/define-mobile-security-fixes/design.md#review-before-adoption) · [Original routes](../../openspec/changes/define-mobile-security-fixes/coverage.md) · [Dependency order](../../requirements/mobile-speckit-handoff.md#order) · [Planned checks](acceptance.md) · [Quality checklist](checklists/requirements.md)

## User Scenarios & Testing

Story priorities describe the order of review within this feature. The original release suggestions and all adopted scenarios still apply.

### User Story 1 - Count the accounts needing attention (Priority P1)

An owner wants a credible account total even when one login has several findings.

**Why this priority** · The dashboard determines which actions the owner will take first.

**Independent test** · Use overlapping findings and a second vault whose check cannot finish. Compare scope and count with the last successful review.

**Acceptance scenarios** · [FR-001](acceptance.md#fr-001)

1. **Given** one login with several findings, **when** the dashboard opens, **then** the affected account appears once in the total. [P21-01](../../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#scenario-p21-01-count-affected-accounts)
2. **Given** an incomplete check, **when** the owner inspects the result, **then** older evidence is distinguished from fresh coverage. [P21-03](../../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#scenario-p21-03-handle-incomplete-checks)

### User Story 2 - Replace one password at a time (Priority P2)

An owner wants to change a compromised, reused or weak password without overwriting another login.

**Why this priority** · Site acceptance, a saved update and a successful recheck represent different progress.

**Independent test** · Lose the site reply, return on the same phone, then compare expiry against a confirmed update awaiting reassessment.

**Acceptance scenarios** · [FR-002](acceptance.md#fr-002) · [FR-003](acceptance.md#fr-003) · [FR-004](acceptance.md#fr-004)

1. **Given** a submitted change before expiry, **when** the owner returns, **then** the original operation and site outcome are checked before any vault update. [P22-26](../../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#scenario-p22-26-resume-only-the-original-pending-change)
2. **Given** a replacement past its deadline, **when** the owner resumes, **then** the candidate is discarded and any save is reconciled without resubmission. [P24-11](../../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#scenario-p24-11-retire-an-expired-replacement)

### User Story 3 - Distinguish a protection gap from missing information (Priority P3)

An owner wants to know whether to add a factor or protect recovery codes for a particular service.

**Why this priority** · A missing local record alone does not prove that a service lacks protection.

**Independent test** · Compare a known gap, an unknown service status and recovery codes reported as held outside the vault.

**Acceptance scenarios** · [FR-005](acceptance.md#fr-005) · [FR-006](acceptance.md#fr-006)

1. **Given** an unknown factor status, **when** the owner filters missing protection, **then** the account stays outside the confirmed gap count. [P25-04](../../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#scenario-p25-04-count-only-confirmed-gaps)
2. **Given** a backup held elsewhere, **when** the owner reports it, **then** the owner report remains distinct from locally saved codes. [P26-03](../../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#scenario-p26-03-record-external-storage)

### User Story 4 - Resume the same incident after a correction (Priority P3)

An owner wants to understand revised advice without losing completed work.

**Why this priority** · A later report may invalidate only part of an earlier response.

**Independent test** · Hold a report after a complete refresh. Replay an old revision, then add one new affected step.

**Acceptance scenarios** · [FR-001](acceptance.md#fr-001)

1. **Given** a previously eligible report, **when** a complete refresh withdraws it, **then** history remains and new actions based solely on that source stop. [P21-26](../../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#scenario-p21-26-hold-a-previously-eligible-report)
2. **Given** a revised eligible disclosure, **when** the owner reopens the case, **then** only new or invalidated work reopens. [P21-27](../../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#scenario-p21-27-reopen-only-affected-steps)

### Edge Cases

- Unverified reports and incomplete scans cannot establish a clean result. Losing access removes the affected findings immediately.
- The optional navigation assistant cannot take over sign-in, challenges, website submission or saving. Unsubmitted candidates stay transient.
- After a confirmed save, an incomplete reassessment needs another check only. An expired draft cannot justify repeating a website submission.

## Requirements

### Functional Requirements

Each requirement includes every condition and exception in its linked OpenSpec scenarios. The examples above illustrate a subset.

**FR-001** · [P21 Security overview](../../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#requirement-p21-security-overview) · [27 checks](acceptance.md#fr-001)

openPass must give the owner a scoped security review of accessible logins. Show a distinct total, the reasons for each finding and a next step. Keep incomplete checks separate from completed reviews and unresolved changes separate from fixes.

**FR-002** · [P22 Compromised passwords](../../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#requirement-p22-compromised-passwords) · [26 checks](acceptance.md#fr-002)

openPass must guide the owner through replacing a compromised password on the intended website and updating exactly one saved login. Keep the generated draft, website result, vault revision and security recheck distinct. Keep unresolved work visible without exposing a password. The optional navigation assistant in P22-13 through P22-24 also serves the reused and weak password workflows in P23 and P24.

**FR-003** · [P23 Reused passwords](../../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#requirement-p23-reused-passwords) · [12 checks](acceptance.md#fr-003)

openPass must let an owner review matching passwords and change one login at a time. Track confirmed updates to the original checklist independently from the current number of matching logins in the authorized scope.

**FR-004** · [P24 Weak passwords](../../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#requirement-p24-weak-passwords) · [11 checks](acceptance.md#fr-004)

openPass must explain why a login is weak, offer compatible replacement choices, guide the website change and count only confirmed saved updates that pass reassessment.

**FR-005** · [P25 Missing two-factor protection](../../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#requirement-p25-missing-two-factor-protection) · [11 checks](acceptance.md#fr-005)

openPass must guide supported accounts through two-factor enrollment with openPass or an external authenticator, distinguish confirmed gaps from unknown status and track protection separately from recovery readiness.

**FR-006** · [P26 Recovery readiness](../../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#requirement-p26-recovery-readiness) · [12 checks](acceptance.md#fr-006)

openPass must distinguish recovery readiness for each service from the openPass Emergency Kit, guide saving and replacing website codes for one selected login and track progress across eligible unlocked vaults.

### Decision rules

- Show owner-reported actions separately from verified results. Reading or dismissing an alert never counts as completing an action. [P21-17](../../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#scenario-p21-17-count-applicable-outcomes) · [P21-24](../../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#scenario-p21-24-separate-alerts-from-outcomes)
- A resumable submitted or uncertain change stays protected on the original device, outside ordinary fill, history, sync, backup, export and assistant context. Start the 24-hour limit at authorization. [P22-10](../../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#scenario-p22-10-protect-pending-work) · [P22-26](../../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#scenario-p22-26-resume-only-the-original-pending-change)
- For an eligible login with two-factor protection, count at least two unused current codes stored locally or a current confirmed outside backup as ready. [P26-04](../../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#scenario-p26-04-scope-the-readiness-review)
- [A07](../../requirements/mobile-speckit-convergence.md#a07) · Group affected logins by site within the account, incident and material revision before requesting any optional generic update. Reading a notice never resolves a finding.
- [A09](../../requirements/mobile-speckit-convergence.md#a09) · Expiry discards only the protected replacement candidate on its originating device. Preserve the login, recovery codes and kit. Resolve any prior save separately.

### Key Entities

- **Finding** · a reason to review one or more eligible logins in a specific scope.
- **Replacement** · an operation tied to the login, revision and intended site with separate website, vault and reassessment results.
- **Incident** · a source report and its revisions, affected accounts, advice, reminders and confirmed outcomes.

## Success Criteria

### Measurable Outcomes

- **SC-001** · Every affected login counts once in the selected scope. Incomplete checks produce zero all-clear messages.
- **SC-002** · Each changed login earns at most one confirmed update. An eligible protected recovery draft lasts at most 24 hours from authorization.
- **SC-003** · Unknown status contributes zero confirmed gaps. Reporting outside storage saves zero external recovery values.
- **SC-004** · One material revision updates the same incident. Unaffected completed actions remain complete and duplicate reports add zero progress.

## Assumptions

**Prior specifications** · [005-mobile-vault-items](../005-mobile-vault-items/spec.md) · [006-mobile-organization-and-search](../006-mobile-organization-and-search/spec.md) · [009-mobile-account-controls](../009-mobile-account-controls/spec.md) · [010-mobile-access-continuity](../010-mobile-access-continuity/spec.md)

The separate S08 breach proposal informs monitoring, mitigation and history. Its 13 cases remain outside this handoff. P30 opens the current private incident and never resolves it just by reading.

P22 supplies the one-login change path for P23 and P24. Qualify protected local draft handling before promising resume. P13 supplies enrollment and P31 owns the independent Personal kit.

**Scope** · These are target behaviors. Provider availability, platform qualification, implementation and release require separate evidence and authorization.

**Adopted decisions** · [W2-14](../../openspec/changes/define-mobile-security-fixes/design.md#w2-14-interrupted-password-changes) · [W2-16](../../openspec/changes/define-mobile-security-fixes/design.md#w2-16-breach-reports-that-lose-their-source)
