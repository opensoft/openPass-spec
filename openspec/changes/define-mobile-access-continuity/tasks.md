## 1. Map the mobile designs

- [x] 1.1 Match the 54 [source previews](coverage.md) to their destinations and release suggestions. Check each ID against the design inventory.
- [x] 1.2 Define [64 acceptance scenarios](specs/mobile-access-continuity/spec.md) with stable identifiers and observable outcomes. Link each preview to at least one scenario and each scenario to a preview.
- [x] 1.3 Map [Screen 28 and 48 review states](coverage.md#screen-28-emergency-kit-management) to P31.1–P31.11 and P31-01 through P31-13. Keep Screen 07 setup and Screen 27 website backup codes distinct.
- [x] 1.4 Map [Screen 30 and 54 review states](coverage.md#screen-30-offline-mode) to P34.1–P34.10 and P34-01 through P34-14. Keep all ten original destinations in Beta.
- [x] 1.5 Map [Screen 31 and 42 review states](coverage.md#screen-31-travel-mode) to P35.1–P35.9 and P35-01 through P35-14. Keep all nine original destinations in Future.
- [x] 1.6 Map [Screen 42 Lost device](design.md#screen-42-lost-device) to 12 original previews and P32-01 through P32-09.
- [x] 1.7 Map [Screen 43 Replacement phone](design.md#screen-43-replacement-phone) to 12 original previews and P33-01 through P33-09.

## 2. Review each workflow

- [x] 2.1 Record design approval for [Screen 28 and P31-01 through P31-13](design.md#screen-28-emergency-kit-management). Keep active kit identification, private output before activation, interruption handling and one-use vault recovery distinct.
- [x] 2.2 Record group C design approval for [Screen 42 Lost device](design.md#screen-42-lost-device) with [acceptance criteria](specs/mobile-access-continuity/spec.md#requirement-p32-lost-device). The design covers “Target the missing registration” and “Reenroll a found phone”.
- [x] 2.3 Record group C design approval for [Screen 43 Replacement phone](design.md#screen-43-replacement-phone) with [acceptance criteria](specs/mobile-access-continuity/spec.md#requirement-p33-replacement-phone). The design covers “Regain the original account” and “Report remaining work”.
- [x] 2.4 Record design approval for [Screen 30 and P34-01 through P34-14](design.md#screen-30-offline-mode). Keep the opt-in Personal copy, 24-hour deadline, pending edits, safe reconnection and travel cleanup exception distinct.
- [x] 2.5 Record design approval for [Screen 31 and P35-01 through P35-14](design.md#screen-31-travel-mode). Keep the proposed phone scope, travel selection, confirmed cleanup and locked return subject to current authority.

## Formal specification decision

- [x] Reconcile P31–P35 with the [governing requirements and future checks](design.md#review-before-adoption). Trace all 64 scenarios to the [original routes](coverage.md).
- [x] Record Brett’s formal approval for [P31–P35 in the adoption record](../../../requirements/mobile-spec-adoption.md#p31-p35) on 2026-12-28. All 64 scenarios adopted without exclusions. Scope limited to design and specification.

## Speckit handoff

- [x] Prepare the design-only feature draft [010-mobile-access-continuity](../../../specs/010-mobile-access-continuity/spec.md) for P31–P35 and link all [64 planned checks](../../../specs/010-mobile-access-continuity/acceptance.md) to adopted cases. Review the [specification checklist](../../../specs/010-mobile-access-continuity/checklists/requirements.md).
- [x] Record Brett’s approval of the [combined handoff](../../../requirements/mobile-speckit-handoff.md#evidence-and-decision) on 2026-12-28 for `010-mobile-access-continuity` without exclusions. Approval covers design and specification only.

## 3. Prepare a separate implementation handoff

- [x] 3.1 Review the [design trade-offs](design.md#risks--trade-offs), the current authority boundary and the release labels. Confirm accessible names, safe cancellation, interrupted responses and loss of authorization in each affected path. The [implementation handoff review](design.md#implementation-handoff-review) maps all five adopted paths and keeps client qualification separate.
- [ ] 3.2 Before implementation, recheck the approved scope against current dependencies, name the delivery owner and map every selected scenario to its planned evidence. Keep any exclusions visible.
- [ ] 3.3 Obtain product and security review before starting implementation. Keep build, device and release evidence separate from the specification decision.

## Wave two decisions

- [x] Record design approval for [W2-07 Offline deadlines and backgrounding](design.md#w2-07-offline-deadlines-and-backgrounding) with acceptance criteria [P34-15](specs/mobile-access-continuity/spec.md#scenario-p34-15-resume-with-unreliable-time), [P35-15](specs/mobile-access-continuity/spec.md#scenario-p35-15-receive-a-travel-exclusion-on-reconnect), [P32-10](specs/mobile-access-continuity/spec.md#scenario-p32-10-show-a-disconnected-phone-separately).

- [x] Record design approval for [W2-10 Owner recovery and helper thresholds](design.md#w2-10-owner-recovery-and-helper-thresholds) with acceptance criteria [P33-10](specs/mobile-access-continuity/spec.md#scenario-p33-10-distinguish-a-lost-factor-from-a-lost-kit).

- [x] Record design approval for [W2-15 Supported files and kit recovery](design.md#w2-15-supported-files-and-kit-recovery) with acceptance criteria [P31-14](specs/mobile-access-continuity/spec.md#scenario-p31-14-identify-the-correct-recovery-material).
