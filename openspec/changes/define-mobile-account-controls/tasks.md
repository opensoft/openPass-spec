## 1. Map the mobile designs

- [x] 1.1 Match the 45 [source previews](coverage.md) to their destinations and release suggestions. Check each ID against the design inventory.
- [x] 1.2 Define [62 acceptance scenarios](specs/mobile-account-controls/spec.md) with stable identifiers and observable outcomes. Link each preview to at least one scenario and each scenario to a preview.
- [x] 1.3 Map [Screen 29 and 54 review states](coverage.md#screen-29-trusted-devices) to P28.1–P28.10 and P28-01 through P28-14. Reuse Screen 06 qualification and Screen 09 verification. Keep P28.10 in Beta.
- [x] 1.4 Map [78 Screen 34 review states](coverage.md#screen-34-account-and-settings) to P27.1–P27.11 and P27-01 through P27-19. Preserve P29.1 reuse and the Beta ownership handoff.
- [x] 1.5 Map [Screen 35 Account activity](design.md#screen-35-account-activity) to 12 original previews and P29-01 through P29-09.
- [x] 1.6 Map [Screen 36 Notification Center](design.md#screen-36-notification-center) to 12 original previews and P30-01 through P30-10.

## 2. Review each workflow

- [x] 2.1 Record group A design approval for [Screen 34 Account and Settings](design.md#screen-34-account-and-settings). Keep verified profile changes, sign-in fallback, phone permissions, private alerts, session review, ownership checks and separate final confirmation. Retention periods depend on policy.
- [x] 2.2 Record design approval for [Screen 29 and P28-01 through P28-14](design.md#screen-29-trusted-devices). Keep registration, online verification, individual vault permissions, session sign-out and account removal distinct.
- [x] 2.3 Record group A design approval for [Screen 35 Account activity](design.md#screen-35-account-activity) with [acceptance criteria](specs/mobile-account-controls/spec.md#requirement-p29-account-activity). The design covers “Separate sessions from attempts” and “Reconcile a partial sign-out”.
- [x] 2.4 Record group A design approval for [Screen 36 Notification Center](design.md#screen-36-notification-center) with [acceptance criteria](specs/mobile-account-controls/spec.md#requirement-p30-notification-center). The design covers “Filter the authenticated inbox” and “Apply read status to reviewed events”.

## Formal specification decision

- [x] Reconcile P27–P30 with the [governing requirements and future checks](design.md#review-before-adoption). Trace all 62 scenarios to the [original routes](coverage.md).
- [x] Record Brett’s formal approval for [P27–P30 in the adoption record](../../../requirements/mobile-spec-adoption.md#p27-p30) on 2026-12-28. All 62 scenarios adopted without exclusions. Scope limited to design and specification.

## Speckit handoff

- [x] Prepare the design-only feature draft [009-mobile-account-controls](../../../specs/009-mobile-account-controls/spec.md) for P27–P30 and link all [62 planned checks](../../../specs/009-mobile-account-controls/acceptance.md) to adopted cases. Review the [specification checklist](../../../specs/009-mobile-account-controls/checklists/requirements.md).
- [x] Record Brett’s approval of the [combined handoff](../../../requirements/mobile-speckit-handoff.md#evidence-and-decision) on 2026-12-28 for `009-mobile-account-controls` without exclusions. Approval covers design and specification only.

## 3. Prepare a separate implementation handoff

- [x] 3.1 Review the [design trade-offs](design.md#risks--trade-offs), the current authority boundary and the release labels. Confirm accessible names, safe cancellation, interrupted responses and loss of authorization in each affected path. The [implementation handoff review](design.md#implementation-handoff-review) maps all four adopted paths and keeps client qualification separate.
- [ ] 3.2 Before implementation, recheck the approved scope against current dependencies, name the delivery owner and map every selected scenario to its planned evidence. Keep any exclusions visible.
- [ ] 3.3 Obtain product and security review before starting implementation. Keep build, device and release evidence separate from the specification decision.

## Wave two decisions

- [x] Record design approval for [W2-01 One verification clock](design.md#w2-01-one-verification-clock) with acceptance criteria [P28-15](specs/mobile-account-controls/spec.md#scenario-p28-15-lock-without-resetting-verification).

- [x] Record design approval for [W2-02 Deletion and retained records](design.md#w2-02-deletion-and-retained-records) with acceptance criteria [P27-20](specs/mobile-account-controls/spec.md#scenario-p27-20-require-an-applicable-retention-schedule), [P27-21](specs/mobile-account-controls/spec.md#scenario-p27-21-reopen-a-changed-disclosure), [P27-22](specs/mobile-account-controls/spec.md#scenario-p27-22-distinguish-account-closure-from-purge).

- [x] Record design approval for [W2-03 Ownership and mandatory removal](design.md#w2-03-ownership-and-mandatory-removal) with acceptance criteria [P27-23](specs/mobile-account-controls/spec.md#scenario-p27-23-handle-an-unavailable-ownership-check).

- [x] Record design approval for [W2-04 Session receipts and private alerts](design.md#w2-04-session-receipts-and-private-alerts) with acceptance criteria [P29-10](specs/mobile-account-controls/spec.md#scenario-p29-10-resolve-a-disconnected-sign-out), [P30-11](specs/mobile-account-controls/spec.md#scenario-p30-11-follow-a-stale-private-alert).

- [x] Record design approval for [W2-06 Optional export before deletion](design.md#w2-06-optional-export-before-deletion) with acceptance criteria [P27-24](specs/mobile-account-controls/spec.md#scenario-p27-24-decline-an-unavailable-export).

- [x] Record design approval for [W2-12 Work sign-in and account discovery](design.md#w2-12-work-sign-in-and-account-discovery) with acceptance criteria [P27-25](specs/mobile-account-controls/spec.md#scenario-p27-25-keep-the-last-approved-sign-in-route).

- [x] Record design approval for [W2-16 Breach reports that lose their source](design.md#w2-16-breach-reports-that-lose-their-source) with acceptance criteria [P30-12](specs/mobile-account-controls/spec.md#scenario-p30-12-deduplicate-private-incident-alerts).
