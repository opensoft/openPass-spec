# Data model — Find, organize and recover items

**openPass · 006-mobile-organization-and-search · P11–P16**

[Plan](plan.md) · [Research](research.md) · **Data model** · [Interaction contracts](contracts/interactions.md) · [Quickstart](quickstart.md)

## Records and ownership

These are logical records for review. Field names describe meaning and scope. Storage formats, wire names and migrations remain outside this plan.

### Collection

**Fields** · vault ID, collection ID, member references or rule, rule revision.

Many collections can reference one item. A smart rule evaluates within its own vault. Removing the rule leaves the items intact.

### Code entry

**Fields** · login reference, account, enrollment state, period, recovery status.

Pending setup becomes active only after service confirmation. A time change retires the window. Reveal and copy alone never mark a recovery code used.

### Revision

**Fields** · item ID, parent revision, author, lifecycle state, restore source.

Archive, trash, restore and permanent deletion have distinct outcomes. A restore compares the current head and appends exactly one authorized revision. The item ID refers to the original Saved item by vault ID and item ID together. Reject an ambiguous source, a changed head or a disallowed field before revealing a difference or committing a restore.

### Search view

**Fields** · source set, query generation, filters, result references.

Intersect filters per authorized source. On lock retire the affected generation before accepting another page of matches.

## Consistency checks

- A vault locking during search retires suggestions and protected previews. Cancelling unlock preserves the previous permitted scope.
- A restore that would reintroduce a forbidden field must stop. A lost permanent-deletion reply shows an unresolved result until checked.

## Exposure and lifetime

Keep private values inside their approved custody boundary. A view may retain opaque references only while authorized. On lock, remove protected contents from display, navigation and accessibility output. Keep any permitted protected continuation separate from view state.

When a reply is missing, the decision remains unresolved. Match the original operation and subject before displaying a later result. Never infer that a retry is safe from the absence of a receipt. See the [interaction and return rules](contracts/interactions.md).
