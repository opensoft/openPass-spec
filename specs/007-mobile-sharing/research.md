# Research — Share a login or a vault

**openPass · 007-mobile-sharing · P17–P20**

[Plan](plan.md) · **Research** · [Data model](data-model.md) · [Interaction contracts](contracts/interactions.md) · [Quickstart](quickstart.md)

## Decisions

### 1. Order closure and release at the service

**Rationale** · A client can lose the last delivery response while the sender revokes. An operation lookup can resolve which event committed.

**Alternative considered** · A local view counter would permit duplicate release or deny a delivery already charged.

### 2. Track revocation and rotation separately

**Rationale** · Denial must take effect even if updating key access is interrupted. Remaining independent grants still matter.

**Alternative considered** · Waiting for rotation before denying access would leave a removed member active.

## Evidence and dependencies

[Adopted design](../../openspec/changes/define-mobile-sharing/design.md) · [Decision rules](spec.md#decision-rules) · [W2-05](../../openspec/changes/define-mobile-sharing/design.md#w2-05-shared-links-and-independent-copies)

The [human vault proposal](../../openspec/changes/expand-openpass-password-manager/specs/human-password-vault/spec.md) supplies custody context. The locally available assembly revision `dcdc63b7db1ee6bb749f7f1302cacb55c256b195` points to code `c3ac81fc74636b75d7a1d8fee90a23eded0c23ab`. The module names in the plan refer to that snapshot. Recheck them against the selected delivery base before any implementation.

Use [organization custody](../../openspec/changes/add-organization-vault-custody/design.md) to distinguish a management role, a custodian and an item grant. Keep employer scope independent of Personal.

| Predecessor | Evidence to consume and behavior if it is missing |
| --- | --- |
| [004-mobile-onboarding](../004-mobile-onboarding/plan.md) | Verify the intended signed-in recipient and unlocked save destination independently. Stop if the account changes. |
| [005-mobile-vault-items](../005-mobile-vault-items/plan.md) | Select one eligible active Personal login revision and permitted fields. A stale revision requires a fresh share review. |

## Limits of this decision

P38 supplies later group changes. Without current membership and grant evidence, withhold changes to effective access. Neither a household nor a company role alone unlocks this vault.

Client capability, service availability and performance still need direct evidence. Preserve every original destination tier and keep unavailable actions explicit.
