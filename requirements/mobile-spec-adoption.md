# openPass mobile OpenSpec adoption

**Formally adopted · 2026-12-28 · Design and specification only** · [Design catalog](mobile-design-catalog.md) · [Approved Speckit handoff](mobile-speckit-handoff.md) · [Changes in this repository](#changes-in-this-repository) · [Linked decisions](#linked-decisions) · [Reviewed text](#reviewed-text)

Brett formally approved all 14 mobile OpenSpec changes on 2026-12-28 without exclusions. The decision adopts 64 requirements and 778 acceptance scenarios as target behavior for P01–P40, W01–W14 and X01–X02, including both linked sign-ins and all 24 wave-two decisions. This repository owns 42 workflows and 608 scenarios. The companion record is in `opensoft/openWallet-spec/requirements/mobile-spec-adoption.md`.

| Decision scope | Workflows | Changes | Capabilities | Requirements | Scenarios |
| --- | ---: | ---: | ---: | ---: | ---: |
| openPass · P01–P40 | 40 | 9 | 11 | 48 | 581 |
| openWallet · W01–W14 | 14 | 4 | 4 | 14 | 170 |
| openPass handoffs · X01–X02 | 2 | 1 | 1 | 2 | 27 |
| **Combined** | 56 | 14 | 16 | 64 | 778 |

**Decision record** · Brett confirmed “Approved all. Keep it design and spec only.” The decision applies to the [reviewed text](#reviewed-text) in both repositories. No workflow, requirement or scenario was held. Implementation, qualification and release remain outside this approval.

The [wave-one designs](mobile-design-catalog.md#batch-review) and [wave-two policy choices](mobile-design-catalog.md#dependencies-for-wave-two) are already approved. W2-01–W2-24 contribute 76 scenarios within the total. The 621 illustrated routes include 574 distinct destinations and 47 reuses. Their 250 MVP, 251 Beta and 120 Future labels preserve the original suggestions. Approval sets no shipping order or client availability.

## Changes in this repository

Each entry links the adopted requirements, the route map and the reasoning for the decision. The product named here owns its criteria. The review column explains which existing authority applies and what evidence a later test would need. A cross-reference does not adopt another change.

| IDs | Change | Scenarios | Review |
| --- | --- | ---: | --- |
| [P01–P03](#p01-p03) | [Onboarding and Personal](../openspec/changes/define-mobile-onboarding/proposal.md) | 79 | [Rules and checks](../openspec/changes/define-mobile-onboarding/design.md#review-before-adoption) |
| [P04–P10](#p04-p10) | [Items and autofill](../openspec/changes/define-mobile-vault-items/proposal.md) | 83 | [Rules and checks](../openspec/changes/define-mobile-vault-items/design.md#review-before-adoption) |
| [P11–P16](#p11-p16) | [Collections, codes, history and search](../openspec/changes/define-mobile-organization-and-search/proposal.md) | 67 | [Rules and checks](../openspec/changes/define-mobile-organization-and-search/design.md#review-before-adoption) |
| [P17–P20](#p17-p20) | [Sharing, invitations and membership](../openspec/changes/define-mobile-sharing/proposal.md) | 47 | [Rules and checks](../openspec/changes/define-mobile-sharing/design.md#review-before-adoption) |
| [P21–P26](#p21-p26) | [Security dashboard and guided fixes](../openspec/changes/define-mobile-security-fixes/proposal.md) | 99 | [Rules and checks](../openspec/changes/define-mobile-security-fixes/design.md#review-before-adoption) |
| [P27–P30](#p27-p30) | [Account, devices, sessions and alerts](../openspec/changes/define-mobile-account-controls/proposal.md) | 62 | [Rules and checks](../openspec/changes/define-mobile-account-controls/design.md#review-before-adoption) |
| [P31–P35](#p31-p35) | [Recovery, offline access and travel](../openspec/changes/define-mobile-access-continuity/proposal.md) | 64 | [Rules and checks](../openspec/changes/define-mobile-access-continuity/design.md#review-before-adoption) |
| [P36–P37](#p36-p37) | [Migration, backups and synchronization](../openspec/changes/define-mobile-data-portability/proposal.md) | 31 | [Rules and checks](../openspec/changes/define-mobile-data-portability/design.md#review-before-adoption) |
| [P38–P40](#p38-p40) | [Family, organizations and emergency access](../openspec/changes/define-mobile-family-and-organization/proposal.md) | 49 | [Rules and checks](../openspec/changes/define-mobile-family-and-organization/design.md#review-before-adoption) |
| [X01–X02](#x01-x02) | [Linked passkey and agent sign-in](../openspec/changes/define-mobile-wallet-handoffs/proposal.md) | 27 | [Rules and checks](../openspec/changes/define-mobile-wallet-handoffs/design.md#review-before-adoption) |

## Linked decisions

The products share two boundaries. Each row names the cases on both sides. Links open the cases owned here. The other IDs resolve in the companion record.

| Handoff | Matching cases | Joint decision |
| --- | --- | --- |
| W01.13 → X01.1 | W01-12 · W03-15 · [X01-13](../openspec/changes/define-mobile-wallet-handoffs/specs/mobile-wallet-handoffs/spec.md#scenario-x01-13-distinguish-a-lookup-failure-from-absence) · [X01-14](../openspec/changes/define-mobile-wallet-handoffs/specs/mobile-wallet-handoffs/spec.md#scenario-x01-14-reject-a-switched-caller) | A check may return a bounded result for up to 60 seconds. A separate confirmation can create a check-only binding. Linking and signing each need their own approval. openWallet retains the keys. X01.5 and X01.18 return to P04.1 and P03.1 without automatic fallback. |
| W12.9 → X02.3 | W04-14 · W12-15 · [X02-12](../openspec/changes/define-mobile-wallet-handoffs/specs/mobile-wallet-handoffs/spec.md#scenario-x02-12-deny-an-incomplete-admission) · [X02-13](../openspec/changes/define-mobile-wallet-handoffs/specs/mobile-wallet-handoffs/spec.md#scenario-x02-13-reconcile-a-revoked-operation) | Both products must authorize the same enrolled operation at admission. A prior refusal means no dispatch. A later revocation stops further use and leaves one bounded outcome to reconcile. The example report enables no connector. |

### Related openPass requirements

- **Android verification.** The mobile decision covers the three-minute rule in M06, M09 and P28. The [locked phone](../openspec/changes/expand-openpass-password-manager/specs/human-password-vault/spec.md#scenario-verify-while-personal-stays-locked) and [vault lock](../openspec/changes/expand-openpass-password-manager/specs/human-password-vault/spec.md#scenario-keep-a-verified-android-device-verified-across-a-vault-lock) cases mirror that rule. Their parent change keeps its own decision. Earlier observations cover the former display.
- **Breach response.** [Screens 24B–24D](../openspec/changes/define-mobile-security-fixes/coverage.md#breach-response-supplement) use the separately reviewed integration text at `af3576367a4f876c53773619976434c446e13388`. S08-B01–B06 inform monitoring and P30 delivery. S08-C01–C04 inform P21-13…P21-18. S08-D01–D03 inform P21-19…P21-25. P21-26, P21-27 and P30-12 govern held and revised reports. The 13 S08 cases remain outside this decision.
- **Scope and availability.** The [file and client limits](../openspec/changes/define-mobile-data-portability/design.md#eligible-files-and-client-limits) govern setup, recovery and migration. Unavailable providers, unknown retention policy, unsupported approval thresholds or missing proof block only the dependent action. Personal remains independently authorized.

## Acceptance boundaries

For every linked scenario, evaluate the stated precondition, action and observable outcome on each supported client. Preserve the initiating account and return destination. Check keyboard and screen-reader labels, readable states at larger text sizes and focus on cancellation. Cancelling before submission leaves confirmed state unchanged. Resolve an uncertain submission against its original receipt before retry. Lock or loss of access retires protected views and stale results. Retain only authorized recovery state.

The active changes hold the adopted mobile requirements. This approval leaves those changes open for later delivery. Current specifications, evidence and release controls stay as they are. Brett separately approved the [14 Speckit handoffs](mobile-speckit-handoff.md#evidence-and-decision) on 2026-12-28 for design and specification only. Implementation still requires its own authorization and product and security review. Record later results by scenario, client, version and observed outcome. Archive only after the corresponding work and assembly update have landed.

## Requirement ranges

<a id="p01-p03"></a>

### P01–P03 Onboarding and Personal

[Route map](../openspec/changes/define-mobile-onboarding/coverage.md) · [Decision checklist](../openspec/changes/define-mobile-onboarding/tasks.md#formal-specification-decision) · [W2-01](../openspec/changes/define-mobile-onboarding/design.md#w2-01-one-verification-clock) · [W2-12](../openspec/changes/define-mobile-onboarding/design.md#w2-12-work-sign-in-and-account-discovery) · [W2-15](../openspec/changes/define-mobile-onboarding/design.md#w2-15-supported-files-and-kit-recovery)

- [P01 Welcome and onboarding](../openspec/changes/define-mobile-onboarding/specs/mobile-onboarding/spec.md) · M01–M08 and MX · 55 scenarios
- [P02 Vault home and lock](../openspec/changes/define-mobile-onboarding/specs/mobile-vault-directory/spec.md#requirement-09-my-vaults) · M09-01…M09-12 · 12 scenarios
- [P03 Vault contents](../openspec/changes/define-mobile-onboarding/specs/mobile-vault-contents/spec.md#requirement-10-personal-vault-contents) · M10-01…M10-12 · 12 scenarios

<a id="p04-p10"></a>

### P04–P10 Items and autofill

[Route map](../openspec/changes/define-mobile-vault-items/coverage.md) · [Decision checklist](../openspec/changes/define-mobile-vault-items/tasks.md#formal-specification-decision) · [W2-13](../openspec/changes/define-mobile-vault-items/design.md#w2-13-card-storage-and-checkout)

- [P04 Saved login](../openspec/changes/define-mobile-vault-items/specs/mobile-vault-items/spec.md#requirement-p04-saved-login) · P04-01…P04-10 · 10 scenarios
- [P05 New login and generator](../openspec/changes/define-mobile-vault-items/specs/mobile-vault-items/spec.md#requirement-p05-new-login-and-generator) · P05-01…P05-11 · 11 scenarios
- [P06 Login autofill](../openspec/changes/define-mobile-vault-items/specs/mobile-vault-items/spec.md#requirement-p06-login-autofill) · P06-01…P06-12 · 12 scenarios
- [P07 Secure notes](../openspec/changes/define-mobile-vault-items/specs/mobile-vault-items/spec.md#requirement-p07-secure-notes) · P07-01…P07-12 · 12 scenarios
- [P08 Payment cards](../openspec/changes/define-mobile-vault-items/specs/mobile-vault-items/spec.md#requirement-p08-payment-cards) · P08-01…P08-13 · 13 scenarios
- [P09 Identity and addresses](../openspec/changes/define-mobile-vault-items/specs/mobile-vault-items/spec.md#requirement-p09-identity-and-addresses) · P09-01…P09-12 · 12 scenarios
- [P10 Checkout autofill](../openspec/changes/define-mobile-vault-items/specs/mobile-vault-items/spec.md#requirement-p10-checkout-autofill) · P10-01…P10-13 · 13 scenarios

<a id="p11-p16"></a>

### P11–P16 Collections, codes, history and search

[Route map](../openspec/changes/define-mobile-organization-and-search/coverage.md) · [Decision checklist](../openspec/changes/define-mobile-organization-and-search/tasks.md#formal-specification-decision)

- [P11 Collections](../openspec/changes/define-mobile-organization-and-search/specs/mobile-organization-and-search/spec.md#requirement-p11-collections) · P11-01…P11-12 · 12 scenarios
- [P12 Smart collections](../openspec/changes/define-mobile-organization-and-search/specs/mobile-organization-and-search/spec.md#requirement-p12-smart-collections) · P12-01…P12-12 · 12 scenarios
- [P13 Two-factor setup and fill](../openspec/changes/define-mobile-organization-and-search/specs/mobile-organization-and-search/spec.md#requirement-p13-two-factor-setup-and-fill) · P13-01…P13-12 · 12 scenarios
- [P14 Two-factor codes](../openspec/changes/define-mobile-organization-and-search/specs/mobile-organization-and-search/spec.md#requirement-p14-two-factor-codes) · P14-01…P14-12 · 12 scenarios
- [P15 History, archive and trash](../openspec/changes/define-mobile-organization-and-search/specs/mobile-organization-and-search/spec.md#requirement-p15-history-archive-and-trash) · P15-01…P15-10 · 10 scenarios
- [P16 Search and shortcuts](../openspec/changes/define-mobile-organization-and-search/specs/mobile-organization-and-search/spec.md#requirement-p16-search-and-shortcuts) · P16-01…P16-09 · 9 scenarios

<a id="p17-p20"></a>

### P17–P20 Sharing, invitations and membership

[Route map](../openspec/changes/define-mobile-sharing/coverage.md) · [Decision checklist](../openspec/changes/define-mobile-sharing/tasks.md#formal-specification-decision) · [W2-05](../openspec/changes/define-mobile-sharing/design.md#w2-05-shared-links-and-independent-copies)

- [P17 Sharing Center](../openspec/changes/define-mobile-sharing/specs/mobile-sharing/spec.md#requirement-p17-sharing-center) · P17-01…P17-10 · 10 scenarios
- [P18 Share one item](../openspec/changes/define-mobile-sharing/specs/mobile-sharing/spec.md#requirement-p18-share-one-item) · P18-01…P18-11 · 11 scenarios
- [P19 Receive an item](../openspec/changes/define-mobile-sharing/specs/mobile-sharing/spec.md#requirement-p19-receive-an-item) · P19-01…P19-11 · 11 scenarios
- [P20 Shared vaults](../openspec/changes/define-mobile-sharing/specs/mobile-sharing/spec.md#requirement-p20-shared-vaults) · P20-01…P20-15 · 15 scenarios

<a id="p21-p26"></a>

### P21–P26 Security dashboard and guided fixes

[Route map](../openspec/changes/define-mobile-security-fixes/coverage.md) · [Decision checklist](../openspec/changes/define-mobile-security-fixes/tasks.md#formal-specification-decision) · [W2-14](../openspec/changes/define-mobile-security-fixes/design.md#w2-14-interrupted-password-changes) · [W2-16](../openspec/changes/define-mobile-security-fixes/design.md#w2-16-breach-reports-that-lose-their-source)

- [P21 Security overview](../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#requirement-p21-security-overview) · P21-01…P21-27 · 27 scenarios
- [P22 Compromised passwords](../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#requirement-p22-compromised-passwords) · P22-01…P22-26 · 26 scenarios
- [P23 Reused passwords](../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#requirement-p23-reused-passwords) · P23-01…P23-12 · 12 scenarios
- [P24 Weak passwords](../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#requirement-p24-weak-passwords) · P24-01…P24-11 · 11 scenarios
- [P25 Missing two-factor protection](../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#requirement-p25-missing-two-factor-protection) · P25-01…P25-11 · 11 scenarios
- [P26 Recovery readiness](../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#requirement-p26-recovery-readiness) · P26-01…P26-12 · 12 scenarios

<a id="p27-p30"></a>

### P27–P30 Account, devices, sessions and alerts

[Route map](../openspec/changes/define-mobile-account-controls/coverage.md) · [Decision checklist](../openspec/changes/define-mobile-account-controls/tasks.md#formal-specification-decision) · [W2-01](../openspec/changes/define-mobile-account-controls/design.md#w2-01-one-verification-clock) · [W2-02](../openspec/changes/define-mobile-account-controls/design.md#w2-02-deletion-and-retained-records) · [W2-03](../openspec/changes/define-mobile-account-controls/design.md#w2-03-ownership-and-mandatory-removal) · [W2-04](../openspec/changes/define-mobile-account-controls/design.md#w2-04-session-receipts-and-private-alerts) · [W2-06](../openspec/changes/define-mobile-account-controls/design.md#w2-06-optional-export-before-deletion) · [W2-12](../openspec/changes/define-mobile-account-controls/design.md#w2-12-work-sign-in-and-account-discovery) · [W2-16](../openspec/changes/define-mobile-account-controls/design.md#w2-16-breach-reports-that-lose-their-source)

- [P27 Account and settings](../openspec/changes/define-mobile-account-controls/specs/mobile-account-controls/spec.md#requirement-p27-account-and-settings) · P27-01…P27-25 · 25 scenarios
- [P28 Trusted devices](../openspec/changes/define-mobile-account-controls/specs/mobile-account-controls/spec.md#requirement-p28-trusted-devices) · P28-01…P28-15 · 15 scenarios
- [P29 Account activity](../openspec/changes/define-mobile-account-controls/specs/mobile-account-controls/spec.md#requirement-p29-account-activity) · P29-01…P29-10 · 10 scenarios
- [P30 Notification Center](../openspec/changes/define-mobile-account-controls/specs/mobile-account-controls/spec.md#requirement-p30-notification-center) · P30-01…P30-12 · 12 scenarios

<a id="p31-p35"></a>

### P31–P35 Recovery, offline access and travel

[Route map](../openspec/changes/define-mobile-access-continuity/coverage.md) · [Decision checklist](../openspec/changes/define-mobile-access-continuity/tasks.md#formal-specification-decision) · [W2-07](../openspec/changes/define-mobile-access-continuity/design.md#w2-07-offline-deadlines-and-backgrounding) · [W2-10](../openspec/changes/define-mobile-access-continuity/design.md#w2-10-owner-recovery-and-helper-thresholds) · [W2-15](../openspec/changes/define-mobile-access-continuity/design.md#w2-15-supported-files-and-kit-recovery)

- [P31 Emergency Kit](../openspec/changes/define-mobile-access-continuity/specs/mobile-access-continuity/spec.md#requirement-p31-emergency-kit) · P31-01…P31-14 · 14 scenarios
- [P32 Lost device](../openspec/changes/define-mobile-access-continuity/specs/mobile-access-continuity/spec.md#requirement-p32-lost-device) · P32-01…P32-10 · 10 scenarios
- [P33 Replacement phone](../openspec/changes/define-mobile-access-continuity/specs/mobile-access-continuity/spec.md#requirement-p33-replacement-phone) · P33-01…P33-10 · 10 scenarios
- [P34 Offline Mode](../openspec/changes/define-mobile-access-continuity/specs/mobile-access-continuity/spec.md#requirement-p34-offline-mode) · P34-01…P34-15 · 15 scenarios
- [P35 Travel Mode](../openspec/changes/define-mobile-access-continuity/specs/mobile-access-continuity/spec.md#requirement-p35-travel-mode) · P35-01…P35-15 · 15 scenarios

<a id="p36-p37"></a>

### P36–P37 Migration, backups and synchronization

[Route map](../openspec/changes/define-mobile-data-portability/coverage.md) · [Decision checklist](../openspec/changes/define-mobile-data-portability/tasks.md#formal-specification-decision) · [W2-06](../openspec/changes/define-mobile-data-portability/design.md#w2-06-optional-export-before-deletion) · [W2-08](../openspec/changes/define-mobile-data-portability/design.md#w2-08-scheduled-backups-and-retention) · [W2-09](../openspec/changes/define-mobile-data-portability/design.md#w2-09-portable-backup-and-isolated-restore) · [W2-15](../openspec/changes/define-mobile-data-portability/design.md#w2-15-supported-files-and-kit-recovery)

- [P36 Import and export](../openspec/changes/define-mobile-data-portability/specs/mobile-data-portability/spec.md#requirement-p36-import-and-export) · P36-01…P36-16 · 16 scenarios
- [P37 Automatic backups and sync](../openspec/changes/define-mobile-data-portability/specs/mobile-data-portability/spec.md#requirement-p37-automatic-backups-and-sync) · P37-01…P37-15 · 15 scenarios

<a id="p38-p40"></a>

### P38–P40 Family, organizations and emergency access

[Route map](../openspec/changes/define-mobile-family-and-organization/coverage.md) · [Decision checklist](../openspec/changes/define-mobile-family-and-organization/tasks.md#formal-specification-decision) · [W2-03](../openspec/changes/define-mobile-family-and-organization/design.md#w2-03-ownership-and-mandatory-removal) · [W2-10](../openspec/changes/define-mobile-family-and-organization/design.md#w2-10-owner-recovery-and-helper-thresholds) · [W2-11](../openspec/changes/define-mobile-family-and-organization/design.md#w2-11-emergency-waiting-and-access-windows)

- [P38 Family and organizations](../openspec/changes/define-mobile-family-and-organization/specs/mobile-family-and-organization/spec.md#requirement-p38-family-and-organizations) · P38-01…P38-22 · 22 scenarios
- [P39 Assisted recovery](../openspec/changes/define-mobile-family-and-organization/specs/mobile-family-and-organization/spec.md#requirement-p39-assisted-recovery) · P39-01…P39-13 · 13 scenarios
- [P40 Emergency Access](../openspec/changes/define-mobile-family-and-organization/specs/mobile-family-and-organization/spec.md#requirement-p40-emergency-access) · P40-01…P40-14 · 14 scenarios

<a id="x01-x02"></a>

### X01–X02 Linked passkey and agent sign-in

[Route map](../openspec/changes/define-mobile-wallet-handoffs/coverage.md) · [Decision checklist](../openspec/changes/define-mobile-wallet-handoffs/tasks.md#formal-specification-decision) · [W2-23](../openspec/changes/define-mobile-wallet-handoffs/design.md#w2-23-verified-passkey-handoff) · [W2-24](../openspec/changes/define-mobile-wallet-handoffs/design.md#w2-24-independent-agent-sign-in-decisions)

- [X01 Passkey sign-in](../openspec/changes/define-mobile-wallet-handoffs/specs/mobile-wallet-handoffs/spec.md#requirement-x01-passkey-sign-in) · X01-01…X01-14 · 14 scenarios
- [X02 Agent sign-in via openPass](../openspec/changes/define-mobile-wallet-handoffs/specs/mobile-wallet-handoffs/spec.md#requirement-x02-agent-sign-in-via-openpass) · X02-01…X02-13 · 13 scenarios

## Local validation

OpenSpec 1.12.0 passed strict validation for 10 mobile changes individually and all 16 local items.

The combined review matched all 621 original preview IDs, release suggestions and destinations to the source inventory. All 778 scenarios have a route or detailed review mapping. Both records match the same requirement text. This checks the documents only. Product, device and release evidence remain separate.

## Reviewed text

Both records identify the same approved text. Compute SHA-256 over the concatenated UTF-8 contents of the 16 mobile `spec.md` files using LF line endings, once per capability in P, W, X order. P01, P02 and P03 each have a file. Other groups each have one. Keep the final newline of each file. The individual rows below use the same rule within each group.

`ebd211cf85b9d9f46c5cdc46a0ca1bdef7e9865ee6a2a9d3a5ad7b8b4afa591a`

| Group | SHA-256 |
| --- | --- |
| P01–P03 | `a8b879ab00a6a1317b5c348aefac32e1bed696877abcd01f60197ff15b95e596` |
| P04–P10 | `7d139d88c25eb11d02db272d85dc44d6c577603a2ccc1523ff70f934bd2436f3` |
| P11–P16 | `8f4e0b02797ef780cc8948125921d1e0f1cbe8c5bc326bd3b43ddc4a80a832f1` |
| P17–P20 | `d2092aecda1e8ae410780ccf252c2feaf0d62db16ac573a1e063021f547499e4` |
| P21–P26 | `7a53a6201ba09e91ef539df5bd0f68b816703b7a2d93f1534a6aa98091862a57` |
| P27–P30 | `9621b12ee878f343bddf6acd853100110e5444b2d3eebaee91bdc46b6354f608` |
| P31–P35 | `126048fe7ecb7e690986cb05b3cf7f3905ad1d2fb37fc65819256a19c04544ad` |
| P36–P37 | `eaaf02ceef06ee6a1161c8be82a7d122a55ddd9c80b7f0d1b5a0b90edafc7a69` |
| P38–P40 | `446ee85dc9613bcf86a55f021c509e2cb8e1d1655b61a75adcde19f38d68e794` |
| X01–X02 | `bdf43786bbe01d71377ed08e06ec382ed1525f8158410e0718ffd73475cf4c02` |
