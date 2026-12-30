## 1. Map the mobile designs

- [x] 1.1 Match the 44 [source previews](coverage.md) to their destinations and release suggestions. Check each ID against the design inventory.
- [x] 1.2 Define [99 acceptance scenarios](specs/mobile-security-fixes/spec.md) with stable identifiers and observable outcomes. Link each preview to at least one scenario and each scenario to a preview.
- [x] 1.3 Map [Screen 22](../../../requirements/mobile-design-catalog.md#22-security-dashboard) and 27 review states to P21.1–P21.4. Connect the shared Quick access home, all five categories, review and handoffs, pending saves, unknown results and lock behavior to their criteria.
- [x] 1.4 Map [Screen 23](../../../requirements/mobile-design-catalog.md#23-fix-a-compromised-password) and 27 review states to P22.1–P22.7. Reuse the dashboard, generator and fill review. Connect rejection, recovery, revision checks and completion to acceptance scenarios.
- [x] 1.5 Map [Screen 24](../../../requirements/mobile-design-catalog.md#24-fix-reused-passwords) and 27 review states to P23.1–P23.7. Connect groups, the shared one-login change, pending work, reassessment and lock behavior to acceptance criteria.
- [x] 1.6 Map [Screen 24A](../../../requirements/mobile-design-catalog.md#24a-ai-password-assistant) and 30 review states to the P22–P24 routes. Link the handoffs, manual fallback, privacy boundary, acceptance and progress to P22-13 through P22-24.
- [x] 1.7 Link [Screens 24B–24D](design.md#screens-24b24d-breach-response) to the S08 supplement in draft PR #88. Record 24 preview states for 24B including the proposed handoffs.
- [x] 1.8 Map the [33 Screen 24C review states](coverage.md#screen-24c-guided-breach-mitigation) to P21-13 through P21-18 and the existing S08-C01–C04 policy. Keep them separate from the original preview count.
- [x] 1.9 Map the [36 Screen 24D review states](coverage.md#screen-24d-security-incident-history) to P21-19 through P21-25 and S08-D01–D03. Keep the history examples separate from the original preview count.
- [x] 1.10 Map [Screen 25 and 36 review states](coverage.md#screen-25-fix-weak-passwords) to P24.1–P24.8 and P24-01 through P24-10. Reuse the P05 generator and P22 change and recovery decisions.
- [x] 1.11 Map [Screen 26 and 45 review states](coverage.md#screen-26-fix-missing-2fa) to P25.1–P25.9 and P25-01 through P25-11. Reuse P13 setup and recovery controls and keep P21 and P26 counts separate.
- [x] 1.12 Map [Screen 27 and 45 review states](coverage.md#screen-27-recovery-readiness) to P26.1–P26.9 and P26-01 through P26-12. Preserve P13 handling, P21 counts, P25 enrollment and P31 vault recovery.

## 2. Review each workflow

- [x] 2.1 Record design approval for [Screen 22 and P21-01 through P21-12](design.md#screen-22-security-dashboard). Keep distinct login counts, scoped review, incomplete coverage and separate website recovery status. Keep live monitoring separate.
- [x] 2.2 Record design approval for [Screen 23 and P22-01 through P22-12](design.md#screen-23-fix-a-compromised-password). Keep the website and saved login decisions separate. Resolve protected draft retention, expiry and recovery policy before implementation.
- [x] 2.3 Record design approval for [Screen 24 and P23-01 through P23-12](design.md#screen-24-fix-reused-passwords). Keep confirmed changes separate from current matches and offer the last original password its own update.
- [x] 2.4 Record design approval for [Screen 25 and P24-01 through P24-10](design.md#screen-25-fix-weak-passwords). Keep website confirmation, saved login and strength reassessment separate. Sample generator rules remain illustrative.
- [x] 2.5 Record design approval for [Screen 26 and P25-01 through P25-11](design.md#screen-26-fix-missing-2fa). Keep website confirmation, a saved authenticator, an external report and website recovery separate.
- [x] 2.6 Record design approval for [Screen 27 and P26-01 through P26-12](design.md#screen-27-recovery-readiness). Keep the two-code threshold, separate credit for outside reports, service-first replacement and progress scoped to accessible logins.
- [x] 2.7 Record design approval for [Screen 24A and P22-13 through P22-24](design.md#screen-24a-ai-password-assistant). Preserve owner handoffs, site checks and separate confirmation of changes.
- [x] 2.8 Record design approval for [24B](../../../requirements/mobile-design-catalog.md#24b-breach-monitoring-and-alerts) with S08-B01–B06. Compare the reported site, the related login and specific exposure evidence. Check opt-in, reminders, private delivery and partial audits.
- [x] 2.9 Record design approval for the [24C mitigation flow](../../../requirements/mobile-design-catalog.md#24c-guided-breach-mitigation) against P21-13 through P21-18 and S08-C01–C04. Check individual website changes, session scope, 2FA follow-up, progress evidence and protected resumption.
- [x] 2.10 Record design approval for [24D incident history](../../../requirements/mobile-design-catalog.md#24d-security-incident-history) against P21-19 through P21-25 and S08-D01–D03. Check protected history, prior evidence, resumption, notifications, dismissal, corrections, retractions and selective reopening.

## Formal specification decision

- [x] Reconcile P21–P26 with the [governing requirements and future checks](design.md#review-before-adoption). Trace all 99 scenarios to the [original routes](coverage.md).
- [x] Record Brett’s formal approval for [P21–P26 in the adoption record](../../../requirements/mobile-spec-adoption.md#p21-p26) on 2026-12-28. All 99 scenarios adopted without exclusions. Scope limited to design and specification.

## Speckit handoff

- [x] Prepare the design-only feature draft [012-mobile-security-fixes](../../../specs/012-mobile-security-fixes/spec.md) for P21–P26 and link all [99 planned checks](../../../specs/012-mobile-security-fixes/acceptance.md) to adopted cases. Review the [specification checklist](../../../specs/012-mobile-security-fixes/checklists/requirements.md).
- [x] Record Brett’s approval of the [combined handoff](../../../requirements/mobile-speckit-handoff.md#evidence-and-decision) on 2026-12-28 for `012-mobile-security-fixes` without exclusions. Approval covers design and specification only.

## 3. Prepare a separate implementation handoff

- [x] 3.1 Review the [design trade-offs](design.md#risks--trade-offs), the current authority boundary and the release labels. Confirm accessible names, safe cancellation, interrupted responses and loss of authorization in each affected path. See the [P21–P26 implementation handoff review](implementation-readiness.md); product evidence and delivery approval remain separate.
- [x] 3.2 Before implementation, recheck the approved scope against current dependencies, name the delivery owner and map every selected scenario to its planned evidence. Keep any exclusions visible. The [implementation evidence map](implementation-readiness.md#planned-evidence-for-all-adopted-scenarios) covers all 99 cases without exclusions, records the current main dependency gaps, and names Brett as delivery owner. This map is planning evidence, not client qualification; the product and security handoff is recorded separately in 3.3.
- [x] 3.3 Obtain product and security review before starting implementation. Keep build, device and release evidence separate from the specification decision. Brett approved the [product and security handoff](implementation-readiness.md#current-dependency-and-client-check) on 2026-12-30 for implementation planning; client, device, live-source and release acceptance remain separate.

## Wave two decisions

- [x] Record design approval for [W2-14 Interrupted password changes](design.md#w2-14-interrupted-password-changes) with acceptance criteria [P22-25](specs/mobile-security-fixes/spec.md#scenario-p22-25-warn-before-an-unresumable-change), [P22-26](specs/mobile-security-fixes/spec.md#scenario-p22-26-resume-only-the-original-pending-change), [P24-11](specs/mobile-security-fixes/spec.md#scenario-p24-11-retire-an-expired-replacement).

- [x] Record design approval for [W2-16 Breach reports that lose their source](design.md#w2-16-breach-reports-that-lose-their-source) with acceptance criteria [P21-26](specs/mobile-security-fixes/spec.md#scenario-p21-26-hold-a-previously-eligible-report), [P21-27](specs/mobile-security-fixes/spec.md#scenario-p21-27-reopen-only-affected-steps).
