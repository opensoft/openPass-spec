## 1. Toolbar and vault state

- [x] 1.1 Add the Chromium popup and its accessible signed-out, locked, and unlocked states. Verify that keyboard users can reach each available action and identify lock state without relying on color.
- [ ] 1.2 Connect **Sign in**, **Unlock**, **Lock**, and **Open vault** to the standalone service. Verify provider sign-in returns to a clear next action and that a confirmed unlock persists after closing and reopening the popup until a normal vault lock condition.
- [ ] 1.3 Verify visible state on manual lock, inactivity, sign-out, session expiry, extension restart, browser sleep, and lost communication. Confirm no stale unlocked indicator or pending confirmation survives those transitions.
- [ ] 1.4 Keep the manual form action reachable from the popup. Reproduce a login that outlasts the original request and verify the extension explains expiry and lets the user restart from the current eligible page.

## 2. Site approval and login review

- [x] 2.1 Add approval and withdrawal for individual HTTPS origins. Verify the user must opt in and that a different host, scheme, or port and embedded frames cannot use that approval.
- [x] 2.2 Offer a non-blocking review action for supported top-level login forms after user input while the vault is unlocked. Verify the offer carries no credential values and that unsupported forms, locked sessions, and unapproved sites produce no capture.
- [ ] 2.3 Revalidate the form and vault state at review and confirmation. Verify cancellation, navigation, form replacement, permission withdrawal, and revoked or expired sessions end the pending action without a write.

## 3. Save, update, and qualification

- [ ] 3.1 Connect explicit **Save login** and **Update login** to the existing encrypted vault writes. Verify one new record on save, a single versioned update on the selected same-origin item, and safe refusal of stale revisions, mismatches, and repeated confirmations.
- [x] 3.2 Run Chromium acceptance with disposable credentials on approved and unapproved sites. Verify save, update, subsequent origin-bound fill, no plaintext in extension storage or logs, and a complete password workflow with openWallet absent.
- [ ] 3.3 Retain browser fixture and hosted check evidence. Update the V09 checklist with the supported scope and remaining platform gaps after acceptance passes. Verify the update makes no new passkey-custody claim.


## 4. Field-side saved login picker

- [x] 4.1 Show an accessible key control outside the password field. Verify that it appears on the approved fixture while unlocked and disappears after lock.
- [x] 4.2 Verify that opening the picker presents only same-origin logins, fills the selected login, and leaves save or update review closed after an extension-initiated fill.
- [ ] 4.3 Exercise the native browser popup invocation and toolbar fallback across supported Chrome versions. Extend the fixture coverage for invalidation during fill after navigation, a form change, permission withdrawal, or a stale item revision.

## Local implementation evidence

- The Chromium accessibility run exercised keyboard access, the unlocked toolbar badge, exact-port site approval and withdrawal, new login save, same-origin versioned update, form replacement rejection, manual fill, and locking from the popup. The fixture used a standalone account and verified that test credentials stayed out of extension storage.
- The headed loopback demo loaded the unpacked extension with the toolbar popup and confirmed the unlocked badge after the disposable vault was unlocked.
- The inline picker browser fixture verified the control sits outside the password field, selects from matching logins, fills the selected account, does not start a save offer, and hides on lock. The fixture simulates the Chrome popup opening call and tests the extension UI that renders inside it.
- The unchecked items retain broader verification cases for release qualification, including the remaining session-loss and retry cases and hosted evidence.
