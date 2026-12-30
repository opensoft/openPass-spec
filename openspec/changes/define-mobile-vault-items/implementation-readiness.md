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
