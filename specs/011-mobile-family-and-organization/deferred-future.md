# 011 · Company administration, recovery help and emergency viewing

**openPass · Future 08 · Design approved by Brett · Delivery deferred · 2026-12-29**

[Joint decisions](../../requirements/mobile-deferred-future.md#decisions) · [OpenSpec design](../../openspec/changes/define-mobile-family-and-organization/design.md#deferred-future-review) · [Requirements](spec.md) · [Plan](plan.md) · [Acceptance](acceptance.md) · [Tasks](tasks.md) · [Scope](delivery-scope.md)

Keep three entries with independent eligibility. Ordinary administrators manage the company. A recovery helper supplies a decision only. A beneficiary can receive temporary, narrowly scoped viewing only.

**Predecessors** · [007](../007-mobile-sharing/delivery-baseline.md), [009](../009-mobile-account-controls/delivery-baseline.md), [010](../010-mobile-access-continuity/delivery-baseline.md)

Recheck the 007 path comparison and the 009 exit gate using the current roster. Under 010 an eligible phone and current owner proof remain necessary. Neither plan bypasses managed limits or changes passkey custody.

**What stays separate.** Keep P38 management, P39 helper approval and P40 temporary viewing separate. P38-22 on P38.10 supplies the current roster check for the two deferred Beta handoff cases. The departing household owner becomes Member and the outgoing company owner becomes ordinary Admin after confirmed acceptance. Recheck voluntary departure separately. Mandatory removal takes priority. No change transfers vault ownership or exposes Personal.

## Screen index

110 deferred combinations · 39 scenarios · 35 source previews. Each review uses fictional inputs. Brett approved the suggested labels and expected outcomes for design and specification only. Every client remains outside delivery for these rows.

| Preview | Suggested label | Rows | Destination |
| --- | --- | ---: | --- |
| [P38.4 · Organization](#screen-p384) | Manage Northstar | 3 | P38.4 · openPass |
| [P38.5 · Company domains](#screen-p385) | Company domains | 5 | P38.5 · openPass |
| [P38.6 · Verify a domain](#screen-p386) | Check domain control | 3 | P38.6 · openPass |
| [P38.7 · Join requests](#screen-p387) | Review a join request | 3 | P38.7 · openPass |
| [P38.8 · Groups](#screen-p388) | Review company groups | 2 | P38.8 · openPass |
| [P38.9 · Manage group](#screen-p389) | Compare Design team access | 3 | P38.9 · openPass |
| [P38.10 · Administrators](#screen-p3810) | Check administrator coverage | 4 | P38.10 · openPass |
| [P39.1 · Recovery plans](#screen-p391) | Choose a recovery plan | 3 | P39.1 · openPass |
| [P39.2 · Family contacts](#screen-p392) | Choose a family helper | 3 | P39.2 · openPass |
| [P39.3 · Contact invitation](#screen-p393) | Review helper invitation | 3 | P39.3 · openPass |
| [P39.4 · Organization policy](#screen-p394) | Review organization recovery | 3 | P39.4 · openPass |
| [P39.5 · Assign administrators](#screen-p395) | Designate recovery approvers | 3 | P39.5 · openPass |
| [P39.6 · Request help](#screen-p396) | Request recovery help | 3 | P39.6 · openPass |
| [P39.7 · Approval progress](#screen-p397) | Track independent approvals | 4 | P39.7 · openPass |
| [P39.8 · Family approval](#screen-p398) | Review a household request | 3 | P39.8 · openPass |
| [P39.9 · Admin approval](#screen-p399) | Review an organization request | 3 | P39.9 · openPass |
| [P39.10 · Ready to restore](#screen-p3910) | Verify the remaining proofs | 4 | P39.10 · openPass |
| [P39.11 · New passphrase](#screen-p3911) | Confirm a new passphrase | 3 | P39.11 · openPass |
| [P39.12 · Access restored](#screen-p3912) | Recovery confirmed | 3 | P39.12 · openPass |
| [P39.13 · Expired request](#screen-p3913) | Start a fresh request | 3 | P39.13 · openPass |
| [P40.1 · Emergency Access](#screen-p401) | Emergency access | 2 | P40.1 · openPass |
| [P40.2 · Add beneficiary](#screen-p402) | Choose a beneficiary | 2 | P40.2 · openPass |
| [P40.3 · Choose vaults](#screen-p403) | Select private vaults | 3 | P40.3 · openPass |
| [P40.4 · Waiting period](#screen-p404) | Set the waiting period | 3 | P40.4 · openPass |
| [P40.5 · Notifications](#screen-p405) | Check emergency notices | 4 | P40.5 · openPass |
| [P40.6 · Review invitation](#screen-p406) | Review beneficiary invitation | 3 | P40.6 · openPass |
| [P40.7 · Accept invitation](#screen-p407) | Accept this designation | 3 | P40.7 · openPass |
| [P40.8 · Request access](#screen-p408) | Request emergency viewing | 3 | P40.8 · openPass |
| [P40.9 · Waiting for access](#screen-p409) | Waiting for release | 4 | P40.9 · openPass |
| [P40.10 · Owner notification](#screen-p4010) | Review an emergency alert | 3 | P40.10 · openPass |
| [P40.11 · Review request](#screen-p4011) | Decide a pending request | 4 | P40.11 · openPass |
| [P40.12 · Cancel request](#screen-p4012) | Stop the pending request | 3 | P40.12 · openPass |
| [P40.13 · Cancellation receipt](#screen-p4013) | Check cancellation status | 3 | P40.13 · openPass |
| [P40.14 · Beneficiary access](#screen-p4014) | View approved vaults | 3 | P40.14 · openPass |
| [P40.15 · Revoke access](#screen-p4015) | End emergency viewing | 3 | P40.15 · openPass |

## How to read the checks

The combination ID links to the adopted scenario and its trigger. Apply the stated outcome on this screen only. The task order in each row is rule, view, flow, then feature close. A second criterion indicates an additional check. It adds no scenario. See the [row register](../../requirements/mobile-deferred-future.csv) for exact source lines and return owners.

**When interrupted.** Use one authoritative result for each invitation, approval, cancellation and release. Withhold data on unknown identity, notice status, scope, policy, key authority or time. Do not disclose a protected roster to an unmatched person. Return focus to the initiating control or a safe heading. Announce changes once in text, without reading protected values. On lost authority, redact the view and discard stale consent. Check the original operation before any retry.

### Screen P38.4

**Organization** · Suggested label “Manage Northstar”

Bind the directory to the signed-in service, issuer, tenant and subject. Account changes clear the list. A verified phone alone confers no management rights.

| Combination and visual | Observable result for this screen | Story and checks | Tasks |
| --- | --- | --- | --- |
| [011-US1-P38-02-P38.4](../../openspec/changes/define-mobile-family-and-organization/specs/mobile-family-and-organization/spec.md#scenario-p38-02-discover-an-organization) · [View](../../requirements/mobile-design-catalog.md#33-family-and-organization-management) | Show discovery and the membership review as separate steps. A verified company never implies automatic membership. | US1 · SC-001 · [FR-001](../../specs/011-mobile-family-and-organization/contracts/interactions.md#fr-001) | T007 · T006 · T009 · T025 |
| [011-US1-P38-03-P38.4](../../openspec/changes/define-mobile-family-and-organization/specs/mobile-family-and-organization/spec.md#scenario-p38-03-manage-groups-and-administrators) · [View](../../requirements/mobile-design-catalog.md#33-family-and-organization-management) | Expose only permitted group and admin controls. Route every change through its own impact review. | US1 · SC-001 · [FR-001](../../specs/011-mobile-family-and-organization/contracts/interactions.md#fr-001) | T008 · T006 · T009 · T025 |
| [011-US1-P38-05-P38.4](../../openspec/changes/define-mobile-family-and-organization/specs/mobile-family-and-organization/spec.md#scenario-p38-05-open-the-current-directory) · [View](../../requirements/mobile-design-catalog.md#33-family-and-organization-management) | Show current role, active members and permitted work separately from pending requests. Preserve standalone Personal and all vault locks. | US1 · SC-001 · [FR-001](../../specs/011-mobile-family-and-organization/contracts/interactions.md#fr-001) | T005 · T006 · T009 · T025 |

[Screen index](#screen-index)

### Screen P38.5

**Company domains** · Suggested label “Company domains”

Use simulated DNS results only. Do not suggest a company for a failed, pending or stale proof. Recheck the exact company context before retry.

| Combination and visual | Observable result for this screen | Story and checks | Tasks |
| --- | --- | --- | --- |
| [011-US1-P38-02-P38.5](../../openspec/changes/define-mobile-family-and-organization/specs/mobile-family-and-organization/spec.md#scenario-p38-02-discover-an-organization) · [View](../../requirements/mobile-design-catalog.md#33-family-and-organization-management) | Show Northstar and its verified exact domain. List checks still needed before a matching person can apply. | US1 · SC-001 · [FR-001](../../specs/011-mobile-family-and-organization/contracts/interactions.md#fr-001) | T007 · T006 · T009 · T025 |
| [011-US1-P38-09-P38.5](../../openspec/changes/define-mobile-family-and-organization/specs/mobile-family-and-organization/spec.md#scenario-p38-09-prove-control-of-one-company-domain) · [View](../../requirements/mobile-design-catalog.md#33-family-and-organization-management) | Treat northstar.example and studio.northstar.example independently. Offer Correct record on failure and Check again while pending. | US1 · SC-001 · [FR-001](../../specs/011-mobile-family-and-organization/contracts/interactions.md#fr-001) | T007 · T006 · T009 · T025 |
| [011-US1-P38-10-P38.5](../../openspec/changes/define-mobile-family-and-organization/specs/mobile-family-and-organization/spec.md#scenario-p38-10-offer-optional-discovery-after-sign-in) · [View](../../requirements/mobile-design-catalog.md#33-family-and-organization-management) | After required sign-in offer an optional request only for a verified exact email match with discovery enabled. Skip reveals no roster. | US1 · SC-001 · [FR-001](../../specs/011-mobile-family-and-organization/contracts/interactions.md#fr-001) | T007 · T006 · T009 · T025 |
| [011-US1-P38-11-P38.5](../../openspec/changes/define-mobile-family-and-organization/specs/mobile-family-and-organization/spec.md#scenario-p38-11-decide-a-named-join-request) · [View](../../requirements/mobile-design-catalog.md#33-family-and-organization-management) | Changing eligibility sends the named request back for review. A domain check alone never approves a waiting applicant. | US1 · SC-001 · [FR-001](../../specs/011-mobile-family-and-organization/contracts/interactions.md#fr-001) | T007 · T006 · T009 · T025 |
| [011-US1-P38-19-P38.5](../../openspec/changes/define-mobile-family-and-organization/specs/mobile-family-and-organization/spec.md#scenario-p38-19-lose-access-during-a-review) · [View](../../requirements/mobile-design-catalog.md#33-family-and-organization-management) | On loss of connection, identity or authority conceal the proof and disable decisions. Reconcile outstanding results on return. | US1 · SC-001 · [FR-001](../../specs/011-mobile-family-and-organization/contracts/interactions.md#fr-001) | T005 · T006 · T009 · T025 |

[Screen index](#screen-index)

### Screen P38.6

**Verify a domain** · Suggested label “Check domain control”

Keep the challenge bound to one company and exact domain. A replaced challenge cannot verify a domain through a delayed response.

| Combination and visual | Observable result for this screen | Story and checks | Tasks |
| --- | --- | --- | --- |
| [011-US1-P38-02-P38.6](../../openspec/changes/define-mobile-family-and-organization/specs/mobile-family-and-organization/spec.md#scenario-p38-02-discover-an-organization) · [View](../../requirements/mobile-design-catalog.md#33-family-and-organization-management) | Present Northstar’s verification separately from discovery settings and applicant checks. | US1 · SC-001 · [FR-001](../../specs/011-mobile-family-and-organization/contracts/interactions.md#fr-001) | T007 · T006 · T009 · T025 |
| [011-US1-P38-09-P38.6](../../openspec/changes/define-mobile-family-and-organization/specs/mobile-family-and-organization/spec.md#scenario-p38-09-prove-control-of-one-company-domain) · [View](../../requirements/mobile-design-catalog.md#33-family-and-organization-management) | Show a fictional TXT name, value and exact target. Mark verified only on a current matching result. Otherwise explain missing or incorrect proof. | US1 · SC-001 · [FR-001](../../specs/011-mobile-family-and-organization/contracts/interactions.md#fr-001) | T007 · T006 · T009 · T025 |
| [011-US1-P38-10-P38.6](../../openspec/changes/define-mobile-family-and-organization/specs/mobile-family-and-organization/spec.md#scenario-p38-10-offer-optional-discovery-after-sign-in) · [View](../../requirements/mobile-design-catalog.md#33-family-and-organization-management) | Even after success, suppress suggestions for lookalikes, unmatched subdomains or unverified email. Require company sign-in. | US1 · SC-001 · [FR-001](../../specs/011-mobile-family-and-organization/contracts/interactions.md#fr-001) | T007 · T006 · T009 · T025 |

[Screen index](#screen-index)

### Screen P38.7

**Join requests** · Suggested label “Review a join request”

Block self-review. A stale or replayed decision must show the current outcome. Leaving review keeps an undecided request pending.

| Combination and visual | Observable result for this screen | Story and checks | Tasks |
| --- | --- | --- | --- |
| [011-US1-P38-02-P38.7](../../openspec/changes/define-mobile-family-and-organization/specs/mobile-family-and-organization/spec.md#scenario-p38-02-discover-an-organization) · [View](../../requirements/mobile-design-catalog.md#33-family-and-organization-management) | Show Morgan Hall’s verified identity, Northstar and required checks separately from the proposed Member role. | US1 · SC-001 · [FR-001](../../specs/011-mobile-family-and-organization/contracts/interactions.md#fr-001) | T007 · T006 · T009 · T025 |
| [011-US1-P38-10-P38.7](../../openspec/changes/define-mobile-family-and-organization/specs/mobile-family-and-organization/spec.md#scenario-p38-10-offer-optional-discovery-after-sign-in) · [View](../../requirements/mobile-design-catalog.md#33-family-and-organization-management) | Preview the information sent to Northstar. Explicit Request creates one pending entry. Skip keeps accounts separate. | US1 · SC-001 · [FR-001](../../specs/011-mobile-family-and-organization/contracts/interactions.md#fr-001) | T007 · T006 · T009 · T025 |
| [011-US1-P38-11-P38.7](../../openspec/changes/define-mobile-family-and-organization/specs/mobile-family-and-organization/spec.md#scenario-p38-11-decide-a-named-join-request) · [View](../../requirements/mobile-design-catalog.md#33-family-and-organization-management) | Recheck reviewer, applicant, policy, domain and version. Approve membership alone or deny this request. Notify both parties and refresh counts. | US1 · SC-001 · [FR-001](../../specs/011-mobile-family-and-organization/contracts/interactions.md#fr-001) | T007 · T006 · T009 · T025 |

[Screen index](#screen-index)

### Screen P38.8

**Groups** · Suggested label “Review company groups”

Limit membership editing to authorized managers. The vault owner retains all grant controls.

| Combination and visual | Observable result for this screen | Story and checks | Tasks |
| --- | --- | --- | --- |
| [011-US1-P38-03-P38.8](../../openspec/changes/define-mobile-family-and-organization/specs/mobile-family-and-organization/spec.md#scenario-p38-03-manage-groups-and-administrators) · [View](../../requirements/mobile-design-catalog.md#33-family-and-organization-management) | Summarize each group’s active members and existing permissions. Opening a group changes no role or authority. | US1 · SC-001 · [FR-001](../../specs/011-mobile-family-and-organization/contracts/interactions.md#fr-001) | T008 · T006 · T009 · T025 |
| [011-US1-P38-12-P38.8](../../openspec/changes/define-mobile-family-and-organization/specs/mobile-family-and-organization/spec.md#scenario-p38-12-compare-effective-group-permissions) · [View](../../requirements/mobile-design-catalog.md#33-family-and-organization-management) | For Riley show the existing Viewer path that joining Design team would add. Identify restrictions and other direct grants first. | US1 · SC-001 · [FR-001](../../specs/011-mobile-family-and-organization/contracts/interactions.md#fr-001) | T008 · T006 · T009 · T025 |

[Screen index](#screen-index)

### Screen P38.9

**Manage group** · Suggested label “Compare Design team access”

Require a current active member in this company. Recompute on changed grants, membership or policy. Cancel leaves the roster intact.

| Combination and visual | Observable result for this screen | Story and checks | Tasks |
| --- | --- | --- | --- |
| [011-US1-P38-03-P38.9](../../openspec/changes/define-mobile-family-and-organization/specs/mobile-family-and-organization/spec.md#scenario-p38-03-manage-groups-and-administrators) · [View](../../requirements/mobile-design-catalog.md#33-family-and-organization-management) | Name each affected vault and compare effective duties and access before allowing an explicit change. | US1 · SC-001 · [FR-001](../../specs/011-mobile-family-and-organization/contracts/interactions.md#fr-001) | T008 · T006 · T009 · T025 |
| [011-US1-P38-12-P38.9](../../openspec/changes/define-mobile-family-and-organization/specs/mobile-family-and-organization/spec.md#scenario-p38-12-compare-effective-group-permissions) · [View](../../requirements/mobile-design-catalog.md#33-family-and-organization-management) | Removing Jamie Reed ends Design team Viewer on Northstar studio. Direct Editor survives. Show both sources on the receipt. | US1 · SC-001 · [FR-001](../../specs/011-mobile-family-and-organization/contracts/interactions.md#fr-001) | T008 · T006 · T009 · T025 |
| [011-US1-P38-13-P38.9](../../openspec/changes/define-mobile-family-and-organization/specs/mobile-family-and-organization/spec.md#scenario-p38-13-remove-the-final-group-path) · [View](../../requirements/mobile-design-catalog.md#33-family-and-organization-management) | On last-path removal deny online use and stale writes at once. Clear clients on notice. Keep writes paused until rotation succeeds. Retry only rotation and warn about old copies and website secrets. | US1 · SC-001 · [FR-001](../../specs/011-mobile-family-and-organization/contracts/interactions.md#fr-001) | T008 · T006 · T009 · T025 |

[Screen index](#screen-index)

### Screen P38.10

**Administrators** · Suggested label “Check administrator coverage”

Require an owner and at least one other active ordinary admin. Ordinary administration grants no item, vault, Super Admin recovery, helper or beneficiary rights.

| Combination and visual | Observable result for this screen | Story and checks | Tasks |
| --- | --- | --- | --- |
| [011-US1-P38-03-P38.10](../../openspec/changes/define-mobile-family-and-organization/specs/mobile-family-and-organization/spec.md#scenario-p38-03-manage-groups-and-administrators) · [View](../../requirements/mobile-design-catalog.md#33-family-and-organization-management) | Compare duties and pending transfers before confirmation. Prevent self-elevation and show the remaining eligible count. | US1 · SC-001 · [FR-001](../../specs/011-mobile-family-and-organization/contracts/interactions.md#fr-001) | T008 · T006 · T009 · T025 |
| [011-US1-P38-14-P38.10](../../openspec/changes/define-mobile-family-and-organization/specs/mobile-family-and-organization/spec.md#scenario-p38-14-protect-admin-duties-and-minimum-coverage) · [View](../../requirements/mobile-design-catalog.md#33-family-and-organization-management) | Recheck concurrent demotions and invalidate requests dependent on lost eligibility. Refuse voluntary gaps in coverage without delaying forced offboarding. | US1 · SC-001 · [FR-001](../../specs/011-mobile-family-and-organization/contracts/interactions.md#fr-001) | T008 · T006 · T009 · T025 |
| [011-US2-P38-16-P38.10](../../openspec/changes/define-mobile-family-and-organization/specs/mobile-family-and-organization/spec.md#scenario-p38-16-verify-the-intended-successor-independently) · [View](../../requirements/mobile-design-catalog.md#33-family-and-organization-management) | Verify Taylor independently against the current request, deadline and policy. On confirmed acceptance update owner and outgoing Admin together, with matching receipts and unchanged vault rights. | US2 · SC-002 · [FR-001](../../specs/011-mobile-family-and-organization/contracts/interactions.md#fr-001) | T011 · T012 · T014 · T025 |
| [011-US2-P38-22-P38.10](../../openspec/changes/define-mobile-family-and-organization/specs/mobile-family-and-organization/spec.md#scenario-p38-22-recheck-a-departing-administrator) · [View](../../requirements/mobile-design-catalog.md#33-family-and-organization-management) | If Jamie loses eligibility, keep Alex until another admin qualifies for voluntary exit. Mandatory removal ends authority immediately and routes uncovered work to authorized recovery. | US2 · SC-002 · [FR-001](../../specs/011-mobile-family-and-organization/contracts/interactions.md#fr-001) | T013 · T012 · T014 · T025 |

[Screen index](#screen-index)

### Screen P39.1

**Recovery plans** · Suggested label “Choose a recovery plan”

Preserve standalone kit recovery. An unavailable assisted policy cannot lower proof requirements or replace a valid plan.

| Combination and visual | Observable result for this screen | Story and checks | Tasks |
| --- | --- | --- | --- |
| [011-US3-P39-01-P39.1](../../openspec/changes/define-mobile-family-and-organization/specs/mobile-family-and-organization/spec.md#scenario-p39-01-configure-helpers) · [View](../../requirements/mobile-previews/46-01.png) | Offer one accepted household helper or at least two distinct designated organization approvers for one current scope. | US3 · SC-003 · [FR-002](../../specs/011-mobile-family-and-organization/contracts/interactions.md#fr-002) | T016 · T017 · T019 · T025 |
| [011-US3-P39-05-P39.1](../../openspec/changes/define-mobile-family-and-organization/specs/mobile-family-and-organization/spec.md#scenario-p39-05-enroll-an-independent-helper) · [View](../../requirements/mobile-previews/46-01.png) | Identify the owner, vault and independent helper duty. Explain that a helper cannot see the vault. | US3 · SC-003 · [FR-002](../../specs/011-mobile-family-and-organization/contracts/interactions.md#fr-002) | T016 · T017 · T019 · T025 |
| [011-US3-P39-11-P39.1](../../openspec/changes/define-mobile-family-and-organization/specs/mobile-family-and-organization/spec.md#scenario-p39-11-refuse-a-plan-without-enough-approvers) · [View](../../requirements/mobile-previews/46-01.png) | Count only independent eligible identities. Show the shortfall and block activation if the required number cannot be enforced. | US3 · SC-003 · [FR-002](../../specs/011-mobile-family-and-organization/contracts/interactions.md#fr-002) | T016 · T017 · T019 · T025 |

[Screen index](#screen-index)

### Screen P39.2

**Family contacts** · Suggested label “Choose a family helper”

An unaccepted invitation contributes zero. Household membership by itself carries no recovery authority.

| Combination and visual | Observable result for this screen | Story and checks | Tasks |
| --- | --- | --- | --- |
| [011-US3-P39-01-P39.2](../../openspec/changes/define-mobile-family-and-organization/specs/mobile-family-and-organization/spec.md#scenario-p39-01-configure-helpers) · [View](../../requirements/mobile-previews/46-02.png) | Separate available contacts from accepted helpers and show the minimum required for this vault. | US3 · SC-003 · [FR-002](../../specs/011-mobile-family-and-organization/contracts/interactions.md#fr-002) | T016 · T017 · T019 · T025 |
| [011-US3-P39-05-P39.2](../../openspec/changes/define-mobile-family-and-organization/specs/mobile-family-and-organization/spec.md#scenario-p39-05-enroll-an-independent-helper) · [View](../../requirements/mobile-previews/46-02.png) | Exclude the owner. Show the intended contact and protected account beside the invitation action. | US3 · SC-003 · [FR-002](../../specs/011-mobile-family-and-organization/contracts/interactions.md#fr-002) | T016 · T017 · T019 · T025 |
| [011-US3-P39-11-P39.2](../../openspec/changes/define-mobile-family-and-organization/specs/mobile-family-and-organization/spec.md#scenario-p39-11-refuse-a-plan-without-enough-approvers) · [View](../../requirements/mobile-previews/46-02.png) | Detect duplicate accounts for the same person. Recalculate the eligible count before replacing the current contact. | US3 · SC-003 · [FR-002](../../specs/011-mobile-family-and-organization/contracts/interactions.md#fr-002) | T016 · T017 · T019 · T025 |

[Screen index](#screen-index)

### Screen P39.3

**Contact invitation** · Suggested label “Review helper invitation”

Require the intended person to verify and accept. Decline, withdrawal or expiry leaves the previous valid plan in place.

| Combination and visual | Observable result for this screen | Story and checks | Tasks |
| --- | --- | --- | --- |
| [011-US3-P39-01-P39.3](../../openspec/changes/define-mobile-family-and-organization/specs/mobile-family-and-organization/spec.md#scenario-p39-01-configure-helpers) · [View](../../requirements/mobile-previews/46-03.png) | Explain the limited approval duty and absence of item access to both parties. | US3 · SC-003 · [FR-002](../../specs/011-mobile-family-and-organization/contracts/interactions.md#fr-002) | T016 · T017 · T019 · T025 |
| [011-US3-P39-05-P39.3](../../openspec/changes/define-mobile-family-and-organization/specs/mobile-family-and-organization/spec.md#scenario-p39-05-enroll-an-independent-helper) · [View](../../requirements/mobile-previews/46-03.png) | Name the helper, requesting account and vault before sending. Show Pending until independent acceptance. | US3 · SC-003 · [FR-002](../../specs/011-mobile-family-and-organization/contracts/interactions.md#fr-002) | T016 · T017 · T019 · T025 |
| [011-US3-P39-11-P39.3](../../openspec/changes/define-mobile-family-and-organization/specs/mobile-family-and-organization/spec.md#scenario-p39-11-refuse-a-plan-without-enough-approvers) · [View](../../requirements/mobile-previews/46-03.png) | Reject a self-invitation or repeated identity and leave the active threshold unchanged. | US3 · SC-003 · [FR-002](../../specs/011-mobile-family-and-organization/contracts/interactions.md#fr-002) | T016 · T017 · T019 · T025 |

[Screen index](#screen-index)

### Screen P39.4

**Organization policy** · Suggested label “Review organization recovery”

If the service cannot verify and consume all decisions together, keep the plan unavailable. Do not fall back to one decision.

| Combination and visual | Observable result for this screen | Story and checks | Tasks |
| --- | --- | --- | --- |
| [011-US3-P39-01-P39.4](../../openspec/changes/define-mobile-family-and-organization/specs/mobile-family-and-organization/spec.md#scenario-p39-01-configure-helpers) · [View](../../requirements/mobile-previews/46-04.png) | Show Northstar’s required independent approvals and any stricter configured minimum for the selected scope. | US3 · SC-003 · [FR-002](../../specs/011-mobile-family-and-organization/contracts/interactions.md#fr-002) | T016 · T017 · T019 · T025 |
| [011-US3-P39-06-P39.4](../../openspec/changes/define-mobile-family-and-organization/specs/mobile-family-and-organization/spec.md#scenario-p39-06-define-a-scoped-approver-set) · [View](../../requirements/mobile-previews/46-04.png) | Identify issuer, tenant, group and protected vault. Separate recovery administration from ordinary item access. | US3 · SC-003 · [FR-002](../../specs/011-mobile-family-and-organization/contracts/interactions.md#fr-002) | T016 · T017 · T019 · T025 |
| [011-US3-P39-11-P39.4](../../openspec/changes/define-mobile-family-and-organization/specs/mobile-family-and-organization/spec.md#scenario-p39-11-refuse-a-plan-without-enough-approvers) · [View](../../requirements/mobile-previews/46-04.png) | For two required decisions with only one supported, explain the capability gap and preserve the existing plan. | US3 · SC-003 · [FR-002](../../specs/011-mobile-family-and-organization/contracts/interactions.md#fr-002) | T016 · T017 · T019 · T025 |

[Screen index](#screen-index)

### Screen P39.5

**Assign administrators** · Suggested label “Designate recovery approvers”

A title or group alone is insufficient. Recheck designated eligibility and policy together at confirmation.

| Combination and visual | Observable result for this screen | Story and checks | Tasks |
| --- | --- | --- | --- |
| [011-US3-P39-01-P39.5](../../openspec/changes/define-mobile-family-and-organization/specs/mobile-family-and-organization/spec.md#scenario-p39-01-configure-helpers) · [View](../../requirements/mobile-previews/46-05.png) | Show two of three designated Northstar approvers as the minimum only where policy allows. | US3 · SC-003 · [FR-002](../../specs/011-mobile-family-and-organization/contracts/interactions.md#fr-002) | T016 · T017 · T019 · T025 |
| [011-US3-P39-06-P39.5](../../openspec/changes/define-mobile-family-and-organization/specs/mobile-family-and-organization/spec.md#scenario-p39-06-define-a-scoped-approver-set) · [View](../../requirements/mobile-previews/46-05.png) | Preview the eligible set within this issuer, tenant and group. Exclude the requester and mark unavailable candidates. | US3 · SC-003 · [FR-002](../../specs/011-mobile-family-and-organization/contracts/interactions.md#fr-002) | T016 · T017 · T019 · T025 |
| [011-US3-P39-11-P39.5](../../openspec/changes/define-mobile-family-and-organization/specs/mobile-family-and-organization/spec.md#scenario-p39-11-refuse-a-plan-without-enough-approvers) · [View](../../requirements/mobile-previews/46-05.png) | If removal would leave too few independent people, block Save and identify how many replacements are needed. | US3 · SC-003 · [FR-002](../../specs/011-mobile-family-and-organization/contracts/interactions.md#fr-002) | T016 · T017 · T019 · T025 |

[Screen index](#screen-index)

### Screen P39.6

**Request help** · Suggested label “Request recovery help”

Require the signed-in owner. Lock the request to the initiating phone, current scope and generation. Never reveal proof material to helpers.

| Combination and visual | Observable result for this screen | Story and checks | Tasks |
| --- | --- | --- | --- |
| [011-US3-P39-02-P39.6](../../openspec/changes/define-mobile-family-and-organization/specs/mobile-family-and-organization/spec.md#scenario-p39-02-decide-a-request) · [View](../../requirements/mobile-previews/46-06.png) | Show the required independent decisions and absolute deadline before sending to eligible helpers. | US3 · SC-003 · [FR-002](../../specs/011-mobile-family-and-organization/contracts/interactions.md#fr-002) | T018 · T017 · T019 · T025 |
| [011-US3-P39-07-P39.6](../../openspec/changes/define-mobile-family-and-organization/specs/mobile-family-and-organization/spec.md#scenario-p39-07-start-one-recovery-request) · [View](../../requirements/mobile-previews/46-06.png) | Start one request for this account, vault, phone and policy. Resend returns to the same request. | US3 · SC-003 · [FR-002](../../specs/011-mobile-family-and-organization/contracts/interactions.md#fr-002) | T018 · T017 · T019 · T025 |
| [011-US3-P39-12-P39.6](../../openspec/changes/define-mobile-family-and-organization/specs/mobile-family-and-organization/spec.md#scenario-p39-12-resolve-the-helper-window-once) · [View](../../requirements/mobile-previews/46-06.png) | Set expiry to 24 hours after issue or the earlier policy limit. A retry preserves that exact instant. | US3 · SC-003 · [FR-002](../../specs/011-mobile-family-and-organization/contracts/interactions.md#fr-002) | T018 · T017 · T019 · T025 |

[Screen index](#screen-index)

### Screen P39.7

**Approval progress** · Suggested label “Track independent approvals”

A denial closes the attempt. Recheck membership and policy on refresh before showing current progress.

| Combination and visual | Observable result for this screen | Story and checks | Tasks |
| --- | --- | --- | --- |
| [011-US3-P39-02-P39.7](../../openspec/changes/define-mobile-family-and-organization/specs/mobile-family-and-organization/spec.md#scenario-p39-02-decide-a-request) · [View](../../requirements/mobile-previews/46-07.png) | Show eligible approvals received and still required with the deadline. An unrelated organization contributes nothing. | US3 · SC-003 · [FR-002](../../specs/011-mobile-family-and-organization/contracts/interactions.md#fr-002) | T018 · T017 · T019 · T025 |
| [011-US3-P39-07-P39.7](../../openspec/changes/define-mobile-family-and-organization/specs/mobile-family-and-organization/spec.md#scenario-p39-07-start-one-recovery-request) · [View](../../requirements/mobile-previews/46-07.png) | Keep one progress record for the initiating phone. Refresh and resend cannot restart its clock. | US3 · SC-003 · [FR-002](../../specs/011-mobile-family-and-organization/contracts/interactions.md#fr-002) | T018 · T017 · T019 · T025 |
| [011-US3-P39-11-P39.7](../../openspec/changes/define-mobile-family-and-organization/specs/mobile-family-and-organization/spec.md#scenario-p39-11-refuse-a-plan-without-enough-approvers) · [View](../../requirements/mobile-previews/46-07.png) | Mark duplicate, self or lost eligibility separately. Never reduce the required number to match available people. | US3 · SC-003 · [FR-002](../../specs/011-mobile-family-and-organization/contracts/interactions.md#fr-002) | T016 · T017 · T019 · T025 |
| [011-US3-P39-12-P39.7](../../openspec/changes/define-mobile-family-and-organization/specs/mobile-family-and-organization/spec.md#scenario-p39-12-resolve-the-helper-window-once) · [View](../../requirements/mobile-previews/46-07.png) | Count a repeated response once. If an approver becomes ineligible close this attempt without releasing material. | US3 · SC-003 · [FR-002](../../specs/011-mobile-family-and-organization/contracts/interactions.md#fr-002) | T018 · T017 · T019 · T025 |

[Screen index](#screen-index)

### Screen P39.8

**Family approval** · Suggested label “Review a household request”

Require the designated verified helper. Reject stale requests and helpers attempting their own recovery.

| Combination and visual | Observable result for this screen | Story and checks | Tasks |
| --- | --- | --- | --- |
| [011-US3-P39-02-P39.8](../../openspec/changes/define-mobile-family-and-organization/specs/mobile-family-and-organization/spec.md#scenario-p39-02-decide-a-request) · [View](../../requirements/mobile-previews/46-08.png) | Show the family requester, replacement phone, vault and deadline. Approve or deny only this request. | US3 · SC-003 · [FR-002](../../specs/011-mobile-family-and-organization/contracts/interactions.md#fr-002) | T018 · T017 · T019 · T025 |
| [011-US3-P39-08-P39.8](../../openspec/changes/define-mobile-family-and-organization/specs/mobile-family-and-organization/spec.md#scenario-p39-08-count-only-eligible-decisions) · [View](../../requirements/mobile-previews/46-08.png) | State the independent count in text before fresh verification. No kit, vault key or content appears. | US3 · SC-003 · [FR-002](../../specs/011-mobile-family-and-organization/contracts/interactions.md#fr-002) | T018 · T017 · T019 · T025 |
| [011-US3-P39-12-P39.8](../../openspec/changes/define-mobile-family-and-organization/specs/mobile-family-and-organization/spec.md#scenario-p39-12-resolve-the-helper-window-once) · [View](../../requirements/mobile-previews/46-08.png) | A repeated tap resolves to the first decision. Denial or expiry closes the request without owner proof access. | US3 · SC-003 · [FR-002](../../specs/011-mobile-family-and-organization/contracts/interactions.md#fr-002) | T018 · T017 · T019 · T025 |

[Screen index](#screen-index)

### Screen P39.9

**Admin approval** · Suggested label “Review an organization request”

Match issuer, tenant, group and role again before accepting a decision. Keep the request hidden outside that scope.

| Combination and visual | Observable result for this screen | Story and checks | Tasks |
| --- | --- | --- | --- |
| [011-US3-P39-02-P39.9](../../openspec/changes/define-mobile-family-and-organization/specs/mobile-family-and-organization/spec.md#scenario-p39-02-decide-a-request) · [View](../../requirements/mobile-previews/46-09.png) | Explain how many independent approvals remain. A single admin cannot satisfy a two-person requirement. | US3 · SC-003 · [FR-002](../../specs/011-mobile-family-and-organization/contracts/interactions.md#fr-002) | T018 · T017 · T019 · T025 |
| [011-US3-P39-08-P39.9](../../openspec/changes/define-mobile-family-and-organization/specs/mobile-family-and-organization/spec.md#scenario-p39-08-count-only-eligible-decisions) · [View](../../requirements/mobile-previews/46-09.png) | Identify the requester, intended phone, protected scope and time. Require independent verification and reject cross-tenant responses. | US3 · SC-003 · [FR-002](../../specs/011-mobile-family-and-organization/contracts/interactions.md#fr-002) | T018 · T017 · T019 · T025 |
| [011-US3-P39-12-P39.9](../../openspec/changes/define-mobile-family-and-organization/specs/mobile-family-and-organization/spec.md#scenario-p39-12-resolve-the-helper-window-once) · [View](../../requirements/mobile-previews/46-09.png) | Ignore duplicate votes. A denial, stale designation or expired window blocks the entire attempt. | US3 · SC-003 · [FR-002](../../specs/011-mobile-family-and-organization/contracts/interactions.md#fr-002) | T018 · T017 · T019 · T025 |

[Screen index](#screen-index)

### Screen P39.10

**Ready to restore** · Suggested label “Verify the remaining proofs”

Meeting the threshold does not unlock a vault. Recheck the current signed-in owner and phone before collecting any proof.

| Combination and visual | Observable result for this screen | Story and checks | Tasks |
| --- | --- | --- | --- |
| [011-US3-P39-03-P39.10](../../openspec/changes/define-mobile-family-and-organization/specs/mobile-family-and-organization/spec.md#scenario-p39-03-restore-with-proof) · [View](../../requirements/mobile-previews/46-10.png) | Show approvals complete and separate outstanding steps for the active kit and vault-key proof. | US3 · SC-003 · [FR-002](../../specs/011-mobile-family-and-organization/contracts/interactions.md#fr-002) | T018 · T017 · T019 · T025 |
| [011-US3-P39-09-P39.10](../../openspec/changes/define-mobile-family-and-organization/specs/mobile-family-and-organization/spec.md#scenario-p39-09-restore-only-with-owner-proof) · [View](../../requirements/mobile-previews/46-10.png) | Require both proofs for the same current generation. Reject an obsolete kit without revealing which secret differs. | US3 · SC-003 · [FR-002](../../specs/011-mobile-family-and-organization/contracts/interactions.md#fr-002) | T018 · T017 · T019 · T025 |
| [011-US3-P39-12-P39.10](../../openspec/changes/define-mobile-family-and-organization/specs/mobile-family-and-organization/spec.md#scenario-p39-12-resolve-the-helper-window-once) · [View](../../requirements/mobile-previews/46-10.png) | Stop if the deadline passed, policy changed or any approving identity lost eligibility while the screen was open. | US3 · SC-003 · [FR-002](../../specs/011-mobile-family-and-organization/contracts/interactions.md#fr-002) | T018 · T017 · T019 · T025 |
| [011-US3-P39-13-P39.10](../../openspec/changes/define-mobile-family-and-organization/specs/mobile-family-and-organization/spec.md#scenario-p39-13-consume-one-approved-recovery) · [View](../../requirements/mobile-previews/46-10.png) | Revalidate every decision, issuer, tenant, group and role against this replacement before enabling the final step. | US3 · SC-003 · [FR-002](../../specs/011-mobile-family-and-organization/contracts/interactions.md#fr-002) | T018 · T017 · T019 · T025 |

[Screen index](#screen-index)

### Screen P39.11

**New passphrase** · Suggested label “Confirm a new passphrase”

Never expose the new passphrase to helpers. On interruption clear sensitive entry and look up the original completion.

| Combination and visual | Observable result for this screen | Story and checks | Tasks |
| --- | --- | --- | --- |
| [011-US3-P39-03-P39.11](../../openspec/changes/define-mobile-family-and-organization/specs/mobile-family-and-organization/spec.md#scenario-p39-03-restore-with-proof) · [View](../../requirements/mobile-previews/46-11.png) | Allow replacement only after active kit and vault-key proof, with retirement of prior device rights explained. | US3 · SC-003 · [FR-002](../../specs/011-mobile-family-and-organization/contracts/interactions.md#fr-002) | T018 · T017 · T019 · T025 |
| [011-US3-P39-09-P39.11](../../openspec/changes/define-mobile-family-and-organization/specs/mobile-family-and-organization/spec.md#scenario-p39-09-restore-only-with-owner-proof) · [View](../../requirements/mobile-previews/46-11.png) | Require a matching confirmation and valid owner session. Leave the vault locked if verification changes. | US3 · SC-003 · [FR-002](../../specs/011-mobile-family-and-organization/contracts/interactions.md#fr-002) | T018 · T017 · T019 · T025 |
| [011-US3-P39-13-P39.11](../../openspec/changes/define-mobile-family-and-organization/specs/mobile-family-and-organization/spec.md#scenario-p39-13-consume-one-approved-recovery) · [View](../../requirements/mobile-previews/46-11.png) | Consume the approved set once with the active kit and matching replacement. A repeated submit cannot consume another request. | US3 · SC-003 · [FR-002](../../specs/011-mobile-family-and-organization/contracts/interactions.md#fr-002) | T018 · T017 · T019 · T025 |

[Screen index](#screen-index)

### Screen P39.12

**Access restored** · Suggested label “Recovery confirmed”

A missing completion result stays unresolved. Show records only to the verified owner after confirmation.

| Combination and visual | Observable result for this screen | Story and checks | Tasks |
| --- | --- | --- | --- |
| [011-US3-P39-03-P39.12](../../openspec/changes/define-mobile-family-and-organization/specs/mobile-family-and-organization/spec.md#scenario-p39-03-restore-with-proof) · [View](../../requirements/mobile-previews/46-12.png) | Report restored original items and retirement of superseded rights. Do not create a second vault. | US3 · SC-003 · [FR-002](../../specs/011-mobile-family-and-organization/contracts/interactions.md#fr-002) | T018 · T017 · T019 · T025 |
| [011-US3-P39-09-P39.12](../../openspec/changes/define-mobile-family-and-organization/specs/mobile-family-and-organization/spec.md#scenario-p39-09-restore-only-with-owner-proof) · [View](../../requirements/mobile-previews/46-12.png) | Confirm the replacement passphrase is effective while preserving helper isolation and original records. | US3 · SC-003 · [FR-002](../../specs/011-mobile-family-and-organization/contracts/interactions.md#fr-002) | T018 · T017 · T019 · T025 |
| [011-US3-P39-13-P39.12](../../openspec/changes/define-mobile-family-and-organization/specs/mobile-family-and-organization/spec.md#scenario-p39-13-consume-one-approved-recovery) · [View](../../requirements/mobile-previews/46-12.png) | Require fresh device enrollment. Show the consumed request as complete and never reuse its decisions. | US3 · SC-003 · [FR-002](../../specs/011-mobile-family-and-organization/contracts/interactions.md#fr-002) | T018 · T017 · T019 · T025 |

[Screen index](#screen-index)

### Screen P39.13

**Expired request** · Suggested label “Start a fresh request”

Do not reopen an expired, denied or invalidated attempt. Standalone recovery retains its normal checks.

| Combination and visual | Observable result for this screen | Story and checks | Tasks |
| --- | --- | --- | --- |
| [011-US3-P39-04-P39.13](../../openspec/changes/define-mobile-family-and-organization/specs/mobile-family-and-organization/spec.md#scenario-p39-04-reject-stale-authority) · [View](../../requirements/mobile-previews/46-13.png) | Identify elapsed time, changed generation or loss of eligibility as the reason prior authority ended. | US3 · SC-003 · [FR-002](../../specs/011-mobile-family-and-organization/contracts/interactions.md#fr-002) | T018 · T017 · T019 · T025 |
| [011-US3-P39-10-P39.13](../../openspec/changes/define-mobile-family-and-organization/specs/mobile-family-and-organization/spec.md#scenario-p39-10-expire-outstanding-authority) · [View](../../requirements/mobile-previews/46-13.png) | Offer a new request after a current eligibility check. Discard the old decisions even if an approval arrives late. | US3 · SC-003 · [FR-002](../../specs/011-mobile-family-and-organization/contracts/interactions.md#fr-002) | T018 · T017 · T019 · T025 |
| [011-US3-P39-12-P39.13](../../openspec/changes/define-mobile-family-and-organization/specs/mobile-family-and-organization/spec.md#scenario-p39-12-resolve-the-helper-window-once) · [View](../../requirements/mobile-previews/46-13.png) | Show the original end time at 24 hours or the earlier policy deadline. Resend cannot extend it. | US3 · SC-003 · [FR-002](../../specs/011-mobile-family-and-organization/contracts/interactions.md#fr-002) | T018 · T017 · T019 · T025 |

[Screen index](#screen-index)

### Screen P40.1

**Emergency Access** · Suggested label “Emergency access”

Keep this plan separate from account recovery, company duties and household membership. Start with no active beneficiary access.

| Combination and visual | Observable result for this screen | Story and checks | Tasks |
| --- | --- | --- | --- |
| [011-US4-P40-01-P40.1](../../openspec/changes/define-mobile-family-and-organization/specs/mobile-family-and-organization/spec.md#scenario-p40-01-designate-a-beneficiary) · [View](../../requirements/mobile-previews/47-01.png) | Show invitations, accepted designations, pending waits and active viewing as distinct states. | US4 · SC-004 · [FR-003](../../specs/011-mobile-family-and-organization/contracts/interactions.md#fr-003) | T021 · T022 · T024 · T025 |
| [011-US4-P40-05-P40.1](../../openspec/changes/define-mobile-family-and-organization/specs/mobile-family-and-organization/spec.md#scenario-p40-05-identify-a-beneficiary-and-scope) · [View](../../requirements/mobile-previews/47-01.png) | Explain that only a verified other person can view selected private vaults. Recommend a dedicated vault for limited sharing. | US4 · SC-004 · [FR-003](../../specs/011-mobile-family-and-organization/contracts/interactions.md#fr-003) | T021 · T022 · T024 · T025 |

[Screen index](#screen-index)

### Screen P40.2

**Add beneficiary** · Suggested label “Choose a beneficiary”

Reject self-selection and unverifiable accounts. Return to selection if the intended identity changes.

| Combination and visual | Observable result for this screen | Story and checks | Tasks |
| --- | --- | --- | --- |
| [011-US4-P40-01-P40.2](../../openspec/changes/define-mobile-family-and-organization/specs/mobile-family-and-organization/spec.md#scenario-p40-01-designate-a-beneficiary) · [View](../../requirements/mobile-previews/47-02.png) | Show the exact intended recipient before collecting scope, waiting time and alert choices. | US4 · SC-004 · [FR-003](../../specs/011-mobile-family-and-organization/contracts/interactions.md#fr-003) | T021 · T022 · T024 · T025 |
| [011-US4-P40-05-P40.2](../../openspec/changes/define-mobile-family-and-organization/specs/mobile-family-and-organization/spec.md#scenario-p40-05-identify-a-beneficiary-and-scope) · [View](../../requirements/mobile-previews/47-02.png) | Explain that view-only permission would cover every current and future item in each selected vault. | US4 · SC-004 · [FR-003](../../specs/011-mobile-family-and-organization/contracts/interactions.md#fr-003) | T021 · T022 · T024 · T025 |

[Screen index](#screen-index)

### Screen P40.3

**Choose vaults** · Suggested label “Select private vaults”

Exclude work and shared data. Editing the selection invalidates any earlier review. No active scope can silently expand.

| Combination and visual | Observable result for this screen | Story and checks | Tasks |
| --- | --- | --- | --- |
| [011-US4-P40-01-P40.3](../../openspec/changes/define-mobile-family-and-organization/specs/mobile-family-and-organization/spec.md#scenario-p40-01-designate-a-beneficiary) · [View](../../requirements/mobile-previews/47-03.png) | Require at least one explicitly selected eligible vault. Summarize the proposed view-only rights. | US4 · SC-004 · [FR-003](../../specs/011-mobile-family-and-organization/contracts/interactions.md#fr-003) | T021 · T022 · T024 · T025 |
| [011-US4-P40-05-P40.3](../../openspec/changes/define-mobile-family-and-organization/specs/mobile-family-and-organization/spec.md#scenario-p40-05-identify-a-beneficiary-and-scope) · [View](../../requirements/mobile-previews/47-03.png) | Name each chosen vault and warn about future items. Offer a dedicated vault for a smaller set. | US4 · SC-004 · [FR-003](../../specs/011-mobile-family-and-organization/contracts/interactions.md#fr-003) | T021 · T022 · T024 · T025 |
| [011-US4-P40-12-P40.3](../../openspec/changes/define-mobile-family-and-organization/specs/mobile-family-and-organization/spec.md#scenario-p40-12-set-both-service-deadlines) · [View](../../requirements/mobile-previews/47-03.png) | Preview the waiting interval separately from the maximum viewing window. Selecting a vault starts neither. | US4 · SC-004 · [FR-003](../../specs/011-mobile-family-and-organization/contracts/interactions.md#fr-003) | T021 · T022 · T024 · T025 |

[Screen index](#screen-index)

### Screen P40.4

**Waiting period** · Suggested label “Set the waiting period”

A countdown alone is insufficient. Use elapsed days and authoritative instants even during time-zone changes.

| Combination and visual | Observable result for this screen | Story and checks | Tasks |
| --- | --- | --- | --- |
| [011-US4-P40-01-P40.4](../../openspec/changes/define-mobile-family-and-organization/specs/mobile-family-and-organization/spec.md#scenario-p40-01-designate-a-beneficiary) · [View](../../requirements/mobile-previews/47-04.png) | Place the selected delay beside the scoped beneficiary and the owner’s alert settings before review. | US4 · SC-004 · [FR-003](../../specs/011-mobile-family-and-organization/contracts/interactions.md#fr-003) | T021 · T022 · T024 · T025 |
| [011-US4-P40-06-P40.4](../../openspec/changes/define-mobile-family-and-organization/specs/mobile-family-and-organization/spec.md#scenario-p40-06-check-waiting-and-alert-policy) · [View](../../requirements/mobile-previews/47-04.png) | Default to seven days. Offer 3, 7, 14 or 30 days only where permitted and show stricter limits. | US4 · SC-004 · [FR-003](../../specs/011-mobile-family-and-organization/contracts/interactions.md#fr-003) | T021 · T022 · T024 · T025 |
| [011-US4-P40-12-P40.4](../../openspec/changes/define-mobile-family-and-organization/specs/mobile-family-and-organization/spec.md#scenario-p40-12-set-both-service-deadlines) · [View](../../requirements/mobile-previews/47-04.png) | Describe a seven-day wait as 168 hours from a confirmed request. Viewing ends at most 24 hours after scheduled release. | US4 · SC-004 · [FR-003](../../specs/011-mobile-family-and-organization/contracts/interactions.md#fr-003) | T021 · T022 · T024 · T025 |

[Screen index](#screen-index)

### Screen P40.5

**Notifications** · Suggested label “Check emergency notices”

Push is optional. Required inbox and verified-email dispatches cannot be replaced by a push or a read receipt.

| Combination and visual | Observable result for this screen | Story and checks | Tasks |
| --- | --- | --- | --- |
| [011-US4-P40-01-P40.5](../../openspec/changes/define-mobile-family-and-organization/specs/mobile-family-and-organization/spec.md#scenario-p40-01-designate-a-beneficiary) · [View](../../requirements/mobile-previews/47-05.png) | Preview where the owner will be alerted without disclosing vault contents in the notification. | US4 · SC-004 · [FR-003](../../specs/011-mobile-family-and-organization/contracts/interactions.md#fr-003) | T021 · T022 · T024 · T025 |
| [011-US4-P40-06-P40.5](../../openspec/changes/define-mobile-family-and-organization/specs/mobile-family-and-organization/spec.md#scenario-p40-06-check-waiting-and-alert-policy) · [View](../../requirements/mobile-previews/47-05.png) | Show notices at request, 24 hours and one hour before release, and at release or closure. | US4 · SC-004 · [FR-003](../../specs/011-mobile-family-and-organization/contracts/interactions.md#fr-003) | T021 · T022 · T024 · T025 |
| [011-US4-P40-12-P40.5](../../openspec/changes/define-mobile-family-and-organization/specs/mobile-family-and-organization/spec.md#scenario-p40-12-set-both-service-deadlines) · [View](../../requirements/mobile-previews/47-05.png) | Label expected release and viewing end separately with local dates and offsets once a request exists. | US4 · SC-004 · [FR-003](../../specs/011-mobile-family-and-organization/contracts/interactions.md#fr-003) | T021 · T022 · T024 · T025 |
| [011-US4-P40-13-P40.5](../../openspec/changes/define-mobile-family-and-organization/specs/mobile-family-and-organization/spec.md#scenario-p40-13-resolve-notice-failure-or-cancellation) · [View](../../requirements/mobile-previews/47-05.png) | Withhold disclosure while dispatch is uncertain. A missing required send closes the attempt. Repair the route before requesting again. | US4 · SC-004 · [FR-003](../../specs/011-mobile-family-and-organization/contracts/interactions.md#fr-003) | T023 · T022 · T024 · T025 |

[Screen index](#screen-index)

### Screen P40.6

**Review invitation** · Suggested label “Review beneficiary invitation”

Require a fresh review whenever person, scope or timing changes. Sending an invitation starts no waiting period.

| Combination and visual | Observable result for this screen | Story and checks | Tasks |
| --- | --- | --- | --- |
| [011-US4-P40-01-P40.6](../../openspec/changes/define-mobile-family-and-organization/specs/mobile-family-and-organization/spec.md#scenario-p40-01-designate-a-beneficiary) · [View](../../requirements/mobile-previews/47-06.png) | Summarize verified person, vaults, current and future contents, waiting period and alerts before sending. | US4 · SC-004 · [FR-003](../../specs/011-mobile-family-and-organization/contracts/interactions.md#fr-003) | T021 · T022 · T024 · T025 |
| [011-US4-P40-07-P40.6](../../openspec/changes/define-mobile-family-and-organization/specs/mobile-family-and-organization/spec.md#scenario-p40-07-accept-the-designation-independently) · [View](../../requirements/mobile-previews/47-06.png) | Keep the invitation pending until the exact person independently accepts. Allow withdrawal while pending. | US4 · SC-004 · [FR-003](../../specs/011-mobile-family-and-organization/contracts/interactions.md#fr-003) | T021 · T022 · T024 · T025 |
| [011-US4-P40-12-P40.6](../../openspec/changes/define-mobile-family-and-organization/specs/mobile-family-and-organization/spec.md#scenario-p40-12-set-both-service-deadlines) · [View](../../requirements/mobile-previews/47-06.png) | Show relative waiting and viewing limits only. Exact dates follow a confirmed request, never the invitation time. | US4 · SC-004 · [FR-003](../../specs/011-mobile-family-and-organization/contracts/interactions.md#fr-003) | T021 · T022 · T024 · T025 |

[Screen index](#screen-index)

### Screen P40.7

**Accept invitation** · Suggested label “Accept this designation”

Verify the intended account and current invitation before showing terms. No early item names, previews or contents.

| Combination and visual | Observable result for this screen | Story and checks | Tasks |
| --- | --- | --- | --- |
| [011-US4-P40-01-P40.7](../../openspec/changes/define-mobile-family-and-organization/specs/mobile-family-and-organization/spec.md#scenario-p40-01-designate-a-beneficiary) · [View](../../requirements/mobile-previews/47-07.png) | Explain that acceptance makes a later request possible and keeps access inactive. | US4 · SC-004 · [FR-003](../../specs/011-mobile-family-and-organization/contracts/interactions.md#fr-003) | T021 · T022 · T024 · T025 |
| [011-US4-P40-07-P40.7](../../openspec/changes/define-mobile-family-and-organization/specs/mobile-family-and-organization/spec.md#scenario-p40-07-accept-the-designation-independently) · [View](../../requirements/mobile-previews/47-07.png) | Record eligibility alone on acceptance. Decline, stale invitation or withdrawal ends this offer without a grant. | US4 · SC-004 · [FR-003](../../specs/011-mobile-family-and-organization/contracts/interactions.md#fr-003) | T021 · T022 · T024 · T025 |
| [011-US4-P40-12-P40.7](../../openspec/changes/define-mobile-family-and-organization/specs/mobile-family-and-organization/spec.md#scenario-p40-12-set-both-service-deadlines) · [View](../../requirements/mobile-previews/47-07.png) | Confirm no deadline was started. Show the proposed wait and limited viewing window as separate terms. | US4 · SC-004 · [FR-003](../../specs/011-mobile-family-and-organization/contracts/interactions.md#fr-003) | T021 · T022 · T024 · T025 |

[Screen index](#screen-index)

### Screen P40.8

**Request access** · Suggested label “Request emergency viewing”

Require current beneficiary verification, unchanged policy and accepted scope. An interrupted submit looks up the original request.

| Combination and visual | Observable result for this screen | Story and checks | Tasks |
| --- | --- | --- | --- |
| [011-US4-P40-02-P40.8](../../openspec/changes/define-mobile-family-and-organization/specs/mobile-family-and-organization/spec.md#scenario-p40-02-start-a-waiting-period) · [View](../../requirements/mobile-previews/47-08.png) | Present the owner and authorized scope, then start one waiting period and alert the owner only on confirmation. | US4 · SC-004 · [FR-003](../../specs/011-mobile-family-and-organization/contracts/interactions.md#fr-003) | T021 · T022 · T024 · T025 |
| [011-US4-P40-08-P40.8](../../openspec/changes/define-mobile-family-and-organization/specs/mobile-family-and-organization/spec.md#scenario-p40-08-start-a-single-waiting-period) · [View](../../requirements/mobile-previews/47-08.png) | Return the same service deadline to both people on retry. Block all early views and preserve required notice checks. | US4 · SC-004 · [FR-003](../../specs/011-mobile-family-and-organization/contracts/interactions.md#fr-003) | T021 · T022 · T024 · T025 |
| [011-US4-P40-12-P40.8](../../openspec/changes/define-mobile-family-and-organization/specs/mobile-family-and-organization/spec.md#scenario-p40-12-set-both-service-deadlines) · [View](../../requirements/mobile-previews/47-08.png) | Fix the scheduled start and end at request time. For seven days show release after 168 hours and end by hour 192. | US4 · SC-004 · [FR-003](../../specs/011-mobile-family-and-organization/contracts/interactions.md#fr-003) | T021 · T022 · T024 · T025 |

[Screen index](#screen-index)

### Screen P40.9

**Waiting for access** · Suggested label “Waiting for release”

No item access while pending. Refresh the service decision before changing state, including when the local timer reaches zero.

| Combination and visual | Observable result for this screen | Story and checks | Tasks |
| --- | --- | --- | --- |
| [011-US4-P40-02-P40.9](../../openspec/changes/define-mobile-family-and-organization/specs/mobile-family-and-organization/spec.md#scenario-p40-02-start-a-waiting-period) · [View](../../requirements/mobile-previews/47-09.png) | Show both parties the same authoritative deadline and pending state even on different devices. | US4 · SC-004 · [FR-003](../../specs/011-mobile-family-and-organization/contracts/interactions.md#fr-003) | T021 · T022 · T024 · T025 |
| [011-US4-P40-08-P40.9](../../openspec/changes/define-mobile-family-and-organization/specs/mobile-family-and-organization/spec.md#scenario-p40-08-start-a-single-waiting-period) · [View](../../requirements/mobile-previews/47-09.png) | Keep the wait unchanged on refresh. Track required notices at request and both reminders without exposing protected content. | US4 · SC-004 · [FR-003](../../specs/011-mobile-family-and-organization/contracts/interactions.md#fr-003) | T021 · T022 · T024 · T025 |
| [011-US4-P40-12-P40.9](../../openspec/changes/define-mobile-family-and-organization/specs/mobile-family-and-organization/spec.md#scenario-p40-12-set-both-service-deadlines) · [View](../../requirements/mobile-previews/47-09.png) | Render both local dates and offsets from fixed instants. Changing zones cannot shorten the wait or lengthen access. | US4 · SC-004 · [FR-003](../../specs/011-mobile-family-and-organization/contracts/interactions.md#fr-003) | T021 · T022 · T024 · T025 |
| [011-US4-P40-13-P40.9](../../openspec/changes/define-mobile-family-and-organization/specs/mobile-family-and-organization/spec.md#scenario-p40-13-resolve-notice-failure-or-cancellation) · [View](../../requirements/mobile-previews/47-09.png) | Show a missing required dispatch as closed without access. Offer a new request only after repair. | US4 · SC-004 · [FR-003](../../specs/011-mobile-family-and-organization/contracts/interactions.md#fr-003) | T023 · T022 · T024 · T025 |

[Screen index](#screen-index)

### Screen P40.10

**Owner notification** · Suggested label “Review an emergency alert”

Public alerts omit vault names and contents. Opening an alert requires current owner verification and a live status check.

| Combination and visual | Observable result for this screen | Story and checks | Tasks |
| --- | --- | --- | --- |
| [011-US4-P40-02-P40.10](../../openspec/changes/define-mobile-family-and-organization/specs/mobile-family-and-organization/spec.md#scenario-p40-02-start-a-waiting-period) · [View](../../requirements/mobile-previews/47-10.png) | Identify the requester and shared deadline privately. Link to review while keeping early disclosure unavailable. | US4 · SC-004 · [FR-003](../../specs/011-mobile-family-and-organization/contracts/interactions.md#fr-003) | T021 · T022 · T024 · T025 |
| [011-US4-P40-09-P40.10](../../openspec/changes/define-mobile-family-and-organization/specs/mobile-family-and-organization/spec.md#scenario-p40-09-stop-a-pending-release) · [View](../../requirements/mobile-previews/47-10.png) | Route a pending case to Deny. If release already took effect offer Revoke instead. | US4 · SC-004 · [FR-003](../../specs/011-mobile-family-and-organization/contracts/interactions.md#fr-003) | T023 · T022 · T024 · T025 |
| [011-US4-P40-13-P40.10](../../openspec/changes/define-mobile-family-and-organization/specs/mobile-family-and-organization/spec.md#scenario-p40-13-resolve-notice-failure-or-cancellation) · [View](../../requirements/mobile-previews/47-10.png) | Check the official result when delivery or cancellation is uncertain. No alert acknowledgment grants viewing. | US4 · SC-004 · [FR-003](../../specs/011-mobile-family-and-organization/contracts/interactions.md#fr-003) | T023 · T022 · T024 · T025 |

[Screen index](#screen-index)

### Screen P40.11

**Review request** · Suggested label “Decide a pending request”

Keep denial and revocation separate. If a cancellation races release, follow the recorded order and never guess from the clock.

| Combination and visual | Observable result for this screen | Story and checks | Tasks |
| --- | --- | --- | --- |
| [011-US4-P40-02-P40.11](../../openspec/changes/define-mobile-family-and-organization/specs/mobile-family-and-organization/spec.md#scenario-p40-02-start-a-waiting-period) · [View](../../requirements/mobile-previews/47-11.png) | Show the person, reviewed scope, release time and viewing end. No action can accelerate release. | US4 · SC-004 · [FR-003](../../specs/011-mobile-family-and-organization/contracts/interactions.md#fr-003) | T021 · T022 · T024 · T025 |
| [011-US4-P40-09-P40.11](../../openspec/changes/define-mobile-family-and-organization/specs/mobile-family-and-organization/spec.md#scenario-p40-09-stop-a-pending-release) · [View](../../requirements/mobile-previews/47-11.png) | Offer denial while pending and withdrawal to the beneficiary. On confirmed cancellation notify both parties. | US4 · SC-004 · [FR-003](../../specs/011-mobile-family-and-organization/contracts/interactions.md#fr-003) | T023 · T022 · T024 · T025 |
| [011-US4-P40-13-P40.11](../../openspec/changes/define-mobile-family-and-organization/specs/mobile-family-and-organization/spec.md#scenario-p40-13-resolve-notice-failure-or-cancellation) · [View](../../requirements/mobile-previews/47-11.png) | A cancellation recorded before release wins. An unresolved required notice blocks access while the final status is checked. | US4 · SC-004 · [FR-003](../../specs/011-mobile-family-and-organization/contracts/interactions.md#fr-003) | T023 · T022 · T024 · T025 |
| [011-US4-P40-14-P40.11](../../openspec/changes/define-mobile-family-and-organization/specs/mobile-family-and-organization/spec.md#scenario-p40-14-close-a-beneficiary-view) · [View](../../requirements/mobile-previews/47-11.png) | If viewing has begun, show the actual deadline and route directly to revocation with immediate view closure on notice. | US4 · SC-004 · [FR-003](../../specs/011-mobile-family-and-organization/contracts/interactions.md#fr-003) | T023 · T022 · T024 · T025 |

[Screen index](#screen-index)

### Screen P40.12

**Cancel request** · Suggested label “Stop the pending request”

Confirm only this request. Back leaves the wait in place. Check the original decision before retrying an interrupted cancel.

| Combination and visual | Observable result for this screen | Story and checks | Tasks |
| --- | --- | --- | --- |
| [011-US4-P40-03-P40.12](../../openspec/changes/define-mobile-family-and-organization/specs/mobile-family-and-organization/spec.md#scenario-p40-03-cancel-before-release) · [View](../../requirements/mobile-previews/47-12.png) | Use Deny for the owner and Withdraw for the beneficiary. Submit against the current request version. | US4 · SC-004 · [FR-003](../../specs/011-mobile-family-and-organization/contracts/interactions.md#fr-003) | T023 · T022 · T024 · T025 |
| [011-US4-P40-09-P40.12](../../openspec/changes/define-mobile-family-and-organization/specs/mobile-family-and-organization/spec.md#scenario-p40-09-stop-a-pending-release) · [View](../../requirements/mobile-previews/47-12.png) | If already released, replace cancellation with the current viewing state and an owner revocation action. | US4 · SC-004 · [FR-003](../../specs/011-mobile-family-and-organization/contracts/interactions.md#fr-003) | T023 · T022 · T024 · T025 |
| [011-US4-P40-13-P40.12](../../openspec/changes/define-mobile-family-and-organization/specs/mobile-family-and-organization/spec.md#scenario-p40-13-resolve-notice-failure-or-cancellation) · [View](../../requirements/mobile-previews/47-12.png) | Keep “Checking cancellation” until the service resolves the race. A local tap alone supplies no receipt. | US4 · SC-004 · [FR-003](../../specs/011-mobile-family-and-organization/contracts/interactions.md#fr-003) | T023 · T022 · T024 · T025 |

[Screen index](#screen-index)

### Screen P40.13

**Cancellation receipt** · Suggested label “Check cancellation status”

Show a cancellation receipt only after authoritative confirmation. Use the appropriate closure reason for a failed notice.

| Combination and visual | Observable result for this screen | Story and checks | Tasks |
| --- | --- | --- | --- |
| [011-US4-P40-03-P40.13](../../openspec/changes/define-mobile-family-and-organization/specs/mobile-family-and-organization/spec.md#scenario-p40-03-cancel-before-release) · [View](../../requirements/mobile-previews/47-13.png) | Confirm the stopped request to both parties and block delayed attempts to release it. | US4 · SC-004 · [FR-003](../../specs/011-mobile-family-and-organization/contracts/interactions.md#fr-003) | T023 · T022 · T024 · T025 |
| [011-US4-P40-09-P40.13](../../openspec/changes/define-mobile-family-and-organization/specs/mobile-family-and-organization/spec.md#scenario-p40-09-stop-a-pending-release) · [View](../../requirements/mobile-previews/47-13.png) | Preserve the original designation separately. If access started first show the true outcome and route to revocation. | US4 · SC-004 · [FR-003](../../specs/011-mobile-family-and-organization/contracts/interactions.md#fr-003) | T023 · T022 · T024 · T025 |
| [011-US4-P40-13-P40.13](../../openspec/changes/define-mobile-family-and-organization/specs/mobile-family-and-organization/spec.md#scenario-p40-13-resolve-notice-failure-or-cancellation) · [View](../../requirements/mobile-previews/47-13.png) | Show the recorded cancellation time and notice status. Never describe a dispatch failure as a user denial. | US4 · SC-004 · [FR-003](../../specs/011-mobile-family-and-organization/contracts/interactions.md#fr-003) | T023 · T022 · T024 · T025 |

[Screen index](#screen-index)

### Screen P40.14

**Beneficiary access** · Suggested label “View approved vaults”

No editing, export, resharing, recovery or offline use. Release requires verified identity, eligible unchanged scope, policy, notices and available key authority.

| Combination and visual | Observable result for this screen | Story and checks | Tasks |
| --- | --- | --- | --- |
| [011-US4-P40-04-P40.14](../../openspec/changes/define-mobile-family-and-organization/specs/mobile-family-and-organization/spec.md#scenario-p40-04-release-or-revoke-narrowly) · [View](../../requirements/mobile-previews/47-14.png) | Open only authorized private vaults after the deadline. Ownership remains with the owner. | US4 · SC-004 · [FR-003](../../specs/011-mobile-family-and-organization/contracts/interactions.md#fr-003) | T023 · T022 · T024 · T025 |
| [011-US4-P40-10-P40.14](../../openspec/changes/define-mobile-family-and-organization/specs/mobile-family-and-organization/spec.md#scenario-p40-10-release-narrowly-after-the-deadline) · [View](../../requirements/mobile-previews/47-14.png) | Show the fixed viewing end. A late first open gets only the remaining time and no renewal. | US4 · SC-004 · [FR-003](../../specs/011-mobile-family-and-organization/contracts/interactions.md#fr-003) | T023 · T022 · T024 · T025 |
| [011-US4-P40-14-P40.14](../../openspec/changes/define-mobile-family-and-organization/specs/mobile-family-and-organization/spec.md#scenario-p40-14-close-a-beneficiary-view) · [View](../../requirements/mobile-previews/47-14.png) | At expiry or revocation stop new disclosure and clear protected views. Show the effective end without revealing other data. | US4 · SC-004 · [FR-003](../../specs/011-mobile-family-and-organization/contracts/interactions.md#fr-003) | T023 · T022 · T024 · T025 |

[Screen index](#screen-index)

### Screen P40.15

**Revoke access** · Suggested label “End emergency viewing”

Revocation cannot recall what someone already saw. Preserve ownership, unrelated grants and history.

| Combination and visual | Observable result for this screen | Story and checks | Tasks |
| --- | --- | --- | --- |
| [011-US4-P40-04-P40.15](../../openspec/changes/define-mobile-family-and-organization/specs/mobile-family-and-organization/spec.md#scenario-p40-04-release-or-revoke-narrowly) · [View](../../requirements/mobile-previews/47-15.png) | Identify the beneficiary and active scope before ending future opens. Never offer transfer or recovery powers. | US4 · SC-004 · [FR-003](../../specs/011-mobile-family-and-organization/contracts/interactions.md#fr-003) | T023 · T022 · T024 · T025 |
| [011-US4-P40-11-P40.15](../../openspec/changes/define-mobile-family-and-organization/specs/mobile-family-and-organization/spec.md#scenario-p40-11-end-beneficiary-access) · [View](../../requirements/mobile-previews/47-15.png) | On confirmed revocation or expiry, block further use, clear on notice and issue a scoped receipt. | US4 · SC-004 · [FR-003](../../specs/011-mobile-family-and-organization/contracts/interactions.md#fr-003) | T023 · T022 · T024 · T025 |
| [011-US4-P40-14-P40.15](../../openspec/changes/define-mobile-family-and-organization/specs/mobile-family-and-organization/spec.md#scenario-p40-14-close-a-beneficiary-view) · [View](../../requirements/mobile-previews/47-15.png) | Show the effective end time on both sides. A disconnected viewer cannot continue through offline access. | US4 · SC-004 · [FR-003](../../specs/011-mobile-family-and-organization/contracts/interactions.md#fr-003) | T023 · T022 · T024 · T025 |

[Screen index](#screen-index)
