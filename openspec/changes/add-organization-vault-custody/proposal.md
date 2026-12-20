## Why

A person can belong to a family and several employers. They need to know who can recover a login before saving it, and each employer needs to retain its work credentials when the only employee using them leaves.

## What Changes

1. List active memberships after sign-in, scoped to the authenticated identity and service. Discovering a vault leaves it locked.
2. Group each member's private Personal vault under Family and keep standalone Personal available. Family-owned shared items have separate grants.
3. Give each employee an Employee vault in each Business. The company owns every work item from its first save, even when the employee is the only ordinary reader.
4. Keep one encrypted record per item. Track its owner, custodian and user or group grants independently. Allow custody changes within the same company.
5. Give an explicitly authorized company Super Admin audited recovery and transfer. Suspend departing users immediately and retain any unassigned work in a recovery queue.
6. Show the same organization, vault, lock state and ownership notice on web, extension, desktop and mobile. Bind every save, update and fill to its reviewed destination.

## Capabilities

### New Capabilities

- `organization-vault-custody` defines membership discovery, private and managed storage, permissions, recovery, offboarding and the shared picker.

### Modified Capabilities

- `chromium-vault-interaction` binds the existing single-confirmation flow to the selected organization and vault, including changes of access during a review.

## Impact

The directory, membership policy, encrypted item store, key management, audit service and human clients need coordinated changes. The active `expand-openpass-password-manager` change distinguishes the Personal-only MVP from this opt-in organization model. Existing household recovery, directory suspension, shared vault restrictions and travel policy continue to apply.

This is a specification change. Keep both existing QA vaults separate and intact. No automatic migration, release, store submission or pilot activation is authorized. Standalone openPass remains usable without openWallet. Passkey custody stays in openWallet.
