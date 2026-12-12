## 1. Toolbar and vault state

- [x] 1.1 Add the Chromium popup and its accessible signed-out, locked, and unlocked states. Verify that keyboard users can reach each available action and identify lock state without relying on color.
- [x] 1.2 Connect **Sign in**, **Unlock**, **Lock**, and **Open vault** to the standalone service. Verify provider sign-in returns to a clear next action and that a confirmed unlock persists after closing and reopening the popup until a normal vault lock condition.
- [x] 1.3 Verify visible state on manual lock, inactivity, sign-out, session expiry, extension restart, browser sleep, and lost communication. Confirm no stale unlocked indicator or pending confirmation survives those transitions.
- [x] 1.4 Keep the manual form action reachable from the popup. Reproduce a login that outlasts the original request and verify the extension explains expiry and lets the user restart from the current eligible page.

## 2. Site approval and login review

- [x] 2.1 Add approval and withdrawal for individual HTTPS origins. Verify the user must opt in and that a different host, scheme, or port and embedded frames cannot use that approval.
- [x] 2.2 Offer a non-blocking review action for supported top-level login forms after user input while the vault is unlocked. Verify the offer carries no credential values and that unsupported forms, locked sessions, and unapproved sites produce no capture.
- [x] 2.3 Revalidate the form and vault state at review and confirmation. Verify cancellation, navigation, form replacement, permission withdrawal, and revoked or expired sessions end the pending action without a write.

## 3. Save, update, and qualification

- [x] 3.1 Connect explicit **Save login** and **Update login** to the existing encrypted vault writes. Verify one new record on save, a single versioned update on the selected same-origin item, and safe refusal of stale revisions, mismatches, and repeated confirmations.
- [x] 3.2 Run Chromium acceptance with disposable credentials on approved and unapproved sites. Verify save, update, subsequent origin-bound fill, no plaintext in extension storage or logs, and a complete password workflow with openWallet absent.
- [x] 3.3 Retain browser fixture and hosted check evidence. Update the V09 checklist with the supported scope and remaining platform gaps after acceptance passes. Verify the update makes no new passkey-custody claim.


## 4. Field-side saved login picker

- [x] 4.1 Show an accessible key control outside the password field. Verify that it appears on the approved fixture while unlocked and disappears after lock.
- [x] 4.2 Verify that opening the picker presents only same-origin logins, fills the selected login, and leaves save or update review closed after an extension-initiated fill.
- [x] 4.3 Exercise the native browser popup invocation and toolbar fallback across supported Chrome versions. Extend the fixture coverage for invalidation during fill after navigation, a form change, permission withdrawal, or a stale item revision.

## 5. Redesigned toolbar popup acceptance

- [x] 5.1 Open and reopen the actual Chrome toolbar popup at default zoom with sufficient window space. Measure the content viewport at 480 CSS pixels in the signed-out, locked, and unlocked states. Verify the two panes and actions fit without horizontal scrolling. A popup rendered as a normal tab does not satisfy the width check.
- [x] 5.2 Seed multiple active logins on an approved test site and a similarly named login on a different origin or port. Search separately by title and username, select a result with keyboard and pointer, and verify the details, no-match state, and exact-origin scope. Verify that explicit **Autofill** fills the selected login's expected fields without submitting the form or triggering a save offer.
- [x] 5.3 In the hosted QA vault with the unpacked draft extension, enter a disposable login on an approved test site and open the toolbar popup. Verify the site and account appear without an extra review click and the vault stays unchanged until confirmation. Verify that one **Save login** creates exactly one item and one **Update login** creates exactly one revision of the selected item. Verify that dismissal, form replacement, and a lock before confirmation leave vault records unchanged.

## Redesigned popup evidence

