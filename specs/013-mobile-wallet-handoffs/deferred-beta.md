# 013 · Replacement proof and independent sign-in decisions

**openPass · Beta 14 · Design approved by Brett · Delivery deferred · 2026-12-29**

[Joint decisions](../../requirements/mobile-deferred-beta.md#decisions) · [OpenSpec design](../../openspec/changes/define-mobile-wallet-handoffs/design.md#deferred-beta-review) · [Requirements](spec.md) · [Plan](plan.md) · [Acceptance](acceptance.md) · [Tasks](tasks.md) · [Scope](delivery-scope.md)

Keep passkeys in openWallet. Require verified replacement use before retirement. Keep an agent request unavailable unless the same bounded operation has current, independent authorization in both products.

**Predecessors** · [004](../004-mobile-onboarding/delivery-baseline.md), [005](../005-mobile-vault-items/delivery-baseline.md), [009](../009-mobile-account-controls/delivery-baseline.md), openWallet 026, openWallet 027, openWallet 028, openWallet 029

Read 004, 005 and 009 together with 026–029. Review the three W12.9 returns at X02.3 without reclassifying them as openPass source rows. Apply D5 and D6 to X01.14. Keep 013 US1 and SC-001 for association, with US2 and SC-002 for the proof of actual replacement use.

**What stays separate.** The two X01.14 rows follow US1, T007 and SC-001 in selection. Keep the SC-002 caller check from acceptance for verified replacement use under US2, T010–T012. Neither result authorizes retirement alone. The three W12.9 references from 029 remain wallet rows. X02.3 has its own three openPass checks. Insist on independent decisions and no credential disclosure across the return.

## Screen index

50 deferred combinations · 15 scenarios · 17 source previews. Each review uses fictional inputs. Brett approved the suggested labels and expected outcomes for design and specification only. Every client remains outside delivery for these rows.

| Preview | Suggested label | Rows | Destination |
| --- | --- | ---: | --- |
| [X01.14 · Replace a passkey](#screen-x0114) | Check the replacement before retiring the original | 2 | X01.14 · openPass |
| [X02.1 · Agent sign-in](#screen-x021) | Review this agent request | 3 | X02.1 · openPass |
| [X02.2 · Select a vault](#screen-x022) | Select an authorized vault | 3 | X02.2 · openPass |
| [X02.3 · Choose a login](#screen-x023) | Choose an eligible login | 3 | X02.3 · openPass |
| [X02.4 · Login details](#screen-x024) | Confirm the login and service | 3 | X02.4 · openPass |
| [X02.5 · Access limits](#screen-x025) | Check action and use limits | 3 | X02.5 · openPass |
| [X02.6 · What the agent sees](#screen-x026) | See what the agent may receive | 3 | X02.6 · openPass |
| [X02.7 · Approve sign-in](#screen-x027) | Review both decisions | 3 | X02.7 · openPass |
| [X02.8 · Extra verification](#screen-x028) | Verify this exact request | 3 | X02.8 · openPass |
| [X02.9 · Active access](#screen-x029) | Check active access | 3 | X02.9 · openPass |
| [X02.10 · Activity](#screen-x0210) | Review sign-in activity | 3 | X02.10 · openPass |
| [X02.11 · Password request](#screen-x0211) | A password cannot be shared | 3 | X02.11 · openPass |
| [X02.12 · Website mismatch](#screen-x0212) | The requested website changed | 3 | X02.12 · openPass |
| [X02.13 · Revoke access](#screen-x0213) | End this agent’s access | 3 | X02.13 · openPass |
| [X02.14 · Revocation receipt](#screen-x0214) | Review the revocation receipt | 3 | X02.14 · openPass |
| [X02.15 · Login controls](#screen-x0215) | Review future login requests | 3 | X02.15 · openPass |
| [X02.16 · Task complete](#screen-x0216) | Check how the task ended | 3 | X02.16 · openPass |

## How to read the checks

The combination ID links to the adopted scenario and its trigger. Apply the stated outcome on this screen only. The task order in each row is rule, view, flow, then feature close. A second criterion indicates an additional check. It adds no scenario. See the [row register](../../requirements/mobile-deferred-beta.csv) for exact source lines and return owners.

**When interrupted.** All 15 X01 obligations remain open. A lookup lasts at most 60 seconds and cannot authorize a link or sign-in. No X02 operation is enrolled by these examples. Without a separately authorized exact operation, refuse before credential retrieval or upstream contact. No broker dispatch, active agent permission or provider qualification follows. Return focus to the initiating control or a safe heading. Announce changes once in text, without reading protected values. On lost authority, redact the view and discard stale consent. Check the original operation before any retry.

### Screen X01.14

**Replace a passkey** · Suggested label “Check the replacement before retiring the original”

Keep remaining access on a stale or unverifiable result. Never repeat a retirement with an unknown outcome.

| Combination and visual | Observable result for this screen | Story and checks | Tasks |
| --- | --- | --- | --- |
| [013-US1-X01-11-X01.14](../../openspec/changes/define-mobile-wallet-handoffs/specs/mobile-wallet-handoffs/spec.md#scenario-x01-11-protect-access-during-replacement) · [View](../../requirements/mobile-previews/48-14.png) | Verify a distinct active credential signed in to the same site account and wallet. Recheck both entries at explicit wallet approval. Show any outstanding site step separately. | US1 · SC-001 + SC-002 · [FR-001](../../specs/013-mobile-wallet-handoffs/contracts/interactions.md#fr-001) | T007 · T006 · T008 · T022 |
| [013-US1-X01-04-X01.14](../../openspec/changes/define-mobile-wallet-handoffs/specs/mobile-wallet-handoffs/spec.md#scenario-x01-04-replace-or-remove) · [View](../../requirements/mobile-previews/48-14.png) | Show local unlink, wallet retirement and site deregistration separately. A linked login, a lookup or registration alone cannot prove the replacement works. | US1 · SC-001 + SC-002 · [FR-001](../../specs/013-mobile-wallet-handoffs/contracts/interactions.md#fr-001) | T007 · T006 · T008 · T022 |

[Screen index](#screen-index)

### Screen X02.1

**Agent sign-in** · Suggested label “Review this agent request”

If the requester or task cannot be verified, stop without opening a login picker.

| Combination and visual | Observable result for this screen | Story and checks | Tasks |
| --- | --- | --- | --- |
| [013-US3-X02-12-X02.1](../../openspec/changes/define-mobile-wallet-handoffs/specs/mobile-wallet-handoffs/spec.md#scenario-x02-12-deny-an-incomplete-admission) · [View](../../requirements/mobile-previews/49-01.png) | A wallet decision without an enrolled broker operation shows “Sign-in unavailable”. Never list human credentials to the agent. | US3 · SC-003 · [FR-002](../../specs/013-mobile-wallet-handoffs/contracts/interactions.md#fr-002) | T017 · T016 · T018 · T022 |
| [013-US3-X02-01-X02.1](../../openspec/changes/define-mobile-wallet-handoffs/specs/mobile-wallet-handoffs/spec.md#scenario-x02-01-select-an-eligible-login) · [View](../../requirements/mobile-previews/49-01.png) | Identify agent, task, destination, action and requested limits. Explain that the agent receives only the permitted outcome. | US3 · SC-003 · [FR-002](../../specs/013-mobile-wallet-handoffs/contracts/interactions.md#fr-002) | T015 · T016 · T018 · T022 |
| [013-US3-X02-05-X02.1](../../openspec/changes/define-mobile-wallet-handoffs/specs/mobile-wallet-handoffs/spec.md#scenario-x02-05-select-an-eligible-login-privately) · [View](../../requirements/mobile-previews/49-01.png) | Match the authenticated wallet request to the private holder view before offering any vault choices. | US3 · SC-003 · [FR-002](../../specs/013-mobile-wallet-handoffs/contracts/interactions.md#fr-002) | T015 · T016 · T018 · T022 |

[Screen index](#screen-index)

### Screen X02.2

**Select a vault** · Suggested label “Select an authorized vault”

Back discards the tentative choice. A withdrawn vault disappears without revealing its contents.

| Combination and visual | Observable result for this screen | Story and checks | Tasks |
| --- | --- | --- | --- |
| [013-US3-X02-12-X02.2](../../openspec/changes/define-mobile-wallet-handoffs/specs/mobile-wallet-handoffs/spec.md#scenario-x02-12-deny-an-incomplete-admission) · [View](../../requirements/mobile-previews/49-02.png) | Do not use a human vault session as broker enrollment. A missing grant blocks use before any retrieval. | US3 · SC-003 · [FR-002](../../specs/013-mobile-wallet-handoffs/contracts/interactions.md#fr-002) | T017 · T016 · T018 · T022 |
| [013-US3-X02-01-X02.2](../../openspec/changes/define-mobile-wallet-handoffs/specs/mobile-wallet-handoffs/spec.md#scenario-x02-01-select-an-eligible-login) · [View](../../requirements/mobile-previews/49-02.png) | Offer only current authorized vaults for this request. Keep the exact service and task visible. | US3 · SC-003 · [FR-002](../../specs/013-mobile-wallet-handoffs/contracts/interactions.md#fr-002) | T015 · T016 · T018 · T022 |
| [013-US3-X02-05-X02.2](../../openspec/changes/define-mobile-wallet-handoffs/specs/mobile-wallet-handoffs/spec.md#scenario-x02-05-select-an-eligible-login-privately) · [View](../../requirements/mobile-previews/49-02.png) | Show choices to the reviewer alone. Preserve the originating request through a vault switch. | US3 · SC-003 · [FR-002](../../specs/013-mobile-wallet-handoffs/contracts/interactions.md#fr-002) | T015 · T016 · T018 · T022 |

[Screen index](#screen-index)

### Screen X02.3

**Choose a login** · Suggested label “Choose an eligible login”

A W12.9 return is a private selection only. Cancel invalidates the choice and restores focus to the original request.

| Combination and visual | Observable result for this screen | Story and checks | Tasks |
| --- | --- | --- | --- |
| [013-US3-X02-12-X02.3](../../openspec/changes/define-mobile-wallet-handoffs/specs/mobile-wallet-handoffs/spec.md#scenario-x02-12-deny-an-incomplete-admission) · [View](../../requirements/mobile-previews/49-03.png) | An unmatched connector or absent enrollment cannot be repaired by choosing a login. Stop before any credential use. | US3 · SC-003 · [FR-002](../../specs/013-mobile-wallet-handoffs/contracts/interactions.md#fr-002) | T017 · T016 · T018 · T022 |
| [013-US3-X02-01-X02.3](../../openspec/changes/define-mobile-wallet-handoffs/specs/mobile-wallet-handoffs/spec.md#scenario-x02-01-select-an-eligible-login) · [View](../../requirements/mobile-previews/49-03.png) | Show eligible labels for the exact destination without passwords or codes. Recheck access when a row is selected. | US3 · SC-003 · [FR-002](../../specs/013-mobile-wallet-handoffs/contracts/interactions.md#fr-002) | T015 · T016 · T018 · T022 |
| [013-US3-X02-05-X02.3](../../openspec/changes/define-mobile-wallet-handoffs/specs/mobile-wallet-handoffs/spec.md#scenario-x02-05-select-an-eligible-login-privately) · [View](../../requirements/mobile-previews/49-03.png) | Return only a scoped selection reference to the matching request. A changed caller gets neither inventory nor a result. | US3 · SC-003 · [FR-002](../../specs/013-mobile-wallet-handoffs/contracts/interactions.md#fr-002) | T015 · T016 · T018 · T022 |

[Screen index](#screen-index)

### Screen X02.4

**Login details** · Suggested label “Confirm the login and service”

A changed revision, target or permission retires this review. Keep credentials masked and unavailable to the agent.

| Combination and visual | Observable result for this screen | Story and checks | Tasks |
| --- | --- | --- | --- |
| [013-US3-X02-12-X02.4](../../openspec/changes/define-mobile-wallet-handoffs/specs/mobile-wallet-handoffs/spec.md#scenario-x02-12-deny-an-incomplete-admission) · [View](../../requirements/mobile-previews/49-04.png) | Saved details cannot authorize a different connector or operation. Reject the mismatch without service contact. | US3 · SC-003 · [FR-002](../../specs/013-mobile-wallet-handoffs/contracts/interactions.md#fr-002) | T017 · T016 · T018 · T022 |
| [013-US3-X02-01-X02.4](../../openspec/changes/define-mobile-wallet-handoffs/specs/mobile-wallet-handoffs/spec.md#scenario-x02-01-select-an-eligible-login) · [View](../../requirements/mobile-previews/49-04.png) | Show account label, destination, operation and limits beside the chosen vault. Offer a return to the private picker. | US3 · SC-003 · [FR-002](../../specs/013-mobile-wallet-handoffs/contracts/interactions.md#fr-002) | T015 · T016 · T018 · T022 |
| [013-US3-X02-05-X02.4](../../openspec/changes/define-mobile-wallet-handoffs/specs/mobile-wallet-handoffs/spec.md#scenario-x02-05-select-an-eligible-login-privately) · [View](../../requirements/mobile-previews/49-04.png) | Verify the exact selected record is still eligible for this task before accepting its scoped reference. | US3 · SC-003 · [FR-002](../../specs/013-mobile-wallet-handoffs/contracts/interactions.md#fr-002) | T015 · T016 · T018 · T022 |

[Screen index](#screen-index)

### Screen X02.5

**Access limits** · Suggested label “Check action and use limits”

Narrowing requires the same terms on both sides. A missing bound keeps sign-in unavailable.

| Combination and visual | Observable result for this screen | Story and checks | Tasks |
| --- | --- | --- | --- |
| [013-US3-X02-12-X02.5](../../openspec/changes/define-mobile-wallet-handoffs/specs/mobile-wallet-handoffs/spec.md#scenario-x02-12-deny-an-incomplete-admission) · [View](../../requirements/mobile-previews/49-05.png) | Reject an unsupported action even if a sample report appears to describe it. Never expand connector scope from the review. | US3 · SC-003 · [FR-002](../../specs/013-mobile-wallet-handoffs/contracts/interactions.md#fr-002) | T017 · T016 · T018 · T022 |
| [013-US3-X02-01-X02.5](../../openspec/changes/define-mobile-wallet-handoffs/specs/mobile-wallet-handoffs/spec.md#scenario-x02-01-select-an-eligible-login) · [View](../../requirements/mobile-previews/49-05.png) | Display destination, action, effective duration and use cap on one review before a decision. | US3 · SC-003 · [FR-002](../../specs/013-mobile-wallet-handoffs/contracts/interactions.md#fr-002) | T015 · T016 · T018 · T022 |
| [013-US3-X02-06-X02.5](../../openspec/changes/define-mobile-wallet-handoffs/specs/mobile-wallet-handoffs/spec.md#scenario-x02-06-explain-the-agent-result) · [View](../../requirements/mobile-previews/49-05.png) | For one permitted read, name the target and exact output. Explain that previously delivered information cannot be recalled. | US3 · SC-003 · [FR-002](../../specs/013-mobile-wallet-handoffs/contracts/interactions.md#fr-002) | T015 · T016 · T018 · T022 |

[Screen index](#screen-index)

### Screen X02.6

**What the agent sees** · Suggested label “See what the agent may receive”

If permitted output is undefined or wider than authorized, close the unsafe request.

| Combination and visual | Observable result for this screen | Story and checks | Tasks |
| --- | --- | --- | --- |
| [013-US3-X02-12-X02.6](../../openspec/changes/define-mobile-wallet-handoffs/specs/mobile-wallet-handoffs/spec.md#scenario-x02-12-deny-an-incomplete-admission) · [View](../../requirements/mobile-previews/49-06.png) | Withhold an unrecognized output type and record only a safe refusal. No sample output creates new authority. | US3 · SC-003 · [FR-002](../../specs/013-mobile-wallet-handoffs/contracts/interactions.md#fr-002) | T017 · T016 · T018 · T022 |
| [013-US3-X02-01-X02.6](../../openspec/changes/define-mobile-wallet-handoffs/specs/mobile-wallet-handoffs/spec.md#scenario-x02-01-select-an-eligible-login) · [View](../../requirements/mobile-previews/49-06.png) | Show a bounded example outcome and omit credentials, codes and reusable session material. | US3 · SC-003 · [FR-002](../../specs/013-mobile-wallet-handoffs/contracts/interactions.md#fr-002) | T015 · T016 · T018 · T022 |
| [013-US3-X02-06-X02.6](../../openspec/changes/define-mobile-wallet-handoffs/specs/mobile-wallet-handoffs/spec.md#scenario-x02-06-explain-the-agent-result) · [View](../../requirements/mobile-previews/49-06.png) | Name the allowed result and explicitly exclude other vaults, tokens, cookies and browser control. Explain limits on recall. | US3 · SC-003 · [FR-002](../../specs/013-mobile-wallet-handoffs/contracts/interactions.md#fr-002) | T015 · T016 · T018 · T022 |

[Screen index](#screen-index)

### Screen X02.7

**Approve sign-in** · Suggested label “Review both decisions”

Cancellation, denial, expiry or changed scope ends the pending review without a session. Restore focus safely.

| Combination and visual | Observable result for this screen | Story and checks | Tasks |
| --- | --- | --- | --- |
| [013-US3-X02-12-X02.7](../../openspec/changes/define-mobile-wallet-handoffs/specs/mobile-wallet-handoffs/spec.md#scenario-x02-12-deny-an-incomplete-admission) · [View](../../requirements/mobile-previews/49-07.png) | Without an exact grant and enrollment disable the final action. Record a redacted reason before any retrieval. | US3 · SC-003 · [FR-002](../../specs/013-mobile-wallet-handoffs/contracts/interactions.md#fr-002) | T017 · T016 · T018 · T022 |
| [013-US3-X02-02-X02.7](../../openspec/changes/define-mobile-wallet-handoffs/specs/mobile-wallet-handoffs/spec.md#scenario-x02-02-approve-a-bounded-action) · [View](../../requirements/mobile-previews/49-07.png) | Present current wallet authority and the separate openPass decision in text. Require any extra verification before approval. | US3 · SC-003 · [FR-002](../../specs/013-mobile-wallet-handoffs/contracts/interactions.md#fr-002) | T017 · T016 · T018 · T022 |
| [013-US3-X02-07-X02.7](../../openspec/changes/define-mobile-wallet-handoffs/specs/mobile-wallet-handoffs/spec.md#scenario-x02-07-require-both-decisions) · [View](../../requirements/mobile-previews/49-07.png) | Recheck holder, composition, proof, ancestors, audience, task, enrolled item, fixed connector, action, destination, limits and output at use. | US3 · SC-003 · [FR-002](../../specs/013-mobile-wallet-handoffs/contracts/interactions.md#fr-002) | T017 · T016 · T018 · T022 |

[Screen index](#screen-index)

### Screen X02.8

**Extra verification** · Suggested label “Verify this exact request”

Failed, stale or cancelled proof cannot authorize another attempt. Do not display the proof to the agent.

| Combination and visual | Observable result for this screen | Story and checks | Tasks |
| --- | --- | --- | --- |
| [013-US3-X02-12-X02.8](../../openspec/changes/define-mobile-wallet-handoffs/specs/mobile-wallet-handoffs/spec.md#scenario-x02-12-deny-an-incomplete-admission) · [View](../../requirements/mobile-previews/49-08.png) | A missing or mismatched proof remains a refusal even with an existing human login. No fallback password is sent. | US3 · SC-003 · [FR-002](../../specs/013-mobile-wallet-handoffs/contracts/interactions.md#fr-002) | T017 · T016 · T018 · T022 |
| [013-US3-X02-02-X02.8](../../openspec/changes/define-mobile-wallet-handoffs/specs/mobile-wallet-handoffs/spec.md#scenario-x02-02-approve-a-bounded-action) · [View](../../requirements/mobile-previews/49-08.png) | Bind extra verification to the current holder and named action. Verification alone does not approve either side. | US3 · SC-003 · [FR-002](../../specs/013-mobile-wallet-handoffs/contracts/interactions.md#fr-002) | T017 · T016 · T018 · T022 |
| [013-US3-X02-07-X02.8](../../openspec/changes/define-mobile-wallet-handoffs/specs/mobile-wallet-handoffs/spec.md#scenario-x02-07-require-both-decisions) · [View](../../requirements/mobile-previews/49-08.png) | On return compare both decisions and live ancestry again. A different scope closes both reviews without a session. | US3 · SC-003 · [FR-002](../../specs/013-mobile-wallet-handoffs/contracts/interactions.md#fr-002) | T017 · T016 · T018 · T022 |

[Screen index](#screen-index)

### Screen X02.9

**Active access** · Suggested label “Check active access”

Do not represent approval as use. An unknown operation remains unresolved until matched to the original admission.

| Combination and visual | Observable result for this screen | Story and checks | Tasks |
| --- | --- | --- | --- |
| [013-US4-X02-13-X02.9](../../openspec/changes/define-mobile-wallet-handoffs/specs/mobile-wallet-handoffs/spec.md#scenario-x02-13-reconcile-a-revoked-operation) · [View](../../requirements/mobile-previews/49-09.png) | If revoked after admission, block all further attempts. Resolve only the admitted operation under its original output restrictions. | US4 · SC-004 · [FR-002](../../specs/013-mobile-wallet-handoffs/contracts/interactions.md#fr-002) | T019 · T020 · T021 · T022 |
| [013-US3-X02-02-X02.9](../../openspec/changes/define-mobile-wallet-handoffs/specs/mobile-wallet-handoffs/spec.md#scenario-x02-02-approve-a-bounded-action) · [View](../../requirements/mobile-previews/49-09.png) | Show the bounded action and remaining limit only for the confirmed managed operation. Do not expose the session. | US3 · SC-003 · [FR-002](../../specs/013-mobile-wallet-handoffs/contracts/interactions.md#fr-002) | T017 · T016 · T018 · T022 |
| [013-US4-X02-08-X02.9](../../openspec/changes/define-mobile-wallet-handoffs/specs/mobile-wallet-handoffs/spec.md#scenario-x02-08-observe-managed-use) · [View](../../requirements/mobile-previews/49-09.png) | Deliver only the authorized result. Record actor, grant, time and disposition once. A status check cannot consume another use. | US4 · SC-004 · [FR-002](../../specs/013-mobile-wallet-handoffs/contracts/interactions.md#fr-002) | T019 · T020 · T021 · T022 |

[Screen index](#screen-index)

### Screen X02.10

**Activity** · Suggested label “Review sign-in activity”

An activity entry documents a result. It never authorizes a fresh request.

| Combination and visual | Observable result for this screen | Story and checks | Tasks |
| --- | --- | --- | --- |
| [013-US4-X02-13-X02.10](../../openspec/changes/define-mobile-wallet-handoffs/specs/mobile-wallet-handoffs/spec.md#scenario-x02-13-reconcile-a-revoked-operation) · [View](../../requirements/mobile-previews/49-10.png) | Show the original service result separately from the revocation time and any pending provider sign-out. | US4 · SC-004 · [FR-002](../../specs/013-mobile-wallet-handoffs/contracts/interactions.md#fr-002) | T019 · T020 · T021 · T022 |
| [013-US3-X02-02-X02.10](../../openspec/changes/define-mobile-wallet-handoffs/specs/mobile-wallet-handoffs/spec.md#scenario-x02-02-approve-a-bounded-action) · [View](../../requirements/mobile-previews/49-10.png) | Link both decision references to the acting identity and the same task without exposing login details to the agent. | US3 · SC-003 · [FR-002](../../specs/013-mobile-wallet-handoffs/contracts/interactions.md#fr-002) | T017 · T016 · T018 · T022 |
| [013-US4-X02-08-X02.10](../../openspec/changes/define-mobile-wallet-handoffs/specs/mobile-wallet-handoffs/spec.md#scenario-x02-08-observe-managed-use) · [View](../../requirements/mobile-previews/49-10.png) | Match a delayed receipt to its original operation. Show a single result without duplicate credit or another dispatch. | US4 · SC-004 · [FR-002](../../specs/013-mobile-wallet-handoffs/contracts/interactions.md#fr-002) | T019 · T020 · T021 · T022 |

[Screen index](#screen-index)

### Screen X02.11

**Password request** · Suggested label “A password cannot be shared”

Close the request. A different permitted action requires a new, verified review.

| Combination and visual | Observable result for this screen | Story and checks | Tasks |
| --- | --- | --- | --- |
| [013-US3-X02-12-X02.11](../../openspec/changes/define-mobile-wallet-handoffs/specs/mobile-wallet-handoffs/spec.md#scenario-x02-12-deny-an-incomplete-admission) · [View](../../requirements/mobile-previews/49-11.png) | Keep inventory and connector details private on refusal. No extra verification can make disclosure eligible. | US3 · SC-003 · [FR-002](../../specs/013-mobile-wallet-handoffs/contracts/interactions.md#fr-002) | T017 · T016 · T018 · T022 |
| [013-US3-X02-03-X02.11](../../openspec/changes/define-mobile-wallet-handoffs/specs/mobile-wallet-handoffs/spec.md#scenario-x02-03-refuse-credential-disclosure) · [View](../../requirements/mobile-previews/49-11.png) | Refuse passwords, raw codes, passkey assertions and reusable session credentials before use. Display a safe reason. | US3 · SC-003 · [FR-002](../../specs/013-mobile-wallet-handoffs/contracts/interactions.md#fr-002) | T017 · T016 · T018 · T022 |
| [013-US3-X02-09-X02.11](../../openspec/changes/define-mobile-wallet-handoffs/specs/mobile-wallet-handoffs/spec.md#scenario-x02-09-stop-a-changed-request) · [View](../../requirements/mobile-previews/49-11.png) | A change from a bounded result to credential disclosure cancels the original decision. Never substitute a copied secret. | US3 · SC-003 · [FR-002](../../specs/013-mobile-wallet-handoffs/contracts/interactions.md#fr-002) | T017 · T016 · T018 · T022 |

[Screen index](#screen-index)

### Screen X02.12

**Website mismatch** · Suggested label “The requested website changed”

Keep the original scope immutable. Do not follow a changed destination or release credentials.

| Combination and visual | Observable result for this screen | Story and checks | Tasks |
| --- | --- | --- | --- |
| [013-US3-X02-12-X02.12](../../openspec/changes/define-mobile-wallet-handoffs/specs/mobile-wallet-handoffs/spec.md#scenario-x02-12-deny-an-incomplete-admission) · [View](../../requirements/mobile-previews/49-12.png) | Fail closed on a missing exact destination or approved connector. No upstream contact or browser control is permitted. | US3 · SC-003 · [FR-002](../../specs/013-mobile-wallet-handoffs/contracts/interactions.md#fr-002) | T017 · T016 · T018 · T022 |
| [013-US3-X02-03-X02.12](../../openspec/changes/define-mobile-wallet-handoffs/specs/mobile-wallet-handoffs/spec.md#scenario-x02-03-refuse-credential-disclosure) · [View](../../requirements/mobile-previews/49-12.png) | Refuse a mismatched origin or account before use. Explain the mismatch without revealing a protected login. | US3 · SC-003 · [FR-002](../../specs/013-mobile-wallet-handoffs/contracts/interactions.md#fr-002) | T017 · T016 · T018 · T022 |
| [013-US3-X02-09-X02.12](../../openspec/changes/define-mobile-wallet-handoffs/specs/mobile-wallet-handoffs/spec.md#scenario-x02-09-stop-a-changed-request) · [View](../../requirements/mobile-previews/49-12.png) | Close the altered request and require a separate decision for a supported new target. | US3 · SC-003 · [FR-002](../../specs/013-mobile-wallet-handoffs/contracts/interactions.md#fr-002) | T017 · T016 · T018 · T022 |

[Screen index](#screen-index)

### Screen X02.13

**Revoke access** · Suggested label “End this agent’s access”

Block new actions and queued retries on withdrawal. Do not promise a provider session ended with local access.

| Combination and visual | Observable result for this screen | Story and checks | Tasks |
| --- | --- | --- | --- |
| [013-US4-X02-10-X02.13](../../openspec/changes/define-mobile-wallet-handoffs/specs/mobile-wallet-handoffs/spec.md#scenario-x02-10-withdraw-an-active-sign-in) · [View](../../requirements/mobile-previews/49-13.png) | On confirmed revocation show the effective time immediately. Keep provider sign-out as a distinct outstanding action. | US4 · SC-004 · [FR-002](../../specs/013-mobile-wallet-handoffs/contracts/interactions.md#fr-002) | T019 · T020 · T021 · T022 |
| [013-US4-X02-13-X02.13](../../openspec/changes/define-mobile-wallet-handoffs/specs/mobile-wallet-handoffs/spec.md#scenario-x02-13-reconcile-a-revoked-operation) · [View](../../requirements/mobile-previews/49-13.png) | When one action was already admitted, preserve that receipt for reconciliation without allowing any new use. | US4 · SC-004 · [FR-002](../../specs/013-mobile-wallet-handoffs/contracts/interactions.md#fr-002) | T019 · T020 · T021 · T022 |
| [013-US4-X02-04-X02.13](../../openspec/changes/define-mobile-wallet-handoffs/specs/mobile-wallet-handoffs/spec.md#scenario-x02-04-end-agent-use) · [View](../../requirements/mobile-previews/49-13.png) | Name the affected task and limits. Withdrawal by either product is sufficient to stop further use. | US4 · SC-004 · [FR-002](../../specs/013-mobile-wallet-handoffs/contracts/interactions.md#fr-002) | T019 · T020 · T021 · T022 |

[Screen index](#screen-index)

### Screen X02.14

**Revocation receipt** · Suggested label “Review the revocation receipt”

Unknown downstream termination stays visible. Never infer that delivered data was recalled.

| Combination and visual | Observable result for this screen | Story and checks | Tasks |
| --- | --- | --- | --- |
| [013-US4-X02-10-X02.14](../../openspec/changes/define-mobile-wallet-handoffs/specs/mobile-wallet-handoffs/spec.md#scenario-x02-10-withdraw-an-active-sign-in) · [View](../../requirements/mobile-previews/49-14.png) | Preserve the local result while checking only the outstanding provider termination. | US4 · SC-004 · [FR-002](../../specs/013-mobile-wallet-handoffs/contracts/interactions.md#fr-002) | T019 · T020 · T021 · T022 |
| [013-US4-X02-13-X02.14](../../openspec/changes/define-mobile-wallet-handoffs/specs/mobile-wallet-handoffs/spec.md#scenario-x02-13-reconcile-a-revoked-operation) · [View](../../requirements/mobile-previews/49-14.png) | Reconcile the admitted operation once within its original result limits. A late result cannot reopen the grant. | US4 · SC-004 · [FR-002](../../specs/013-mobile-wallet-handoffs/contracts/interactions.md#fr-002) | T019 · T020 · T021 · T022 |
| [013-US4-X02-04-X02.14](../../openspec/changes/define-mobile-wallet-handoffs/specs/mobile-wallet-handoffs/spec.md#scenario-x02-04-end-agent-use) · [View](../../requirements/mobile-previews/49-14.png) | Show the precise end condition and which authority ended use. Do not conflate expired access with confirmed remote closure. | US4 · SC-004 · [FR-002](../../specs/013-mobile-wallet-handoffs/contracts/interactions.md#fr-002) | T019 · T020 · T021 · T022 |

[Screen index](#screen-index)

### Screen X02.15

**Login controls** · Suggested label “Review future login requests”

Changing a preference never reactivates an ended grant or rewrites a prior receipt.

| Combination and visual | Observable result for this screen | Story and checks | Tasks |
| --- | --- | --- | --- |
| [013-US4-X02-11-X02.15](../../openspec/changes/define-mobile-wallet-handoffs/specs/mobile-wallet-handoffs/spec.md#scenario-x02-11-close-the-task) · [View](../../requirements/mobile-previews/49-15.png) | Identify the selected login and task. Distinguish disabling future requests from confirmed closure of an existing managed session. | US4 · SC-004 · [FR-002](../../specs/013-mobile-wallet-handoffs/contracts/interactions.md#fr-002) | T019 · T020 · T021 · T022 |
| [013-US4-X02-13-X02.15](../../openspec/changes/define-mobile-wallet-handoffs/specs/mobile-wallet-handoffs/spec.md#scenario-x02-13-reconcile-a-revoked-operation) · [View](../../requirements/mobile-previews/49-15.png) | Keep an unfinished admitted result visible after disablement. Prevent a second dispatch from the controls page. | US4 · SC-004 · [FR-002](../../specs/013-mobile-wallet-handoffs/contracts/interactions.md#fr-002) | T019 · T020 · T021 · T022 |
| [013-US4-X02-04-X02.15](../../openspec/changes/define-mobile-wallet-handoffs/specs/mobile-wallet-handoffs/spec.md#scenario-x02-04-end-agent-use) · [View](../../requirements/mobile-previews/49-15.png) | Show how revocation, task end, expiry and exhaustion block retries independently. | US4 · SC-004 · [FR-002](../../specs/013-mobile-wallet-handoffs/contracts/interactions.md#fr-002) | T019 · T020 · T021 · T022 |

[Screen index](#screen-index)

### Screen X02.16

**Task complete** · Suggested label “Check how the task ended”

Report confirmed work and unresolved provider termination separately. A new task requires fresh approval.

| Combination and visual | Observable result for this screen | Story and checks | Tasks |
| --- | --- | --- | --- |
| [013-US4-X02-11-X02.16](../../openspec/changes/define-mobile-wallet-handoffs/specs/mobile-wallet-handoffs/spec.md#scenario-x02-11-close-the-task) · [View](../../requirements/mobile-previews/49-16.png) | Record confirmed managed closure for this task. Keep follow-up visible where termination is pending. | US4 · SC-004 · [FR-002](../../specs/013-mobile-wallet-handoffs/contracts/interactions.md#fr-002) | T019 · T020 · T021 · T022 |
| [013-US4-X02-13-X02.16](../../openspec/changes/define-mobile-wallet-handoffs/specs/mobile-wallet-handoffs/spec.md#scenario-x02-13-reconcile-a-revoked-operation) · [View](../../requirements/mobile-previews/49-16.png) | A late response may settle the original operation once. It cannot create another session, broaden output or guarantee recall. | US4 · SC-004 · [FR-002](../../specs/013-mobile-wallet-handoffs/contracts/interactions.md#fr-002) | T019 · T020 · T021 · T022 |
| [013-US4-X02-04-X02.16](../../openspec/changes/define-mobile-wallet-handoffs/specs/mobile-wallet-handoffs/spec.md#scenario-x02-04-end-agent-use) · [View](../../requirements/mobile-previews/49-16.png) | End access at task completion or the earliest effective limit. Prevent queued work from resuming. | US4 · SC-004 · [FR-002](../../specs/013-mobile-wallet-handoffs/contracts/interactions.md#fr-002) | T019 · T020 · T021 · T022 |

[Screen index](#screen-index)
