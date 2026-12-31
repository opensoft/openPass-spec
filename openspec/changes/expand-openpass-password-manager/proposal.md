## Why

People should be able to use openPass as a standalone password manager while teams continue to govern agent use of credentials. The combined openPass and openWallet experience needs a defined target for 1Password feature parity, including passkeys kept under wallet custody.

## What Changes

- Add end-to-end encrypted personal and shared vaults, interactive credential use, autofill, and the account, device, recovery, and migration workflows needed for standalone use.
- Extend S08 with opt-in breach alerts, a guided response checklist and incident history. Match trusted notices to saved sites privately. Keep a site report distinct from confirmed credential exposure and from progress on protective actions.
- Add an explicitly approved automatic password upgrade path for sites with a qualified change and verification adapter. Keep unsupported sites in the guided one-account flow.
- Add household and organization administration, security alerts, and developer and workload workflows. Track functional parity against published 1Password Personal, Families, Teams, Business, and Developer workflows by supported platform and plan.
- Make openWallet optional for human sign-in and every non-wallet vault workflow. A person can authenticate to openPass using a passkey registered with their configured identity provider.
- Extend A03 with opt-in personal vault unlock after single sign-on (SSO) on approved devices. Require local user verification, an independent device key, explicit enrollment and revocation, and a recovery path for owners who lose a device.
- Register and verify a phone for the signed-in account before opening any vault. Make each vault unlock grant independent and revocable. Personal is the first supported vault.
- Let an owner prepare a Personal emergency kit with a fresh fingerprint or device PIN on an authorized phone. Require confirmation that the owner saved the kit and test the replacement phone permission before activation. Preserve the existing passphrase and keep recovery independent of openWallet.
- Preserve Android hardware qualification across restarts and propose explicit biometric compatibility mode for older eligible phones. Keep the device check independent of vault authority.
- Integrate openWallet for first-party passkey creation, storage, use, sharing, and transfer. OpenPass displays an opaque passkey reference and hands off through a versioned openWallet contract.
- Preserve verified workload identity, a current grant, and exact-request wallet proof for brokered agent use.
- Align the two Android verification scenarios with the [approved wave-two phone design](../define-mobile-onboarding/design.md#w2-01-one-verification-clock). Only the proposed display and verification lifetime change. Prior hardware results describe the former countdown.

## Capabilities

### New Capabilities

- `human-password-vault` provides encrypted vaults, human client workflows, independent sign-in, secure sharing, recovery, and migration.
- `password-manager-integrations` covers enterprise administration, security hygiene, developer tooling, and evidence for feature parity.
- `openwallet-passkey-handoff` links vault items to passkeys under openWallet custody and defines the standalone experience.

### Modified Capabilities

None.

## Impact

The openPass spec and code legs will carry the human vault and integration requirements, APIs, clients, and acceptance tests. The companion `add-openwallet-passkey-provider` change in [openWallet-spec](https://github.com/opensoft/openWallet-spec) owns passkey keys, the authenticator, and the published handoff contract. The openPass assembly roadmap tracks the integrated parity target. The existing agent credential broker contract applies to brokered agent access.
