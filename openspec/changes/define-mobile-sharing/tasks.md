## 1. Map the mobile designs

- [x] 1.1 Match the 46 [source previews](coverage.md) to their destinations and release suggestions. Check each ID against the design inventory.
- [x] 1.2 Define [47 acceptance scenarios](specs/mobile-sharing/spec.md) with stable identifiers and observable outcomes. Link each preview to at least one scenario and each scenario to a preview.
- [x] 1.3 Map [Screen 32 and 48 review states](coverage.md#screen-32-shared-vaults) to P20.1–P20.10 and P20-01 through P20-15. Preserve nine Beta destinations and one Future destination.
- [x] 1.4 Map [Screen 39 Sharing Center](design.md#screen-39-sharing-center) to 12 original previews and P17-01 through P17-09.
- [x] 1.5 Map [Screen 40 Share one item](design.md#screen-40-share-one-item) to 12 original previews and P18-01 through P18-10.
- [x] 1.6 Map [Screen 41 Receive an item](design.md#screen-41-receive-an-item) to 12 original previews and P19-01 through P19-10.

## 2. Review each workflow

- [x] 2.1 Record group B design approval for [Screen 39 Sharing Center](design.md#screen-39-sharing-center) with [acceptance criteria](specs/mobile-sharing/spec.md#requirement-p17-sharing-center). The design covers “Identify the sharing relationship” and “Review sharing history privately”.
- [x] 2.2 Record group B design approval for [Screen 40 Share one item](design.md#screen-40-share-one-item) with [acceptance criteria](specs/mobile-sharing/spec.md#requirement-p18-share-one-item). The design covers “Limit the shared snapshot” and “Confirm the end of access”.
- [x] 2.3 Record group B design approval for [Screen 41 Receive an item](design.md#screen-41-receive-an-item) with [acceptance criteria](specs/mobile-sharing/spec.md#requirement-p19-receive-an-item). The design covers “Check the intended recipient” and “Handle loss of authority”.
- [x] 2.4 Design approved for [Screen 32 Shared vaults](design.md#screen-32-shared-vaults) against P20-01 through P20-15. The design covers owner-only management, guest restrictions, invitation acceptance, group access, revocation and key rotation before writes resume.

## Formal specification decision

- [x] Reconcile P17–P20 with the [governing requirements and future checks](design.md#review-before-adoption). Trace all 47 scenarios to the [original routes](coverage.md).
- [x] Record Brett’s formal approval for [P17–P20 in the adoption record](../../../requirements/mobile-spec-adoption.md#p17-p20) on 2026-12-28. All 47 scenarios adopted without exclusions. Scope limited to design and specification.

## Speckit handoff

- [x] Prepare the design-only feature draft [007-mobile-sharing](../../../specs/007-mobile-sharing/spec.md) for P17–P20 and link all [47 planned checks](../../../specs/007-mobile-sharing/acceptance.md) to adopted cases. Review the [specification checklist](../../../specs/007-mobile-sharing/checklists/requirements.md).
- [x] Record Brett’s approval of the [combined handoff](../../../requirements/mobile-speckit-handoff.md#evidence-and-decision) on 2026-12-28 for `007-mobile-sharing` without exclusions. Approval covers design and specification only.

## 3. Prepare a separate implementation handoff

- [x] 3.1 Review the [design trade-offs](design.md#risks--trade-offs), [authority and release boundaries](design.md#implementation-handoff-review). Confirm accessible names, safe cancellation, interrupted responses and loss of authorization separately for P17–P20. This is a specification review, not mobile qualification.
- [ ] 3.2 Before implementation, recheck the approved scope against current dependencies, name the delivery owner and map every selected scenario to its planned evidence. Keep any exclusions visible.
- [ ] 3.3 Obtain product and security review before starting implementation. Keep build, device and release evidence separate from the specification decision.

## Wave two decisions

- [x] Record design approval for [W2-05 Shared links and independent copies](design.md#w2-05-shared-links-and-independent-copies) with acceptance criteria [P17-10](specs/mobile-sharing/spec.md#scenario-p17-10-reconcile-link-status-across-lists), [P18-11](specs/mobile-sharing/spec.md#scenario-p18-11-order-the-last-view-against-revocation), [P19-11](specs/mobile-sharing/spec.md#scenario-p19-11-settle-a-copy-at-closure).
