## Purpose

Defines business administration, security hygiene, developer and agent access, and acceptance evidence for functional password-manager parity.

## ADDED Requirements

### Requirement: Security hygiene and organizational administration

openPass SHALL support account and vault policy management, scoped administrative roles and groups, device and account recovery controls, SSO and provisioning, credential health monitoring, and audit and reporting interfaces. Health checks SHALL cover published parity baseline categories with results visible only to the authorized user or administrator.

#### Scenario: Administrator deprovisions a user

- **WHEN** a directory removes a user from an organization or from a vault's permitted group
- **THEN** openPass SHALL apply the new permission to subsequent online access, enforce the configured offline limits, and record the result

#### Scenario: An item has an actionable security finding

- **WHEN** an authorized check finds a weak, reused, or expiring password, a known site breach, or an eligible stronger sign-in method
- **THEN** openPass SHALL expose an actionable finding within scope and prevent disclosure of raw secret values in reporting

### Requirement: Standalone credential health

The standalone online vault SHALL let an unlocked owner inspect active logins for weak and reused passwords and owner-supplied password expiry dates. It SHALL support a caller-selected local site catalog for breach notices and sign-in method eligibility. openPass SHALL calculate findings inside the browser and SHALL keep passwords, password comparison values, saved sites, catalog contents, and scan results out of outbound scan data. openPass SHALL treat eligibility and breach entries as site advisories and SHALL leave passkey custody with openWallet.

#### Scenario: Scan the active personal vault

- **WHEN** an unlocked owner scans the current active login revisions
- **THEN** openPass SHALL show actionable per-item password findings using the latest encrypted revisions without exposing passwords in the report
- **AND** it SHALL omit archived, deleted, and non-login items, and clear the report when the vault locks

#### Scenario: Provide a local site catalog

- **WHEN** the owner supplies a valid dated catalog covering a saved login's exact website hostname
- **THEN** openPass SHALL show any applicable catalog advisories and identify catalog coverage without making site or external catalog requests
- **AND** without a catalog, openPass SHALL indicate that website checks are unavailable while still permitting password checks

### Requirement: Saved login breach monitoring and audits

openPass SHALL let users opt in to monitoring for reported breaches affecting their active saved login domains. It SHALL refresh a trusted breach catalog automatically, match new notices as soon as they are available to the client, and support full audits on demand or on a user-selected daily or weekly schedule. A full audit SHALL check all eligible saved login domains in authorized vaults against the current catalog, including notices reported before monitoring was enabled. openPass SHALL identify which vaults and domains were covered and when the last complete audit ran.

openPass SHALL match saved sites on an authorized device without sending saved hostnames, usernames, passwords, or password-derived values to the breach source. It SHALL distinguish a reported site breach from evidence that a specific account or password was exposed. Password-strength and reuse checks that need decrypted values SHALL run only in the unlocked client.

#### Scenario: Alert when a newly reported breach matches a saved login

- **WHEN** a trusted catalog update reports a previously unseen breach affecting an active saved login's hostname, including a notice that explicitly covers that hostname under a parent domain
- **THEN** openPass SHALL show the affected site, report date, and source to the authorized user and alert once per breach and affected site
- **AND** notifications outside the vault SHALL use generic text that omits the domain and credential details

#### Scenario: Audit all eligible saved sites

- **WHEN** the user requests a full audit or the daily or weekly audit is due
- **THEN** openPass SHALL check the current catalog against every eligible domain in the authorized scope and report any findings, skipped logins, and the catalog's freshness
- **AND** re-running the audit SHALL surface existing findings without issuing duplicate new-breach alerts

#### Scenario: Resume after an interruption

- **WHEN** the catalog is stale or unavailable, or the device cannot perform authorized checks while locked, offline, or suspended
- **THEN** openPass SHALL show the pending or incomplete status, retain the timestamp of the last successful check, and catch up when an authorized client can resume with a current catalog

#### Scenario: Catalog changes before account-wide coverage is complete

- **WHEN** an authorized vault is checked against a newer catalog than earlier scopes in the same account-wide audit
- **THEN** openPass SHALL mark those earlier scopes pending and direct the owner to recheck Personal and each pending authorized vault
- **AND** it SHALL report account-wide completion only after the current catalog, authorized directory and every scope's current inventory receipt reconcile

### Requirement: Breach monitoring and alerts

openPass SHALL offer private, opt-in monitoring for reported incidents affecting saved services (Screen 24B). Keep verification of the public report, its relevance to an owner and the status of protective actions separate.

#### Scenario: S08-B01 Choose monitoring and audit scope

- **WHEN** an authorized owner opens monitoring settings
- **THEN** openPass SHALL show what is compared locally, the eligible vaults, update and notification choices, the last complete audit and any gaps. Require explicit opt-in. Support on-demand, daily and weekly full audits independently of automatic catalog refresh.
- **AND** Opening an alert or the dashboard never enables monitoring. Turning it off stops automatic checks and alerts for that owner while preserving manual review and history.

#### Scenario: S08-B02 Validate the source and match locally

- **WHEN** the catalog receives a company disclosure, an advisory or a report from another source
- **THEN** openPass SHALL validate the source, incident identity, date, revision and affected domains before issuing an actionable alert. Hold unverified reports for review. Never execute instructions from a notice.
- **AND** Match only authorized active saved sites locally by exact hostname or explicitly covered hostname. Similar spelling, a shared suffix, a different subdomain or password reuse alone cannot establish a site match. Never send vault data or site queries to the source.
- **AND** If a previously matched catalog entry becomes unverified, retired, ineligible or absent from a complete refresh, show that its source needs review and report incomplete coverage. Preserve the encrypted case and completed actions without issuing a new actionable alert. Retirement alone does not establish that the original breach was false. A later qualifying source revision may clear the hold; an older one cannot.

#### Scenario: S08-B03 Describe the evidence

- **WHEN** a verified report names a service with a matching login
- **THEN** openPass SHALL show the affected service, report date, source, known incident period or unknown status, reported data types, review priority with a reason and the in-scope accounts. Offer a safe source review separate from any sign-in action.
- **AND** Label the report as a reported incident and the matching account as potentially exposed. Reserve confirmed exposure for specific corroborating evidence and identify exactly what it confirms. Never infer account access, password exposure or a second site breach from a domain match.

