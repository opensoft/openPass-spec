# T023 Key Vault and OIDC qualification receipt

**Status** Accepted in the approved QA environment for SC-006 and operator OIDC.
**Procedure** [T023 runbook](../qualification.md)
**Code commit** [e22082b1e3b4b2dc671cb80f53aad756391b7b94](https://github.com/opensoft/openPass-code/commit/e22082b1e3b4b2dc671cb80f53aad756391b7b94)
**Code tree** `21d9bb0fc515f48490e33d9af15d00ad260ddf1f`
**Date** 2026-11-20

## Synthetic evidence

Node.js 24.21.0 ran typecheck and all 54 tests with zero failures, skips or
cancellations. The [original local pilot receipt](local-pilot.md) remains the
record for the earlier snapshot. The qualification includes six Key Vault
tests, 24 OIDC checks including subtests, and two runtime checks.

| Cases | Synthetic result | Evidence |
|---|---|---|
| KV-01 through KV-04 | Pass | The adapter used separate injected reader and writer clients, pinned the exact version across staging, failure and activation, refused missing and disabled versions, and made no upstream call on the unavailable custody path. |
| KV-05 and KV-06 | Pass | Sanitized application evidence correlated the admission and custody outcome. A restored disposable SQLite snapshot reconciled a newer revocation before reopening, and access remained denied. |
| OIDC-01 | Pass | The HTTPS fake issuer performed the code exchange with S256 PKCE and a nonce-bound ID token. Chrome for Testing 156.0.8078.4 completed a user-style click from a distinct-site issuer page. The callback's clean same-origin completion page preserved the Strict session. The browser enrolled a disposable credential with CSRF proof. No session cookie was injected. |
| OIDC-02 through OIDC-04 | Pass | Tests refused wrong-browser, expired and replayed transactions, invalid PKCE, invalid assertions, and provider failures. The provider timeout was bounded. The session respected assertion expiry and a fifteen-minute cap, and artifact scans found no token or disposable credential in observed application output. |
| Runtime composition | Pass | The protected configuration selects the Key Vault adapter, TLS and pinned OIDC setup. It refuses mismatched identity settings and stale or future grant snapshots. Expiry before admission leaves a denial record and no admitted use. |

GPT-6.2 Astra independently rechecked both the grant freshness and cross-site
completion corrections and passed all 26 runtime and OIDC checks on the
clean candidate. GPT-6.2 Sol passed the Chromium flow on the same commit.

## Configured synthetic pilot with one pre-created secret

**Code commit** [df13123](https://github.com/opensoft/openPass-code/commit/df131233b8f2393f9054b8d3307a577864758c77)
**Code tree** `71fae35eff0cb80906a1602ffe41dc663018f408`
**Runtime** Node.js 24.21.0 and npm 11.19.0 on Windows

Typecheck and all 55 tests passed. `node tests/qualification/run-pilot.ts`
completed an HTTPS operator sign-in with S256 PKCE, one named fixture
enrollment, a signed openWallet grant, one signed agent read of the fixed
synthetic API, and audit verification with a canary scan. Concurrent
enrollments produced one vault write and one conflict. A separate restart
test confirmed that an unconfirmed write keeps its fixture reservation.

The runner used a disposable issuer and injected Key Vault clients.
Effective Azure role scope and the browser callback via the approved
private QA route remain live evidence requirements.

## Approved QA attempt on 2026-11-21 UTC

**Disposition** Partial live evidence. T023 and SC-006 remain open.
**Candidate** [openPass-code df13123](https://github.com/opensoft/openPass-code/commit/df131233b8f2393f9054b8d3307a577864758c77)
**Environment** Isolated openPass QA, disposable fixture and dedicated QA runner.
**Independent review** Pending.

| Check | Result | Evidence |
|---|---|---|
| Live issuer callback registration | Pass | The live Keycloak client accepted the exact registered HTTPS callback and an S256 authorization request. With `prompt=none`, it redirected with `login_required` and the original state. |
| Successful browser callback | Open | The imported operator and non-operator fixtures had no sign-in credentials. A disposable operator sign-in and the broker’s successful callback, session and CSRF-protected mutation still need qualification. |
| Live Key Vault data plane | Pass for standalone fixture checks | Both QA managed identities authenticated. The reader retrieved the pinned original and replacement versions, and a missing version returned HTTP 404. The writer created one disposable replacement. The reverse operations both returned HTTP 403 with `ForbiddenByRbac`. |
| Azure Key Vault audit delivery | Pass for standalone fixture checks | The configured workspace recorded three successful reader gets, one missing-version get, one denied reader set, one denied writer get, and one successful writer set. The query was confined to the approved fixture and the two runtime identities. |
| Configured broker and SC-006 | Open | The isolated QA runner could not download the pinned Linux Node runtime. The Key Vault evidence used a standalone REST probe. The broker, fixed upstream, signed grant, application audit correlation, rotation and recovery still require integrated live qualification. |

The initial REST probe accepted only the URI form of the token audience.
After verifying Microsoft’s Azure Key Vault application ID in Entra, the
probe accepted that GUID form as well and completed the live fixture checks.
The QA VM was deallocated after the checks.

## Pinned QA runtime follow-up on 2026-11-21 UTC

The isolated QA VM verified and unpacked the checksum-verified Linux Node
24.21.0 and npm 11.19.0 bundle over the approved VM-only HTTPS route.
The archive included the code candidate's locked production dependencies.
Chromium 156.0.8078.4 launched as the QA Linux user in a disposable profile
and rendered a local page after the matching Ubuntu libraries were staged
in the scratch directory.

The pinned code candidate ran its configured loopback broker with the
production Key Vault adapter and the two fixture-only Azure identities.
A disposable fallback issuer established the operator session for this
check. Enrollment succeeded, duplicate enrollment returned a conflict,
and a signed openWallet fixture grant allowed one agent read of the fixed
synthetic HTTPS status API. Application audit readback matched the request,
credential, grant and workload. Azure Monitor recorded one successful SDK
write and two successful SDK reads for the approved fixture.

T023 remains open for the successful live Keycloak browser callback and
remaining live rotation, recovery, and independent acceptance checks. The
encrypted disposable Keycloak sign-in handoff was pending. The temporary
relays were removed and the VM was deallocated with the staged test runtime.

## Private Chromium and Keycloak recheck on 2026-11-21 UTC

The Eagle handoff contained both disposable fixture accounts. The files
decrypted under the intended Windows account. The approved QA runner again
verified the private HTTPS issuer, S256 discovery and the ES256 signing key.
The first attempt stopped on the Linux credential input stream. After that
was corrected, Chromium crashed when it first rendered Keycloak text.
The browser process identified a Fontconfig failure. A checksum-verified
open-source Abel font and a process-local Fontconfig file fixed the text
rendering check. The code candidate remained `df131233b8f2393f9054b8d3307a577864758c77`.

The corrected headless browser opened the actual Keycloak sign-in page
and submitted the disposable operator form. Keycloak recorded
`LOGIN_ERROR` with `invalid_user_credentials`. A bounded retry verified the
serialized disposable handoff byte-for-byte on the runner before use. The
Keycloak form returned HTTP 200 with the same invalid sign-in message and
issued no callback code. The non-operator sign-in and live openPass
callback remain pending.

**OIDC-01 disposition** Blocked at the disposable operator sign-in.
The previously recorded synthetic OIDC checks and configured Key Vault
evidence still apply. The live browser run did not reach Key Vault or
execute the rotation and recovery checks. T023 and SC-006 remain open.

## Refreshed fixture sign-ins on 2026-11-21 UTC

Both freshly saved Eagle handoff files decrypted for the intended disposable
accounts. The protected packet was validated on the QA runner before use.
Azure briefly omitted the VM power state during startup. The first attempt
cleaned up and the harness was corrected to wait for the reported state.

The pinned Linux runtime and Chromium then reached the approved private
issuer. Keycloak returned the invalid sign-in message for the refreshed
operator password. The realm's login audit resolved the operator fixture
to an existing user and recorded `invalid_user_credentials`. A separate
browser run submitted only the refreshed non-operator password and received
the same invalid sign-in message. Neither attempt received an OIDC code.
The operator callback and authenticated non-operator refusal remain open.
No fixture vault operation was performed by these browser runs.

## Live Key Vault lifecycle recheck on 2026-11-21 UTC

The pinned code candidate `df131233b8f2393f9054b8d3307a577864758c77` ran
on the approved QA VM with Node 24.21.0 and the production Key Vault SDK
adapter. The temporary harness used a disposable HTTPS issuer and
the same fixed, read-only synthetic upstream. Its SHA-256 was
`4cb097fa09371b464a5e9d33eecc28a18b564315484b8986318f7d9ae234898d`.
The successful fixture exercise ran from 17:26:35.667 to 17:26:37.119
UTC. An earlier run stopped after checking the pointer through an
unsupported harness route. The harness now reads the supported item list.

- Reverified each managed identity has one direct assignment scoped to the
  approved fixture object, with no group memberships. The reader has only
  `getSecret/action` and the writer has only `setSecret/action`.
- The fixed status read used the signed fixture grant. Application audit
  matched the request, item, grant and workload at admission and success.
- A rejected rotation kept the old pointer. A successful rotation activated
  the replacement. A stale rotation request returned a conflict. The
  reader retrieved both enabled versions by exact version.
- Missing and disabled backing versions returned a bounded HTTP 503 and
  sent no upstream request. The app resumed using the same active version
  after the test pointers were restored.
- A real fixture write whose acknowledgement was withheld in the harness
  left the staged rotation unconfirmed. Restoring the disposable SQLite
  snapshot retained the active version, excluded the unconfirmed version,
  and replayed the later revocation. The reopened broker denied that grant
  without contacting the upstream.

Audit forwarding was still enabled to the existing QA workspace. The
workspace did not return the current window’s version-correlated rows
during the bounded readback. Historical fixture audit evidence remains
recorded above. Cloud log correlation for this run is pending.

Both encrypted files still matched the modification times of the previously
tested handoff. This run used no Keycloak password and did not exercise
the live callback. T023 remains open for the refreshed operator and
non-operator browser checks and independent qualification. The test command
was removed and the QA VM was deallocated.

## Eagle desktop handoff and live sign-in recheck on 2026-11-21 UTC

An interactive Eagle PowerShell window under the intended Windows account
saved a new DPAPI-protected pair at 19:33:36 UTC. The private QA runner
validated the protected payload before opening Keycloak in Chromium.
The pinned application candidate remained `df131233b8f2393f9054b8d3307a577864758c77`.

The browser submitted the refreshed disposable operator sign-in. The QA
realm resolved the operator account and recorded `invalid_user_credentials`.
It issued no authorization code, so this run did not reach the openPass
callback or the authenticated non-operator check. The 33 deterministic
checks and the configured synthetic pilot passed in parallel.

The temporary relay and Run Command were removed, and the QA VM was
deallocated. T023 remains open for a disposable Keycloak sign-in that the
realm accepts, the subsequent live callback and independent review.

## Fresh operator handoff and QA sign-in refusal

On 2026-11-22 UTC, Eagle saved a new encrypted handoff for the disposable
operator. The approved private QA runner used code head
`df131233b8f2393f9054b8d3307a577864758c77` and harness SHA-256
`27b43642f7d42135052f9d2d976fdc729982569a191393ef567db4921170e592`.

The pinned browser reached the configured Keycloak issuer and submitted the
fixture sign-in. The provider returned its invalid-credentials form and the
QA realm log confirmed `LOGIN_ERROR` with `invalid_user_credentials` for the
disposable operator. The test stopped before Keycloak issued an authorization
code. OIDC-01 remains blocked at provider sign-in. The integrated callback,
fixture custody and audit checks still need a run with the password currently
set for the operator in the QA realm. Saving a password on Eagle prepares the
test input. The QA realm credential is managed in Keycloak.

The run removed the protected command and private relay and deallocated the
QA VM.

## Live operator callback and Key Vault audit on 2026-11-22 UTC

**Candidate** `df131233b8f2393f9054b8d3307a577864758c77`
**Environment** Approved isolated QA, one disposable vault object and one dedicated QA runner.
**Operator harness SHA-256** `27b43642f7d42135052f9d2d976fdc729982569a191393ef567db4921170e592`
**Live custody window** `2026-11-22T01:08:11.712Z` through `2026-11-22T01:08:13.412Z` (1.700 seconds).
**Independent review** Pending.

- OIDC-01 passed. The enrolled operator signed in through live Keycloak in
  pinned Chromium. The actual broker exchanged the code and returned HTTP
  303 to the clean completion page. The browser reached the operator vault
  with the Secure, HttpOnly, SameSite=Strict session, root path and a
  lifetime within the fifteen-minute cap.
- The protected enrollment refused a mutation without CSRF proof. The
  same-origin mutation enrolled the single disposable object. Duplicate
  enrollment returned a conflict.
- A valid signed fixture grant admitted the synthetic workload to the
  fixed read-only HTTPS status operation. The product adapter read the
  selected Key Vault version. Application admission and outcome matched
  the item, grant, workload and operation.
- Failed and staged rotations kept the active pointer. Successful
  activation changed the exact version. An enabled previous version
  remained readable through the reader principal. Missing and disabled
  active references returned bounded failures with no upstream dispatch.
- The temporary SQLite restore replayed a later revocation, retained the
  confirmed active pointer and excluded a staged write with a modeled
  lost acknowledgement. The reopened broker refused the revoked grant.
  The exercise covered broker reconciliation within the disposable
  runner and fixture.
- Azure audit delivery matched the application window and named runtime
  roles. The version hashes identified each exact-version read. Azure
  reported object-level write events, correlated by role, operation,
  fixture and UTC window. The earlier authenticated reverse-operation
  RBAC denials are recorded above.

| Runtime role | Azure operation | Version alias | HTTP status | Events |
|---|---|---|---|---:|
| Reader | SecretGet | First | 200 | 4 |
| Reader | SecretGet | Active | 200 | 5 |
| Reader | SecretGet | Missing | 404 | 1 |
| Reader | SecretGet | Disabled | 403 | 1 |
| Writer | SecretSet | Fixture object | 200 | 5 |

The separate non-operator harness (`SHA-256 dce003ec233f36757eb20f193225ed530b4a2e67a623bb17e177ded0a08b48e7`)
stopped before sign-in on a source checkout timeout. The retry used a
verified Windows checkout at the same candidate head. The browser submitted
the disposable non-operator sign-in in the approved private realm.
Keycloak recorded `invalid_user_credentials` before issuing a code.
The authenticated non-operator callback refusal remains blocked at provider
sign-in. Both browser attempts that started the runner removed the protected
command and temporary relay and deallocated the QA VM.

## Authenticated non-operator refusal on 2026-11-22 UTC

**Candidate** `df131233b8f2393f9054b8d3307a577864758c77`
**Environment** Approved private QA, separate disposable fixture and the dedicated QA runner.
**Viewer harness SHA-256** `f639339b5774c2fde8963fd97aa223a51088c98f444f456fcdc69309f98a2a4d`
**Host run window** `2026-11-22T13:26:24.1121583Z` through `2026-11-22T13:28:53.7437118Z` (149.6 seconds, including runner setup and cleanup).

The first launch stopped before starting the VM because the original QA
relay had expired. The disposable runner copied the active replacement
blueprint and retained the same fixture-only OIDC routes and QA policies.
The original viewer harness then saw Keycloak accept the password and
redirect, which stopped before the expected callback.

The next bounded run identified Keycloak's `VERIFY_PROFILE` action. It filled
only blank standard profile fields for the disposable non-operator using
synthetic values. The harness verified the signed `viewer` identity and used
that subject in the broker's verifier configuration to isolate the role
check. A fresh browser completed live Keycloak sign-in and reached the
actual openPass callback. The callback returned HTTP 401, issued no operator
session cookie, and the protected item endpoint returned HTTP 401. The
synthetic upstream recorded zero requests. The protected command and
temporary network relay were removed and the QA VM was deallocated.

## T023 acceptance cases

| Case | Result | Evidence |
|---|---|---|
| KV-01 | Pass | The integrated product adapter used the fixture reader and exact version for the signed-grant status read. |
| KV-02 / SC-006 | Pass | The fixture reader and writer each had an object-scoped role with one allowed data action. Both authenticated reverse-operation probes returned `ForbiddenByRbac`. |
| KV-03 | Pass | The operator run verified rotation, stale selection refusal, exact-version reads and missing or disabled version refusal. |
| KV-04 | Pass | The missing and disabled custody paths returned bounded errors, preserved the selected pointer and made zero upstream requests. |
| KV-05 | Pass | The live response and application audit passed canary checks. Azure matched reader versions, writer operations and the same fixture and UTC window. |
| KV-06 | Pass | The disposable SQLite restoration preserved the confirmed pointer, excluded the uncertain write and restored the revocation before reopening. |
| OIDC-01 | Pass | Live Keycloak issued a code, the callback redirected to the clean completion page, and the secure Strict session allowed the protected same-origin mutation. |
| OIDC-02 | Pass | Deterministic HTTPS issuer tests refused invalid, replayed, expired and cross-browser transactions and code-exchange failures. |
| OIDC-03 | Pass | Deterministic signed assertion refusals and the live authenticated non-operator check verified that invalid assertions and the separate viewer receive no session. |
| OIDC-04 | Pass | Deterministic tests checked bounded provider failure, timeout, redaction and expiry. The live operator session enforced the fifteen-minute cap. |

**Independent review** Hosted Codex reported no major issues on the exact [code candidate](https://github.com/opensoft/openPass-code/pull/1#issuecomment-7072609509) and the exact [complete case evidence](https://github.com/opensoft/openPass-spec/pull/1#issuecomment-7079877086) at `4733ad8d5c8a30c7dd93a163c4ab6e3526caaf55`. The approved QA evidence meets SC-006, the operator OIDC requirement, and the authenticated non-operator refusal. T023 is complete.

## Merge-readiness recheck

**Candidate** [`7066284`](https://github.com/opensoft/openPass-code/commit/70662846fe082c0f169d8cc0666d2213b34041ec)
**Code tree** `cfff95f6dd9ba210cc9ab8a1c90e29dab14f8024`
**Disposable browser harness SHA-256** `6aa21fc5c40d338b694a0a1b7a080e9ab1155beabf3429a4608a7d5b47511daa`
**Live custody window** `2026-11-22T15:42:07.389Z` through `2026-11-22T15:42:09.273Z`.

- **Synthetic checks passed.** Node 24.21.0 passed typecheck, all 58 tests, and the configured synthetic pilot. Targeted regressions confirmed one winner for concurrent retry, refusal after an unconfirmed first write, audit version IDs after restart, and input bounds. The OpenAPI bounds check passed.
- **Scoped first enrollment passed.** After the first Key Vault write, the synthetic upstream refused its value. The broker retained the failed version and staged item. The next enrollment reused the original item ID and activated a different version. Duplicate enrollment returned HTTP 409.
- **Audit versions passed.** The operator audit reported the admitted and succeeded version before and after rotation. It reported the selected app version on the admitted and failed events when Key Vault refused missing or disabled versions. The upstream received no request on those failures.
- **Operator limits passed.** The browser showed the 128-character limits. The API accepted 128-character search, item cursor, and issuer grant reference inputs and refused overlong inputs. The audit cursor accepted 15 digits and refused 16.
- **Affected live flow passed.** Live Keycloak established the operator session. The browser proved same-origin CSRF, signed-grant use, exact-version read, rotation, and revocation after disposable SQLite restore. The protected command and temporary relay were removed. The QA VM was deallocated.

AuditEvent forwarding remained enabled for the approved QA workspace. The bounded query found no rows for this run’s window. The app’s audit assertions passed. The prior T023 Azure correlation above remains the recorded Azure delivery evidence.

## KV-05 disposable Azure audit correlation after ingestion resumed

**Code candidate** [`7066284`](https://github.com/opensoft/openPass-code/commit/70662846fe082c0f169d8cc0666d2213b34041ec)
**Code tree** `cfff95f6dd9ba210cc9ab8a1c90e29dab14f8024`
**Disposable browser harness SHA-256** `6aa21fc5c40d338b694a0a1b7a080e9ab1155beabf3429a4608a7d5b47511daa`
**Accepted custody window (UTC)** `2026-11-22T19:03:49.055Z` through `2026-11-22T19:03:50.419Z`.

Azure recorded the quota reset at `2026-11-22T17:59:59.6346575Z`. The workspace reported `RespectQuota` before the first rerun. The first post-reset AppMetrics event available in Log Analytics was generated at `2026-11-22T18:48:11.4855599Z`. The daily cap remained 0.1 GB. The vault continued forwarding `AuditEvent` in dedicated mode to `law-opensoft-ledgerlinc-qa`.

The application checks passed in the earlier post-reset windows beginning `2026-11-22T18:02:30.435Z` and `2026-11-22T18:24:55.992Z`. Queries found zero matching Azure audit rows for those windows. The first run after new AppMetrics arrived began at `2026-11-22T18:51:03.934Z` and returned eight matching audit records. The final run during sustained ingestion returned all 19 authenticated fixture operations expected from the harness.

The accepted run completed the live QA Keycloak operator callback, signed-grant use, first-enrollment retry, rotation, missing and disabled custody refusal, and disposable SQLite restoration with revocation. Application admission and terminal audit entries matched the selected versions, and the canary exposure checks passed. The protected command and temporary relay were removed, and the QA VM was deallocated.

The bounded Log Analytics query matched the approved vault, fixture, runtime principal aliases, and UTC window, with 20 seconds of margin on each side. The query matched the reader records to the harness's exact-version hashes. Azure returned object-level writer records linked by role, operation, fixture and time. The query's latest matching event arrived at `2026-11-22T19:05:44.1345447Z`.

| Runtime role | Azure operation | Version alias | HTTP status | Events |
|---|---|---|---:|---:|
| Reader | SecretGet | Rejected first enrollment | 200 | 1 |
| Reader | SecretGet | First | 200 | 4 |
| Reader | SecretGet | Active | 200 | 5 |
| Reader | SecretGet | Missing | 404 | 1 |
| Reader | SecretGet | Disabled | 403 | 1 |
| Reader | SecretGet | Other exact version | 200 | 1 |
| Writer | SecretSet | Fixture object | 200 | 6 |

**KV-05 result** Pass for code `7066284`. Azure audit delivery and correlation are verified on the revised candidate. The openPass product was exercised only on the temporary QA runner with disposable fixtures. The diagnostic route and cap were unchanged.
