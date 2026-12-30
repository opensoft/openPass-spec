## 1. Map the mobile designs

- [x] 1.1 Match the 28 [source previews](coverage.md) to their destinations and release suggestions. Check each ID against the design inventory.
- [x] 1.2 Define [67 acceptance scenarios](specs/mobile-organization-and-search/spec.md) with stable identifiers and observable outcomes. Link each preview to at least one scenario and each scenario to a preview.
- [x] 1.3 Map [Screen 15](../../../requirements/mobile-design-catalog.md#15-collections) and twelve review states to P11.1. Link the Personal entry, folder editor and move review to their acceptance scenarios.
- [x] 1.4 Map [Screen 16](../../../requirements/mobile-design-catalog.md#16-smart-collections) and twelve review states to P12.1. Link the rule editor, groups, match explanations and saved views to their acceptance scenarios.
- [x] 1.5 Map [Screen 20](../../../requirements/mobile-design-catalog.md#20-two-factor-authentication) and twenty-one review states to P13.1–P13.4. Preserve P04.1 as the saved login and link enrollment, expiry, autofill, recovery and cancellation to acceptance scenarios.
- [x] 1.6 Map [Screen 21](../../../requirements/mobile-design-catalog.md#21-two-factor-codes) and eighteen review states to P14.1–P14.3. Reuse P03.1 for Quick access and link browsing, search, reveal, copy and lock behavior to acceptance scenarios.
- [x] 1.7 Map [Screen 37 History, archive and trash](design.md#screen-37-history-archive-and-trash) to 10 original previews and P15-01 through P15-10.
- [x] 1.8 Map [Screen 38 Search and shortcuts](design.md#screen-38-search-and-shortcuts) to 9 original previews and P16-01 through P16-09.

## 2. Review each workflow

- [x] 2.1 Record design approval for [Screen 15 and P11-01 through P11-12](design.md#screen-15-collections). Keep the grid and list, icon and color choices, reviewed moves and Undo. Product and platform acceptance remain separate.
- [x] 2.2 Record design approval for [Screen 16 and P12-01 through P12-12](design.md#screen-16-smart-collections). Retain All and Any, one level of filter groups and a live preview with match explanations. Product and platform acceptance remain separate.
- [x] 2.3 Record design approval for [Screen 20 and P13-01 through P13-12](design.md#screen-20-two-factor-authentication). Keep the service confirmation, masked fill, timing and independent recovery decisions. Platform qualification remains separate.
- [x] 2.4 Record design approval for [Screen 21 and P14-01 through P14-12](design.md#screen-21-two-factor-codes). Keep one Quick access entry, separate vault and account labels, masked copy, private search and immediate removal after a lock.
- [x] 2.5 Record group B design approval for [Screen 37 History, archive and trash](design.md#screen-37-history-archive-and-trash) with [acceptance criteria](specs/mobile-organization-and-search/spec.md#requirement-p15-history-archive-and-trash). The design covers “Inspect the selected revision” and “Clear stale shortcuts”.
- [x] 2.6 Record group B design approval for [Screen 38 Search and shortcuts](design.md#screen-38-search-and-shortcuts) with [acceptance criteria](specs/mobile-organization-and-search/spec.md#requirement-p16-search-and-shortcuts). The design covers “Name the searchable scope” and “Explain no matches”.

## Formal specification decision

- [x] Reconcile P11–P16 with the [governing requirements and future checks](design.md#review-before-adoption). Trace all 67 scenarios to the [original routes](coverage.md).
- [x] Record Brett’s formal approval for [P11–P16 in the adoption record](../../../requirements/mobile-spec-adoption.md#p11-p16) on 2026-12-28. All 67 scenarios adopted without exclusions. Scope limited to design and specification.

## Speckit handoff

- [x] Prepare the design-only feature draft [006-mobile-organization-and-search](../../../specs/006-mobile-organization-and-search/spec.md) for P11–P16 and link all [67 planned checks](../../../specs/006-mobile-organization-and-search/acceptance.md) to adopted cases. Review the [specification checklist](../../../specs/006-mobile-organization-and-search/checklists/requirements.md).
- [x] Record Brett’s approval of the [combined handoff](../../../requirements/mobile-speckit-handoff.md#evidence-and-decision) on 2026-12-28 for `006-mobile-organization-and-search` without exclusions. Approval covers design and specification only.

## 3. Prepare a separate implementation handoff

- [x] 3.1 Review the [design trade-offs](design.md#risks--trade-offs), the current authority boundary and the release labels. Confirm accessible names, safe cancellation, interrupted responses and loss of authorization in each affected path. See the [P11–P16 implementation handoff review](design.md#implementation-handoff-review--2026-12-30); client and release evidence remain separate.
- [ ] 3.2 Before implementation, recheck the approved scope against current dependencies, name the delivery owner and map every selected scenario to its planned evidence. Keep any exclusions visible.
- [ ] 3.3 Obtain product and security review before starting implementation. Keep build, device and release evidence separate from the specification decision.
