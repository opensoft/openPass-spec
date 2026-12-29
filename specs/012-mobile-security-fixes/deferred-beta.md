# 012 · Help the owner fix one finding at a time

**openPass · Beta 09 · Design approved by Brett · Delivery deferred · 2026-12-29**

[Joint decisions](../../requirements/mobile-deferred-beta.md#decisions) · [OpenSpec design](../../openspec/changes/define-mobile-security-fixes/design.md#deferred-beta-review) · [Requirements](spec.md) · [Plan](plan.md) · [Acceptance](acceptance.md) · [Tasks](tasks.md) · [Scope](delivery-scope.md)

Use an owner-controlled checklist. Guidance can help find a setting. Only the owner authenticates, submits the site change and approves a separate vault update. Count confirmed outcomes, never the number of screens visited.

**Predecessors** · [005](../005-mobile-vault-items/delivery-baseline.md), [006](../006-mobile-organization-and-search/delivery-baseline.md), [009](../009-mobile-account-controls/delivery-baseline.md), [010](../010-mobile-access-continuity/delivery-baseline.md)

Read the eligible login from 005 and current revision from 006. Use 009 and 010 for lost authority and interruptions. P21.1 can receive a dashboard return and P13.4 can receive service codes. Neither permits a wider action. Leave S08 automation outside these decisions.

**What stays separate.** Some P23 and P24 screens carry a P22 assistance decision as well as their own finding. Follow each row’s visual reference. P25.6 reuses P13.4 for service recovery codes, never the Personal Emergency Kit. P21.1 receives status only for the current authorized scope. Preserve any existing Next behavior independently.

## Screen index

216 deferred combinations · 58 scenarios · 40 source previews. Each review uses fictional inputs. Brett approved the suggested labels and expected outcomes for design and specification only. Every client remains outside delivery for these rows.

| Preview | Suggested label | Rows | Destination |
| --- | --- | ---: | --- |
| [P22.1 · Generate](#screen-p221) | Choose how to change this login | 3 | P22.1 · openPass |
| [P22.2 · Website autofill](#screen-p222) | Your turn on the website | 8 | P22.2 · openPass |
| [P22.3 · Update openPass](#screen-p223) | Update this saved login? | 2 | P22.3 · openPass |
| [P22.4 · Change complete](#screen-p224) | Check the result | 2 | P22.4 · openPass |
| [P22.5 · Site rejection](#screen-p225) | The site did not accept the change | 2 | P22.5 · openPass |
| [P22.6 · Save interrupted](#screen-p226) | Check the interrupted change | 4 | P22.6 · openPass |
| [P22.7 · From dashboard](#screen-p227) | Choose one finding to review | 4 | P21.1 · openPass |
| [P23.1 · Password groups](#screen-p231) | Review matching groups | 4 | P23.1 · openPass |
| [P23.2 · Account checklist](#screen-p232) | Choose an account from this group | 9 | P23.2 · openPass |
| [P23.3 · Change a login](#screen-p233) | Change this login only | 3 | P23.3 · openPass |
| [P23.4 · Save pending](#screen-p234) | Finish this account’s update | 6 | P23.4 · openPass |
| [P23.5 · Next login](#screen-p235) | Choose the next unfinished login | 6 | P23.5 · openPass |
| [P23.6 · Group complete](#screen-p236) | Review this group’s result | 4 | P23.6 · openPass |
| [P23.7 · All done](#screen-p237) | Return to Security | 6 | P23.7 · openPass |
| [P24.1 · Weak passwords](#screen-p241) | Pick a weak login | 4 | P24.1 · openPass |
| [P24.2 · Why it’s weak](#screen-p242) | Why this password needs attention | 8 | P24.2 · openPass |
| [P24.3 · Random password](#screen-p243) | Try a random password | 5 | P24.3 · openPass |
| [P24.4 · Passphrase](#screen-p244) | Try a passphrase | 5 | P24.4 · openPass |
| [P24.5 · Save pending](#screen-p245) | Finish the pending update | 9 | P24.5 · openPass |
| [P24.6 · Progress](#screen-p246) | Review updated and outstanding logins | 7 | P24.6 · openPass |
| [P24.7 · All done](#screen-p247) | Review the final result | 4 | P24.7 · openPass |
| [P24.8 · From dashboard](#screen-p248) | Review weak passwords in Security | 4 | P21.1 · openPass |
| [P25.1 · Missing 2FA](#screen-p251) | Which logins need a second factor? | 4 | P25.1 · openPass |
| [P25.2 · Guided setup](#screen-p252) | Choose an authenticator | 5 | P25.2 · openPass |
| [P25.3 · QR scanner](#screen-p253) | Scan the setup QR on another screen | 3 | P25.3 · openPass |
| [P25.4 · Same phone](#screen-p254) | Enter the setup key on this phone | 3 | P25.4 · openPass |
| [P25.5 · Verify code](#screen-p255) | Verify the first code at the service | 6 | P25.5 · openPass |
| [P25.6 · Recovery codes](#screen-p256) | Protect recovery codes separately | 6 | P13.4 · openPass |
| [P25.7 · External authenticator](#screen-p257) | Set up in another authenticator | 7 | P25.7 · openPass |
| [P25.8 · Progress](#screen-p258) | Review second-factor progress | 8 | P25.8 · openPass |
| [P25.9 · From dashboard](#screen-p259) | Return to Security with factor status | 6 | P21.1 · openPass |
| [P26.1 · Recovery readiness](#screen-p261) | Check recovery readiness | 6 | P26.1 · openPass |
| [P26.2 · Missing codes](#screen-p262) | Choose how to protect this login | 8 | P26.2 · openPass |
| [P26.3 · Save codes](#screen-p263) | Review codes before saving | 9 | P26.3 · openPass |
| [P26.4 · One code left](#screen-p264) | One unused code remains | 5 | P26.4 · openPass |
| [P26.5 · Replace on site](#screen-p265) | Replace codes at the service | 5 | P26.5 · openPass |
| [P26.6 · Review new set](#screen-p266) | Confirm the new set | 7 | P26.6 · openPass |
| [P26.7 · Saved elsewhere](#screen-p267) | Confirm an independent backup | 3 | P26.7 · openPass |
| [P26.8 · Progress](#screen-p268) | Review which accounts are ready | 11 | P26.8 · openPass |
| [P26.9 · Security dashboard](#screen-p269) | Return to the recovery finding | 5 | P21.1 · openPass |

## How to read the checks

The combination ID links to the adopted scenario and its trigger. Apply the stated outcome on this screen only. The task order in each row is rule, view, flow, then feature close. A second criterion indicates an additional check. It adds no scenario. See the [row register](../../requirements/mobile-deferred-beta.csv) for exact source lines and return owners.

**When interrupted.** Require a verified destination, supported client, authorized record and usable result source. If navigation data cannot be isolated, offer only manual navigation. Never collect authentication input for an assistant. Keep item-level results out of locked views and alerts. Return focus to the initiating control or a safe heading. Announce changes once in text, without reading protected values. On lost authority, redact the view and discard stale consent. Check the original operation before any retry.

### Screen P22.1

**Generate** · Suggested label “Choose how to change this login”

Closing the generator abandons an unsubmitted draft and leaves the finding open.

| Combination and visual | Observable result for this screen | Story and checks | Tasks |
| --- | --- | --- | --- |
| [012-US2-P22-13-P22.1](../../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#scenario-p22-13-choose-assisted-navigation) · [View](../../requirements/mobile-design-catalog.md#24a-ai-password-assistant) | Name site, account, vault and intended handoffs. Offer manual navigation alongside an explicit start for just this login. | US2 · SC-002 · [FR-002](../../specs/012-mobile-security-fixes/contracts/interactions.md#fr-002) | T010 · T009 · T013 · T024 |
| [012-US2-P22-20-P22.1](../../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#scenario-p22-20-separate-navigation-from-the-change) · [View](../../requirements/mobile-design-catalog.md#24a-ai-password-assistant) | End menu assistance before generating. Keep password preparation and approval of one exact fill separate. | US2 · SC-002 · [FR-002](../../specs/012-mobile-security-fixes/contracts/interactions.md#fr-002) | T010 · T009 · T013 · T024 |
| [012-US2-P22-21-P22.1](../../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#scenario-p22-21-require-website-acceptance-first) · [View](../../requirements/mobile-design-catalog.md#24a-ai-password-assistant) | A generated value cannot alter the saved login. Wait for trustworthy site acceptance before offering a vault update. | US2 · SC-002 · [FR-002](../../specs/012-mobile-security-fixes/contracts/interactions.md#fr-002) | T010 · T009 · T013 · T024 |

[Screen index](#screen-index)

### Screen P22.2

**Website autofill** · Suggested label “Your turn on the website”

On a changed destination, account or form, stop the handoff and discard the fill permission. Never submit for the owner.

| Combination and visual | Observable result for this screen | Story and checks | Tasks |
| --- | --- | --- | --- |
| [012-US2-P22-14-P22.2](../../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#scenario-p22-14-prefer-a-verified-destination) · [View](../../requirements/mobile-design-catalog.md#24a-ai-password-assistant) | Prefer the checked direct route, then a supported change link, then a reviewed exact route. Revalidate redirects and app associations. | US2 · SC-002 · [FR-002](../../specs/012-mobile-security-fixes/contracts/interactions.md#fr-002) | T010 · T009 · T013 · T024 |
| [012-US2-P22-15-P22.2](../../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#scenario-p22-15-keep-sign-in-with-the-owner) · [View](../../requirements/mobile-design-catalog.md#24a-ai-password-assistant) | Pause assistance before sign-in or switching providers. Resume only after the owner confirms the intended authenticated account. | US2 · SC-002 · [FR-002](../../specs/012-mobile-security-fixes/contracts/interactions.md#fr-002) | T010 · T009 · T013 · T024 |
| [012-US2-P22-16-P22.2](../../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#scenario-p22-16-hand-captcha-to-the-owner) · [View](../../requirements/mobile-design-catalog.md#24a-ai-password-assistant) | Show “Your turn · AI paused” for a human challenge. Leave it on the site with a reachable exit and no captured response. | US2 · SC-002 · [FR-002](../../specs/012-mobile-security-fixes/contracts/interactions.md#fr-002) | T010 · T009 · T013 · T024 |
| [012-US2-P22-17-P22.2](../../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#scenario-p22-17-hand-two-factor-authentication-to-the-owner) · [View](../../requirements/mobile-design-catalog.md#24a-ai-password-assistant) | Keep a second factor, passkey or recovery prompt entirely with the owner and trusted provider. Wait without requesting a code. | US2 · SC-002 · [FR-002](../../specs/012-mobile-security-fixes/contracts/interactions.md#fr-002) | T010 · T009 · T013 · T024 |
| [012-US2-P22-18-P22.2](../../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#scenario-p22-18-limit-menu-assistance) · [View](../../requirements/mobile-design-catalog.md#24a-ai-password-assistant) | Ask permission for redacted menu labels and safe control roles on this site alone. If isolation fails, offer “I’ll navigate”. | US2 · SC-002 · [FR-002](../../specs/012-mobile-security-fixes/contracts/interactions.md#fr-002) | T010 · T009 · T013 · T024 |
| [012-US2-P22-19-P22.2](../../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#scenario-p22-19-review-the-suggested-path) · [View](../../requirements/mobile-design-catalog.md#24a-ai-password-assistant) | Show the suggested menu path before following it. Reject page instructions that request secrets, change site or widen the task. | US2 · SC-002 · [FR-002](../../specs/012-mobile-security-fixes/contracts/interactions.md#fr-002) | T010 · T009 · T013 · T024 |
| [012-US2-P22-20-P22.2](../../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#scenario-p22-20-separate-navigation-from-the-change) · [View](../../requirements/mobile-design-catalog.md#24a-ai-password-assistant) | End assistance at the form. Recheck identity, destination and fields for a one-time owner-approved fill. Leave submission on the site. | US2 · SC-002 · [FR-002](../../specs/012-mobile-security-fixes/contracts/interactions.md#fr-002) | T010 · T009 · T013 · T024 |
| [012-US2-P22-21-P22.2](../../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#scenario-p22-21-require-website-acceptance-first) · [View](../../requirements/mobile-design-catalog.md#24a-ai-password-assistant) | Distinguish rejection, uncertain submission and confirmed acceptance. A finished authentication challenge never establishes a password change. | US2 · SC-002 · [FR-002](../../specs/012-mobile-security-fixes/contracts/interactions.md#fr-002) | T010 · T009 · T013 · T024 |

[Screen index](#screen-index)

### Screen P22.3

**Update openPass** · Suggested label “Update this saved login?”

Cancel preserves the prior revision. A changed record requires an explicit conflict review.

| Combination and visual | Observable result for this screen | Story and checks | Tasks |
| --- | --- | --- | --- |
| [012-US2-P22-21-P22.3](../../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#scenario-p22-21-require-website-acceptance-first) · [View](../../requirements/mobile-design-catalog.md#24a-ai-password-assistant) | Identify the selected vault and login after site acceptance. Require a separate update decision against the reviewed revision. | US2 · SC-002 · [FR-002](../../specs/012-mobile-security-fixes/contracts/interactions.md#fr-002) | T010 · T009 · T013 · T024 |
| [012-US2-P22-23-P22.3](../../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#scenario-p22-23-count-one-confirmed-update) · [View](../../requirements/mobile-design-catalog.md#24a-ai-password-assistant) | Match the original write receipt before reassessment. A second tap or delayed reply cannot produce extra credit. | US2 · SC-002 · [FR-002](../../specs/012-mobile-security-fixes/contracts/interactions.md#fr-002) | T010 · T009 · T013 · T024 |

[Screen index](#screen-index)

### Screen P22.4

**Change complete** · Suggested label “Check the result”

An incomplete result returns to this login’s outstanding step without repeating a completed one.

| Combination and visual | Observable result for this screen | Story and checks | Tasks |
| --- | --- | --- | --- |
| [012-US2-P22-21-P22.4](../../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#scenario-p22-21-require-website-acceptance-first) · [View](../../requirements/mobile-design-catalog.md#24a-ai-password-assistant) | Show the site outcome and the vault outcome separately. If acceptance is unclear, replace completion with a pending check. | US2 · SC-002 · [FR-002](../../specs/012-mobile-security-fixes/contracts/interactions.md#fr-002) | T010 · T009 · T013 · T024 |
| [012-US2-P22-23-P22.4](../../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#scenario-p22-23-count-one-confirmed-update) · [View](../../requirements/mobile-design-catalog.md#24a-ai-password-assistant) | Credit one login only after site acceptance, matching save and successful reassessment. Keep unrelated warnings visible. | US2 · SC-002 · [FR-002](../../specs/012-mobile-security-fixes/contracts/interactions.md#fr-002) | T010 · T009 · T013 · T024 |

[Screen index](#screen-index)

### Screen P22.5

**Site rejection** · Suggested label “The site did not accept the change”

Do not overwrite the existing login. Return to the same service or stop.

| Combination and visual | Observable result for this screen | Story and checks | Tasks |
| --- | --- | --- | --- |
| [012-US2-P22-19-P22.5](../../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#scenario-p22-19-review-the-suggested-path) · [View](../../requirements/mobile-design-catalog.md#24a-ai-password-assistant) | Ignore untrusted redirection or instructions in the error. Reopen only the reviewed password settings route. | US2 · SC-002 · [FR-002](../../specs/012-mobile-security-fixes/contracts/interactions.md#fr-002) | T010 · T009 · T013 · T024 |
| [012-US2-P22-21-P22.5](../../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#scenario-p22-21-require-website-acceptance-first) · [View](../../requirements/mobile-design-catalog.md#24a-ai-password-assistant) | Offer a fresh compatible draft for a confirmed rejection. An ambiguous response goes to status or recovery instead. | US2 · SC-002 · [FR-002](../../specs/012-mobile-security-fixes/contracts/interactions.md#fr-002) | T010 · T009 · T013 · T024 |

[Screen index](#screen-index)

### Screen P22.6

**Save interrupted** · Suggested label “Check the interrupted change”

No automatic website submission or vault replay. Restore only protected pending work after authorization.

| Combination and visual | Observable result for this screen | Story and checks | Tasks |
| --- | --- | --- | --- |
| [012-US2-P22-21-P22.6](../../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#scenario-p22-21-require-website-acceptance-first) · [View](../../requirements/mobile-design-catalog.md#24a-ai-password-assistant) | Ask whether the intended site accepted the change before offering any update or checking a write. | US2 · SC-002 · [FR-002](../../specs/012-mobile-security-fixes/contracts/interactions.md#fr-002) | T010 · T009 · T013 · T024 |
| [012-US2-P22-22-P22.6](../../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#scenario-p22-22-pause-skip-and-resume) · [View](../../requirements/mobile-design-catalog.md#24a-ai-password-assistant) | Distinguish cancellation before submission from possible submission. On resume recheck account, permission, site state and revision. | US2 · SC-002 · [FR-002](../../specs/012-mobile-security-fixes/contracts/interactions.md#fr-002) | T010 · T009 · T013 · T024 |
| [012-US2-P22-23-P22.6](../../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#scenario-p22-23-count-one-confirmed-update) · [View](../../requirements/mobile-design-catalog.md#24a-ai-password-assistant) | Query the original save. A matching receipt allows reassessment only. Block a conflict and withhold credit if still uncertain. | US2 · SC-002 · [FR-002](../../specs/012-mobile-security-fixes/contracts/interactions.md#fr-002) | T010 · T009 · T013 · T024 |
| [012-US2-P22-24-P22.6](../../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#scenario-p22-24-end-access-and-announce-handoffs) · [View](../../requirements/mobile-design-catalog.md#24a-ai-password-assistant) | Announce the interrupted step without a secret. Stop assistance on lost access, then restore focus to the affected login. | US2 · SC-002 · [FR-002](../../specs/012-mobile-security-fixes/contracts/interactions.md#fr-002) | T010 · T009 · T013 · T024 |

[Screen index](#screen-index)

### Screen P22.7

**From dashboard** · Suggested label “Choose one finding to review”

Return to the same dashboard scope without starting a site or clearing a warning.

**Return.** P22.7 → P21.1 · openPass · 012/US1 012/US4 · Beta. Recheck at step 09. The source remains deferred Beta.

| Combination and visual | Observable result for this screen | Story and checks | Tasks |
| --- | --- | --- | --- |
| [012-US2-P22-13-P22.7](../../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#scenario-p22-13-choose-assisted-navigation) · [View](../../requirements/mobile-design-catalog.md#24a-ai-password-assistant) | Launch the selected account only after a fresh decision. Leave the independent manual route available. | US2 · SC-002 · [FR-002](../../specs/012-mobile-security-fixes/contracts/interactions.md#fr-002) | T010 · T009 · T013 · T024 |
| [012-US2-P22-18-P22.7](../../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#scenario-p22-18-limit-menu-assistance) · [View](../../requirements/mobile-design-catalog.md#24a-ai-password-assistant) | The dashboard grants no permission to inspect pages. Ask for limited navigation help only at the verified service. | US2 · SC-002 · [FR-002](../../specs/012-mobile-security-fixes/contracts/interactions.md#fr-002) | T010 · T009 · T013 · T024 |
| [012-US2-P22-22-P22.7](../../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#scenario-p22-22-pause-skip-and-resume) · [View](../../requirements/mobile-design-catalog.md#24a-ai-password-assistant) | Show paused or skipped work without credit. Resuming requires rechecking the same account and original operation. | US2 · SC-002 · [FR-002](../../specs/012-mobile-security-fixes/contracts/interactions.md#fr-002) | T010 · T009 · T013 · T024 |
| [012-US2-P22-24-P22.7](../../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#scenario-p22-24-end-access-and-announce-handoffs) · [View](../../requirements/mobile-design-catalog.md#24a-ai-password-assistant) | Label who controls the next action. Return focus to the finding and suppress details on lock or scope loss. | US2 · SC-002 · [FR-002](../../specs/012-mobile-security-fixes/contracts/interactions.md#fr-002) | T010 · T009 · T013 · T024 |

[Screen index](#screen-index)

### Screen P23.1

**Password groups** · Suggested label “Review matching groups”

Exclude locked and withdrawn records from comparisons. Never display a password to identify a group.

| Combination and visual | Observable result for this screen | Story and checks | Tasks |
| --- | --- | --- | --- |
| [012-US2-P23-10-P23.1](../../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#scenario-p23-10-apply-the-vault-scope) · [View](../../requirements/mobile-design-catalog.md#24-fix-reused-passwords) | Recompute on a vault filter change. Explain the new scope without claiming hidden groups were fixed. | US2 · SC-002 · [FR-003](../../specs/012-mobile-security-fixes/contracts/interactions.md#fr-003) | T011 · T009 · T013 · T024 |
| [012-US2-P23-12-P23.1](../../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#scenario-p23-12-communicate-progress-privately) · [View](../../requirements/mobile-design-catalog.md#24-fix-reused-passwords) | Name each group and affected count in text. Keep service and account details private until authorized. | US2 · SC-002 · [FR-003](../../specs/012-mobile-security-fixes/contracts/interactions.md#fr-003) | T011 · T009 · T013 · T024 |
| [012-US2-P23-01-P23.1](../../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#scenario-p23-01-group-affected-accounts) · [View](../../requirements/mobile-design-catalog.md#24-fix-reused-passwords) | Count distinct matching groups and affected logins separately using exact matches within the unlocked selection. | US2 · SC-002 · [FR-003](../../specs/012-mobile-security-fixes/contracts/interactions.md#fr-003) | T011 · T009 · T013 · T024 |
| [012-US2-P23-04-P23.1](../../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#scenario-p23-04-choose-a-group-and-login) · [View](../../requirements/mobile-design-catalog.md#24-fix-reused-passwords) | Recommend a known exposed login first while allowing a different eligible group or account. | US2 · SC-002 · [FR-003](../../specs/012-mobile-security-fixes/contracts/interactions.md#fr-003) | T011 · T009 · T013 · T024 |

[Screen index](#screen-index)

### Screen P23.2

**Account checklist** · Suggested label “Choose an account from this group”

Returning or skipping leaves the group intact. No action on a sibling account is implied.

| Combination and visual | Observable result for this screen | Story and checks | Tasks |
| --- | --- | --- | --- |
| [012-US2-P23-10-P23.2](../../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#scenario-p23-10-apply-the-vault-scope) · [View](../../requirements/mobile-design-catalog.md#24-fix-reused-passwords) | If access is withdrawn, dismiss that member’s confirmation, discard visible drafts and refresh remaining counts. | US2 · SC-002 · [FR-003](../../specs/012-mobile-security-fixes/contracts/interactions.md#fr-003) | T011 · T009 · T013 · T024 |
| [012-US2-P23-12-P23.2](../../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#scenario-p23-12-communicate-progress-privately) · [View](../../requirements/mobile-design-catalog.md#24-fix-reused-passwords) | Give each row a readable status and named action. Announce only confirmed progress from this review. | US2 · SC-002 · [FR-003](../../specs/012-mobile-security-fixes/contracts/interactions.md#fr-003) | T011 · T009 · T013 · T024 |
| [012-US2-P22-13-P23.2](../../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#scenario-p22-13-choose-assisted-navigation) · [View](../../requirements/mobile-design-catalog.md#24a-ai-password-assistant) | Bind assistance to the chosen login. Confirm its vault, service and account before opening the site. | US2 · SC-002 · [FR-002](../../specs/012-mobile-security-fixes/contracts/interactions.md#fr-002) | T010 · T009 · T013 · T024 |
| [012-US2-P22-18-P23.2](../../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#scenario-p22-18-limit-menu-assistance) · [View](../../requirements/mobile-design-catalog.md#24a-ai-password-assistant) | Do not share the group list. Offer isolated navigation help only for the selected site with separate permission. | US2 · SC-002 · [FR-002](../../specs/012-mobile-security-fixes/contracts/interactions.md#fr-002) | T010 · T009 · T013 · T024 |
| [012-US2-P22-22-P23.2](../../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#scenario-p22-22-pause-skip-and-resume) · [View](../../requirements/mobile-design-catalog.md#24a-ai-password-assistant) | Resume the pending member after checking its latest state. A skip must not open the next site. | US2 · SC-002 · [FR-002](../../specs/012-mobile-security-fixes/contracts/interactions.md#fr-002) | T010 · T009 · T013 · T024 |
| [012-US2-P22-24-P23.2](../../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#scenario-p22-24-end-access-and-announce-handoffs) · [View](../../requirements/mobile-design-catalog.md#24a-ai-password-assistant) | Announce the active handoff and restore focus to the selected account when help ends. | US2 · SC-002 · [FR-002](../../specs/012-mobile-security-fixes/contracts/interactions.md#fr-002) | T010 · T009 · T013 · T024 |
| [012-US2-P23-01-P23.2](../../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#scenario-p23-01-group-affected-accounts) · [View](../../requirements/mobile-design-catalog.md#24-fix-reused-passwords) | Show distinct logins for the same service by account and vault. Keep the group’s actual matching count visible. | US2 · SC-002 · [FR-003](../../specs/012-mobile-security-fixes/contracts/interactions.md#fr-003) | T011 · T009 · T013 · T024 |
| [012-US2-P23-04-P23.2](../../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#scenario-p23-04-choose-a-group-and-login) · [View](../../requirements/mobile-design-catalog.md#24-fix-reused-passwords) | Prioritize exposure without forcing order. Mark pending accounts and allow the owner to choose another member. | US2 · SC-002 · [FR-003](../../specs/012-mobile-security-fixes/contracts/interactions.md#fr-003) | T011 · T009 · T013 · T024 |
| [012-US2-P23-05-P23.2](../../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#scenario-p23-05-cancel-or-reject-one-change) · [View](../../requirements/mobile-design-catalog.md#24-fix-reused-passwords) | On a rejected draft or destination mismatch return to the same checklist without changing any saved credential. | US2 · SC-002 · [FR-003](../../specs/012-mobile-security-fixes/contracts/interactions.md#fr-003) | T011 · T009 · T013 · T024 |

[Screen index](#screen-index)

### Screen P23.3

**Change a login** · Suggested label “Change this login only”

Require a fresh candidate per account. Never copy a replacement to other members.

| Combination and visual | Observable result for this screen | Story and checks | Tasks |
| --- | --- | --- | --- |
| [012-US2-P23-12-P23.3](../../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#scenario-p23-12-communicate-progress-privately) · [View](../../requirements/mobile-design-catalog.md#24-fix-reused-passwords) | Name the active login and current owner action. Return focus to that login without exposing the replacement. | US2 · SC-002 · [FR-003](../../specs/012-mobile-security-fixes/contracts/interactions.md#fr-003) | T011 · T009 · T013 · T024 |
| [012-US2-P23-02-P23.3](../../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#scenario-p23-02-work-through-the-checklist) · [View](../../requirements/mobile-design-catalog.md#24-fix-reused-passwords) | Follow the single-login sequence with a verified website, one deliberate fill, owner submission and a separate vault save. | US2 · SC-002 · [FR-003](../../specs/012-mobile-security-fixes/contracts/interactions.md#fr-003) | T011 · T009 · T013 · T024 |
| [012-US2-P23-05-P23.3](../../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#scenario-p23-05-cancel-or-reject-one-change) · [View](../../requirements/mobile-design-catalog.md#24-fix-reused-passwords) | Refuse a mismatched target. On cancellation or rejection keep the current credential and offer a same-login retry. | US2 · SC-002 · [FR-003](../../specs/012-mobile-security-fixes/contracts/interactions.md#fr-003) | T011 · T009 · T013 · T024 |

[Screen index](#screen-index)

### Screen P23.4

**Save pending** · Suggested label “Finish this account’s update”

Leave the row outstanding until its site, write and reassessment results are known.

| Combination and visual | Observable result for this screen | Story and checks | Tasks |
| --- | --- | --- | --- |
| [012-US2-P23-10-P23.4](../../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#scenario-p23-10-apply-the-vault-scope) · [View](../../requirements/mobile-design-catalog.md#24-fix-reused-passwords) | Remove pending details immediately if the source locks. Ignore replies for that abandoned view. | US2 · SC-002 · [FR-003](../../specs/012-mobile-security-fixes/contracts/interactions.md#fr-003) | T011 · T009 · T013 · T024 |
| [012-US2-P23-12-P23.4](../../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#scenario-p23-12-communicate-progress-privately) · [View](../../requirements/mobile-design-catalog.md#24-fix-reused-passwords) | Announce the pending stage and return focus to the unresolved row. No code or password appears in progress messages. | US2 · SC-002 · [FR-003](../../specs/012-mobile-security-fixes/contracts/interactions.md#fr-003) | T011 · T009 · T013 · T024 |
| [012-US2-P22-21-P23.4](../../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#scenario-p22-21-require-website-acceptance-first) · [View](../../requirements/mobile-design-catalog.md#24a-ai-password-assistant) | Show “Check website” before “Update openPass” if submission is uncertain. Preserve the old saved value. | US2 · SC-002 · [FR-002](../../specs/012-mobile-security-fixes/contracts/interactions.md#fr-002) | T010 · T009 · T013 · T024 |
| [012-US2-P22-22-P23.4](../../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#scenario-p22-22-pause-skip-and-resume) · [View](../../requirements/mobile-design-catalog.md#24a-ai-password-assistant) | Pause all assistance on exit. After acceptance resume the protected update without submitting the site change again. | US2 · SC-002 · [FR-002](../../specs/012-mobile-security-fixes/contracts/interactions.md#fr-002) | T010 · T009 · T013 · T024 |
| [012-US2-P23-06-P23.4](../../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#scenario-p23-06-resume-an-unfinished-change) · [View](../../requirements/mobile-design-catalog.md#24-fix-reused-passwords) | Check login, vault, rights and current revision before resuming a pending save. No progress for an unknown site outcome. | US2 · SC-002 · [FR-003](../../specs/012-mobile-security-fixes/contracts/interactions.md#fr-003) | T011 · T009 · T013 · T024 |
| [012-US2-P23-07-P23.4](../../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#scenario-p23-07-reconcile-one-revision) · [View](../../requirements/mobile-design-catalog.md#24-fix-reused-passwords) | A confirmed missing write may be retried after revalidation. A saved revision needs only reassessment. Stop on conflict. | US2 · SC-002 · [FR-003](../../specs/012-mobile-security-fixes/contracts/interactions.md#fr-003) | T011 · T009 · T013 · T024 |

[Screen index](#screen-index)

### Screen P23.5

**Next login** · Suggested label “Choose the next unfinished login”

Stop here unless the owner chooses another eligible account. Preserve the original review scope.

| Combination and visual | Observable result for this screen | Story and checks | Tasks |
| --- | --- | --- | --- |
| [012-US2-P22-23-P23.5](../../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#scenario-p22-23-count-one-confirmed-update) · [View](../../requirements/mobile-design-catalog.md#24a-ai-password-assistant) | Credit only the login with all three confirmations, even when its change dissolves a two-member match. | US2 · SC-002 · [FR-002](../../specs/012-mobile-security-fixes/contracts/interactions.md#fr-002) | T010 · T009 · T013 · T024 |
| [012-US2-P23-02-P23.5](../../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#scenario-p23-02-work-through-the-checklist) · [View](../../requirements/mobile-design-catalog.md#24-fix-reused-passwords) | Offer a new independent password-change flow with a fresh replacement for the next selected account. | US2 · SC-002 · [FR-003](../../specs/012-mobile-security-fixes/contracts/interactions.md#fr-003) | T011 · T009 · T013 · T024 |
| [012-US2-P23-03-P23.5](../../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#scenario-p23-03-recalculate-remaining-work) · [View](../../requirements/mobile-design-catalog.md#24-fix-reused-passwords) | Keep the last unchanged member individually selectable after a match disappears. | US2 · SC-002 · [FR-003](../../specs/012-mobile-security-fixes/contracts/interactions.md#fr-003) | T011 · T009 · T013 · T024 |
| [012-US2-P23-06-P23.5](../../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#scenario-p23-06-resume-an-unfinished-change) · [View](../../requirements/mobile-design-catalog.md#24-fix-reused-passwords) | Offer Resume on the unresolved login before preparing a competing replacement for it. | US2 · SC-002 · [FR-003](../../specs/012-mobile-security-fixes/contracts/interactions.md#fr-003) | T011 · T009 · T013 · T024 |
| [012-US2-P23-08-P23.5](../../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#scenario-p23-08-count-confirmed-changes) · [View](../../requirements/mobile-design-catalog.md#24-fix-reused-passwords) | Recalculate live matches independently from updated totals. A new or remaining match stays visible. | US2 · SC-002 · [FR-003](../../specs/012-mobile-security-fixes/contracts/interactions.md#fr-003) | T011 · T009 · T013 · T024 |
| [012-US2-P23-09-P23.5](../../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#scenario-p23-09-continue-across-groups) · [View](../../requirements/mobile-design-catalog.md#24-fix-reused-passwords) | Offer the next unfinished group and a return to pending accounts. Never replay a completed fill or write. | US2 · SC-002 · [FR-003](../../specs/012-mobile-security-fixes/contracts/interactions.md#fr-003) | T011 · T009 · T013 · T024 |

[Screen index](#screen-index)

### Screen P23.6

**Group complete** · Suggested label “Review this group’s result”

Keep unresolved members accessible even when the live reuse warning disappears.

| Combination and visual | Observable result for this screen | Story and checks | Tasks |
| --- | --- | --- | --- |
| [012-US2-P23-11-P23.6](../../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#scenario-p23-11-finish-and-return-to-security) · [View](../../requirements/mobile-design-catalog.md#24-fix-reused-passwords) | Use “All updated” only for complete member credit. An incomplete comparison cannot establish zero matches. | US2 · SC-002 · [FR-003](../../specs/012-mobile-security-fixes/contracts/interactions.md#fr-003) | T011 · T009 · T013 · T024 |
| [012-US2-P23-03-P23.6](../../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#scenario-p23-03-recalculate-remaining-work) · [View](../../requirements/mobile-design-catalog.md#24-fix-reused-passwords) | Distinguish “No longer matching” from “Updated”. Name unchanged members in the private review. | US2 · SC-002 · [FR-003](../../specs/012-mobile-security-fixes/contracts/interactions.md#fr-003) | T011 · T009 · T013 · T024 |
| [012-US2-P23-08-P23.6](../../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#scenario-p23-08-count-confirmed-changes) · [View](../../requirements/mobile-design-catalog.md#24-fix-reused-passwords) | Deduplicate confirmed login changes across group and overall totals. Recompare all currently permitted members. | US2 · SC-002 · [FR-003](../../specs/012-mobile-security-fixes/contracts/interactions.md#fr-003) | T011 · T009 · T013 · T024 |
| [012-US2-P23-09-P23.6](../../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#scenario-p23-09-continue-across-groups) · [View](../../requirements/mobile-design-catalog.md#24-fix-reused-passwords) | List pending, unchanged and finished members before offering a different group. | US2 · SC-002 · [FR-003](../../specs/012-mobile-security-fixes/contracts/interactions.md#fr-003) | T011 · T009 · T013 · T024 |

[Screen index](#screen-index)

### Screen P23.7

**All done** · Suggested label “Return to Security”

Retain unrelated findings and report incomplete comparison coverage explicitly.

| Combination and visual | Observable result for this screen | Story and checks | Tasks |
| --- | --- | --- | --- |
| [012-US2-P23-11-P23.7](../../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#scenario-p23-11-finish-and-return-to-security) · [View](../../requirements/mobile-design-catalog.md#24-fix-reused-passwords) | Distinguish “All logins updated” from “No matching passwords”. Each needs its own complete check. | US2 · SC-002 · [FR-003](../../specs/012-mobile-security-fixes/contracts/interactions.md#fr-003) | T011 · T009 · T013 · T024 |
| [012-US2-P23-12-P23.7](../../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#scenario-p23-12-communicate-progress-privately) · [View](../../requirements/mobile-design-catalog.md#24-fix-reused-passwords) | Announce a text summary of progress and restore focus to Reused passwords without sensitive detail. | US2 · SC-002 · [FR-003](../../specs/012-mobile-security-fixes/contracts/interactions.md#fr-003) | T011 · T009 · T013 · T024 |
| [012-US2-P22-23-P23.7](../../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#scenario-p22-23-count-one-confirmed-update) · [View](../../requirements/mobile-design-catalog.md#24a-ai-password-assistant) | In the four-login sample, changing only Dropbox earns one update. Amazon remains unchanged even if that match ends. | US2 · SC-002 · [FR-002](../../specs/012-mobile-security-fixes/contracts/interactions.md#fr-002) | T010 · T009 · T013 · T024 |
| [012-US2-P23-03-P23.7](../../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#scenario-p23-03-recalculate-remaining-work) · [View](../../requirements/mobile-design-catalog.md#24-fix-reused-passwords) | Preserve the original checklist alongside the live two-login, one-group result in that example. | US2 · SC-002 · [FR-003](../../specs/012-mobile-security-fixes/contracts/interactions.md#fr-003) | T011 · T009 · T013 · T024 |
| [012-US2-P23-08-P23.7](../../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#scenario-p23-08-count-confirmed-changes) · [View](../../requirements/mobile-design-catalog.md#24-fix-reused-passwords) | Count each qualifying change once. A remaining match reopens the finding without inventing another write. | US2 · SC-002 · [FR-003](../../specs/012-mobile-security-fixes/contracts/interactions.md#fr-003) | T011 · T009 · T013 · T024 |
| [012-US2-P23-09-P23.7](../../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#scenario-p23-09-continue-across-groups) · [View](../../requirements/mobile-design-catalog.md#24-fix-reused-passwords) | Restore the selected scope and unfinished members when reopening the checklist. | US2 · SC-002 · [FR-003](../../specs/012-mobile-security-fixes/contracts/interactions.md#fr-003) | T011 · T009 · T013 · T024 |

[Screen index](#screen-index)

### Screen P24.1

**Weak passwords** · Suggested label “Pick a weak login”

Restrict counts and account labels to authorized vaults. Filtering is never completion.

| Combination and visual | Observable result for this screen | Story and checks | Tasks |
| --- | --- | --- | --- |
| [012-US2-P24-10-P24.1](../../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#scenario-p24-10-protect-the-change-across-interruptions) · [View](../../requirements/mobile-design-catalog.md#25-fix-weak-passwords) | Hide rows on lock or permission loss. A stale callback cannot reopen the private list. | US2 · SC-002 · [FR-004](../../specs/012-mobile-security-fixes/contracts/interactions.md#fr-004) | T012 · T009 · T013 · T024 |
| [012-US2-P24-01-P24.1](../../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#scenario-p24-01-choose-a-stronger-replacement) · [View](../../requirements/mobile-design-catalog.md#25-fix-weak-passwords) | Identify the kind of weakness without reproducing the saved value. Offer random and passphrase options for this site. | US2 · SC-002 · [FR-004](../../specs/012-mobile-security-fixes/contracts/interactions.md#fr-004) | T012 · T009 · T013 · T024 |
| [012-US2-P24-02-P24.1](../../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#scenario-p24-02-keep-pending-work-visible) · [View](../../requirements/mobile-design-catalog.md#25-fix-weak-passwords) | Keep rejection, deferral and pending storage visible beside the affected login. | US2 · SC-002 · [FR-004](../../specs/012-mobile-security-fixes/contracts/interactions.md#fr-004) | T012 · T009 · T013 · T024 |
| [012-US2-P24-09-P24.1](../../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#scenario-p24-09-track-the-selected-review) · [View](../../requirements/mobile-design-catalog.md#25-fix-weak-passwords) | Show distinct login counts and the current scope. Include pending and deferred work in the outstanding total. | US2 · SC-002 · [FR-004](../../specs/012-mobile-security-fixes/contracts/interactions.md#fr-004) | T012 · T009 · T013 · T024 |

[Screen index](#screen-index)

### Screen P24.2

**Why it’s weak** · Suggested label “Why this password needs attention”

Allow the owner to go back without revealing the password or initiating an assisted change.

| Combination and visual | Observable result for this screen | Story and checks | Tasks |
| --- | --- | --- | --- |
| [012-US2-P24-10-P24.2](../../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#scenario-p24-10-protect-the-change-across-interruptions) · [View](../../requirements/mobile-design-catalog.md#25-fix-weak-passwords) | Conceal the explanation and invalidate the outstanding decision when authorization ends. | US2 · SC-002 · [FR-004](../../specs/012-mobile-security-fixes/contracts/interactions.md#fr-004) | T012 · T009 · T013 · T024 |
| [012-US2-P22-13-P24.2](../../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#scenario-p22-13-choose-assisted-navigation) · [View](../../requirements/mobile-design-catalog.md#24a-ai-password-assistant) | Confirm the selected service and login before offering assistance or manual navigation. | US2 · SC-002 · [FR-002](../../specs/012-mobile-security-fixes/contracts/interactions.md#fr-002) | T010 · T009 · T013 · T024 |
| [012-US2-P22-18-P24.2](../../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#scenario-p22-18-limit-menu-assistance) · [View](../../requirements/mobile-design-catalog.md#24a-ai-password-assistant) | Ask separately for permitted menu labels. Keep personal identifiers, field values and the finding itself outside the assistant. | US2 · SC-002 · [FR-002](../../specs/012-mobile-security-fixes/contracts/interactions.md#fr-002) | T010 · T009 · T013 · T024 |
| [012-US2-P22-24-P24.2](../../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#scenario-p22-24-end-access-and-announce-handoffs) · [View](../../requirements/mobile-design-catalog.md#24a-ai-password-assistant) | Explain when navigation assistance stops. Keep Cancel reachable and restore focus on return. | US2 · SC-002 · [FR-002](../../specs/012-mobile-security-fixes/contracts/interactions.md#fr-002) | T010 · T009 · T013 · T024 |
| [012-US2-P24-01-P24.2](../../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#scenario-p24-01-choose-a-stronger-replacement) · [View](../../requirements/mobile-design-catalog.md#25-fix-weak-passwords) | Match each reason to a compatible replacement option. Explain incompatible site constraints before continuing. | US2 · SC-002 · [FR-004](../../specs/012-mobile-security-fixes/contracts/interactions.md#fr-004) | T012 · T009 · T013 · T024 |
| [012-US2-P24-02-P24.2](../../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#scenario-p24-02-keep-pending-work-visible) · [View](../../requirements/mobile-design-catalog.md#25-fix-weak-passwords) | A cancelled or rejected attempt leaves the reason actionable. Show an interrupted save as pending. | US2 · SC-002 · [FR-004](../../specs/012-mobile-security-fixes/contracts/interactions.md#fr-004) | T012 · T009 · T013 · T024 |
| [012-US2-P24-04-P24.2](../../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#scenario-p24-04-explain-a-finding-privately) · [View](../../requirements/mobile-design-catalog.md#25-fix-weak-passwords) | Show service, account and source vault. Describe length, repetition or predictable patterns without quoting the secret. | US2 · SC-002 · [FR-004](../../specs/012-mobile-security-fixes/contracts/interactions.md#fr-004) | T012 · T009 · T013 · T024 |
| [012-US2-P24-09-P24.2](../../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#scenario-p24-09-track-the-selected-review) · [View](../../requirements/mobile-design-catalog.md#25-fix-weak-passwords) | Deferring this login changes its review state only. Retain it in the outstanding count. | US2 · SC-002 · [FR-004](../../specs/012-mobile-security-fixes/contracts/interactions.md#fr-004) | T012 · T009 · T013 · T024 |

[Screen index](#screen-index)

### Screen P24.3

**Random password** · Suggested label “Try a random password”

An incompatible draft cannot be filled. Changing controls never updates the site or saved login.

| Combination and visual | Observable result for this screen | Story and checks | Tasks |
| --- | --- | --- | --- |
| [012-US2-P24-10-P24.3](../../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#scenario-p24-10-protect-the-change-across-interruptions) · [View](../../requirements/mobile-design-catalog.md#25-fix-weak-passwords) | Cancel unused approval on exit. Conceal the draft on lock and reject any late fill confirmation. | US2 · SC-002 · [FR-004](../../specs/012-mobile-security-fixes/contracts/interactions.md#fr-004) | T012 · T009 · T013 · T024 |
| [012-US2-P24-01-P24.3](../../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#scenario-p24-01-choose-a-stronger-replacement) · [View](../../requirements/mobile-design-catalog.md#25-fix-weak-passwords) | Compare random and passphrase compatibility with the selected site’s requirements. | US2 · SC-002 · [FR-004](../../specs/012-mobile-security-fixes/contracts/interactions.md#fr-004) | T012 · T009 · T013 · T024 |
| [012-US2-P24-02-P24.3](../../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#scenario-p24-02-keep-pending-work-visible) · [View](../../requirements/mobile-design-catalog.md#25-fix-weak-passwords) | Keep the finding open while generating, even when the candidate meets the displayed checks. | US2 · SC-002 · [FR-004](../../specs/012-mobile-security-fixes/contracts/interactions.md#fr-004) | T012 · T009 · T013 · T024 |
| [012-US2-P24-05-P24.3](../../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#scenario-p24-05-compare-compatible-drafts) · [View](../../requirements/mobile-design-catalog.md#25-fix-weak-passwords) | Start at 20 characters with all four groups enabled and look-alikes excluded. Honor stricter requirements. | US2 · SC-002 · [FR-004](../../specs/012-mobile-security-fixes/contracts/interactions.md#fr-004) | T012 · T009 · T013 · T024 |
| [012-US2-P24-06-P24.3](../../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#scenario-p24-06-change-the-intended-website-first) · [View](../../requirements/mobile-design-catalog.md#25-fix-weak-passwords) | Bind the candidate to this login. Require a separate exact-target fill and leave site submission to the owner. | US2 · SC-002 · [FR-004](../../specs/012-mobile-security-fixes/contracts/interactions.md#fr-004) | T012 · T009 · T013 · T024 |

[Screen index](#screen-index)

### Screen P24.4

**Passphrase** · Suggested label “Try a passphrase”

If the service rejects the format, explain the constraint and offer a compatible alternative.

| Combination and visual | Observable result for this screen | Story and checks | Tasks |
| --- | --- | --- | --- |
| [012-US2-P24-10-P24.4](../../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#scenario-p24-10-protect-the-change-across-interruptions) · [View](../../requirements/mobile-design-catalog.md#25-fix-weak-passwords) | Revoke unused fill consent on interruption. Do not expose the phrase in notifications or the return view. | US2 · SC-002 · [FR-004](../../specs/012-mobile-security-fixes/contracts/interactions.md#fr-004) | T012 · T009 · T013 · T024 |
| [012-US2-P24-01-P24.4](../../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#scenario-p24-01-choose-a-stronger-replacement) · [View](../../requirements/mobile-design-catalog.md#25-fix-weak-passwords) | Compare both generators without showing the current secret. Explain why the chosen format may help. | US2 · SC-002 · [FR-004](../../specs/012-mobile-security-fixes/contracts/interactions.md#fr-004) | T012 · T009 · T013 · T024 |
| [012-US2-P24-02-P24.4](../../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#scenario-p24-02-keep-pending-work-visible) · [View](../../requirements/mobile-design-catalog.md#25-fix-weak-passwords) | Switching generators or discarding a phrase leaves the finding outstanding. | US2 · SC-002 · [FR-004](../../specs/012-mobile-security-fixes/contracts/interactions.md#fr-004) | T012 · T009 · T013 · T024 |
| [012-US2-P24-05-P24.4](../../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#scenario-p24-05-compare-compatible-drafts) · [View](../../requirements/mobile-design-catalog.md#25-fix-weak-passwords) | Start with four words, hyphens, capitalization and two trailing digits. Check length and character limits before use. | US2 · SC-002 · [FR-004](../../specs/012-mobile-security-fixes/contracts/interactions.md#fr-004) | T012 · T009 · T013 · T024 |
| [012-US2-P24-06-P24.4](../../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#scenario-p24-06-change-the-intended-website-first) · [View](../../requirements/mobile-design-catalog.md#25-fix-weak-passwords) | Verify the saved site and intended account again. The owner handles sign-in, challenges and submission. | US2 · SC-002 · [FR-004](../../specs/012-mobile-security-fixes/contracts/interactions.md#fr-004) | T012 · T009 · T013 · T024 |

[Screen index](#screen-index)

### Screen P24.5

**Save pending** · Suggested label “Finish the pending update”

Resume only the original login and revision. Do not silently replace the candidate or repeat the website action.

| Combination and visual | Observable result for this screen | Story and checks | Tasks |
| --- | --- | --- | --- |
| [012-US2-P24-10-P24.5](../../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#scenario-p24-10-protect-the-change-across-interruptions) · [View](../../requirements/mobile-design-catalog.md#25-fix-weak-passwords) | Clear sensitive presentation on lock and retain only authorized protected work. | US2 · SC-002 · [FR-004](../../specs/012-mobile-security-fixes/contracts/interactions.md#fr-004) | T012 · T009 · T013 · T024 |
| [012-US2-P24-11-P24.5](../../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#scenario-p24-11-retire-an-expired-replacement) · [View](../../requirements/mobile-design-catalog.md#25-fix-weak-passwords) | On expiry, lost authority or unreliable time retire the candidate. Reconcile an existing save or offer account-specific recovery. | US2 · SC-002 · [FR-004](../../specs/012-mobile-security-fixes/contracts/interactions.md#fr-004) | T012 · T009 · T013 · T024 |
| [012-US2-P22-21-P24.5](../../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#scenario-p22-21-require-website-acceptance-first) · [View](../../requirements/mobile-design-catalog.md#24a-ai-password-assistant) | Establish website acceptance before enabling the separate protected vault update. | US2 · SC-002 · [FR-002](../../specs/012-mobile-security-fixes/contracts/interactions.md#fr-002) | T010 · T009 · T013 · T024 |
| [012-US2-P22-22-P24.5](../../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#scenario-p22-22-pause-skip-and-resume) · [View](../../requirements/mobile-design-catalog.md#24a-ai-password-assistant) | Stop assistance on pause. Recheck authority and site state before resuming a possible submission. | US2 · SC-002 · [FR-002](../../specs/012-mobile-security-fixes/contracts/interactions.md#fr-002) | T010 · T009 · T013 · T024 |
| [012-US2-P24-02-P24.5](../../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#scenario-p24-02-keep-pending-work-visible) · [View](../../requirements/mobile-design-catalog.md#25-fix-weak-passwords) | Distinguish rejection at the site from an accepted change awaiting storage. Neither earns completion. | US2 · SC-002 · [FR-004](../../specs/012-mobile-security-fixes/contracts/interactions.md#fr-004) | T012 · T009 · T013 · T024 |
| [012-US2-P24-03-P24.5](../../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#scenario-p24-03-confirm-progress) · [View](../../requirements/mobile-design-catalog.md#25-fix-weak-passwords) | On a confirmed save reassess just its revision and leave still-weak results visible. | US2 · SC-002 · [FR-004](../../specs/012-mobile-security-fixes/contracts/interactions.md#fr-004) | T012 · T009 · T013 · T024 |
| [012-US2-P24-06-P24.5](../../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#scenario-p24-06-change-the-intended-website-first) · [View](../../requirements/mobile-design-catalog.md#25-fix-weak-passwords) | Verify the reviewed account, destination and form. A submitted fill without reliable acceptance cannot be saved as success. | US2 · SC-002 · [FR-004](../../specs/012-mobile-security-fixes/contracts/interactions.md#fr-004) | T012 · T009 · T013 · T024 |
| [012-US2-P24-07-P24.5](../../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#scenario-p24-07-resume-a-pending-saved-update) · [View](../../requirements/mobile-design-catalog.md#25-fix-weak-passwords) | Check the original receipt before retrying. Resolve newer edits explicitly or offer recovery if the candidate is unavailable. | US2 · SC-002 · [FR-004](../../specs/012-mobile-security-fixes/contracts/interactions.md#fr-004) | T012 · T009 · T013 · T024 |
| [012-US2-P24-08-P24.5](../../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#scenario-p24-08-reassess-the-saved-revision) · [View](../../requirements/mobile-design-catalog.md#25-fix-weak-passwords) | Retry only reassessment when storage succeeded. Preserve pending status while the check is unavailable. | US2 · SC-002 · [FR-004](../../specs/012-mobile-security-fixes/contracts/interactions.md#fr-004) | T012 · T009 · T013 · T024 |

[Screen index](#screen-index)

### Screen P24.6

**Progress** · Suggested label “Review updated and outstanding logins”

A smaller list or completed website step cannot increase the confirmed count.

| Combination and visual | Observable result for this screen | Story and checks | Tasks |
| --- | --- | --- | --- |
| [012-US2-P24-10-P24.6](../../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#scenario-p24-10-protect-the-change-across-interruptions) · [View](../../requirements/mobile-design-catalog.md#25-fix-weak-passwords) | Clear protected counts after access loss. Rebuild from authorized records after return. | US2 · SC-002 · [FR-004](../../specs/012-mobile-security-fixes/contracts/interactions.md#fr-004) | T012 · T009 · T013 · T024 |
| [012-US2-P24-11-P24.6](../../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#scenario-p24-11-retire-an-expired-replacement) · [View](../../requirements/mobile-design-catalog.md#25-fix-weak-passwords) | Do not advance progress for an expired draft. Show a safe recovery path for unresolved site state. | US2 · SC-002 · [FR-004](../../specs/012-mobile-security-fixes/contracts/interactions.md#fr-004) | T012 · T009 · T013 · T024 |
| [012-US2-P22-23-P24.6](../../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#scenario-p22-23-count-one-confirmed-update) · [View](../../requirements/mobile-design-catalog.md#24a-ai-password-assistant) | Require the three matching outcomes and deduplicate the login before changing progress. | US2 · SC-002 · [FR-002](../../specs/012-mobile-security-fixes/contracts/interactions.md#fr-002) | T010 · T009 · T013 · T024 |
| [012-US2-P24-02-P24.6](../../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#scenario-p24-02-keep-pending-work-visible) · [View](../../requirements/mobile-design-catalog.md#25-fix-weak-passwords) | Show a rejected candidate separately from an update waiting for confirmation. | US2 · SC-002 · [FR-004](../../specs/012-mobile-security-fixes/contracts/interactions.md#fr-004) | T012 · T009 · T013 · T024 |
| [012-US2-P24-03-P24.6](../../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#scenario-p24-03-confirm-progress) · [View](../../requirements/mobile-design-catalog.md#25-fix-weak-passwords) | Reflect only the confirmed and reassessed revision. Retain failed checks in the remaining count. | US2 · SC-002 · [FR-004](../../specs/012-mobile-security-fixes/contracts/interactions.md#fr-004) | T012 · T009 · T013 · T024 |
| [012-US2-P24-08-P24.6](../../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#scenario-p24-08-reassess-the-saved-revision) · [View](../../requirements/mobile-design-catalog.md#25-fix-weak-passwords) | A still-weak saved replacement stays actionable. Do not mark it fixed or repeat the successful write. | US2 · SC-002 · [FR-004](../../specs/012-mobile-security-fixes/contracts/interactions.md#fr-004) | T012 · T009 · T013 · T024 |
| [012-US2-P24-09-P24.6](../../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#scenario-p24-09-track-the-selected-review) · [View](../../requirements/mobile-design-catalog.md#25-fix-weak-passwords) | Keep dashboard, list and selected-scope totals aligned after a filter change. | US2 · SC-002 · [FR-004](../../specs/012-mobile-security-fixes/contracts/interactions.md#fr-004) | T012 · T009 · T013 · T024 |

[Screen index](#screen-index)

### Screen P24.7

**All done** · Suggested label “Review the final result”

Keep a route back to incomplete items whenever a save or check is outstanding.

| Combination and visual | Observable result for this screen | Story and checks | Tasks |
| --- | --- | --- | --- |
| [012-US2-P22-23-P24.7](../../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#scenario-p22-23-count-one-confirmed-update) · [View](../../requirements/mobile-design-catalog.md#24a-ai-password-assistant) | Show one credit per qualifying login even when its change also ends reuse for a different account. | US2 · SC-002 · [FR-002](../../specs/012-mobile-security-fixes/contracts/interactions.md#fr-002) | T010 · T009 · T013 · T024 |
| [012-US2-P24-03-P24.7](../../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#scenario-p24-03-confirm-progress) · [View](../../requirements/mobile-design-catalog.md#25-fix-weak-passwords) | Report updated and remaining counts. A weak replacement cannot produce an all-clear. | US2 · SC-002 · [FR-004](../../specs/012-mobile-security-fixes/contracts/interactions.md#fr-004) | T012 · T009 · T013 · T024 |
| [012-US2-P24-08-P24.7](../../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#scenario-p24-08-reassess-the-saved-revision) · [View](../../requirements/mobile-design-catalog.md#25-fix-weak-passwords) | Require a passing check of the exact saved revision before closing its weakness warning. | US2 · SC-002 · [FR-004](../../specs/012-mobile-security-fixes/contracts/interactions.md#fr-004) | T012 · T009 · T013 · T024 |
| [012-US2-P24-09-P24.7](../../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#scenario-p24-09-track-the-selected-review) · [View](../../requirements/mobile-design-catalog.md#25-fix-weak-passwords) | Name the vault filter and retain deferred work. A narrower filter cannot close the larger review. | US2 · SC-002 · [FR-004](../../specs/012-mobile-security-fixes/contracts/interactions.md#fr-004) | T012 · T009 · T013 · T024 |

[Screen index](#screen-index)

### Screen P24.8

**From dashboard** · Suggested label “Review weak passwords in Security”

Refresh this category independently of unrelated dashboard findings.

**Return.** P24.8 → P21.1 · openPass · 012/US1 012/US4 · Beta. Recheck at step 09. The source remains deferred Beta.

| Combination and visual | Observable result for this screen | Story and checks | Tasks |
| --- | --- | --- | --- |
| [012-US2-P24-01-P24.8](../../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#scenario-p24-01-choose-a-stronger-replacement) · [View](../../requirements/mobile-design-catalog.md#25-fix-weak-passwords) | Enter the selected login’s private explanation before offering a compatible generator. | US2 · SC-002 · [FR-004](../../specs/012-mobile-security-fixes/contracts/interactions.md#fr-004) | T012 · T009 · T013 · T024 |
| [012-US2-P24-03-P24.8](../../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#scenario-p24-03-confirm-progress) · [View](../../requirements/mobile-design-catalog.md#25-fix-weak-passwords) | Return the reassessed login’s current result without clearing other affected rows. | US2 · SC-002 · [FR-004](../../specs/012-mobile-security-fixes/contracts/interactions.md#fr-004) | T012 · T009 · T013 · T024 |
| [012-US2-P24-08-P24.8](../../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#scenario-p24-08-reassess-the-saved-revision) · [View](../../requirements/mobile-design-catalog.md#25-fix-weak-passwords) | Preserve a failed reassessment as pending with a check-only retry. | US2 · SC-002 · [FR-004](../../specs/012-mobile-security-fixes/contracts/interactions.md#fr-004) | T012 · T009 · T013 · T024 |
| [012-US2-P24-09-P24.8](../../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#scenario-p24-09-track-the-selected-review) · [View](../../requirements/mobile-design-catalog.md#25-fix-weak-passwords) | Recompute authorized scope and distinct totals on return. A hidden login earns no credit. | US2 · SC-002 · [FR-004](../../specs/012-mobile-security-fixes/contracts/interactions.md#fr-004) | T012 · T009 · T013 · T024 |

[Screen index](#screen-index)

### Screen P25.1

**Missing 2FA** · Suggested label “Which logins need a second factor?”

Treat unknown support and a confirmed missing method separately. No credentials on a locked list.

| Combination and visual | Observable result for this screen | Story and checks | Tasks |
| --- | --- | --- | --- |
| [012-US3-P25-01-P25.1](../../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#scenario-p25-01-choose-setup) · [View](../../requirements/mobile-design-catalog.md#26-fix-missing-2fa) | Offer guided steps for sites with confirmed support. Route unknowns to a site check instead of enrollment. | US3 · SC-003 · [FR-005](../../specs/012-mobile-security-fixes/contracts/interactions.md#fr-005) | T015 · T016 · T018 · T024 |
| [012-US3-P25-03-P25.1](../../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#scenario-p25-03-use-an-external-authenticator) · [View](../../requirements/mobile-design-catalog.md#26-fix-missing-2fa) | Identify previously reported external protection separately. Absence of a stored seed is not evidence of a gap. | US3 · SC-003 · [FR-005](../../specs/012-mobile-security-fixes/contracts/interactions.md#fr-005) | T015 · T016 · T018 · T024 |
| [012-US3-P25-04-P25.1](../../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#scenario-p25-04-count-only-confirmed-gaps) · [View](../../requirements/mobile-design-catalog.md#26-fix-missing-2fa) | Count each authorized login with known support and confirmed Off once. Show unknown and unsupported outside the count. | US3 · SC-003 · [FR-005](../../specs/012-mobile-security-fixes/contracts/interactions.md#fr-005) | T015 · T016 · T018 · T024 |
| [012-US3-P25-05-P25.1](../../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#scenario-p25-05-guide-setup-for-one-account) · [View](../../requirements/mobile-design-catalog.md#26-fix-missing-2fa) | Carry the selected service, account and vault into method choice. Avoid wallet or camera prerequisites for opening instructions. | US3 · SC-003 · [FR-005](../../specs/012-mobile-security-fixes/contracts/interactions.md#fr-005) | T015 · T016 · T018 · T024 |

[Screen index](#screen-index)

### Screen P25.2

**Guided setup** · Suggested label “Choose an authenticator”

Leave setup unfinished if the owner exits. Do not start scanning or read the clipboard during selection.

| Combination and visual | Observable result for this screen | Story and checks | Tasks |
| --- | --- | --- | --- |
| [012-US3-P25-01-P25.2](../../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#scenario-p25-01-choose-setup) · [View](../../requirements/mobile-design-catalog.md#26-fix-missing-2fa) | Explain scanning another display, entering a setup key on this phone, and the camera-denied route. | US3 · SC-003 · [FR-005](../../specs/012-mobile-security-fixes/contracts/interactions.md#fr-005) | T015 · T016 · T018 · T024 |
| [012-US3-P25-03-P25.2](../../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#scenario-p25-03-use-an-external-authenticator) · [View](../../requirements/mobile-design-catalog.md#26-fix-missing-2fa) | Offer another authenticator without asking for any seed or external app credential. | US3 · SC-003 · [FR-005](../../specs/012-mobile-security-fixes/contracts/interactions.md#fr-005) | T015 · T016 · T018 · T024 |
| [012-US3-P25-05-P25.2](../../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#scenario-p25-05-guide-setup-for-one-account) · [View](../../requirements/mobile-design-catalog.md#26-fix-missing-2fa) | Explain co-storage with the password versus keeping the second factor separate. Offer the verified site or manual instructions. | US3 · SC-003 · [FR-005](../../specs/012-mobile-security-fixes/contracts/interactions.md#fr-005) | T015 · T016 · T018 · T024 |
| [012-US3-P25-06-P25.2](../../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#scenario-p25-06-pair-with-a-scan-or-a-setup-key) · [View](../../requirements/mobile-design-catalog.md#26-fix-missing-2fa) | Request camera permission only after Scan. Keep the masked setup-key alternative visible. | US3 · SC-003 · [FR-005](../../specs/012-mobile-security-fixes/contracts/interactions.md#fr-005) | T015 · T016 · T018 · T024 |
| [012-US3-P25-09-P25.2](../../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#scenario-p25-09-keep-an-external-method-separate) · [View](../../requirements/mobile-design-catalog.md#26-fix-missing-2fa) | Send the owner to their chosen app and service. Return only for an explicit status report. | US3 · SC-003 · [FR-005](../../specs/012-mobile-security-fixes/contracts/interactions.md#fr-005) | T015 · T016 · T018 · T024 |

[Screen index](#screen-index)

### Screen P25.3

**QR scanner** · Suggested label “Scan the setup QR on another screen”

Stop capture on exit, completion or denial. Preserve no frames and never open a scanned URL.

| Combination and visual | Observable result for this screen | Story and checks | Tasks |
| --- | --- | --- | --- |
| [012-US3-P25-01-P25.3](../../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#scenario-p25-01-choose-setup) · [View](../../requirements/mobile-design-catalog.md#26-fix-missing-2fa) | Offer masked manual entry immediately if camera access is declined. Keep the current account selected. | US3 · SC-003 · [FR-005](../../specs/012-mobile-security-fixes/contracts/interactions.md#fr-005) | T015 · T016 · T018 · T024 |
| [012-US3-P25-05-P25.3](../../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#scenario-p25-05-guide-setup-for-one-account) · [View](../../requirements/mobile-design-catalog.md#26-fix-missing-2fa) | Keep the intended service, account and vault identified before scanning so a wrong pairing can be recognized. | US3 · SC-003 · [FR-005](../../specs/012-mobile-security-fixes/contracts/interactions.md#fr-005) | T015 · T016 · T018 · T024 |
| [012-US3-P25-06-P25.3](../../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#scenario-p25-06-pair-with-a-scan-or-a-setup-key) · [View](../../requirements/mobile-design-catalog.md#26-fix-missing-2fa) | Validate the format locally. Reject mismatched accounts and show issuer and code profile for review before any generation. | US3 · SC-003 · [FR-005](../../specs/012-mobile-security-fixes/contracts/interactions.md#fr-005) | T015 · T016 · T018 · T024 |

[Screen index](#screen-index)

### Screen P25.4

**Same phone** · Suggested label “Enter the setup key on this phone”

Never request a screenshot. Clear the draft when abandoned.

| Combination and visual | Observable result for this screen | Story and checks | Tasks |
| --- | --- | --- | --- |
| [012-US3-P25-01-P25.4](../../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#scenario-p25-01-choose-setup) · [View](../../requirements/mobile-design-catalog.md#26-fix-missing-2fa) | Keep a keyboard-accessible entry route available when scanning is impractical. | US3 · SC-003 · [FR-005](../../specs/012-mobile-security-fixes/contracts/interactions.md#fr-005) | T015 · T016 · T018 · T024 |
| [012-US3-P25-05-P25.4](../../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#scenario-p25-05-guide-setup-for-one-account) · [View](../../requirements/mobile-design-catalog.md#26-fix-missing-2fa) | Show the same account and vault as the original setup. A method change cannot silently change the destination. | US3 · SC-003 · [FR-005](../../specs/012-mobile-security-fixes/contracts/interactions.md#fr-005) | T015 · T016 · T018 · T024 |
| [012-US3-P25-06-P25.4](../../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#scenario-p25-06-pair-with-a-scan-or-a-setup-key) · [View](../../requirements/mobile-design-catalog.md#26-fix-missing-2fa) | Mask input, read clipboard only on request and verify issuer, account and format locally. Do not save on entry. | US3 · SC-003 · [FR-005](../../specs/012-mobile-security-fixes/contracts/interactions.md#fr-005) | T015 · T016 · T018 · T024 |

[Screen index](#screen-index)

### Screen P25.5

**Verify code** · Suggested label “Verify the first code at the service”

A rejected or expired code stays unfinished. Check account and clock before a fresh owner action.

| Combination and visual | Observable result for this screen | Story and checks | Tasks |
| --- | --- | --- | --- |
| [012-US3-P25-11-P25.5](../../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#scenario-p25-11-protect-progress-and-resume-safely) · [View](../../requirements/mobile-design-catalog.md#26-fix-missing-2fa) | Return to the same pending account after interruption. A generated or submitted code earns no progress by itself. | US3 · SC-003 · [FR-005](../../specs/012-mobile-security-fixes/contracts/interactions.md#fr-005) | T015 · T016 · T018 · T024 |
| [012-US3-P25-02-P25.5](../../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#scenario-p25-02-verify-and-protect-recovery) · [View](../../requirements/mobile-design-catalog.md#26-fix-missing-2fa) | Require confirmed site acceptance or an explicit owner report before a separate save. Offer recovery-code storage independently. | US3 · SC-003 · [FR-005](../../specs/012-mobile-security-fixes/contracts/interactions.md#fr-005) | T015 · T016 · T018 · T024 |
| [012-US3-P25-05-P25.5](../../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#scenario-p25-05-guide-setup-for-one-account) · [View](../../requirements/mobile-design-catalog.md#26-fix-missing-2fa) | Confirm the intended login and verified service. Leave submission to the owner even after a valid code is displayed. | US3 · SC-003 · [FR-005](../../specs/012-mobile-security-fixes/contracts/interactions.md#fr-005) | T015 · T016 · T018 · T024 |
| [012-US3-P25-06-P25.5](../../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#scenario-p25-06-pair-with-a-scan-or-a-setup-key) · [View](../../requirements/mobile-design-catalog.md#26-fix-missing-2fa) | A scan or entered key supplies only a candidate. Verify the supported profile and identity before generating. | US3 · SC-003 · [FR-005](../../specs/012-mobile-security-fixes/contracts/interactions.md#fr-005) | T015 · T016 · T018 · T024 |
| [012-US3-P25-07-P25.5](../../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#scenario-p25-07-confirm-the-first-code) · [View](../../requirements/mobile-design-catalog.md#26-fix-missing-2fa) | Mask by default and preserve leading zeros. For six digits over 30 seconds pause Copy and Fill in the final five seconds. Refresh without replay. | US3 · SC-003 · [FR-005](../../specs/012-mobile-security-fixes/contracts/interactions.md#fr-005) | T015 · T016 · T018 · T024 |
| [012-US3-P25-08-P25.5](../../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#scenario-p25-08-reconcile-a-pending-setup) · [View](../../requirements/mobile-design-catalog.md#26-fix-missing-2fa) | If acceptance is uncertain, keep the site session available and another recovery route. Check site or original save before repeating setup. | US3 · SC-003 · [FR-005](../../specs/012-mobile-security-fixes/contracts/interactions.md#fr-005) | T015 · T016 · T018 · T024 |

[Screen index](#screen-index)

### Screen P25.6

**Recovery codes** · Suggested label “Protect recovery codes separately”

Return from P13.4 to this login only. Recovery storage cannot stand in for factor enrollment.

**Return.** P25.6 → P13.4 · openPass · 006/US2 · Beta. Recheck at step 09. The source remains deferred Beta.

| Combination and visual | Observable result for this screen | Story and checks | Tasks |
| --- | --- | --- | --- |
| [012-US3-P25-10-P25.6](../../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#scenario-p25-10-track-recovery-separately) · [View](../../requirements/mobile-design-catalog.md#26-fix-missing-2fa) | Reuse the protected set review. Reject empty or duplicate entries and allow explicit encrypted save, outside report or deferral. | US3 · SC-003 · [FR-005](../../specs/012-mobile-security-fixes/contracts/interactions.md#fr-005) | T015 · T016 · T018 · T024 |
| [012-US3-P25-11-P25.6](../../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#scenario-p25-11-protect-progress-and-resume-safely) · [View](../../requirements/mobile-design-catalog.md#26-fix-missing-2fa) | Refresh the recovery status independently. Return to the same login with the confirmed factor result intact. | US3 · SC-003 · [FR-005](../../specs/012-mobile-security-fixes/contracts/interactions.md#fr-005) | T015 · T016 · T018 · T024 |
| [012-US3-P25-02-P25.6](../../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#scenario-p25-02-verify-and-protect-recovery) · [View](../../requirements/mobile-design-catalog.md#26-fix-missing-2fa) | Offer a separate choice to save the reviewed set after acceptance. Declining leaves the enabled method intact. | US3 · SC-003 · [FR-005](../../specs/012-mobile-security-fixes/contracts/interactions.md#fr-005) | T015 · T016 · T018 · T024 |
| [012-US3-P25-04-P25.6](../../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#scenario-p25-04-count-only-confirmed-gaps) · [View](../../requirements/mobile-design-catalog.md#26-fix-missing-2fa) | A missing recovery set cannot add this login to the confirmed-Off count. Keep the two findings distinct. | US3 · SC-003 · [FR-005](../../specs/012-mobile-security-fixes/contracts/interactions.md#fr-005) | T015 · T016 · T018 · T024 |
| [012-US3-P25-08-P25.6](../../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#scenario-p25-08-reconcile-a-pending-setup) · [View](../../requirements/mobile-design-catalog.md#26-fix-missing-2fa) | Preserve pending enrollment without credit if its receipt is missing. Check the original operation before committing new information. | US3 · SC-003 · [FR-005](../../specs/012-mobile-security-fixes/contracts/interactions.md#fr-005) | T015 · T016 · T018 · T024 |
| [012-US3-P25-09-P25.6](../../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#scenario-p25-09-keep-an-external-method-separate) · [View](../../requirements/mobile-design-catalog.md#26-fix-missing-2fa) | For an external method, retain only its reported status. Never request the authenticator secret to store recovery codes. | US3 · SC-003 · [FR-005](../../specs/012-mobile-security-fixes/contracts/interactions.md#fr-005) | T015 · T016 · T018 · T024 |

[Screen index](#screen-index)

### Screen P25.7

**External authenticator** · Suggested label “Set up in another authenticator”

Leave unresolved if the owner cannot confirm service acceptance. Never collect a QR, key, code or app password here.

| Combination and visual | Observable result for this screen | Story and checks | Tasks |
| --- | --- | --- | --- |
| [012-US3-P25-10-P25.7](../../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#scenario-p25-10-track-recovery-separately) · [View](../../requirements/mobile-design-catalog.md#26-fix-missing-2fa) | Offer the same independent recovery decision without importing the external factor. | US3 · SC-003 · [FR-005](../../specs/012-mobile-security-fixes/contracts/interactions.md#fr-005) | T015 · T016 · T018 · T024 |
| [012-US3-P25-11-P25.7](../../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#scenario-p25-11-protect-progress-and-resume-safely) · [View](../../requirements/mobile-design-catalog.md#26-fix-missing-2fa) | Keep evidence source and outstanding account count visible when returning from the external app. | US3 · SC-003 · [FR-005](../../specs/012-mobile-security-fixes/contracts/interactions.md#fr-005) | T015 · T016 · T018 · T024 |
| [012-US3-P25-01-P25.7](../../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#scenario-p25-01-choose-setup) · [View](../../requirements/mobile-design-catalog.md#26-fix-missing-2fa) | Give instructions for scanning or typing in the external app. No camera permission is needed in openPass. | US3 · SC-003 · [FR-005](../../specs/012-mobile-security-fixes/contracts/interactions.md#fr-005) | T015 · T016 · T018 · T024 |
| [012-US3-P25-03-P25.7](../../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#scenario-p25-03-use-an-external-authenticator) · [View](../../requirements/mobile-design-catalog.md#26-fix-missing-2fa) | Label a confirmed report “External · Reported by you”. Do not offer a rotating code in openPass. | US3 · SC-003 · [FR-005](../../specs/012-mobile-security-fixes/contracts/interactions.md#fr-005) | T015 · T016 · T018 · T024 |
| [012-US3-P25-05-P25.7](../../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#scenario-p25-05-guide-setup-for-one-account) · [View](../../requirements/mobile-design-catalog.md#26-fix-missing-2fa) | Show the selected account and site. Permit a deliberate return to the local method before external enrollment. | US3 · SC-003 · [FR-005](../../specs/012-mobile-security-fixes/contracts/interactions.md#fr-005) | T015 · T016 · T018 · T024 |
| [012-US3-P25-08-P25.7](../../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#scenario-p25-08-reconcile-a-pending-setup) · [View](../../requirements/mobile-design-catalog.md#26-fix-missing-2fa) | When external enablement is uncertain, preserve access to the site and check it before restarting. | US3 · SC-003 · [FR-005](../../specs/012-mobile-security-fixes/contracts/interactions.md#fr-005) | T015 · T016 · T018 · T024 |
| [012-US3-P25-09-P25.7](../../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#scenario-p25-09-keep-an-external-method-separate) · [View](../../requirements/mobile-design-catalog.md#26-fix-missing-2fa) | Require the owner to submit in the service and separately confirm the result. Count only the recorded report for this login. | US3 · SC-003 · [FR-005](../../specs/012-mobile-security-fixes/contracts/interactions.md#fr-005) | T015 · T016 · T018 · T024 |

[Screen index](#screen-index)

### Screen P25.8

**Progress** · Suggested label “Review second-factor progress”

Keep unresolved and deferred accounts outstanding. A filter change cannot count as successful setup.

| Combination and visual | Observable result for this screen | Story and checks | Tasks |
| --- | --- | --- | --- |
| [012-US3-P25-10-P25.8](../../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#scenario-p25-10-track-recovery-separately) · [View](../../requirements/mobile-design-catalog.md#26-fix-missing-2fa) | Display recovery readiness alongside enrollment without making a deferred backup erase the factor result. | US3 · SC-003 · [FR-005](../../specs/012-mobile-security-fixes/contracts/interactions.md#fr-005) | T015 · T016 · T018 · T024 |
| [012-US3-P25-11-P25.8](../../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#scenario-p25-11-protect-progress-and-resume-safely) · [View](../../requirements/mobile-design-catalog.md#26-fix-missing-2fa) | Rebuild totals from authorized records after unlock. Retain evidence labels and update just the affected finding. | US3 · SC-003 · [FR-005](../../specs/012-mobile-security-fixes/contracts/interactions.md#fr-005) | T015 · T016 · T018 · T024 |
| [012-US3-P25-01-P25.8](../../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#scenario-p25-01-choose-setup) · [View](../../requirements/mobile-design-catalog.md#26-fix-missing-2fa) | Show “Check service” for unknown support even when the confirmed gap list is empty. | US3 · SC-003 · [FR-005](../../specs/012-mobile-security-fixes/contracts/interactions.md#fr-005) | T015 · T016 · T018 · T024 |
| [012-US3-P25-02-P25.8](../../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#scenario-p25-02-verify-and-protect-recovery) · [View](../../requirements/mobile-design-catalog.md#26-fix-missing-2fa) | Credit a local method after site acceptance and saved configuration. Keep a separate recovery action. | US3 · SC-003 · [FR-005](../../specs/012-mobile-security-fixes/contracts/interactions.md#fr-005) | T015 · T016 · T018 · T024 |
| [012-US3-P25-03-P25.8](../../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#scenario-p25-03-use-an-external-authenticator) · [View](../../requirements/mobile-design-catalog.md#26-fix-missing-2fa) | Split externally reported protection from confirmed local setup, including in accessible totals. | US3 · SC-003 · [FR-005](../../specs/012-mobile-security-fixes/contracts/interactions.md#fr-005) | T015 · T016 · T018 · T024 |
| [012-US3-P25-04-P25.8](../../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#scenario-p25-04-count-only-confirmed-gaps) · [View](../../requirements/mobile-design-catalog.md#26-fix-missing-2fa) | Preserve one checklist position per eligible login. Distinguish a pending decision from confirmed Off. | US3 · SC-003 · [FR-005](../../specs/012-mobile-security-fixes/contracts/interactions.md#fr-005) | T015 · T016 · T018 · T024 |
| [012-US3-P25-08-P25.8](../../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#scenario-p25-08-reconcile-a-pending-setup) · [View](../../requirements/mobile-design-catalog.md#26-fix-missing-2fa) | A missing receipt stays pending. Recheck the original write, preserve newer edits and credit a confirmed change once. | US3 · SC-003 · [FR-005](../../specs/012-mobile-security-fixes/contracts/interactions.md#fr-005) | T015 · T016 · T018 · T024 |
| [012-US3-P25-09-P25.8](../../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#scenario-p25-09-keep-an-external-method-separate) · [View](../../requirements/mobile-design-catalog.md#26-fix-missing-2fa) | Count a recorded external confirmation once. Never turn it into independently verified local storage. | US3 · SC-003 · [FR-005](../../specs/012-mobile-security-fixes/contracts/interactions.md#fr-005) | T015 · T016 · T018 · T024 |

[Screen index](#screen-index)

### Screen P25.9

**From dashboard** · Suggested label “Return to Security with factor status”

Keep other dashboard findings open. Returning never starts another enrollment.

**Return.** P25.9 → P21.1 · openPass · 012/US1 012/US4 · Beta. Recheck at step 09. The source remains deferred Beta.

| Combination and visual | Observable result for this screen | Story and checks | Tasks |
| --- | --- | --- | --- |
| [012-US3-P25-10-P25.9](../../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#scenario-p25-10-track-recovery-separately) · [View](../../requirements/mobile-design-catalog.md#26-fix-missing-2fa) | Link an outstanding recovery decision without reopening verified factor setup. | US3 · SC-003 · [FR-005](../../specs/012-mobile-security-fixes/contracts/interactions.md#fr-005) | T015 · T016 · T018 · T024 |
| [012-US3-P25-11-P25.9](../../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#scenario-p25-11-protect-progress-and-resume-safely) · [View](../../requirements/mobile-design-catalog.md#26-fix-missing-2fa) | Refresh only the associated category, with separate pending and remaining counts and private announcements. | US3 · SC-003 · [FR-005](../../specs/012-mobile-security-fixes/contracts/interactions.md#fr-005) | T015 · T016 · T018 · T024 |
| [012-US3-P25-01-P25.9](../../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#scenario-p25-01-choose-setup) · [View](../../requirements/mobile-design-catalog.md#26-fix-missing-2fa) | Offer an explicit check for unknown services apart from the confirmed missing list. | US3 · SC-003 · [FR-005](../../specs/012-mobile-security-fixes/contracts/interactions.md#fr-005) | T015 · T016 · T018 · T024 |
| [012-US3-P25-03-P25.9](../../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#scenario-p25-03-use-an-external-authenticator) · [View](../../requirements/mobile-design-catalog.md#26-fix-missing-2fa) | Show the reported origin of external protection on return, without storing or exposing a seed. | US3 · SC-003 · [FR-005](../../specs/012-mobile-security-fixes/contracts/interactions.md#fr-005) | T015 · T016 · T018 · T024 |
| [012-US3-P25-04-P25.9](../../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#scenario-p25-04-count-only-confirmed-gaps) · [View](../../requirements/mobile-design-catalog.md#26-fix-missing-2fa) | Align the dashboard and filtered review on known eligible gaps. Locked accounts are not newly protected. | US3 · SC-003 · [FR-005](../../specs/012-mobile-security-fixes/contracts/interactions.md#fr-005) | T015 · T016 · T018 · T024 |
| [012-US3-P25-09-P25.9](../../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#scenario-p25-09-keep-an-external-method-separate) · [View](../../requirements/mobile-design-catalog.md#26-fix-missing-2fa) | Only a recorded external success moves its selected login. A cancelled report leaves the prior result. | US3 · SC-003 · [FR-005](../../specs/012-mobile-security-fixes/contracts/interactions.md#fr-005) | T015 · T016 · T018 · T024 |

[Screen index](#screen-index)

### Screen P26.1

**Recovery readiness** · Suggested label “Check recovery readiness”

Restrict the denominator to eligible, authorized logins. Empty or inaccessible results never establish completion.

| Combination and visual | Observable result for this screen | Story and checks | Tasks |
| --- | --- | --- | --- |
| [012-US3-P26-11-P26.1](../../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#scenario-p26-11-recalculate-progress-across-vaults) · [View](../../requirements/mobile-design-catalog.md#27-recovery-readiness) | In the six-login example, two eligible local sets and two owner reports mean four ready. Leave unsupported services outside. | US3 · SC-003 · [FR-006](../../specs/012-mobile-security-fixes/contracts/interactions.md#fr-006) | T017 · T016 · T018 · T024 |
| [012-US3-P26-12-P26.1](../../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#scenario-p26-12-protect-recovery-details) · [View](../../requirements/mobile-design-catalog.md#27-recovery-readiness) | Provide named segments and text totals. Hide private counts on lock and announce only a safe result. | US3 · SC-003 · [FR-006](../../specs/012-mobile-security-fixes/contracts/interactions.md#fr-006) | T017 · T016 · T018 · T024 |
| [012-US3-P26-01-P26.1](../../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#scenario-p26-01-inspect-readiness) · [View](../../requirements/mobile-design-catalog.md#27-recovery-readiness) | Show unused counts without code values. Make a last remaining code visible as needing attention. | US3 · SC-003 · [FR-006](../../specs/012-mobile-security-fixes/contracts/interactions.md#fr-006) | T017 · T016 · T018 · T024 |
| [012-US3-P26-03-P26.1](../../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#scenario-p26-03-record-external-storage) · [View](../../requirements/mobile-design-catalog.md#27-recovery-readiness) | Separate local saves, owner reports, unsupported services and unresolved accounts before showing totals. | US3 · SC-003 · [FR-006](../../specs/012-mobile-security-fixes/contracts/interactions.md#fr-006) | T017 · T016 · T018 · T024 |
| [012-US3-P26-04-P26.1](../../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#scenario-p26-04-scope-the-readiness-review) · [View](../../requirements/mobile-design-catalog.md#27-recovery-readiness) | Require enabled 2FA and known recovery support. Count at least two current unused local codes or one confirmed independent backup per login. | US3 · SC-003 · [FR-006](../../specs/012-mobile-security-fixes/contracts/interactions.md#fr-006) | T017 · T016 · T018 · T024 |
| [012-US3-P26-08-P26.1](../../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#scenario-p26-08-resolve-interrupted-changes) · [View](../../requirements/mobile-design-catalog.md#27-recovery-readiness) | Mark an uncertain issuance separately from a missing vault receipt. Open the corresponding check first. | US3 · SC-003 · [FR-006](../../specs/012-mobile-security-fixes/contracts/interactions.md#fr-006) | T017 · T016 · T018 · T024 |

[Screen index](#screen-index)

### Screen P26.2

**Missing codes** · Suggested label “Choose how to protect this login”

Keep a route back to the same account. A choice alone never records codes or improves readiness.

| Combination and visual | Observable result for this screen | Story and checks | Tasks |
| --- | --- | --- | --- |
| [012-US3-P26-11-P26.2](../../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#scenario-p26-11-recalculate-progress-across-vaults) · [View](../../requirements/mobile-design-catalog.md#27-recovery-readiness) | Keep this login outstanding on deferral. Preserve other findings and the separate Emergency Kit. | US3 · SC-003 · [FR-006](../../specs/012-mobile-security-fixes/contracts/interactions.md#fr-006) | T017 · T016 · T018 · T024 |
| [012-US3-P26-12-P26.2](../../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#scenario-p26-12-protect-recovery-details) · [View](../../requirements/mobile-design-catalog.md#27-recovery-readiness) | Give alternatives accessible names and return focus to this login. Clear drafts on account change. | US3 · SC-003 · [FR-006](../../specs/012-mobile-security-fixes/contracts/interactions.md#fr-006) | T017 · T016 · T018 · T024 |
| [012-US3-P26-01-P26.2](../../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#scenario-p26-01-inspect-readiness) · [View](../../requirements/mobile-design-catalog.md#27-recovery-readiness) | Distinguish missing, exhausted and final-code states without revealing a value. | US3 · SC-003 · [FR-006](../../specs/012-mobile-security-fixes/contracts/interactions.md#fr-006) | T017 · T016 · T018 · T024 |
| [012-US3-P26-03-P26.2](../../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#scenario-p26-03-record-external-storage) · [View](../../requirements/mobile-design-catalog.md#27-recovery-readiness) | Offer reporting an independent copy without asking for its contents or location. | US3 · SC-003 · [FR-006](../../specs/012-mobile-security-fixes/contracts/interactions.md#fr-006) | T017 · T016 · T018 · T024 |
| [012-US3-P26-05-P26.2](../../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#scenario-p26-05-add-a-missing-set) · [View](../../requirements/mobile-design-catalog.md#27-recovery-readiness) | Offer a current set, instructions at the verified service, outside storage or Later. Keep service, account and vault visible. | US3 · SC-003 · [FR-006](../../specs/012-mobile-security-fixes/contracts/interactions.md#fr-006) | T017 · T016 · T018 · T024 |
| [012-US3-P26-06-P26.2](../../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#scenario-p26-06-replace-at-the-service-first) · [View](../../requirements/mobile-design-catalog.md#27-recovery-readiness) | Warn that new issuance may invalidate older copies. Only the owner requests replacements at the matching site. | US3 · SC-003 · [FR-006](../../specs/012-mobile-security-fixes/contracts/interactions.md#fr-006) | T017 · T016 · T018 · T024 |
| [012-US3-P26-07-P26.2](../../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#scenario-p26-07-commit-only-the-reviewed-set) · [View](../../requirements/mobile-design-catalog.md#27-recovery-readiness) | Route a current set to protected review. Recheck write permission and login revision before offering Save. | US3 · SC-003 · [FR-006](../../specs/012-mobile-security-fixes/contracts/interactions.md#fr-006) | T017 · T016 · T018 · T024 |
| [012-US3-P26-09-P26.2](../../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#scenario-p26-09-review-an-outside-backup) · [View](../../requirements/mobile-design-catalog.md#27-recovery-readiness) | Ask whether the independent copy is current and accessible outside this vault. Cancel earns nothing. | US3 · SC-003 · [FR-006](../../specs/012-mobile-security-fixes/contracts/interactions.md#fr-006) | T017 · T016 · T018 · T024 |

[Screen index](#screen-index)

### Screen P26.3

**Save codes** · Suggested label “Review codes before saving”

On a target or permission change discard exposed input. Never store codes on a neighboring login.

| Combination and visual | Observable result for this screen | Story and checks | Tasks |
| --- | --- | --- | --- |
| [012-US3-P26-11-P26.3](../../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#scenario-p26-11-recalculate-progress-across-vaults) · [View](../../requirements/mobile-design-catalog.md#27-recovery-readiness) | Refresh that login after the receipt. An eligible new save takes the example from four to five ready. | US3 · SC-003 · [FR-006](../../specs/012-mobile-security-fixes/contracts/interactions.md#fr-006) | T017 · T016 · T018 · T024 |
| [012-US3-P26-12-P26.3](../../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#scenario-p26-12-protect-recovery-details) · [View](../../requirements/mobile-design-catalog.md#27-recovery-readiness) | Conceal all but one deliberately viewed value. Clear visible input when backgrounded and never read codes in automatic announcements. | US3 · SC-003 · [FR-006](../../specs/012-mobile-security-fixes/contracts/interactions.md#fr-006) | T017 · T016 · T018 · T024 |
| [012-US3-P26-01-P26.3](../../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#scenario-p26-01-inspect-readiness) · [View](../../requirements/mobile-design-catalog.md#27-recovery-readiness) | Show the proposed count without values on the summary. Flag a single unused code as still needing attention. | US3 · SC-003 · [FR-006](../../specs/012-mobile-security-fixes/contracts/interactions.md#fr-006) | T017 · T016 · T018 · T024 |
| [012-US3-P26-03-P26.3](../../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#scenario-p26-03-record-external-storage) · [View](../../requirements/mobile-design-catalog.md#27-recovery-readiness) | Keep outside confirmation a separate path with no external data collected. | US3 · SC-003 · [FR-006](../../specs/012-mobile-security-fixes/contracts/interactions.md#fr-006) | T017 · T016 · T018 · T024 |
| [012-US3-P26-05-P26.3](../../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#scenario-p26-05-add-a-missing-set) · [View](../../requirements/mobile-design-catalog.md#27-recovery-readiness) | Let the owner review the current set for this exact service. Reject duplicate and empty entries before confirmation. | US3 · SC-003 · [FR-006](../../specs/012-mobile-security-fixes/contracts/interactions.md#fr-006) | T017 · T016 · T018 · T024 |
| [012-US3-P26-06-P26.3](../../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#scenario-p26-06-replace-at-the-service-first) · [View](../../requirements/mobile-design-catalog.md#27-recovery-readiness) | If the site may have replaced the set, check which set is current before allowing storage. | US3 · SC-003 · [FR-006](../../specs/012-mobile-security-fixes/contracts/interactions.md#fr-006) | T017 · T016 · T018 · T024 |
| [012-US3-P26-07-P26.3](../../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#scenario-p26-07-commit-only-the-reviewed-set) · [View](../../requirements/mobile-design-catalog.md#27-recovery-readiness) | Confirm only the reviewed encrypted set against the current revision. Preserve password, factor and other fields. | US3 · SC-003 · [FR-006](../../specs/012-mobile-security-fixes/contracts/interactions.md#fr-006) | T017 · T016 · T018 · T024 |
| [012-US3-P26-08-P26.3](../../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#scenario-p26-08-resolve-interrupted-changes) · [View](../../requirements/mobile-design-catalog.md#27-recovery-readiness) | Look up an interrupted write before retry. If the set is unavailable, offer site recovery without guessing or recreating it. | US3 · SC-003 · [FR-006](../../specs/012-mobile-security-fixes/contracts/interactions.md#fr-006) | T017 · T016 · T018 · T024 |
| [012-US3-P26-09-P26.3](../../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#scenario-p26-09-review-an-outside-backup) · [View](../../requirements/mobile-design-catalog.md#27-recovery-readiness) | Retire the separate report only on a confirmed local replacement. Avoid counting the same login twice. | US3 · SC-003 · [FR-006](../../specs/012-mobile-security-fixes/contracts/interactions.md#fr-006) | T017 · T016 · T018 · T024 |

[Screen index](#screen-index)

### Screen P26.4

**One code left** · Suggested label “One unused code remains”

Keep the final-code warning until the current set or its usage is confirmed to have changed.

| Combination and visual | Observable result for this screen | Story and checks | Tasks |
| --- | --- | --- | --- |
| [012-US3-P26-10-P26.4](../../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#scenario-p26-10-record-use-without-consuming-a-preview) · [View](../../requirements/mobile-design-catalog.md#27-recovery-readiness) | Reveal or copy just one on request. Only explicit confirmation of site acceptance for that current code decrements the count once. | US3 · SC-003 · [FR-006](../../specs/012-mobile-security-fixes/contracts/interactions.md#fr-006) | T017 · T016 · T018 · T024 |
| [012-US3-P26-12-P26.4](../../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#scenario-p26-12-protect-recovery-details) · [View](../../requirements/mobile-design-catalog.md#27-recovery-readiness) | Mask on background. Keep the warning, confirmation and cancel actions reachable at large text sizes. | US3 · SC-003 · [FR-006](../../specs/012-mobile-security-fixes/contracts/interactions.md#fr-006) | T017 · T016 · T018 · T024 |
| [012-US3-P26-01-P26.4](../../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#scenario-p26-01-inspect-readiness) · [View](../../requirements/mobile-design-catalog.md#27-recovery-readiness) | Show the remaining count first. Inspecting the warning never reveals the last code. | US3 · SC-003 · [FR-006](../../specs/012-mobile-security-fixes/contracts/interactions.md#fr-006) | T017 · T016 · T018 · T024 |
| [012-US3-P26-02-P26.4](../../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#scenario-p26-02-replace-a-set) · [View](../../requirements/mobile-design-catalog.md#27-recovery-readiness) | If new codes were issued, mark the prior set potentially invalid and require separate review before replacement. | US3 · SC-003 · [FR-006](../../specs/012-mobile-security-fixes/contracts/interactions.md#fr-006) | T017 · T016 · T018 · T024 |
| [012-US3-P26-06-P26.4](../../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#scenario-p26-06-replace-at-the-service-first) · [View](../../requirements/mobile-design-catalog.md#27-recovery-readiness) | Explain the risk to saved and printed copies before opening the verified replacement route. | US3 · SC-003 · [FR-006](../../specs/012-mobile-security-fixes/contracts/interactions.md#fr-006) | T017 · T016 · T018 · T024 |

[Screen index](#screen-index)

### Screen P26.5

**Replace on site** · Suggested label “Replace codes at the service”

Block a mismatched site or account. Navigation alone never invalidates, saves or retires a local set.

| Combination and visual | Observable result for this screen | Story and checks | Tasks |
| --- | --- | --- | --- |
| [012-US3-P26-01-P26.5](../../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#scenario-p26-01-inspect-readiness) · [View](../../requirements/mobile-design-catalog.md#27-recovery-readiness) | Explain why the current count needs attention without displaying the remaining codes at handoff. | US3 · SC-003 · [FR-006](../../specs/012-mobile-security-fixes/contracts/interactions.md#fr-006) | T017 · T016 · T018 · T024 |
| [012-US3-P26-02-P26.5](../../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#scenario-p26-02-replace-a-set) · [View](../../requirements/mobile-design-catalog.md#27-recovery-readiness) | After issuance show the old set as possibly invalid. Stage the new one for a distinct save. | US3 · SC-003 · [FR-006](../../specs/012-mobile-security-fixes/contracts/interactions.md#fr-006) | T017 · T016 · T018 · T024 |
| [012-US3-P26-06-P26.5](../../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#scenario-p26-06-replace-at-the-service-first) · [View](../../requirements/mobile-design-catalog.md#27-recovery-readiness) | Warn about obsolete printouts and other copies before the owner requests replacement at the site. | US3 · SC-003 · [FR-006](../../specs/012-mobile-security-fixes/contracts/interactions.md#fr-006) | T017 · T016 · T018 · T024 |
| [012-US3-P26-07-P26.5](../../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#scenario-p26-07-commit-only-the-reviewed-set) · [View](../../requirements/mobile-design-catalog.md#27-recovery-readiness) | Review the new set back in the vault. No automatic overwrite on website return. | US3 · SC-003 · [FR-006](../../specs/012-mobile-security-fixes/contracts/interactions.md#fr-006) | T017 · T016 · T018 · T024 |
| [012-US3-P26-08-P26.5](../../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#scenario-p26-08-resolve-interrupted-changes) · [View](../../requirements/mobile-design-catalog.md#27-recovery-readiness) | If the service outcome is unclear, check it first. Do not request another set to resolve uncertainty. | US3 · SC-003 · [FR-006](../../specs/012-mobile-security-fixes/contracts/interactions.md#fr-006) | T017 · T016 · T018 · T024 |

[Screen index](#screen-index)

### Screen P26.6

**Review new set** · Suggested label “Confirm the new set”

Keep unresolved work visible without showing either set on the receipt. Recheck the exact login at commit.

| Combination and visual | Observable result for this screen | Story and checks | Tasks |
| --- | --- | --- | --- |
| [012-US3-P26-12-P26.6](../../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#scenario-p26-12-protect-recovery-details) · [View](../../requirements/mobile-design-catalog.md#27-recovery-readiness) | Clear the draft on lock or permission loss. Announce the outcome without values and restore focus to the initiating login. | US3 · SC-003 · [FR-006](../../specs/012-mobile-security-fixes/contracts/interactions.md#fr-006) | T017 · T016 · T018 · T024 |
| [012-US3-P26-02-P26.6](../../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#scenario-p26-02-replace-a-set) · [View](../../requirements/mobile-design-catalog.md#27-recovery-readiness) | Show replacement consequences before saving. Retire old usage history only after a verified new save. | US3 · SC-003 · [FR-006](../../specs/012-mobile-security-fixes/contracts/interactions.md#fr-006) | T017 · T016 · T018 · T024 |
| [012-US3-P26-03-P26.6](../../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#scenario-p26-03-record-external-storage) · [View](../../requirements/mobile-design-catalog.md#27-recovery-readiness) | If the owner instead reports outside storage, label that status independently of any unconfirmed save. | US3 · SC-003 · [FR-006](../../specs/012-mobile-security-fixes/contracts/interactions.md#fr-006) | T017 · T016 · T018 · T024 |
| [012-US3-P26-04-P26.6](../../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#scenario-p26-04-scope-the-readiness-review) · [View](../../requirements/mobile-design-catalog.md#27-recovery-readiness) | Show the eligible service, account and source vault even when another login uses the same service. | US3 · SC-003 · [FR-006](../../specs/012-mobile-security-fixes/contracts/interactions.md#fr-006) | T017 · T016 · T018 · T024 |
| [012-US3-P26-06-P26.6](../../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#scenario-p26-06-replace-at-the-service-first) · [View](../../requirements/mobile-design-catalog.md#27-recovery-readiness) | Require evidence that the owner obtained the current set at the correct service. Reject a mismatched return. | US3 · SC-003 · [FR-006](../../specs/012-mobile-security-fixes/contracts/interactions.md#fr-006) | T017 · T016 · T018 · T024 |
| [012-US3-P26-07-P26.6](../../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#scenario-p26-07-commit-only-the-reviewed-set) · [View](../../requirements/mobile-design-catalog.md#27-recovery-readiness) | Commit once against the reviewed revision. Start fresh usage history and remind the owner to replace obsolete copies. | US3 · SC-003 · [FR-006](../../specs/012-mobile-security-fixes/contracts/interactions.md#fr-006) | T017 · T016 · T018 · T024 |
| [012-US3-P26-08-P26.6](../../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#scenario-p26-08-resolve-interrupted-changes) · [View](../../requirements/mobile-design-catalog.md#27-recovery-readiness) | Reconcile the original save on a lost reply. A competing revision requires renewed review without exposing either set. | US3 · SC-003 · [FR-006](../../specs/012-mobile-security-fixes/contracts/interactions.md#fr-006) | T017 · T016 · T018 · T024 |

[Screen index](#screen-index)

### Screen P26.7

**Saved elsewhere** · Suggested label “Confirm an independent backup”

Require an explicit, current report. Returning without confirmation leaves the prior status alone.

| Combination and visual | Observable result for this screen | Story and checks | Tasks |
| --- | --- | --- | --- |
| [012-US3-P26-11-P26.7](../../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#scenario-p26-11-recalculate-progress-across-vaults) · [View](../../requirements/mobile-design-catalog.md#27-recovery-readiness) | Recalculate just this login after a report or withdrawal. Keep local and external evidence distinct in totals. | US3 · SC-003 · [FR-006](../../specs/012-mobile-security-fixes/contracts/interactions.md#fr-006) | T017 · T016 · T018 · T024 |
| [012-US3-P26-03-P26.7](../../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#scenario-p26-03-record-external-storage) · [View](../../requirements/mobile-design-catalog.md#27-recovery-readiness) | Label the result “Reported by you”. Record the status only, with no count, location or actual codes. | US3 · SC-003 · [FR-006](../../specs/012-mobile-security-fixes/contracts/interactions.md#fr-006) | T017 · T016 · T018 · T024 |
| [012-US3-P26-09-P26.7](../../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#scenario-p26-09-review-an-outside-backup) · [View](../../requirements/mobile-design-catalog.md#27-recovery-readiness) | Offer confirmed withdrawal or replacement with a reviewed local save. Withdrawal changes no external file or site setting. | US3 · SC-003 · [FR-006](../../specs/012-mobile-security-fixes/contracts/interactions.md#fr-006) | T017 · T016 · T018 · T024 |

[Screen index](#screen-index)

### Screen P26.8

**Progress** · Suggested label “Review which accounts are ready”

Pending, deferred and last-code cases remain visible. Recalculate only against current authorized scope.

| Combination and visual | Observable result for this screen | Story and checks | Tasks |
| --- | --- | --- | --- |
| [012-US3-P26-10-P26.8](../../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#scenario-p26-10-record-use-without-consuming-a-preview) · [View](../../requirements/mobile-design-catalog.md#27-recovery-readiness) | A reveal or copy never changes progress. A confirmed use that leaves one unused code reopens attention. | US3 · SC-003 · [FR-006](../../specs/012-mobile-security-fixes/contracts/interactions.md#fr-006) | T017 · T016 · T018 · T024 |
| [012-US3-P26-11-P26.8](../../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#scenario-p26-11-recalculate-progress-across-vaults) · [View](../../requirements/mobile-design-catalog.md#27-recovery-readiness) | Show six of six only after the final qualifying replacement in the sample. Keep the unsupported service separate. | US3 · SC-003 · [FR-006](../../specs/012-mobile-security-fixes/contracts/interactions.md#fr-006) | T017 · T016 · T018 · T024 |
| [012-US3-P26-12-P26.8](../../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#scenario-p26-12-protect-recovery-details) · [View](../../requirements/mobile-design-catalog.md#27-recovery-readiness) | Give every segment a readable count and status. Announce changes without credentials and remove withdrawn details. | US3 · SC-003 · [FR-006](../../specs/012-mobile-security-fixes/contracts/interactions.md#fr-006) | T017 · T016 · T018 · T024 |
| [012-US3-P26-01-P26.8](../../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#scenario-p26-01-inspect-readiness) · [View](../../requirements/mobile-design-catalog.md#27-recovery-readiness) | Show remaining counts and warnings, never actual recovery material in the progress list. | US3 · SC-003 · [FR-006](../../specs/012-mobile-security-fixes/contracts/interactions.md#fr-006) | T017 · T016 · T018 · T024 |
| [012-US3-P26-02-P26.8](../../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#scenario-p26-02-replace-a-set) · [View](../../requirements/mobile-design-catalog.md#27-recovery-readiness) | Credit replacement only after a confirmed save of a qualifying set. Uncertain issuance remains outstanding. | US3 · SC-003 · [FR-006](../../specs/012-mobile-security-fixes/contracts/interactions.md#fr-006) | T017 · T016 · T018 · T024 |
| [012-US3-P26-03-P26.8](../../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#scenario-p26-03-record-external-storage) · [View](../../requirements/mobile-design-catalog.md#27-recovery-readiness) | Count each owner-confirmed independent backup once per login. Label it “Reported by you”. | US3 · SC-003 · [FR-006](../../specs/012-mobile-security-fixes/contracts/interactions.md#fr-006) | T017 · T016 · T018 · T024 |
| [012-US3-P26-04-P26.8](../../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#scenario-p26-04-scope-the-readiness-review) · [View](../../requirements/mobile-design-catalog.md#27-recovery-readiness) | Keep unknown and unsupported outside eligible totals. A narrowed or empty filter does not fix a missing account. | US3 · SC-003 · [FR-006](../../specs/012-mobile-security-fixes/contracts/interactions.md#fr-006) | T017 · T016 · T018 · T024 |
| [012-US3-P26-05-P26.8](../../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#scenario-p26-05-add-a-missing-set) · [View](../../requirements/mobile-design-catalog.md#27-recovery-readiness) | Retain the same missing-set row after Later. Reopen its service-specific options explicitly. | US3 · SC-003 · [FR-006](../../specs/012-mobile-security-fixes/contracts/interactions.md#fr-006) | T017 · T016 · T018 · T024 |
| [012-US3-P26-07-P26.8](../../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#scenario-p26-07-commit-only-the-reviewed-set) · [View](../../requirements/mobile-design-catalog.md#27-recovery-readiness) | Recalculate from the new current set and its own usage history. Do not count repeated confirmations. | US3 · SC-003 · [FR-006](../../specs/012-mobile-security-fixes/contracts/interactions.md#fr-006) | T017 · T016 · T018 · T024 |
| [012-US3-P26-08-P26.8](../../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#scenario-p26-08-resolve-interrupted-changes) · [View](../../requirements/mobile-design-catalog.md#27-recovery-readiness) | Distinguish “Check site” from “Check save”. Neither unknown result can close the finding. | US3 · SC-003 · [FR-006](../../specs/012-mobile-security-fixes/contracts/interactions.md#fr-006) | T017 · T016 · T018 · T024 |
| [012-US3-P26-09-P26.8](../../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#scenario-p26-09-review-an-outside-backup) · [View](../../requirements/mobile-design-catalog.md#27-recovery-readiness) | Withdraw a report only after confirmation. Recalculate local eligibility before reducing or preserving readiness. | US3 · SC-003 · [FR-006](../../specs/012-mobile-security-fixes/contracts/interactions.md#fr-006) | T017 · T016 · T018 · T024 |

[Screen index](#screen-index)

### Screen P26.9

**Security dashboard** · Suggested label “Return to the recovery finding”

Keep Emergency Kit readiness, factor enrollment and other Security categories independent.

**Return.** P26.9 → P21.1 · openPass · 012/US1 012/US4 · Beta. Recheck at step 09. The source remains deferred Beta.

| Combination and visual | Observable result for this screen | Story and checks | Tasks |
| --- | --- | --- | --- |
| [012-US3-P26-11-P26.9](../../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#scenario-p26-11-recalculate-progress-across-vaults) · [View](../../requirements/mobile-design-catalog.md#27-recovery-readiness) | Refresh this finding after changes or withdrawal. No credit for hiding records, changing filters or losing a vault. | US3 · SC-003 · [FR-006](../../specs/012-mobile-security-fixes/contracts/interactions.md#fr-006) | T017 · T016 · T018 · T024 |
| [012-US3-P26-01-P26.9](../../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#scenario-p26-01-inspect-readiness) · [View](../../requirements/mobile-design-catalog.md#27-recovery-readiness) | Surface only counts and last-code attention on the authorized dashboard. Reveal nothing in public alerts. | US3 · SC-003 · [FR-006](../../specs/012-mobile-security-fixes/contracts/interactions.md#fr-006) | T017 · T016 · T018 · T024 |
| [012-US3-P26-03-P26.9](../../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#scenario-p26-03-record-external-storage) · [View](../../requirements/mobile-design-catalog.md#27-recovery-readiness) | Preserve the “Reported by you” distinction for external backups when aggregating progress. | US3 · SC-003 · [FR-006](../../specs/012-mobile-security-fixes/contracts/interactions.md#fr-006) | T017 · T016 · T018 · T024 |
| [012-US3-P26-04-P26.9](../../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#scenario-p26-04-scope-the-readiness-review) · [View](../../requirements/mobile-design-catalog.md#27-recovery-readiness) | Reuse the same eligible vault filter and distinct account count as the source review. | US3 · SC-003 · [FR-006](../../specs/012-mobile-security-fixes/contracts/interactions.md#fr-006) | T017 · T016 · T018 · T024 |
| [012-US3-P26-07-P26.9](../../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#scenario-p26-07-commit-only-the-reviewed-set) · [View](../../requirements/mobile-design-catalog.md#27-recovery-readiness) | Wait for a confirmed receipt for the matching login before changing the dashboard total. | US3 · SC-003 · [FR-006](../../specs/012-mobile-security-fixes/contracts/interactions.md#fr-006) | T017 · T016 · T018 · T024 |

[Screen index](#screen-index)
