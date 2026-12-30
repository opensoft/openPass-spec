## Context

The [mobile catalog](../../../requirements/mobile-design-catalog.md) records the reviewed screens. The [acceptance scenarios](specs/mobile-onboarding/spec.md) describe what must happen behind them. The active [human vault requirements](../expand-openpass-password-manager/specs/human-password-vault/spec.md) govern authorization, recovery and migration. The [openWallet handoff](../expand-openpass-password-manager/specs/openwallet-passkey-handoff/spec.md) governs passkeys.

These are the adopted mobile requirements. A design approval records the owner's choice of experience. It does not establish that a service, platform or file format has passed acceptance.

## Goals / Non-Goals

**Goals**

- Let a new standalone owner create Personal without a company account, openWallet, phone enrollment, a printer or an import file.
- Return safely to the right account and vault when a phone switches apps, a link opens elsewhere or a request is interrupted.
- Make every consequential action explicit. Show which step succeeded and what remains possible after a failure.

**Non-goals**

- Implementing providers, parsers, key operations, device software or analytics.
- Defining full item editors, code disclosure, organization administration, shared vault creation, full recovery or passkey transfer. Those are separate workflows.

## Decisions

### Navigation and ownership

The owner may leave during any step. The destination below is a routing decision, never proof that a preceding action succeeded.

| Screen | Entry and owner action | Successful handoff | Back, skip or interruption |
| --- | --- | --- | --- |
| 01 Welcome | Fresh install or signed out | Create account → 02. Sign in → existing account. Recover access → recovery entry. | Dismissing sign-in or recovery returns here. |
| 02 Create account | Enter an email and request confirmation | Accepted request → 03 for this address | Edit in place, return to 01 or switch to sign-in. |
| 03 Confirm your email | Use link or six-digit code, or check a confirmation from another device | Confirmed address → 04 with resolved policy, or existing sign-in | Change email → 02. Resend stays on 03. |
| 04 Sign-in method | Standalone choice or required provider | Authenticated owner with confirmed absence of Personal → 05 | Retry or change address. Existing owners go to locked My vaults. |
| 05 Create Personal | Choose and repeat a vault passphrase | One newly created, open Personal → 06 | Before creation return to account options. After creation never replay setup by going Back. |
| 06 Set up this phone | Qualify, register and separately authorize Personal | Done or use passphrase for now → 07 | A skip retains completed steps. Revisit via account and vault settings. |
| 07 Emergency Kit | Prepare, save or print, confirm and activate | Active or explicitly deferred → 08 | Back → 06 after resolving any pending proposal. A failed save stays on 07. |
| 08 Import passwords | Choose a source or start empty | Show results or empty Personal. Open Personal, add a login or return to My vaults (09). | Back within file and review steps makes no writes. Settings → Import remains available. |

My vaults is the post-onboarding home. An explicit **Open Personal** or **Add a login** may enter the selected vault directly when it is still unlocked. Screen 09 is the signed-in destination. The authorized entry into Personal leads to Screen 10. The earlier prototype's replay controls, sample data, simulated prompts and sample files are review aids.

### 09 My vaults

