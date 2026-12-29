# Data model — Connect passkey and agent sign-ins

**openPass · 013-mobile-wallet-handoffs · X01–X02**

[Plan](plan.md) · [Research](research.md) · **Data model** · [Interaction contracts](contracts/interactions.md) · [Quickstart](quickstart.md)

## Records and ownership

These are logical records for review. Field names describe meaning and scope. Storage formats, wire names and migrations remain outside this plan.

### Account check

**Fields** · local view generation, login revision, account, connection, HTTPS origin, correlation ID, deadline.

Use passkey-lookup.v1 for one eligible login. Keep the item ID local. Send only version, correlation, exact origin and authorized optional opaque binding or existing reference. Discard a late, expired or mismatched result.

### Login association

**Fields** · encrypted login metadata, permitted labels, check-only binding, separately authorized opaque reference.

A check-only binding is independent of an approved link. Keep provider, version, credentialRef and origin separate from ceremony context. Local unlink clears the local connection to this item without changing site registration or wallet custody.

### Ceremony

**Fields** · verified platform requester, relying party, account, tenant, request reference, current view.

Require explicit account choice and wallet confirmation. Consume once for the original requester. A cancelled, stale or switched caller gets no response or automatic fallback.

### Broker decision

**Fields** · request, issuer, tenant, effective expiry, holder, composition, audience, ancestors, task, enrolled item, connector, operation, destination, limits, allowed result.

Match live wallet and independent openPass decisions against the complete tuple. Deny mismatches before retrieval. A human login selection is a private reference and supplies no enrollment. Verify the applicable issuer and tenant and enforce the earliest effective expiry across the live grants and approvals. Require the matching shared-use decision without debiting it again. Enforce the broker’s own limits independently.

### Operation receipt

**Fields** · admission ID, original actor and grant, decision time, dispatch status, bounded result, closure evidence.

Record attributable admission before dispatch. A pre-admission revocation yields no dispatch. Later revocation stops further use. Reconcile one original outcome without automatic replay. Preserve separate unresolved external termination. Bind admission to the verified decision and original operation without storing secrets. An uncertain result or later hold never authorizes replay.

## Consistency checks

- A verified negative differs from an expired result or an unavailable wallet. Local unlinking deletes neither a wallet key nor a site registration.
- After a cancelled passkey request, allow an explicit new password choice without automatic submission. A changed caller or login revision invalidates a returning result.
- A sample report cannot add a connector. A selected human login, wallet approval or browser session cannot replace enrolled broker authority.

## Exposure and lifetime

Keep private values inside their approved custody boundary. A view may retain opaque references only while authorized. On lock, remove protected contents from display, navigation and accessibility output. Keep any permitted protected continuation separate from view state.

When a reply is missing, the decision remains unresolved. Match the original operation and subject before displaying a later result. Never infer that a retry is safe from the absence of a receipt. See the [interaction and return rules](contracts/interactions.md).
