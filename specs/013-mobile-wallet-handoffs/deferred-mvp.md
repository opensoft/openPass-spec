# 013 · Remove a link without losing sign-in

**openPass · Design approved by Brett · Delivery deferred · 2026-12-29**

[Joint review](../../requirements/mobile-deferred-mvp.md) · [OpenSpec design](../../openspec/changes/define-mobile-wallet-handoffs/design.md#deferred-mvp-review) · [Spec Kit requirements](spec.md#success-criteria) · [Plan](plan.md#review-sequence) · [Acceptance](acceptance.md) · [Task coverage](tasks.md#acceptance-coverage)

**Decision D5 · Split “Remove” into three explicit effects.** openPass owns a link on one login. openWallet owns the passkey. The site owns its registration and sessions. Show the last confirmed state for each, even if another operation is unresolved. All examples use a fictional account at studio.example. No passkey or identity is created.

## Screen decisions

**X01.13 · Passkey details.** Start with the unlocked selected login. “Link saved here” describes encrypted metadata only. A current exact-account match may say “Passkey in openWallet”. If proof expires, the account changes or support is withdrawn, clear any current indication. “Saved link · Can’t confirm” keeps **Unlink from this login** and ordinary password choices available. If supported, **Check in openWallet** is read-only. Selection and new linking each require their own decision. Hide the handoff that depends on the missing match. Never send a password or silently start a different ceremony.

**X01.15 · Remove a passkey.** Use the question “What do you want to remove?” with the three actions below. Select none initially. Preview the named login and consequences before any confirmation. In the selected delivery scopes, hide or explain unqualified operations. A route name alone grants no permission.

| Action | Decision owner | Confirmed outcome |
| --- | --- | --- |
| Unlink from this login | openPass holder | Remove only the selected local association. Do not contact the wallet to delete a credential. A later match cannot silently recreate this link. |
| Review retirement in openWallet | Wallet holder | In this replacement flow require a different active credential, a verified successful site sign-in with it for this same wallet and relying-party account, then distinct consent in openWallet. Recheck both entries at commit. |
| Review registration at site | Relying party | Show where to manage the old site registration. Navigation is not proof of deregistration. Keep any session review separate. |

**Interrupted replacement.** Show “Wallet update unconfirmed” and **Check status** for the original operation. Suspend the disputed action. No repeated retirement or inferred success. If the old entry is confirmed retired, invalidate its indication and refuse replay. The new credential needs separate linking consent. On lock or account change redact the review, discard late view updates and restore focus only in the authorized context.

## Acceptance by combination

Each row describes an approved design check using fictional inputs. No product results are recorded. The ID links to the adopted scenario. The two source line numbers refer to [selection](../../requirements/mobile-delivery-scope/selection.csv) and [handoff](../../requirements/mobile-delivery-handoff/scope.csv), counting the header as line 1. All rows remain deferred on every client.

| Combination and source lines | Given or when | Expected result | Refusal or interruption |
| --- | --- | --- | --- |
| [013-US1-X01-04-X01.13](../../openspec/changes/define-mobile-wallet-handoffs/specs/mobile-wallet-handoffs/spec.md#scenario-x01-04-replace-or-remove) · 1516 / 1516 | Alex opens a saved link while the wallet is offline. | Show the local link as unconfirmed. Preserve standalone vault use and an explicit local unlink route. Show wallet and site status separately. | An expired result or connection error proves neither absence nor retirement. Leave remote controls unavailable and reject a stale success. |
| [013-US1-X01-04-X01.15](../../openspec/changes/define-mobile-wallet-handoffs/specs/mobile-wallet-handoffs/spec.md#scenario-x01-04-replace-or-remove) · 1518 / 1518 | Alex chooses Unlink from this login with no wallet connection. | Confirm the exact login, then remove only its local association. Say “Unlinked here”. Keep wallet custody, site registration, sessions and other logins unchanged. | Cancel before confirmation or change logins. Preserve the original association. A lost write is reconciled against that login, never expanded into remote deletion. |
| [013-US1-X01-11-X01.13](../../openspec/changes/define-mobile-wallet-handoffs/specs/mobile-wallet-handoffs/spec.md#scenario-x01-11-protect-access-during-replacement) · 1530 / 1530 | A second passkey was registered, but the site has not accepted a sign-in with it. | Display “Verify the replacement first”. Keep the old entry. Require a different active credential for the same wallet and site account. | Registration alone, a successful lookup, a transferred copy of the same key or a different-account sign-in cannot qualify the replacement. |
| [013-US1-X01-11-X01.15](../../openspec/changes/define-mobile-wallet-handoffs/specs/mobile-wallet-handoffs/spec.md#scenario-x01-11-protect-access-during-replacement) · 1532 / 1532 | The site accepted the distinct replacement. Alex reviews retirement in openWallet. | Recheck both entries, the accepted sign-in and explicit holder consent. Only a confirmed wallet result retires the old entry. Mark site deregistration outstanding until confirmed separately. | If either entry changed, refuse and preserve remaining access. A lost receipt stays unknown. A stale sync packet cannot restore the retired entry. |

## Spec Kit trace

| Screen and original design | Contract | Primary story and criterion | Rule | View | Flow | Close |
| --- | --- | --- | --- | --- | --- | --- |
| [X01.13 · Passkey details](../../requirements/mobile-previews/48-13.png) | [FR-001](../../specs/013-mobile-wallet-handoffs/contracts/interactions.md#fr-001) | US1 · SC-001 | T007 | T006 | T008 | T022 |
| [X01.15 · Remove a passkey](../../requirements/mobile-previews/48-15.png) | [FR-001](../../specs/013-mobile-wallet-handoffs/contracts/interactions.md#fr-001) | US1 · SC-001 | T007 | T006 | T008 | T022 |

**Resolve the criterion split explicitly.** The approved [acceptance table](acceptance.md#fr-001) lists X01-04 and X01-11 under SC-002. [Task coverage](tasks.md#acceptance-coverage), handoff and selection assign all four rows to US1, T007 and SC-001. Keep that primary assignment for association and lookup. Cross-check US2 and SC-002 whenever a replacement sign-in supplies proof, including an incorrect caller refusal. Neither criterion by itself proves retirement. The four checks above require the independent wallet and site outcomes. Do not duplicate the rows or count an extra scenario.

Use [Account check](data-model.md#account-check), [Login association](data-model.md#login-association) and [Ceremony](data-model.md#ceremony). The approved display needs separate, non-secret local, wallet and site statuses and an authenticated way to check an uncertain operation. Never retain credentials or raw ceremony responses in the review.

## Review boundary

**Before widening scope** reconcile [all 15 X01 obligations](../../requirements/mobile-deferred-mvp.md#passkeys). Review 004, 005 and 009 plus wallet 026–029 before 013. Keep First limited to safeguards. Conditional Next lookup and sign-in cannot authorize removal. X01.14 replacement is a separate deferred Beta screen. A standalone wallet deletion policy does not grant openPass the power to delete. X02, delegation and broker dispatch stay outside this review.

These refinements supplement the approved criteria. The original screen tier, selected clients, story assignments, task checkboxes and evidence status stay as recorded. A change to First or Next requires a separate decision.
