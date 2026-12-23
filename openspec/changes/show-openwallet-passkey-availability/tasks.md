## 1. Connect the optional lookup

- [ ] 1.1 Consume the released openWallet lookup contract and its conformance fixtures. Verify unsupported versions preserve the standalone vault and existing handoff behavior.
- [x] 1.2 Scope lookup to the selected unlocked login and enabled holder connection. Test that an ordinary vault session without openWallet makes no lookup calls and that personal bindings are excluded from sharing, export, and agent projections.

## 2. Present and manage availability

- [x] 2.1 Render accessible text for current match, confirmed absence, account selection, locked wallet, unavailable wallet, and locally linked but unconfirmed states. Verify keyboard navigation and screen-reader announcements avoid exposing account metadata.
- [x] 2.2 Add check-only account confirmation and separate explicit linking. Verify an unlinked login can show a match after confirmation and that only link approval creates an encrypted opaque reference.
- [x] 2.3 Invalidate stale responses on item or account changes, expiry, wallet events, and vault lock. Test a late response, origin edit, retired reference, and local unlink while the wallet is offline. See [compatibility changes during handoff](#loss-of-wallet-compatibility-during-a-handoff).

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

Hosted Edge and NVDA also verified spoken availability, confirmed absence, wallet lock, linked-but-unavailable, and retired-reference messages in the [Phase 5 Windows evidence](../expand-openpass-password-manager/parity-checklist.md#openwallet-passkey-reference-and-handoff-preview-evidence). The candidate kept the announcement region mounted and cleared it on vault lock. Other screen-reader and live wallet configurations remain in platform qualification.

### Task 2.3 stale and expired responses

The hosted Chromium regression discarded a delayed match after locking the vault,
selecting another login, or going offline. It also cleared an expired match
without requerying and refreshed after reconnect. Editing the saved account or
origin invalidated the old link. A retired reference could no longer continue to
openWallet. During a wallet outage the user unlinked locally and revealed the
saved password without contacting the provider.
[Acceptance fixture](https://github.com/opensoft/openPass-code/pull/63) · [Hosted Chromium run](https://github.com/opensoft/openPass-code/actions/runs/48078722166/job/147520621196)

### Task 3.1 passkey replacement and local unlink

The connected Chromium rehearsal verified refusal of the replaced reference
and explicit approval of the replacement link after account confirmation.
Local unlink kept the wallet credential usable until wallet-side retirement.
[Phase 5 W05 evidence](../expand-openpass-password-manager/parity-checklist.md#openwallet-passkey-retirement-and-replacement-evidence)

### Task 1.1 lookup contract and version compatibility

A local Windows Chromium run against openPass code `91aa75c` used the disposable
Python provider at `dc08004` from the pinned openWallet development assembly.
It confirmed the exact account before linking, retained stale-result and
retirement checks, and omitted the wallet binding and reference from export.
The wallet provider's own lookup and reference tests passed 26 cases.
[openPass revision](https://github.com/opensoft/openPass-code/commit/91aa75c592b0f001cdfbfeae656f73604f718df3) · [openWallet development assembly](https://github.com/opensoft/openWallet/tree/0d2ff4a04ed75deafb96b9f5d84aa132ace30211) · [Provider fixture](https://github.com/opensoft/openWallet-code/blob/dc080049e2e87ec02704b7eb97403987ad049ffa/tests/passkeys/lookup_fixture.py)

Hosted Chromium verified that a future lookup version kept the lookup disabled
and never contacted that provider. The existing preview handoff still succeeded.
When the preview provider went offline, the user could reveal the saved password.
[Compatibility fixture](https://github.com/opensoft/openPass-code/pull/74) · [Hosted Chromium run](https://github.com/opensoft/openPass-code/actions/runs/48113590725/job/147644899490)

Installed Edge on Windows also passed the Phase 5 W03 connected-preview and unsupported-version checks. The exact development provider and results are recorded in the [Phase 5 evidence](../expand-openpass-password-manager/parity-checklist.md#openwallet-passkey-reference-and-handoff-preview-evidence). The upstream change still lists publication of the provider fixtures as open. [Pinned upstream release task](https://github.com/opensoft/openWallet-spec/blob/f32c695d6cbd05c54b4e0de20deb9b58b832483b/openspec/changes/add-openwallet-passkey-lookup/tasks.md)

The `wallet-v1.6` tag resolves to assembly commit
`b0af7c2ce53d63786a08a20aa3602a6f90345606`. The code and spec gitlinks resolve to
`72313daab1f229c049cb90998931564c1904dbbc` and
`1924500354f472a6298c02db44a3ae2b21b8908e`. All eight tagged inventory entries
matched their Git file modes and SHA-256 digests when checked against the raw
blobs. The pinned trees have no lookup or handoff spec, lookup or reference
conformance fixtures, or passkey runtime from the development profile.
[Tagged contract inventory](https://github.com/opensoft/openWallet/blob/b0af7c2ce53d63786a08a20aa3602a6f90345606/contracts/releases/wallet-v1.6.digests.yaml)

The [development assembly](https://github.com/opensoft/openWallet/tree/0d2ff4a04ed75deafb96b9f5d84aa132ace30211)
does pin both contract specs and the provider and fixture files used for
the browser acceptance. The [upstream publication task](https://github.com/opensoft/openWallet-spec/blob/f32c695d6cbd05c54b4e0de20deb9b58b832483b/openspec/changes/add-openwallet-passkey-lookup/tasks.md)
remains open. After publication, resolve the release tag, verify its contract
and fixture digests against the pinned blobs, and run the provider conformance,
connected browser, unsupported-version, and standalone checks against those same
pins. Record the released assembly in tasks 1.1 and
[Phase 5 task 4.1](../expand-openpass-password-manager/tasks.md).

The unpublished [lookup fixture candidate](https://github.com/opensoft/openWallet-spec/pull/24) and [handoff schema and fixture candidate](https://github.com/opensoft/openWallet-spec/pull/25) combine cleanly in the spec leg. OpenPass validated 18 handoff references and 10 bounded outcomes on code `d553f0a5f9bae8731e294193f8d417d39a3ec796`. The development provider at `dc080049e2e87ec02704b7eb97403987ad049ffa` passed 10 handoff authorization cases. The disposable relying party verified the allowed assertion, and substituted account, tenant, holder, client, enrollment, and origin refused use. The handoff schema and both fixture files were verified against their exact Git blobs. The upstream handoff and lookup candidates still need review and an approved assembly release.

#### Checking the capability list before discovery

On December 12, 2026, a local follow-up to [openPass cc8f1f3](https://github.com/opensoft/openPass-code/commit/cc8f1f3c0bb9c4d6d65a45d36180b8a6f2c908f2)
reproduced an incompatible adapter advertising the scalar string
`passkey-lookup.v10`. A substring check treated it as v1 and hid the
existing handoff input in Chromium. The corrected check requires a list of
strings containing the exact `passkey-lookup.v1` capability. An unsupported
list, a scalar, a null value or a list with a non-string entry leaves
lookup disabled. A list containing both an unrelated feature and the
supported capability still works.

Chromium 159.0.8154.6, Edge 159.0.4402.55 and Firefox 159.0 each passed
five local tests. The unsupported version and malformed scalar both kept
the original handoff available and made zero enrollment, lookup or use
calls to the incompatible adapter. The owner could reveal the password and
unlink locally while the preview provider was unavailable. The three other
cases in each browser covered normal lookup and emergency-kit recovery
with no adapter or with an enrolled adapter offline.

The local conformance runners checked the original Git blob bytes from
[lookup #24](https://github.com/opensoft/openWallet-spec/pull/24) and
[handoff #25](https://github.com/opensoft/openWallet-spec/pull/25) at the
revisions recorded below. All 27 lookup, 18 reference and 10 outcome cases
passed, as did a separate no-provider check. An incorrect SHA-256 digest
on each artifact stopped the corresponding runner.

The same three browsers each passed five connected rehearsals using
[development provider 6543c62](https://github.com/opensoft/openWallet-code/commit/6543c62ab0bf87a9ebcea818008fdb7ff88147ac)
with its original expiry. These covered local registration and use, eligible
sync, sharing, provider transfer and recovery. In each case a disposable
relying party verified the assertion, retirement blocked the next handoff
and the user could still unlink locally. All 26 upstream passkey tests passed
against that source. Holder approval was simulated. These Windows runs do
not establish native device support or a release of the contract.

The local candidate also ran both [offline enrollment cases](../expand-openpass-password-manager/parity-checklist.md#offline-reconnect-across-browsers)
alongside the five browser cases above. All 21 checks passed. TypeScript
passed and the Node suite passed 134 tests with Git signing and loopback SSH
skipped on Windows. Task 1.1 still requires the approved release inventory.

The [Brave web tests](../expand-openpass-password-manager/parity-checklist.md#brave-on-windows) also passed both compatibility cases. The [five connected Brave checks](../expand-openpass-password-manager/parity-checklist.md#brave-wallet-lifecycle-on-windows) used the development provider with simulated holder approval. The released assembly requirement remains open.

### Integrated development provider checks

The [openPass candidate](https://github.com/opensoft/openPass-code/tree/f5d2563f9fb51387d8345d038220c058b360aaf1/tests/qualification) verified the three development artifact digests and passed 27 lookup vectors, the no-provider case, 18 reference vectors and 10 handoff outcomes. Two local Chromium checks passed with the [55-second provider patch](https://github.com/opensoft/openWallet-code/pull/16) at `6543c62ab0`. The connected path consumed the provider expiry unchanged. An unsupported lookup version preserved legacy handoff and independent password access.

On December 12, the local candidate based on [25b0dcd](https://github.com/opensoft/openPass-code/commit/25b0dcdce8c747d6f382e0a0730b8afcc8ed32c8) replayed the raw Git blobs from [lookup 348f235](https://github.com/opensoft/openWallet-spec/commit/348f23509cc3864d20951ef9f11b42c7ffea4b4c) and [handoff 10954f0](https://github.com/opensoft/openWallet-spec/commit/10954f0763ab5c5fce0cb9b23f0bf0d241fbbe90). All 27 lookup, 18 reference and 10 outcome vectors passed, as did the no-provider check. Substituting an incorrect digest for each of the three artifacts caused rejection. The [connected browser checks](../expand-openpass-password-manager/parity-checklist.md#december-12-connected-browser-checks) cover the development provider.

Passkeys remain in openWallet. Task 1.1 stays open until a released assembly supplies both contracts and the matching fixture digests, and the same checks pass against those pins.

### Lookup and handoff compatibility at 8174570

On December 14, 2026, the [extracted openPass candidate](../expand-openpass-password-manager/parity-checklist.md#standalone-source-candidate-8174570)
used [code 5f69f7a](https://github.com/opensoft/openPass-code/commit/5f69f7a92ad214128cf9840231eca9af8944918e).
The release check recomputed both openWallet leg tree digests and verified
all eight entries in the [wallet-v1.6 inventory](https://github.com/opensoft/openWallet/blob/b0af7c2ce53d63786a08a20aa3602a6f90345606/contracts/releases/wallet-v1.6.digests.yaml).
That inventory lacks the lookup vectors, handoff schema and handoff vectors.
The checks below used separate development inputs.

The [lookup vectors](https://github.com/opensoft/openWallet-spec/blob/348f23509cc3864d20951ef9f11b42c7ffea4b4c/contracts/openwallet-passkey-lookup/passkey-lookup-v1.fixtures.json)
require exact expiry for the fixed provider clock of 100,000 ms. The
[provider on main](https://github.com/opensoft/openWallet-code/commit/dc080049e2e87ec02704b7eb97403987ad049ffa)
returns a 60-second lifetime. The [provider candidate](https://github.com/opensoft/openWallet-code/commit/6543c62ab0bf87a9ebcea818008fdb7ff88147ac)
allows five seconds for clock differences. Seven responses expired at
155,000 ms while the proposed fixture expected 160,000 ms. Status and
response field checks passed. Opaque handles were checked by format.

| Development inputs | Provider cases matching the fixture | openPass lookup vectors |
| --- | --- | --- |
| Main provider and original fixture | 16 of 16 | 27 of 27 |
| Candidate provider and original fixture | 9 of 16 | 27 of 27 |
| Candidate provider and locally adjusted fixture | 16 of 16 | 28 of 28 |

The openPass column replays fixture responses independently of provider
execution. Both fixture files passed the no-provider check. The unpublished
adjustment changed seven provider expiries and added a consumer-only case
for exactly 60 seconds. SHA-256 of its 15,138 bytes was
`1a80a1fd6da162a0f1c882a1939ca0a574aac3f818095cf4fb50bd4ee18497e4`.
The consumer accepted 60,000 ms and refused 60,001 ms. Its limit did not
change.

Both providers passed all ten authorization cases from the
[handoff candidate](https://github.com/opensoft/openWallet-spec/commit/10954f0763ab5c5fce0cb9b23f0bf0d241fbbe90).
The pinned openPass consumer passed 18 reference and ten outcome cases.
The [browser results](../expand-openpass-password-manager/parity-checklist.md#connected-browser-checks-at-8174570)
cover the 55-second provider with synthetic approval. Before closing task
1.1, align fixture expiry with the provider chosen for release, then rerun
the checks against the approved inventory and assembly pins.

### Tagged inventory and consumer replay on December 15

[openWallet wallet-v1.6](https://github.com/opensoft/openWallet/blob/b0af7c2ce53d63786a08a20aa3602a6f90345606/contracts/releases/wallet-v1.6.digests.yaml)
was the only published wallet tag visible on December 15, 2026. Its
inventory SHA-256 was `1939c8b9ac49f605da36f24f13e6aef4c7d83b1a9603abf245cb13051d0398c9`.
The local checker verified both wallet gitlinks, both tree digests and all
eight inventory entries against their raw Git bytes. It refused the current
openWallet main commit as a substitute for the tag.

The tag omitted the lookup vectors, reference schema and handoff vectors.
The release check reported all three missing inputs and ran neither consumer
check. Task 1.1 and Phase 5 task 4.1 remain open. A future approved release
must include the matching files before both consumers and the provider
authorization cases can be qualified together.

A separate development replay used the code pinned by
[openPass f56a493](https://github.com/opensoft/openPass/commit/f56a49306510eebd1a81e9aaffa9aa195a484388).
The local checkout had the same assembly tree and the same
[code commit](https://github.com/opensoft/openPass-code/commit/f66380e44556fd439c10a4cf1f2dd0f2785af847).
The lookup inputs matched [openWallet-spec #24](https://github.com/opensoft/openWallet-spec/pull/24)
at `348f23509cc3864d20951ef9f11b42c7ffea4b4c`. The handoff inputs matched
[openWallet-spec #25](https://github.com/opensoft/openWallet-spec/pull/25)
at `10954f0763ab5c5fce0cb9b23f0bf0d241fbbe90`. All three Git blob IDs matched
before replay. The consumer passed 27 lookup vectors including unsupported
capability handling, the separate no-provider check, 18 reference vectors
and ten handoff outcomes. Replacing each artifact independently with an
empty object caused the corresponding runner to fail.

These results exercise consumer behavior only. The tagged assembly lacks
the required contract, and the development replay does not establish
provider expiry agreement, live account binding or a release approval.

### Consumer regression on the A03 candidate

On December 15, 2026, the [local A03 candidate](../expand-openpass-password-manager/parity-checklist.md#a03-trusted-device-acceptance) matched the raw lookup input to [openWallet-spec #24](https://github.com/opensoft/openWallet-spec/pull/24) at `348f235` and both handoff inputs to [#25](https://github.com/opensoft/openWallet-spec/pull/25) at `10954f0`. The pinned-input runners accepted all 27 lookup cases, the no-provider case, 18 reference cases and ten handoff outcomes. Changing each expected digest separately caused all three checks to refuse the altered input.

The published `wallet-v1.6` inventory still lacks these three contracts. Tasks 1.1 and Phase 5 4.1 remain open for a released provider, compatible expiry behavior and an approved assembly pin. Passkey storage remains in openWallet.

### Tagged inventory and consumer replay on fe17541

On December 17, 2026, the [openPass assembly checker](https://github.com/opensoft/openPass/blob/0fd26b38aa359a9425f45a292fabd46775eb5ec6/scripts/check_wallet_release.py)
verified both legs of the [wallet-v1.6 tag](https://github.com/opensoft/openWallet/tree/b0af7c2ce53d63786a08a20aa3602a6f90345606)
and all eight [inventory entries](https://github.com/opensoft/openWallet/blob/b0af7c2ce53d63786a08a20aa3602a6f90345606/contracts/releases/wallet-v1.6.digests.yaml).
The inventory omits the lookup fixtures, reference schema and handoff fixtures.
The published openPass code pin matched its tree digest. All eight consumer
inputs matched the local candidate `fe175418edb13c747db4c967b963f679cf048f81` byte for byte.

The separate development replay matched the original Git blobs from
[lookup](https://github.com/opensoft/openWallet-spec/commit/348f23509cc3864d20951ef9f11b42c7ffea4b4c)
and [handoff](https://github.com/opensoft/openWallet-spec/commit/10954f0763ab5c5fce0cb9b23f0bf0d241fbbe90).
All 27 lookup, 18 reference and 10 outcome cases passed, along with the
no-provider check. Replacing each expected digest in turn caused rejection.
[Browser checks](../expand-openpass-password-manager/parity-checklist.md#connected-browser-checks-on-the-locked-verification-candidate)
used a draft provider. Task 1.1 remains open until the released assembly
supplies the contract and conformance fixtures.

### December 18 release inventory and development replay

The [openPass assembly](https://github.com/opensoft/openPass/commit/4dfb164512ff910064b1e206b3c1bf5af9396123)
selected [consumer 5b623b2](https://github.com/opensoft/openPass-code/commit/5b623b2697f8c5dccca409cc67e2a34dcb1d045d).
Both assembly leg digests matched. The [wallet-v1.6 inventory](https://github.com/opensoft/openWallet/blob/b0af7c2ce53d63786a08a20aa3602a6f90345606/contracts/releases/wallet-v1.6.digests.yaml)
matched both wallet pins and all eight raw artifact digests. It still omits
the lookup fixtures, reference schema and handoff fixtures.

All eight consumer files in the local test matched the pinned code. With
Node 24.21.0 the consumer passed 27 lookup vectors, the no-provider check,
18 reference vectors and 10 handoff outcomes. The input bytes matched the
Git blobs from the two development PRs below. The hosted
[standalone browser test](https://github.com/opensoft/openPass-code/actions/runs/50347464764/job/155324119827)
also preserved password access and legacy handoff with an unsupported lookup version.

| Development input | Source | SHA-256 of the raw Git blob contents |
| --- | --- | --- |
| Lookup | [348f235](https://github.com/opensoft/openWallet-spec/blob/348f23509cc3864d20951ef9f11b42c7ffea4b4c/contracts/openwallet-passkey-lookup/passkey-lookup-v1.fixtures.json) | `72bd07fe3ea80e9d2bff02713fdf0c977b8e8fe5fdf687928ddfbabf95a7368f` |
| Reference | [10954f0](https://github.com/opensoft/openWallet-spec/blob/10954f0763ab5c5fce0cb9b23f0bf0d241fbbe90/contracts/openwallet-passkey-handoff/reference-preview-v1.schema.json) | `0782c2d6f4dbf63d1f843ee47abc3aaec913a07ddffb9c2aec24eba4647b16a2` |
| Handoff | [10954f0](https://github.com/opensoft/openWallet-spec/blob/10954f0763ab5c5fce0cb9b23f0bf0d241fbbe90/contracts/openwallet-passkey-handoff/handoff-preview-v1.fixtures.json) | `88a5d2be861139397e1f009a873d4e6a8201772ec82a58e1a1d5b7e6ef056b31` |

Keep task 1.1 open for the released artifacts. openWallet retains all
passkey storage and operations.

### Consumer verification on ef0159c

**December 21, 2026. Task 1.1 remains open.**
[openPass assembly 6fa55df](https://github.com/opensoft/openPass/commit/6fa55dff3a14964be84a4a5218a1768abb25209f)
pins [code ef0159c](https://github.com/opensoft/openPass-code/commit/ef0159c71f70205274c3b10a43e5b90304580bdc).
The local consumer tests verified the Git blob IDs and SHA-256 digests
of the three development inputs above. All 27 lookup cases, the separate
no-provider check, 18 reference cases and 10 handoff outcomes passed.
Each runner rejected a mismatched digest for each of its inputs.

[Chromium](https://github.com/opensoft/openPass-code/actions/runs/50644111779/job/156270727081),
[Firefox](https://github.com/opensoft/openPass-code/actions/runs/50644111779/job/156270727087)
and [Edge](https://github.com/opensoft/openPass-code/actions/runs/50644111779/job/156270726874)
each passed both [fallback cases](https://github.com/opensoft/openPass-code/blob/ef0159c71f70205274c3b10a43e5b90304580bdc/tests/browser/standalone-accessibility.mjs#L3630-L3805).
An unknown lookup version and a malformed capability preserved the
existing handoff. When the handoff provider disconnected, the user
could still reveal the saved password.

The only published openWallet tag was still
[wallet-v1.6](https://github.com/opensoft/openWallet/blob/b0af7c2ce53d63786a08a20aa3602a6f90345606/contracts/releases/wallet-v1.6.digests.yaml).
Its inventory digest matched the December 15 check. None of the eight
paths supplies the lookup vectors, reference schema or handoff vectors.
[Lookup](https://github.com/opensoft/openWallet-spec/pull/24) and
[handoff](https://github.com/opensoft/openWallet-spec/pull/25) remained
open proposals. Repeat the consumer and provider checks when a released
assembly includes all three artifacts. Phase 5 task 4.1 stays open.

### Loss of wallet compatibility during a handoff

**December 22, 2026 UTC. Tasks 1.1, 2.3 and 3.1.** In a disposable
Chromium profile, openPass showed **Passkey in openWallet** after the wallet stopped
advertising the supported version and the handoff returned unavailable. The service had refused the request. The local
UI fix removes the current match, keeps the encrypted link, hides
Continue and returns keyboard focus to Refresh. It makes no change to
passkey storage.

| Local browser | Five wallet lifecycle cases | Nine browser checks |
| --- | --- | --- |
| Chromium 159.0.8154.6 on Linux | 5 passed | 9 passed |
| Firefox 159.0 on Linux | 5 passed | 9 passed |
| Edge 159.0.4402.55 on Windows | 5 passed | 9 passed |

The nine checks per browser exercised migration, onboarding and recovery
with openWallet absent and unreachable, two legacy handoff cases and
connected lookup. The latter used a simulated provider. Withdrawing
support before handoff or before the lookup reply cleared the live match.
Unlink remained available. Refresh after restoring support confirmed the
same reference without linking again. Cancellation preserved the match.
An older unavailable reply could not overwrite a newer successful lookup.
Retirement blocked handoff and cleared the positive indicator before
refresh. The legacy handoff still worked with an unknown capability or a
malformed capability list. Disconnecting the wallet left the saved
password readable.

Each browser also exercised the five cases with the
[development provider](https://github.com/opensoft/openWallet-code/commit/6543c62ab0bf87a9ebcea818008fdb7ff88147ac).
Five Python files matched the commit's Git blob IDs. The fixture used
temporary accounts, simulated consent and the provider's unmodified
expiry. The relying party checked the signature against the original
registration after local creation, sync, sharing, transfer and recovery.
The same protocol exercised withdrawal and reconnection on each path.

The first Firefox sharing run exceeded the 25-second wait for a match
after account confirmation. It passed with local request status tracing
and again without tracing. Transfer and recovery passed with tracing.
The timeout was unchanged. Its cause remains unconfirmed.

| Local file | SHA-256 |
| --- | --- |
| `src/human-vault/web/wallet-passkey-controls.mjs` | `0d6e81b37861e75d1305a7bdc498456bb45edd1fefb15263ac33d1b155a8e33b` |
| `tests/browser/standalone-accessibility.mjs` | `4261e7e4497c268a7608e2cd14d3e6df8aaa5d073805f688d2a62edff9bec1e8` |
| `tests/fixtures/openwallet-passkey-handoff.py` | `a95c07c01a4c0e9461262428435b183a548df875bc252e2f6de904c0c641792c` |

**Release dependency.** The existing assembly checker verified both leg
pins and tree digests at [openPass 6fa55df](https://github.com/opensoft/openPass/commit/6fa55dff3a14964be84a4a5218a1768abb25209f)
and [openWallet wallet-v1.6](https://github.com/opensoft/openWallet/blob/b0af7c2ce53d63786a08a20aa3602a6f90345606/contracts/releases/wallet-v1.6.digests.yaml).
All eight release inventory entries matched their raw Git bytes.
The inventory still omits all three required files. The two upstream
proposals remain open. For the [development inputs](#consumer-verification-on-ef0159c)
the pinned and local consumers each passed 27 lookup vectors, the
no-provider case, 18 reference vectors and 10 handoff outcomes. The
local runners refused an incorrect digest for each input. All seven
consumer source and test files matched the pin. The package manifest's
test command also limits local concurrency. Six lookup and schema
tests and nine assembly checker tests passed.

These are local results. The [provider timing difference](#lookup-and-handoff-compatibility-at-8174570)
still needs resolution upstream. Keep task 1.1 and Phase 5 tasks 4.1 and
4.3 open pending the approved release, client qualification and external
interoperability. These checks did not exercise a signed handset or a hosted deployment.