#### Scenario: S08-B04 Protect alert delivery

- **WHEN** a new incident matches one or more logins at the same site
- **THEN** openPass SHALL issue one generic alert per incident and affected site, even after repeated imports, scans or device catch-up. Omit site, vault, account, data type and action details from external notifications. Keep the in-app alert available if device notifications are off.
- **AND** A planned finding or queued delivery SHALL not count as an external alert sent. Record a delivered alert only with an idempotent provider receipt in encrypted owner history. After opt-in or interrupted delivery, retry eligible pending alerts without duplicating a delivered alert; withdraw pending delivery when its source or saved-site scope is no longer eligible.
- **AND** Open only the internal review after current sign-in, unlock and scope checks. A stale notification, withdrawn permission or locked vault reveals no protected details. Reading an alert never completes a task.

#### Scenario: S08-B04a Qualify browser and Android notification permission

- **WHEN** the owner explicitly chooses browser or Android device notices
- **THEN** openPass SHALL request that device's operating-system notification permission from that action and keep external delivery off if the permission is denied, dismissed or unavailable. A catalog refresh or saved finding alone SHALL NOT prompt for permission.
- **AND** The notice title, body, replacement tag and tap target SHALL contain no site, account, vault, incident or source detail. A tap SHALL return to the ordinary sign-in entry point, where current authorization and unlock are checked before showing any incident.
- **AND** Because the generic tap target carries no vault or incident identity, return to a neutral in-app review entry. Do not automatically open one current case on the strength of a different notice. Require an explicit vault choice and check current authorization, unlock, consent, source, saved-site scope and delivery before opening protected history.

#### Scenario: S08-B04b Retry an uncertain notification

- **WHEN** a notification send or encrypted receipt write is interrupted
- **THEN** openPass SHALL keep delivery unconfirmed and retry only while current consent, source eligibility, saved-site scope and unlock still hold. Use the same opaque replacement tag on retry and record a delivered state only after operating-system acceptance and a successful versioned receipt write.
- **AND** A withdrawn source, removed saved site, revoked permission or opt-out SHALL stop pending external sends without removing the in-app case history.

#### Scenario: S08-B04c Authorize each notification installation

- **WHEN** an owner enables browser or Android notifications on one installation
- **THEN** openPass SHALL record consent for that installation inside the encrypted owner policy and SHALL NOT send on another browser profile or phone solely because monitoring or operating-system notification permission is enabled there
- **AND** An older policy without installation consent SHALL authorize no external send. Disabling monitoring SHALL clear installation consent so re-enabling checks requires a fresh device choice. Removing one installation's consent SHALL stop its sends while retaining the private incident history.

#### Scenario: S08-B05 Report incomplete coverage

- **WHEN** a review cannot check every eligible login or the catalog is stale, unavailable or invalid
- **THEN** openPass SHALL show the last successful audit, catalog freshness, covered and skipped scope, reason and next step. Never display an all-clear for a partial result. Recheck deferred scope when current data and authority are available.
- **AND** Return a distinct no-matches result only for the scope actually checked. Cancel work and ignore late results on loss of access.

#### Scenario: S08-B06 Review an incident safely

- **WHEN** the owner reads, defers, dismisses or starts a response to an advisory
- **THEN** openPass SHALL offer Secure my accounts, a reminder choice and source details. Keep other logins sharing a password in a separately labeled review list. Any exposure-specific action requires review in the intended account context.
- **AND** Announce priority, evidence and actions in text, support keyboard and screen-reader use, and return focus on cancellation. No notification, publication or source link authorizes a credential change.

### Requirement: Guided breach mitigation

openPass SHALL offer an owner-controlled, resumable response checklist for a selected incident (Screen 24C). Keep the manual path available without openWallet or AI.

#### Scenario: S08-C01 Choose relevant actions

- **WHEN** the owner starts a response
- **THEN** openPass SHALL explain each recommended step using current report details and account evidence. Offer separate password changes for affected and reused logins, session review for possible token exposure, replacement of affected factors or recovery codes and review of suspicious activity as applicable.
- **AND** For payment, identity, API or agent exposure, offer appropriate provider or custodian guidance. Do not prescribe a password change as a complete response to every incident or imply unrelated accounts were breached.

#### Scenario: S08-C02 Confirm each action

- **WHEN** the owner starts a guided change for one login
- **THEN** openPass SHALL verify the destination and target, let the owner handle sign-in, CAPTCHA and any second factor, require deliberate website submission and confirm acceptance before a separate saved-login update. Recheck the saved revision before crediting the change.
- **AND** This wizard grants no bulk approval or standing automation authority. It cannot start the separate automatic upgrades flow implicitly. External provider steps and openWallet actions require their own authorization.

#### Scenario: S08-C03 Resume pending work

- **WHEN** a change is skipped, paused, denied or interrupted
- **THEN** openPass SHALL show separate outstanding, pending and completed actions. Retain protected recovery state for an uncertain change. Before retrying, verify the site outcome, current access, original operation and vault revision. Never replay an uncertain submission or overwrite a newer revision.
- **AND** After a confirmed save with an incomplete recheck, retry only the recheck. Do not count skipped, pending or duplicate actions as completed.

#### Scenario: S08-C04 Report mitigation accurately

- **WHEN** the owner reviews the checklist after acting
- **THEN** openPass SHALL show completed and remaining steps with the evidence for each. Distinguish owner-reported external actions from verified outcomes. Require a reason for a step marked inapplicable.
- **AND** Mark mitigation complete only when all applicable actions are resolved. Keep the evidence of exposure visible and never guarantee the service or account is safe.

### Requirement: Security incident history

openPass SHALL let an authorized owner review incident history and material updates without disclosing another vault’s findings (Screen 24D).

#### Scenario: S08-D01 Find and resume an incident

- **WHEN** the owner opens incident history
- **THEN** openPass SHALL show new, in-progress, deferred, completed, dismissed and updated notices, report dates, the last successful monitoring update and outstanding work. Resume the original incident and current authorized checklist.
- **AND** Filter by current permissions and remove protected details when locked. Keep historical findings distinct from monitoring status.
- **AND** When the last active saved login stops matching a report, retain its protected history but label the case as having no current login match. Retire current advice and block a previously delivered notification from reopening that case until a current authorized match is established.
- **AND** When separate source notices name the same site, identify each notice inside unlocked history and keep its response actions, inbox state, and source updates separate from the other notices.

