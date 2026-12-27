## Context

The standalone MVP has a single Personal destination, separate shared vaults and owner-controlled emergency recovery. Family sponsorship, organization policy and directory administration already have distinct scopes. See [the proposal](proposal.md) for the six changes. A common sign-in can identify a person in two deployments whose data and keys have never been connected.

## Goals / Non-Goals

People should understand who owns a credential before saving it. Businesses must be able to recover work without the employee's password, device or cooperation. Families must be able to share household items without taking ownership of a member's Personal data.

Keep existing vaults, recovery kits and provider bindings intact. Exclude automatic account linking, cross-service aggregation, broker grants, workload access, passkey storage and automatic credential rotation.

## Decisions

### Directory and identity

Within the current service, resolve the authenticated issuer, tenant, provider binding and subject to active memberships. Use stable organization and vault identifiers. Return only authorized navigation labels, effective capabilities and availability. Keep item metadata behind unlock. An organization requiring another provider needs its own verified sign-in before access. An exact verified domain can suggest a join request. Email matching cannot link accounts or authorize access.

A Family membership changes where Personal appears. Its owner, vault identifier, keys and independent sign-in survive departure or withdrawal of employer sponsorship. Show Personal once. Keep the standalone entry when there is no family. A company gets its own Employee view for each active employee. Using one common Employee vault key would let unrelated employees read each other's work.

### One item, multiple views

| Destination | Owner | Initial custodian | Ordinary access |
| --- | --- | --- | --- |
| Personal, alone or under Family | Individual | Individual | Owner only |
| Family shared vault | Family | Designated member or group | Explicit recipients |
| Employee in a Business | That company | Employee | Employee and explicit recipients |
| Business team vault | That company | Designated employee or group | Authorized users and groups |

Keep the creator immutable. Store one current custodian and a separate set of grants. A custodian is responsible for the item. Reading, editing, filling and sharing each require effective permission. Preview any grant needed by a new custodian. Membership and required group limits still constrain direct grants. Shared views point to the same encrypted item and history. Duplicated records would diverge after a password update.

Bind protected content to a stable storage identity, item and revision. Changing the visible group or custodian leaves those bindings intact. Authorize and distribute keys at the scope of the item or a vault with identical recipients. Enforce removal at the service and retire affected key access before further writes. Keep shared and company data online. Preserve the existing opt-in Personal offline limit.

### Recovery authority

For work items, require a company-controlled recovery path when the client encrypts the first revision and on subsequent key changes. Protect recovery keys separately from storage and ordinary membership administration. Bind recovery to a single Business and its current recovery key version. Prove recovery of retained revisions and attachments before retiring a key. A database role change alone cannot restore encrypted data. Personal keys never enter this path.

The protected Super Admin assignment grants recovery for that company. Require current scope, fresh authentication, an action-specific reason and durable audit before privileged access. Recheck at completion. Separate revealing a secret, transferring custody, bulk export and changing recovery policy. Transfer via protected key redistribution without displaying a password. Record actor, action, organization, target, previous and new custody, reason and outcome with opaque identifiers and no secret values. Emergency use follows the same rules.

### Departure and interrupted transfers

Deny access in the affected organization first, even during an outage in the transfer service. Invalidate pending grants, actions and device access in that scope. A separate suspension of an entire directory identity still follows the existing directory lifecycle. Find all items the employee controls, including shared work, retained versions and groups losing their last eligible custodian. Keep pending items under company control. A queue entry points to the original item.

Preview the recipient and resulting permissions. Check the item, custody and policy versions again at commit. Commit custody, authorized grants, key access, history and audit together per item. A retry returns the prior outcome or reports a conflict. Keep unresolved items in the queue. Preserve legitimate shares. Flag credentials the departing user may know for rotation because revoking access cannot recall a previously viewed secret.

### Client behavior

Picker identity includes the service, account, organization and vault. Opening the picker preserves lock state. Switching clears the old context, search results and outstanding actions. Require independent authorization and unlock of the destination. Make the company recovery notice visible before the user confirms a save. Never silently redirect a save to Personal if the selected organization becomes unavailable.

The company name and Employee lock state share one button on My vaults and in the picker. Show the owner above the login fields and again when confirming. Keep team grants separate. Reselecting the current company closes the picker without opening another vault or saving.

Employee authorization ends at the earlier of session expiry and five minutes after verified authentication. Display the remaining time from the service response, including in the editor and review. Warn in the final minute. Keep the five-minute idle lock independent. Only the service can authorize a new window. Before restarting sign-in, warn that Employee will lock and discard edits. Use the ordinary sign-in flow on the web and the home screen sign-in action on Android. Do not carry a draft, authorization handle or confirmation through sign-in.

## Risks / Trade-offs

- A compromised Super Admin could expose work secrets. Limit privileged operations to the assigned company, restrict key use, require fresh proof and keep a protected audit trail.
- An administrator could misclassify existing private records. Preserve original ownership by default. Any future change to company ownership requires an explicit informed action by the Personal owner.
- A stale client could send a write to a previous destination. Reject ambiguous or stale requests. Legacy Personal clients retain only their original Personal scope.

## Migration Plan

1. Use synthetic accounts and two independent disposable stores with matching sign-in identities. Snapshot each store's vault identity, key bindings, item revisions and history. Never use either existing QA vault as a migration fixture.
2. Add directory and ownership data without changing existing ciphertext or grants. Enable new destinations only for explicitly configured organizations after verifying scoped recovery, revocation and client compatibility.
3. Exercise save, departure, interrupted recovery and rollback. Compare both untouched fixture baselines independently. Require unchanged access through the original bindings. Keep both existing QA deployments and their data out of this work.
4. To roll back, disable new organization operations and invalidate pending actions. Preserve managed data, recovery keys, audit and queues for a compatible service. Keep original Personal access available. Never downgrade managed items into Personal storage.
