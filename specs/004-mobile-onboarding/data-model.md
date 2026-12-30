# Data model — Sign in and open Personal

**openPass · 004-mobile-onboarding · P01–P03**

[Plan](plan.md) · [Research](research.md) · **Data model** · [Interaction contracts](contracts/interactions.md) · [Quickstart](quickstart.md)

## Records and ownership

These are logical records for review. Field names describe meaning and scope. Storage formats, wire names and migrations remain outside this plan.

### Account attempt

**Fields** · attempt ID, address revision, purpose, provider, verified subject, expiry.

One attempt belongs to one address revision. Editing it supersedes pending proof. Bind an approved work return to current membership before selecting an account. An optional wallet ceremony is bound to this attempt, provider and subject. It carries no saved-login lookup authority.

### Personal vault

**Fields** · owner, vault ID, creation operation, confirmed checkpoint, lock state.

At most one Personal per owner. Resolve creating or unknown before offering another write. A locked vault retains identity and clears protected views.

### Phone and recovery options

**Fields** · registration, proof time, verification deadline, vault grant, current kit ID.

One owner can have several phones. Registration can survive verification expiry. A kit candidate replaces the active kit only on confirmed activation. Never persist recovery contents as progress.

### Directory view

**Fields** · vault ID, unlock generation, filters, source control.

Discard results on an unlock generation change. A selection applies only to the still-authorized vault and a return restores focus without restoring protected fields.

## Consistency checks

- A new address invalidates the previous confirmation attempt. A matching company domain can suggest a permitted join request only after verification.
- A check returning after the three-minute deadline cannot restore readiness. Five minutes of vault inactivity or a shorter policy limit controls locking separately.
- An unsupported import remains unavailable. An unreadable kit copy cannot replace the active one.

## Exposure and lifetime

Keep private values inside their approved custody boundary. A view may retain opaque references only while authorized. On lock, remove protected contents from display, navigation and accessibility output. Keep any permitted protected continuation separate from view state.

When a reply is missing, the decision remains unresolved. Match the original operation and subject before displaying a later result. Never infer that a retry is safe from the absence of a receipt. See the [interaction and return rules](contracts/interactions.md).
