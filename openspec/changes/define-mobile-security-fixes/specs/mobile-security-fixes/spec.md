## Purpose

Define how openPass handles security dashboard and guided fixes on mobile. An owner needs to see which account still needs attention when the site and the saved item disagree.

## ADDED Requirements

### Requirement: P21 Security overview

openPass SHALL give the owner a scoped security review of accessible logins. Show a distinct total, the reasons for each finding and a next step. Keep incomplete checks separate from completed reviews and unresolved changes separate from fixes.

#### Scenario: P21-01 Count affected accounts

- **WHEN** the owner opens Security dashboard from Quick access
- **THEN** openPass SHALL show the selected scope, time of the last check, eligible login count, distinct affected total and counts for compromised, reused and weak passwords, missing 2FA and website recovery readiness.
- **AND** count each stable login identity once per applicable category and once overall. With counts of 1, 4, 1, 2 and 2 spread across six affected logins, show six in the summary and six rows in the combined review.

#### Scenario: P21-02 Inspect a finding

- **WHEN** the owner selects an affected login from a category, priority action or combined list
- **THEN** openPass SHALL identify its service, account and source vault, explain every applicable reason without showing secrets, and offer the appropriate guided action for the selected finding.
- **AND** preserve the originating review and return to the latest authorized results. Viewing a finding or cancelling a fix leaves its status unchanged.

#### Scenario: P21-03 Handle incomplete checks

- **WHEN** a check fails, is unavailable or has no current result
- **THEN** openPass SHALL identify incomplete coverage, distinguish earlier known findings from fresh results, show the last successful check time when known and offer a retry when possible. Never send raw vault passwords to a reporting service.
- **AND** distinguish unknown status, no eligible logins, all locked and a completed review with no findings. A failed check cannot clear a known finding or support an all-clear message.

#### Scenario: P21-04 Choose a vault scope

- **WHEN** the owner chooses All unlocked vaults or a single unlocked vault
- **THEN** openPass SHALL recompute the priority action, affected identities, counts and reuse groups using only active, permitted logins in that scope. Exclude restricted, archived and trashed records.
- **AND** compare passwords only where authorized. A narrower selection cannot reveal an excluded match or resolve the finding in another scope. Preserve the ordinary Personal item search scope.

#### Scenario: P21-05 Prioritize a compromised password

- **WHEN** an eligible password has a known breach match
- **THEN** openPass SHALL prioritize review of that login, explain what matched without exposing the password and avoid claiming the account was accessed. Offer the compromised password flow or resume its interrupted save.
- **AND** launching this dashboard does not enable live breach monitoring or authorize sending a credential to another service.

#### Scenario: P21-06 Group reused passwords

- **WHEN** the owner opens Reused passwords
- **THEN** openPass SHALL list authorized accounts by matching password group, show separate group and login counts and keep each login independently selectable. Never expose a password or comparison value.
- **AND** after a confirmed change to one of two matching logins, reassess both. Retire the pair if reuse ends, keep other findings and credit only the changed login with an update.

#### Scenario: P21-07 Explain weak passwords

- **WHEN** the owner opens Weak passwords
- **THEN** openPass SHALL name a reason such as short length or a predictable pattern without quoting the value. Offer a stronger replacement through the existing guided change and generator.
- **AND** if a login is also compromised or reused, show the other reasons on the same review. A candidate alone cannot close any finding.

#### Scenario: P21-08 Separate missing and unknown protection

- **WHEN** the owner opens Missing 2FA
- **THEN** openPass SHALL count only accounts known to support two-factor authentication where protection is confirmed off. Show unknown status separately with a way to check at the service. Distinguish unsupported accounts and owner-reported external protection.
- **AND** absence of a code in openPass is insufficient evidence. Route confirmed gaps to setup with openPass or a separate authenticator and keep recovery-code storage a separate decision.

#### Scenario: P21-09 Inspect recovery readiness

- **WHEN** the owner opens Recovery readiness
- **THEN** openPass SHALL flag supported services with two-factor protection and a missing, exhausted or nearly exhausted recovery set. Identify the final unused code by count alone and offer saving or replacing the set for that specific login.
- **AND** distinguish saved sets, externally held sets reported by the owner, unavailable codes and unknown readiness. Keep website recovery separate from the openPass Emergency Kit and show no code values.

#### Scenario: P21-10 Reconcile a change

- **WHEN** the owner returns after an attempted fix
- **THEN** openPass SHALL recheck authority, login identity, revision and applicable evidence before updating totals. For a password change, require site acceptance, a confirmed vault update and reassessment before crediting progress.
- **AND** if the site accepted a change but saving is uncertain, retain a pending finding and a resume action. Reconcile before retrying. Never replace another login or clear unrelated findings.

#### Scenario: P21-11 Remove inaccessible findings

- **WHEN** a contributing vault locks, permission is withdrawn or the account session ends
- **THEN** openPass SHALL immediately remove affected rows, group relationships, names, counts, pending action views and feedback. Reject late results and recompute the combined view only from remaining authorized data.
- **AND** close a narrowed review if its selected vault becomes unavailable. Require explicit selection to broaden it. With no remaining access, show a protected view without findings. A still-verified phone cannot expose the review.

#### Scenario: P21-12 Review privately and accessibly

- **WHEN** the owner uses large text, keyboard navigation or a screen reader
- **THEN** openPass SHALL label the active scope, status, distinct total, category counts and actions in text. Make rows distinguishable by service, account and vault. Restore focus to the caller or an accessible fallback after dismissing a sheet or retiring a result.
- **AND** keep secrets and protected findings out of announcements outside the review, notifications, telemetry and persisted navigation. Do not rely on color alone to convey risk or readiness.

#### Scenario: P21-13 Build the response checklist

- **WHEN** the owner chooses Secure my accounts on a breach alert or returns from incident history
- **THEN** openPass SHALL open the same incident with its report date, affected login, permitted vault, reason for each suggested action and applicable count. Distinguish a service match, confirmed exposure and an account linked only by reuse. Let the owner choose the next step.
- **AND** add or reopen only steps justified by new evidence. Keep independent results. Viewing a report, starting the plan or opening a linked service authorizes no updates.

#### Scenario: P21-14 Confirm each password change

