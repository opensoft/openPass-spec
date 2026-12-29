## Why

An owner needs to see which account still needs attention when the site and the saved item disagree.

## What Changes

- Define **Security dashboard and guided fixes** for openPass on mobile. Use one finding per affected account and reason. Resume unfinished changes from the same finding. Keep site acceptance, local storage and evidence of remediation separate.
- Define [Screen 22](../../../requirements/mobile-design-catalog.md#22-security-dashboard) for reviewing distinct logins across permitted unlocked vaults. Prioritize known breach matches, group reused passwords, explain weaknesses and distinguish confirmed 2FA gaps and website recovery readiness. Show incomplete checks, interrupted updates and loss of access explicitly.
- Define [Screen 23](../../../requirements/mobile-design-catalog.md#23-fix-a-compromised-password) for changing a compromised password on the verified website and updating the selected saved login once. Cover generation, intentional fill, rejection, unknown results, interrupted writes, protected resumption and a separate security recheck.
- Define [Screen 24](../../../requirements/mobile-design-catalog.md#24-fix-reused-passwords) for reviewing exact password matches and changing one login at a time. Keep checklist progress, pending updates and remaining matches distinct as the owner changes accounts or vault scope.
- Define [Screen 24A](../../../requirements/mobile-design-catalog.md#24a-ai-password-assistant) as optional Beta navigation help for P22–P24. Prefer verified routes. Keep sign-in, CAPTCHA, second factors and website submission with the owner. Preserve the manual path, independent vault approval and confirmed progress. A public directory and autonomous agent delegation remain outside this change.
- Link [Screens 24B–24D](design.md#screens-24b24d-breach-response) to the proposed S08 breach response in [PR #88](https://github.com/opensoft/openPass-spec/pull/88). Keep optional monitoring distinct from password matches, notification state and completed mitigation.
- Define [Screen 24C](design.md#screen-24c-guided-breach-mitigation) for resuming a response to a specific disclosure. Link a separate password change per login, targeted service sign-out, review of 2FA and recovery codes, and owner-reported checks. Show partial progress and the evidence behind each result.
- Define [Screen 24D](design.md#screen-24d-security-incident-history) for browsing authorized incidents, resuming outstanding work and comparing changed disclosures. Preserve earlier evidence and distinguish inbox decisions, corrected advice and actual progress.
- Define [Screen 25](design.md#screen-25-fix-weak-passwords) for explaining weak passwords, choosing random passwords or passphrases, changing the selected website and rechecking its saved login. Track progress separately from deferred and pending work.
- Define [Screen 26](design.md#screen-26-fix-missing-2fa) for confirmed 2FA gaps. Guide service setup, offer openPass or an external authenticator, confirm the result for the selected login and track recovery codes separately.
- Define [Screen 27](design.md#screen-27-recovery-readiness) for website recovery readiness across eligible logins. Offer current-set import, owner-led replacement on the service, confirmed vault saves, outside reports and safe resumption. Keep website codes separate from the Emergency Kit.
- Map 44 original previews to [observable acceptance criteria](specs/mobile-security-fixes/spec.md) in the [workflow index](coverage.md). Preserve each original destination and proposed release.
- Cover [P21 Security overview](coverage.md#p21), [P22 Compromised passwords](coverage.md#p22), [P23 Reused passwords](coverage.md#p23), [P24 Weak passwords](coverage.md#p24), [P25 Missing two-factor protection](coverage.md#p25), [P26 Recovery readiness](coverage.md#p26).
- Record design approval for [W2-14 Interrupted password changes](design.md#w2-14-interrupted-password-changes) for P22, P24. Keep unsubmitted candidates transient. For a submitted or uncertain change, use a protected, device-local recovery draft for at most 24 hours.
- Record design approval for [W2-16 Breach reports that lose their source](design.md#w2-16-breach-reports-that-lose-their-source) for P21. Require a current eligible report before an actionable breach alert. Preserve prior work when the source loses eligibility.

## Capabilities

### New Capabilities

- `mobile-security-fixes` covers P21–P26 in the [mobile design catalog](../../../requirements/mobile-design-catalog.md).

### Modified Capabilities

None. [Human password vault](../expand-openpass-password-manager/specs/human-password-vault/spec.md) remains the governing reference for existing behavior. Preserve standalone use without a linked wallet. openWallet retains passkey custody.

## Impact

**Speckit handoff** · [012-mobile-security-fixes](../../../specs/012-mobile-security-fixes/spec.md) is the approved feature specification for this change. Its [planned checks](../../../specs/012-mobile-security-fixes/acceptance.md) cover all 99 scenarios. Brett approved this handoff on 2026-12-28 for design and specification only.

**Formally adopted · 2026-12-28** · Brett approved all 99 scenarios for [P21–P26 in the adoption record](../../../requirements/mobile-spec-adoption.md#p21-p26) without exclusions. The [authority review and future checks](design.md#review-before-adoption) separate the approved target from implementation and qualification.

This adopted specification defines target behavior for mobile clients and the handoffs in the [design](design.md). It authorizes no runtime, storage, credential, policy or deployment changes. Release labels describe the original design inventory. They do not establish availability or qualification.