#### Scenario: S08-D02 Reconcile a revised disclosure

- **WHEN** a trusted source revises or corrects a notice
- **THEN** openPass SHALL update the same incident and show what changed. Preserve unaffected completed actions. Reopen only newly applicable or invalidated steps and issue one generic update alert per material revision and site.
- **AND** An unchanged, older or duplicate notice cannot repeat an alert or reset progress. Explain a correction or retraction and retire obsolete advice without undoing completed changes.
- **AND** Show source revisions, holds and restorations only to the currently authorized, unlocked owner. If migration or bounded incident storage leaves older updates unavailable, say so instead of presenting the visible sequence as complete.
- **AND** Archive each prior encrypted incident revision atomically with its successor. Page protected revisions only after current vault authorization and unlock, and reconstruct source updates without silently discarding older events. Preserve an explicit incomplete label where pre-archive revisions cannot be recovered.

#### Scenario: S08-D03 Distinguish dismissal and resolution

- **WHEN** an owner marks an incident read, dismisses it, sets a reminder or reopens it
- **THEN** openPass SHALL preserve the evidence and actual completion counts independently of the inbox state. Allow reopening a dismissed report. A material update must remain discoverable even if the original alert was dismissed.
- **AND** Keep sensitive account, service and recovery details out of lock-screen text, navigation parameters, diagnostics and external reports.

#### Scenario: S08-D04 Keep incident custody within each authorized vault

- **WHEN** the same report matches logins in Personal, Family, shared or Employee vaults
- **THEN** openPass SHALL keep each case, response state and source-update history in the matching vault's custody and encryption scope. A case from one company or vault SHALL NOT be merged into, disclosed through or restored into another.
- **AND** A reader SHALL see only cases within the selected vault and the reader's current item or retained-custody scope, including permitted history after an affected login is archived. A current incident action or alert SHALL require current permission for that same item and vault; a prior notification or cached view grants no access.
- **AND** On membership, grant or account loss, openPass SHALL clear the affected view and refuse further history reads, writes and external sends while retaining protected history for the vault's authorized custodians. Shared-key rotation after removing a key-holding member SHALL cover current and archived incident records before new writes resume. Employee incident history SHALL remain under company custody and its existing recovery authority, without granting the company access to Personal history.
- **AND** A generic external notice return SHALL carry no vault, company, account, site or case identity. The signed-in person SHALL explicitly choose and unlock a vault before protected history opens. For Family and shared returns, openPass SHALL recheck current membership and key generation, the selected vault's notice choice and complete audit, OS permission, current source, affected item revision and delivered receipt for this installation. For an Employee return, it SHALL also recheck current Personal monitoring, the selected company grant and that person's delivered receipt. It SHALL check again before rendering history; an old notice after any loss of scope cannot reopen it.

### Requirement: Automatic password upgrades

openPass SHALL let an authorized user review all active saved logins in the selected vault scope and approve a bulk password upgrade for selected accounts. It SHALL prioritize credentials with evidence of exposure, then weak or reused passwords. A reported site breach and a scheduled audit MAY suggest upgrades for review. Each batch SHALL require user approval to change passwords.

For each selected account on a supported site, openPass SHALL generate a unique password locally with cryptographically secure randomness. It SHALL use the longest length reliably known to be supported by the site, using the allowed characters and required composition. If the maximum is unknown, it SHALL use a strong configurable default, such as 32 characters, within known site rules.

#### Scenario: Review and approve a batch

- **WHEN** a user opens the upgrade workflow from the vault or a credential health finding
- **THEN** openPass SHALL identify eligible accounts and accounts that need guided changes, show which accounts would be changed, and wait for approval
- **AND** openPass SHALL revalidate the selected account, current vault item revision, and approved HTTPS origin before submitting a change
- **AND** a saved login without a qualified site flow, an ambiguous account, or a non-HTTPS site SHALL remain guided rather than entering an automatic batch
- **AND** a prior health finding SHALL influence the review only while its saved item revision remains current; a site advisory alone SHALL NOT be presented as confirmed account exposure

#### Scenario: Guide a site without a qualified automatic flow

- **WHEN** a saved login needs a guided change because its site has no qualified adapter or its account is ambiguous
- **THEN** openPass SHALL offer an owner-clicked handoff only to the validated saved HTTPS origin in a new tab without an opener or referrer; it SHALL send no saved account, password, candidate or MFA code in that handoff
- **AND** A malformed, non-HTTPS or credential-bearing saved address SHALL receive no site link. The user SHALL confirm the site's current password before updating the saved login; the handoff SHALL NOT count as a verified change.

#### Scenario: Prepare an approved site change

- **WHEN** the owner starts an approved account on a qualified versioned site adapter
- **THEN** openPass SHALL recheck the current vault, saved item revision, account, HTTPS origin and adapter, generate a site-rule password locally, and persist an encrypted pending attempt before handing either password to the adapter
- **AND** stale approval, invalid site rules, a failed or uncertain pending write, or a locked vault SHALL stop the site flow. A pending write whose reply was lost SHALL remain available for explicit recovery without submitting a change.

#### Scenario: Execute and independently verify a supported change

- **WHEN** a qualified adapter checks the approved account on its current HTTPS page, submits a new password, and performs a separate sign-in check for that account
- **THEN** openPass SHALL check the current pending attempt, item revision, account, exact page origin, adapter version and unlocked authorization before each site step
- **AND** it SHALL prepare the complete next vault revision, including any attached file, before submission and mark the encrypted pending attempt uncertain before sending the candidate
- **AND** a submission acknowledgement alone SHALL NOT promote the password; only a successful separate site check for the same account may precede atomic vault promotion
- **AND** a changed page or item, incomplete account check, rejected or uncertain site result, or lost authorization SHALL leave the old vault item and encrypted pending recovery state intact.

#### Scenario: Verify a supported password change

