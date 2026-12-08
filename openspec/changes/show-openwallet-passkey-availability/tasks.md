## 1. Connect the optional lookup

- [ ] 1.1 Consume the released openWallet lookup contract and its conformance fixtures. Verify unsupported versions preserve the standalone vault and existing handoff behavior.
- [x] 1.2 Scope lookup to the selected unlocked login and enabled holder connection. Test that an ordinary vault session without openWallet makes no lookup calls and that personal bindings are excluded from sharing, export, and agent projections.

## 2. Present and manage availability

- [x] 2.1 Render accessible text for current match, confirmed absence, account selection, locked wallet, unavailable wallet, and locally linked but unconfirmed states. Verify keyboard navigation and screen-reader announcements avoid exposing account metadata.
- [x] 2.2 Add check-only account confirmation and separate explicit linking. Verify an unlinked login can show a match after confirmation and that only link approval creates an encrypted opaque reference.
- [ ] 2.3 Invalidate stale responses on item or account changes, expiry, wallet events, and vault lock. Test a late response, origin edit, retired reference, and local unlink while the wallet is offline.

## 3. Verify both profiles

- [x] 3.1 Exercise standalone vault sign-in, reveal, and recovery with openWallet disconnected. Exercise exact-account lookup, ambiguity, linking, and removal through a connected test wallet. Record supported client evidence under Phase 5 W03 and W05.

## Implementation evidence

[Connected and standalone client tests](https://github.com/opensoft/openPass-code/pull/53)
Client evidence is provisional until the wallet contract is released and the supported clients are qualified.

### Task 1.2 lookup and projection isolation

The Chromium fixture signed in, created two synthetic logins, and revealed a password without wallet enrollment. The browser sent zero lookup requests and the wallet provider received zero calls. Enabling the holder connection caused lookup only for the selected item. The provider received its exact HTTPS origin.

After the wallet issued a binding and reference, portable export included the ordinary login and omitted both wallet values. A recipient item link delivered only title, username, website, and password. The browser-handoff agent received the request identifier, expiry, and status on creation, and only status on polling. [Acceptance fixture](https://github.com/opensoft/openPass-code/pull/59).

### Task 2.1 keyboard and accessibility status

The Chromium browser fixture used keyboard navigation to exercise account selection, a confirmed match, confirmed absence, a locked wallet, wallet unavailability, and the unconfirmed state of a linked login. Each message appeared in a polite, atomic status region in Chromium's accessibility tree. The labels omitted issued bindings and references and an injected private account value. Continue and Link remained unavailable when the fixture reported absence, lock, or unavailability. This evidence covers the Chromium accessibility interface. Platform screen-reader qualification remains under V11. [Acceptance fixture](https://github.com/opensoft/openPass-code/pull/62).
