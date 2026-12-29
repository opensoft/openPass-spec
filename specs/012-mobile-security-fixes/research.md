# Research — Review and fix security findings

**openPass · 012-mobile-security-fixes · P21–P26**

[Plan](plan.md) · **Research** · [Data model](data-model.md) · [Interaction contracts](contracts/interactions.md) · [Quickstart](quickstart.md)

## Decisions

### 1. Separate progress from a fresh scope count

**Rationale** · A saved update can await verification and an unrelated login can enter scope. Both facts must remain visible.

**Alternative considered** · Deriving progress from a smaller current list would count lost access as a fix.

### 2. Resume at the last confirmed boundary

**Rationale** · A failed save reply requires lookup of the original operation. A confirmed save with incomplete assessment needs a recheck only.

**Alternative considered** · Restarting the wizard could change a working password twice or erase evidence of an uncertain site result.

## Evidence and dependencies

[Adopted design](../../openspec/changes/define-mobile-security-fixes/design.md) · [Decision rules](spec.md#decision-rules) · [W2-14](../../openspec/changes/define-mobile-security-fixes/design.md#w2-14-interrupted-password-changes) · [W2-16](../../openspec/changes/define-mobile-security-fixes/design.md#w2-16-breach-reports-that-lose-their-source)

The [human vault proposal](../../openspec/changes/expand-openpass-password-manager/specs/human-password-vault/spec.md) supplies custody context. The locally available assembly revision `dcdc63b7db1ee6bb749f7f1302cacb55c256b195` points to code `c3ac81fc74636b75d7a1d8fee90a23eded0c23ab`. The module names in the plan refer to that snapshot. Recheck them against the selected delivery base before any implementation.

| Predecessor | Evidence to consume and behavior if it is missing |
| --- | --- |
| [005-mobile-vault-items](../005-mobile-vault-items/plan.md) | Check exact login, site and current revision. A changed record blocks saving pending a fresh comparison. |
| [006-mobile-organization-and-search](../006-mobile-organization-and-search/plan.md) | Read confirmed factor enrollment and recovery status. Unknown support cannot establish a missing factor. |
| [009-mobile-account-controls](../009-mobile-account-controls/plan.md) | Resolve one private incident for the signed-in account. A stale or public alert cannot authorize a change. |
| [010-mobile-access-continuity](../010-mobile-access-continuity/plan.md) | Check original device, protected storage and reliable time. If unavailable, explain the limitation before the user leaves and offer manual care or cancellation. |

## Limits of this decision

P22 supplies the one-login change path for P23 and P24. Qualify protected local draft handling before promising resume. P13 supplies enrollment and P31 owns the independent Personal kit.

Client capability, service availability and performance still need direct evidence. Preserve every original destination tier and keep unavailable actions explicit.
