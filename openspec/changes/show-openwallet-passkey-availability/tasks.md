## 1. Connect the optional lookup

- [ ] 1.1 Consume the released openWallet lookup contract and its conformance fixtures. Verify unsupported versions preserve the standalone vault and existing handoff behavior.
- [ ] 1.2 Scope lookup to the selected unlocked login and enabled holder connection. Test that an ordinary vault session without openWallet makes no lookup calls and that personal bindings are excluded from sharing, export, and agent projections.

## 2. Present and manage availability

- [ ] 2.1 Render accessible text for current match, confirmed absence, account selection, locked wallet, unavailable wallet, and locally linked but unconfirmed states. Verify keyboard navigation and screen-reader announcements avoid exposing account metadata.
- [x] 2.2 Add check-only account confirmation and separate explicit linking. Verify an unlinked login can show a match after confirmation and that only link approval creates an encrypted opaque reference.
- [ ] 2.3 Invalidate stale responses on item or account changes, expiry, wallet events, and vault lock. Test a late response, origin edit, retired reference, and local unlink while the wallet is offline.

## 3. Verify both profiles

- [x] 3.1 Exercise standalone vault sign-in, reveal, and recovery with openWallet disconnected. Exercise exact-account lookup, ambiguity, linking, and removal through a connected test wallet. Record supported client evidence under Phase 5 W03 and W05.

## Implementation evidence

[Connected and standalone client tests](https://github.com/opensoft/openPass-code/pull/53)
Client evidence is provisional until the wallet contract is released and the supported clients are qualified.
