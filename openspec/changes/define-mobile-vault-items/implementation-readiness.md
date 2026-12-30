# P04–P10 implementation handoff review

This is the specification-level task 3.1 review. It confirms that each adopted
mobile item path defines accessible controls, safe cancellation, interrupted
responses and loss-of-authorization behavior. It does not establish that a
client implements or passes those rules.

The [adoption record](../../../requirements/mobile-spec-adoption.md#p04-p10)
covers all 83 scenarios without exclusions. The [original workflow
index](../../../requirements/mobile-design-catalog.md#workflow-index) labels
the seven P04–P06 previews MVP and the four P07–P10 previews Beta. The
[design trade-offs](design.md#risks--trade-offs) preserve a review step at
checkout, clear a selection when its destination changes and prevent a reused
screen from dropping route-specific checks.

| Path | Accessible names and results | Safe cancellation | Interrupted or uncertain response | Loss of authorization |
| --- | --- | --- | --- | --- |
| [P04 Saved login](specs/mobile-vault-items/spec.md#requirement-p04-saved-login) | P04-10 names each field action and announces visibility, copy and save status without speaking secrets. | P04-07 discards a changed masked draft without writing. | P04-08 blocks a concurrent revision and reconciles the original save before retry. | P04-09 removes disallowed actions, protected metadata and drafts; phone verification cannot replace vault access. |
| [P05 New login and generator](specs/mobile-vault-items/spec.md#requirement-p05-new-login-and-generator) | P05-11 names modes, switches, counts and unsaved state and returns focus to the editor. | P05-03 leaves without a write; P05-09 allows duplicate review without modifying the original. | P05-10 checks the original operation before retrying an uncertain save. | P05-10 clears candidates and private inputs when the account, destination or write authority changes and rejects late replies. |
| [P06 Login autofill and capture](specs/mobile-vault-items/spec.md#requirement-p06-login-autofill) | P06-12 names destination, account, actions and verification alternatives; results do not rely on color. | P06-02 makes dismissal and Not now no-write actions; P06-06 releases nothing on a cancelled fill confirmation. | P06-11 reconciles an uncertain write and prevents a repeated revision; P06-03 invalidates a repeated or late confirmation. | P06-03 drops consent when form, origin, app binding, account, permission, revision or lock changes. P06-04 and P06-05 separately verify the web origin and Android package plus signer. |
| [P07 Secure notes](specs/mobile-vault-items/spec.md#requirement-p07-secure-notes) | P07-12 names field-specific reveal, copy and edit actions, announces non-secret status and restores focus. | P07-09 requires separate export confirmation; Back or Cancel creates no external copy. | P07-03 holds a changed file safely; P07-10 blocks conflicting versions and reconciles a lost save reply. | P07-11 closes protected views, drafts and previews and invalidates pending work after revocation or account change. |
| [P08 Payment cards](specs/mobile-vault-items/spec.md#requirement-p08-payment-cards) | P08-11 gives field-specific action names, usable keyboard focus and non-secret results. | P08-09 offers Keep editing or Discard and leaves the old masked card intact on discard. | P08-10 reconciles a lost save reply before retry or success; P08-09 requires review of a conflicting revision. | P08-10 retires protected content and late responses on lock or access loss; P08-12 and P08-13 keep restricted security-code fields unavailable, including older records. |
| [P09 Identity and addresses](specs/mobile-vault-items/spec.md#requirement-p09-identity-and-addresses) | P09-12 labels roles, selection and shared-edit scope independently of color and restores focus. | P09-10 discards a provisional identity without changing saved addresses or links. | P09-10 reconciles an uncertain combined identity/address save and prevents partial links. | P09-11 rechecks revisions and affected uses, blocks hidden-reference disclosure and ignores late responses on lock or account change. |
| [P10 Checkout autofill](specs/mobile-vault-items/spec.md#requirement-p10-checkout-autofill) | P10-12 names pickers, sources, groups and omissions and distinguishes a fill from a purchase. | P10-10 leaves merchant fields unchanged on cancellation or failed confirmation; P10-08 permits field omission. | P10-11 distinguishes confirmed, skipped and uncertain fields after an interrupted release without automatic retry. | P10-02 and P10-11 discard consent after destination, scope, policy or revision changes; a new unlock cannot revive the old fill. |

## Authority and release boundary

- P04 and P05 use the selected unlocked vault, current item revision and
  current write or reveal permission. Candidate generation does not create an
  item; a fill or capture does not grant a vault write.
- P06 requires an exact approved HTTPS origin for a supported browser form or
  a verified Android package and current signer for a native request. The
  owner approves one account and one fill. Site submission, later capture and
  vault update remain distinct decisions. Standalone password use does not
  depend on openWallet; passkey custody stays in openWallet.
- P07 attachment preview and export, P08 payment-card fields, P09 linked
  addresses and P10 checkout each require their own recipient, field and
  revision checks. The initial P08 card profile excludes security-code
  storage and transfer. P10 leaves order submission with the merchant and
  owner.
- The MVP labels for P04–P06 and Beta labels for P07–P10 are original design
  suggestions. The deferred Beta review does not promote cards, addresses or
  checkout, and the adopted design is not a release result.

## Remaining handoff gates

### Current dependency and evidence check · 2026-12-30

The [code main snapshot](https://github.com/opensoft/openPass-code/tree/c3ac81fc74636b75d7a1d8fee90a23eded0c23ab) contains the web vault, item controls and types, password generator, checkout client, Android vault activity and separate Android Autofill service. Their presence is a starting boundary, not proof that P04–P10 is implemented. The 004 onboarding dependency is still open for configured work sign-in and account discovery (M02–M04) and file/kit client qualification (M07–M08); see the [current 004 comparison](https://github.com/opensoft/openPass-spec/pull/131). Start no P04–P10 implementation that assumes those paths are qualified. Keep standalone password use independent of openWallet and passkeys in openWallet.

The [planned acceptance map](../../../specs/005-mobile-vault-items/acceptance.md) has one distinct check for every adopted scenario: P04 10, P05 11, P06 12, P07 12, P08 13, P09 12 and P10 13, for 83 total. Each check links to its scenario and states a visible observation. Use the following evidence packages when a delivery owner is named; a package passes only after its linked individual checks have observed results.

| Scenarios | Planned evidence package | Client and release boundary |
| --- | --- | --- |
| P04-01–10 | Masked read, timed reveal, clipboard ownership, edit revision, uncertain save, cancellation, access loss and accessible result. | Responsive web vault first; signed Android vault separately at RC1. |
| P05-01–11 | Generator modes and limits, draft-only candidate, duplicate review, one confirmed save, missing reply and changed destination. | Responsive web vault first; signed Android vault separately at RC1. |
| P06-01–12 | Exact browser origin and form, one-account approval, single fill, capture and update CAS; independent Android package and current signer checks, cancellation and late reply refusal. | Browser extension and Android Autofill are distinct claims. Hosted browser checks do not qualify the signed phone; physical Android acceptance remains at RC1. |
| P07-01–12 | Note field policy, protected attachment preview and export, interrupted replacement, no-write cancellation, revocation and accessibility. | Web vault and signed Android vault need separate observations. |
| P08-01–13 | Card field policy and masked view, restricted security-code refusal for new and legacy records, import/restore boundaries, conflict and loss of authority. | Beta item scope; no security-code storage or transfer. Do not infer checkout qualification from card storage. |
| P09-01–12 | Address reuse, link and detach, atomic identity/address save, conflicting revision, restricted field disclosure and accessible selection. | Beta item scope; local identity data is not a verified openWallet claim. |
| P10-01–13 | One verified merchant and field preview, omissions, changed destination or policy, uncertain fill, cancellation and no automatic purchase. | Beta checkout scope; browser and any later native Android checkout require separate target qualification. |

Record each supported client and version, starting authority, action, observed effect and redacted result against its existing check. Keep absent clients and prerequisites marked pending; do not convert a hosted simulation into physical qualification. Apple testing and user testing are deferred to a future release and RC1 respectively. The Chrome Web Store listing stays draft and the live pilot stays closed. The engineering delivery owner is not yet assigned, and product and security review remain separate gates.

The [feature plan](../../../specs/005-mobile-vault-items/plan.md) depends on
004 sign-in and an authorized unlocked Personal vault. The
[acceptance map](../../../specs/005-mobile-vault-items/acceptance.md) contains
planned checks for all 83 scenarios; none is a result from this review. Task
3.2 still needs the current dependency and supported-client check, a named
delivery owner, selected evidence and explicit exclusions. Task 3.3 still
needs product and security review before implementation. Later qualification
must record client, version, scenario and observed outcome, including denied,
interrupted and unknown paths, with keyboard, larger-text and screen-reader
results for each applicable client.