- **WHEN** the owner selects the affected login or a different login that reused its password
- **THEN** openPass SHALL bind the step to the saved destination, account, vault and revision. Reuse the one-login flow. Let the owner handle sign-in, challenges and website submission. Offer the separate saved update only after the intended site accepts the change.
- **AND** count one verified result only after checking the saved revision and the fix. Preserve unresolved outcomes for reconciliation. Never repeat a submission to discover its result, replace a newer edit, reuse the generated password or close a second login by association.

#### Scenario: P21-15 Revoke selected service sessions

- **WHEN** the owner reviews active sessions for the service named in the alert
- **THEN** openPass SHALL identify the service and account, distinguish the current session, and show the selected devices before the owner confirms sign-out with the provider. Cancel without ending any sessions. Leave other accounts and openPass sessions untouched.
- **AND** mark each confirmed end once. Keep unknown results pending and recheck without resending the request. Keep the step open until all relevant sessions are accounted for. Label owner recognition or a manual report separately from provider evidence. Never infer revocation from a password change.

#### Scenario: P21-16 Review two-factor and recovery settings

- **WHEN** the owner checks sign-in factors and recovery options for the selected service
- **THEN** openPass SHALL show what needs review without asking for a one-time code, setup secret or recovery code in this checklist. Ask the owner to confirm recognized working methods and control of recovery options separately. Label that result as owner-confirmed.
- **AND** route missing protection, unfamiliar factors and exposed or missing recovery codes to the appropriate provider setup, recovery or replacement flow. Keep follow-up open until resolved. Require a reason before excluding an inapplicable review and let the owner reinstate it.

#### Scenario: P21-17 Count applicable outcomes

- **WHEN** the owner opens the checklist, a step receipt or the response summary
- **THEN** openPass SHALL show completed and applicable totals in text alongside the progress ring. Credit each applicable action once and distinguish verified outcomes from owner confirmations. Keep partial, failed, deferred, unauthorized and uncertain actions open. Keep exclusions and their reasons visible outside both totals.
- **AND** offer the summary only when all applicable work is resolved. Retain the source notice and evidence, including any later correction. Completion is a record of the checklist, never an assurance of account safety.

#### Scenario: P21-18 Resume protected mitigation

- **WHEN** the owner pauses, sets a reminder, locks the vault, loses access or returns after an interruption
- **THEN** openPass SHALL keep the last confirmed outcome for each authorized step. Conceal details on access loss, clear transient selections, and recheck scope, current authority, original operation and saved revision before resuming. Return to the pending decision without reusing consent. Retry only the outstanding check after a confirmed save.
- **AND** keep protected details out of reminder text, navigation state and external announcements. Preserve progress across pause and dismissal. Announce step status and totals accessibly and return focus to the affected row or a safe fallback.

#### Scenario: P21-19 Find authorized incidents

- **WHEN** the owner opens Incident history from Breach monitoring or returns from a response
- **THEN** openPass SHALL show only currently permitted incidents from the selected unlocked scope. Group them by the latest material report date and show the service, date, notice state, response progress and last successful monitoring check. Provide All, Open and Closed views with distinct incident counts.
- **AND** keep unresolved actions in Open even when their alert is read, deferred or dismissed. Distinguish a completed response from a retraction with no applicable work. An empty history, a closed case or a paused monitor conveys no assurance of current coverage.

#### Scenario: P21-20 Trace the original disclosure

- **WHEN** the owner opens a report or its full history
- **THEN** openPass SHALL show the affected saved account and vault, source, incident period where known, original disclosure date, revisions and dated response events in one record. Distinguish a possible site match from confirmed personal exposure and separate provider evidence from owner confirmations.
- **AND** retain the prior checklist total at the time of each decision. Opening the report or comparing versions changes no mitigation outcome. A complete response stays available for review without launching another action.

#### Scenario: P21-21 Continue the original response

- **WHEN** the owner resumes an unfinished incident or follows an update into Screen 24C
- **THEN** openPass SHALL recheck current access, the applicable disclosure and the original response state. Show what remains and offer the next outstanding decision. Keep all unaffected receipts and restore the same incident on return. A pending external result offers a status check without repeating the change.
- **AND** require new consent for each consequential action. Preserve the history entry and progress if the owner backs out. On completion update the totals and move the incident out of Open once, keeping the source and response visible in Closed.

#### Scenario: P21-22 Apply a material update once

- **WHEN** a trusted source expands a previously dismissed or completed incident
- **THEN** openPass SHALL surface the revision on the existing record and compare the earlier scope, change date, added or invalidated work and preserved results. Reopen only affected steps. In the illustrated case the four completed actions still count and a new session review changes four of four to four of five.
- **AND** issue at most one generic notification per site and material revision when delivery is enabled. Keep the update discoverable in history regardless of delivery. A duplicate, older or immaterial report must not create another incident, alert, checklist entry or progress reset.

#### Scenario: P21-23 Retire superseded advice

- **WHEN** a trusted correction narrows an incident or withdraws the report
- **THEN** openPass SHALL show the prior and revised findings with the reason and date. Retire only obsolete recommendations, preserve completed changes and keep independent work open. In the correction example two of three becomes two of two because one unstarted step no longer applies.
- **AND** give no completion credit for retired work. If all advice is withdrawn, show Retracted and No action needed without claiming a successful response. Keep the source history and never reverse a prior password change or restore an ended session.

#### Scenario: P21-24 Separate alerts from outcomes

- **WHEN** the owner reads, dismisses, restores or defers an incident alert
- **THEN** openPass SHALL explain the effect before dismissal, allow cancellation and restoration from history, and show the scheduled reminder or its removal. Retain the actual checklist counts, exposure evidence and prior response events independently of inbox state.
- **AND** leave unfinished steps discoverable. Clearing a reminder or restoring an alert cannot mark work complete or resubmit an action. Distinguish progress and notice state with words as well as icons and restore focus to the changed row or a permitted fallback.

#### Scenario: P21-25 Protect incident history

- **WHEN** a notification arrives, the vault locks or the owner loses permission while reviewing an incident
- **THEN** openPass SHALL keep external notification text generic and exclude incident, account, service, credential and recovery details from navigation parameters, diagnostics and external reports. Remove protected rows, counts, dialogs and announcements from view on loss of access and clear transient selections.
- **AND** recheck authorization before showing history after unlock. If the incident is no longer available, show only a permitted destination without revealing which account or record was removed. Never treat a notification tap or unlock as approval to resume an external action.

