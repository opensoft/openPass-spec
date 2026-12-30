# Research — Save and use private items

**openPass · 005-mobile-vault-items · P04–P10**

[Plan](plan.md) · **Research** · [Data model](data-model.md) · [Interaction contracts](contracts/interactions.md) · [Quickstart](quickstart.md)

## Decisions

### 1. Review the actual projection of fields

**Rationale** · Item type, current policy and compatible inputs together determine what can leave the vault.

**Alternative considered** · Submitting a whole saved record would disclose unrequested fields and could propagate a restricted legacy value.

### 2. Keep saves independent of fill

**Rationale** · An explicit revision check can resolve a lost save without sending the candidate again.

**Alternative considered** · Combining generation, submission and saving would persist a discarded candidate or fill a changed page.

## Evidence and dependencies

[Adopted design](../../openspec/changes/define-mobile-vault-items/design.md) · [Decision rules](spec.md#decision-rules) · [W2-13](../../openspec/changes/define-mobile-vault-items/design.md#w2-13-card-storage-and-checkout)

The [human vault proposal](../../openspec/changes/expand-openpass-password-manager/specs/human-password-vault/spec.md) supplies custody context. The locally available assembly revision `dcdc63b7db1ee6bb749f7f1302cacb55c256b195` points to code `c3ac81fc74636b75d7a1d8fee90a23eded0c23ab`. The module names in the plan refer to that snapshot. Recheck them against the selected delivery base before any implementation.

| Predecessor | Evidence to consume and behavior if it is missing |
| --- | --- |
| [004-mobile-onboarding](../004-mobile-onboarding/plan.md) | Read the unlocked vault ID and current session generation. Drop drafts and stop delivery if either changes. |

## Limits of this decision

P13 handles one-time codes separately. Optional passkey checks belong to X01. Missing wallet support leaves ordinary login actions available.

Client capability, service availability and performance still need direct evidence. Preserve every original destination tier and keep unavailable actions explicit.