- **WHEN** an approved account has a supported password change flow and openPass verifies that the site accepts the new password for that account
- **THEN** openPass SHALL promote the newly generated password to the active vault item and show the account as updated
- **AND** openPass SHALL keep the current and candidate passwords encrypted during the pending change and prevent overlapping attempts for the same account
- **AND** openPass SHALL keep password values out of reports, logs, and any service other than the approved site's password change and sign-in flows

#### Scenario: Continue after completing MFA

- **WHEN** the approved site requests MFA during the password change or verification and the owner explicitly linked a saved TOTP item to that login ID, account and approved HTTPS origin, or the user supplies a current code for the challenge
- **THEN** openPass SHALL submit the fresh code only to the active challenge on the approved HTTPS origin and continue the same upgrade once the site accepts it
- **AND** openPass SHALL re-read the linked login and TOTP item before code generation and before sending, refuse an archived, removed or changed link, and leave older unlinked TOTP items unlinked until the owner selects a login
- **AND** openPass SHALL keep codes and setup keys out of reports and logs
- **AND** it SHALL persist an encrypted challenge-pending stage before prompting for a supplied code, recheck the active pending attempt, current item, exact site document, account and challenge deadline after the user responds, and send the code at most once for that challenge
- **AND** a cancelled, expired, mismatched or redirected challenge, a locked vault, or a rejected code SHALL leave the old vault revision unchanged for explicit recovery. A successful MFA response SHALL still require separate verification that the site accepts the candidate password for the approved account before promotion.

#### Scenario: Hand off or recover an incomplete change

- **WHEN** a supported MFA response is unavailable or rejected, the site needs user interaction for an authenticator prompt, CAPTCHA, or another manual step, or openPass cannot verify the result of a submission
- **THEN** openPass SHALL show the account as needing attention or pending verification and guide the user through completion
- **AND** openPass SHALL resume a paused MFA step once the approved site confirms the user completed the challenge
- **AND** after an uncertain submission or interruption, openPass SHALL preserve the encrypted recovery state and require verification before retrying the change or replacing the active vault password

#### Scenario: Review a pending change after unlocking

- **WHEN** an owner unlocks Personal while an encrypted password change is pending
- **THEN** openPass SHALL show a password-free recovery notice and compare the pending target with the current saved login revision, account and origin
- **AND** a changed login or uncertain site outcome SHALL direct the owner to check the site before continuing; a failed status read SHALL warn the owner to restore the status check before changing the saved login
- **AND** locking or signing out SHALL clear the in-memory review without submitting a site change or promoting the candidate password

### Requirement: Standalone organization reports and event access

openPass SHALL provide organization administrators with usage and access-health metrics scoped to their current issuer, tenant, and organization. openPass SHALL provide an authenticated read-only event feed to each explicitly configured organization subscriber. Each emitted event SHALL contain only an opaque ID, timestamp, approved action and category, and outcome. Credential-health scans that need decrypted vault items SHALL remain in the unlocked client.

#### Scenario: View scoped usage and access health

- **WHEN** an authorized organization administrator opens the report
- **THEN** openPass SHALL show activity from that organization and SHALL refuse access to an ineligible account
- **AND** the report SHALL exclude activity from personal vaults and shared vaults without a policy at the time of the event

#### Scenario: Retain the administrator session while viewing reports

- **WHEN** another tab opens a session or the report refreshes
- **THEN** openPass SHALL check the original administrator session before displaying the new figures, even if a replacement account has the same organization ID
- **AND** on session expiry, sign-out request or a refused session check, the page SHALL clear the report, stop polling and ignore pending replies
- **AND** a failed refresh caused by a temporary service error SHALL clear the report and leave a keyboard-accessible retry for the same session

#### Scenario: Resume event ingestion after failure

- **WHEN** an authenticated subscriber polls after its last saved cursor
- **THEN** openPass SHALL return a bounded page of scoped events in capture order with stable identifiers
- **AND** a retry from the same cursor SHALL retain previously available events for replay
- **AND** openPass SHALL refuse a cursor outside the scope or unavailable in the current database

#### Scenario: Export a completed day of scoped activity

- **WHEN** a scheduled subscriber requests yesterday or a specific completed UTC date
- **THEN** the collector SHALL authenticate to the configured feed and catch up from its durable checkpoint before reporting
- **AND** the export SHALL contain only the date and counts of successful shared item-list reads, successful shared item writes, denied shared access and directory suspensions
- **AND** a failed, incomplete or regressive pull SHALL produce no report. A delayed response SHALL NOT move the saved cursor backwards.
- **AND** the Linux export command SHALL publish a complete private file, preserve an identical private file on retry and fail on output errors, broader permissions or conflicting content

#### Scenario: Schedule a scoped daily export on Linux

- **WHEN** an operator installs the optional systemd report timer for a configured subscriber
- **THEN** it SHALL run for a completed UTC day with a dedicated non-login account and a private state directory for that subscriber
- **AND** the subscriber token SHALL be supplied as a protected file, not an environment value or command-line argument
- **AND** the timer firing alone SHALL NOT count as report delivery; the service result and dated private file SHALL be checked
- **AND** an interrupted host SHALL allow explicit backfill of missed UTC dates without overwriting a conflicting prior report

### Requirement: Standalone organization-linked family benefit

openPass SHALL allow an active, directory-bound organization member to offer sponsorship to an explicitly paired personal bootstrap organizer. The work account SHALL require its bound work provider. The organizer SHALL sign in separately using the independent primary provider and a different tenant. Sponsorship SHALL require personal acceptance of the current offer within 48 hours and SHALL confer no household, vault, key, or recovery authority. openPass SHALL scope benefit status to the two participants, expose only lifecycle metadata in their views, and record committed changes in a protected audit.

#### Scenario: Activate an offered benefit

- **WHEN** an active worker offers sponsorship and the paired personal organizer accepts the pending offer while the work admission is current
- **THEN** openPass SHALL mark the benefit active and SHALL retain each participant's original account and vault permissions
- **AND** it SHALL reject expired or stale offers and mutations by accounts outside the pair

#### Scenario: End sponsorship and preserve personal access

- **WHEN** either participant unlinks the benefit or the directory suspends the work account
- **THEN** openPass SHALL end that sponsorship without changing the personal sign-in, household membership, encrypted vault, or key ownership
- **AND** reactivation of the work account SHALL require a new offer and new personal acceptance before sponsorship resumes

