## 1. Map the mobile designs

- [x] 1.1 Match the 34 [source previews](coverage.md) to their destinations and release suggestions. Check each ID against the design inventory.
- [x] 1.2 Define [27 acceptance scenarios](specs/mobile-wallet-handoffs/spec.md) with stable identifiers and observable outcomes. Link each preview to at least one scenario and each scenario to a preview.
- [x] 1.3 Map [Screen 48 Passkey sign-in](design.md#screen-48-passkey-sign-in) to 18 original previews and X01-01 through X01-12.
- [x] 1.4 Map [Screen 49 Agent sign-in via openPass](design.md#screen-49-agent-sign-in-via-openpass) to 16 original previews and X02-01 through X02-11.

## 2. Review each workflow

- [x] 2.1 Record group F design approval for [Screen 48 Passkey sign-in](design.md#screen-48-passkey-sign-in) with [acceptance criteria](specs/mobile-wallet-handoffs/spec.md#requirement-x01-passkey-sign-in). The design covers “Connect the chosen accounts” and “Continue without a connection”.
- [x] 2.2 Record group F design approval for [Screen 49 Agent sign-in via openPass](design.md#screen-49-agent-sign-in-via-openpass) with [acceptance criteria](specs/mobile-wallet-handoffs/spec.md#requirement-x02-agent-sign-in-via-openpass). The design covers “Select an eligible login privately” and “Close the task”.

## Formal specification decision

- [x] Reconcile X01–X02 with the [governing requirements and future checks](design.md#review-before-adoption). Trace all 27 scenarios to the [original routes](coverage.md).
- [x] Record Brett’s formal approval for [X01–X02 in the adoption record](../../../requirements/mobile-spec-adoption.md#x01-x02) on 2026-12-28. All 27 scenarios adopted without exclusions. Scope limited to design and specification.

## Speckit handoff

- [x] Prepare the design-only feature draft [013-mobile-wallet-handoffs](../../../specs/013-mobile-wallet-handoffs/spec.md) for X01–X02 and link all [27 planned checks](../../../specs/013-mobile-wallet-handoffs/acceptance.md) to adopted cases. Review the [specification checklist](../../../specs/013-mobile-wallet-handoffs/checklists/requirements.md).
- [x] Record Brett’s approval of the [combined handoff](../../../requirements/mobile-speckit-handoff.md#evidence-and-decision) on 2026-12-28 for `013-mobile-wallet-handoffs` without exclusions. Approval covers design and specification only.

## 3. Prepare a separate implementation handoff

- [x] 3.1 Review the [design trade-offs](design.md#risks--trade-offs), the current authority boundary and the release labels. Confirm accessible names, safe cancellation, interrupted responses and loss of authorization in each affected path. See the [X01–X02 implementation handoff review](design.md#implementation-handoff-review--2026-12-30); implementation and product evidence remain separate.
- [ ] 3.2 Before implementation, recheck the approved scope against current dependencies, name the delivery owner and map every selected scenario to its planned evidence. Keep any exclusions visible.
- [ ] 3.3 Obtain product and security review before starting implementation. Keep build, device and release evidence separate from the specification decision.

## Wave two decisions

- [x] Record design approval for [W2-23 Verified passkey handoff](design.md#w2-23-verified-passkey-handoff) with acceptance criteria [X01-13](specs/mobile-wallet-handoffs/spec.md#scenario-x01-13-distinguish-a-lookup-failure-from-absence), [X01-14](specs/mobile-wallet-handoffs/spec.md#scenario-x01-14-reject-a-switched-caller).

- [x] Record design approval for [W2-24 Independent agent sign-in decisions](design.md#w2-24-independent-agent-sign-in-decisions) with acceptance criteria [X02-12](specs/mobile-wallet-handoffs/spec.md#scenario-x02-12-deny-an-incomplete-admission), [X02-13](specs/mobile-wallet-handoffs/spec.md#scenario-x02-13-reconcile-a-revoked-operation).