#### Scenario: P21-26 Hold a previously eligible report

- **WHEN** a known incident becomes ineligible or disappears from a complete catalog refresh
- **THEN** openPass SHALL mark source review required, keep its protected history and resolved steps, suppress new actionable alerts and show incomplete coverage. A partial refresh alone cannot retire a report or establish an all-clear.
- **AND** The review SHALL give the last successful check time when known, suspend advice based solely on this report and leave ordinary manual care available.

#### Scenario: P21-27 Reopen only affected steps

- **WHEN** a held incident receives an older report followed by a newer eligible material revision
- **THEN** openPass SHALL ignore the stale result, reconcile the newer revision against the same case and current authorized scope and reopen only new or invalidated work. A pending password save resumes at its original receipt.

### Requirement: P22 Compromised passwords

openPass SHALL guide the owner through replacing a compromised password on the intended website and updating exactly one saved login. Keep the generated draft, website result, vault revision and security recheck distinct. Keep unresolved work visible without exposing a password. The optional navigation assistant in P22-13 through P22-24 also serves the reused and weak password workflows in P23 and P24.

#### Scenario: P22-01 Complete a change

- **WHEN** the owner starts on the dashboard, generates a replacement and visits the verified site
- **THEN** openPass SHALL allow an intentional fill, wait for evidence or explicit owner confirmation of site acceptance, offer one reviewed openPass update and recheck that saved revision before counting it complete.
- **AND** identify the current step in text and show separate outcomes for the website, the vault and the recheck.

#### Scenario: P22-02 Handle rejection

- **WHEN** the site rejects the generated password or the owner leaves before submitting a change
- **THEN** openPass SHALL keep the original revision and finding, explain any reported site rule and offer a new draft. The owner can discard an unused draft without affecting the account or saved login.
- **AND** for a sample requirement of 24 characters, offer a fresh candidate meeting that minimum. Retire the prior fill approval. Require fresh confirmation before filling and a separate website submission.

#### Scenario: P22-03 Recover from interruption

- **WHEN** the website has accepted the change but a vault save reply is missing
- **THEN** openPass SHALL preserve a pending finding and reconcile the original operation, item and revision before retrying. If that operation already committed, use its receipt and proceed to reassessment without writing again.
- **AND** allow one deliberate retry of the same update only after confirming it did not commit and its preconditions still hold. An indeterminate result stays pending. A newer revision alone cannot prove success.

#### Scenario: P22-04 Bind the change to one login

- **WHEN** the owner selects Change password on a compromised login or resumes a pending change from the security overview
- **THEN** openPass SHALL show the service, account, source vault and saved website and retain the selected login identity, revision, finding and authorized return scope.
- **AND** resume existing unresolved work before generating a replacement. A similarly named account, a matching password or another login on the same site cannot become the destination.

#### Scenario: P22-05 Generate a replacement

- **WHEN** the owner adjusts length, character groups or look-alike exclusions, regenerates, reveals or copies the proposed password
- **THEN** openPass SHALL follow the shared generator constraints and active site rules. Start Random at 20 characters when permitted. Require an enabled group, retain allowed settings on regeneration and replace only the draft.
- **AND** mask the sample initially and after regeneration. End an explicit reveal within 20 seconds or sooner on dismissal or loss of access. Follow clipboard policy. Neither preview nor copy fills a form, creates history or changes a saved password.

#### Scenario: P22-06 Check the website and form

- **WHEN** the owner opens the site or the destination, account, frame, fields or saved revision changes before fill
- **THEN** openPass SHALL match the approved origin and intended account, verify the change form and check current access. Opening the website alone releases no values.
- **AND** block an unverified origin, an ambiguous field map, a changed form, stale revision or withdrawn permission. Explain the problem and offer a fresh start from the saved destination without transferring prior consent.

#### Scenario: P22-07 Confirm one fill

- **WHEN** the owner chooses Fill with openPass on a matched password change form
- **THEN** openPass SHALL identify the destination, account, vault and proposed fields before requesting an authorized confirmation. Fill the saved password only into the current field and the same new draft into both replacement fields for the reviewed form.
- **AND** allow an authorized alternative to fingerprint confirmation. Cancel releases nothing. Keep filled values masked, leave Save changes to the owner and never treat filling as proof of submission or acceptance.

#### Scenario: P22-08 Resolve an unknown website result

- **WHEN** the owner submits on the website but openPass lacks reliable confirmation
- **THEN** openPass SHALL distinguish uncertainty from rejection, ask the owner to check the website and offer explicit confirmation only for a change the owner knows succeeded.
- **AND** keep the vault unchanged and the finding unresolved while uncertain. Offer a way to resume the check or recover the website account. Redirects, elapsed time or returning to openPass alone do not confirm success.

#### Scenario: P22-09 Approve a single vault update

- **WHEN** site success is confirmed and the owner reviews the matching login in openPass
- **THEN** openPass SHALL display the service, account, vault, current revision and masked password change. Only Update openPass authorizes the reviewed write. Recheck authority and revision and apply the password alone exactly once.
- **AND** preserve username, two-factor settings, unrelated fields and other logins. Prevent duplicate submission. A competing update blocks overwrite and requires review. Finish later returns to a pending finding without writing.

#### Scenario: P22-10 Protect pending work

- **WHEN** a password change is deferred, the vault locks or the owner returns after an interruption
- **THEN** openPass SHALL clear visible secrets and transient form permissions. Resume only after checking the owner, vault access, original login, operation and revision. Keep a recoverable replacement separate from the active password and unavailable for ordinary sign-in before approval.
- **AND** offer deferral only with a protected way to resume. If the draft expired or is unavailable, reconcile outstanding writes first and guide the owner to website recovery when needed. Never generate a substitute for an already accepted password or present the old one as confirmed current.
- **AND** Unsubmitted candidates SHALL remain transient. For a submitted or uncertain change across P22, P23 and P24, the only resumable candidate SHALL be an encrypted draft on the original device, bound to the account, vault, login, revision, origin and operation. The client SHALL show its expiry, no later than 24 hours after the owner first authorized the change. Reopening cannot extend it.
- **AND** The client SHALL exclude the draft from fill suggestions, history, sync, backup, export and assistant context. On sign-out, loss of authority, removal, travel exclusion, expiry or confirmed completion it SHALL discard the candidate and retain at most a permitted non-secret reference for reconciliation.

