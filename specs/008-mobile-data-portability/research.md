# Research — Move and back up Personal

**openPass · 008-mobile-data-portability · P36–P37**

[Plan](plan.md) · **Research** · [Data model](data-model.md) · [Interaction contracts](contracts/interactions.md) · [Quickstart](quickstart.md)

## Decisions

### 1. Use one versioned reader list for onboarding and later import

**Rationale** · Validating content and mapping on the actual client allows a safe refusal before any write.

**Alternative considered** · Trusting an extension or another client’s file support can misclassify a kit, operator archive or unknown layout.

### 2. Restore into an isolated private vault

**Rationale** · Reviewing an independent copy prevents an older backup from replacing live items or restoring expired grants.

**Alternative considered** · An automatic merge or sync would turn a recovery exercise into a destructive update before comparison.

### 3. Count only verified output for retention

**Rationale** · A destination may accept data without allowing verification or a complete listing.

**Alternative considered** · Pruning by file age alone risks losing the last usable copy.

## Evidence and dependencies

[Adopted design](../../openspec/changes/define-mobile-data-portability/design.md) · [Decision rules](spec.md#decision-rules) · [W2-06](../../openspec/changes/define-mobile-data-portability/design.md#w2-06-optional-export-before-deletion) · [W2-08](../../openspec/changes/define-mobile-data-portability/design.md#w2-08-scheduled-backups-and-retention) · [W2-09](../../openspec/changes/define-mobile-data-portability/design.md#w2-09-portable-backup-and-isolated-restore) · [W2-15](../../openspec/changes/define-mobile-data-portability/design.md#w2-15-supported-files-and-kit-recovery)

The [human vault proposal](../../openspec/changes/expand-openpass-password-manager/specs/human-password-vault/spec.md) supplies custody context. The locally available assembly revision `dcdc63b7db1ee6bb749f7f1302cacb55c256b195` points to code `c3ac81fc74636b75d7a1d8fee90a23eded0c23ab`. The module names in the plan refer to that snapshot. Recheck them against the selected delivery base before any implementation.

| Predecessor | Evidence to consume and behavior if it is missing |
| --- | --- |
| [004-mobile-onboarding](../004-mobile-onboarding/plan.md) | Use the same Personal identity, unlock and format list as setup. Unsupported clients keep Start empty and manual alternatives. |
| [005-mobile-vault-items](../005-mobile-vault-items/plan.md) | Recompute allowed fields per reviewed record. Suppress restricted fields and reject a stale edit before writing. |
| [006-mobile-organization-and-search](../006-mobile-organization-and-search/plan.md) | Compare live revisions when classifying duplicates. Do not restore history or merge a conflicting revision silently. |

## Limits of this decision

Scheduling starts off. Where available, suggest daily local time and 30 days of retention. P27 may offer a verified encrypted export, never plaintext as a substitute. P31 owns recovery kit output.

Client capability, service availability and performance still need direct evidence. Preserve every original destination tier and keep unavailable actions explicit.