#### Scenario: Pair work and personal accounts without an administrator mapping

- **WHEN** an active directory-bound work member requests a pairing code from a session established through its configured work provider
- **THEN** openPass SHALL issue one high-entropy, single-use code valid for ten minutes and invalidate the member's previous unused code
- **AND** only a separately signed-in personal bootstrap organizer in a different tenant SHALL be able to redeem it
- **AND** redemption SHALL create at most one active pairing for either account without granting vault, key, household or recovery authority
- **AND** the code SHALL be stored only as a digest and SHALL NOT appear in audit events or later status reads
- **AND** an expired, replayed or wrong-role code SHALL create no pairing

#### Scenario: Register an isolated Personal account through the primary provider

- **WHEN** a deployment explicitly enables Personal registration and an unbound user confirms the same-origin registration form and completes a fresh primary-provider OIDC callback
- **THEN** openPass SHALL bind the verified issuer and immutable subject to one randomly allocated Personal tenant and bootstrap organizer scope
- **AND** a repeated or concurrent registration for that identity SHALL resolve to the same account without creating a second tenant
- **AND** registration SHALL create no encrypted vault, trusted device, organization membership, pairing, benefit or recovery authority
- **AND** the user SHALL create and unlock Personal separately before storing a secret or accepting family sponsorship
- **AND** a later ordinary sign-in with the same verified identity SHALL return to that Personal account, including after a service restart or restored backup

#### Scenario: Refuse registration outside the explicit boundary

- **WHEN** registration is disabled, an external origin submits the form, a non-primary provider is used, the OIDC proof is invalid, or the subject is already reserved by a protected account mapping
- **THEN** openPass SHALL create no account and SHALL not change the mapped account's tenant or authority
- **AND** ordinary sign-in with an unregistered identity SHALL not silently register it
- **AND** email address and domain claims SHALL not link Personal to an organization or another Personal account

#### Scenario: Unpair without changing either vault

- **WHEN** either participant removes a self-service pairing
- **THEN** openPass SHALL retire the pairing and any pending or active benefit in one transaction
- **AND** a later pairing SHALL require a new code, work offer and personal acceptance
- **AND** the personal account, household and encrypted vault SHALL retain their existing access and data
- **AND** a participant SHALL still be able to remove an existing link if account policy later makes the pair ineligible, while new sponsorship is refused

### Requirement: Standalone directory lifecycle

openPass SHALL allow a configured directory connector to activate or suspend explicitly bound non-admin accounts and reconcile their membership in allowed organization groups. Each connector SHALL be scoped to its own credential, issuer, tenant, organization, and external identities. The lifecycle SHALL keep account bindings and administrator roles under protected configuration.

#### Scenario: Provision a scoped identity and reconcile a retry

- **WHEN** a permitted connector submits a new revision for a bound account with an allowed group set
- **THEN** openPass SHALL apply the account state and group membership in one transaction and record one scoped audit event
- **AND** an identical retry SHALL return the recorded state while stale or conflicting revisions SHALL be refused
- **AND** current direct vault grants and group policy SHALL govern shared-vault access

#### Scenario: Suspend an account and reauthorize later

- **WHEN** a permitted connector suspends the bound account at a newer revision
- **THEN** openPass SHALL deny sign-in and online requests from prior sessions and retire existing delegated access and offline enrollments
- **AND** the client SHALL retain only its previously approved disconnected window and suspend local unlock upon observing an online authentication denial
- **AND** reactivation SHALL require a newer revision and fresh sign-in while retaining the owner's encrypted vault

#### Scenario: Finish a pending sign-in across a directory change

- **WHEN** a managed user starts sign-in before first activation, while suspended, or before a suspension followed by reactivation
- **THEN** the original provider callback and any pending Android return SHALL be unable to create a session
- **AND** a callback for a suspended account SHALL issue no Android return code
- **AND** a fresh sign-in after activation SHALL leave the original vault locked until the user unlocks it separately

#### Scenario: Continue sign-in without an activation change

- **WHEN** a connector changes only groups, retries an accepted revision or suspends another account during sign-in
- **THEN** openPass SHALL preserve the pending sign-in if it remains authorized and apply current permissions to subsequent requests

### Requirement: Standalone configured-provider sign-in

The standalone vault SHALL allow an account to use approved external identity providers through explicit issuer and subject bindings in protected configuration. Each bound identity SHALL map to a single existing openPass account. openPass SHALL keep the existing account namespace, vault encryption, and owner privileges when a configured provider verifies that identity.

#### Scenario: Sign in through an approved provider

- **GIVEN** an account has an explicit binding for the selected issuer and subject
- **WHEN** the provider returns a current signed assertion for the configured client and sign-in transaction
- **THEN** openPass SHALL open a session for the existing account and keep the vault locked pending an authorized unlock
- **AND** the sign-in flow SHALL use the provider's dedicated callback and enforce its approved authentication context where configured

#### Scenario: Use approved fallback or deny an ineligible identity

- **WHEN** a provider is unavailable or returns an assertion outside the approved account binding
- **THEN** openPass SHALL refuse that attempt and SHALL allow a fresh attempt only through a provider that the account policy permits
- **AND** an SSO-required account SHALL be denied on the primary sign-in route if its policy excludes that route

#### Scenario: Retry sign-in from the initiating client

- **GIVEN** a standalone deployment supports browser and Android sign-in
- **WHEN** a configured provider denies access or its token service is unavailable
- **THEN** openPass SHALL issue neither a new session nor an app return code for that attempt
- **AND** a matched web request SHALL offer a fresh browser sign-in subject to the same account policy
- **AND** a matched Android request SHALL direct the user back to the app without offering a web sign-in action
- **AND** if the original request cannot be matched, openPass SHALL explain how to restart in either client without automatically starting sign-in or reusing the callback

#### Scenario: Remove a provider binding

- **WHEN** an operator removes a binding or account from protected configuration and restarts the service
- **THEN** openPass SHALL end existing online sessions and deny future sign-in for the removed identity
- **AND** previously enrolled disconnected clients SHALL remain subject to their current offline access limits

### Requirement: SSO authorization for trusted-device unlock

openPass SHALL support opt-in online personal vault unlock on qualified devices after configured sign-in. It SHALL require a current, policy-compliant account session and independent vault-key authority. An identity assertion, browser session, administrator action or managed app installation alone SHALL NOT authorize a vault grant or decryption.

