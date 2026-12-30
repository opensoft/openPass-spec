## 1. Map the mobile designs

- [x] 1.1 Match the 11 [source previews](coverage.md) to their destinations and release suggestions. Check each ID against the design inventory.
- [x] 1.2 Define [83 acceptance scenarios](specs/mobile-vault-items/spec.md) with stable identifiers and observable outcomes. Link each preview to at least one scenario and each scenario to a preview.
- [x] 1.3 Add [Screen 11](../../../requirements/mobile-design-catalog.md#11-saved-login) and seven sample states for the saved login. Link the P04 acceptance criteria to Full details and the quick sheet entry.
- [x] 1.4 Add [Screen 12](../../../requirements/mobile-design-catalog.md#12-new-login) and eight sample states. Link P05.1 to its acceptance scenarios, the Screen 10 entry and the shared editor on Screen 11.
- [x] 1.5 Map [Screen 13](../../../requirements/mobile-design-catalog.md#13-payment-cards) and nine review states to P08.1. Cover creation, billing choices, masked details, field actions and editing.
- [x] 1.6 Map [Screen 14](../../../requirements/mobile-design-catalog.md#14-secure-notes) and twelve review states to P07.1. Cover note text, protected fields, scoped copying, file selection, replacement and preview.
- [x] 1.7 Map [Screen 17](../../../requirements/mobile-design-catalog.md#17-identity-and-addresses) and fifteen review states to P09.1. Link profile creation, three address roles, shared edits and unavailable records to acceptance scenarios.
- [x] 1.8 Map [Screen 18](../../../requirements/mobile-design-catalog.md#18-checkout-autofill) and eighteen review states to P10.1. Cover dependent and independent addresses, payment, omissions, cancellation, changed forms and the merchant handoff.
- [x] 1.9 Map [Screen 19](../../../requirements/mobile-design-catalog.md#19-login-autofill) and eighteen review states to P06.1–P06.4. Link website and Android app binding, account choice, confirmation, capture, cancellation and invalidation.

## 2. Review each workflow

- [x] 2.1 Record design approval for [Screen 11](design.md#screen-11-saved-login). Keep the labeled Reveal and Copy password controls, 20-second reveal, conditional 30-second clipboard clearing, and explicit discard and conflict decisions. Platform qualification remains separate.
- [x] 2.2 Record design approval for [Screen 12 and P05-01 through P05-11](design.md#screen-12-new-login). Retain Random, Passphrase and PIN, separate Use and Save actions, duplicate review and cancellation. Implementation and platform checks remain separate.
- [x] 2.3 Record design approval for [Screen 19 and P06-01 through P06-12](design.md#screen-19-login-autofill). Retain destination checks, account choice, fingerprint or passphrase confirmation, explicit save or update and restart on invalidation. Implementation and device acceptance remain separate.
- [x] 2.4 Record design approval for [Screen 14 and P07-01 through P07-12](design.md#screen-14-secure-notes). Keep separate body and protected field actions, hiding on open and attachment review. Product and platform acceptance remain separate.
- [x] 2.5 Record design approval for [Screen 13 and P08-01 through P08-11](design.md#screen-13-payment-cards). Keep single-field actions, scoped billing and separate checkout consent. Security-code storage policy and product acceptance remain separate.
- [x] 2.6 Record design approval for [Screen 17 and P09-01 through P09-12](design.md#screen-17-identity-and-addresses). Retain distinct address roles, shared edit review, optional links and safe cancellation. Implementation and device acceptance remain separate.
- [x] 2.7 Record design approval for [Screen 18 and P10-01 through P10-13](design.md#screen-18-checkout-autofill). Preserve separate address roles, card billing suggestions, field omissions, manual security code entry and one fill without order submission. Product qualification remains separate.

## Formal specification decision

- [x] Reconcile P04–P10 with the [governing requirements and future checks](design.md#review-before-adoption). Trace all 83 scenarios to the [original routes](coverage.md).
- [x] Record Brett’s formal approval for [P04–P10 in the adoption record](../../../requirements/mobile-spec-adoption.md#p04-p10) on 2026-12-28. All 83 scenarios adopted without exclusions. Scope limited to design and specification.

## Speckit handoff

- [x] Prepare the design-only feature draft [005-mobile-vault-items](../../../specs/005-mobile-vault-items/spec.md) for P04–P10 and link all [83 planned checks](../../../specs/005-mobile-vault-items/acceptance.md) to adopted cases. Review the [specification checklist](../../../specs/005-mobile-vault-items/checklists/requirements.md).
- [x] Record Brett’s approval of the [combined handoff](../../../requirements/mobile-speckit-handoff.md#evidence-and-decision) on 2026-12-28 for `005-mobile-vault-items` without exclusions. Approval covers design and specification only.

## 3. Prepare a separate implementation handoff

- [x] 3.1 Review the [design trade-offs](design.md#risks--trade-offs), the current authority boundary and the release labels. Confirm accessible names, safe cancellation, interrupted responses and loss of authorization in each affected path. See the [P04–P10 implementation handoff review](implementation-readiness.md); product evidence and delivery approval remain separate.
- [ ] 3.2 Before implementation, recheck the approved scope against current dependencies, name the delivery owner and map every selected scenario to its planned evidence. Keep any exclusions visible.
- [ ] 3.3 Obtain product and security review before starting implementation. Keep build, device and release evidence separate from the specification decision.

## Wave two decisions

- [x] Record design approval for [W2-13 Card storage and checkout](design.md#w2-13-card-storage-and-checkout) with acceptance criteria [P08-12](specs/mobile-vault-items/spec.md#scenario-p08-12-apply-the-restricted-card-profile), [P08-13](specs/mobile-vault-items/spec.md#scenario-p08-13-protect-a-preexisting-restricted-field), [P10-13](specs/mobile-vault-items/spec.md#scenario-p10-13-keep-checkout-independent).
