## 1. Map the mobile designs

- [x] 1.1 Match the 40 [source previews](coverage.md) to their destinations and release suggestions. Check each ID against the design inventory.
- [x] 1.2 Define [49 acceptance scenarios](specs/mobile-family-and-organization/spec.md) with stable identifiers and observable outcomes. Link each preview to at least one scenario and each scenario to a preview.
- [x] 1.3 Map [75 Screen 33 review states](coverage.md#screen-33-family-and-organization-management) to P38.1–P38.12 and P38-01 through P38-20. Preserve five Beta and seven Future destinations.
- [x] 1.4 Map [Screen 46 Assisted recovery](design.md#screen-46-assisted-recovery) to 13 original previews and P39-01 through P39-10.
- [x] 1.5 Map [Screen 47 Emergency Access](design.md#screen-47-emergency-access) to 15 original previews and P40-01 through P40-11.

## 2. Review each workflow

- [x] 2.1 Record approval of [Screen 33 and its ownership policy](design.md#screen-33-family-and-organization-management). Require active organizer or admin successors, outgoing Member or ordinary Admin respectively, and at least one active company admin besides the owner. Example deadlines remain open. Implementation and release are separate.
- [x] 2.2 Record group C design approval for [Screen 46 Assisted recovery](design.md#screen-46-assisted-recovery) with [acceptance criteria](specs/mobile-family-and-organization/spec.md#requirement-p39-assisted-recovery). The design covers “Enroll an independent helper” and “Expire outstanding authority”.
- [x] 2.3 Record group C design approval for [Screen 47 Emergency Access](design.md#screen-47-emergency-access) with [acceptance criteria](specs/mobile-family-and-organization/spec.md#requirement-p40-emergency-access). The design covers “Identify a beneficiary and scope” and “End beneficiary access”.

## Formal specification decision

- [x] Reconcile P38–P40 with the [governing requirements and future checks](design.md#review-before-adoption). Trace all 49 scenarios to the [original routes](coverage.md).
- [x] Record Brett’s formal approval for [P38–P40 in the adoption record](../../../requirements/mobile-spec-adoption.md#p38-p40) on 2026-12-28. All 49 scenarios adopted without exclusions. Scope limited to design and specification.

## Speckit handoff

- [x] Prepare the design-only feature draft [011-mobile-family-and-organization](../../../specs/011-mobile-family-and-organization/spec.md) for P38–P40 and link all [49 planned checks](../../../specs/011-mobile-family-and-organization/acceptance.md) to adopted cases. Review the [specification checklist](../../../specs/011-mobile-family-and-organization/checklists/requirements.md).
- [x] Record Brett’s approval of the [combined handoff](../../../requirements/mobile-speckit-handoff.md#evidence-and-decision) on 2026-12-28 for `011-mobile-family-and-organization` without exclusions. Approval covers design and specification only.

## 3. Prepare a separate implementation handoff

- [x] 3.1 Review the [design trade-offs](design.md#risks--trade-offs), the current authority boundary and the release labels. Confirm accessible names, safe cancellation, interrupted responses and loss of authorization in each affected path. The [implementation handoff review](design.md#implementation-handoff-review) maps the three adopted paths and keeps client qualification separate.
- [ ] 3.2 Before implementation, recheck the approved scope against current dependencies, name the delivery owner and map every selected scenario to its planned evidence. Keep any exclusions visible.
- [ ] 3.3 Obtain product and security review before starting implementation. Keep build, device and release evidence separate from the specification decision.

## Wave two decisions

- [x] Record design approval for [W2-03 Ownership and mandatory removal](design.md#w2-03-ownership-and-mandatory-removal) with acceptance criteria [P38-21](specs/mobile-family-and-organization/spec.md#scenario-p38-21-resolve-the-transfer-deadline), [P38-22](specs/mobile-family-and-organization/spec.md#scenario-p38-22-recheck-a-departing-administrator).

- [x] Record design approval for [W2-10 Owner recovery and helper thresholds](design.md#w2-10-owner-recovery-and-helper-thresholds) with acceptance criteria [P39-11](specs/mobile-family-and-organization/spec.md#scenario-p39-11-refuse-a-plan-without-enough-approvers), [P39-12](specs/mobile-family-and-organization/spec.md#scenario-p39-12-resolve-the-helper-window-once), [P39-13](specs/mobile-family-and-organization/spec.md#scenario-p39-13-consume-one-approved-recovery).

- [x] Record design approval for [W2-11 Emergency waiting and access windows](design.md#w2-11-emergency-waiting-and-access-windows) with acceptance criteria [P40-12](specs/mobile-family-and-organization/spec.md#scenario-p40-12-set-both-service-deadlines), [P40-13](specs/mobile-family-and-organization/spec.md#scenario-p40-13-resolve-notice-failure-or-cancellation), [P40-14](specs/mobile-family-and-organization/spec.md#scenario-p40-14-close-a-beneficiary-view).
