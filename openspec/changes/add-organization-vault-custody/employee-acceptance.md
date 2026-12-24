# Employee custody and Chromium acceptance

December 22, 2026 UTC · Disposable local services and browser profiles

## Candidate and handoff

This work follows [Spec Kit 003](https://github.com/opensoft/openPass-spec/tree/5900a6db99910ae534994143b3c63cd13ecddda4/specs/003-employee-custody)
and its [scenario map](https://github.com/opensoft/openPass-spec/blob/5900a6db99910ae534994143b3c63cd13ecddda4/specs/003-employee-custody/quickstart.md#scenario-map).
The handoff is in draft spec PR #105. The new Chromium tests extend its web coverage.
The local implementation combines the Employee and Personal toolbar dependencies from
[code PR #125](https://github.com/opensoft/openPass-code/commit/26e5618bd901eaa30dd41835127ef4ddd949103c)
with the current account, Family and organization picker changes. It adds a company
toolbar bridge, audited search summaries and a recipient check at confirmation.
The public candidate by itself does not contain those additions.

The combined `src/` and `extensions/` digest was
`503b2fd8f71896052818bb846a04119b3dcaef791aed5d53aa789cce2e7a694d`
using the [sorted path and content procedure](picker-acceptance.md#candidate).
No hosted checks, deployment, release or assembly pins are claimed for that digest.
The disposable issuer, service, profiles, test forms, keys and databases were
separate from both existing QA installations.

## Scenario ownership

Rows follow the scenario order in each delta. The owning client or service
is responsible for rerunning these cases on a release candidate.

| Organization scenario | Owner | Acceptance case |
| --- | --- | --- |
| 1. Several memberships | Directory service | Discover active organizations, exclude pending and suspended accounts and keep the selected vault locked. |
| 2. Domain matches | Identity service | Keep unrelated same-email and provider identities separate. A matching domain grants no membership. |
| 3. Private data | Personal vault | Refuse organizer and company access to Personal items and recovery. |
| 4. Household sharing | Family service | Enforce group eligibility, explicit grants and the reviewed audience in [Family tests](family-acceptance.md). |
| 5. Departure or sponsorship | Family service | Remove Family access on departure and preserve independent Personal access and ownership. |
| 6. Unshared work login | Employee service | Record the creator and custodian under one company and deny every other ordinary reader. |
| 7. Recovery unavailable | Company key service | Refuse the next revision when its recovery protection is unavailable. |
| 8. Two groups | Employee service | Update once through an editor grant, withdraw it and prove the remaining viewer cannot write. |
| 9. Transfer | Custody service | Preview an employee or group, reject a changed audience and keep the original encrypted history. |
| 10. Recovery after departure | Company recovery | Reopen both retained revisions and attachment data with an independent Super Admin. |
| 11. Authority lost | Company recovery | Deny missing, expired or withdrawn authority and stop on unavailable audit. |
| 12. Review before deletion | Directory and custody services | Deny the departing account before transfer and queue work including a group losing its last member. |
| 13. Interrupted reassignment | Custody service | Fail the second audit write, retry both items, retire the account and inspect ownership, history and receipts. |
| 14. Choose a vault | Web, desktop and Android | Test lock state, grouping and selection in the [picker matrix](picker-acceptance.md#picker-coverage). The [hosted Windows launcher](picker-acceptance.md#hosted-windows-launcher) passed. See [signed Android results](picker-acceptance.md#samsung-employee-switching-and-cancellation) and [outage results](picker-acceptance.md#samsung-cancellation-with-openwallet-unreachable). |
| 15. Destination review | Picker and toolbar | Show ownership and recipients. Cancel stale actions on a change and require fresh confirmation. |
| 16. Personal transfer | Personal and Employee services | Deny company recovery and transfer previews against a Personal ID. |
| 17. Independent services | Vault storage | Compare each store with its own snapshot after [two-store rollback](picker-acceptance.md#two-store-rollback). |

| Chromium scenario | Owner | Acceptance case |
| --- | --- | --- |
| 1. Single confirmation | Popup and write service | Confirm one new login and one change. Check the stored revision count and reject repeated requests. |
| 2. Cancel or lose form | Extension worker | Discard an unconfirmed review and invalidate on lock, navigation, form changes and site access loss. |
| 3. Company login | Popup and Employee service | Inspect the owner and recovery notice, eligible update list and audience version before a write. |
| 4. Switch or withdraw | Worker and vault page | Discard pending returns, reviews, search results and fill choices. Verify empty fields and unchanged histories. |
| 5. Same site in two companies | Native popup and inline picker | Select one matching login per company. Check the exact updated password in the form after confirmation only. |

## Service and recovery

The service tests live in `tests/acceptance/employee-custody.test.ts`.
The web client cases live in `tests/browser/employee-custody.mjs`.

- An unshared item had one employee creator and initial custodian. Other
  employees and routine administrators could not read it. The authorized
  Super Admin had to use the separate, reason-bound recovery action.
  A different company could not recover it. Attempts to recover a Personal
  ID, read the owner's Personal endpoint or preview its transfer failed.
- Removing the company key blocked a write and recovery. The existing
  revision remained. Each new revision used a separate data key. The
  retained key ring opened old and new revisions against their original
  company, item and revision bindings. Recovery of both fixture stores
  worked without an employee session or device.
- The same item appeared through two grants. Removing the editor grant
  retained read access through the viewer grant. Edits and sharing were
  refused. Removing that grant ended access. Employee locked offline.
  A separate Chromium test exercised Personal opt-in expiry at 24 hours
  on a timer and on resume, and denied renewal on directory suspension.
- Missing reasons, expired proof, a removed privileged role, another
  company and a failed audit insert all prevented privileged operations.
  Recovery returned the original file bytes. The transfer preview and
  confirmation path showed no password. The user and group transfers
  preserved eligible grants and revision history. A changed group
  invalidated the preview.
- Removing a company member revoked access before reassignment. Unrelated
  company and Personal access survived. The last eligible group member's
  departure left work queued. A fresh key protected the next revision.
- The interrupted batch case committed one transfer and forced an audit
  failure on the second. The second remained queued at its original
  generation. Retrying both requests left one success per operation and
  zero item-key releases during transfer. After the service restarted
  without the departed account, the recipient opened both items. The
  original creator, rotation flags, attachments and history survived.
  The audit contained none of the tested credential, file or proof values.

## Native Chromium toolbar

Chromium 159.0.8154.6 ran the unpacked extension in a disposable headed
profile under Xvfb. The fixture attached to the native action popup and
checked a 480 CSS pixel viewport. The two organization tests used the same
origin and login name in Personal and two companies. They used separate
synthetic passwords and compared the resulting values inside the test.

1. The first company received revisions 1 and 2 of the same item. A
   pending update was abandoned through **Vaults**. The second company
   received revision 1 in its own scope. No Personal write was attempted.
2. Each search found only its intended item ID. Filtering for a missing
   item produced zero results. Search offered no fill action. The inline
   suggestion in one company and toolbar choice in the other left both
   fields untouched until explicit confirmation. The fields then matched
   the respective company password, including revision 2. The site never
   submitted.
3. A company change discarded the pending picker and return. Revoking the
   company cleared an open search and invalidated a pending return, update
   and fill in separate runs. The final revision sequence stayed 1, 2, 1.
4. Each run released an item key three times, once for the update and once
   per confirmed fill. Search and suggestions requested audited summaries.
   The metadata test checked an exact allowlist of title, username and
   HTTPS origin, including a non-default port. No private URL path, key,
   password or attachment was returned. Denying the summary audit failed
   the request.
5. Separate service checks rejected stale audiences with identical
   headcounts, prior unlock handles, viewer writes and repeated requests.
   A valid update preserved the original attachment.

The five Personal native cases also passed. They cover the toolbar fallback,
navigation, a changed form, stale revisions, exact-origin permission loss
and recovery with openWallet absent or unreachable. Passkey custody remains
with openWallet.

## Reproduction

Use Node 24 with dependencies and the project Playwright Chromium installed.
Run from the code leg with disposable test ports available.

```sh
npm run typecheck
node --test --test-concurrency=3 "tests/**/*.test.ts"
xvfb-run -a node --test tests/browser/standalone-native-autofill.mjs
OPENPASS_TEST_EMPLOYEE_PICKER=1 node --test --test-concurrency=1 \
  --test-name-pattern="Personal toolbar returns|^Employee selection|^Employee picker |^Family grants |^Family picker |^Android directory groups |^chromium vault (home|picker)|family invitations and organizer controls" \
  tests/browser/employee-custody.mjs tests/browser/vault-sign-out.mjs \
  tests/browser/trusted-devices.mjs tests/browser/standalone-accessibility.mjs
node --test --test-name-pattern="enforces the offline window|applies organization policy changes to an open shared vault|clears personal and shared views on expired" \
  tests/browser/standalone-accessibility.mjs
```

The Personal toolbar fixture now waits for **Create personal vault** before
opening the form. Its earlier wait for a hidden submit button timed out.
The sign-in return, search, inline selection and explicit fill assertions
remained in place.

## Local results and limits

Type checking passed. The Node suite passed 166 tests and skipped the optional
SSH integration. All seven native Chromium cases, 17 selected browser and
simulated-device cases, three offline and session checks, two Linux desktop
launcher cases and three Android header tests passed. The desktop cases
used the previously described disposable Linux launcher with openWallet
absent and unreachable.

## Desktop picker follow-up

The Windows fixture previously used an independent Edge profile for the
picker even in launcher mode. The picker now follows the same executable
path as the approving window. Only the recovery window needs a separate
profile. The test verifies that the executable opens a distinct Edge app
window at the expected loopback origin before it can pass.

The strengthened test reviewed a draft in the first company on desktop,
cancelled with the keyboard and returned to locked Family. It also checked
that only the confirmed save in the other company produced an Employee
revision, Family remained at revision 1, Personal was unchanged and there
were no passkey references. The source and extension digest above was
unchanged. Each pair ran with openWallet absent and then unreachable.

| Client | Result | Scope |
| --- | --- | --- |
| Chromium | 2 passed | Browser and simulated phone |
| Linux launcher | 2 passed | Desktop window under Xvfb and simulated phone |
| Windows Edge 159 | 2 passed | Browser profiles and simulated phone in Windows Sandbox |
| Windows executable | 2 blocked | Windows Application Control blocked startup before either picker opened |

The Windows .NET 8 build and unit checks passed. The tested executable
had SHA-256 `b57ec684862dd2e6195f8c70b728cd0f103d088ec84ba86191495d0c6d5349d5`.
The sandbox had external networking disabled. Application Control and
certificate trust were unchanged. The Edge rerun used the explicit
`edge` mode. The [hosted Windows rerun](picker-acceptance.md#hosted-windows-launcher)
checked for a distinct app window in each destination switch case.

The local workflow now selects the two picker cases alongside the four
existing desktop approval, recovery and removal cases on each desktop OS.
The Linux selection passed all six with external networking disabled and
zero skips. The Windows selection excludes the browser-only pattern. The
simulated Android job also enables the Employee picker. Workflow parsing,
test filters, syntax checks and strict OpenSpec validation passed locally.
The [hosted results](picker-acceptance.md#hosted-windows-launcher) cover a later combined commit.

The [keyboard switching rerun](picker-acceptance.md#keyboard-switching-in-two-companies)
also checked Cancel focus and blank fields in both companies with the
Firefox, Chromium and Linux clients. The [Android WebView and desktop
rerun](picker-acceptance.md#android-webview-and-desktop-rerun) covers
the additional Edge keyboard assertions and both simulated mobile
company switches.

## Non-Apple evidence for the pinned assembly

**December 23, 2026 UTC · Tasks 4.1 and 4.4.** [Assembly 665b6ab](https://github.com/opensoft/openPass/commit/665b6ab2d716dd76786cad3b29c8101f39fd073b)
pins [code b00e88f](https://github.com/opensoft/openPass-code/commit/b00e88f8944bc9d5964555586609f8f945b2f1b6)
and [spec 26f7c39](https://github.com/opensoft/openPass-spec/commit/26f7c398bbe184e87643fc0a318e3c40a070dad3).
Both gitlinks and the recomputed tree digests matched the pin manifests.
[Hosted assembly validation](https://github.com/opensoft/openPass/actions/runs/51239360222)
passed. Strict OpenSpec validation passed all six items at the pin.

### Hosted results on the merged code

The [main workflow](https://github.com/opensoft/openPass-code/actions/runs/51238956007)
passed. The picker and desktop switching cases ran with openWallet absent
and again with the lookup service unreachable.

| Client | Verified behavior |
| --- | --- |
| [Chromium](https://github.com/opensoft/openPass-code/actions/runs/51238956007/job/158270423843) | The Family picker hid unconfigured Employee destinations. The Employee picker kept Family and two companies separate. All four cases passed. |
| [Chromium toolbar and Home Screen](https://github.com/opensoft/openPass-code/actions/runs/51238956007/job/158270423500) | The native toolbar blocked stale Employee saves and fills. Both simulated Home Screen cases cleared the pending save when backgrounded. |
| [Firefox](https://github.com/opensoft/openPass-code/actions/runs/51238956007/job/158270423500) and [Edge](https://github.com/opensoft/openPass-code/actions/runs/51238956007/job/158270423777) | Each owner browser passed the four Family and Employee picker cases with a simulated Android client. |
| [Linux](https://github.com/opensoft/openPass-code/actions/runs/51238956007/job/158270423500) and [Windows](https://github.com/opensoft/openPass-code/actions/runs/51238956007/job/158270423176) | Both launchers passed both company switches. The service tests also passed the [two-store rollback](picker-acceptance.md#two-store-rollback). |

### Local Employee browser checks

The hosted run above did not invoke `tests/browser/employee-custody.mjs`.
A local test and workflow change ran that file in Chromium 159 and
Firefox 159 against the pinned implementation. Both browsers used
disposable services, synthetic logins and separate employee, recipient
and Super Admin browser contexts.

- Both transfer and recovery dialogs focused Cancel, described the action
  and passed automated accessibility checks. Escape dismissed each
  dialog without revealing a password or changing custody.
- After one item changed during a two-item review, the recipient received
  the unchanged item at revision 1. The edited item stayed with the original
  employee at revision 2. The audit recorded one transfer and one denial.
- Cancelling recovery added no recovery outcome. Explicit confirmation
  recorded one release for the selected reason. The recovered login and
  attachment matched the synthetic originals. Going offline locked the
  recipient's view. The passkey reference table remained empty.

The two browser cases, 14 Employee and Family service tests, eight picker
cases across the two owner browsers and two simulated Home Screen cases
passed locally without skips. TypeScript checks passed. Reproduce the
new workflow step from the code leg with its locked dependencies and
Playwright browsers installed.

```sh
OPENPASS_TEST_EMPLOYEE_BROWSER=chromium node --test tests/browser/employee-custody.mjs
OPENPASS_TEST_EMPLOYEE_BROWSER=firefox node --test tests/browser/employee-custody.mjs
```

### Hosted Employee browser checks

On December 23, 2026 UTC, both Chromium and Firefox passed the Employee
transfer and recovery scenario at [code 27934ff](https://github.com/opensoft/openPass-code/commit/27934ff6975db48f8e8fd9a9a92bf3d710e5f3c6).
Each of the following jobs ran both browsers in step 14.

- [Pull request run](https://github.com/opensoft/openPass-code/actions/runs/51252253670/job/158314196154#step:14:1)
- [Expanded non-Apple run](https://github.com/opensoft/openPass-code/actions/runs/51252255502/job/158314211072#step:14:1)

All 12 non-Apple jobs passed in the expanded run. The links above identify
the Employee step for [code PR #127](https://github.com/opensoft/openPass-code/pull/127).
The pinned assembly above predates the new workflow step.

### Samsung test baseline

[Assembly 4ce14ad](https://github.com/opensoft/openPass/commit/4ce14ad3bf3092a07eb431f2110e431dbcfb01c0)
pins [code 56ac671](https://github.com/opensoft/openPass-code/commit/56ac67104369e657c86ffb06694b81e1e9fdab86)
and [spec 1f6b35b](https://github.com/opensoft/openPass-spec/commit/1f6b35baf5491447eadb3c13da29aed6fb0da756).
Each gitlink matched its component's main revision at verification.
The local naming, manifest and pin checks passed, including both tree
digests. The tested code tree matched the code pin. All six pinned
OpenSpec items passed strict validation. The [assembly PR validation](https://github.com/opensoft/openPass/actions/runs/51258434849)
ran the lockstep pin check successfully. These pins precede this evidence.

### Employee expiry baseline

On December 24, 2026 (UTC), the local checks used assembly [680eed1](https://github.com/opensoft/openPass/commit/680eed17fd4ab6dbbbffd577140d492f1c5a91e3)
from [openPass #110](https://github.com/opensoft/openPass/pull/110).
Its code pin [7df1e86](https://github.com/opensoft/openPass-code/commit/7df1e86ada7ef7e79da1b321b96728c4f67394b2)
and spec pin [39fde55](https://github.com/opensoft/openPass-spec/commit/39fde55c33da72cbbf0c578384eb1694de3c6976)
matched both gitlinks and the respective main revisions at verification.
Repository naming, manifest, both tree digests and the shape file checks
passed. Strict validation passed for all six pinned OpenSpec items.
These pins include the picker and timeout fix. The
[sign-in restart tests](picker-acceptance.md#employee-sign-in-restart)
and this evidence are follow-up work.

### Remaining qualification

Keep tasks 4.1 and 4.4 open. The [Samsung save isolation check](picker-acceptance.md#samsung-cancellation-with-openwallet-unreachable)
passed. The [picker and timeout investigation](picker-acceptance.md#employee-picker-and-time-limits)
left the original handset tap sequence unresolved. Retest the
[updated picker and timeout](picker-acceptance.md#employee-selection-and-expiry-update)
alongside the [manual TalkBack checks](picker-acceptance.md#employee-talkback-at-final-release)
on RC1. Verify the final assembly pins before archival.
Apple clients remain deferred to a future release. No existing QA vault
or live pilot was used.