#### Scenario: P22-11 Recheck and refresh the dashboard

- **WHEN** the selected password update has a confirmed receipt
- **THEN** openPass SHALL recheck that revision and recompute the affected findings and reuse groups within the authorized scope. If the check fails, show Saved, check pending and retry only the assessment. If the match persists, retain the finding.
- **AND** in the reviewed example, changing Dropbox from revision 1 to 2 clears its breach match and ends its pair with Amazon. Only Dropbox receives an update. The distinct affected total falls from six to four after reassessment.

#### Scenario: P22-12 Keep the workflow private and accessible

- **WHEN** the owner uses a screen reader, keyboard, enlarged text or a narrow screen or loses the active session
- **THEN** openPass SHALL label the current step, generator controls, destination, confirmation and recovery choices. Communicate failures and outcomes in text, restore focus on cancellation and avoid automatically announcing any password.
- **AND** keep secrets out of diagnostics, notifications, persisted navigation and dashboard summaries. On access loss, dismiss protected views, reject late actions and withhold account-specific details until access is reestablished.

#### Scenario: P22-13 Choose assisted navigation

- **WHEN** the owner selects the password assistant from a compromised, reused or weak password finding
- **THEN** openPass SHALL show the service, saved destination, account, vault, scope and planned handoffs. Require a deliberate start for each login and retain the manual path. A standalone user can complete the flow without linking openWallet.
- **AND** Restrict assistance to the selected login and current change. A device verification, dashboard entry or previous login grants no navigation, fill or submission consent.

#### Scenario: P22-14 Prefer a verified destination

- **WHEN** the owner opens the selected service
- **THEN** openPass SHALL prefer a checked direct route, then the service’s supported password change link, then a reviewed route for the exact destination. Validate redirects and any app association before proceeding. Use the verified website or manual navigation if a route is missing or stale.
- **AND** If a direct route works, continue without sharing navigation data with AI. Never infer that a website is trustworthy from the route suggestion itself.

#### Scenario: P22-15 Keep sign-in with the owner

- **WHEN** the destination requires sign-in, renewed authentication or a different identity provider
- **THEN** openPass SHALL pause AI observation and actions before authentication. Keep sign-in in the trusted browser or app. Offer a matching saved login only through the usual owner-approved sign-in controls.
- **AND** Wait for confirmed sign-in and recheck the intended account and destination after return. Stop for an unexpected account, identity provider or unverified return.

#### Scenario: P22-16 Hand CAPTCHA to the owner

- **WHEN** a human verification challenge appears at any stage
- **THEN** openPass SHALL show Your turn and AI paused, identify the requesting site and let the owner complete the challenge directly there. Keep challenge contents and responses outside AI. Never attempt to solve, outsource or bypass the challenge.
- **AND** Allow pause or exit. A tap, cancellation, timeout or return to the assistant does not establish success. Wait for the expected service to confirm the challenge.

#### Scenario: P22-17 Hand two-factor authentication to the owner

- **WHEN** the website requests a second factor, including after a CAPTCHA or a password submission
- **THEN** openPass SHALL keep AI paused and let the owner use the site or trusted authenticator. Never request an authentication code, passkey or recovery secret in the assistant. Never approve a prompt on the owner’s behalf.
- **AND** Continue only after the expected service confirms the step for this account. A denial, unexpected prompt or expired challenge cannot trigger a fill, save or automatic retry.

#### Scenario: P22-18 Limit menu assistance

- **WHEN** a verified password setting is unavailable and the owner is offered Find settings with AI
- **THEN** openPass SHALL explain the purpose and data boundary and request permission for this site and login. Offer I’ll navigate without penalty. Limit any AI input to permitted, redacted navigation labels and safe control roles.
- **AND** Exclude page captures, personal identifiers, field values, passwords, challenges, tokens, cookies and session data. If safe isolation is unavailable, leave AI off and offer the manual path.

#### Scenario: P22-19 Review the suggested path

- **WHEN** the assistant returns a suggested route or encounters untrusted page instructions
- **THEN** openPass SHALL show the intended service and menu path for review. Treat page text and model output as untrusted suggestions. Permit only navigation toward this service’s password settings after the owner chooses to proceed.
- **AND** Stop on an unexpected origin, unsafe action, ambiguous form or uncertain route. Block fills on a mismatch and offer a checked return or manual navigation. No instructions on the page can expand authorization.

#### Scenario: P22-20 Separate navigation from the change

- **WHEN** the owner reaches the password change form through any route
- **THEN** openPass SHALL end AI access before preparing a password. Use the common generator and confirm the exact account, destination and fields for one fill. The owner submits the change on the service.
- **AND** A changed destination, account, form or draft invalidates the previous fill approval. Never submit automatically or reveal either password to AI.

#### Scenario: P22-21 Require website acceptance first

- **WHEN** a site rejects a replacement, gives an unclear result or reports success
- **THEN** openPass SHALL keep the saved login unchanged until trusted confirmation or the owner’s explicit verification of acceptance on the intended service. Offer a new draft on rejection and a pending check or recovery on uncertainty.
- **AND** A navigation result, completed challenge, submitted form or AI interpretation alone cannot authorize an update. Show the selected login and expected revision for a separate Update openPass decision.

#### Scenario: P22-22 Pause skip and resume

- **WHEN** the owner pauses, skips, switches accounts or leaves a change unfinished
- **THEN** openPass SHALL stop assistance immediately and show the current status without credit. Return to the checklist without starting another site. Recheck the original account, authority, website state and revision before resuming.
- **AND** Before submission, allow cancellation without a save. After possible submission, keep the result pending until reconciled. After site acceptance, preserve the protected recovery path from P22-10 without replaying the website change.

#### Scenario: P22-23 Count one confirmed update

