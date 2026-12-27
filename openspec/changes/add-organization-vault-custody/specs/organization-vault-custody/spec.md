## Purpose

Define how people discover private and shared vaults and how a company retains control of its work when employees change roles or leave.

## ADDED Requirements

### Requirement: Active organization directory

After sign-in openPass SHALL list all active Family and Business memberships authorized for the current service and verified identity, with the vaults that identity may select. It SHALL scope membership by issuer, tenant, provider binding, subject and organization. Discovery SHALL preserve each vault’s lock state and disclose only authorized navigation information.

#### Scenario: One user belongs to several organizations

- **GIVEN** a person has active memberships in one family and two companies, a pending invitation and a suspended membership
- **WHEN** the person signs in
- **THEN** the directory SHALL show the family and both companies, distinguish same-named vaults by organization and exclude inactive memberships from selection
- **AND** it SHALL withhold item summaries, secrets and keys until the relevant authorization and unlock succeed

#### Scenario: An email address matches a company domain

- **WHEN** a verified address exactly matches an organization's verified domain and its policy allows discovery
- **THEN** openPass MAY suggest a membership request and SHALL require the organization's membership decision before activating it
- **AND** it SHALL NOT grant roles, merge identities, bypass a required provider or expose another service's vaults based on an address or display name

### Requirement: Private Personal and Family shared vaults

Each Personal vault SHALL remain individually owned, including when displayed under a Family. A family SHALL own its shared items and restrict them to explicitly authorized recipients. Family administration, employer sponsorship and recovery approval SHALL confer no authority to read, transfer or take over a member's Personal vault.

#### Scenario: A family organizer and a company administrator request private data

- **WHEN** an organizer, sponsor or Business Super Admin attempts to enumerate, recover, reassign or reveal another member's Personal items using that role
- **THEN** openPass SHALL deny the request without exposing item metadata, history, attachments, key material or secrets
- **AND** configured recovery approval SHALL still require the owner's own emergency kit and key authority
- **AND** an owner's explicit recipient link SHALL confer only its existing item, revision, recipient and expiry scope

#### Scenario: Share a household item with a family group

- **WHEN** a member saves to a Family shared vault and selects an authorized household group
- **THEN** the family SHALL own the shared item and only recipients with effective grants SHALL be able to use it
- **AND** this action SHALL grant no access to any member's Personal vault, including for the organizer

#### Scenario: Leave a family or lose sponsorship

- **GIVEN** a member has private items and access to a shared household item
- **WHEN** the member leaves or is removed from the family
- **THEN** the same Personal vault SHALL remain available independently with its original owner, contents, keys and recovery path
- **AND** the family SHALL retain shared items and withdraw access derived from that membership
- **AND** loss of employer sponsorship alone SHALL leave personal and family ownership unchanged

### Requirement: Company ownership from the first save

Each Business SHALL provide a separate Employee vault per employee. Every item saved to Employee or a company team vault SHALL belong to that Business from creation, with recoverable encrypted content, protected metadata, attachments and retained history. Company and shared items SHALL require current online authority.

#### Scenario: An employee saves an unshared work login

- **WHEN** an employee confirms a new Employee login
- **THEN** openPass SHALL record the company as owner and the employee as creator and initial custodian
- **AND** only the employee SHALL receive ordinary access until a grant is made
- **AND** another employee, routine administrator, storage operator or another company's Super Admin SHALL have no access through that role

#### Scenario: Recovery protection cannot be established

- **WHEN** a company save or key change cannot preserve the owning company's authorized recovery path
- **THEN** openPass SHALL reject the operation without a partial revision, loss of prior recovery or fallback to a Personal destination

### Requirement: Independent custody and item access

A managed item SHALL retain one owner, immutable creator, stable identity and version history across all views. It SHALL have one responsible employee, eligible group or company recovery queue as custodian. User and group grants SHALL specify allowed actions separately from custody and remain subject to current membership, group restrictions, travel rules and role limits.

#### Scenario: One item appears in Employee and two groups

- **WHEN** an authorized editor changes a login shared with two groups
- **THEN** every authorized view SHALL reflect one new revision of the same item
- **AND** users limited to view or fill SHALL be denied edits and unauthorized sharing
- **AND** removing one grant SHALL revoke access derived from it while preserving independent eligible grants

#### Scenario: Transfer custody without revealing the item

- **WHEN** an authorized company Super Admin selects an employee or group in the same company for transfer
- **THEN** openPass SHALL preview the effective grants and require explicit confirmation before changing custody
- **AND** on confirmation it SHALL recheck eligibility and apply only the approved changes, preserving other valid shares, creator, item identity, ownership and history
- **AND** completing transfer SHALL require neither revealing the secret to the administrator nor access to the previous employee's account
- **AND** a stale decision, ineligible group, inactive user or cross-company target SHALL leave the item and its grants unchanged

### Requirement: Scoped Super Admin recovery

An explicitly assigned Business Super Admin SHALL be able to inventory, recover, reveal and transfer any item owned by that company, including unshared Employee items. Privileged recovery SHALL be independent of the employee's session, device, passphrase and emergency kit. Neither general administration nor recovery of company items SHALL grant bulk export or changes to recovery policy.

#### Scenario: Recover an item after the only ordinary reader has left

- **GIVEN** the employee and all their devices are unavailable
- **WHEN** a current Super Admin provides fresh authentication and a reason for a specific recovery, reveal or custody transfer
- **THEN** openPass SHALL authorize only that operation within the owning company, including recovery of retained revisions and attachments where requested
- **AND** it SHALL record a protected audit entry before disclosure or transfer and record the outcome, actor, scope, reason and custody changes without credential values or keys
- **AND** emergency access SHALL enforce the same controls

