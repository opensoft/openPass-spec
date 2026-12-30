## Context

Owners need to know which product approves an action, which holds the credential and what happens if one is unavailable. This proposal covers 2 workflows and 34 source previews. The [index](coverage.md) preserves the original labels and destinations. [Human password vault](../expand-openpass-password-manager/specs/human-password-vault/spec.md) supplies the existing constraints.

## Goals / Non-Goals

Give each mobile decision an entry, a visible result and a safe way back. Preserve the release boundaries in the catalog. This proposal does not activate a platform feature, issue a credential, expand a role or change a stored record.

## Decisions

openPass owns the saved login, opaque reference and broker experience. openWallet owns passkey material, holder verification and grant decisions. Correlate each return to the initiating request and site. Preserve the [passkey provider contract](../show-openwallet-passkey-availability/proposal.md) and keep all private passkey material in openWallet.

### Approved design paths

| Start | Decisions and outcomes in the [acceptance scenarios](specs/mobile-wallet-handoffs/spec.md) | Original release guidance |
| --- | --- | --- |
| [X01 Passkey sign-in](coverage.md#x01) | Link deliberately · Create at the site · Sign in to a site or app · Replace or remove · Continue independently | Start with optional linking, creation, sign-in, removal and fallback. Keep every passkey in openWallet. |
| [X02 Agent sign-in via openPass](coverage.md#x02) | Select an eligible login · Approve a bounded action · Refuse credential disclosure · End agent use | Add brokered login selection once both apps can enforce narrow grants, expiry and independent revocation. |

### Navigation and return

A human starts from a saved login or the site's sign-in sheet, approves in openWallet and returns to the initiating site or app. An agent starts with a task request in openWallet. The owner follows a protected handoff to choose an openPass login, then returns to the original decision. A rejected handoff returns a reason without a credential.

On return, recheck the account, authority and current record before displaying protected details. An interruption never advances a decision.

- Related paths include [P04 Saved login](../define-mobile-vault-items/coverage.md#p04), [P06 Login autofill](../define-mobile-vault-items/coverage.md#p06).
- In the companion openWallet catalog, see W01, W03, W06, W11, W12.

### Screen 48 Passkey sign-in

**Design approved** · [18 previews](../../../requirements/mobile-design-catalog.md#48-passkey-sign-in) · [Original destinations](coverage.md#x01) · [X01-01 through X01-12](specs/mobile-wallet-handoffs/spec.md#requirement-x01-passkey-sign-in)

Start at a saved login or a verified site or app request. Open the optional wallet connection, approve in openWallet and return to the initiating context. Standalone passwords remain available.

**Dependencies and limits.** The system provider, relying party and openWallet must support the requested operation. W01 and W03 cover wallet setup and transfer. Screen 34 controls the optional link. openPass stores only an approved reference and allowed display metadata.

| Decision | Views | Expected outcome |
| --- | --- | --- |
| [Connect the chosen accounts](specs/mobile-wallet-handoffs/spec.md#scenario-x01-06-connect-the-chosen-accounts) | Link openWallet, Approve the link, Phone settings | show both accounts, device and requested scope, require wallet approval and distinguish phone provider settings from link consent. Recheck an interrupted return. Require separate consent for the selected login before saving a credential reference. |
| [Resolve the saved login](specs/mobile-wallet-handoffs/spec.md#scenario-x01-07-resolve-the-saved-login) | Passkeys, Saved login | match the current vault, account and verified relying party before showing allowed labels. Withhold mismatched or unavailable references and return to the same login without exposing key material. |
| [Finish registration before linking](specs/mobile-wallet-handoffs/spec.md#scenario-x01-08-finish-registration-before-linking) | Website security, Create a passkey, Link to saved login | leave creation and verification to openWallet and the relying party. Offer a separate association only after confirmed registration. Declining association preserves the site registration and the saved password. |
| [Complete a web sign-in](specs/mobile-wallet-handoffs/spec.md#scenario-x01-09-complete-a-web-sign-in) | Website sign-in, Choose an account, Confirm sign-in | require an explicit account choice and wallet confirmation for the current origin, tenant, user and request. Return only the protocol response to the verified requester. Reject late, changed or repeated results. |
| [Return to the verified app](specs/mobile-wallet-handoffs/spec.md#scenario-x01-10-return-to-the-verified-app) | App sign-in | require a verified caller association and the applicable user verification policy. Refuse a mismatched caller even when the display name matches, and return no response to a different app. |
| [Protect access during replacement](specs/mobile-wallet-handoffs/spec.md#scenario-x01-11-protect-access-during-replacement) | Passkey details, Replace a passkey, Remove a passkey | distinguish local unlink, site deregistration and wallet deletion. Require a successful sign-in with a distinct replacement and explicit wallet approval before retirement. Show any outstanding site or wallet steps separately. |
| [Continue without a connection](specs/mobile-wallet-handoffs/spec.md#scenario-x01-12-continue-without-a-connection) | Wallet settings, Wallet unavailable, Quick access | allow local unlink without deleting a wallet key. Offer retry, site recovery or a deliberate new password path via Quick access. End the pending passkey request first and never submit a password automatically. |

### Screen 49 Agent sign-in via openPass

**Design approved** · [16 previews](../../../requirements/mobile-design-catalog.md#49-agent-sign-in-via-openpass) · [Original destinations](coverage.md#x02) · [X02-01 through X02-11](specs/mobile-wallet-handoffs/spec.md#requirement-x02-agent-sign-in-via-openpass)

Follow an agent request from openWallet into the private openPass login picker. Return to the original request, review the proposed result and trace the broker decision through activity and closure.

**Dependencies and limits.** W04, W06, W11 and W12 establish current holder, chain and task authority. The broker must enforce the independent vault decision, destination, output and lifetime. If either side cannot enforce the terms, stop before sign-in.

| Decision | Views | Expected outcome |
| --- | --- | --- |
| [Select an eligible login privately](specs/mobile-wallet-handoffs/spec.md#scenario-x02-05-select-an-eligible-login-privately) | Agent sign-in, Select a vault, Choose a login, Login details | display the exact agent, service origin, task and authorized vault choices to the reviewer alone. Check current login eligibility and permissions and return only the scoped selection reference to the matching request. |
| [Explain the agent result](specs/mobile-wallet-handoffs/spec.md#scenario-x02-06-explain-the-agent-result) | Access limits, What the agent sees | show the action, target, lifetime, use cap and permitted output. Exclude other vaults, passwords, codes, cookies, tokens and browser control. Explain that previously delivered data cannot be recalled. |
| [Require both decisions](specs/mobile-wallet-handoffs/spec.md#scenario-x02-07-require-both-decisions) | Approve sign-in, Extra verification | recheck the live wallet grant, holder proof, ancestors and independent openPass authorization at use. Bind both to the same task and destination. Cancellation, stale proof or a changed request yields no session. |
| [Observe managed use](specs/mobile-wallet-handoffs/spec.md#scenario-x02-08-observe-managed-use) | Active access, Activity | allow only the approved action, deliver only the approved result and record the acting agent, grant, time and disposition once. Reconcile uncertain completion before retrying to avoid duplicate use. |
| [Stop a changed request](specs/mobile-wallet-handoffs/spec.md#scenario-x02-09-stop-a-changed-request) | Password request, Website mismatch | refuse before credential use, show a redacted reason and close the unsafe request. Require fresh review for an eligible new action. Never substitute credential disclosure. |
| [Withdraw an active sign-in](specs/mobile-wallet-handoffs/spec.md#scenario-x02-10-withdraw-an-active-sign-in) | Revoke access, Revocation receipt | block new actions and pending retries immediately, show the effective end time and separate local revocation from unconfirmed provider sign-out. Keep external follow-up visible until verified. |
| [Close the task](specs/mobile-wallet-handoffs/spec.md#scenario-x02-11-close-the-task) | Login controls, Task complete | show which login and task are affected, close the managed session when required and record confirmed closure separately from pending termination. A later sign-in needs fresh approval. |

### Shared interaction rules

- Use the existing destination for a reused screen. Keep the calling workflow and back destination. Returning must not repeat a decision or count as consent.
- Keep controls and explanations readable with larger text and a screen reader. Give every icon a name and every color state a text equivalent. Restore focus after a sheet closes.
- Until submission, Back or Cancel leaves confirmed state unchanged. After a lost response, look up the decision before retrying. Show unresolved work separately from success.
- On lock or identity change, dismiss protected views, clear sensitive drafts and ignore late results for the retired context. Keep receipts and notifications free of secrets.

### W2-23 Verified passkey handoff

Follow the [per-login availability proposal](../show-openwallet-passkey-availability/proposal.md) for the distinction between a check-only binding, current match and saved reference. The corresponding wallet decisions are W01-12 and W03-15.

**Design approved in [wave two](../../../requirements/mobile-design-catalog.md#dependencies-for-wave-two).** Keep lookup, linking and sign-in separate. Offer a passkey only for the verified caller, account and relying party with a compatible provider.

Use “Check in openWallet” for an unconfirmed account, “Passkey in openWallet” only for a current match and “No matching passkey” only for a verified negative. Distinguish unavailability from no match. Require explicit wallet consent to save the allowed encrypted reference. A failed lookup leaves independent local unlink and password use available. A separately supported legacy handoff may still operate under its own checks. End a cancelled request before starting a new method.

**Before qualification.** Qualify provider version, opt-in account binding, exact HTTPS origin or platform-verified native app association, transaction expiry and user verification for each client. A successful lookup issues neither a link nor a sign-in. Keep private keys and recovery material inside openWallet.

[X01-13 Distinguish a lookup failure from absence](specs/mobile-wallet-handoffs/spec.md#scenario-x01-13-distinguish-a-lookup-failure-from-absence) · [X01-14 Reject a switched caller](specs/mobile-wallet-handoffs/spec.md#scenario-x01-14-reject-a-switched-caller)

### W2-24 Independent agent sign-in decisions

Keep [developer and workload admission](../expand-openpass-password-manager/specs/password-manager-integrations/spec.md#requirement-developer-and-workload-access) and [exact broker authorization](../../specs/agent-credential-broker/spec.md#requirement-exact-agent-authorization) in force. Follow the [in-flight rule](../../specs/agent-credential-broker/spec.md#scenario-revoke-while-a-call-is-in-flight) if revocation follows admission. Wallet decisions W04-14 and W12-15 supply the other side.

**Design approved in [wave two](../../../requirements/mobile-design-catalog.md#dependencies-for-wave-two).** Allow one enrolled broker operation only when the wallet grant and an independent openPass decision still match. Keep the sign-in unavailable otherwise.

The reviewer sees the verified workload, task, destination, login label, operation, time and use limit, output and current restrictions. The agent never receives a password, code, cookie, browser control or reusable session. Require a live issuer grant, fresh proof for this request, valid ancestry, an eligible enrolled item and a fixed supported connector. The example report is illustrative. A login in a human vault alone cannot authorize agent use. Close both review sheets on denial, expiry or scope change.

**Before qualification.** Confirm an explicitly admitted connector, bounded output and authoritative revocation for the exact operation. The existing narrow staging operation does not establish general website sign-in support. Absent support, show “Agent sign-in unavailable” and retain independent human vault access.

[X02-12 Deny an incomplete admission](specs/mobile-wallet-handoffs/spec.md#scenario-x02-12-deny-an-incomplete-admission) · [X02-13 Reconcile a revoked operation](specs/mobile-wallet-handoffs/spec.md#scenario-x02-13-reconcile-a-revoked-operation)

## Risks / Trade-offs

A visually successful return might be stale or for another account. Reject it without a fill, link or silent fallback. Keep standalone password use available.

A separate screen for every entry route would duplicate policy and allow conflicting decisions. The [coverage table](coverage.md) instead keeps route-specific checks alongside the common destination. When only part of a path is available, hide unsupported actions or explain the required capability without implying completion.

## Review before adoption

[Approved Speckit handoff](../../../specs/013-mobile-wallet-handoffs/spec.md) · [Dependency order](../../../requirements/mobile-speckit-handoff.md#order) · [Handoff decision](tasks.md#speckit-handoff)

**openPass · X01–X02 · 27 scenarios · Formally adopted by Brett on 2026-12-28 without exclusions**

[Login availability](../show-openwallet-passkey-availability/specs/openpass-login-passkey-availability/spec.md) consumes the W01 and W03 lookup and provider decisions. W04 and W12 do not expand [broker admission](../../specs/agent-credential-broker/spec.md#requirement-exact-agent-authorization) or the [named staging operation](../../specs/agent-credential-broker/spec.md#requirement-one-authenticated-github-repository-metadata-read). Sample reports illustrate a review, never an enabled connector.

Open [X01–X02 in the adoption record](../../../requirements/mobile-spec-adoption.md#x01-x02) for the approved scope and decision. Each row applies to the full linked range. The last column gives an example of evidence to collect later.

| Workflow | Adopted rule | Future check |
| --- | --- | --- |
| [X01 Passkey sign-in](coverage.md#x01) · [X01-01…X01-14](specs/mobile-wallet-handoffs/spec.md#requirement-x01-passkey-sign-in) | openPass owns the selected login and its optional encrypted reference. openWallet owns account confirmation, keys and ceremonies. A lookup cannot create a link. | Expire a match, change caller, decline linking and unlink locally. Verify a bounded response, unchanged wallet key and deliberate standalone return. |
| [X02 Agent sign-in via openPass](coverage.md#x02) · [X02-01…X02-13](specs/mobile-wallet-handoffs/spec.md#requirement-x02-agent-sign-in-via-openpass) | An enrolled broker operation requires current wallet authority and independent openPass approval for exactly the same request. A human login alone is ineligible. | Revoke immediately before and after admission. Check zero dispatches before admission, one reconciled result afterward and no credential or reusable session. |

### Implementation handoff review · 2026-12-30

This is the specification and authority review for task 3.1, not client implementation or device acceptance. The comparison uses this openPass spec at [`fbf3301`](https://github.com/opensoft/openPass-spec/tree/fbf33018f597729e87cdb535724ddd415e7d9162), the companion openWallet spec at [`5af59c0`](https://github.com/opensoft/openWallet-spec/tree/5af59c0ad85efbc164ce7ca51290c0a1416b4f0d), and the [exact broker authorization contract](../../specs/agent-credential-broker/spec.md#requirement-exact-agent-authorization). Recheck those revisions before delivery. The [acceptance map](../../../specs/013-mobile-wallet-handoffs/acceptance.md) plans observations for all 14 X01 and 13 X02 scenarios; no adopted scenario is excluded.

| Path | Accessible names and outcomes | Safe cancellation | Interrupted or uncertain return | Loss of authorization |
| --- | --- | --- | --- | --- |
| X01 lookup and link | X01-06 distinguishes account, device, scope and provider setting from consent; X01-09 and the shared rules name the chooser and outcome. | X01-01 and X01-06 leave the login unchanged after refusal. A check-only binding is not a credential link. | X01-06 rechecks an interrupted link; X01-13 treats an unavailable or expired lookup as unconfirmed rather than absent. | X01-07 and X01-13 withhold a mismatched or expired reference. X01-14 rejects a return for a changed item, account, site or caller. |
| X01 registration, sign-in and replacement | X01-09 names eligible accounts; X01-11 separates local unlink, wallet retirement and site deregistration. | X01-08 can decline association after site registration. X01-09 returns focus after cancellation without an assertion; X01-12 ends a pending passkey request before any deliberate password path. | X01-09 refuses a late or repeated response; X01-11 keeps outstanding site and wallet steps visible instead of reporting retirement complete. | X01-10 requires a verified native caller; X01-14 discards a switched caller without fallback. Local unlink and standalone password use remain available when the wallet cannot be reached. |
| X02 private review and admission | X02-05 names the verified workload, task, origin and eligible vaults privately; X02-06 and X02-07 explain each product's decision and permitted output without a secret. | X02-07 closes a cancelled review, restores focus and starts no operation. X02-12 refuses incomplete admission before credential retrieval. | X02-07 rechecks both current decisions at use; X02-12 leaves a stale or unmatched request denied rather than resuming it as approved. | X02-03 and X02-09 refuse changed requests. Missing enrollment, grant, connector or exact destination remains unavailable under X02-12. |
| X02 managed use and closure | X02-08 records one attributable bounded result; X02-10 and X02-11 distinguish local revocation, confirmed closure and unconfirmed provider sign-out in text. | Refusal before admission has no dispatch. Ending a task does not authorize a retry or a new sign-in. | X02-08 reconciles an uncertain completion before retry; X02-13 permits one previously admitted result under its original output limits after revocation. | X02-04 and X02-10 block new admissions and pending retries immediately; X02-13 never promises recall of data already delivered. |

The companion wallet's [W01-12 lookup contract](https://github.com/opensoft/openWallet-spec/blob/5af59c0ad85efbc164ce7ca51290c0a1416b4f0d/openspec/changes/define-mobile-wallet-workflows/specs/mobile-wallet-workflows/spec.md#scenario-w01-12-limit-the-integration-response) limits a check to 60 seconds and separates check, account binding, credential link and ceremony. [W03-15](https://github.com/opensoft/openWallet-spec/blob/5af59c0ad85efbc164ce7ca51290c0a1416b4f0d/openspec/changes/define-mobile-wallet-workflows/specs/mobile-wallet-workflows/spec.md#scenario-w03-15-retire-a-replaced-reference) prevents replay of a retired reference. [W04-14](https://github.com/opensoft/openWallet-spec/blob/5af59c0ad85efbc164ce7ca51290c0a1416b4f0d/openspec/changes/define-mobile-agent-management/specs/mobile-agent-management/spec.md#scenario-w04-14-request-the-independent-broker-decision) and [W12-15](https://github.com/opensoft/openWallet-spec/blob/5af59c0ad85efbc164ce7ca51290c0a1416b4f0d/openspec/changes/define-mobile-agent-oversight/specs/mobile-agent-oversight/spec.md#scenario-w12-15-show-the-result-from-both-authorities) require the independent broker decision and a matching receipt. None transfers key custody to openPass or makes a saved human login an enrolled agent credential.

For X01 replacement, verify that the wallet and site can prove successful use of a distinct replacement before retiring the previous credential. W03-15 covers reference retirement and replay refusal, but does not itself establish that use proof. Until the stronger X01-04 and X01-11 condition is qualified, keep retirement unavailable and allow local unlink separately.

The current broker contract names only [one authenticated GitHub repository metadata read](../../specs/agent-credential-broker/spec.md#requirement-one-authenticated-github-repository-metadata-read). It does not qualify generic website sign-in or browser control for X02. The original route inventory remains **17 MVP and 17 Beta previews**: X01.14 and all 16 X02 previews are Beta. The deferred reviews do not promote them. Task 3.2 still needs a named delivery owner, current dependency and client qualification, and evidence assignments; task 3.3 still needs product and security review before implementation. Keep build, signed-device and release evidence separate from this review.

#### Current dependencies and planned delivery evidence

This inventory checked [openPass-code main `c3ac81f`](https://github.com/opensoft/openPass-code/tree/c3ac81fc74636b75d7a1d8fee90a23eded0c23ab) and [openWallet-code main `dc08004`](https://github.com/opensoft/openWallet-code/tree/dc080049e2e87ec02704b7eb97403987ad049ffa) on 2026-12-30. File presence is an integration lead, not a passing client case. Recheck both heads, the chosen clients and the companion contract before implementation.

| Dependency | Checked integration point | Delivery gate |
| --- | --- | --- |
| 004 sign-in and 005 saved login | openPass has [wallet lookup](https://github.com/opensoft/openPass-code/blob/c3ac81fc74636b75d7a1d8fee90a23eded0c23ab/src/human-vault/wallet-lookup.ts), [passkey reference handling](https://github.com/opensoft/openPass-code/blob/c3ac81fc74636b75d7a1d8fee90a23eded0c23ab/src/human-vault/wallet-passkeys.ts) and a [browser reference view](https://github.com/opensoft/openPass-code/blob/c3ac81fc74636b75d7a1d8fee90a23eded0c23ab/src/human-vault/web/wallet-reference.mjs). | Qualify the selected unlocked login, account and exact caller on each supported client. Preserve ordinary password use if no wallet is linked. The [005 handoff](../define-mobile-vault-items/tasks.md) is still separate. |
| Wallet provider and conformance | openWallet has a [lookup implementation](https://github.com/opensoft/openWallet-code/blob/dc080049e2e87ec02704b7eb97403987ad049ffa/openwallet_runtime/passkey_lookup.py) and [lookup tests](https://github.com/opensoft/openWallet-code/blob/dc080049e2e87ec02704b7eb97403987ad049ffa/tests/passkeys/test_lookup.py). The [portable handoff conformance PR #25](https://github.com/opensoft/openWallet-spec/pull/25) is still open. | The openPass [released-contract task 1.1](../show-openwallet-passkey-availability/tasks.md) stays open. Pin a released provider contract and fixtures, then test version mismatch, expiry, caller switch and separate lookup, link and ceremony decisions. |
| 009 account control and wallet-side agent authority | openPass has [broker admission policy](https://github.com/opensoft/openPass-code/blob/c3ac81fc74636b75d7a1d8fee90a23eded0c23ab/src/policy/admit-use.ts) and a fixed [GitHub metadata connector](https://github.com/opensoft/openPass-code/blob/c3ac81fc74636b75d7a1d8fee90a23eded0c23ab/src/connector/github-repository.ts). | Prove current holder, grant, composition, reviewer, enrolled item, task, destination, limits and revocation for one exact operation. Do not treat the metadata connector or a human vault login as generic agent website sign-in. |

The [013 acceptance map](../../../specs/013-mobile-wallet-handoffs/acceptance.md) includes every selected ID. Planned X01 evidence groups are lookup and linking (01, 06, 07, 13), registration (02, 08), verified ceremony and caller return (03, 09, 10, 14), and replacement or standalone return (04, 05, 11, 12). Planned X02 groups are private review and admission (01, 05, 06, 07, 12), bounded use and uncertain-result reconciliation (02, 08, 13), mismatched requests (03, 09), and revocation or closure (04, 10, 11). For each ID, record the client and build, source authority revision, exact request and vault scope, observed result, cancellation or interruption, and any access loss. Hosted contract tests, signed Android behavior and release acceptance are distinct evidence; Apple testing remains deferred. No ID is excluded or passed by this inventory.

The delivery owner and selected client builds remain unnamed. Task 3.2 stays open until those are fixed and the above dependencies are qualified; product and security review in task 3.3 remains a separate gate.

## Deferred MVP review

**Brett approved this design on 2026-12-29 as part of D1–D6. Delivery remains deferred.** On X01.13, distinguish an encrypted saved link from current verification. X01.15 asks which effect the holder intends. Local unlink works without the wallet. Wallet retirement through this flow requires verified use of a distinct replacement for the same account and explicit wallet consent. The site separately confirms deregistration. A pending result never justifies replay. W01-12 and W03-15 continue to govern lookup and retired references.

[Four decision examples and criterion mapping](../../../specs/013-mobile-wallet-handoffs/deferred-mvp.md) · [Cross-product requirements](../../../requirements/mobile-deferred-mvp.md#passkeys). The conditional lookup and sign-in scope does not promote X01.14 or the four deferred MVP rows.
<!-- deferred-beta:start -->

## Deferred Beta review

**openPass · Beta 14 · Design approved by Brett · Delivery deferred · 2026-12-29**

**Replacement proof and independent sign-in decisions.** Keep passkeys in openWallet. Require verified replacement use before retirement. Keep an agent request unavailable unless the same bounded operation has current, independent authorization in both products.

The holder can check a replacement without deleting a credential. For an agent request, review a private login selection and the permitted result before deciding. Recheck both authorities at use. Distinguish refusal before use, an unknown result after use and confirmed termination.

**Dependencies.** Read 004, 005 and 009 together with 026–029. Review the three W12.9 returns at X02.3 without reclassifying them as openPass source rows. Apply D5 and D6 to X01.14. Keep 013 US1 and SC-001 for association, with US2 and SC-002 for the proof of actual replacement use.

**Before wider use.** All 15 X01 obligations remain open. A lookup lasts at most 60 seconds and cannot authorize a link or sign-in. No X02 operation is enrolled by these examples. Without a separately authorized exact operation, refuse before credential retrieval or upstream contact. No broker dispatch, active agent permission or provider qualification follows.

[Review all 50 combinations](../../../specs/013-mobile-wallet-handoffs/deferred-beta.md) · [Joint decisions](../../../requirements/mobile-deferred-beta.md#decisions) · [Source coverage](coverage.md)

The examples refine existing scenarios. They leave the selected clients, acceptance counts and implementation tasks unchanged.

<!-- deferred-beta:end -->
