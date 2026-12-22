## Context

W03 already stores an encrypted, opaque wallet reference on a login item after a holder-approved handoff. The new indicator should also work before an item has a link and report whether a saved link is still available.

## Goals / Non-Goals

**Goals** include a readable state on each active login's detail view and an optional wallet-mediated link. Standalone login, vault use, and recovery remain independent. The change does not add Android credential provider registration or store passkey private keys, sync material, or recovery data.

## Decisions

### Check the detail view for one login

After an unlocked user opens an active login with a canonical HTTPS origin, show an indicator in the detail view. An opted-in authenticated wallet connection may perform a single lookup for that item. Unbound items send no username, e-mail address, password, or vault item identifier to the wallet. A lookup can include an existing opaque account binding or credential reference. Disabled integration and unsupported items issue no lookup. Shared vault, guest, agent, exports, and imports expose no personal wallet status or binding.

| Condition | Indicator |
| --- | --- |
| Current `available` for this login | Passkey in openWallet |
| Current `no-match` for this login | No matching passkey in openWallet |
| `selection-required` | Check in openWallet |
| A saved link has `reference-unavailable` | Linked passkey unavailable |
| Wallet is locked | Unlock openWallet to check |
| Timeout, offline, disconnected, or unsupported version | OpenWallet unavailable, or Passkey linked · OpenWallet unavailable when a saved link exists |

With no enrolled connection, ordinary login detail remains usable and the indicator can show a connection action without issuing a lookup. An unsupported or absent site can omit the wallet indicator. Distinguish the locally saved link from a current wallet result. Use text and an accessible status announcement, without making the indicator part of password reveal or fill.

### Separate discovery from linking

For an ambiguous account, **Check in openWallet** opens the wallet's account confirmation. On approval, openPass can save the opaque account binding in the item's encrypted wallet metadata and retry the lookup. This supports an availability indicator on later visits even before a credential is linked. Bind the confirmation to the originating item revision and account before writing it. **Link passkey** is a separate action. The wallet requires explicit link confirmation, and openPass saves the approved opaque reference and permitted metadata in the item's encrypted wallet record. Removing the local link clears both locally and leaves the wallet credential available. Existing origin checks and the linked sign-in handoff still apply.

### Bind responses to the view that requested them

Keep live results in memory. Bind each request to the current signed-in account, wallet connection, item revision, exact site origin and correlation ID. Discard late responses when any context changes or the user locks the vault or leaves the item. Refresh on detail entry, explicit retry, or a relevant wallet reconnection or link action. Expired responses stop displaying current availability. Where the existing profile supports a saved encrypted link during a wallet outage, keep local unlink available.

### When the wallet changes during handoff

Treat a failed handoff of a lookup-confirmed link as loss of the current
match. Keep the saved reference encrypted. Clear its timer and return
keyboard focus to **Refresh passkey link** if the disappearing Continue
button had focus. A supported refresh can confirm the same reference
again. Cancellation leaves the original expiry in force. A later refresh,
item switch or lock supersedes an outstanding handoff. Legacy references
use their existing explicit handoff without a discovery requirement.

## Risks / Trade-offs

Multiple accounts at one site can look identical from a saved login. A wallet chooser avoids assigning availability on the basis of a username or hostname alone. Timeout and failure states show availability as unknown. Local records remain readable and editable under the vault's existing authorization checks.