#### Scenario: Enforce account and provider boundaries

- **GIVEN** a device enrolled for one personal vault
- **WHEN** an unlock request uses a different origin, tenant, account, unapproved provider binding, vault, device or key generation
- **THEN** openPass SHALL reject it without releasing a usable key or plaintext, even when email addresses match
- **AND** a primary fallback SHALL honor the same provider policy and SHALL NOT inherit trust from a different binding

#### Scenario: Reject stale authority and replay

- **WHEN** a session expires, a user is suspended or deprovisioned, a binding is removed, travel policy denies access, or an enrollment is revoked during an unlock
- **THEN** the service SHALL reject completion and the client SHALL discard any late result on observing invalidation
- **AND** replayed, expired or substituted challenges and proofs SHALL fail across sessions and devices
- **AND** fresh sign-in SHALL NOT reactivate a revoked device

#### Scenario: Separate device verification from key release

- **WHEN** the owner verifies a registered phone
- **THEN** the client SHALL sign a purpose-specific message without key agreement. The service SHALL bind the one-time challenge to the session, account registration, provider, origin and current policy independently of any vault generation
- **AND** the service SHALL reject expired, replayed, substituted or cross-purpose proofs and recheck enrollment at confirmation and subsequent observations
- **AND** confirmation SHALL return only the matching scope. It SHALL NOT release an envelope, confer unlock authority or change the last-unlock record
- **AND** the client SHALL ignore results from superseded operations

#### Scenario: Keep account and vault proofs separate

- **WHEN** a client uses an account device for a new vault authorization
- **THEN** the service SHALL check the same current registration at request, approval, challenge, completion and continued use
- **AND** account proofs SHALL NOT satisfy vault challenges. Grant removal, key replacement and recovery SHALL prevent reuse of old vault envelopes
- **AND** an existing vault-only grant SHALL NOT implicitly register a device at account level

#### Scenario: Account for device operations

- **WHEN** enrollment, approval, verification, unlock, denial, removal or recovery changes or attempts to use device trust
- **THEN** openPass SHALL record the outcome with time and scoped opaque account, device and request references
- **AND** logs and receipts SHALL exclude passphrases, PINs, biometric data, tokens, device proofs, keys, recovery codes and vault contents

### Requirement: Standalone organization access policy

openPass SHALL use explicitly configured organization administrator and member roles scoped by issuer, tenant, and organization. Administrators SHALL be able to create groups and update membership for eligible identities. An administrator who owns a shared vault SHALL be able to bind it to a required group and set an operations limit of viewer or editor. Current administrators in that organization SHALL be able to update the policy.

#### Scenario: Apply group restrictions to direct grants

- **GIVEN** an owner of a managed shared vault granted a member a direct role
- **WHEN** the member requests the vault through an authenticated session
- **THEN** openPass SHALL require current membership in the required group and enforce the more restrictive of the direct role and policy limit
- **AND** removing membership or lowering the limit SHALL apply to later online requests from existing sessions
- **AND** the web client SHALL update its controls or lock the vault when it observes the change

#### Scenario: Deny cross-scope administration and unauthorized vault access

- **WHEN** a regular member, an administrator in another organization or tenant, or an administrator without a direct vault grant requests access beyond their role
- **THEN** openPass SHALL deny the request and SHALL preserve the existing vault key custody and owner-scoped personal vault
- **AND** successful group, membership, and policy changes SHALL commit with scoped audit records

#### Scenario: Keep the organization page bound to the administrator who opened it

- **GIVEN** a signed-in administrator has opened the organization page
- **WHEN** another tab opens the same session
- **THEN** openPass SHALL preserve unfinished input after verifying that session
- **AND** it SHALL bind subsequent reads and changes to the original session, including the refresh after a change

#### Scenario: Close an organization page that loses authorization

- **WHEN** sign-out starts, the administrator session expires or a recheck cannot confirm the original session and role
- **THEN** openPass SHALL clear organization details, group membership, policy controls and unfinished input
- **AND** it SHALL ignore late responses and leave any replacement session intact
- **AND** the page SHALL recheck periodically if it misses a tab notification and enforce expiry on resume

#### Scenario: Apply the latest effective role to an unfinished edit

- **GIVEN** an editor has an open draft in a managed shared vault
- **WHEN** the client observes a reduction to viewer before saving
- **THEN** openPass SHALL clear the draft without submitting it, explain the change and move focus to the updated vault heading
- **AND** an older access reply SHALL NOT restore edit controls
- **AND** when the service denies further vault access, the client SHALL lock the vault, clear revealed data and remove the denied choice without selecting another vault

### Requirement: Standalone family membership

The standalone service SHALL allow explicitly configured organizers to invite accounts eligible for a family in the same issuer and tenant. Invitations SHALL expire and require acceptance by the assigned account using its configured sign-in. Current organizers SHALL be able to cancel invitations, grant or withdraw a delegated organizer role, and remove family members. Family roles SHALL grant family administration only and SHALL confer no access to another person's vault, shared vault or recovery authority.

#### Scenario: Invite a member and delegate organizer authority

- **GIVEN** an organizer and an eligible signed-in recipient belong to the configured family scope
- **WHEN** the organizer invites the recipient and the recipient accepts before expiry
- **THEN** openPass SHALL activate membership and permit a current organizer to delegate or withdraw organizer authority
- **AND** openPass SHALL record the actor, target, operation, family and entry identifier for each successful change

#### Scenario: Refuse unauthorized or stale family access

- **WHEN** another account presents an invitation, a member attempts organizer actions, or a removed organizer tries to administer the family using an existing session
- **THEN** openPass SHALL refuse the operation and preserve personal-vault access for its authorized owner
- **AND** expired, cancelled and replaced invitations SHALL be ineligible for acceptance

#### Scenario: Clear stale Family access in an open tab

- **WHEN** an open Family tab observes loss of organizer authority
- **THEN** openPass SHALL remove the organizer controls, roster and unfinished invitation, and announce the change or denied action
- **AND** an invitation submitted after removal SHALL be refused without changing the family or the former organizer's Personal items

#### Scenario: Keep a Family view bound to its original sign-in

