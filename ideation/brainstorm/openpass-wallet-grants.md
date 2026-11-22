# Delegating Credential Use — Brainstorm

Status: brainstorm
Kind: architecture
Summary: Bind an agent's use of one credential to a verified openWallet grant and an exact operation.
Topics: openpass, credential-delegation, openwallet, agent-identity
Repository context: opensoft/openPass-spec and the openWallet grant boundary
Captured: 2026-11-20

## Possible feats

- **Attributable credential use** — an operator can identify the agent composition, grant, and action that led to a request.

## Focus

An agent may need the result of a credentialed read. A grant conveys authority for that operation and the human who delegated it.

## Proposed model

One enrolled agent holds a signed, expiring openWallet grant. A verified workload identity binds the caller to the grant holder and its approved composition. openPass resolves the grant's audience, tenant, item, operation, destination, and expiry against its local policy. Derived grants can narrow those terms. The pilot may decline delegation chains while preserving the narrowing rule for later work. Revocation and the active composition are checked at dispatch.

## Interfaces and boundaries

openWallet defines holder and grant semantics. openPass owns credential-use authorization and records the effective grant. The existing wallet contract and validators leave workload proof verification and issuer integration to a runtime adapter.

## Alternatives and tensions

A shared service token would shorten the first integration and would lose attribution and composition binding. A grant that is valid for a class of actions would reduce operator work and broaden the effect of a stolen or misdirected session.

## Open questions

Which pilot issuer and runtime can prove the approved composition with appropriate freshness? Where will the production reviewer verify issuer and revocation state independently?

## Relationships

See [the fixed connector boundary](openpass-credential-use.md) and [the delegated workflow](openpass-synthesis-delegated-access.md).