#### Scenario: Authority is missing or lost during recovery

- **WHEN** the role is withdrawn, fresh proof or reason is missing, scope changes, or required audit recording fails
- **THEN** openPass SHALL refuse disclosure and transfer, invalidate pending authority and retain the prior recoverable state
- **AND** it SHALL record the denial when protected audit is available

### Requirement: Offboarding without orphaned items

Removing a Business membership SHALL immediately deny further access through that membership and preserve company ownership through suspension, reassignment and employee account deletion. Reassignment SHALL never be a prerequisite to revoking the departing employee.

#### Scenario: Review an employee's work before account deletion

- **GIVEN** a departing employee controls unshared and shared items and is the last eligible member of a custodial group
- **WHEN** the company removes the membership
- **THEN** openPass SHALL revoke company sessions, grants, delegated access and trusted-device authority in that scope, reject pending actions and clear protected client state upon observing removal
- **AND** it SHALL identify all affected items, distinguish unshared items and place work awaiting reassignment in a company recovery queue accessible to authorized Super Admins
- **AND** it SHALL flag exposed credentials for rotation and enforce required data-key rotation before writes resume after removal of a key holder
- **AND** the membership change SHALL preserve the person's independent Personal and unrelated company access

#### Scenario: Bulk reassignment is interrupted

- **WHEN** an authorized company Super Admin assigns selected items to an employee or group and one transfer conflicts or fails
- **THEN** openPass SHALL report per-item results, keep unfinished work recoverable in the queue and preserve successful transfers and eligible shares
- **AND** retrying SHALL avoid duplicate transfers and duplicate success records and SHALL NOT reactivate the former employee's access
- **AND** deleting the former account SHALL leave the company's items, attribution, history and recovery intact

### Requirement: Consistent organization and vault selection

Web, browser extension, desktop and mobile clients SHALL present the same authorized organization and vault hierarchy, selected destination, lock status and accessible lock control. Standalone credentials SHALL work without openWallet. Passkey storage, recovery and transfer SHALL remain with openWallet.

#### Scenario: Select a vault after sign-in

- **WHEN** the user opens Vaults from the account menu
- **THEN** each Family SHALL group the member's Personal and available household vaults, and each Business SHALL group that employee's Employee and permitted team vaults
- **AND** users without a Family SHALL retain standalone Personal access without joining an organization
- **AND** opening the picker or verifying the device SHALL preserve lock state, and switching SHALL clear prior protected content and pending actions and require authorization and unlock for the new destination

#### Scenario: Choose a destination for a new item

- **WHEN** a user reviews a save
- **THEN** the client SHALL show the organization, vault, intended recipients and ownership before confirmation
- **AND** a Business destination SHALL name the managing company and state that its authorized administrators can recover and transfer the item
- **AND** the client SHALL let the user change to an eligible destination and review the revised audience before saving
- **AND** a lost grant or changed selection SHALL invalidate the previous confirmation without redirecting the write

#### Scenario: Select the company by tapping its name

- **GIVEN** the account has Employee access at two companies
- **WHEN** the user selects a company name or its Employee row on My vaults or in the vault picker
- **THEN** the heading and lock state SHALL be part of one keyboard and touch target with the company name
- **AND** selecting another company SHALL clear the previous editor and confirmation and present the named destination locked
- **AND** the work login editor SHALL name the selected company and Employee vault before the first input
- **AND** group vaults SHALL remain separate actions, and membership without Employee access SHALL NOT create an Employee action

#### Scenario: Employee authorization expires during a review

- **WHEN** the user unlocks Employee
- **THEN** the client SHALL show remaining access time from the server deadline on the open Employee screen, in the editor and during confirmation
- **AND** the last minute SHALL show a warning before saving and inside confirmation without announcing each second
- **AND** the user SHALL be able to start sign-in again after a warning that unsaved work will be cleared, or cancel that choice and keep working until the original deadline
- **AND** activity, switching companies and unlocking again SHALL NOT extend the original authorization
- **AND** at expiry the client SHALL lock Employee, dismiss pending actions, clear protected fields and explain how to sign in again
- **AND** a pending review SHALL NOT save or resume after sign-in

### Requirement: Preserve existing vault boundaries

Enabling or disabling organization support SHALL preserve existing vault identities, ownership, bindings, encryption, history and permissions. A change of ownership from Personal to a Business SHALL require a separate informed action by the unlocked Personal owner naming the company and the consequences of company recovery. Administrative reassignment SHALL never cross that boundary.

#### Scenario: A Personal item is selected for company use

- **WHEN** a company requests an item or the Personal owner cancels a proposed change of ownership
- **THEN** openPass SHALL leave ownership, original access, keys and company recovery rights unchanged
- **AND** an invitation, a company email address or selecting an Employee vault SHALL NOT constitute transfer consent

#### Scenario: Two independent services recognize the same identity

- **GIVEN** two separate deployments each hold an existing Personal vault for the same sign-in
- **WHEN** the directory is enabled, clients change service, an employer adds a membership, or organization support is rolled back
- **THEN** each deployment SHALL expose only its own authorized vaults and preserve the original vault, key bindings, item revisions and access
- **AND** neither vault SHALL be merged, reset, copied, rekeyed or made company-recoverable by those actions
- **AND** rollback SHALL keep managed items, recovery material and outstanding transfers separate from Personal data