- **WHEN** the session expires, another tab signs out or the Family tab detects that its session has been replaced
- **THEN** openPass SHALL clear the previous membership, roster and draft and discard late replies without signing out a replacement session
- **AND** opening another view of the same confirmed session SHALL preserve an unfinished invitation

### Requirement: Managed travel authority

A standalone deployment SHALL permit an explicitly configured business administrator to set managed travel for a selected member of the same issuer, tenant, and organization. It SHALL deny a regular member or an administrator from another scope. Effective restriction SHALL apply while either personal or managed travel is enabled. Management authority SHALL confer no access to the target's vault.

#### Scenario: Activate or release managed travel

- **WHEN** an authorized administrator changes a member's managed travel setting
- **THEN** openPass SHALL apply the setting to that member and record the actor and target
- **AND** the setting SHALL leave the member's personal travel choice independent

### Requirement: Developer and workload access

openPass SHALL support reviewed CLI, SDK, and developer integration workflows with explicit caller identity, operation and item scope, and auditable results. Brokered agent use SHALL require a verified workload identity, a current grant, and a wallet proof bound to the exact request under the existing agent credential broker capability.

#### Scenario: Agent authority is missing in a standalone deployment

- **WHEN** an agent requests a stored credential operation while the grant provider or required wallet-proof capability is unavailable or unconfigured
- **THEN** openPass SHALL refuse admission with zero credential reads and zero upstream calls
- **AND** openPass SHALL continue authorized human vault workflows

#### Scenario: Agent requests a human vault item without agent enrollment

- **WHEN** a workload asks to use a credential stored for human use without explicit agent enrollment and valid delegated scope
- **THEN** openPass SHALL refuse access and retain the scoped denial evidence

#### Scenario: Admit a single operation under current workload authority

- **WHEN** a workload presents the enrolled identity, a current authoritative grant, and a current wallet proof for the exact request
- **THEN** openPass SHALL admit that request once, read the exact active credential version, and call only the approved upstream operation
- **AND** the admission and terminal audit entries SHALL correlate the request, grant, and credential version without secret material

#### Scenario: Refuse expired or replayed workload authorization

- **WHEN** the request repeats an already admitted request identifier or any required workload, grant, or proof deadline has expired
- **THEN** openPass SHALL refuse it without a custody read or upstream call

### Requirement: Standalone developer environment CLI

openPass SHALL support attended local developer environments independent of the human vault session and workload broker. Each named environment SHALL store its values in an authenticated encrypted file protected by an environment passphrase. The CLI SHALL resolve only explicit references to fields in the selected environment. It SHALL deliver the resolved values through the dedicated child environment and keep them out of arguments, plaintext files, and parent output.

#### Scenario: Run a local process with scoped environment values

- **WHEN** the operator unlocks the selected environment and supplies valid references and an absolute executable
- **THEN** openPass SHALL launch the executable directly with only the explicitly selected bindings and SHALL propagate its exit status
- **AND** it SHALL keep child output private from the parent terminal and SHALL require no openWallet service or passkey material

#### Scenario: Refuse an unresolved or foreign reference

- **WHEN** a reference is invalid, duplicated, missing, or outside the authenticated environment, or the file cannot be unlocked or authenticated
- **THEN** openPass SHALL refuse the full run before starting the child and SHALL report only non-secret failure information

### Requirement: Standalone scoped application API

openPass SHALL provide a versioned loopback HTTPS API and Node application client for exact aliases in one encrypted developer environment. A protected policy SHALL bind each approved application to distinct hashed credentials and a read-only alias set. The API SHALL enforce application scope before reading the requested value, reject absent or invalid policy, and emit redacted access decisions. The SDK SHALL enforce the selected trusted origin, reject redirects, and limit response size and time.

#### Scenario: Read only an assigned secret

- **WHEN** an application authenticates and supplies an exact reference in its current scope
- **THEN** openPass SHALL return only that secret through HTTPS without a cacheable response
- **AND** it SHALL refuse other applications' aliases, other environments, and unauthenticated reads without giving access to human vault data or brokered credentials
- **AND** the standalone service SHALL require no openWallet connection

#### Scenario: Rotate an application credential

- **WHEN** an operator stages a second credential digest within the same application's alias scope and replaces the active policy
- **THEN** both credentials SHALL permit the same reads during the overlap
- **AND** new requests with the retired credential SHALL be denied after its removal while the new credential retains its authorized access

### Requirement: Attended standalone developer tasks

openPass SHALL let a developer preview a protected task profile containing the exact developer environment, selected secret aliases and digest of a reviewed task script. The preview SHALL use only profile metadata. A terminal run SHALL authenticate the script bytes and request interactive approval before unlocking secrets. openPass SHALL deliver only approved values to the selected Node process, emit redacted decisions, and preserve the existing workload admission requirements.

#### Scenario: Approve a task from a terminal or IDE task

- **WHEN** the developer approves the displayed scope in an attended terminal with the environment passphrase
- **THEN** openPass SHALL run the exact reviewed script with only the authorized task variables
- **AND** it SHALL suppress child output, record the approved scope and exit status without values, and require no openWallet connection

#### Scenario: A coding agent requests a task

- **WHEN** a coding-agent sandbox requests the task plan
- **THEN** openPass SHALL return the scoped metadata without opening the script or encrypted environment
- **AND** an unattended run, altered script, or canceled approval SHALL leave the task unstarted

### Requirement: Expiring standalone service credentials

openPass SHALL allow an operator to configure a standalone service account with exact read-only application aliases and a credential digest. Each expiring credential SHALL be bound to a canonical UTC issuance and expiration interval of at most 24 hours. Each request SHALL use the current policy and SHALL require a current credential before reading a secret. The service SHALL emit a timestamped access decision without secret values or credentials.

#### Scenario: Run an approved CI step

- **WHEN** an approved CI process uses its dedicated credential within its configured interval
- **THEN** the standalone API SHALL return an authorized alias and SHALL refuse other aliases
- **AND** this application access SHALL require no openWallet connection

#### Scenario: Deny access after expiry or revocation

- **WHEN** the credential has not started, has expired, or has been removed from policy
- **THEN** the API SHALL refuse a new request before reading a value
- **AND** the API SHALL preserve other applications' authorized access