**Design approved.** This is the destination for 01 and 08, before vault contents. See the [directory criteria](specs/mobile-vault-directory/spec.md) and the [existing standalone picker rules](../expand-openpass-password-manager/specs/human-password-vault/spec.md#scenario-start-on-my-vaults-after-sign-in).

| Trigger | Read or confirm | Outcome |
| --- | --- | --- |
| Center shield or status | Phone protection, registration, remaining verification and online authorization | Show the next eligible action from 06. Keep the vault lock independent. |
| Personal row | Owner, current vault state and permitted methods | Offer unlock and recovery if locked, or entry to Quick access if open. Back clears transient fields. |
| Shield lock | Current vault permission plus fresh proof when required | Use the shortest eligible unlock route, or lock an open vault immediately. A stale response cannot reverse a lock. |
| Add vault | Confirmed existence of Personal | Reuse 05 if absent, show Already added if present, or retry if unknown. Future memberships stay disabled. |
| Account icon | Current identity, available routes and offline settings | Display the account menu. Sign out retires this view and returns to 01. |

Showing only Personal keeps the MVP useful when additional organization features are unavailable. Preview rows illustrate grouping without making any claims about membership. A failed lookup never creates a sample directory. A separate row action and lock shortcut let the owner inspect options without accidentally locking an open vault.

### 10 Personal vault contents

**Quick access layout and detailed integration approved.** [M10 acceptance criteria](specs/mobile-vault-contents/spec.md) cover the screen and its destinations. [Vault organization evidence](../expand-openpass-password-manager/parity-checklist.md#standalone-vault-organization-evidence) tracks the underlying capabilities separately.

| Action | Scope and decision | Result |
| --- | --- | --- |
| Open Personal | Recheck selected vault, session and unlock authority | Show the same Quick access landing view from 08, 09 and returning item workflows. A confirmed empty vault has its own state. |
| Choose favorites | Apply explicit choices in saved order | Show the first three. Exclude those same IDs from recent rows. Editing an item does not create a second favorite. |
| Search or filter | Intersect permitted Personal metadata, type, favorites, collection and tag | Use a single result list with clear restrictions, sort controls and a route back. Keep the query transient. |
| Open Two-factor codes | Recheck each currently unlocked and authorized vault | Show eligible sources in the dedicated codes flow. Keep one-time values off the landing view. |
| Select an item or use its menu | Resolve the specific ID and recheck access | Enter details or offer scoped actions. Preserve the return context while authorized. |
| Add an item | Keep Personal as the explicit destination | Route to its type-specific editor. Back discards the draft and leaves existing items unchanged. |
| Return, lock or lose access | Returning via the title preserves effective lock state. The shackle locks. | Retire protected views on lock or lost access, including any open sheets. Late results cannot repopulate them. |

The preview uses three favorites, three recent rows and seven total items. These are examples. The default layout gives priority to frequent actions while the full list stays one tap away. Item detail, editing, code reveal and collection management are separate flows. The design preview only illustrates their entry points.

#### Integration review for Screen 10

The [Quick access layout](../../../requirements/mobile-design-catalog.md#10-personal-vault-contents) is approved. Group A approval covers the following return paths and the separate account settings route. All seven reused routes land on [P03.1](coverage.md#p03) after the same authorization checks. P03.2 is a view within Personal.

| Start or return | What must be true on return | Checks |
| --- | --- | --- |
| [Setup P01.18](coverage.md#p01) or [directory P02.9](coverage.md#p02) | Resolve the chosen vault afresh. Never infer an unlock from enrollment, an account badge or a previous visit. | M10-01, M10-10, M10-11 |
| [Codes P14.1](../define-mobile-organization-and-search/coverage.md#p14) and [history P15.10](../define-mobile-organization-and-search/coverage.md#p15) | Clear code displays. Recompute favorite and recent rows from active authorized identities after a restore or removal. Move focus if a row disappeared. | M10-02, M10-03, M10-07, M10-08, M10-12 |
| [Search P16.1](../define-mobile-organization-and-search/coverage.md#p16) | Personal search stays local to the chosen vault. Broader search requires a separate scope choice. Preserve valid filters on detail return and clear them on Quick access. | M10-05, M10-06, M10-07 |
| [Sharing P18.12](../define-mobile-sharing/coverage.md#p18) and [sign-in X01.18](../define-mobile-wallet-handoffs/coverage.md#x01) | Return without replaying a share, filling a login or implying that another system succeeded. End an outstanding passkey attempt before a separate password choice. | M10-01, M10-03, M10-07, M10-11 |
| [Account P27](../define-mobile-account-controls/coverage.md#p27), vault settings or an editor | Keep account settings distinct from settings for Personal. Returning from a sheet restores focus where safe. A changed account, ended session or lock discards filters, drafts and results. | M10-04, M10-09, M10-11, M10-12 |

### Decide from confirmed state

| Boundary | Authoritative result | What the UI can retain |
| --- | --- | --- |
| Identity | A confirmed address, discovery decision and completed provider or standalone sign-in for the intended subject | Opaque attempt reference, purpose, expiry and safe next step |
| Personal | Account-scoped lookup distinguishes present, absent and unknown | Stable vault identity and confirmed setup milestones |
| Phone | Local qualification, account registration, current verification and permission for this vault are separate | Device label and opaque IDs. Refresh effective permission before showing it as usable. |
| Emergency Kit | Active kit ID for this vault and generation after activation | Non-secret ID, status and deadline. Only the owner retains the recovery secret. |
| Import | Authorized import receipt with per-record outcomes for one destination | Transaction reference and safe counts. Reopen the source explicitly for any required retry. |

Prefer a fresh lookup over trusting a saved screen number. Resume only within the same confirmed account. An expired session returns to sign-in. A changed identity discards the old pending work. After an ambiguous write, reconcile before offering another attempt. The app must never treat a timeout like an empty account.

### Keep the first run short

- Use one email entry point. Reveal organization routing after email confirmation to reduce disclosure. A domain match is a routing hint. Membership comes from the configured provider.
- Use separate purposes for address confirmation and future passwordless sign-in. A confirmation link cannot be reused as a returning sign-in or vault unlock. Avoid a second inbox trip on the normal new-account path by accepting the completed enrollment proof only for its bound setup.
- Offer phone setup after creation, while still permitting account registration before a vault exists. Defer phone setup, kit setup and migration independently. A skip does not authorize a later operation.

### Reconcile the verification display

The proposed [Android scenarios](../expand-openpass-password-manager/specs/human-password-vault/spec.md#scenario-verify-while-personal-stays-locked) and [lock behavior](../expand-openpass-password-manager/specs/human-password-vault/spec.md#scenario-keep-a-verified-android-device-verified-across-a-vault-lock) now follow a **three-minute verification ring**, with silent checks every 15 seconds. The ring drains independently of polling. A successful manual refresh while valid can restart it. A failed check clears it immediately. Expiration requires fresh verification. Five minutes of vault inactivity or a shorter policy limit controls locking independently.

This proposal changes the visible mobile timer and its expiry behavior. The mobile specification adopts this timing rule. The two aligned Android scenarios remain under their parent change’s separate decision. The earlier acceptance evidence remains specific to the previous behavior.

### Preserve access through recovery and migration

A QR and readable recovery code represent a single secret. A non-secret kit ID distinguishes copies. Save and print happen outside the app's control, so neither return from a system dialog nor a generated preview can prove the owner has a usable copy. For phone activation retain the second fresh platform confirmation required by the vault contract, even where the mockup compresses that step.

Prefer file selection over requesting another manager's sign-in. Browser sources use an exported CSV. The import preview is local, uncommitted and scoped to Personal. Compare against the file and the current destination. Report unsupported, excluded and failed records explicitly. No passkey material enters Personal.

### W2-01 One verification clock

**Design approved in [wave two](../../../requirements/mobile-design-catalog.md#dependencies-for-wave-two).** Show three minutes of device verification with silent checks every 15 seconds. Keep vault inactivity independent.

On Screens 06, 09, 29 and 34, show “Device verified” and remaining time in words as well as the ring. Give a text warning at 36 seconds remaining. Only fresh verification or a successful deliberate Reverify while still valid can start another three minutes. Never let a late check reopen the window. If time or authorization cannot be established, show “Verify again”. Backgrounding locks vaults immediately. On return, account for elapsed time and check authorization before showing readiness.

**Before qualification.** Compare Android display, expiry and manual lock against the revised human vault scenarios. Preserve qualification of the earlier countdown as historical evidence only.

[M06-09 Expire a verification during a silent check](specs/mobile-onboarding/spec.md#scenario-m06-09-expire-a-verification-during-a-silent-check) · [M06-10 Return after the phone sleeps](specs/mobile-onboarding/spec.md#scenario-m06-10-return-after-the-phone-sleeps)

### W2-12 Work sign-in and account discovery

**Design approved in [wave two](../../../requirements/mobile-design-catalog.md#dependencies-for-wave-two).** Confirm the email before showing a company. Require an explicit provider identity binding and current membership before opening work access.

Use the same pre-verification response for new, existing and managed addresses. Show only permitted exact verified domains after proof. If multiple work contexts qualify, require an explicit choice. Separate “Request to join” from “Sign in to work”. Recheck the account’s allowed methods when returning from a provider or changing an email. Keep Personal available only through an independently authorized account. Default to an email link or code for standalone sign-in. Never silently downgrade required work sign-in.

**Before qualification.** Confirm the configured [provider binding](../expand-openpass-password-manager/specs/password-manager-integrations/spec.md#requirement-standalone-configured-provider-sign-in), allowed fallback, tenant and enrollment authority. An unsupported provider or uncertain membership must not open a work session.

[M02-04 Delay organization disclosure](specs/mobile-onboarding/spec.md#scenario-m02-04-delay-organization-disclosure) · [M04-07 Require a bound work identity](specs/mobile-onboarding/spec.md#scenario-m04-07-require-a-bound-work-identity)

### W2-15 Supported files and kit recovery

Use the [client and file matrix](../define-mobile-data-portability/design.md#eligible-files-and-client-limits) for the same source and output choices at first run and later import. An unsupported source can remain listed for help, with file selection disabled and a safe alternative.

**Design approved in [wave two](../../../requirements/mobile-design-catalog.md#dependencies-for-wave-two).** Use a versioned, per-client list of accepted formats. Start with local login CSV and verified kit output. Gate provider archives and typed restores separately.

Screen 08 and Screen 44 share the approved CSV profile v1. Accept UTF-8 with a header, comma separators and standard quoted fields, including escaped quotes. Map one login per row with website, username, password and optional title and notes. Permit dropping optional columns after review. Recognize browser and provider CSV by validated mappings. For 1PUX, unencrypted Bitwarden JSON or typed openPass JSON, enable only an explicitly qualified reader and matching version or field layout. Report unsupported entries individually. A kit PDF, its printed equivalent and its QR encode one recovery secret and cannot serve as a migration file or backup.

**Before qualification.** Qualify Android, Windows, Linux and non-Apple browser file pickers, PDF or print output, source profiles, size limits and representative good and rejected files separately. Retain passphrase setup and Start empty. Apple coverage stays deferred. Vendor names do not declare compatibility.

[M08-10 Check the local format list](specs/mobile-onboarding/spec.md#scenario-m08-10-check-the-local-format-list) · [M07-09 Handle missing private output](specs/mobile-onboarding/spec.md#scenario-m07-09-handle-missing-private-output)

## Risks / Trade-offs

- **Stale or misdirected callbacks.** Bind each result to its original caller, account, purpose and attempt. Invalidate superseded requests and reject late replies.
- **Interrupted enrollment or storage.** Reconcile the device inventory, active kit ID or import receipt before retry. Keep prior working access until the replacement succeeds.
- **Secrets in exports and printed copies.** Warn before handing off plaintext, mask previews, clear temporary data and avoid logging file contents. Guide the owner to protect their chosen copy.
- **Unequal platform support.** Preserve passphrase access and name unsupported actions. Qualify each format and platform separately before claiming support.

## Migration Plan

This proposal makes no runtime or data changes. Reconcile overlapping requirements before any implementation handoff. If future platform support is withdrawn, keep existing vaults, sign-in routes, passphrase access, active kits and import receipts usable. Never resume a partly completed operation automatically after a version change.

## Review before adoption

[Approved Speckit handoff](../../../specs/004-mobile-onboarding/spec.md) · [Dependency order](../../../requirements/mobile-speckit-handoff.md#order) · [Handoff decision](tasks.md#speckit-handoff)

**openPass · P01–P03 · 79 scenarios · Formally adopted by Brett on 2026-12-28 without exclusions**

[Provider assurance and vault lock](../expand-openpass-password-manager/specs/human-password-vault/spec.md#requirement-provider-assurance-and-vault-lock) governs owner access. Apply the [reconciled Android timer](#reconcile-the-verification-display) to the shield and the separate inactivity deadline to vaults. P27–P28 use the same account authority. P31 and P36 govern kit and file eligibility.

Open [P01–P03 in the adoption record](../../../requirements/mobile-spec-adoption.md#p01-p03) for the approved scope and decision. Each row applies to the full linked range. The last column gives an example of evidence to collect later.

| Workflow | Adopted rule | Future check |
| --- | --- | --- |
| [P01 Welcome and onboarding](coverage.md#p01) · [M01–M08 and MX](specs/mobile-onboarding/spec.md) | Email proof precedes work discovery. Account sign-in, Personal creation, phone verification, unlock, kit activation and optional import are independent. | Return from a wrong tenant, expire a late check, interrupt kit activation and cancel import. Verify one Personal vault and preserved progress without a wallet. |
| [P02 Vault home and lock](coverage.md#p02) · [M09-01…M09-12](specs/mobile-vault-directory/spec.md#requirement-09-my-vaults) | My vaults owns navigation and the phone indicator. Opening a vault requires current access and its own approved unlock method. | Lock one vault with verification still valid, cancel another unlock and return from settings. Compare both lock states and the original deadline. |
| [P03 Vault contents](coverage.md#p03) · [M10-01…M10-12](specs/mobile-vault-contents/spec.md#requirement-10-personal-vault-contents) | Quick access, search and the full list reflect the same authorized items. Returning from a reused route grants no new permission. | Follow all seven inbound routes, cancel a child action and change accounts while results are visible. Check focus, list identity and removal of protected rows. |
<!-- deferred-beta:start -->

## Deferred Beta review

**openPass · Beta 01 · Design approved by Brett · Delivery deferred · 2026-12-29**

**Find the right account and vault.** Only a verified return can open work access. Keep Personal setup independent and make the offline menu informational until a separate opt-in.

From the email screen, name the organization and its configured provider before leaving the app. On return, resolve the existing identity and vault directory before offering creation. Keep a visible route back to the original address.

**Dependencies.** Start with no prerequisite feature. An organization may require its own sign-in. Check the selected account again on every return. P02.16 hands control to 010 without preparing local data.

**Before wider use.** Require a discoverable verified domain, a supported identity provider and an authoritative directory. Until the relevant source is available, retain the permitted Personal route and withhold work or new-vault actions.

[Review all 6 combinations](../../../specs/004-mobile-onboarding/deferred-beta.md) · [Joint decisions](../../../requirements/mobile-deferred-beta.md#decisions) · [Source coverage](coverage.md)

The examples refine existing scenarios. They leave the selected clients, acceptance counts and implementation tasks unchanged.

<!-- deferred-beta:end -->
