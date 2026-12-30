## Purpose

Define how openPass handles linked passkey and agent sign-in on mobile. Owners need to know which product approves an action, which holds the credential and what happens if one is unavailable.

## ADDED Requirements

### Requirement: X01 Passkey sign-in

openPass SHALL offer an optional openWallet handoff while preserving standalone password use and wallet custody.

#### Scenario: X01-01 Link deliberately

- **WHEN** a signed-in owner initiates linking
- **THEN** openPass SHALL confirm both accounts and permission scope in openWallet and retain only the approved versioned opaque reference and allowed display metadata. Cancel leaves the login unchanged.

#### Scenario: X01-02 Create at the site

- **WHEN** a supported website requests passkey creation
- **THEN** openPass SHALL require openWallet to verify the relying party, caller, account, tenant and user under the required verification policy. Offer association with a saved login only after successful registration.

#### Scenario: X01-03 Sign in to a site or app

- **WHEN** the owner selects a matching account
- **THEN** openPass SHALL require the verified site or app binding and wallet confirmation for that request. Return only the protocol response to the requester. Reject a changed origin, cancelled or replayed request.

#### Scenario: X01-04 Replace or remove

- **WHEN** the holder selects a passkey action
- **THEN** openPass SHALL distinguish unlinking a local reference from retiring a wallet credential and deleting site registration. Require wallet approval and verified successful sign-in with a distinct replacement before retiring the prior copy.

#### Scenario: X01-05 Continue independently

- **WHEN** the wallet is unavailable or the owner unlinks it
- **THEN** openPass SHALL allow local unlinking and return to normal Quick access and password choices. Never silently downgrade a pending passkey request or remove a wallet key.

#### Scenario: X01-06 Connect the chosen accounts

- **WHEN** a person enables the openWallet connection
- **THEN** openPass SHALL show both accounts, device and requested scope, require wallet approval and distinguish phone provider settings from link consent. Recheck an interrupted return. Connection or check-only approval SHALL NOT save a credential reference. Require separate consent for the selected login before saving its versioned opaque reference.

#### Scenario: X01-07 Resolve the saved login

- **WHEN** a linked passkey is opened from the login or the passkey list
- **THEN** openPass SHALL match the current vault, account and verified relying party before showing allowed labels. Withhold mismatched or unavailable references and return to the same login without exposing key material.

#### Scenario: X01-08 Finish registration before linking

- **WHEN** the person creates a passkey from site security settings
- **THEN** openPass SHALL leave creation and verification to openWallet and the relying party. Offer a separate association only after confirmed registration. Declining association preserves the site registration and the saved password.

#### Scenario: X01-09 Complete a web sign-in

- **WHEN** a site asks for a passkey and several eligible accounts exist
- **THEN** openPass SHALL require an explicit account choice and wallet confirmation for the current origin, tenant, user and request. Return only the protocol response to the verified requester. Reject late, changed or repeated results.
- **AND** The verified account chooser SHALL have accessible labels. After cancellation, focus SHALL return to the caller without an assertion.

#### Scenario: X01-10 Return to the verified app

- **WHEN** a native app requests the same account
- **THEN** openPass SHALL require a verified caller association and the applicable user verification policy. Refuse a mismatched caller even when the display name matches, and return no response to a different app.

#### Scenario: X01-11 Protect access during replacement

- **WHEN** the owner replaces or removes a passkey
- **THEN** openPass SHALL distinguish local unlink, site deregistration and wallet deletion. Require a successful sign-in with a distinct replacement and explicit wallet approval before retirement. Show any outstanding site or wallet steps separately.

#### Scenario: X01-12 Continue without a connection

- **WHEN** the wallet is unavailable or the person disconnects it
- **THEN** openPass SHALL allow local unlink without deleting a wallet key. Offer retry, site recovery or a deliberate new password path via Quick access. End the pending passkey request first and never submit a password automatically.

#### Scenario: X01-13 Distinguish a lookup failure from absence

- **WHEN** the wallet cannot confirm the connection version or a previously saved reference expires
- **THEN** openPass SHALL clear the current indication, preserve the encrypted local reference as unconfirmed and offer private unlink or a fresh check. Never present a negative without a verified eligible lookup or suppress independent vault use.
- **AND** An unconfirmed account SHALL offer Check in openWallet. Only a verified, unexpired result for the exact HTTPS site, relying party, connection and account may show a positive or negative match, for at most 60 seconds. A change of site, item, revision, account, connection or lock state SHALL clear the indication. A check SHALL NOT link or sign in.

#### Scenario: X01-14 Reject a switched caller

