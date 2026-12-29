# Data model — Share a login or a vault

**openPass · 007-mobile-sharing · P17–P20**

[Plan](plan.md) · [Research](research.md) · **Data model** · [Interaction contracts](contracts/interactions.md) · [Quickstart](quickstart.md)

## Records and ownership

These are logical records for review. Field names describe meaning and scope. Storage formats, wire names and migrations remain outside this plan.

### Personal link

**Fields** · link ID, source revision, permitted fields, recipient, expiry, views left, closure time.

One link has many delivery attempts. One committed view is charged once. Revocation closes only that link and does not recall prior disclosure.

### Independent copy

**Fields** · delivery reference, save operation, save outcome, chosen vault, destination item ID.

Resolve a missing save by the same operation. A confirmed destination item survives closure independently. With no commit discard the pending copy. A save outcome distinguishes created, updated, skipped and unresolved. Only a confirmed creation or update identifies a destination item. For an update, bind the selected item and reviewed revision to the save operation.

### Vault membership

**Fields** · vault ID, subject, direct and group paths, restrictions, role, grant revision.

Compute effective rights across current paths. A pending invite conveys no read access. Recheck guest eligibility on issue, acceptance and use.

### Rotation

**Fields** · vault ID, affected key version, retained members, item coverage, confirmation.

After loss of final access by a possible key holder, deny first. Keep writes paused until retained items and current members have confirmed fresh key coverage.

## Consistency checks

- A forwarded link still requires the intended account. A status check cannot consume a view.
- When cancellation races acceptance, show the confirmed outcome. A completed acceptance needs a separate removal decision.
- If access is revoked but key rotation stalls, show the denial and the write pause separately.

## Exposure and lifetime

Keep private values inside their approved custody boundary. A view may retain opaque references only while authorized. On lock, remove protected contents from display, navigation and accessibility output. Keep any permitted protected continuation separate from view state.

When a reply is missing, the decision remains unresolved. Match the original operation and subject before displaying a later result. Never infer that a retry is safe from the absence of a receipt. See the [interaction and return rules](contracts/interactions.md).