- **WHEN** the owner returns to progress after a save attempt
- **THEN** openPass SHALL count a login once only after website acceptance, one matching vault receipt and successful reassessment. Reconcile missing replies first, block conflicting revisions and retry only a failed check when a write already succeeded.
- **AND** In the sample, changing Dropbox credits one of four even when its match with Amazon ends. Leave Amazon individually selectable. Completing all four changes keeps unrelated findings on the dashboard.

#### Scenario: P22-24 End access and announce handoffs

- **WHEN** the owner uses assistive technology or the session, site permission or vault access changes
- **THEN** openPass SHALL identify who controls each step, explain why the assistant paused and announce changes in progress using text. Preserve a reachable cancel action and restore focus after returning. Never announce secrets.
- **AND** On lock, sign-out or withdrawal, stop navigation, hide protected content, invalidate stale approvals and ignore late assistant replies. Exclude private page and account data from reports, saved navigation and diagnostics.

#### Scenario: P22-25 Warn before an unresumable change

- **WHEN** the current device lacks protected storage for an interrupted change
- **THEN** openPass SHALL explain the limitation before leaving the flow, withhold any promise of a saved draft and let the owner cancel or choose an explicit manual path. Never persist the candidate as an active login just to retain it.

#### Scenario: P22-26 Resume only the original pending change

- **WHEN** the owner unlocks the same device before the deadline after a website submission
- **THEN** openPass SHALL resolve the original operation, current permission, login, revision and origin before showing any recovery choice. Require acceptance evidence and a distinct vault decision. A status lookup failure or conflict blocks a write.
- **AND** After unlock the client SHALL offer a password-free reminder with the original deadline. Resuming SHALL NOT repeat the website submission.

### Requirement: P23 Reused passwords

openPass SHALL let an owner review matching passwords and change one login at a time. Track confirmed updates to the original checklist independently from the current number of matching logins in the authorized scope.

#### Scenario: P23-01 Group affected accounts

- **WHEN** the owner opens Reused passwords from the security dashboard
- **THEN** openPass SHALL group distinct saved logins by exact password equality within the chosen unlocked vaults. Show the number of matching groups and affected logins separately. Distinguish accounts on the same service by account and vault.
- **AND** Never display a shared password, a hint derived from it or any comparison value. Use a review label such as Group 1.

#### Scenario: P23-02 Work through the checklist

- **WHEN** the owner chooses any unfinished login in a group
- **THEN** openPass SHALL offer the single-login flow from Screen 23 for that account alone. Generate a fresh replacement, verify the website, require a deliberate fill and website submission, then request a separate update to the selected saved login.
- **AND** Never reuse a replacement, draft or approval for a second login. Do not offer a bulk change or start the next site automatically.

#### Scenario: P23-03 Recalculate remaining work

- **WHEN** a confirmed change leaves fewer than two eligible logins using the original password
- **THEN** openPass SHALL retire the live match after reassessment. Keep each unchanged member distinct from an updated member in the original checklist. Offer to change the last original individually and preserve outstanding warnings.
- **AND** In the sample, changing only Dropbox leaves Amazon unchanged. The checklist reads 1 of 4 updated, while Reused passwords reports 2 matching logins in 1 group.

#### Scenario: P23-04 Choose a group and login

- **WHEN** the owner opens a group with overlapping findings
- **THEN** openPass SHALL identify each service, account, source vault and status. Recommend a login with known exposure before one with only a reuse warning. Let the owner choose another eligible login, return to all groups or resume pending work.
- **AND** For the sample, Dropbox and Amazon belong to Personal. Gmail in Family and Microsoft in Opensoft form a different pair. No login gets a second checklist entry because of another finding.

#### Scenario: P23-05 Cancel or reject one change

- **WHEN** the owner discards a draft before submission, declines a fill or encounters a different destination or a rejected password
- **THEN** openPass SHALL leave the saved login, other accounts and progress unchanged. Block filling an unmatched target. Let the owner retry with the site’s requirements or return to the same checklist.

#### Scenario: P23-06 Resume an unfinished change

- **WHEN** the website result is unclear or the owner leaves after the site accepts a password but before the vault update is confirmed
- **THEN** openPass SHALL show the pending state on that login without advancing its count. Require confirmation of the site outcome before saving. Check the original login, permission and revision before resuming a protected draft.
- **AND** Allow another member to be handled independently. Preserve the first pending action even when its original match ends. If the replacement is unavailable, direct the owner to website recovery.

#### Scenario: P23-07 Reconcile one revision

- **WHEN** a vault response is interrupted, a revision conflicts or the security recheck cannot finish
- **THEN** openPass SHALL check the original operation before retrying. Accept a matching receipt once, offer a retry only for a confirmed missing write and stop for a competing revision. A saved login awaiting a recheck offers only the check.
- **AND** No duplicate reply, repeated tap or return from the website may count the login twice.

#### Scenario: P23-08 Count confirmed changes

- **WHEN** the website change, the corresponding saved revision and a successful security recheck agree
- **THEN** openPass SHALL credit that login once in its group and overall totals. Recompute matches for all permitted members. Keep a remaining or newly detected match visible and distinguish a successful save from resolution.
- **AND** With three matching logins, one successful unique replacement leaves two matching logins and one update. Subsequent changes do not change the original denominator just because a match ends.

#### Scenario: P23-09 Continue across groups

- **WHEN** the owner finishes one group, leaves the checklist or returns through the dashboard
- **THEN** openPass SHALL show completed, unchanged and pending members in the selected scope. Offer the next unfinished group by choice and resume from current authorized records without replaying a fill or save.
- **AND** Keep a route back to unfinished work even if no current matches remain. Reconcile changes made elsewhere before showing progress.

#### Scenario: P23-10 Apply the vault scope

- **WHEN** the owner filters to one vault, locks a vault, signs out or loses permission during a change
- **THEN** openPass SHALL recompute the visible groups and counts using authorized unlocked records only. Remove withdrawn details, dismiss affected confirmations, clear visible drafts and reject late results. Never imply that a smaller scope fixed a match.
- **AND** Show No groups in this view for an empty comparison and Vaults locked if no vault is available. Require fresh authority to reopen protected work.

#### Scenario: P23-11 Finish and return to security

