## Context

An owner needs to see which account still needs attention when the site and the saved item disagree. This proposal covers 6 workflows and 44 source previews. The [index](coverage.md) preserves the original labels and destinations. [Human password vault](../expand-openpass-password-manager/specs/human-password-vault/spec.md) supplies the existing constraints.

## Goals / Non-Goals

Give each mobile decision an entry, a visible result and a safe way back. Preserve the release boundaries in the catalog. This proposal does not activate a platform feature, issue a credential, expand a role or change a stored record.

## Decisions

Use one finding per affected account and reason. Resume unfinished changes from the same finding. Keep site acceptance, local storage and evidence of remediation separate. Preserve standalone use without a linked wallet. openWallet retains passkey custody.

### Paths under review

| Start | Decisions and outcomes in the [acceptance scenarios](specs/mobile-security-fixes/spec.md) | Original release guidance |
| --- | --- | --- |
| [P21 Security overview](coverage.md#p21) | Count affected accounts · Inspect a finding · Handle incomplete checks | See [Screen 22](#screen-22-security-dashboard) for scope, priority, category counts and guided fixes. |
| [P22 Compromised passwords](coverage.md#p22) | Complete a change · Handle rejection · Recover from interruption | See [Screen 23](#screen-23-fix-a-compromised-password) for the website change, saved login update and recheck. Keep live monitoring separate. [Screen 24A](#screen-24a-ai-password-assistant) offers optional navigation for P22–P24. |
| [P23 Reused passwords](coverage.md#p23) | Group affected accounts · Work through the checklist · Recalculate remaining work | See [Screen 24](#screen-24-fix-reused-passwords) for matching groups, one change per login and separate counts for updates and current matches. |
| [P24 Weak passwords](coverage.md#p24) | Choose a stronger replacement · Keep pending work visible · Confirm progress | See [Screen 25](#screen-25-fix-weak-passwords) for private explanations, compatible drafts, separate website and vault decisions and scoped progress. |
| [P25 Missing two-factor protection](coverage.md#p25) | Choose setup · Verify and protect recovery · Use an external authenticator | See [Screen 26](#screen-26-fix-missing-2fa) for website setup, QR or key entry, external methods, recovery choices and progress. |
| [P26 Recovery readiness](coverage.md#p26) | Inspect readiness · Replace a set · Record external storage | See [Screen 27](#screen-27-recovery-readiness) for missing, low and replaced sets, separate outside reports and progress across vaults. |

### Navigation and return

Choose a category, inspect a finding, then enter its guided fix. Resume a pending save before generating another password. Return to the same group or checklist with counts recalculated. Two-factor setup and recovery-code storage use separate completion markers. Live breach monitoring requires a separate decision.

On return, recheck the account, authority and current record before displaying protected details. An interruption never advances a decision.

- Related paths include [P04 Saved login](../define-mobile-vault-items/coverage.md#p04), [P05 New login and generator](../define-mobile-vault-items/coverage.md#p05), [P06 Login autofill](../define-mobile-vault-items/coverage.md#p06), [P13 Two-factor setup and fill](../define-mobile-organization-and-search/coverage.md#p13), [P14 Two-factor codes](../define-mobile-organization-and-search/coverage.md#p14), [P31 Emergency Kit](../define-mobile-access-continuity/coverage.md#p31).

### Screen 22 security dashboard

[Screen 22 previews](../../../requirements/mobile-design-catalog.md#22-security-dashboard) · [P21 acceptance](specs/mobile-security-fixes/spec.md#requirement-p21-security-overview) · [Original preview IDs](coverage.md#p21)

**Screen 22 design approved.** Keep one count per affected login, five security checks, a recommended action and separate handling of incomplete coverage. Product qualification remains separate.

**Enter from the existing home.** Add one Security dashboard row under [Two-factor codes](../../../requirements/mobile-design-catalog.md#21-two-factor-codes) on [Quick access](../../../requirements/mobile-design-catalog.md#10-personal-vault-contents). The shortcut shows a count and opens a review of unlocked, permitted vaults. The dashboard carries the scope and check time. Tap the vault name to narrow it or the check time to see coverage. Personal search, favorites and recents retain their original scope. Keep device verification in the header independent of these results.

**Lead with the next decision.** Show a count of distinct affected logins and a direct action for the most urgent login. In the sample, ten logins in three vaults yield ten findings on six logins. **Review Dropbox** opens one login with a breach match and a reused password. **Review all 6** shows each affected login once and lists its reasons. A login identity includes its vault and stable item ID. Matching titles or usernames never merge records.

| Check | What the owner sees | Next action |
| --- | --- | --- |
| Compromised passwords | A known password match with an explanation of what the evidence means. | [P22](coverage.md#p22) changes the password or resumes a pending update. |
| Reused passwords | Four logins in two matching groups. Compare only accounts within the chosen scope. | [P23](coverage.md#p23) changes one account at a time. |
| Weak passwords | A reason such as “Too short” beside the affected login. | [P24](coverage.md#p24) offers a stronger replacement using the [generator](../define-mobile-vault-items/coverage.md#p05). |
| Missing 2FA | Two confirmed gaps. One unknown status and three externally protected accounts stay outside that count. | [P25](coverage.md#p25) offers [openPass setup](../define-mobile-organization-and-search/coverage.md#p13) or another authenticator. Unknown status leads to a check at the service. |
| Recovery readiness | Two GitHub logins in different vaults. One has one unused code and one has no saved set. | [P26](coverage.md#p26) replaces or saves the correct set. [P31](../define-mobile-access-continuity/coverage.md#p31) concerns vault recovery. |

**Return without double counting.** A site change followed by a lost vault response leaves the same login pending. Resume that save before starting another change. A confirmed, reassessed Dropbox update removes its breach match and breaks its pair with Amazon. The affected total falls from six to four. Only Dropbox changed. Amazon simply left the reuse group. Neither opening the review nor generating a replacement receives credit.

**Expose incomplete coverage.** Explain unknown, external and unavailable statuses. Identify earlier evidence and its time when a check is incomplete. Keep a retry distinct from a successful scan. An unlocked scope with no eligible logins and a completed review with no open findings have different messages. A clear result applies only to the assessed selection.

**Protect the review.** On access loss, remove the affected account and every relationship derived from it. Recalculate remaining counts and dismiss stale actions. A single-vault review stays closed if that vault locks. Backgrounding or the last lock clears the protected view. A new unlock restores only the authorized scope.

**Review boundary.** The 27 sample states refine the four original Beta entries P21.1–P21.4. The dashboard links to existing guided fixes. The prototype simulates save outcomes to illustrate the count changes. It uses fictional data and performs no live breach checks or account changes. A live monitoring provider and release qualification require separate decisions. Standalone openPass remains usable without a wallet. Passkeys remain in openWallet.

### Screen 23 fix a compromised password

[Screen 23 previews](../../../requirements/mobile-design-catalog.md#23-fix-a-compromised-password) · [P22 acceptance](specs/mobile-security-fixes/spec.md#requirement-p22-compromised-passwords) · [Original preview IDs](coverage.md#p22)

**Screen 23 design approved.** Keep generation, explicit website submission, one confirmed saved login update and a separate recheck. The [W2-14 draft policy](#w2-14-interrupted-password-changes) is approved. Product qualification remains separate.

**Start from one finding.** The [Screen 22 dashboard](#screen-22-security-dashboard) leads to Review Dropbox, then Change password. Keep Personal, the account label and the matched website visible at each decision. The header shield still concerns this phone. It gives no permission to fill a website or update a login. Return to pending work first if the owner started this change earlier.

| Step | Owner action | Expected result |
| --- | --- | --- |
| 1 · Generate | Review the masked draft, adjust the options or regenerate, then choose **Use password & open site**. | The demo website opens with three empty fields. The active password remains unchanged. |
| 2 · Website | Choose **Fill with openPass**, check the origin and field map, then confirm with an eligible fingerprint or allowed vault method. | Fill the current password once and the same replacement twice. The owner submits **Save changes** on the website. |
| 3 · openPass | After website acceptance choose **Review in openPass**, verify the account and review the masked change. Tap **Update openPass** once. | Update only the matching password. Recheck the confirmed revision and return to the scoped dashboard. |

**Reuse the generator.** Start with the [Screen 12 Random settings](../define-mobile-vault-items/specs/mobile-vault-items/spec.md#scenario-p05-05-choose-random-characters). The default is 20 characters with uppercase, lowercase, digits and symbols enabled and look-alikes excluded. Apply any stricter site rule. Provide a labeled slider and step controls, reject removal of the final group and mask each new sample. The eye reveals only the proposed value. [Copy](../define-mobile-vault-items/specs/mobile-vault-items/spec.md#scenario-p04-05-respect-clipboard-ownership) never applies or saves it.

**Make the website boundary visible.** Replace the app header with the site address and a distinct website form. The openPass panel shows the selected vault, target and fields. Reuse the [Screen 19 confirmation rules](../define-mobile-vault-items/design.md#screen-19-login-autofill). A wrong destination blocks all fields. Changing the draft invalidates the earlier approval. A rejected sample has a 24-character minimum in the design exercise. The website owns its actual rules.

**Keep access while the change is pending.** The approved protected draft belongs only to the owner, selected vault, login, expected revision and change in progress. It is separate from active login history. Clear visible data on lock. Require renewed authority before resuming. Preserve the active website session where possible. If the protected replacement cannot be recovered, offer the website’s recovery path. Confirm the protection, retention, retirement and recovery rules before enabling **Finish later** in a product. This design sets no new retention period.

| Interruption | Return path |
| --- | --- |
| No clear website result | Ask the owner to verify the outcome. **I’m not sure** keeps the finding open and prevents a vault write. |
| Website changed, update deferred | **Resume update** on the dashboard checks the saved login and returns to review when the draft is available. No second password is generated. |
| Missing save reply | Check the original operation first. Use a matching receipt, retry only a confirmed missing write or stay pending if the result is still unknown. |
| Competing revision | Stop and review the current login. Keep the newer revision intact. |
| Save confirmed, recheck unavailable | Retry the security check without repeating the save. |
| Recheck passed | Show the site result, revision 2 and the reassessment. The Dropbox change also ends its reuse pair with Amazon. Only one login changed. |

**Review boundary.** Twenty-seven sample states refine P22.1–P22.7, all Beta in the original inventory. The dashboard entry reuses P21.1. This preview simulates generation, authentication, website outcomes, pending protection and revision receipts. It uses only fictional values and a reserved example destination. It contacts no site, changes no clipboard or vault and adds no monitoring. The standalone workflow has no wallet dependency. Passkeys remain in openWallet.

### Screen 24 fix reused passwords

[Screen 24 previews](../../../requirements/mobile-design-catalog.md#24-fix-reused-passwords) · [P23 acceptance](specs/mobile-security-fixes/spec.md#requirement-p23-reused-passwords) · [Original preview IDs](coverage.md#p23)

**Screen 24 design approved.** Preserve separate totals for current matches and individual changes. A login that stops matching remains unchanged until its own change is confirmed.

**Start with the risk.** Open [Security dashboard](#screen-22-security-dashboard) → **Reused passwords**. Group exact matches across the chosen unlocked vaults. Show service marks and names, a risk label and the number of confirmed changes in each group. Keep the shared password and any comparison value hidden. The selected group shows account labels and source vaults, including two accounts at the same service. A group is a list for review. It grants no access to its members.

**Change one login.** Suggest the exposed account first. Owners can pick any eligible unfinished row. Reuse [Screen 23](#screen-23-fix-a-compromised-password) for generation, site verification, explicit autofill, website submission and the separate vault update. A replacement and approval belong to one account, origin, vault and expected revision. Each next login starts with a fresh replacement and independent consent. Completing a change returns to the group without opening another website.

**Count two things.** The ring shows how many original logins have confirmed changes. The dashboard counts logins whose current passwords still match. A recheck can end a match without changing every member. Show **Last original · Unchanged** and explain why a separate change is still useful. Keep the exposure warning on the remaining original in the checklist. Never mark a skipped, pending or merely unmatched login as updated.

| After a successful recheck | Confirmed changes | Matching logins | Matching groups | Next choice |
| --- | ---: | ---: | ---: | --- |
| Start | 0 of 4 | 4 | 2 | Review Dropbox first. |
| Dropbox in Personal | 1 of 4 | 2 | 1 | Amazon still uses the original password. |
| Amazon in Personal | 2 of 4 | 2 | 1 | Continue to Group 2. |
| Gmail in Family | 3 of 4 | 0 | 0 | Change Microsoft in Opensoft separately. |
| Microsoft in Opensoft | 4 of 4 | 0 | 0 | Return to the dashboard for other findings. |

**Leave and return.** Keep the original checklist reachable from the dashboard even when there are no live matches. Keep pending work on the affected row. A confirmed site change with a missing vault receipt resumes at **Check saved login**. Reconcile that operation before retrying. A newer revision stops the update. Retry an incomplete recheck without saving again. Follow Screen 23’s protected draft and recovery rules. The other rows remain independently selectable.

**Limit the comparison.** Rebuild visible groups and progress for the selected scope. A filter or lock can remove a pair from view without resolving it. Suppress unavailable members and hidden totals. Preserve access to authorized pending work without disclosing another vault. On loss of access, discard visible details and require fresh authority. Recheck current revisions and new matches before showing success.

**Review boundary.** The 27 sample states refine P23.1–P23.7, all Beta in the original inventory. They use fictional account labels and simulated website and save results. The standalone design requires no linked wallet. Passkey storage stays in openWallet. No cross-vault password index, persisted comparison value or new draft retention policy is authorized.

### Screen 24A AI password assistant

[Screen 24A previews](../../../requirements/mobile-design-catalog.md#24a-ai-password-assistant) · [P22-13 through P22-24](specs/mobile-security-fixes/spec.md#scenario-p22-13-choose-assisted-navigation) · [Shared routes](coverage.md#screen-24a-assistant-routes)

**Screen 24A design approved.** Keep site navigation optional, pause for owner verification and require a separate saved-login decision. A new account requires a fresh choice.

**One login at a time.** The same optional assistant serves [compromised](#screen-23-fix-a-compromised-password), [reused](#screen-24-fix-reused-passwords) and [weak](coverage.md#p24) password findings. Keep the selected service, verified destination, account, source vault and overall progress visible in openPass. Show **Open Dropbox** for the sample login. **View logins** returns to the four-account checklist. It does not open other sites. A single-login review has just one target.

**Choose a route.** Prefer a verified direct destination, including an associated native app link where supported. Then try the service’s `/.well-known/change-password` destination, then a previously reviewed path specific to that service. Recheck every destination and the final form. A known route skips AI entirely. The sample Amazon path demonstrates this. If none is usable, offer the owner a choice between **Find settings with AI** and **I’ll navigate**. Manual navigation remains available without a wallet, an AI provider or a successful suggestion.

| Step | Who acts | What permits progress |
| --- | --- | --- |
| Sign-in | Owner and service | Use the trusted site or app and ordinary sign-in controls. Confirm the correct account after any identity provider return. |
| CAPTCHA | Owner on the website | Show **Your turn · CAPTCHA** and **AI paused**. The website must accept the challenge. No solving service or hidden retry. |
| Two-factor authentication | Owner and authenticator | Show **Your turn · 2FA**. The owner responds to the expected request in the service or authenticator. Never collect codes in an assistant conversation. |
| Navigation | Owner, then optional AI | Explain the limited input and obtain permission for this login. Suggest **Account → Settings → Security → Change password**. The owner reviews the path and opens the change page. |
| Password change | Owner and openPass | Stop AI access. Check the site, form and account, generate a fresh draft, confirm one fill and leave submission to the owner on the website. |
| Save and reassess | Owner and openPass | Show the site result separately. Require **Update openPass** after acceptance. Check the resulting revision and refresh the dashboard before counting the change. |

**AI sees only the menu it needs.** The design allows redacted navigation labels and control roles for the selected site. The assistant cannot read page captures, account data, form values, passwords, challenge contents, verification codes or session material. Instructions embedded in the page carry no authority. If the client cannot isolate safe inputs, offer manual navigation only. A proposed path cannot authorize a different origin or any account action. Stop on an unexpected identity, an unsafe redirect or an ambiguous form. End the permission on exit, lock, scope change or withdrawal.

**Handle interruptions at the right step.** Challenges can appear in any order, recur or be absent. A challenge after submission leaves the outcome pending until confirmed. **Pause** stops assistance. **Skip login** leaves an unchanged login available for later. Returning from a website alone proves nothing. A rejected change keeps the saved revision and offers a new draft. When the result is unclear, follow [Screen 23’s recovery path](#screen-23-fix-a-compromised-password). Keep an accepted change with an incomplete save on **Finish later**. Resume with **Check saved login**, never a second site submission. Block overwrite on conflict and retry only the assessment after a confirmed save.

**Progress belongs to the current review.** The first sample receipt shows **Group 1 · 1 of 2 updated** alongside **All logins · 1 of 4 updated**. The original Amazon password still needs its own change. Pending, rejected, skipped and unverified changes earn no credit. The owner chooses the next login. No prompt, credential, destination or consent carries over.

**Release scope.** The baseline design retains direct, owner-guided changes. AI navigation is proposed for Beta. A community route directory and independently delegated agents remain future work. An external agent would require a separate openWallet identity and explicit grants. The built-in assistant is part of standalone openPass and adds no passkey storage. All 30 states simulate fictional sites, challenge outcomes, credentials and receipts. They provide design evidence only.

### Screens 24B–24D breach response

[PR #88](https://github.com/opensoft/openPass-spec/pull/88) owns the 13 additional S08 acceptance scenarios. They supplement the original mobile route inventory. The wave-two assessment uses the separate S08 text at revision af35763, including its rule for an incident that loses an eligible source. See [W2-16](#w2-16-breach-reports-that-lose-their-source). The dashboard remains usable with monitoring disabled. P21-05 covers a known password match. A service notice alone cannot create that finding.

| Screen | Entry and decision | Acceptance |
| --- | --- | --- |
| [24B Breach monitoring and alerts](../../../requirements/mobile-design-catalog.md#24b-breach-monitoring-and-alerts) | Enter from P21 or a private P30 notification. Recheck access, review the source and distinguish a service match from related password reuse. | [S08-B01 through B06](https://github.com/opensoft/openPass-spec/blob/af3576367a4f876c53773619976434c446e13388/openspec/changes/expand-openpass-password-manager/specs/password-manager-integrations/spec.md#requirement-breach-monitoring-and-alerts) |
| [24C Guided breach mitigation](../../../requirements/mobile-design-catalog.md#24c-guided-breach-mitigation) | Choose protective actions. Reuse the single-login flow and require separate owner approval for each site and saved update. | [S08-C01 through C04](https://github.com/opensoft/openPass-spec/blob/af3576367a4f876c53773619976434c446e13388/openspec/changes/expand-openpass-password-manager/specs/password-manager-integrations/spec.md#requirement-guided-breach-mitigation) |
| [24D Security incident history](../../../requirements/mobile-design-catalog.md#24d-security-incident-history) | Resume deferred work or review a revised disclosure without discarding unaffected progress. | [S08-D01 through D03](https://github.com/opensoft/openPass-spec/blob/af3576367a4f876c53773619976434c446e13388/openspec/changes/expand-openpass-password-manager/specs/password-manager-integrations/spec.md#requirement-security-incident-history) |

Keep the evidence, urgency and completion status distinct. The fictional sample matches Northstar Notes. Pine Market appears only because its login uses the same password. **Secure my accounts** opens a plan, never a batch. Monitoring starts off. The main sample illustrates a previously enabled review. The 24 sample states show 24B and its handoffs. The 24B alert, 24C mitigation and 24D history designs are approved.

### Screen 24C Guided breach mitigation

[33 review states](../../../requirements/mobile-design-catalog.md#24c-guided-breach-mitigation) · [Mobile coverage](coverage.md#screen-24c-guided-breach-mitigation) · [S08-C01 through C04](https://github.com/opensoft/openPass-spec/blob/af3576367a4f876c53773619976434c446e13388/openspec/changes/expand-openpass-password-manager/specs/password-manager-integrations/spec.md#requirement-guided-breach-mitigation)

**Design approved.** Enter through **Secure my accounts** on 24B or resume the incident from 24D. The response uses the same evidence and history. The updated fictional Northstar Notes disclosure adds possible session token exposure. The original four recommendations become five. Keep the notice linked at the top, show progress as both a ring and a count, and let the owner choose any step.

| Step in this example | Owner decision | Evidence before the step can close |
| --- | --- | --- |
| Change Northstar password | Open the saved site, handle challenges, choose a unique password and submit. Confirm the separate openPass save. | The intended site accepted the change, the saved revision is current and the follow-up check passed. |
| Change Pine Market password | Repeat for the other login with a different password. Its earlier reuse justifies this step even after the first password changes. | A second, independent site and saved-login result. No exposure at Pine Market is inferred. |
| Review active sessions | Inspect Northstar devices, select the other sessions to end and confirm the exact scope with Northstar. | Treat each sign-out independently. Keep unknown outcomes pending. If the owner recognizes remaining sessions, identify that part as owner-confirmed. |
| Review two-factor security | Check the service's methods and recovery options separately. Continue to setup or replacement if needed. | The owner confirms both checks or completes follow-up. Never collect a factor secret or recovery code here. |
| Check recent emails | Review unexpected requests independently and use the saved destination for follow-up. | Record only the owner's confirmation. The checklist has no inbox access. |

**Approval and recovery.** Reuse Screens 23 and 24 for individual changes. Screen 24A is optional navigation assistance. A manual route works without AI or openWallet. The demo compresses the external website into an explicitly labeled sample. Sign-in, CAPTCHA, 2FA, submission, session revocation and the saved update each remain under owner control. Use the saved destination after validating it. Never rely on links from an alert. Where the provider cannot supply evidence, give manual directions and label any claimed outcome **Confirmed by you**. Never present an unverified password change as a verified saved update.

**Progress.** Count unique resolved applicable steps divided by all applicable steps. A skipped action remains in the denominator. An exclusion requires a reason, stays visible and reversible, and earns no credit. A partial session review remains open. Selecting one device cannot revoke another. A pending result offers an outcome check. A newer edit blocks overwrite. An interrupted final check offers **Recheck only**. In this example three verified actions and two owner confirmations resolve five steps. A changed report may reopen specific actions later.

**Pause and resume.** History can resume the checklist after access is checked. Preserve protected recovery state separately from navigation. Lock hides the incident, cancels transient selections and requires fresh authorization before any further change. Keep the original report visible to authorized owners after completion. Give status in words and icons, announce changed totals, and return focus to the row when a step ends.

### Screen 24D Security incident history

[36 review states](../../../requirements/mobile-design-catalog.md#24d-security-incident-history) · [Mobile coverage](coverage.md#screen-24d-security-incident-history) · [S08-D01 through D03](https://github.com/opensoft/openPass-spec/blob/af3576367a4f876c53773619976434c446e13388/openspec/changes/expand-openpass-password-manager/specs/password-manager-integrations/spec.md#requirement-security-incident-history)

**Design approved.** The owner enters **Incident history** through Breach monitoring, a protected update notice or the response summary in Screen 24C. Open the selected vault’s history after checking access. Keep one record per incident through later revisions. Give the latest material change priority and show the last successful monitoring check separately from report dates.

**Finding work.** All, Open and Closed count distinct authorized incidents. Open includes unread, in-progress, deferred and dismissed cases with outstanding work. Closed includes completed responses and retractions with no remaining action, each with an explicit label. A correction can leave a case in either view. A service match alone does not confirm exposure of the individual. Explain the source and affected period separately from the date reported.

| Fictional incident | History decision | Expected result |
| --- | --- | --- |
| Northstar Notes | Compare the Dec 22 disclosure with the Dec 23 revision. The owner previously finished and dismissed the original notice. | Add session review to that record. Four of four becomes four of five. Retain the two verified password changes and two owner confirmations. |
| Lark Post | Resume the deferred second-factor review. | Leave the earlier password change intact. An unfamiliar method leaves follow-up open. An owner confirmation completes the second step. |
| Maple Books | Read, defer, dismiss or restore an email disclosure. | Keep zero of one until the owner explicitly confirms the review. Record inbox decisions separately. |
| Harbor Drive | Compare the Nov 19 correction excluding session tokens. | Retire one unstarted action. Two of three becomes two of two without a third result. |
| Violet Trips | Read why the service retracted its report. | Keep the original report and dismissal. Show **No action needed** without claiming the owner performed a fix. |

**What changed?** Show the original scope, the dated change and what remains valid. Keep the full timeline available with report history, user actions and evidence. A material change after dismissal or completion is discoverable on the same record. Provide one generic notification per affected site and material revision when enabled. Do not regress to an older report or repeat alerts for duplicate evidence.

**Resume response.** Recheck access and reconcile the current instructions with the protected 24C checklist. Offer only the outstanding decision. A pending sign-out requires checking its outcome before another attempt. Keep provider evidence distinct from actions confirmed by the owner. Leave an authorized owner free to inspect previous results without submitting another change.

**Privacy and navigation.** Never expose incident details through an external notification. Lock clears protected views and transient selections. After authorization, restore only the currently permitted scope. Keep historical results visible when monitoring is off and make the last successful check explicit. Use text beside icons and progress indicators. Return focus to the incident or a permitted fallback when a filter changes.

### Screen 25 Fix weak passwords

[36 review states](../../../requirements/mobile-design-catalog.md#25-fix-weak-passwords) · [Mobile coverage](coverage.md#screen-25-fix-weak-passwords) · [P24-01 through P24-10](specs/mobile-security-fixes/spec.md#requirement-p24-weak-passwords)

**Design approved.** Enter from **Security dashboard → Weak passwords**. Keep the selected unlocked vault scope visible. Show an overall count, one short reason per affected login and a separate list of completed logins. Select any eligible account. Prefer a pending update over starting another change. **Do this later** moves the item behind other available work without removing it from the total.

**Explain before generating.** Identify the account and vault, then explain each finding with a plain-language reason and a suggestion. Do not reveal matching characters, names or substrings from the password. Show the same reason in text alongside any graphic. A weak password is not by itself evidence that a service was breached.

| Fictional login | Why it is here | Suggested next step |
| --- | --- | --- |
| Daily Press · Opensoft | Short length and repeated digits | Generate a longer random password for the saved site. |
| Pine Studio · Personal | Familiar phrase and predictable year | Offer unrelated generated words. Keep Random available. |
| Orbit Billing · Opensoft | Part of the account name and a sequence | Generate a fresh replacement. Explain the sample restriction on spaces. |
| Harbor Books · Opensoft | A previous change passed its recheck | Inspect the completed result without starting a second update. |

**Generator.** Share [Screen 12 controls](../define-mobile-vault-items/coverage.md#p05) and the masked draft behavior from [Screen 23](#screen-23-fix-a-compromised-password). Random offers length, character groups and look-alike exclusions. Passphrase offers word count, separator, capitalization and digits. Show site compatibility and estimated strength separately. Changing either mode generates a fresh masked draft. Reveal and copy apply only to that draft. The sample thresholds and example domains illustrate the layout. They set no production strength policy or site rules.

**One website, one saved login.** Reuse the Screen 23 change process and its protected recovery paths. The optional [Screen 24A assistant](#screen-24a-ai-password-assistant) can help with navigation. The manual route works without AI or openWallet. Keep account sign-in and challenges with the owner. The mockup starts the website step on the signed-in change form. Verify destination and form before a fresh fill confirmation. The owner submits on the site, reviews its response and separately approves the saved update. A local edit cannot substitute for website acceptance.

| Last reliable result | Next action | Credit |
| --- | --- | --- |
| Draft generated, copied or filled | Submit at the verified website or cancel. | None |
| Rejected or uncertain site change | Correct a rejected draft or verify the original result separately. | None |
| Accepted by site, save still open | Resume the same protected update and recheck authority and revision. | None |
| Save reply missing or newer edit present | Reconcile the original operation. Preserve a newer revision. | None |
| Saved, recheck incomplete or still weak | Retry only the check, or offer a fresh change for a confirmed remaining weakness. | None |
| Site accepted, revision confirmed and weakness cleared | Show the three results and return to the scoped checklist. | One login |

**Progress and privacy.** In this example Harbor Books already counts, so Daily Press moves the review from one of four to two of four. Pending work is part of the remaining total. A filtered review counts only eligible records in that scope. Keep completed rows inspectable and show unresolved categories independently on return. Lock removes the private review. On re-entry recheck access and resume the outstanding decision without replaying an approval. Return focus to the affected login or a safe destination. Speak the outcome without including the saved value.

### Screen 26 Fix missing 2FA

[45 review states](../../../requirements/mobile-design-catalog.md#26-fix-missing-2fa) · [Mobile coverage](coverage.md#screen-26-fix-missing-2fa) · [P25-01 through P25-11](specs/mobile-security-fixes/spec.md#requirement-p25-missing-two-factor-protection)

**Design approved.** Open **Missing 2FA** from [Screen 22](#screen-22-security-dashboard). Keep the vault filter, source account and evidence visible. Family Gmail and Opensoft Microsoft start with 2FA confirmed off. Personal Gmail has an unknown status. Three previous reports of external protection stay outside the two-login review. The same service in another vault has its own status.

**Connect.** Let the owner choose openPass or a separate authenticator before opening the saved service. Describe where codes will live. Sign-in, security challenges and the decision to enable an authenticator belong to the owner. The website walkthrough illustrates a generic path using sample accounts. Do not infer that a particular site supports a specific setup link or status API.

**Verify.** Use [Screen 20](../../../requirements/mobile-design-catalog.md#20-two-factor-authentication) for a QR code on another screen or a setup key on this phone. Check the issuer, account, vault and format. A denied camera request offers manual entry. An invalid QR or wrong account stops setup before a code is generated. A rejected code offers another attempt. Separate the code countdown from vault lock and device verification.

| Route | What completes the login | What the summary shows |
| --- | --- | --- |
| openPass | The site accepts the first code, the owner approves the save and the selected login records the setup. | Saved in openPass, with service evidence or an explicit owner report. |
| Another authenticator | The owner completes setup in the other app and explicitly records the website result. | External · Reported by you. No setup key or one-time code goes to openPass. |
| Unclear website result, interrupted save or newer edit | Resolve the previous attempt before starting another. No credit while unsettled. | Check setup, keep the site open and preserve a separate way back in. |

**Recovery.** The owner can save the reviewed set, report separate storage or defer. Saving six sample codes is a separate, explicit decision. Inspecting one leaves the count unchanged. [P26](coverage.md#p26) tracks outstanding service recovery without reversing 2FA. [Emergency Kit](../define-mobile-access-continuity/coverage.md#p31) covers vault recovery.

**Progress.** Count each resolved login once in the selected review. The example moves from zero to one to two protected logins. Keep the Personal unknown status visible at completion. Do not include previously reported methods in the numerator or let a filter, deferral or lost permission count as a fix. On lock, hide accounts and discard secrets and approvals. Resume only after checking authority and the last confirmed site and vault results.

The standalone flow requires no openWallet connection. Passkey storage remains in openWallet. The preview simulates the camera, codes, clipboard, service and vault.

### Screen 27 Recovery readiness

[45 review states](../../../requirements/mobile-design-catalog.md#27-recovery-readiness) · [Mobile coverage](coverage.md#screen-27-recovery-readiness) · [P26-01 through P26-12](specs/mobile-security-fixes/spec.md#requirement-p26-recovery-readiness)

**Design approved.** Open **Recovery readiness** from [Screen 22](#screen-22-security-dashboard) or resume a deferred website backup after [Screen 26](#screen-26-fix-missing-2fa). Group by login and vault, even when two logins use the same service. Show counts on the overview and keep values inside [Screen 20’s protected review](../../../requirements/mobile-design-catalog.md#20-two-factor-authentication). A website recovery code helps with one service. The [Emergency Kit](../define-mobile-access-continuity/coverage.md#p31) recovers an openPass vault.

**Adopted counting rule.** Start with accessible logins in unlocked vaults where 2FA is enabled and the service supports recovery codes. A login is ready if its current set has at least two unused codes recorded in openPass or the owner confirms a current set is accessible independently. Keep the two sources distinct and credit each login once. An outside report is an owner assertion. The overview makes no claim to have tested any code at the service.

| Sample record | Initial state | Decision |
| --- | --- | --- |
| GitHub · alex-studio · Opensoft | No set saved | Import the current set, obtain codes from the service or confirm storage elsewhere. |
| GitHub · alex-dev · Personal | One unused code | Warn before replacement. Let the owner request a new set at the website and review it before changing the vault. |
| Cloud Drive and Studio Shop | Saved in openPass | Inspect the unused count or open one protected code. |
| Northstar Mail and Summit Travel | Reported elsewhere | Review or withdraw the report without entering codes or a location. |
| Project Desk | Codes unavailable | Show separately. An unknown result also stays outside the denominator and offers a service check. |

**Progress.** The standard example begins at **4 of 6 ready**. Saving the missing set raises it to five. Saving the replacement raises it to six. The overview counts logins. The individual review counts codes within one set. A change of scope recalculates the selection without claiming a fix. Keep a pending change open, even when a website has already issued the codes.

**Add a set.** Verify the selected vault, login and service. Accept only an explicit import. Reject empty entries or duplicates without quoting them. Show the count and let the owner reveal one at a time. Confirm an encrypted save on the current login revision. Leave 2FA enrollment unchanged. Discarding an unsubmitted import leaves current records intact.

**Replace safely.** Explain the risk to old copies before opening the saved site. The owner controls sign-in, challenges and the request for new codes. A website visit alone changes nothing. After possible issuance, prevent the old set from appearing usable. Preserve the previous revision until the new set is committed. Recommend keeping the website open and retaining an independent copy. After a confirmed save, prompt the owner to replace obsolete offline copies.

| Interruption | Safe next step |
| --- | --- |
| Website result unknown | Verify the current set at the service. Use service recovery if unavailable. |
| New set issued, save deferred or vault locked | Keep a non-secret pending status. Reacquire the current set under fresh authorization and review it again. |
| Save response missing | Check the original operation first. Count an existing confirmed save once. |
| Newer login revision | Preserve the edit. Review the latest account and current set again before approving a fresh write. |

**Use and reporting.** Reuse P13’s one-code review and explicit **Mark used** confirmation. Do not decrement on reveal or copy. Flag one remaining code and zero remaining separately. A withdrawn outside report returns the affected login to attention without altering the site or external copy. Keep values out of reports, progress and navigation.

This standalone design uses illustrative accounts and simulated website, clipboard and vault actions. No openWallet connection is required. Passkeys remain in openWallet.

### Shared interaction rules

- Use the existing destination for a reused screen. Keep the calling workflow and back destination. Returning must not repeat a decision or count as consent.
- Keep controls and explanations readable with larger text and a screen reader. Give every icon a name and every color state a text equivalent. Restore focus after a sheet closes.
- Until submission, Back or Cancel leaves confirmed state unchanged. After a lost response, look up the decision before retrying. Show unresolved work separately from success.
- On lock or identity change, dismiss protected views, clear sensitive drafts and ignore late results for the retired context. Keep receipts and notifications free of secrets.

### W2-14 Interrupted password changes

**Design approved in [wave two](../../../requirements/mobile-design-catalog.md#dependencies-for-wave-two).** Keep unsubmitted candidates transient. For a submitted or uncertain change, use a protected, device-local recovery draft for at most 24 hours.

Start the window when the owner authorizes the change, before leaving for the site. Show its expiry and a password-free reminder after unlock. Bind the encrypted draft to the account, vault, item, expected revision, origin and single operation. Exclude it from normal fill, history, sync, backup, export and assistant context. Lock clears visible values. On sign-out, loss of authority, removal, travel exclusion, expiry or confirmed completion, discard the local candidate. Keep only a permitted non-secret decision reference for reconciliation. No indefinite renewal.

**Before qualification.** Qualify protected storage and reliable expiration for each client. If protection is unavailable, disclose that before submission, disable deferred saving and offer a manual path. Confirm website acceptance and the original vault receipt before resolving the finding.

[P22-25 Warn before an unresumable change](specs/mobile-security-fixes/spec.md#scenario-p22-25-warn-before-an-unresumable-change) · [P22-26 Resume only the original pending change](specs/mobile-security-fixes/spec.md#scenario-p22-26-resume-only-the-original-pending-change) · [P24-11 Retire an expired replacement](specs/mobile-security-fixes/spec.md#scenario-p24-11-retire-an-expired-replacement)

### W2-16 Breach reports that lose their source

**Design approved in [wave two](../../../requirements/mobile-design-catalog.md#dependencies-for-wave-two).** Require a current eligible report before an actionable breach alert. Preserve prior work when the source loses eligibility.

Screens 22 and 24B–24D should show “Source needs review” with the last successful check when an incident becomes unverified, retired or missing from a complete refresh. Keep a partial scan distinct from evidence of removal. Disable recommendations based solely on the held report. Preserve completed work and ordinary manual account care. An eligible later revision can restore review and reopen only the affected actions. Keep external messages generic and never interpret dismissal as mitigation.

**Before qualification.** Confirm alignment with the separately proposed S08-B01–B06, C01–C04 and D01–D03 at the reviewed revision. Qualify feed eligibility, complete refresh signals and cross-device duplicate suppression before enabling monitoring. The 13 S08 scenarios remain in the other proposal.

[P21-26 Hold a previously eligible report](specs/mobile-security-fixes/spec.md#scenario-p21-26-hold-a-previously-eligible-report) · [P21-27 Reopen only affected steps](specs/mobile-security-fixes/spec.md#scenario-p21-27-reopen-only-affected-steps)

## Risks / Trade-offs

A premature green check can hide a failed update. Keep unresolved or unverified findings visible and distinguish externally managed protection.

A separate screen for every entry route would duplicate policy and allow conflicting decisions. The [coverage table](coverage.md) instead keeps route-specific checks alongside the common destination. When only part of a path is available, hide unsupported actions or explain the required capability without implying completion.

## Review before adoption

[Approved Speckit handoff](../../../specs/012-mobile-security-fixes/spec.md) · [Dependency order](../../../requirements/mobile-speckit-handoff.md#order) · [Handoff decision](tasks.md#speckit-handoff)

**openPass · P21–P26 · 99 scenarios · Formally adopted by Brett on 2026-12-28 without exclusions**

P22–P24 reuse [login actions](../define-mobile-vault-items/coverage.md#p04) and P25–P26 reuse [code setup](../define-mobile-organization-and-search/coverage.md#p13). The [breach supplement](coverage.md#breach-response-supplement) covers the separate S08 source at revision `af35763`. Its 13 cases inform P21 and P30 without entering this change. A dismissed notice cannot complete mitigation.

Open [P21–P26 in the adoption record](../../../requirements/mobile-spec-adoption.md#p21-p26) for the approved scope and decision. Each row applies to the full linked range. The last column gives an example of evidence to collect later.

| Workflow | Adopted rule | Future check |
| --- | --- | --- |
| [P21 Security overview](coverage.md#p21) · [P21-01…P21-27](specs/mobile-security-fixes/spec.md#requirement-p21-security-overview) | A reported incident, an affected login and a completed mitigation require distinct evidence. An ineligible report cannot drive new action. | Compare partial and complete source refreshes, duplicate alerts and a material revision. Check authorized counts and preserved completed work. |
| [P22 Compromised passwords](coverage.md#p22) · [P22-01…P22-26](specs/mobile-security-fixes/spec.md#requirement-p22-compromised-passwords) | The owner controls site submission and a separate vault update. Navigation help gets no secrets. Only an eligible interrupted change can retain a bounded recovery draft. | Lose the site reply, lock the phone and resume before and after the original 24-hour limit. Verify no repeated submission or premature progress. |
| [P23 Reused passwords](coverage.md#p23) · [P23-01…P23-12](specs/mobile-security-fixes/spec.md#requirement-p23-reused-passwords) | Reuse groups track individual updates independently of how many matching logins remain in scope. P22 governs each change. | Cancel one change, confirm another and remove a vault. Compare original checklist progress with the current matching count. |
| [P24 Weak passwords](coverage.md#p24) · [P24-01…P24-11](specs/mobile-security-fixes/spec.md#requirement-p24-weak-passwords) | A generated improvement still requires site acceptance, saved revision and reassessment. The same P22 draft limit applies. | Expire an interrupted change, then retry a failed reassessment after a confirmed save. Verify that only the outstanding step runs. |
| [P25 Missing two-factor protection](coverage.md#p25) · [P25-01…P25-11](specs/mobile-security-fixes/spec.md#requirement-p25-missing-two-factor-protection) | Unknown protection is separate from a confirmed gap. External authentication and recovery readiness remain distinct from local setup. | Reject a first code, resume a pending setup and complete an external method. Check factor status independently of stored recovery codes. |
| [P26 Recovery readiness](coverage.md#p26) · [P26-01…P26-12](specs/mobile-security-fixes/spec.md#requirement-p26-recovery-readiness) | Service recovery codes belong to the selected login. An outside backup is owner-reported. Neither is a Personal Emergency Kit. | Replace a set at the site, interrupt the save and preview a code. Check the active set, use count and provenance of readiness. |

### Implementation dependency recheck · 2026-12-30

This is a source inventory at [openPass-code `c3ac81f`](https://github.com/opensoft/openPass-code/tree/c3ac81fc74636b75d7a1d8fee90a23eded0c23ab), not mobile qualification. Recheck the code head and selected clients before implementation. Existing web or Android components provide possible integration points; their presence does not complete a P21–P26 scenario.

| Predecessor | Existing integration point at the checked code head | Still required for this handoff |
| --- | --- | --- |
| [005 vault items](../../../specs/005-mobile-vault-items/plan.md) | Web [item controls](https://github.com/opensoft/openPass-code/blob/c3ac81fc74636b75d7a1d8fee90a23eded0c23ab/src/human-vault/web/item-controls.mjs) and [password generator](https://github.com/opensoft/openPass-code/blob/c3ac81fc74636b75d7a1d8fee90a23eded0c23ab/src/human-vault/web/password-generator.mjs), plus Android [Autofill service](https://github.com/opensoft/openPass-code/blob/c3ac81fc74636b75d7a1d8fee90a23eded0c23ab/clients/android/src/main/java/one/opensoft/openpass/autofill/PasswordAutofillService.java). | Qualify selected-client P04–P06 login identity, generated draft, intentional fill and revision-checked save before P22–P24 reuse them. The separate [P04–P10 handoff](../define-mobile-vault-items/tasks.md) remains open. |
| [006 organization and search](../../../specs/006-mobile-organization-and-search/plan.md) | Web [TOTP handling](https://github.com/opensoft/openPass-code/blob/c3ac81fc74636b75d7a1d8fee90a23eded0c23ab/src/human-vault/web/totp.mjs) and [vault picker](https://github.com/opensoft/openPass-code/blob/c3ac81fc74636b75d7a1d8fee90a23eded0c23ab/src/human-vault/web/vault-picker.mjs). | Qualify selected-client P13–P14 factor setup, service code handling and per-vault scope before P25–P26 reuse them. |
| [009 account controls](../../../specs/009-mobile-account-controls/plan.md) | Web [account devices](https://github.com/opensoft/openPass-code/blob/c3ac81fc74636b75d7a1d8fee90a23eded0c23ab/src/human-vault/web/account-devices.mjs) and [sign-out](https://github.com/opensoft/openPass-code/blob/c3ac81fc74636b75d7a1d8fee90a23eded0c23ab/src/human-vault/web/vault-sign-out.mjs). | Prove that lock, sign-out, account switch and withdrawn access clear P21–P26 protected findings, drafts, approvals and late replies on each selected client. |
| [010 access continuity](../../../specs/010-mobile-access-continuity/plan.md) | Web [managed recovery](https://github.com/opensoft/openPass-code/blob/c3ac81fc74636b75d7a1d8fee90a23eded0c23ab/src/human-vault/web/managed-recovery.mjs) and [vault lock](https://github.com/opensoft/openPass-code/blob/c3ac81fc74636b75d7a1d8fee90a23eded0c23ab/src/human-vault/web/vault-lock.mjs). | Qualify protected, bounded P22/P24 resumption and keep P26 website recovery codes separate from vault recovery. The existing recovery code path alone does not prove either mobile flow. |
| [S08 breach source and delivery](../expand-openpass-password-manager/tasks.md) | [OpenSpec #88](https://github.com/opensoft/openPass-spec/pull/88) is a separate draft; no live source or notification qualification follows from this handoff. | Recheck eligible source, complete refresh, correction, retraction and delivery evidence before enabling P21 breach-driven actions or Screens 24B–24D. |

All **99 adopted scenarios remain selected with no exclusions**: P21 has 27, P22 has 26, P23 has 12, P24 has 11, P25 has 11 and P26 has 12. The [acceptance map](../../../specs/012-mobile-security-fixes/acceptance.md) gives a planned observation for each ID. Delivery evidence must pair each ID with a client and build, authorized vault scope and source revision, observed result, and the relevant cancellation, interruption or loss-of-authorization result. Record code or hosted checks separately from signed-device and release evidence. An unavailable predecessor is an explicit blocked case, not a pass or an excluded scenario.

The [implementation handoff](implementation-readiness.md#current-dependency-and-client-check) names Brett as delivery owner, maps evidence for all 99 scenarios and records his product and security handoff approval on 2026-12-30. Tasks 3.2 and 3.3 are complete as planning and review decisions. Selected Android builds and predecessor behavior still need qualification before any mobile acceptance claim; this inventory does not approve a deployment or promote any Beta route.
<!-- deferred-beta:start -->

## Deferred Beta review

**openPass · Beta 09 · Design approved by Brett · Delivery deferred · 2026-12-29**

**Help the owner fix one finding at a time.** Use an owner-controlled checklist. Guidance can help find a setting. Only the owner authenticates, submits the site change and approves a separate vault update. Count confirmed outcomes, never the number of screens visited.

Keep website acceptance, the matching vault revision and reassessment visible as three outcomes. Never credit a second login because a reuse group disappeared. Distinguish factor enrollment from recovery readiness. Let a person return to unfinished work without repeating a site change, setup or reveal.

**Dependencies.** Read the eligible login from 005 and current revision from 006. Use 009 and 010 for lost authority and interruptions. P21.1 can receive a dashboard return and P13.4 can receive service codes. Neither permits a wider action. Leave S08 automation outside these decisions.

**Before wider use.** Require a verified destination, supported client, authorized record and usable result source. If navigation data cannot be isolated, offer only manual navigation. Never collect authentication input for an assistant. Keep item-level results out of locked views and alerts.

[Review all 216 combinations](../../../specs/012-mobile-security-fixes/deferred-beta.md) · [Joint decisions](../../../requirements/mobile-deferred-beta.md#decisions) · [Source coverage](coverage.md)

The examples refine existing scenarios. They leave the selected clients, acceptance counts and implementation tasks unchanged.

<!-- deferred-beta:end -->
