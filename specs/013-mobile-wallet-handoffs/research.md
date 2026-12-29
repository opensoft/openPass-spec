# Research — Connect passkey and agent sign-ins

**openPass · 013-mobile-wallet-handoffs · X01–X02**

[Plan](plan.md) · **Research** · [Data model](data-model.md) · [Interaction contracts](contracts/interactions.md) · [Quickstart](quickstart.md)

## Decisions

### 1. Use separate check, link and ceremony decisions

**Rationale** · Only the wallet knows the matching credential. A selected-login result can be transient while an explicitly linked opaque reference stays encrypted.

**Alternative considered** · Automatically saving a match would bind the wrong account after a switched caller and couple password access to wallet availability.

### 2. Compare both decisions immediately before durable admission

**Rationale** · The wallet controls holder authority. The broker owns enrollment and the fixed allowed effect. Either can change after review.

**Alternative considered** · Treating a selected human login or a wallet approval as a session would bypass the independent enrollment boundary.

### 3. Preserve the exact point of admission

**Rationale** · Prior revocation must prevent dispatch. Later revocation closes future use while one admitted result may still need reconciliation.

**Alternative considered** · Repeating an uncertain operation would duplicate a possible effect and charging it again would corrupt the use budget.

## Evidence and dependencies

[Adopted design](../../openspec/changes/define-mobile-wallet-handoffs/design.md) · [Decision rules](spec.md#decision-rules) · [W2-23](../../openspec/changes/define-mobile-wallet-handoffs/design.md#w2-23-verified-passkey-handoff) · [W2-24](../../openspec/changes/define-mobile-wallet-handoffs/design.md#w2-24-independent-agent-sign-in-decisions)

The [human vault proposal](../../openspec/changes/expand-openpass-password-manager/specs/human-password-vault/spec.md) supplies custody context. The locally available assembly revision `dcdc63b7db1ee6bb749f7f1302cacb55c256b195` points to code `c3ac81fc74636b75d7a1d8fee90a23eded0c23ab`. The module names in the plan refer to that snapshot. Recheck them against the selected delivery base before any implementation.

The [lookup proposal](../../openspec/changes/show-openwallet-passkey-availability/design.md) and [broker specification](../../openspec/specs/agent-credential-broker/spec.md) describe different channels. The existing staging read profile cannot justify enabling a new connector. Compare wallet 026 and 029 against the assembly versions chosen for future interoperability review.

| Predecessor | Evidence to consume and behavior if it is missing |
| --- | --- |
| [004-mobile-onboarding](../004-mobile-onboarding/plan.md) | Require the original signed-in owner and unlocked Personal scope. A lock retires the check and its return target. |
| [005-mobile-vault-items](../005-mobile-vault-items/plan.md) | Recheck the selected login, revision and exact verified caller. A changed destination must start a new interaction. |
| [009-mobile-account-controls](../009-mobile-account-controls/plan.md) | Read the opted-in account connection and session. An unavailable wallet leaves local login use and permitted unlinking intact. |
| openWallet `026-mobile-wallet-workflows` | Use only a verified wallet endpoint and the supported provider and lookup contracts. A failed check supplies no positive or negative match. |
| openWallet `027-mobile-agent-management` | Bind holder, composition and live ancestry to one operation. A change or missing proof stops the request. |
| openWallet `028-mobile-agent-protection` | Apply active policy, holds and credential eligibility at use. A later provider timeout stays unresolved. |
| openWallet `029-mobile-agent-oversight` | Match the exact current wallet decision, holder separation, remaining budget and output limits. Return the matching broker receipt to W12 and separate outcomes to W14. |

## Limits of this decision

X02 depends on a current wallet holder and chain, W04 and W12 decisions, W10 containment and W14 evidence. The independent broker admits only its explicitly enabled operation. Neither path grants the other’s authority.

Client capability, service availability and performance still need direct evidence. Preserve every original destination tier and keep unavailable actions explicit.
