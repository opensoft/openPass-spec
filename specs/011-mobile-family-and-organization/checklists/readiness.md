# Implementation readiness checklist · 011 Manage membership, succession and recovery

**Purpose** · Review the written scope, dependencies, failure cases and measurable outcomes before implementation.

**Created** · 2026-12-28

**Feature** · [Specification](../spec.md) · [Readiness assessment](../readiness.md) · [Acceptance](../acceptance.md)

**Ownership** · The reviewer owns these markers. A checked item means the written criterion is satisfactory. It supplies no implementation or product evidence. The independent assessment is recorded in the linked review.

**Reviewer decision** · Brett approved all readiness recommendations on 2026-12-28 for design and specification only. These marks record acceptance of the written requirements and planned checks. Implementation and product evidence remain open.

## Scope and dependencies

- [x] CHK001 Are the required inputs from 007, 009 and 010 and the outcome for missing authority defined separately? [Completeness, Research §Evidence and dependencies]
- [x] CHK002 Can a cancellation committed before release be distinguished from immediate revocation after release? [Recovery, Spec §Decision rules]

## Outcome quality

- [x] CHK003 Does the role preview preserve an eligible direct Editor grant after the inherited Viewer path ends? [Measurability, Spec §SC-001 · P38-07, P38-12]
- [x] CHK004 Do transfer rules cover the intended successor, current owner and both resulting roles through acceptance, cancellation, decline or expiry? [Measurability, Spec §SC-002 · P38-16, P38-22]
- [x] CHK005 Does the plan distinguish one household helper from two distinct company approvers and respect stricter policy? [Measurability, Spec §SC-003 · P39-11, P39-13]
- [x] CHK006 Is the viewing limit anchored to scheduled release with independent treatment of pre-release and closure notice failures? [Measurability, Spec §SC-004 · P40-12, P40-13]

## Privacy and consistency

- [x] CHK007 Are waiting and viewing deadlines independently labeled and usable without countdown or color alone? [Accessibility and privacy, Spec §Edge Cases · Quickstart §Later qualification]
- [x] CHK008 Are the failure outcomes in the interaction contracts consistent with the approved scope of A08? [Consistency, Spec §Decision rules]

## Notes

Related decisions · [R01](../../../requirements/mobile-speckit-readiness.md#r01) · [R06](../../../requirements/mobile-speckit-readiness.md#r06). The Spec Kit implementation workflow reads this checklist and leaves its markers to the reviewer. Keep product evidence separate.