- **WHEN** the owner reviews the last group and returns to the dashboard
- **THEN** openPass SHALL report all logins updated only after every included login qualifies for credit. Report no remaining matches only after a complete in-scope comparison finds none. Keep unrelated concerns, unknown results and pending work visible independently.
- **AND** In the complete four-login example both reuse groups close. Two missing 2FA findings and two recovery findings still need attention.

#### Scenario: P23-12 Communicate progress privately

- **WHEN** the owner navigates groups and interruptions by touch, keyboard, screen reader or enlarged text
- **THEN** openPass SHALL provide text equivalents for every badge, progress ring and action. Announce the affected login and updated count on confirmation and restore focus to the originating row or heading. Keep controls readable at narrow widths.
- **AND** Keep passwords, comparison values and group membership out of diagnostics, notifications and saved navigation state. Never announce a password automatically.

### Requirement: P24 Weak passwords

openPass SHALL explain why a login is weak, offer compatible replacement choices, guide the website change and count only confirmed saved updates that pass reassessment.

#### Scenario: P24-01 Choose a stronger replacement

- **WHEN** the owner opens a weak login from the dashboard
- **THEN** openPass SHALL show actionable reasons without quoting the password, compare generated random and passphrase choices and flag choices that fail site constraints.

#### Scenario: P24-02 Keep pending work visible

- **WHEN** the site rejects a candidate, the user cancels or the vault update is interrupted
- **THEN** openPass SHALL keep the finding open, distinguish site rejection from pending storage and avoid counting a generated candidate as a fix.

#### Scenario: P24-03 Confirm progress

- **WHEN** the changed revision is saved and reassessed
- **THEN** openPass SHALL update only the affected login and show completed and remaining counts. Keep a still-weak replacement in the list.

#### Scenario: P24-04 Explain a finding privately

- **WHEN** the owner selects a login in Weak passwords
- **THEN** openPass SHALL identify the service, account and source vault. Explain the detected reasons in plain language, such as short length, repetition, a familiar phrase with a date or a name with a sequence. Recommend an actionable alternative without quoting the password, matching text or a recognizable fragment.
- **AND** keep the current password hidden. Use a text label alongside any visual indicator. Distinguish weakness from evidence of exposure, reuse and missing two-factor authentication. Count one login even if several reasons apply.

#### Scenario: P24-05 Compare compatible drafts

- **WHEN** the owner generates or adjusts a replacement
- **THEN** openPass SHALL reuse the Screen 12 random password and passphrase controls. Start Random at 20 characters with all four groups enabled and look-alikes excluded. Start Passphrase at four words with hyphens, capitalization and two trailing digits. Respect stricter applicable rules and keep both sets of controls independent.
- **AND** mask a new draft after any change. Reveal only the draft on request. Explain incompatible choices beside the controls and block use while incompatible. A site accepting a format cannot itself establish strength. Switching modes, copying, regenerating or discarding gives no progress credit.

#### Scenario: P24-06 Change the intended website first

- **WHEN** the owner chooses a compatible draft and opens the saved website
- **THEN** openPass SHALL use the selected login and verified destination. Leave sign-in, CAPTCHA and second factors with the owner. Recheck origin, active account, form, permissions and saved revision before a separately approved one-time fill. Block a mismatch or changed target. Leave website submission to the owner.
- **AND** treat a rejection as unchanged. Show any new constraint and require fresh approval after regeneration. If the result is unknown, keep the original operation pending, offer outcome review or recovery and prevent a vault replacement until the site change is confirmed.

#### Scenario: P24-07 Resume a pending saved update

- **WHEN** the website accepted a replacement and the owner returns to openPass now or later
- **THEN** openPass SHALL identify the exact login and vault, keep the active saved password intact until separate approval, and offer a protected pending update. Check current authority, login revision and original operation before retrying an interrupted save. Reconcile an already committed change without writing again.
- **AND** preserve newer edits and direct the owner to review a conflict. If the draft is unavailable, offer recovery without guessing the password or repeating website submission. A pending login resumes its existing decision before another replacement can begin.

#### Scenario: P24-08 Reassess the saved revision

- **WHEN** the selected login has a confirmed new vault revision
- **THEN** openPass SHALL check that revision for weakness and refresh related findings independently. If checking fails, show a pending check and retry only that check. Keep a still-weak revision actionable without counting it as fixed.
- **AND** credit the login once after a confirmed site change, a matching saved update and a passed reassessment. Show those outcomes separately. A different login leaving a reuse group cannot count as another password change.

#### Scenario: P24-09 Track the selected review

- **WHEN** the owner defers a login, changes the vault filter, views progress or returns to Security
- **THEN** openPass SHALL show distinct eligible logins in the authorized review, with updated, outstanding and pending counts consistent across the list and dashboard. Keep deferred and pending work outstanding. A filter change or loss of access cannot earn progress.
- **AND** allow inspection of completed results without repeating a change. Show completion only when every applicable login in the selected review is resolved. Distinguish an empty or incomplete review from completion. Retain unrelated security findings.

#### Scenario: P24-10 Protect the change across interruptions

- **WHEN** the owner cancels a confirmation, locks the vault, leaves the app or loses permission
- **THEN** openPass SHALL cancel an outstanding fill approval without submitting or saving. On lock or loss of access, conceal credentials and findings, remove unsubmitted drafts from view and retain only authorized protected recovery state. Recheck access and current scope before resuming. Unlock alone cannot authorize a fill, site submission or vault write.
- **AND** label generator controls, status and counts for assistive technology, announce the result without credentials, and return focus to the selected item or a permitted fallback. Keep password values and matching fragments out of history, diagnostics, notifications and navigation state.

#### Scenario: P24-11 Retire an expired replacement

- **WHEN** a pending change reaches its original deadline, loses authorization or encounters an untrusted clock
- **THEN** openPass SHALL discard the private candidate, reconcile any confirmed save and otherwise offer an account-specific site check or recovery. Do not count progress, resubmit to the website or generate a substitute based on expiry alone.

### Requirement: P25 Missing two-factor protection

openPass SHALL guide supported accounts through two-factor enrollment with openPass or an external authenticator, distinguish confirmed gaps from unknown status and track protection separately from recovery readiness.

#### Scenario: P25-01 Choose setup

- **WHEN** the owner opens a missing protection finding
- **THEN** openPass SHALL explain provider steps, support QR scanning and same-phone manual entry and offer a manual route if camera access is denied. Unknown site support is separate from confirmed absence.

