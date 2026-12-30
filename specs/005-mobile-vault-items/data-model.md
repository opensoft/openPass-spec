# Data model — Save and use private items

**openPass · 005-mobile-vault-items · P04–P10**

[Plan](plan.md) · [Research](research.md) · **Data model** · [Interaction contracts](contracts/interactions.md) · [Quickstart](quickstart.md)

## Records and ownership

These are logical records for review. Field names describe meaning and scope. Storage formats, wire names and migrations remain outside this plan.

### Saved item

**Fields** · vault ID, item ID, kind, revision, field policy, address references.

One record has many revisions. Updating a shared address requires a list of affected uses. A restricted field stays undisclosed pending separately authorized cleanup.

### Draft

**Fields** · source revision, selected type, temporary fields, operation reference.

Local edits progress through review and explicit save. Resolve a missing reply by operation. A competing revision requires comparison before a new confirmation.

### Fill request

**Fields** · caller proof, target origin or app, form identity, account, field set, validity.

A request references one approved projection. Consume it once or discard it on cancellation, lock or caller change. Never include the security code. Caller proof includes the approved package and current signer on Android. Verify the same form and account before showing matches and before use. Independent capture permission is required even after a valid one-time handoff.

## Consistency checks

- If another edit wins, compare against the new revision before saving again. A lost reply requires a lookup of the original write.
- On a field-policy change, clear disallowed input and block copying or exporting a restricted legacy field. Never silently erase the underlying record.

## Exposure and lifetime

Keep private values inside their approved custody boundary. A view may retain opaque references only while authorized. On lock, remove protected contents from display, navigation and accessibility output. Keep any permitted protected continuation separate from view state.

When a reply is missing, the decision remains unresolved. Match the original operation and subject before displaying a later result. Never infer that a retry is safe from the absence of a receipt. See the [interaction and return rules](contracts/interactions.md).
