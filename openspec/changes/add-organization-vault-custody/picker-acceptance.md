# Destination and rollback checks

December 22, 2026 UTC · Organization custody tasks 4.1 and 4.3

## Candidate

The local test combined the Family and account-device changes with the
[Employee and Chromium qualification candidate](https://github.com/opensoft/openPass-code/tree/26e5618bd901eaa30dd41835127ef4ddd949103c).
Their common code baseline was `ef0159c71f70205274c3b10a43e5b90304580bdc`.
The runner read both sources and assembled them in disposable memory.
No existing service, device or Git branch was a test target.

The integration kept both directory fields, both service registrations,
both backup table sets and both style blocks. The picker used the local
grouped and dialog views with the Employee destination. Leaving Personal
still clears the previous view. The combined source and extension SHA-256
was `0ab6d6412e319c57e0da13da64aeae53c114faf1354860640e4e4a083aabbc70`.
For each sorted path under `src/` and `extensions/`, the digest input
was its UTF-8 relative path, one zero byte and the binary SHA-256 of
the file. This identifies the local test inputs. No hosted job or release
pin has been attributed to this combination.

## Two-store rollback

The test in `tests/acceptance/employee-custody.test.ts` ran two independent
HTTPS services against one synthetic sign-in. Their Personal vault IDs and
company recovery keys differed. Each store had its own Personal baseline
of two encrypted revisions, wrapping key record and owner binding.

1. Before enabling Employee, the test verified denial of work access and
   installed SQLite triggers to count inserts, updates and deletes on
   the Personal vault, revision and attachment tables.
2. On each service it enabled Employee, reopened both Personal revisions,
   saved two work revisions and removed the employee. The item awaited
   reassignment with rotation required. A transfer preview was left
   uncommitted.
3. It disabled Employee on both services. Previous administrative sessions
   failed. Fresh sign-ins could still open their original Personal data
   and could not unlock work.
4. It re-enabled the services in reverse order. The former employee
   remained denied. A fresh authorized reviewer recovered both work
   revisions from each store. The queue, retained encrypted history
   and original audit prefix matched each store's own baseline.

Both trigger logs were empty. The same Personal keys reopened the same
passwords in both histories. No preview became an automatic transfer.
The seven Employee service cases and the browser recovery and transfer
case passed together. An earlier loopback-only browser run could not
exercise the online-to-offline transition. The unchanged browser test
passed with a network interface available before it went offline.

## Picker coverage

The combined candidate passed 25 checks in three runs. Eight exercised
Employee custody and rollback, 15 covered the web picker, household
sharing and simulated Android, and two used the Linux desktop launcher
under Xvfb. Each new destination flow ran once without openWallet and
once with an enrolled lookup adapter returning an unavailable result.

| Check | Local observation |
|---|---|
| Membership boundary | A company membership without Employee enabled had no selectable Employee entry. Two enabled companies each had a separate, named Employee button. Household access had its own Family heading. |
| Locked destinations | Opening the picker preserved Personal unlock. Selecting another destination cleared the old view. The selected destination was identified by name, selection and lock state. Family required its separate code. Each company required its own explicit unlock. |
| Destination change | A review named the first company, the ordinary audience and the company recovery authority. Cancelling it and switching to the second company left its form and password blank. Only the second company's confirmed save created a work revision. |
| Independent data | The second company had exactly one encrypted revision. The first company was empty on return. The encrypted Personal key and login digests stayed unchanged. The Family login remained at revision 1. |
| Recipient changes | Adding a recipient while the editor was open cleared the old draft with no item PUT. A role change during a delayed encrypted PUT kept the headcount constant but the service returned HTTP 409. The draft locked and the item count and revision stayed unchanged. |
| Accessibility | The tests selected destinations using the keyboard and touch. The grouped home fit 320, 384 and 768 CSS pixels. The automated WCAG checks found no violations in the Personal picker, grouped home, open Family view, locked Employee page or ownership review. This does not establish spoken output on a handset. |
| Wallet boundary | The unreachable adapter received an origin lookup with the supported fields only. No further requests followed the switch. The passkey reference table was empty. No passkey import, storage or transfer was exercised. |

The tests are in `tests/browser/trusted-devices.mjs` under the Family
picker, Family grants, Employee picker and Linux destination switch cases.
The integration cases require `OPENPASS_TEST_EMPLOYEE_PICKER=1` and the
Employee test fixture. The standalone membership-only checks run without it.
See `tests/qualification/android-vault/README.md` in the code candidate
for the commands.

On the standalone worktree, both membership-only picker runs and eight
Firefox 159 regressions passed. Firefox covered the six home and picker
cases, expiry of a suspended session and loss of shared permissions.
It did not run the Employee UI. Type checking and three Android header
tests passed. The Node suite passed 157 tests and skipped the optional
SSH integration.

The [desktop rerun](employee-acceptance.md#desktop-picker-follow-up)
passed in Linux and Windows Edge. Application Control blocked the
Windows executable before it could open the picker.

The [hosted Windows launcher](#hosted-windows-launcher) later passed on
the combined candidate. See [Samsung results](#samsung-employee-switching-and-cancellation) for task 4.1. The Android
bridge and touch viewport did not use a handset or a system prompt.
A [later local build](employee-acceptance.md#native-chromium-toolbar)
exercised the native toolbar in both companies for task 4.2.
Apple tests remain deferred.

### Keyboard switching in two companies

**December 22, 2026 UTC.** The combined working tree based on `64f71ba`
added Employee coverage to the Firefox owner flow. Earlier Firefox
results above apply to the standalone build. The test file
`tests/browser/trusted-devices.mjs` had SHA-256
`718ee2a78e03ff2212050fc6d56f98ffe3e860c39da78e9b393570c1774f8e7b`.
These results apply only to that local candidate.

| Owner client | Passed locally | Coverage |
| --- | --- | --- |
| Firefox 159 | 24 of 24 | 20 device review cases, two Family picker cases and two Employee picker cases |
| Chromium 159 | 6 of 6 | Family grants, Family picker and Employee picker with both wallet conditions |
| Linux desktop under Xvfb | 2 of 2 | Both destination switches with external networking disabled |

The owner used keyboard navigation through each company's locked view,
editor and ownership review. Focus landed on Cancel. Enter dismissed
the review. Switching companies cleared title, username, password and
confirmation text. Switching back to Family required its separate code.
Neither desktop draft created a record. The simulated Android client
cancelled the first company's draft and saved once in the second.
Storage showed a single work revision there, unchanged Personal data,
Family at revision 1 and no passkey references. Both the absent and
unreachable openWallet cases passed with no additional wallet requests
after the configured lookup.

The local Firefox and Edge workflow selections include the picker cases
alongside the existing phone reviews. Both filters parsed and preserved
the review cases. TypeScript and test syntax checks passed. The same
24 cases then passed on Windows Edge 159.0.4402.55, using Chromium
159.0.8154.6 for the phone simulation. This was a local browser run.

### Android WebView and desktop rerun

**December 22, 2026 UTC. Tasks 4.1 and 4.4.** The local candidate used
these SHA-256 digests. The product digest uses the sorted file procedure
under [Candidate](#candidate) above. It identifies a later tree than the
original rollback test.

| Input | Digest |
| --- | --- |
| 159 files under `src/` and `extensions/` | `edc6d709a19fd44954347f067f3f104756353d7e4e8f96ef5142733973a75f5e` |
| `tests/browser/trusted-devices.mjs` | `f16cc0ac743ab71f4ff9eca0af2bfa042052203ee80e39ed70ee3b10abc6d99d` |
| `tests/qualification/android-vault/webview.mjs` | `7f37390a6ced932c28e0f84307d98b0c1a919961b71b3b335892d3570143d948` |

Both `^Android WebView checks the Employee picker ` cases passed with
Android 14 WebView 113.0.5672.136 on a disposable emulator. The
standalone service used a synthetic identity provider, two companies,
a Family and an organization with no selectable vaults. The device
bridge and Auth Tab callbacks were simulated. One run omitted openWallet
and the other returned an unavailable lookup. Each run verified the
grouped home and the named locked company after each selection. Single
touches selected the destinations, opened the editors and confirmed
only the second company's save. Accessibility scans of the grouped
home, locked Employee views and ownership reviews found no violations
under the configured checks.

Storage contained no work revision for the first company and one for
the second. Family stayed at revision 1, the Personal snapshot matched,
and there were no passkey references or extra wallet requests. The
emulator package and reverse mapping were removed after each case.

After adapting the test for WebView, the four browser picker cases passed
again on each of Chromium, Firefox and Edge. Both Linux launcher cases
passed again in a network-isolated container. These are local results.
See the [hosted Windows launcher](#hosted-windows-launcher) for the later
desktop run. The [December 23 assembly results](employee-acceptance.md#non-apple-evidence-for-the-pinned-assembly)
cover the merged implementation. See the [Samsung outage test](#samsung-cancellation-with-openwallet-unreachable) and [deferred TalkBack checks](#employee-talkback-at-final-release).

### Home Screen switching and background lock

**December 22, 2026 UTC. Organization tasks 4.1 and 4.4, password
manager tasks 2.5 and 2.9.** The 159 product files matched the preceding
Android WebView digest. Chromium 159.0.8154.6 used a Pixel 7 touch
profile, simulated standalone display and visibility changes, disposable
HTTPS services and no native device bridge. The tests used Node 24.21.0
and npm 11.19.0. One run had no openWallet adapter and the other had an
unreachable lookup.

| Check | Observed in both cases |
| --- | --- |
| Personal | Opening Vaults preserved the selected unlocked state. The picker showed Personal in Family, a separately locked household vault and exactly two Employee choices with their company ownership notices. Backgrounding closed the picker, locked the vault and cleared the revealed fields. |
| Family | The shared login required a separate code. Backgrounding cleared the open picker, revealed password and unlock input. |
| Company switch | Backgrounding during the first company's confirmation cleared its draft and review. No work revision existed. The second company opened locked with empty fields and required a new review. A single confirmed save created only its revision 1. |
| Return | The named lock control locked Employee. Personal required its passphrase and reopened the unchanged revision 1 login. Passphrase kit setup remained available with no phone-only prompt. Family remained at revision 1, the Personal snapshot matched and there were no passkey references. |

The account picker and first company review fit the touch viewport.
The configured accessibility scans passed for the picker, both locked
Employee screens and both ownership reviews. The simulated outage was
observed when selecting the Personal login, with no extra wallet calls
from the destination changes or company save.

The two new cases passed locally using the Chromium command from the
core workflow. The two existing mobile cases also passed. The Android
Java importer checked the exported bytes at revisions 1 and 3 in each
case. Regressions passed for all 18 simulated phone kit cases and the
four existing Family and Employee picker cases. Actionlint passed.

| Local input | SHA-256 |
| --- | --- |
| `tests/browser/trusted-devices.mjs` | `43e4969b0698a095e371b01382cfc4632ac0e298de3ebd573a33a21dd61a8775` |
| `tests/browser/mobile-vault.mjs` | `14193a3344b9ec6d2f12882ee995b1680352c8459c390dc61c6b86765406e9ed` |
| `tests/fixtures/mobile-display.mjs` | `e384d6c7c1310220ad721d373f6ad0ca99c3e84dc682e5cc9dd9a3bd64f99e6c` |
| `.github/workflows/test.yml` | `c609b655bd78b23c81dac4f2aacb653cdfe0181090723658a01fc37fbdec347d` |

The run did not install a shortcut, invoke Android authentication or
test TalkBack. See the [physical Android handoff](#physical-android-handoff)
for the remaining handset steps.

### Hosted Windows launcher

**December 22, 2026 UTC. Tasks 4.1 and 4.4.** On
[code `90a9a5e`](https://github.com/opensoft/openPass-code/commit/90a9a5e9c2c62cc89f667312d5f30408a988d358),
the [Windows PR job](https://github.com/opensoft/openPass-code/actions/runs/51127586887/job/157889381975)
and [expanded run](https://github.com/opensoft/openPass-code/actions/runs/51127615557/job/157889499745)
each passed six launcher and standalone checks and six approval and picker
checks. The latter group ran recovery, targeted removal and switching
companies with openWallet absent and again with it unreachable. Each case
opened a separate Edge app window from the published executable at the
pinned loopback origin. The phone bridge was simulated.

This completes the Windows rerun that local Application Control blocked.
The [hosted browser and device results](../expand-openpass-password-manager/parity-checklist.md#hosted-checks-on-90a9a5e)
cover the same commit. The [merged Windows and Linux results](employee-acceptance.md#hosted-results-on-the-merged-code)
include both destination switches. The physical checks and their results
appear below.

### Physical Android handoff

Use the isolated candidate and a disposable account with synthetic records.
Confirm the intended primary Android profile before sign-in and after the
browser returns. Leave any cloned copy and existing vault data untouched.
Repeat with openWallet absent and with its lookup unreachable.

1. Open My vaults. Check Personal, Family, both companies and the empty
   organization. Verify the selected vault and lock state. Confirm that
   opening the list alone preserves Personal.
2. Switch to Family, verify the previous view is cleared and use the
   separate Family unlock. Reopen the test login without editing it.
3. Select the first Employee vault, verify it starts locked and unlock it.
   Check that the review identifies the company, audience and recovery
   authority. Cancel the draft. Switch companies and verify the new form
   has no old password or pending confirmation.
4. Confirm a single synthetic save in the second company. Check the first
   company has no records, the second has one revision, Family remains at
   revision 1 and Personal matches its baseline. Confirm there are no
   passkey references or unexpected wallet requests in the test service.

Record device results separately from the browser and simulated bridge.
Exclude credentials, private identifiers and vault content from evidence.

### Samsung Employee switching and cancellation

**December 23, 2026 UTC. Tasks 4.1 and 4.4.** The signed Android QA app
used a disposable account and a synthetic issuer with openWallet absent.
The tester reported that Lab opened locked after leaving Studio and was
empty after unlock. The service showed one Studio login at revision 1
and no Lab records at that point.

The tester confirmed the first Lab save, then canceled a second new login.
The phone showed Lab unlocked with its ownership notice and no confirmation
dialog. The service showed one Lab login and one Studio login, each at
revision 1. No second Lab record or additional revision appeared. This
checks the combined outcome. There was no separate snapshot between taps.

**Return from Lab to Studio passed after sign-in.** The tester reported
that Studio started locked and showed only the Studio login after unlock.
The handset showed Studio unlocked with its ownership notice. The new
work login form had empty title, website, username and password fields.
No Lab label or pending confirmation was visible. The service still showed
one login per company at revision 1. Employee had locked before
this return check, so it does not establish when the Lab draft cleared.

**Cancel in Studio and switch to Lab passed.** The tester canceled a new
Studio login, switched directly to Lab and saw only the existing Lab login.
The handset showed Lab unlocked with its ownership notice. The title,
website, username and password fields were empty. No Studio label, draft
title or pending confirmation was visible. Before the attempt and on two
subsequent service checks, Studio and Lab each had exactly one login at
revision 1. Neither company gained a login or a revision.

**Lab to locked Family passed.** After the tester selected Family, the
handset showed Family selected, a blank protected unlock-code field and
an enabled **Unlock shared vault** button. No company label, work login
or Employee editor was visible. The service still showed one login each
in Studio and Lab, both at revision 1.

**Separate Family unlock and read passed.** The tester unlocked Family
with its separate shared vault code, saw only the Family test login and
opened its details without editing. The service showed exactly one Family
login at revision 1 before and after the read. Studio and Lab each kept
one login at revision 1. The handset had returned to the locked Family
screen by the follow-up check. The tester observed the open detail view.

Personal matched its baseline, Family stayed at revision 1 and the service
recorded zero passkey references and zero wallet requests. Both companies
already had records for this check.

### Samsung cancellation with openWallet unreachable

**December 23, 2026 UTC. Tasks 4.1 and 4.4.** On a fresh disposable
store, the browser preflight displayed the unavailable wallet notice
after one simulated failed lookup. Studio and Lab both started empty.

**Cancel passed.** With the Studio confirmation open on the handset,
the service showed zero Employee revisions. The tester tapped Cancel.
Repeated checks showed no records or revisions in either company.
Personal matched its baseline and Family remained at revision 1.
There were zero passkey references and no further wallet requests.

**Destination check.** The tester reported switching to Lab. Repeated handset
checks showed four blank fields and no confirmation dialog, but both
the ownership notice and the new login form named Studio. No save was
confirmed on that screen. The cause of the initial selection mismatch
remains undetermined. A later review named Lab and identified the
audience and recovery authority. Employee locked before confirmation.
Both companies still had zero revisions after the reset.

**Confirm in Lab passed after sign-in.** The tester signed in again and
confirmed the Lab login. The Samsung showed Lab as owner and reported a
successful save at revision 1. Read-only checks of the disposable store
matched the sole current item to its only history entry.

| Destination | Current logins | History entries | Revision |
| --- | ---: | ---: | --- |
| Studio | 0 | 0 | None |
| Lab | 1 | 1 | 1 |

Personal matched its baseline and Family stayed at revision 1. Passkey
references remained at zero. The only wallet request was the simulated
failed lookup during preflight. No additional request occurred during
cancellation, the reset or the successful save.

### Employee picker and time limits

The [verified assembly](employee-acceptance.md#samsung-test-baseline) supplied
the code for these local checks. They used synthetic data and a touch
browser. The original Samsung tap sequence was not recorded.

**Destination.** Both Employee picker tests passed in Chromium with
openWallet absent and unreachable. A separate touch replay canceled a
review before each switch. Studio to Lab at 360 and 320 CSS pixels and
Lab to Studio at 768 and 412 all required an independent unlock. Each
form named the intended company, had four empty fields and showed no
pending review. The replay left both companies empty.

Tapping the business heading left the picker open. Selecting the current
Studio entry closed it without changing companies. Tapping **New work
login** then showed a blank Studio form. This reproduces the observed
screen, but does not establish which control the tester tapped. Selecting
**Employee · lab** did not reproduce a wrong destination. On the next
handset check, observe the selected button, the locked company name and
the review owner in sequence. Stop before confirmation if they differ.

**Time limits.** All nine Employee service tests passed. In a separate
clock-controlled service check, the client requested a list every 20
seconds. Listing and reopening Employee succeeded at second 299 without
extending the deadline. At second 300 both requests returned HTTP 403.
The account session and directory still returned HTTP 200. A new sign-in
restored access. A Chromium clock check advanced an active Lab review
to its deadline. The dialog closed, the vault locked, all four fields
cleared and no Employee revision appeared.

Employee access ends at the earlier of session expiry and five minutes
after the provider's verified authentication time. Interaction restarts
the separate idle timer. It cannot extend Employee authorization. See
[sign-in](https://github.com/opensoft/openPass-code/blob/56ac67104369e657c86ffb06694b81e1e9fdab86/src/human-vault/sign-in.ts#L153),
[Employee access](https://github.com/opensoft/openPass-code/blob/56ac67104369e657c86ffb06694b81e1e9fdab86/src/human-vault/server.ts#L1021)
and [the lock timer](https://github.com/opensoft/openPass-code/blob/56ac67104369e657c86ffb06694b81e1e9fdab86/src/human-vault/web/vault-lock.mjs).
The QA reset was consistent with this deadline.

### Employee selection and expiry update

**December 23, 2026. Candidate for tasks 4.1 and 4.4.** The checks
below used disposable stores with the [tested code](https://github.com/opensoft/openPass-code/commit/949a24d0c9afadb2e0de71b68ed531ef98290049)
in [openPass-code #128](https://github.com/opensoft/openPass-code/pull/128).
The earlier handset observations describe the previous UI.

- On My vaults and in Vaults, the company name and lock state now form
  one Employee button. The selected row says Selected and shows its lock
  state. The editor names the destination above Title.
- All seven Chromium picker checks passed, including switching by tapping
  the company name, keyboard selection, Family isolation and Home Screen
  switching with openWallet absent and unreachable. The Employee custody
  flows also passed in Chromium and Firefox. Type checking passed.
- All ten service tests passed. At 299 seconds, reopening Employee kept
  the original deadline. At 300 seconds, Employee refused access even
  though the account session and directory were available. A new verified
  authentication restored access.
- The simulated phone used the server deadline and an accelerated browser
  clock. The last minute showed a warning at Save and in the review.
  Choosing **Keep working** retained the draft. Expiry closed the review,
  cleared all four fields and returned to locked Employee. Neither company
  received a revision. Personal matched the baseline, Family stayed at
  revision 1 and the passkey table stayed empty.
- A separate 360-pixel touch check followed **Sign in again** and
  **Continue to sign in** to the Android sign-in screen. No automatic
  submission or vault unlock was requested.

**Samsung delivery check.** The existing signed Employee QA app uses
the web UI from a dedicated disposable service. The package matched
the installed QA build. Test sign-in and the directory check passed.
Both companies started empty with openWallet unreachable. From the
Samsung, TLS verification passed for both test endpoints. The Employee
page, Employee controller, picker, home controller and stylesheet all
matched the tested files byte for byte. No APK replacement was needed.

**User testing deferred to RC1.** Run the remaining hands-on checks
together on the first release candidate. On the Samsung, tap the Studio name, unlock
and check the owner and countdown above Title. Switch by tapping the Lab
name. Verify locked Lab, then open a blank Lab editor and check the owner.
Check the final-minute warning and cancel the sign-in choice. Leave an
unconfirmed save open until expiry. Verify cleared fields and no write
before signing in again. Repeat the authorized sign-in flow and check
that the discarded review does not return.

### Employee sign-in restart

**December 24, 2026 (UTC). Local automation for tasks 4.1 and 4.4.**
The [pinned build](employee-acceptance.md#employee-expiry-baseline)
ran with an expanded `tests/browser/trusted-devices.mjs`, a local sign-in
provider and disposable stores. The simulated Android client ran in
Chromium. The service and browser clocks advanced together.

| Starting point | Action | Result after fresh sign-in |
| --- | --- | --- |
| Lab editor with all four fields filled and 25 seconds left | Choose **Continue to sign in** using the simulated Auth Tab return | My vaults showed Personal and Lab locked. Opening Lab required another explicit unlock. |
| Unconfirmed Lab save | Choose **Keep working**, open the review, let it expire, then use **Sign in again** and the browser fallback | Expiry closed the review and cleared the fields. Choosing Lab again showed a locked vault. The old review never returned. |

Both paths ran with openWallet absent and with it unreachable. In each
case the account session was still valid when Employee requested a new
sign-in. The service based the new five-minute deadline on the fresh
authentication. The two Employee unlock requests each followed a tap.
The next editor was blank. There were no save or confirmation requests
and neither company acquired a revision. The Personal key and encrypted
revision matched the baseline, Family remained at revision 1 and no
passkey rows appeared.

To repeat the four restart cases from the code root, run

```sh
OPENPASS_TEST_EMPLOYEE_PICKER=1 node --test \
  --test-name-pattern='^(Android Employee restarts|Employee picker warns)' \
  tests/browser/trusted-devices.mjs
```

All 13 Chromium checks passed, including the four restart cases, six
other picker checks and three account registration and permission checks.
The four restart cases also passed with Firefox and Edge as the owner
browser (four each). All ten Employee service tests, JavaScript syntax
and TypeScript checks passed. These are local results. The physical
Samsung retest and TalkBack checks remain scheduled for RC1.

### Employee TalkBack at final release

On December 23, 2026, the sponsor deferred the remaining manual Employee
TalkBack checks to release testing. Include them in the RC1 user test
alongside the picker and timeout retest. Keep the previous functional
evidence and record actual speech separately.

On a physical handset, use TalkBack to check the selected vault name,
company, lock state and empty organization. Check that the save review
announces ownership, audience and recovery authority. After switching
companies, verify that focus and announcements identify the new destination.