- **WHEN** the request returns after the initiating app, origin, account, tenant or login revision changes
- **THEN** openPass SHALL discard the result, preserve existing bindings and avoid a password fallback or second assertion. Deliver an approved ceremony result only through the original verified platform request.

### Requirement: X02 Agent sign-in via openPass

openPass SHALL limit each agent sign-in to an independently authorized broker action without exposing vault credentials.

#### Scenario: X02-01 Select an eligible login

- **WHEN** the owner reviews a verified agent and task
- **THEN** openPass SHALL show only authorized vaults and eligible login labels, destination, action, duration, use limits and what the agent receives. Hide passwords, codes and reusable session credentials.

#### Scenario: X02-02 Approve a bounded action

- **WHEN** the owner completes any required extra verification and approves
- **THEN** openPass SHALL require a current openWallet grant and independent openPass permission, mediate only the named sign-in, return a scoped outcome and record the acting identity and grant.

#### Scenario: X02-03 Refuse credential disclosure

- **WHEN** an agent requests raw secrets, a passkey assertion, an unapproved site or a mismatched account
- **THEN** openPass SHALL block the action before use, give a redacted reason and require a new authorized request for any scope change.

#### Scenario: X02-04 End agent use

- **WHEN** either product revokes permission, the task completes or a time or use limit is reached
- **THEN** openPass SHALL block further actions and pending retries, show the effective end state and distinguish unconfirmed downstream session termination from local revocation.

#### Scenario: X02-05 Select an eligible login privately

- **WHEN** a reviewer receives a verified wallet request
- **THEN** openPass SHALL display the exact agent, service origin, task and authorized vault choices to the reviewer alone. Check current login eligibility and permissions and return only the scoped selection reference to the matching request.

#### Scenario: X02-06 Explain the agent result

- **WHEN** an owner considers allowing one read
- **THEN** openPass SHALL show the action, target, lifetime, use cap and permitted output. Exclude other vaults, passwords, codes, cookies, tokens and browser control. Explain that previously delivered data cannot be recalled.

#### Scenario: X02-07 Require both decisions

- **WHEN** a reviewer confirms the sign-in and any extra verification
- **THEN** openPass SHALL recheck the live wallet grant, holder proof, ancestors and independent openPass authorization at use. Bind both to the same task and destination. Cancellation, stale proof or a changed request yields no session.
- **AND** Admission SHALL require the same verified holder and composition, audience, task, enrolled item, fixed connector, operation, destination, limits and permitted output as both decisions. Denial, expiry or a scope change SHALL close both pending reviews.
- **AND** The review SHALL identify each product’s decision in accessible text without announcing credentials. A cancelled review returns focus without starting the operation.

#### Scenario: X02-08 Observe managed use

- **WHEN** the broker executes a permitted operation
- **THEN** openPass SHALL allow only the approved action, deliver only the approved result and record the acting agent, grant, time and disposition once. Reconcile uncertain completion before retrying to avoid duplicate use.

#### Scenario: X02-09 Stop a changed request

- **WHEN** an agent requests the password or the destination changes
- **THEN** openPass SHALL refuse before credential use, show a redacted reason and close the unsafe request. Require fresh review for an eligible new action. Never substitute credential disclosure.

#### Scenario: X02-10 Withdraw an active sign-in

- **WHEN** the owner confirms revocation
- **THEN** openPass SHALL block new actions and pending retries immediately, show the effective end time and separate local revocation from unconfirmed provider sign-out. Keep external follow-up visible until verified.

#### Scenario: X02-11 Close the task

- **WHEN** the owner disables future requests or the current run ends
- **THEN** openPass SHALL show which login and task are affected, close the managed session when required and record confirmed closure separately from pending termination. A later sign-in needs fresh approval.

#### Scenario: X02-12 Deny an incomplete admission

- **WHEN** the agent has a wallet decision but the broker lacks enrollment, a current grant, a matching proof, an allowed connector or an exact destination
- **THEN** openPass SHALL refuse before credential retrieval or upstream contact, record a safe reason and withhold the picker contents from the agent. No human session or saved login selection substitutes for broker authority.
- **AND** A sample report or a login in a human vault SHALL NOT add a connector, authorize browser control or expand the configured broker operation. Without a separately authorized operation the sign-in SHALL remain unavailable.

#### Scenario: X02-13 Reconcile a revoked operation

- **WHEN** revocation arrives after one dispatch was admitted but before its response is known
- **THEN** openPass SHALL reject later admissions and retries, reconcile the admitted operation once under its original output limits and separate the service result from unconfirmed provider sign-out. Never promise that already delivered data can be recalled.
