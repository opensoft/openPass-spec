# Browser Autofill and Fresh Authentication — Brainstorm

Status: brainstorm
Kind: architecture
Summary: Add openMFA verification and controlled, origin-bound autofill after the API broker is proven.
Topics: openpass, openmfa, browser-autofill, factor-independence
Repository context: opensoft/openPass-spec and proposed openMFA and browser runtime integrations
Captured: 2026-11-20

## Possible feats

- **Fresh approval for a browser login** — a human independently authenticates and approves a named agent, account, origin, and session lifetime.
- **Task-specific browser sessions** — a trusted runtime fills and protects the login and bounds the resulting session.

## Focus

A browser session can carry the same authority as the password. Credential injection and the resulting cookies, network traces, browser state, and agent capabilities must be considered together.

## Proposed model

After the API pilot, a browser adapter could request an item-scoped use with the exact destination origin and tab or session identity. A trusted runtime performs the fill and submission, then exposes a restricted interaction surface. It closes the isolated session after the task or at expiration. Site-side session invalidation depends on the provider.

openMFA can later verify fresh, action-bound human or workload evidence through an adapter. openPass still checks the authorization. TOTP held in the same custody and callable by the same agent does not establish independent human approval. Any future external-provider TOTP use needs its own adapter and evidence about custody.

## Alternatives and tensions

Browser automation brings sites into scope when no API exists, at the cost of a larger trust boundary and more variation in forms and sessions. Passkeys require a separate relying-party, custody, device, and recovery design.

## Open questions

Which browser runtime can prevent secret-bearing observations and protect its post-login session? Which sites can reliably terminate sessions at the end of a task?

## Relationships

See [the delegated workflow](openpass-synthesis-delegated-access.md) and [1Password's browser threat model](https://support.1password.com/1password-for-agents-security/).
