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
