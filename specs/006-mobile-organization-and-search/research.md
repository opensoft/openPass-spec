# Research — Find, organize and recover items

**openPass · 006-mobile-organization-and-search · P11–P16**

[Plan](plan.md) · **Research** · [Data model](data-model.md) · [Interaction contracts](contracts/interactions.md) · [Quickstart](quickstart.md)

## Decisions

### 1. Derive collections from references and rules

**Rationale** · One live permission check covers an item even when several views include it.

**Alternative considered** · Copying records into collections would leave stale results after a role change.

### 2. Restore by appending an authorized revision

**Rationale** · A new revision preserves earlier attribution while allowing current field restrictions.

**Alternative considered** · Replacing history in place would conceal the restore and bypass conflict review.

## Evidence and dependencies

[Adopted design](../../openspec/changes/define-mobile-organization-and-search/design.md) · [Decision rules](spec.md#decision-rules)

The [human vault proposal](../../openspec/changes/expand-openpass-password-manager/specs/human-password-vault/spec.md) supplies custody context. The locally available assembly revision `dcdc63b7db1ee6bb749f7f1302cacb55c256b195` points to code `c3ac81fc74636b75d7a1d8fee90a23eded0c23ab`. The module names in the plan refer to that snapshot. Recheck them against the selected delivery base before any implementation.

| Predecessor | Evidence to consume and behavior if it is missing |
| --- | --- |
| [004-mobile-onboarding](../004-mobile-onboarding/plan.md) | Use the current unlocked source set and return control. A cancelled unlock keeps the previous scope. |
| [005-mobile-vault-items](../005-mobile-vault-items/plan.md) | Resolve the item ID, field policy and revision on use. A missing or changed record cannot be filled from a saved shortcut. |

## Limits of this decision

P25 and P26 consume factor and recovery status. P20 controls shared permissions even when a collection still contains a reference.

Client capability, service availability and performance still need direct evidence. Preserve every original destination tier and keep unavailable actions explicit.
