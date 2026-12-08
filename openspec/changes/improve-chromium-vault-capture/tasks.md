## 1. Toolbar and vault state

- [x] 1.1 Add the Chromium popup and its accessible signed-out, locked, and unlocked states. Verify that keyboard users can reach each available action and identify lock state without relying on color.
- [x] 1.2 Connect **Sign in**, **Unlock**, **Lock**, and **Open vault** to the standalone service. Verify provider sign-in returns to a clear next action and that a confirmed unlock persists after closing and reopening the popup until a normal vault lock condition.
- [x] 1.3 Verify visible state on manual lock, inactivity, sign-out, session expiry, extension restart, browser sleep, and lost communication. Confirm no stale unlocked indicator or pending confirmation survives those transitions.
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

## 5. Redesigned toolbar popup acceptance

- [x] 5.1 Open and reopen the actual Chrome toolbar popup at default zoom with sufficient window space. Measure the content viewport at 480 CSS pixels in the signed-out, locked, and unlocked states. Verify the two panes and actions fit without horizontal scrolling. A popup rendered as a normal tab does not satisfy the width check.
- [x] 5.2 Seed multiple active logins on an approved test site and a similarly named login on a different origin or port. Search separately by title and username, select a result with keyboard and pointer, and verify the details, no-match state, and exact-origin scope. Verify that explicit **Autofill** fills the selected login's expected fields without submitting the form or triggering a save offer.
- [x] 5.3 In the hosted QA vault with the unpacked draft extension, enter a disposable login on an approved test site and open the toolbar popup. Verify the site and account appear without an extra review click and the vault stays unchanged until confirmation. Verify that one **Save login** creates exactly one item and one **Update login** creates exactly one revision of the selected item. Verify that dismissal, form replacement, and a lock before confirmation leave vault records unchanged.

## Redesigned popup evidence

- **5.1 passed in Chrome for Testing 159.0.8154.6.** The native toolbar popup opened and reopened at a measured 480 CSS pixels in signed-out, locked, and unlocked states. The unlocked picker rendered both panes. The document scroll width matched the viewport for all six measurements.
- **5.2 passed against the QA candidate in a disposable Chromium fixture.** The exact QA popup assets and vault bridge were exercised with synthetic records and loopback origins. Search matched titles and usernames, excluded the sibling port's similarly named login, and hid Autofill with no matches. Keyboard and pointer selection showed the corresponding details. Explicit Autofill populated the expected fields without submitting the form or opening save review.
- **5.3 passed in the disposable fixture and in hosted standalone QA with unpacked Chromium extension 0.1.2.** The native toolbar popup showed the approved site and account before confirmation with no vault write. One Save created one login, and one Update advanced the same login to revision 2. Cancel, form replacement, and Lock left the hosted item list and revision history unchanged with zero attempted writes. Autofill matched the revision 2 username and password in both blank fields without submitting the form. [Hosted QA results](https://github.com/opensoft/openPass-spec/pull/54#issuecomment-7457310759).

## Hosted toolbar session evidence

Hosted QA used Chrome for Testing 159.0.8154.6 with unpacked Chromium extension 0.1.2 and the standalone vault.

- **Task 1.2 passed.** The native popup showed Signed out and opened the hosted Opensoft provider with **Sign in**. Provider sign-in returned to **Unlock your vault**. The popup showed Vault locked, and **Unlock** activated the existing vault tab. After the tester unlocked, the native popup and toolbar badge showed the unlocked state on close and reopen. **Open vault** activated the same hosted tab.
- **Manual lock passed.** In the hosted task 5.3 run, **Lock** removed the pending login review and left the vault item list and history unchanged. [Hosted task 5.3 evidence](https://github.com/opensoft/openPass-spec/pull/54#issuecomment-7457310759).
- **Natural inactivity lock passed.** The live hosted vault locked after 299 seconds with no clock changes. The runner opened a login review shortly before the lock. The native popup showed Vault locked after the deadline, the unlocked toolbar badge and pending review were absent, and the runner recorded zero attempted vault item writes.
- **Real hosted sign-out passed.** With an update review pending, sign-out returned HTTP 200 and the subsequent hosted session read returned HTTP 401. The native popup reopened signed out with neither the unlocked badge nor the pending review.
- **Extension worker restart passed.** The original Manifest V3 worker exited while an update review was pending. The stale review disappeared. On reopening, the popup showed unlocked only after a fresh vault response, with no pending review.
- **Lost vault communication passed.** Closing the live hosted vault tab disconnected the bridge while a review was pending. The popup reopened with neither the unlocked badge nor the pending review.
- **Client session expiry passed in hosted QA with a simulated deadline.** The runner substituted an earlier expiry in one live session response and advanced only the hosted vault page clock. The vault showed its session-ended message, and the native popup showed Signed out with neither the unlocked badge nor the pending review. There were zero attempted vault item writes. The live backend session still returned HTTP 200.
- **Simulated browser sleep and resume passed in hosted QA.** With an update review pending, the runner paused the hosted vault page timers, verified the heartbeat stopped, and advanced the page wall clock by 305 seconds. When timers resumed, the native popup showed Vault locked with neither the unlocked badge nor the pending review. The runner recorded zero attempted vault item writes. The simulation used the isolated browser page clock.
- The sign-out, worker-restart, and bridge-loss runs observed zero attempted vault item writes.

## Hosted manual form expiry evidence

- **Task 1.4 partially passed.** Chrome for Testing 159.0.8154.6 with the unpacked draft extension 0.1.2 opened the hosted vault from **Open form tools in vault**. The runner delayed that browser handoff until after the extension's real two-minute deadline. The hosted vault cleared the expired request and showed its normal unlock screen. It did not explain that the request had expired or tell the tester how to restart.
- **Same-page restart passed.** The runner returned to the original populated login page and chose **Open form tools in vault** again. The hosted vault accepted a fresh request bound to the same tab, document, and origin. The test form was never submitted and the runner observed zero attempted vault writes.
- Leave task 1.4 open until hosted QA serves a build with the expired-request notice and restart instructions. The [pinned vault code](https://github.com/opensoft/openPass-code/blob/e3fe6be1eed43e87511a96099a3821c9f35a9e63/src/human-vault/web/vault.mjs#L1693) contains both. The hosted vault JavaScript tested here did not.

## Local implementation evidence

- The Chromium accessibility run exercised keyboard access, the unlocked toolbar badge, exact-port site approval and withdrawal, new login save, same-origin versioned update, form replacement rejection, manual fill, and locking from the popup. The fixture used a standalone account and verified that test credentials stayed out of extension storage.
- The headed loopback demo loaded the unpacked extension with the toolbar popup and confirmed the unlocked badge after the disposable vault was unlocked.
- The inline picker browser fixture verified the control sits outside the password field, selects from matching logins, fills the selected account, does not start a save offer, and hides on lock. The fixture simulates the Chrome popup opening call and tests the extension UI that renders inside it.
- The unchecked items retain broader verification cases for release qualification, including the remaining session-loss and retry cases and hosted evidence.