#### Scenario: P25-02 Verify and protect recovery

- **WHEN** the owner enters a generated code at the provider
- **THEN** openPass SHALL wait for provider success or an explicit owner confirmation, save the selected configuration and offer recovery-code storage separately. Rejected or cancelled setup stays unfinished.

#### Scenario: P25-03 Use an external authenticator

- **WHEN** the owner chooses another authenticator
- **THEN** openPass SHALL record external protection only after confirmation, label self-reported status, store no external seed and show remaining accounts independently.

#### Scenario: P25-04 Count only confirmed gaps

- **WHEN** the owner opens Missing 2FA or changes the vault filter
- **THEN** openPass SHALL include only eligible, authorized logins confirmed to support 2FA and confirmed to have it turned off. Preserve one place per affected login in the review as setup progresses. Distinguish a pending decision from a confirmed off status.
- **AND** separate unknown, unsupported and previously reported external methods from the starting count. A missing code in openPass does not establish a gap. Keep deferred work outstanding. Filtering, locking or losing access cannot earn credit. An empty selection with an unknown login SHALL offer a check at the service without claiming completion.
- **AND** The summary SHALL distinguish unknown status from a confirmed gap in accessible text, including when a filter changes.

#### Scenario: P25-05 Guide setup for one account

- **WHEN** the owner chooses a login in the review
- **THEN** openPass SHALL identify the service, account and vault throughout setup. Explain that openPass can keep the code with the password and another authenticator keeps it separate. Offer either method without requiring a wallet. Guide the owner to security settings from a validated saved destination or provide manual directions.
- **AND** leave sign-in, challenges and website submission to the owner. Stop on an account or destination mismatch. Allow deferral and a change of method before pairing. A visit to settings or a return to the app SHALL NOT enable protection or overwrite an existing method.

#### Scenario: P25-06 Pair with a scan or a setup key

- **WHEN** the owner chooses openPass as the authenticator
- **THEN** openPass SHALL reuse P13 for scanning a setup QR on another screen or entering a masked setup key on this phone. Request camera access for scanning only. Stop capture on exit or completion. Offer manual entry without screenshots if access is refused. Never retain frames, open scanned URLs or read the clipboard without a deliberate request.
- **AND** validate the candidate locally. Reject invalid or unsupported formats and block mismatched accounts. Show the issuer, account, vault and code format for review before generating a first code. Neither scan nor key entry SHALL save a factor or advance progress.

#### Scenario: P25-07 Confirm the first code

- **WHEN** the owner reviews the account and requests a time-based code
- **THEN** openPass SHALL mask the first code and require a deliberate reveal or copy. Preserve leading zeros. For the six-digit, 30-second profile pause Copy and any fill during the final five seconds. Refresh without replaying the action. Let the owner enter and submit the code on the service.
- **AND** keep rejection unfinished and offer account and clock checks followed by a fresh attempt. Require service acceptance or an explicit owner report of acceptance and a separate save decision. Identify the evidence source. Merely revealing, copying or submitting digits SHALL NOT establish success.

#### Scenario: P25-08 Reconcile a pending setup

- **WHEN** the website may have enabled 2FA but the local outcome is uncertain
- **THEN** openPass SHALL advise the owner to keep the service session open and retain another recovery option. Recheck the authorized login, account, writable vault and revision before committing an approved setup. Preserve a newer edit. Reconcile a missing save reply against the original operation before retry and record a committed change at most once.
- **AND** keep the setup pending without credit until resolved. On return, check the site or the original save before enrolling again. If the key was discarded, offer service recovery or a fresh setup after confirming the prior state. Never replay the website submission or infer the outcome from a timeout.

#### Scenario: P25-09 Keep an external method separate

- **WHEN** the owner selects a different authenticator app
- **THEN** openPass SHALL direct the owner to scan the website QR or enter the key in that app and submit its first code on the service. The external path SHALL NOT collect the setup key, QR, authenticator code or app credentials. Offer a return to setup or a way to leave the outcome unresolved.
- **AND** count only the selected login after the owner explicitly confirms the site enabled the method and the status is recorded. Label the result External and Reported by you. Do not represent the report as an independently checked factor or offer an openPass rotating code for it.

#### Scenario: P25-10 Track recovery separately

- **WHEN** either method has been recorded and the website issues recovery codes
- **THEN** openPass SHALL offer a separate decision to store the reviewed set on this login, report storage elsewhere or defer. Reuse P13 for one-at-a-time inspection, count, duplicate and empty entry checks and explicit encrypted saving on an authorized current revision. A reveal SHALL NOT consume a code. Record an outside report without codes or location.
- **AND** keep the 2FA result intact if recovery is deferred, rejected or cancelled. Offer Add codes from the completed login without repeating enrollment. Distinguish saved, reported and outstanding recovery in P26. Preserve any existing set on cancellation or failed save. Keep website recovery separate from the openPass Emergency Kit.

#### Scenario: P25-11 Protect progress and resume safely

- **WHEN** the owner leaves setup, returns to Security or loses vault access
- **THEN** openPass SHALL count a login once after confirmed site acceptance and a committed openPass factor, or after a recorded external confirmation. Retain the evidence label, remaining eligible count and independent recovery status. Update the corresponding dashboard finding only. Never imply that an unknown account is protected.
- **AND** hide revealed content on backgrounding. On cancellation, lock, sign-out or permission loss clear provisional secrets and stale approvals, ignore late callbacks and recheck authority before resuming. Retain only permitted non-secret pending status. Label controls and announce non-secret outcomes without reading countdown ticks. Exclude sensitive values from notifications, history, diagnostics and navigation state.

### Requirement: P26 Recovery readiness

openPass SHALL distinguish recovery readiness for each service from the openPass Emergency Kit, guide saving and replacing website codes for one selected login and track progress across eligible unlocked vaults.

#### Scenario: P26-01 Inspect readiness

- **WHEN** the owner reviews a login with missing or nearly exhausted recovery codes
- **THEN** openPass SHALL show the remaining count without values, offer protected saving of a reviewed set and flag the final unused code.

#### Scenario: P26-02 Replace a set

