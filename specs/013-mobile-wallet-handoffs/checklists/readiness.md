# Implementation readiness checklist · 013 Connect passkey and agent sign-ins

**Purpose** · Review the written scope, dependencies, failure cases and measurable outcomes before implementation.

**Created** · 2026-12-28

**Feature** · [Specification](../spec.md) · [Readiness assessment](../readiness.md) · [Acceptance](../acceptance.md)

**Ownership** · The reviewer owns these markers. A checked item means the written criterion is satisfactory. It supplies no implementation or product evidence. The independent assessment is recorded in the linked review.

**Reviewer decision** · Brett approved all readiness recommendations on 2026-12-28 for design and specification only. These marks record acceptance of the written requirements and planned checks. Implementation and product evidence remain open.

## Scope and dependencies

- [x] CHK001 Are the required inputs from 004, 005, 009, 026, 027, 028 and 029 and the outcome for missing authority defined separately? [Completeness, Research §Evidence and dependencies]
- [x] CHK002 Do the criteria distinguish an unavailable wallet from confirmed absence and preserve standalone password use without silent fallback? [Recovery, Spec §Decision rules]

## Outcome quality

- [x] CHK003 Does the 60-second maximum expire earlier on context change without creating a link or sign-in? [Measurability, Spec §SC-001 · X01-06, X01-13]
- [x] CHK004 Are the original requester, relying party, account, tenant and current challenge required for a one-use return? [Measurability, Spec §SC-002 · X01-09, X01-14]
- [x] CHK005 Does admission explicitly require both matching authorities, issuer, tenant, earliest expiry and one shared-use decision? [Measurability, Spec §SC-003 · X02-07, X02-12]
- [x] CHK006 Is revocation ordered against admission with zero new dispatches and at most one bounded reconciliation? [Measurability, Spec §SC-004 · X02-10, X02-13]

## Privacy and consistency

- [x] CHK007 Is focus restoration after cancellation specified independently of credential disclosure or a second assertion? [Accessibility and privacy, Spec §Edge Cases · Quickstart §Later qualification]
- [x] CHK008 Are the failure outcomes in the interaction contracts consistent with the approved scope of A01, A10, A11? [Consistency, Spec §Decision rules]

## Notes

Related decisions · [R01](../../../requirements/mobile-speckit-readiness.md#r01) · [R02](../../../requirements/mobile-speckit-readiness.md#r02) · [R05](../../../requirements/mobile-speckit-readiness.md#r05) · [R06](../../../requirements/mobile-speckit-readiness.md#r06) · [R07](../../../requirements/mobile-speckit-readiness.md#r07). The Spec Kit implementation workflow reads this checklist and leaves its markers to the reviewer. Keep product evidence separate.
