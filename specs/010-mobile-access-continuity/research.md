# Research — Recover access and limit device exposure

**openPass · 010-mobile-access-continuity · P31–P35**

[Plan](plan.md) · **Research** · [Data model](data-model.md) · [Interaction contracts](contracts/interactions.md) · [Quickstart](quickstart.md)

## Decisions

### 1. Resolve activation before discarding either kit copy

**Rationale** · A lost response can leave either kit authoritative. A service check of the non-secret ID resolves the ambiguity without exposing recovery material.

**Alternative considered** · Discarding the old copy on submission could strand the owner.

### 2. Evaluate travel policy before ordinary offline recovery

**Rationale** · Ordinary expiry can preserve an inaccessible encrypted edit. A received exclusion requires removing affected local content and drafts.

**Alternative considered** · Syncing first could publish an excluded change before policy is applied.

## Evidence and dependencies

[Adopted design](../../openspec/changes/define-mobile-access-continuity/design.md) · [Decision rules](spec.md#decision-rules) · [W2-07](../../openspec/changes/define-mobile-access-continuity/design.md#w2-07-offline-deadlines-and-backgrounding) · [W2-10](../../openspec/changes/define-mobile-access-continuity/design.md#w2-10-owner-recovery-and-helper-thresholds) · [W2-15](../../openspec/changes/define-mobile-access-continuity/design.md#w2-15-supported-files-and-kit-recovery)

The [human vault proposal](../../openspec/changes/expand-openpass-password-manager/specs/human-password-vault/spec.md) supplies custody context. The locally available assembly revision `dcdc63b7db1ee6bb749f7f1302cacb55c256b195` points to code `c3ac81fc74636b75d7a1d8fee90a23eded0c23ab`. The module names in the plan refer to that snapshot. Recheck them against the selected delivery base before any implementation.

Use [organization custody](../../openspec/changes/add-organization-vault-custody/design.md) to distinguish a management role, a custodian and an item grant. Keep employer scope independent of Personal.

| Predecessor | Evidence to consume and behavior if it is missing |
| --- | --- |
| [004-mobile-onboarding](../004-mobile-onboarding/plan.md) | Verify account, active Personal identity and kit setup checkpoint. Prior device verification supplies no missing owner proof. |
| [005-mobile-vault-items](../005-mobile-vault-items/plan.md) | Apply item and attachment eligibility to the selected snapshot. Do not infer permission from a cached field. |
| [008-mobile-data-portability](../008-mobile-data-portability/plan.md) | Identify file purpose before recovery. Redirect a backup to isolated restore. A backup passphrase never satisfies kit proof. |
| [009-mobile-account-controls](../009-mobile-account-controls/plan.md) | Read registration and session receipts separately. Show unknown remote effects and require explicit new enrollment. |

## Limits of this decision

Enforce travel restrictions before rendering or sending queued work. P36 backup passphrases cannot substitute for kit proof. Qualify the client clock, storage and file output separately.

Client capability, service availability and performance still need direct evidence. Preserve every original destination tier and keep unavailable actions explicit.
