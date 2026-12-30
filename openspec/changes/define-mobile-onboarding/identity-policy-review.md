# W2-12 enabled identity-policy comparison

This records task 2.2 for the [W2-12 design](design.md#w2-12-work-sign-in-and-account-discovery)
and M02–M04. It compares the adopted mobile behavior with the current code and
one read-only hosted QA observation. It does not qualify an onboarding client,
prove a deployment matches the code commit, or approve work access.

## Evidence and allowed paths

On 2026-12-30, a signed-out GET of the hosted QA vault's `/auth/login` returned
a direct redirect to the Opensoft Keycloak realm for the vault QA client. The
response presented no provider chooser. Only the provider destination was
recorded; the transaction state, nonce, challenge and cookie were discarded.
This is an observation of that QA entry point, not a claim about every
deployment or account policy.

At openPass-code main `c3ac81fc74636b75d7a1d8fee90a23eded0c23ab`, the
[sign-in configuration](https://github.com/opensoft/openPass-code/blob/c3ac81fc74636b75d7a1d8fee90a23eded0c23ab/src/human-vault/sign-in-config.ts)
requires an ES256 primary OIDC issuer and permits up to four explicitly
configured additional ES256 or RS256 issuers. The
[account policy](https://github.com/opensoft/openPass-code/blob/c3ac81fc74636b75d7a1d8fee90a23eded0c23ab/src/human-vault/sign-in.ts)
maps an additional issuer and subject to one existing account. `allowPrimary`
controls whether that account may use primary sign-in; an SSO-required account
cannot fall back to it. A verified provider sign-in opens an account session
and leaves the vault locked. The particular account bindings, allowed fallback,
tenant and membership for hosted QA were not exposed by this read-only check.

| Mobile requirement | Comparison with enabled QA path and code | Qualification status |
| --- | --- | --- |
| [M02-01…M02-04](specs/mobile-onboarding/spec.md#requirement-02-create-account): neutral email-first discovery before naming a company | The observed QA entry starts OIDC directly. No address-confirmation or exact verified-domain discovery was observed. Do not infer membership from an email domain. | Not qualified for this QA path. |
| [M03-01…M03-05](specs/mobile-onboarding/spec.md#requirement-03-confirm-your-email): single-use link or six-digit code bound to one attempt | The current OIDC sign-in module and observed QA redirect do not provide evidence of the separate mobile email-confirmation flow. | Not qualified. |
| [M04-01…M04-03](specs/mobile-onboarding/spec.md#requirement-04-set-up-your-sign-in-method): standalone email link or code, account password and optional openWallet passkey | Current evidence supports configured OIDC account sign-in. It does not establish these three first-run choices. Passkey custody remains with openWallet. | Not qualified; do not show an unavailable method as enabled. |
| [M04-04…M04-05](specs/mobile-onboarding/spec.md#requirement-04-set-up-your-sign-in-method): work discovery, required provider and safe retry | Exact issuer/subject bindings and account-specific primary fallback exist in code. The observed QA entry offered only its primary route. Verified domains, an additional work provider, active membership, Android return and failure behavior were not qualified together. | Configurable provider support is narrower than the complete mobile work flow. |
| [M04-06…M04-07](specs/mobile-onboarding/spec.md#requirement-04-set-up-your-sign-in-method): resolve Personal and require bound work identity | Provider identity cannot by itself create or unlock a Personal vault or grant work membership. Code binds the provider to an existing account; the QA check did not establish tenant and membership authority for a work vault. | Keep work access unavailable until current subject, issuer, tenant, transaction and membership are verified. |

## Restrictions before support is declared

- The approved standalone path defaults to a fresh email link or code after
  address confirmation. The observed OIDC route is an existing QA sign-in path;
  it does not replace M02–M04 first-run enrollment or prove its email methods.
- A domain match is a routing hint only. Company disclosure requires the
  correct confirmed attempt; work access requires a configured provider
  binding and current membership. Do not join accounts by email.
- Fallback is account-specific. Deny primary sign-in for an account whose
  protected policy requires SSO. Retry must start a fresh transaction in the
  initiating client, without silently changing methods or unlocking a vault.
- Before a supported-client claim, inspect the enabled protected provider and
  directory policy without exposing secrets, then exercise M02–M04 on the
  exact client and deployment version. Record allowed issuer and client,
  fallback, tenant, membership, denial, cancellation and Android return
  outcomes. User-facing physical qualification remains at the agreed RC1 gate.

The [feature acceptance map](../../../specs/004-mobile-onboarding/acceptance.md)
contains the planned cases. Tasks 2.2–2.5 remain open for protected identity
policy and mobile-flow qualification, file/platform support, implementation
authorization and observed non-Apple release evidence.
