# Research — Manage membership, succession and recovery

**openPass · 011-mobile-family-and-organization · P38–P40**

[Plan](plan.md) · **Research** · [Data model](data-model.md) · [Interaction contracts](contracts/interactions.md) · [Quickstart](quickstart.md)

## Decisions

### 1. Commit both role changes in one scoped decision

**Rationale** · An owner can lose eligibility or an administrator can leave while a transfer is pending. One revision check protects both parties and minimum coverage.

**Alternative considered** · Promoting the successor on invitation would permit a stale or unverified takeover.

### 2. Evaluate helper votes and emergency release independently

**Rationale** · A helper contributes one proof to a particular replacement. A beneficiary may view selected vaults only during an approved interval.

**Alternative considered** · A single household access flag would expose private items to managers or helpers.

## Evidence and dependencies

[Adopted design](../../openspec/changes/define-mobile-family-and-organization/design.md) · [Decision rules](spec.md#decision-rules) · [W2-03](../../openspec/changes/define-mobile-family-and-organization/design.md#w2-03-ownership-and-mandatory-removal) · [W2-10](../../openspec/changes/define-mobile-family-and-organization/design.md#w2-10-owner-recovery-and-helper-thresholds) · [W2-11](../../openspec/changes/define-mobile-family-and-organization/design.md#w2-11-emergency-waiting-and-access-windows)

The [human vault proposal](../../openspec/changes/expand-openpass-password-manager/specs/human-password-vault/spec.md) supplies custody context. The locally available assembly revision `dcdc63b7db1ee6bb749f7f1302cacb55c256b195` points to code `c3ac81fc74636b75d7a1d8fee90a23eded0c23ab`. The module names in the plan refer to that snapshot. Recheck them against the selected delivery base before any implementation.

Use [organization custody](../../openspec/changes/add-organization-vault-custody/design.md) to distinguish a management role, a custodian and an item grant. Keep employer scope independent of Personal.

| Predecessor | Evidence to consume and behavior if it is missing |
| --- | --- |
| [007-mobile-sharing](../007-mobile-sharing/plan.md) | Read all direct and inherited grants. A changed preview requires a new decision. Only the vault owner may edit the vault grant itself. |
| [009-mobile-account-controls](../009-mobile-account-controls/plan.md) | Return confirmed role and administrator coverage to voluntary exit. Missing inventory blocks exit without delaying mandatory company removal. |
| [010-mobile-access-continuity](../010-mobile-access-continuity/plan.md) | Return a one-use helper outcome for the named replacement only. Require the owner’s remaining proofs and fresh device enrollment. |

## Limits of this decision

Return confirmed role and coverage results to P27. Return helper decisions to P33 only for the named replacement. P40 never substitutes for either return. A service supporting one approval cannot satisfy a two-person plan.

Client capability, service availability and performance still need direct evidence. Preserve every original destination tier and keep unavailable actions explicit.
