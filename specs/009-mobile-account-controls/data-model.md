# Data model — Manage an account and its sessions

**openPass · 009-mobile-account-controls · P27–P30**

[Plan](plan.md) · [Research](research.md) · **Data model** · [Interaction contracts](contracts/interactions.md) · [Quickstart](quickstart.md)

## Records and ownership

These are logical records for review. Field names describe meaning and scope. Storage formats, wire names and migrations remain outside this plan.

### Account policy

**Fields** · account ID, verified methods, provider rules, revision.

Keep at least one permitted verified method. Evaluate a replacement against current policy before retiring the previous method.

### Device and session

**Fields** · registration ID, session IDs, selected vault permission, device deadline, per-session result.

A device can have several sessions and grants. A session ending does not remove registration. A manual vault lock does not extend verification.

### Deletion review

**Fields** · account, ownership snapshot, coverage gaps, retention version, acknowledgements, fresh proof.

Invalidate acknowledgement and proof on a changed disclosure. Recheck the final inventory before closure. Completed transfers remain effective. Access loss and later disposal are separate outcomes.

### Private alert

**Fields** · account, incident ID, material revision, read state, action status.

Open only after current authentication and scope verification. Repeated messages resolve to the same event. Reading never completes the underlying action. For optional generic updates, derive an opaque site reference privately from the affected logins. Deduplicate by account, incident ID, site reference and material revision. Never include site or login details in public text. Mandatory notices remain independent.

## Consistency checks

- If the ownership directory returns only some memberships, leave voluntary closure blocked. Mandatory company removal still proceeds independently.
- Changing the retention version invalidates acknowledgement and proof. Keep completed ownership transfers in effect.
- Optional push starts off. Denied permission or quiet hours cannot suppress required security email.

## Exposure and lifetime

Keep private values inside their approved custody boundary. A view may retain opaque references only while authorized. On lock, remove protected contents from display, navigation and accessibility output. Keep any permitted protected continuation separate from view state.

When a reply is missing, the decision remains unresolved. Match the original operation and subject before displaying a later result. Never infer that a retry is safe from the absence of a receipt. See the [interaction and return rules](contracts/interactions.md).