### Requirement: Attended Git signing through a local SSH agent

The standalone Git signer SHALL require an attended terminal and explicit approval of the repository, tree, optional parent, author identity, commit message, and selected Ed25519 public key. It SHALL use a private operator-owned OpenSSH agent socket and SHALL request a signature only for the approved commit object. The signer SHALL record approval and outcome without private key material or the full message.

#### Scenario: Sign one reviewed commit

- **WHEN** the operator approves the displayed commit scope and the configured key is available to the agent
- **THEN** Git SHALL create a signed commit object with the reviewed tree, parent, author, and message and return its ID
- **AND** the signing command SHALL leave Git references untouched and function without openWallet

#### Scenario: Refuse an unauthorized signing request

- **WHEN** the run is unattended, the operator declines, or the configured agent no longer holds the approved key
- **THEN** the signer SHALL refuse to produce a signed commit

### Requirement: Attended SSH through a local OpenSSH agent

The standalone SSH client SHALL require an attended Linux terminal and explicit approval of the local caller, exact host, port, remote account, Ed25519 host key fingerprint, and Ed25519 identity fingerprint. It SHALL pin the configured host key and use only the selected key through a private operator-owned OpenSSH agent socket. The client SHALL disable agent, X11, and port forwarding. It SHALL record the reviewed scope, decision, and client outcome without key material or terminal contents.

#### Scenario: Connect to the approved server and account

- **WHEN** the operator approves the displayed connection, the server presents the pinned host key, and the agent holds the selected key
- **THEN** the client SHALL use that key for the requested SSH account and open the session without openWallet

#### Scenario: Refuse an unauthorized or changed connection

- **WHEN** the run is unattended or the operator declines
- **THEN** the client SHALL refuse to start a connection
- **AND** a mismatched host key SHALL prevent authentication and a missing selected key SHALL prevent fallback to any other identity

### Requirement: Attended standalone agent browser sign-in requests

The standalone vault SHALL accept browser handoff requests only from explicitly enrolled local agents with a dedicated credential, one configured owner, a canonical exact HTTPS destination, and a current grant. The only action SHALL be opening that sign-in page in the owner's browser after the owner explicitly approves. A request SHALL allow one decision within two minutes or before grant expiry, whichever comes first. The browser SHALL show the agent and exact destination before approval.

#### Scenario: Review and open the approved sign-in page

- **WHEN** the signed-in owner reviews the current request and explicitly approves it
- **THEN** openPass SHALL open the exact page in the owner's browser for attended sign-in and record the decision in the protected audit
- **AND** the agent SHALL receive only the decision status, without any vault contents, site session, or authentication result
- **AND** the flow SHALL work without openWallet and SHALL leave passkey custody in openWallet

#### Scenario: Refuse an unauthorized or stale request

- **WHEN** the agent credential, exact site, owner, or action does not match, or the grant or request has expired
- **THEN** openPass SHALL deny the operation without opening any page or reading a vault credential
- **AND** a missing approval, decline, or repeated decision SHALL never open a page for that request

### Requirement: Standalone approval for read-only partner integrations

openPass SHALL allow a deployment operator to configure a distinct partner credential for one issuer, tenant, and organization with explicit permission to read managed directory status, redacted events, or both. The organization administrator SHALL review that exact scope and approve it before any partner read. Approval SHALL bind to the credential and operation set. The partner credential SHALL confer no vault, account mutation, or broker authority.

#### Scenario: Approve a partner and read scoped metadata

- **WHEN** an eligible organization administrator approves the current configuration and the enrolled partner requests a permitted read
- **THEN** openPass SHALL return only the permitted projection from that organization
- **AND** directory responses SHALL use opaque approval-specific identifiers with current directory admission status
- **AND** event responses SHALL reuse the redacted organization feed and its bounded cursor semantics
- **AND** openPass SHALL retain the approval and successful access in a protected audit without credential material

#### Scenario: Revoke or restore without reinstating partner access

- **WHEN** an administrator revokes the approval, a different credential or operation set is installed, or a database is restored
- **THEN** openPass SHALL refuse subsequent reads without fresh approval for the current configuration
- **AND** it SHALL retire superseded approvals so rolling back a configuration cannot reinstate access
- **AND** it SHALL retain prior audit evidence and preserve standalone vault access without openWallet

### Requirement: Standalone onboarding and support

openPass SHALL provide a help path available without an authenticated session or openWallet. The guide SHALL describe provider sign-in, vault setup and lock, and the configured recovery path. It SHALL direct account, recovery, and security matters to private deployment support and sanitized reproducible bugs to the public project channel. Opening help SHALL neither load account or vault data nor initiate contact with a support service.

#### Scenario: Recover from a blocked first-use flow

- **WHEN** a user needs help before sign-in, after a supported provider failure, or while the vault is locked
- **THEN** openPass SHALL provide standalone guidance and the corresponding private or public escalation route
- **AND** the guide SHALL leave existing provider sign-in, recovery authorization, and vault key custody in force

### Requirement: Candidate-specific independent assurance

openPass maintainers SHALL retain independently verified evidence before claiming assurance for released controls. The assessment SHALL identify the exact candidate, artifact digests where applicable, tested profile, controls, expected and observed outcomes, reviewer and independence, findings, and disposition. Evidence SHALL exclude vault secrets from public summaries and retain approved restricted material in a protected location.

#### Scenario: Qualify a released control

- **WHEN** a release owner requests an assurance claim for an identified control
- **THEN** a reviewer independent of delivery and release approval SHALL reproduce or verify the evidence on the candidate and record the signed result
- **AND** maintainers SHALL record a pending or limited scope when only engineering tests, automated review, or unverified operational descriptions are available

### Requirement: Evidence for 1Password parity

The integrated openPass and openWallet release SHALL maintain a parity register against the published 1Password Personal, Families, Teams, Business, and Developer workflows. Each row SHALL identify its baseline source, applicable platforms and plans, owner, measurable acceptance criteria, and evidence or gap.

#### Scenario: A release claims parity

- **WHEN** maintainers prepare a parity claim
- **THEN** they SHALL produce acceptance evidence for each claimed workflow on its supported platforms and identify outstanding baseline gaps
- **AND** only a release with evidence for all required baseline workflows SHALL claim full parity
