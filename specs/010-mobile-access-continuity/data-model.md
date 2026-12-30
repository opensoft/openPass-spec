# Data model — Recover access and limit device exposure

**openPass · 010-mobile-access-continuity · P31–P35**

[Plan](plan.md) · [Research](research.md) · **Data model** · [Interaction contracts](contracts/interactions.md) · [Quickstart](quickstart.md)

## Records and ownership

These are logical records for review. Field names describe meaning and scope. Storage formats, wire names and migrations remain outside this plan.

### Recovery kit

**Fields** · owner, vault, active ID, candidate ID, activation request, proof deadline.

Text and QR represent one secret. Keep both copies private while activation is uncertain. Resolve one active ID before destruction guidance.

### Phone registration

**Fields** · account, phone ID, current grants, session results, last contact, residual exposure.

Removal denies subsequent use of that registration. An offline phone can remain exposed. Finding it again requires new enrollment.

### Prepared copy

**Fields** · device, selected Personal records, attachment choices, refresh time, deadline, edit queue.

Begin empty. Require offline passphrase and reliable time. Lock on backgrounding. Expiry isolates pending work. A received exclusion removes affected drafts and local data. Recheck registration, travel policy and permissions before preview or upload. A successful online exit from travel leaves the old offline authorization invalid. Require fresh offline enrollment.

### Recovery attempt

**Fields** · owner, original vault, replacement device, kit proof, vault-key proof, helper requirement.

Bind each proof to the same attempt. Missing helper evidence blocks an assisted plan. Successful recovery leaves replacement enrollment separate.

## Consistency checks

- A text copy and a QR for one kit cannot satisfy two independent proofs. Retain both old and replacement copies privately until activation is resolved.
- A found device cannot reuse a removed registration. Verify the current account before starting new enrollment.
- Ordinary offline expiry protects pending work from access. A received travel exclusion instead requires removing the excluded data and drafts.

## Exposure and lifetime

Keep private values inside their approved custody boundary. A view may retain opaque references only while authorized. On lock, remove protected contents from display, navigation and accessibility output. Keep any permitted protected continuation separate from view state.

When a reply is missing, the decision remains unresolved. Match the original operation and subject before displaying a later result. Never infer that a retry is safe from the absence of a receipt. See the [interaction and return rules](contracts/interactions.md).