- **WHEN** the site issues replacement codes
- **THEN** openPass SHALL warn that the prior set may be invalid, stage the new set for confirmation and mark completion only after a verified save. On interruption identify unresolved status without exposing either set.

#### Scenario: P26-03 Record external storage

- **WHEN** the owner reports codes held elsewhere
- **THEN** openPass SHALL separate self-reported, saved, unsupported and outstanding accounts in progress and store no external codes or locations by default.

#### Scenario: P26-04 Scope the readiness review

- **WHEN** the owner enters Recovery readiness from Security or returns from setup
- **THEN** openPass SHALL aggregate distinct eligible logins across authorized unlocked vaults and allow a single-vault filter. Include services with 2FA enabled and known recovery-code support. Show each service, account and source vault. Distinguish two logins at the same service. Keep unknown status and unavailable codes separate from confirmed gaps.
- **AND** show the ready total, eligible count, saved sets, owner reports and outstanding work. In this design, at least two unused current codes recorded locally or a current confirmed outside backup qualify. One, zero, missing and unresolved local sets require attention. Exclude unknown and unsupported results from the denominator. An empty review or inaccessible vault SHALL NOT count as fixed.

#### Scenario: P26-05 Add a missing set

- **WHEN** the selected login has no saved recovery codes
- **THEN** openPass SHALL offer to add the current set, find codes in the account’s own security settings, report outside storage or defer. Keep the service, account and vault visible through the decision. Use a validated saved destination or manual instructions. Leave sign-in and challenges with the owner. Never ask the owner to paste codes into a dashboard message.
- **AND** accept deliberate typing or paste within the protected import flow. Do not read the clipboard automatically. Before submitting, reject empty and duplicate entries without echoing them, show the count and mask each code. Let the owner inspect one entry at a time. Cancel before any website change SHALL discard the draft without changing the login.

#### Scenario: P26-06 Replace at the service first

- **WHEN** the owner selects a final unused code, an exhausted set or optional early replacement
- **THEN** openPass SHALL show a warning before requesting any new codes. Explain that issuance may invalidate old copies, including printed copies. Verify the website and account. Leave the request to the owner on the service. A mismatch SHALL block the handoff and a visit alone SHALL NOT retire the saved set.
- **AND** flag confirmed or possible issuance as unresolved until checked. Advise keeping the website session open and retaining an independent copy. Prevent use of a possibly superseded set as current. The prior vault revision SHALL remain intact until a confirmed replacement. Leaving the flow SHALL NOT imply that the site restored old codes.

#### Scenario: P26-07 Commit only the reviewed set

- **WHEN** the owner confirms saving or replacing the reviewed recovery set
- **THEN** openPass SHALL recheck identity, write access, target vault, selected login, current revision and the reviewed set. Save that encrypted set on that login only. Preserve the password, 2FA method, unrelated fields and other logins. Decline stale or conflicting writes. Prevent duplicate writes on repeated confirmation.
- **AND** wait for a confirmed save before showing success, updating the unused count and recalculating readiness for that login. A new set starts with its own usage history. Do not carry used markers over from the retired set. Remind the owner to replace obsolete copies without displaying codes on the receipt.

#### Scenario: P26-08 Resolve interrupted changes

- **WHEN** the owner leaves after issuance, the website result is uncertain, a save reply is lost or another edit intervenes
- **THEN** openPass SHALL keep an unresolved status and distinguish a site check from a vault save check. Confirm which set is current before reacquiring and reviewing it. Offer service recovery when the current set is unavailable. Reconcile a missing reply against the original operation before retry. Never repeat the website request merely to resolve a vault save.
- **AND** preserve a newer edit and require fresh authority and explicit review against the latest revision before a new save. Count a previously committed save only once. Keep unresolved work outstanding until confirmed. Do not expose either set in the pending state.

#### Scenario: P26-09 Review an outside backup

- **WHEN** the owner selects Saved elsewhere or inspects a previous report
- **THEN** openPass SHALL require explicit confirmation that a current copy is accessible independently of this vault. Store only the reported status for the chosen login. Do not request codes, a storage location or a count. Label it Reported by you and keep it separate from confirmed openPass saves.
- **AND** allow the owner to withdraw a report after confirmation or replace it with a reviewed local save. Recalculate the affected login without double counting. Withdrawing SHALL NOT erase the external copy or change website settings. Unconfirmed reports and cancelled actions SHALL NOT earn credit.

#### Scenario: P26-10 Record use without consuming a preview

- **WHEN** the owner opens a saved recovery code
- **THEN** openPass SHALL reuse the P13 protected view, allow one selected code to be revealed or copied on request and keep all others masked. Neither reveal nor copy nor dismissal changes the count. Ask whether the site accepted that specific code. Only confirmation on the matching current set SHALL mark it used once.
- **AND** leave the count unchanged on cancellation, stale or repeated action. Exclude used entries from later use. Show one unused code left or an exhausted set as appropriate and offer replacement. Describe these as vault records. Never claim a remote code was invalidated by a local action.

#### Scenario: P26-11 Recalculate progress across vaults

- **WHEN** a save, confirmed use, outside report, withdrawal, deferral or permission change affects the selected review
- **THEN** openPass SHALL refresh the current list, status groups and corresponding security finding using the same eligible logins. In the example, two saved sets plus two independent reports make four of six ready. Saving the missing set makes five. Confirming the last-code replacement makes six. The unsupported service stays separate.
- **AND** keep pending and deferred work open. Never award progress for filter changes or loss of access. Keep unrelated security findings, the 2FA enrollment result and the openPass Emergency Kit independent. A completed review applies only to assessed logins in its visible scope.

#### Scenario: P26-12 Protect recovery details

- **WHEN** the owner uses assistive technology, switches apps, locks the vault, changes account or loses permission during review
- **THEN** openPass SHALL provide accessible names, text labels for the progress segments and a non-secret announcement of each outcome. Hide revealed values on backgrounding. On lock, sign-out or permission loss, clear exposed content, drafts and stale approvals and ignore late callbacks. Retain only authorized non-secret progress needed for safe resumption.
- **AND** recheck access and current state after unlock. Never auto-reveal, submit, restore a discarded draft or replay a confirmation. Keep recovery values, clipboard contents and outside storage locations out of summaries, notifications, history, diagnostics and navigation state.
