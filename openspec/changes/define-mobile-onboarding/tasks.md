## 1. Capture the reviewed onboarding design

- [x] 1.1 Catalog screens 01–08 and their review variants in the [mobile design catalog](../../../requirements/mobile-design-catalog.md). Verify each screen has a numbered preview, recorded decision and link to its requirement.
- [x] 1.2 Document entry, completion, cancellation and interruption routes in the [workflow map](design.md#navigation-and-ownership). Check new, returning, work and passphrase-only paths.
- [x] 1.3 Record the [acceptance scenarios](specs/mobile-onboarding/spec.md) for each screen and shared transitions. Check that each screen has distinct scenario IDs and observable outcomes.

- [x] 1.4 Record the approved [My vaults design](../../../requirements/mobile-design-catalog.md#09-my-vaults) and verify [M09-01 through M09-12](specs/mobile-vault-directory/spec.md) link the directory to sign-in, creation, optional phone setup and import.
- [x] 1.5 Record group A approval for the [Quick access integration](../../../requirements/mobile-design-catalog.md#10-personal-vault-contents) and [seven inbound routes](design.md#integration-review-for-screen-10) covered by [M10-01 through M10-12](specs/mobile-vault-contents/spec.md). Preserve the approved layout and independent lock behavior.
- [x] 1.6 Map P01–P03 to their [source preview IDs](coverage.md). Check the difference between the original preview numbering and mobile review screens 01–10.

## Formal specification decision

- [x] Reconcile P01–P03 with the [governing requirements and future checks](design.md#review-before-adoption). Trace all 79 scenarios to the [original routes](coverage.md).
- [x] Record Brett’s formal approval for [P01–P03 in the adoption record](../../../requirements/mobile-spec-adoption.md#p01-p03) on 2026-12-28. All 79 scenarios adopted without exclusions. Scope limited to design and specification.

## Speckit handoff

- [x] Prepare the design-only feature draft [004-mobile-onboarding](../../../specs/004-mobile-onboarding/spec.md) for P01–P03 and link all [79 planned checks](../../../specs/004-mobile-onboarding/acceptance.md) to adopted cases. Review the [specification checklist](../../../specs/004-mobile-onboarding/checklists/requirements.md).
- [x] Record Brett’s approval of the [combined handoff](../../../requirements/mobile-speckit-handoff.md#evidence-and-decision) on 2026-12-28 for `004-mobile-onboarding` without exclusions. Approval covers design and specification only.

## 2. Reconcile and hand off before implementation

- [x] 2.1 Reconcile the two Android countdown scenarios with M06-06 and M06-07 in the mobile specification. Preserve original qualification evidence. [W2-01](design.md#w2-01-one-verification-clock) is approved for design.
- [ ] 2.2 Compare [W2-12](design.md#w2-12-work-sign-in-and-account-discovery) with the enabled identity policy. Record allowed providers and any remaining restrictions for M02 through M04 before declaring support. The [scoped comparison](identity-policy-review.md) records the hosted QA primary route and code-level provider rules; the protected account policy, work membership and M02–M04 mobile flow still need qualification.
- [ ] 2.3 Confirm the [W2-15 client and file matrix](../define-mobile-data-portability/design.md#eligible-files-and-client-limits) against actual platform support. Keep unsupported versions unavailable and record observed outcomes for M07 and M08 separately. The [source-level comparison](file-support-review.md) identifies admitted browser formats and client gaps; device and output evidence remain due at RC1.
- [ ] 2.4 When implementation is authorized, confirm the final feature identity and review the planned checks for every screen and MX scenario against the supported clients. Keep implementation tasks in that feature.
- [ ] 2.5 At final release testing, link observed results for the supported non-Apple clients, including accessible navigation, interrupted actions and standalone use without openWallet. Leave untested cases open.

## Wave two decisions

- [x] Record design approval for [W2-01 One verification clock](design.md#w2-01-one-verification-clock) with acceptance criteria [M06-09](specs/mobile-onboarding/spec.md#scenario-m06-09-expire-a-verification-during-a-silent-check), [M06-10](specs/mobile-onboarding/spec.md#scenario-m06-10-return-after-the-phone-sleeps).

- [x] Record design approval for [W2-12 Work sign-in and account discovery](design.md#w2-12-work-sign-in-and-account-discovery) with acceptance criteria [M02-04](specs/mobile-onboarding/spec.md#scenario-m02-04-delay-organization-disclosure), [M04-07](specs/mobile-onboarding/spec.md#scenario-m04-07-require-a-bound-work-identity).

- [x] Record design approval for [W2-15 Supported files and kit recovery](design.md#w2-15-supported-files-and-kit-recovery) with acceptance criteria [M08-10](specs/mobile-onboarding/spec.md#scenario-m08-10-check-the-local-format-list), [M07-09](specs/mobile-onboarding/spec.md#scenario-m07-09-handle-missing-private-output).
