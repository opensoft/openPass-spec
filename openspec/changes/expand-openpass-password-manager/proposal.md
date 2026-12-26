## Why

People should be able to use openPass as a standalone password manager while teams continue to govern agent use of credentials. The combined openPass and openWallet experience needs a defined target for 1Password feature parity, including passkeys kept under wallet custody.

## What Changes

- Add end-to-end encrypted personal and shared vaults, interactive credential use, autofill, and the account, device, recovery, and migration workflows needed for standalone use.
- Extend S08 with opt-in breach alerts, a guided response checklist and incident history. Match trusted notices to saved sites privately. Keep a site report distinct from confirmed credential exposure and from progress on protective actions.
- Add household and organization administration, security alerts, and developer and workload workflows. Track functional parity against published 1Password Personal, Families, Teams, Business, and Developer workflows by supported platform and plan.
- Make openWallet optional for human sign-in and every non-wallet vault workflow. A person can authenticate to openPass using a passkey registered with their configured identity provider.
- Integrate openWallet for first-party passkey creation, storage, use, sharing, and transfer. OpenPass displays an opaque passkey reference and hands off through a versioned openWallet contract.
- Preserve verified workload identity, a current grant, and exact-request wallet proof for brokered agent use.

## Capabilities

### New Capabilities

- `human-password-vault` provides encrypted vaults, human client workflows, independent sign-in, secure sharing, recovery, and migration.
- `password-manager-integrations` covers enterprise administration, security hygiene, developer tooling, and evidence for feature parity.
- `openwallet-passkey-handoff` links vault items to passkeys under openWallet custody and defines the standalone experience.

### Modified Capabilities

None.

## Impact

The openPass spec and code legs will carry the human vault and integration requirements, APIs, clients, and acceptance tests. The companion `add-openwallet-passkey-provider` change in [openWallet-spec](https://github.com/opensoft/openWallet-spec) owns passkey keys, the authenticator, and the published handoff contract. The openPass assembly roadmap tracks the integrated parity target. The existing agent credential broker contract applies to brokered agent access.