- **5.1 passed in Chrome for Testing 159.0.8154.6.** The native toolbar popup opened and reopened at a measured 480 CSS pixels in signed-out, locked, and unlocked states. The unlocked picker rendered both panes. The document scroll width matched the viewport for all six measurements.
- **5.2 passed against the QA candidate in a disposable Chromium fixture.** The exact QA popup assets and vault bridge were exercised with synthetic records and loopback origins. Search matched titles and usernames, excluded the sibling port's similarly named login, and hid Autofill with no matches. Keyboard and pointer selection showed the corresponding details. Explicit Autofill populated the expected fields without submitting the form or opening save review.
- **5.3 passed in the disposable fixture and in hosted standalone QA with unpacked Chromium extension 0.1.2.** The native toolbar popup showed the approved site and account before confirmation with no vault write. One Save created one login, and one Update advanced the same login to revision 2. Cancel, form replacement, and Lock left the hosted item list and revision history unchanged with zero attempted writes. Autofill matched the revision 2 username and password in both blank fields without submitting the form. [Hosted QA results](https://github.com/opensoft/openPass-spec/pull/54#issuecomment-7457310759).

### Repository source qualification

The repository candidate at `14e8846a15ce7eee1cbc54a3e59ecc13461f7ccb` integrates the QA popup assets in `extensions/chromium`. Hosted Ubuntu measured the real native popup at 480 CSS pixels with no horizontal overflow in current Chromium and in the Chrome 120 fallback fixture. The native field control and toolbar fallback filled the current revision after confirmation. Navigation, form replacement, a stale revision, and withdrawal of approval prevented fill.

The standalone vault and popup document fixture searched separately by title and account, selected results by keyboard and pointer, and checked the selected details and no-match state. It counted zero writes when displaying or closing a save confirmation, one write for Save, and one additional write for Update of the same item. Lock and form replacement added zero writes. The original attended QA evidence above covers the separate unpacked QA build. [Code PR](https://github.com/opensoft/openPass-code/pull/102) · [Hosted repository checks](https://github.com/opensoft/openPass-code/actions/runs/48299753835/job/148288582469)

### Cross-browser source qualification

The isolated combined candidate `e354fa074da5f0e2c786e845647ce10903ef5479` joined the recovered popup source with the Edge and Brave test fixtures. The hosted Brave 1.100.62 job verified the 480 CSS pixel native popup, direct save and update confirmations with both pointer and keyboard input, zero writes on dismissal and cancellation, and revision 2 autofill without form submission. Its standalone vault suite also passed. The fixture pre-granted loopback browser access and required exact-origin approval in openPass. [Hosted Brave job](https://github.com/opensoft/openPass-code/actions/runs/48302630360/job/148298671721)

The Edge run on `e99653671557ddc20e77b732ce9688862c55b79b` passed native width, capture, autofill, and permission checks. NVDA announced the search field, Autofill, Save and Update confirmations and results, and Edge's Allow and Deny choices. The screen-reader permission scenario stopped when Edge closed the popup before withdrawal could be verified. Those combined runs exposed intermittent popup timing during capture and autofill. [Edge functional and announcement evidence](https://github.com/opensoft/openPass-code/actions/runs/48302090828/job/148296801157) · [Combined repeat](https://github.com/opensoft/openPass-code/actions/runs/48303928697)

The follow-up candidate `aa01c8ccbecf9ff6883e4a97edddcbe330f57253` passed all four hosted jobs with a disposable standalone vault. In Brave, the keyboard and pointer flows each saved once, updated the same login once, and autofilled revision 2 without submitting the form. The keyboard fixture recovered after a deliberately dropped capture signal. The pointer fixture recovered when the exact approved origin returned after a transient missing tab URL. [Brave job](https://github.com/opensoft/openPass-code/actions/runs/48327829504/job/148387699876)

In Edge, the native popup closed during a vault-state outage. Reopening while replies were still withheld showed Signed out, with no fill action and a cleared toolbar badge. A fresh vault response restored the unlocked state. NVDA announced Search, Autofill, Save and Update confirmations and results, and the browser-owned Allow and Deny choices. Denial left approvals absent, granting permission exposed Autofill on the approved origin only, and withdrawal removed browser access. [Installed Edge and NVDA job](https://github.com/opensoft/openPass-code/actions/runs/48327829504/job/148387700144)

The complete Chromium extension source in code PR #102 at `df02a5413f2775086df326f8e6c02e07506fb71e` matches the qualified candidate. The combined run also passed current Chromium, Chrome 120, and Windows desktop. [Canonical source PR](https://github.com/opensoft/openPass-code/pull/102) · [Combined hosted run](https://github.com/opensoft/openPass-code/actions/runs/48327829504)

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

- **Task 1.4 passed on the deployed expiry-notice build.** Hosted QA ran image digest `sha256:1f14cd742d53b6c66b73547c218f3201c0bf406d67ef99265d12fa6b57bf0460` from ACR run `cf5y`. Readiness passed and both served web assets matched the build.
- **Expiry notice passed.** Chrome for Testing used the unpacked draft extension 0.1.2 and the standalone QA vault. The runner delayed the vault page until the manual form request crossed its real two-minute deadline. The vault cleared the expired request and explained that the user could return to the login page, open the popup, and choose **Open form tools in vault**.
- **Same-page restart passed.** The runner returned to the original populated login page and chose **Open form tools in vault** again. The hosted vault accepted a new request for the same tab, document, and origin. The test recorded zero form submissions and zero attempted vault writes.

## Hosted confirmation invalidation evidence

- **Same-origin navigation passed.** With an update confirmation open, the runner navigated to a different login document on the approved synthetic origin. Reopening the native popup showed no pending confirmation. The hosted item list and revision history matched the baseline.
- **Site approval withdrawal passed.** The runner turned off **Save prompts** with another update confirmation open. OpenPass removed the exact-origin approval, Chrome removed access to the disposable host, and the confirmation disappeared and stayed absent when the popup reopened.
- Both cases used the unpacked Chromium extension 0.1.2 and the hosted standalone QA vault. The existing test login stayed at revision 2. The runner compared the hosted item list and item history after each case and recorded zero attempted vault item writes and zero form submissions.
- Earlier hosted runs verified Cancel and form replacement, plus real sign-out and client session expiry using a simulated deadline. Each cleared the pending confirmation with zero attempted vault item writes. [Hosted cancellation and form replacement](https://github.com/opensoft/openPass-spec/pull/54#issuecomment-7457310759) · [Hosted session-loss evidence](https://github.com/opensoft/openPass-spec/pull/61).

## Hosted versioned confirmation evidence

- **Task 3.1 passed in the hosted standalone QA vault with unpacked Chromium extension 0.1.2.** The previous hosted run verified that one **Save login** created one item and one **Update login** advanced the selected same-origin item to revision 2. [Hosted task 5.3 evidence](https://github.com/opensoft/openPass-spec/pull/54#issuecomment-7457310759).
- **Stale revision passed.** The runner substituted the fixture’s genuine encrypted revision 1 in one browser response when the popup opened its update review. At confirmation, the vault client read the current hosted revision 2, refused the update, and sent zero item write requests.
- **Account mismatch passed.** With a review open for the original synthetic username, the runner changed only the username on the login form. The popup refused the confirmation and sent zero item write requests.
- **Repeated confirmation passed.** The runner activated **Update login** twice in quick succession. It intercepted the first valid request in the browser, delayed the response, and returned a simulated success. The repeat generated zero additional item write requests. The initial request was never forwarded to the hosted vault.
- After each case, the hosted encrypted item list and fixture history matched the baseline. The fixture remained at revision 2 with revisions 1 and 2, the form submitted zero times, and the runner removed the exact-site QA approval after the checks.

## Native Chromium autofill evidence

- **Native popup and toolbar fallback passed on Windows.** The standalone loopback fixture ran unpacked openPass extension 0.1.1 on headed Chrome for Testing 158.0.8127.107 and Chromium 159.0.8154.6. Clicking the field-side key opened a real Chrome toolbar popup and autofill used the revision 2 login. With programmatic opening made to reject, the popup stayed closed until invoked through the Chrome action. **Choose a saved login** then filled the same revision.
- **Navigation and form replacement blocked autofill.** Same-origin navigation invalidated the old selection. A new document required a new picker. Replacing the eligible form after opening the picker caused confirmation to fail and left the replacement fields blank.
- **Permission withdrawal and stale revision blocked autofill.** Turning off the disposable exact-origin approval cleared the open picker and kept **Autofill** unavailable after reopening the popup. The fixture used a loopback-only Chrome host grant and verified withdrawal of the app's exact-origin approval. A separate case supplied the genuine encrypted revision 1 only to the picker, then verified that confirmation read live revision 2 and left both fields blank.
- The failure cases produced zero input events, form submissions, and vault write attempts. The fixture uses a disposable local vault with no openWallet dependency. [Browser regression fixture](https://github.com/opensoft/openPass-code/pull/58).
- **Hosted Linux native-popup qualification passed with vault bridge recovery.** The initial Xvfb run lost the extension vault connection while the page remained unlocked. The worker had cleared its cached vault state after a timeout and then skipped the still-connected port on later checks. The regression fixture suppresses state replies from a disposable vault and checks that the popup clears its unlocked indicator. After replies resume, it requires a fresh response before the popup displays unlocked again. The full native popup, fallback, and autofill invalidation fixture passed on hosted Linux Chromium 159 and on Windows Chrome for Testing 158 and Chromium 159. [Bridge recovery PR](https://github.com/opensoft/openPass-code/pull/60) · [Hosted Linux run](https://github.com/opensoft/openPass-code/actions/runs/48074202840/job/147504724883).
- **Chrome 120 passed on hosted Linux.** Chrome for Testing 120.0.6099.109 opened the genuine native picker from the field-side control and filled revision 2 after explicit Autofill. The fixture then forced the programmatic popup call to reject, observed the toolbar fallback message with the popup closed, and invoked the native toolbar action with a fixture-only keyboard shortcut. The fallback filled the same revision. Vault bridge recovery and the navigation, form replacement, approval withdrawal, and stale-revision refusal cases passed on the same build. [Chrome 120 fixture](https://github.com/opensoft/openPass-code/pull/61) · [Hosted Linux check](https://github.com/opensoft/openPass-code/actions/runs/48076991599/job/147514499379).

- **A same-document route change during the final vault read blocked autofill.** The browser kept the original login form and action, changed its history URL after confirmation started the final read, and released the current vault response. The native popup refused the fill. Both fields stayed blank, with zero input events, form submissions, or vault writes. [Regression fixture](https://github.com/opensoft/openPass-code/pull/73) · [Hosted Chromium and Chrome 120 checks](https://github.com/opensoft/openPass-code/actions/runs/48111340081/job/147636886869).

## Local implementation evidence

- The Chromium accessibility run exercised keyboard access, the unlocked toolbar badge, exact-port site approval and withdrawal, new login save, same-origin versioned update, form replacement rejection, manual fill, and locking from the popup. The fixture used a standalone account and verified that test credentials stayed out of extension storage.
- The headed loopback demo loaded the unpacked extension with the toolbar popup and confirmed the unlocked badge after the disposable vault was unlocked.
- The inline picker browser fixture verified the control sits outside the password field, selects from matching logins, fills the selected account, does not start a save offer, and hides on lock. The fixture simulates the Chrome popup opening call and tests the extension UI that renders inside it.
