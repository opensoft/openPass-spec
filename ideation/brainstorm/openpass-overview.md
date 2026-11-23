# openPass Overview — Brainstorm

Status: brainstorm
Kind: reference
Summary: Create an agent-first credential broker with a small human vault, starting with one authorized API read and expanding to independent authentication and browser access.
Topics: openpass, credential-brokering, human-vault, openwallet, openmfa, browser-autofill
Repository context: opensoft/openPass-spec, with implementation planned in opensoft/openPass-code
Captured: 2026-11-20

## Possible feats

- **Operator-controlled agent credential use** — an operator enrolls a credential, delegates one read, sees the outcome, and revokes access.
- **A browser extension to delegated access** — a tested runtime can later fill one approved login and confine the ensuing session.

## Motivation

Agents need to use services whose authentication still relies on passwords or tokens. Putting those values in a chat, tool result, or general-purpose agent environment makes custody and accountability hard to define. Humans need a practical way to manage what they have delegated.

## Goals

- Give an enrolled agent one authorized read with verifiable attribution.
- Give a human operator credential management and a view of access history.
- Keep the model/tool channel free of secret values.

## Non-goals

The first pilot excludes general-purpose browser automation, passkey custody, TOTP, sharing links, offline sync, recovery of a user-held encryption key, arbitrary API requests, production tenant onboarding, and signing actions.

## What the system delivers

The proposed pilot has one tenant, one enrolled agent, one operator, and one fixed read-only API operation. A broker uses Azure Key Vault for secret values and a durable store for item, version, grant, and audit metadata. An operator enrolls, searches, rotates, and disables items and assigns or revokes the one agent's grant.

## System model

```mermaid
flowchart LR
  H[Human operator] --> U[Human vault]
  U --> B[openPass policy and audit]
  A[Enrolled agent] --> B
  W[openWallet grant and workload proof] --> B
  B --> C[Fixed API connector]
  K[Azure Key Vault] --> C
  C --> R[Read-only API]
  C --> B
  B --> A
```

The agent requests an operation by identifier. The broker handles credential resolution and returns typed result data and an audit reference. The trusted review surface and the external service have separate responsibilities.

## Cluster map

- [Delegated credential access](openpass-synthesis-delegated-access.md) connects grant identity, credential lifecycle, operator intent, and the outbound read.

## How it fits

openWallet supplies holder and grant semantics. A later openMFA adapter can verify fresh evidence. openSig provides a precedent for binding operator consent to an exact action. 1Password gives three useful comparison points, namely runtime secrets, workload credential brokering, and approved browser fill. This plan starts with the workload pattern. [1Password Credential Broker](https://1password.com/product/credential-broker) · [1Password for Agents](https://support.1password.com/1password-for-agents/)

## Key decisions and open questions

The MVP assumes openPass is a trusted broker that may handle plaintext inside its connector. A client-side encrypted vault would require another key and recovery design. The pilot uses synthetic accounts. The real issuer, upstream owner, and rollout environment require selection before operational use. ROM with two engineers and part-time security review is 3–5 weeks for the defined pilot and 8–12 weeks total for an internal rollout, assuming the identity and Azure dependencies can be supplied.

## Document map

- Synthesis — [Delegated credential access](openpass-synthesis-delegated-access.md)
- Atomic — [Wallet grants](openpass-wallet-grants.md), [fixed connector](openpass-credential-use.md), [human vault](openpass-human-vault.md), [browser and assurance](openpass-browser-assurance.md)
- Planning — [Speckit MVP](../../specs/001-agent-credential-broker/spec.md) and [OpenSpec change](../../openspec/changes/archive/2026-11-22-add-agent-credential-broker/proposal.md)
