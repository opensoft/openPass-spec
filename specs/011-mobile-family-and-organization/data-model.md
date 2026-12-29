# Data model — Manage membership, succession and recovery

**openPass · 011-mobile-family-and-organization · P38–P40**

[Plan](plan.md) · [Research](research.md) · **Data model** · [Interaction contracts](contracts/interactions.md) · [Quickstart](quickstart.md)

## Records and ownership

These are logical records for review. Field names describe meaning and scope. Storage formats, wire names and migrations remain outside this plan.

### Membership

**Fields** · scope ID, verified member, status, role, group revision, applicable restrictions.

An invitation creates no membership until verified acceptance. Withdrawn or expired invites cannot grant access. Domain proof permits a matching verified address to request review only where policy allows.

### Ownership request

**Fields** · scope, owner, successor, role changes, current version, service cutoff, result.

Accept only an active same-household organizer or same-company admin. Fresh owner proof starts pending. Confirmed acceptance leaves the previous household owner a Member or the previous company owner an ordinary Admin. Cancelled, declined, expired or stale requests change neither role.

### Assisted recovery

**Fields** · plan generation, owner, replacement, eligible helpers, distinct decisions, expiry.

One designated household helper or two distinct company approvers are required unless stricter. Exclude the requester. Denial closes the attempt. Recheck and consume once within 24 hours alongside owner proofs.

### Emergency plan

**Fields** · beneficiary, selected private vaults, wait, request time, notice results, release and end times.

Disclose current and future contents. Offer permitted 3, 7, 14 or 30 day waits, default seven. Start at confirmed request. Require inbox and verified-email notices on request, 24 hours and one hour before release, and on release or closure. Record dispatch for each required stage and channel. Withhold viewing on unknown evidence through release. A confirmed missing dispatch at any of those stages closes the request without disclosure. After release, revoke or expire access on time even when the closure notice is unresolved. Preserve prior viewing history.

### Administrative review

**Fields** · domain, verified proof state, join subject, reviewer, group delta, effective grant paths.

Pending or failed proof cannot suggest enrollment. After verified exact match an authorized reviewer can approve or deny the named request. Block self-promotion and removal of the last required admin by routine editing.

## Consistency checks

- A company domain match permits discovery only under the current policy. It cannot sign anyone in, enroll them, grant vault access or enable Super Admin recovery.
- An expired, cancelled, stale or declined transfer changes no roles. An outgoing household owner becomes a Member and an outgoing company owner becomes an ordinary Admin only on confirmed handoff.
- Mandatory removal takes effect even if voluntary departure would leave insufficient admin coverage. Preserve company custody and deny the removed identity immediately.

## Exposure and lifetime

Keep private values inside their approved custody boundary. A view may retain opaque references only while authorized. On lock, remove protected contents from display, navigation and accessibility output. Keep any permitted protected continuation separate from view state.

When a reply is missing, the decision remains unresolved. Match the original operation and subject before displaying a later result. Never infer that a retry is safe from the absence of a receipt. See the [interaction and return rules](contracts/interactions.md).
