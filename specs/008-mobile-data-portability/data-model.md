# Data model — Move and back up Personal

**openPass · 008-mobile-data-portability · P36–P37**

[Plan](plan.md) · [Research](research.md) · **Data model** · [Interaction contracts](contracts/interactions.md) · [Quickstart](quickstart.md)

## Records and ownership

These are logical records for review. Field names describe meaning and scope. Storage formats, wire names and migrations remain outside this plan.

### Migration selection

**Fields** · profile version, source classification, mapping, reviewed rows, destination revision.

Each reviewed row has a stable identity and exactly one status, added, updated, skipped, failed or unresolved. Reconciliation replaces an unresolved status in place. The saved subtotal includes only added and updated rows. Validate website, username and password mapping. Changing source or target invalidates preview. Discard readable working data on exit. One operation identifies the reviewed row set, destination and review version across onboarding and Settings. Keep stable row identities through reconciliation. A changed destination revision requires another review.

### Personal backup

**Fields** · archive version, snapshot, destination, verification outcome, protection flag, retention.

Version 1 requires a separate passphrase of at least 16 characters. Verify origin, integrity and completeness before marking usable. Exclude grants, kits, passkeys, work and shared data.

### Recovered copy

**Fields** · verified source, selected records, new vault ID, sync state.

Create a separate private vault with sync off. Keep current Personal intact. Any later merge needs independent review and current destination permission.

### Schedule

**Fields** · cadence, local slot, zone, conditions, last opportunity, next due.

Start off. A locked client retains a due time only. A repeated slot runs at most once. Run after eligible foreground unlock and required proof. Protect marked and latest verified copies.

## Consistency checks

- The file name alone cannot establish eligibility. Present malformed rows privately and exclude passkeys, restricted fields and unsupported records.
- A destination change or failed verification preserves the last good backup. Keep protected copies and do no pruning on a failed listing.
- A time-zone change cannot duplicate a scheduled run or shorten retention. A missed opportunity carries no secret material.

## Exposure and lifetime

Keep private values inside their approved custody boundary. A view may retain opaque references only while authorized. On lock, remove protected contents from display, navigation and accessibility output. Keep any permitted protected continuation separate from view state.

When a reply is missing, the decision remains unresolved. Match the original operation and subject before displaying a later result. Never infer that a retry is safe from the absence of a receipt. See the [interaction and return rules](contracts/interactions.md).
