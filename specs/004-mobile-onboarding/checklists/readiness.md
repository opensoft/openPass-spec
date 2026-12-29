# Implementation readiness checklist · 004 Sign in and open Personal

**Purpose** · Review the written scope, dependencies, failure cases and measurable outcomes before implementation.

**Created** · 2026-12-28

**Feature** · [Specification](../spec.md) · [Readiness assessment](../readiness.md) · [Acceptance](../acceptance.md)

**Ownership** · The reviewer owns these markers. A checked item means the written criterion is satisfactory. It supplies no implementation or product evidence. The independent assessment is recorded in the linked review.

**Reviewer decision** · Brett approved all readiness recommendations on 2026-12-28 for design and specification only. These marks record acceptance of the written requirements and planned checks. Implementation and product evidence remain open.

## Scope and dependencies

- [x] CHK001 Is a first Personal vault defined without requiring an optional wallet or import? [Completeness, Research §Evidence and dependencies]
- [x] CHK002 Is a provider cancellation distinguished from an unavailable wallet without making a saved login necessary for account sign-in? [Recovery, Spec §Decision rules]

## Outcome quality

- [x] CHK003 Does the creation criterion distinguish resuming the same Personal vault from starting another after an uncertain reply? [Measurability, Spec §SC-001 · M05-04, M08-09]
- [x] CHK004 Do the timing rules distinguish the 180-second verification window, warning at 36 seconds remaining, 15-second silent checks and independent vault inactivity? [Measurability, Spec §SC-002 · M09-03, M09-05]
- [x] CHK005 Does the lock criterion cover every retained query, selection and protected row across a return? [Measurability, Spec §SC-003 · M10-06, M10-11]

## Privacy and consistency

- [x] CHK006 Is the textual warning independent of the shield color and accessible without exposing protected rows? [Accessibility and privacy, Spec §Edge Cases · Quickstart §Later qualification]
- [x] CHK007 Are the failure outcomes in the interaction contracts consistent with the approved scope of A01, A02? [Consistency, Spec §Decision rules]

## Notes

Related decisions · [R01](../../../requirements/mobile-speckit-readiness.md#r01) · [R02](../../../requirements/mobile-speckit-readiness.md#r02) · [R05](../../../requirements/mobile-speckit-readiness.md#r05) · [R06](../../../requirements/mobile-speckit-readiness.md#r06). The Spec Kit implementation workflow reads this checklist and leaves its markers to the reviewer. Keep product evidence separate.
