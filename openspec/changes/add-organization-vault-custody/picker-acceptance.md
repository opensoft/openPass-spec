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
the combined candidate. Task 4.1 still needs physical Android checks. The Android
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
cover the merged implementation. Signed Android and TalkBack remain open.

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
include both destination switches. Signed Android and TalkBack still need
the physical checks below.

### Physical Android handoff

Use the isolated candidate and a disposable account with synthetic records.
Confirm the intended primary Android profile before sign-in and after the
browser returns. Leave any cloned copy and existing vault data untouched.
Repeat with openWallet absent and with its lookup unreachable.

1. Open My vaults. Check the Personal, Family and company groupings. With
   TalkBack, check the selected name and lock status, including the empty
   organization. Confirm that opening the list alone preserves Personal.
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
