# Planned checks — Sign in and open Personal

**P01–P03 · 11 requirements · 79 scenarios** · [Feature](spec.md) · [Route map](../../openspec/changes/define-mobile-onboarding/coverage.md) · [Handoff order](../../requirements/mobile-speckit-handoff.md#order)

Use fictional records and simulated decisions for review. Each row is a planned check. The observation identifies the first visible result to inspect. Open the case for the complete trigger, outcome and every additional condition. A pass requires them all. Source IDs include relevant return routes and detailed review states. No product results have been recorded.

For later evidence, record the case ID, supported client and version, starting permissions, action, expected and observed effects and a redacted result. Mark missing prerequisites as blocked. Record skipped and failed checks separately. Never include secret values or private account details. Apply the [shared evidence and accessibility checks](../../requirements/mobile-speckit-handoff.md#evidence-and-decision) to each applicable route.

## FR-001

[P01 · 01 Welcome](../../openspec/changes/define-mobile-onboarding/specs/mobile-onboarding/spec.md#requirement-01-welcome) · Story 1 · SC-001 · [Source routes](../../openspec/changes/define-mobile-onboarding/coverage.md#p01)

| Planned check | Original routes | Expected observation |
| --- | --- | --- |
| [M01-01 Start a new account](../../openspec/changes/define-mobile-onboarding/specs/mobile-onboarding/spec.md#scenario-m01-01-start-a-new-account) | P01.1 | The client must open 02 without requesting wallet installation, biometric enrollment, file access or a recovery secret. |
| [M01-02 Use an existing account](../../openspec/changes/define-mobile-onboarding/specs/mobile-onboarding/spec.md#scenario-m01-02-use-an-existing-account) | P01.1, P01.5, P02.2 | The client must resolve the account and show an existing Personal vault locked, with applicable unlock and recovery options. |
| [M01-03 Recover access](../../openspec/changes/define-mobile-onboarding/specs/mobile-onboarding/spec.md#scenario-m01-03-recover-access) | P01.1 | The client must distinguish account sign-in help from recovery of a forgotten vault passphrase. |

## FR-002

[P01 · 02 Create account](../../openspec/changes/define-mobile-onboarding/specs/mobile-onboarding/spec.md#requirement-02-create-account) · Story 1 · SC-001 · [Source routes](../../openspec/changes/define-mobile-onboarding/coverage.md#p01)

| Planned check | Original routes | Expected observation |
| --- | --- | --- |
| [M02-01 Validate the address](../../openspec/changes/define-mobile-onboarding/specs/mobile-onboarding/spec.md#scenario-m02-01-validate-the-address) | P01.2 | The client must show an actionable inline error, retain the editable input and send no request. |
| [M02-02 Request a link once](../../openspec/changes/define-mobile-onboarding/specs/mobile-onboarding/spec.md#scenario-m02-02-request-a-link-once) | P01.2 | The client must have one pending request for that attempt, show progress and open 03 on acceptance. |
| [M02-03 Retry or leave](../../openspec/changes/define-mobile-onboarding/specs/mobile-onboarding/spec.md#scenario-m02-03-retry-or-leave) | P01.2 | The client must keep the address editable, explain how to retry and avoid claiming that mail arrived. |
| [M02-04 Delay organization disclosure](../../openspec/changes/define-mobile-onboarding/specs/mobile-onboarding/spec.md#scenario-m02-04-delay-organization-disclosure) · [W2-12](../../openspec/changes/define-mobile-onboarding/design.md#w2-12-work-sign-in-and-account-discovery) | P01.2, P01.3 | openPass must return a neutral confirmation step, withhold company and membership details and invalidate the superseded attempt. |

## FR-003

[P01 · 03 Confirm your email](../../openspec/changes/define-mobile-onboarding/specs/mobile-onboarding/spec.md#requirement-03-confirm-your-email) · Story 1 · SC-001 · [Source routes](../../openspec/changes/define-mobile-onboarding/coverage.md#p01)

| Planned check | Original routes | Expected observation |
| --- | --- | --- |
| [M03-01 Follow the link](../../openspec/changes/define-mobile-onboarding/specs/mobile-onboarding/spec.md#scenario-m03-01-follow-the-link) | P01.3 | The service must confirm the bound address once, retire the companion code and return the requesting flow to the appropriate sign-in choice. |
| [M03-02 Enter a code instead](../../openspec/changes/define-mobile-onboarding/specs/mobile-onboarding/spec.md#scenario-m03-02-enter-a-code-instead) | P01.3 | The client must support typing or pasting six digits including a leading zero, require all six and offer a clear correction for invalid input. |
| [M03-03 Confirm elsewhere](../../openspec/changes/define-mobile-onboarding/specs/mobile-onboarding/spec.md#scenario-m03-03-confirm-elsewhere) | P01.3 | The original client must advance only on a successful check of its own confirmed attempt. |
| [M03-04 Resend or change email](../../openspec/changes/define-mobile-onboarding/specs/mobile-onboarding/spec.md#scenario-m03-04-resend-or-change-email) | P01.3 | The client must offer inbox help and show a 30-second resend countdown, respecting any longer service cooldown. |
| [M03-05 Reject stale or incorrect proof](../../openspec/changes/define-mobile-onboarding/specs/mobile-onboarding/spec.md#scenario-m03-05-reject-stale-or-incorrect-proof) | P01.3 | The client must remain unconfirmed, explain how to retry or request fresh mail and respect any rate limit. |

## FR-004

[P01 · 04 Set up your sign-in method](../../openspec/changes/define-mobile-onboarding/specs/mobile-onboarding/spec.md#requirement-04-set-up-your-sign-in-method) · Story 1 · SC-001 · [Source routes](../../openspec/changes/define-mobile-onboarding/coverage.md#p01)

| Planned check | Original routes | Expected observation |
| --- | --- | --- |
| [M04-01 Choose passwordless email](../../openspec/changes/define-mobile-onboarding/specs/mobile-onboarding/spec.md#scenario-m04-01-choose-passwordless-email) | P01.5 | The service must bind the choice to the confirmed enrollment without requiring an account password or openWallet. |
| [M04-02 Choose an account password](../../openspec/changes/define-mobile-onboarding/specs/mobile-onboarding/spec.md#scenario-m04-02-choose-an-account-password) | P01.5 | The client must mask both entries, allow independent reveal, show the applicable requirements and reject a mismatch before saving. |
| [M04-03 Use an openWallet passkey](../../openspec/changes/define-mobile-onboarding/specs/mobile-onboarding/spec.md#scenario-m04-03-use-an-openwallet-passkey) | P01.5 | openPass must request the wallet ceremony for the intended account, accept only an authorized matching result and retain only permitted references and display metadata. |
| [M04-04 Follow the organization route](../../openspec/changes/define-mobile-onboarding/specs/mobile-onboarding/spec.md#scenario-m04-04-follow-the-organization-route) | P01.4 | The client must identify the organization, offer its configured single sign-on and allow another email. |
| [M04-05 Handle provider failure](../../openspec/changes/define-mobile-onboarding/specs/mobile-onboarding/spec.md#scenario-m04-05-handle-provider-failure) | P01.4 | The client must offer retry or another address without silently bypassing required sign-in, attaching membership or linking an existing account by email alone. |
| [M04-06 Resolve Personal before creation](../../openspec/changes/define-mobile-onboarding/specs/mobile-onboarding/spec.md#scenario-m04-06-resolve-personal-before-creation) | P01.5 | openPass must show 05 only after confirming that Personal is absent for this account. |
| [M04-07 Require a bound work identity](../../openspec/changes/define-mobile-onboarding/specs/mobile-onboarding/spec.md#scenario-m04-07-require-a-bound-work-identity) · [W2-12](../../openspec/changes/define-mobile-onboarding/design.md#w2-12-work-sign-in-and-account-discovery) | P01.3, P01.4, P01.5 | openPass must offer a join request only where allowed and deny work access until a current subject, issuer, tenant, transaction and membership all match. |

## FR-005

[P01 · 05 Create your Personal vault](../../openspec/changes/define-mobile-onboarding/specs/mobile-onboarding/spec.md#requirement-05-create-your-personal-vault) · Story 1 · SC-001 · [Source routes](../../openspec/changes/define-mobile-onboarding/coverage.md#p01)

| Planned check | Original routes | Expected observation |
| --- | --- | --- |
| [M05-01 Check both entries while typing](../../openspec/changes/define-mobile-onboarding/specs/mobile-onboarding/spec.md#scenario-m05-01-check-both-entries-while-typing) | P01.6 | The client must require at least 16 characters, enforce the supported upper bound consistently with unlock and recovery, and enable creation only for an exact match. |
| [M05-02 Suggest a passphrase](../../openspec/changes/define-mobile-onboarding/specs/mobile-onboarding/spec.md#scenario-m05-02-suggest-a-passphrase) | P01.6 | The client must produce a new local suggestion and preserve the previous field values until acceptance. |
| [M05-03 Create and continue](../../openspec/changes/define-mobile-onboarding/specs/mobile-onboarding/spec.md#scenario-m05-03-create-and-continue) | P01.6, P02.7 | The client must clear the entries, show one unlocked Personal with zero items and offer 06 without granting phone unlock or activating a kit. |
| [M05-04 Lose a creation response](../../openspec/changes/define-mobile-onboarding/specs/mobile-onboarding/spec.md#scenario-m05-04-lose-a-creation-response) | P01.6 | openPass must reconcile the authoritative vault identity before another write and preserve any existing keys, grants and items. |

## FR-006

[P01 · 06 Set up this phone](../../openspec/changes/define-mobile-onboarding/specs/mobile-onboarding/spec.md#requirement-06-set-up-this-phone) · Story 1 · SC-001 · [Source routes](../../openspec/changes/define-mobile-onboarding/coverage.md#p01)

| Planned check | Original routes | Expected observation |
| --- | --- | --- |
| [M06-01 Skip or use unsupported hardware](../../openspec/changes/define-mobile-onboarding/specs/mobile-onboarding/spec.md#scenario-m06-01-skip-or-use-unsupported-hardware) | P01.8, P01.9 | The client must offer 07 with passphrase access intact, explain any limitation and allow later setup in settings. |
| [M06-02 Qualify the phone](../../openspec/changes/define-mobile-onboarding/specs/mobile-onboarding/spec.md#scenario-m06-02-qualify-the-phone) | P01.8, P02.3 | The client must explain each hardware check, explicitly instruct the owner to cancel the cancellation prompt, show any failed step with text and color and allow retry. |
| [M06-03 Register and verify at account level](../../openspec/changes/define-mobile-onboarding/specs/mobile-onboarding/spec.md#scenario-m06-03-register-and-verify-at-account-level) | P01.10, P02.4 | openPass must verify possession and current registration for that account and phone independently of Personal, including when Personal is absent or locked. |
| [M06-04 Enable unlock for Personal](../../openspec/changes/define-mobile-onboarding/specs/mobile-onboarding/spec.md#scenario-m06-04-enable-unlock-for-personal) | P01.11 | The client must reuse the registered name, require fresh platform approval for Personal and show the switch on only after the service confirms the bound grant. |
| [M06-05 Try the granted unlock](../../openspec/changes/define-mobile-onboarding/specs/mobile-onboarding/spec.md#scenario-m06-05-try-the-granted-unlock) | P01.11 | Access must require this vault's current grant, online authorization and fresh platform proof with fingerprint or PIN only where the protection level permits. |
| [M06-06 Separate the display and authorization clocks](../../openspec/changes/define-mobile-onboarding/specs/mobile-onboarding/spec.md#scenario-m06-06-separate-the-display-and-authorization-clocks) | P01.11 | A labeled three-minute ring must drain while authorized, with silent checks every 15 seconds. |
| [M06-07 Lock independently of verification](../../openspec/changes/define-mobile-onboarding/specs/mobile-onboarding/spec.md#scenario-m06-07-lock-independently-of-verification) | P01.11 | The client must clear decrypted material and pending unlocks. |
| [M06-08 Read the shield without relying on color](../../openspec/changes/define-mobile-onboarding/specs/mobile-onboarding/spec.md#scenario-m06-08-read-the-shield-without-relying-on-color) | P01.10 | openPass must explain the qualification level, current verification and next permitted action. |
| [M06-09 Expire a verification during a silent check](../../openspec/changes/define-mobile-onboarding/specs/mobile-onboarding/spec.md#scenario-m06-09-expire-a-verification-during-a-silent-check) · [W2-01](../../openspec/changes/define-mobile-onboarding/design.md#w2-01-one-verification-clock) | P01.10, P01.11 | openPass must clear readiness at the deadline, discard the late result and require a fresh verification. |
| [M06-10 Return after the phone sleeps](../../openspec/changes/define-mobile-onboarding/specs/mobile-onboarding/spec.md#scenario-m06-10-return-after-the-phone-sleeps) · [W2-01](../../openspec/changes/define-mobile-onboarding/design.md#w2-01-one-verification-clock) | P01.8, P01.11 | openPass must leave Personal locked, remove the expired indicator and offer Verify device. |

## FR-007

[P01 · 07 Set up your Emergency Kit](../../openspec/changes/define-mobile-onboarding/specs/mobile-onboarding/spec.md#requirement-07-set-up-your-emergency-kit) · Story 1 · SC-001 · [Source routes](../../openspec/changes/define-mobile-onboarding/coverage.md#p01)

| Planned check | Original routes | Expected observation |
| --- | --- | --- |
| [M07-01 Prepare using existing authority](../../openspec/changes/define-mobile-onboarding/specs/mobile-onboarding/spec.md#scenario-m07-01-prepare-using-existing-authority) | P01.12, P02.13 | openPass must offer current passphrase confirmation, or a fresh permitted platform prompt when online with a verified registration and current Personal permission. |
| [M07-02 Save or print a private copy](../../openspec/changes/define-mobile-onboarding/specs/mobile-onboarding/spec.md#scenario-m07-02-save-or-print-a-private-copy) | P01.13 | The client must identify the proposed kit as inactive, mask text and QR together and let the owner reveal or hide both. |
| [M07-03 Confirm a usable copy](../../openspec/changes/define-mobile-onboarding/specs/mobile-onboarding/spec.md#scenario-m07-03-confirm-a-usable-copy) | P01.13 | Activation must require an unexpired bound request and current authority. |
| [M07-04 Defer setup](../../openspec/changes/define-mobile-onboarding/specs/mobile-onboarding/spec.md#scenario-m07-04-defer-setup) | P01.12 | The client must explain the risk, offer a return to setup and, after confirmation, continue to 08 without activating a proposal. |
| [M07-05 Check deadlines before submitting proof](../../openspec/changes/define-mobile-onboarding/specs/mobile-onboarding/spec.md#scenario-m07-05-check-deadlines-before-submitting-proof) | P01.13 | openPass must count delivery and time away, refuse the late operation, clear proposed material and offer fresh setup. |
| [M07-06 Lock before activation](../../openspec/changes/define-mobile-onboarding/specs/mobile-onboarding/spec.md#scenario-m07-06-lock-before-activation) | P01.13 | The client must hide both representations and require unlock, a fresh saved-copy acknowledgment and any fresh phone proof before proceeding within the remaining window. |
| [M07-07 Lose the activation reply](../../openspec/changes/define-mobile-onboarding/specs/mobile-onboarding/spec.md#scenario-m07-07-lose-the-activation-reply) | P01.13 | The client must lock Personal, discard the pending confirmation, advise retaining both copies if replacing, and reconcile the active ID after unlock without replaying activation or guessing which copy works. |
| [M07-08 Use the kit during recovery](../../openspec/changes/define-mobile-onboarding/specs/mobile-onboarding/spec.md#scenario-m07-08-use-the-kit-during-recovery) | P01.12, P02.14 | The client must accept either local QR scanning or manual entry, offer typing when camera access is denied and enforce the same active-kit and vault proof for both routes. |
| [M07-09 Handle missing private output](../../openspec/changes/define-mobile-onboarding/specs/mobile-onboarding/spec.md#scenario-m07-09-handle-missing-private-output) · [W2-15](../../openspec/changes/define-mobile-onboarding/design.md#w2-15-supported-files-and-kit-recovery) | P01.12, P01.13 | openPass must offer another eligible private output or defer. |

## FR-008

[P01 · 08 Import your passwords](../../openspec/changes/define-mobile-onboarding/specs/mobile-onboarding/spec.md#requirement-08-import-your-passwords) · Story 1 · SC-001 · [Source routes](../../openspec/changes/define-mobile-onboarding/coverage.md#p01)

| Planned check | Original routes | Expected observation |
| --- | --- | --- |
| [M08-01 Choose a supported source](../../openspec/changes/define-mobile-onboarding/specs/mobile-onboarding/spec.md#scenario-m08-01-choose-a-supported-source) | P01.14 | The client must use the same versioned source list as P36. |
| [M08-02 Inspect locally](../../openspec/changes/define-mobile-onboarding/specs/mobile-onboarding/spec.md#scenario-m08-02-inspect-locally) | P01.14 | The client must check the actual format and supported version locally, reject unsupported or unsafe input with a reason and retry action, and warn that exports may contain readable passwords. |
| [M08-03 Match CSV columns](../../openspec/changes/define-mobile-onboarding/specs/mobile-onboarding/spec.md#scenario-m08-03-match-csv-columns) | P01.14 | The client must suggest editable matches for title, website, username, password and optional notes. |
| [M08-04 Review duplicates and conflicts](../../openspec/changes/define-mobile-onboarding/specs/mobile-onboarding/spec.md#scenario-m08-04-review-duplicates-and-conflicts) | P01.15 | The client must skip exact duplicates and exclude same-account conflicts until resolved. |
| [M08-05 Confirm an exact selection](../../openspec/changes/define-mobile-onboarding/specs/mobile-onboarding/spec.md#scenario-m08-05-confirm-an-exact-selection) | P01.15 | The initial action must read Import 3 logins. |
| [M08-06 Cancel or lose authorization before submission](../../openspec/changes/define-mobile-onboarding/specs/mobile-onboarding/spec.md#scenario-m08-06-cancel-or-lose-authorization-before-submission) | P01.15 | The client must discard the sensitive preview, reject stale confirmations and write nothing. |
| [M08-07 Reconcile an interrupted import](../../openspec/changes/define-mobile-onboarding/specs/mobile-onboarding/spec.md#scenario-m08-07-reconcile-an-interrupted-import) | P01.15 | The client must reconcile the original transaction, account for every parsed record with a reason or next action and retry only eligible unresolved records without duplicating a successful write. |
| [M08-08 Finish the import](../../openspec/changes/define-mobile-onboarding/specs/mobile-onboarding/spec.md#scenario-m08-08-finish-the-import) | P01.16 | The client must show imported and skipped counts, any failures and their remedies, offer Open Personal and remind the owner to verify the result and remove the export safely. |
| [M08-09 Start empty](../../openspec/changes/define-mobile-onboarding/specs/mobile-onboarding/spec.md#scenario-m08-09-start-empty) | P01.14 | The client must skip the file picker, leave vault contents unchanged and offer Add a login and later import from Settings. |
| [M08-10 Check the local format list](../../openspec/changes/define-mobile-onboarding/specs/mobile-onboarding/spec.md#scenario-m08-10-check-the-local-format-list) · [W2-15](../../openspec/changes/define-mobile-onboarding/design.md#w2-15-supported-files-and-kit-recovery) | P01.14, P01.15, P01.16 | openPass must preview the mapping locally, require unambiguous required fields and offer omission of optional notes. |

## FR-009

[P01 · Cross-screen continuity and accessibility](../../openspec/changes/define-mobile-onboarding/specs/mobile-onboarding/spec.md#requirement-cross-screen-continuity-and-accessibility) · Story 1 · SC-001 · [Source routes](../../openspec/changes/define-mobile-onboarding/coverage.md#p01)

| Planned check | Original routes | Expected observation |
| --- | --- | --- |
| [MX-01 Resume after interruption](../../openspec/changes/define-mobile-onboarding/specs/mobile-onboarding/spec.md#scenario-mx-01-resume-after-interruption) | P01.7 | The client must re-establish the correct account, resolve confirmed progress and present a safe next step without recreating a vault, re-enabling a grant, activating a kit or repeating an import. |
| [MX-02 Use accessible controls](../../openspec/changes/define-mobile-onboarding/specs/mobile-onboarding/spec.md#scenario-mx-02-use-accessible-controls) | P01.7 | Focused fields, actions and error messages must remain reachable, labeled and in reading order. |
| [MX-03 Review setup progress](../../openspec/changes/define-mobile-onboarding/specs/mobile-onboarding/spec.md#scenario-mx-03-review-setup-progress) | P01.7, P01.16 | The client must distinguish completed, skipped, unavailable and interrupted steps from confirmed state. |

## FR-010

[P02 · 09 My vaults](../../openspec/changes/define-mobile-onboarding/specs/mobile-vault-directory/spec.md#requirement-09-my-vaults) · Story 2 · SC-002 · [Source routes](../../openspec/changes/define-mobile-onboarding/coverage.md#p02)

| Planned check | Original routes | Expected observation |
| --- | --- | --- |
| [M09-01 Enter or return to the directory](../../openspec/changes/define-mobile-onboarding/specs/mobile-vault-directory/spec.md#scenario-m09-01-enter-or-return-to-the-directory) | P01.17, P02.1 | My vaults must show Personal locked with no item names, counts, passphrase fields or recovery inputs. |
| [M09-02 Check the account phone](../../openspec/changes/define-mobile-onboarding/specs/mobile-vault-directory/spec.md#scenario-m09-02-check-the-account-phone) | P02.3, P02.4 | The same dropdown must show the protection level, registration, verification state and next eligible action. |
| [M09-03 Read the remaining time](../../openspec/changes/define-mobile-onboarding/specs/mobile-vault-directory/spec.md#scenario-m09-03-read-the-remaining-time) | P02.4 | A three-minute ring must drain alongside a readable countdown, with an amber cue in the final 36 seconds. |
| [M09-04 Distinguish lock state from phone eligibility](../../openspec/changes/define-mobile-onboarding/specs/mobile-vault-directory/spec.md#scenario-m09-04-distinguish-lock-state-from-phone-eligibility) | P02.1, P02.5 | Its shield lock must show a closed shackle for locked or a visibly open shackle for unlocked, with a text equivalent and a named action for that vault. |
| [M09-05 Unlock or cancel](../../openspec/changes/define-mobile-onboarding/specs/mobile-vault-directory/spec.md#scenario-m09-05-unlock-or-cancel) | P01.9, P02.5, P02.6 | The row must offer authorized unlock choices and recovery. |
| [M09-06 Lock or enter an open vault](../../openspec/changes/define-mobile-onboarding/specs/mobile-vault-directory/spec.md#scenario-m09-06-lock-or-enter-an-open-vault) | P02.1 | The app must lock immediately, hide sensitive content, clear input and pending unlocks and keep any still-valid device verification. |
| [M09-07 Add Personal once](../../openspec/changes/define-mobile-onboarding/specs/mobile-vault-directory/spec.md#scenario-m09-07-add-personal-once) | P02.7, P02.8 | Confirmed absence must offer the same Personal creation flow as Screen 05, including cancellation without writes. |
| [M09-08 Group entries without granting access](../../openspec/changes/define-mobile-onboarding/specs/mobile-vault-directory/spec.md#scenario-m09-08-group-entries-without-granting-access) | P02.1, P02.8 | It must show at most one Personal and one Family, group companies separately from organizations and hide empty groups. |
| [M09-09 Open account navigation](../../openspec/changes/define-mobile-onboarding/specs/mobile-vault-directory/spec.md#scenario-m09-09-open-account-navigation) | P02.15, P02.16, P02.17 | The anchored menu must show the signed-in name prominently in bold, then Vaults, Offline Mode, Account and Sign out in order, with Help and version in the footer. |
| [M09-10 Retire the view safely](../../openspec/changes/define-mobile-onboarding/specs/mobile-vault-directory/spec.md#scenario-m09-10-retire-the-view-safely) | P02.1, P02.2 | The client must dismiss menus and prompts, clear protected context and retire the affected directory before processing new results. |
| [M09-11 Use touch or assistive navigation](../../openspec/changes/define-mobile-onboarding/specs/mobile-vault-directory/spec.md#scenario-m09-11-use-touch-or-assistive-navigation) | P02.1 | The account shield, status, vault row, lock shortcut and account icon must have distinguishable names, reachable touch targets and logical focus order. |
| [M09-12 Return from settings or help](../../openspec/changes/define-mobile-onboarding/specs/mobile-vault-directory/spec.md#scenario-m09-12-return-from-settings-or-help) | P02.12, P02.17 | The client must show the relevant guidance or controls in the correct scope and return to the invoking screen if still authorized. |

## FR-011

[P03 · 10 Personal vault contents](../../openspec/changes/define-mobile-onboarding/specs/mobile-vault-contents/spec.md#requirement-10-personal-vault-contents) · Story 3 · SC-003 · [Source routes](../../openspec/changes/define-mobile-onboarding/coverage.md#p03)

| Planned check | Original routes | Expected observation |
| --- | --- | --- |
| [M10-01 Enter from My vaults](../../openspec/changes/define-mobile-onboarding/specs/mobile-vault-contents/spec.md#scenario-m10-01-enter-from-my-vaults) | P01.18, P02.9, P02.12, P03.1 | The client must show the selected vault, its open lock, vault settings, the account shield and the account menu. |
| [M10-02 Show Quick access without duplicate rows](../../openspec/changes/define-mobile-onboarding/specs/mobile-vault-contents/spec.md#scenario-m10-02-show-quick-access-without-duplicate-rows) | P01.18, P02.9, P03.1 | The client must show up to three favorite tiles in saved order and up to three recently used items below them, excluding the visible favorite IDs and filling from the next eligible items. |
| [M10-03 Control what counts as recent](../../openspec/changes/define-mobile-onboarding/specs/mobile-vault-contents/spec.md#scenario-m10-03-control-what-counts-as-recent) | P03.1 | The client must move its identity to the newest position, retain only one entry for it and omit it from the recent display while it occupies a favorite tile. |
| [M10-04 Edit favorites](../../openspec/changes/define-mobile-onboarding/specs/mobile-vault-contents/spec.md#scenario-m10-04-edit-favorites) | P03.1 | The editor must show the selected items, keep changes pending until Done and preserve the prior selection on dismissal. |
| [M10-05 Search Personal](../../openspec/changes/define-mobile-onboarding/specs/mobile-vault-contents/spec.md#scenario-m10-05-search-personal) | P03.2 | The client must search the current authorized Personal scope locally and show the matching count. |
| [M10-06 Combine filters and return](../../openspec/changes/define-mobile-onboarding/specs/mobile-vault-contents/spec.md#scenario-m10-06-combine-filters-and-return) | P03.2 | Results must satisfy every active restriction. |
| [M10-07 Select an item or its actions](../../openspec/changes/define-mobile-onboarding/specs/mobile-vault-contents/spec.md#scenario-m10-07-select-an-item-or-its-actions) | P02.10, P03.1, P03.2 | The client must route to the authorized item by its stable identity. |
| [M10-08 Open the two-factor shortcut](../../openspec/changes/define-mobile-onboarding/specs/mobile-vault-contents/spec.md#scenario-m10-08-open-the-two-factor-shortcut) | P03.1 | The client must open the separate codes view for all currently unlocked and authorized vaults, labeling that scope and showing the source vault for each eligible login. |
| [M10-09 Choose a destination for a new item](../../openspec/changes/define-mobile-onboarding/specs/mobile-vault-contents/spec.md#scenario-m10-09-choose-a-destination-for-a-new-item) | P03.1 | The client must name Personal as the destination and offer Login, Payment card and Secure note. |
| [M10-10 Distinguish an empty vault from an error](../../openspec/changes/define-mobile-onboarding/specs/mobile-vault-contents/spec.md#scenario-m10-10-distinguish-an-empty-vault-from-an-error) | P03.1, P03.2 | The client must offer Add an item and Import passwords using the existing 08 route without inventing samples or requiring an import. |
| [M10-11 Lock and retire the view](../../openspec/changes/define-mobile-onboarding/specs/mobile-vault-contents/spec.md#scenario-m10-11-lock-and-retire-the-view) | P03.1, P03.2 | The client must immediately discard the sensitive view, search text, results, counts, pending selections and item dialogs and reject late results. |
| [M10-12 Navigate accessibly and privately](../../openspec/changes/define-mobile-onboarding/specs/mobile-vault-contents/spec.md#scenario-m10-12-navigate-accessibly-and-privately) | P03.1, P03.2 | The client must distinguish the device shield, Personal picker, vault settings, lock, item rows and their separate actions. |
