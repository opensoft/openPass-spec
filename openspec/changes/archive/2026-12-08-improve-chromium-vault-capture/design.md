## Context

[V09](../../expand-openpass-password-manager/parity-checklist.md#standalone-password-workflow-evidence) qualifies explicit Chromium capture and origin-bound fill for supported forms. The current toolbar opens the vault with a short-lived request tied to the source document. An authentication or navigation delay can leave the user on the ordinary vault screen with no explanation. The vault already owns account sessions, client-side encryption, and versioned login writes.

## Goals / Non-Goals

**Goals**

- Give the toolbar popup a reliable view of signed-out, locked, and unlocked states. Make the route back from sign-in or a stale form clear.
- Offer a save or update on a site the user approved and let the user review it in trusted extension UI.
- Offer a field-side control to choose and fill a saved login from the toolbar popup.
- Keep exact-origin checks, accessible feedback, client-side encryption, and standalone operation.

**Non-goals**

- Broad site access, credentials from embedded frames, multilayer sign-in forms, and new desktop or mobile clients.
- Acting as a passkey provider or changing the existing openWallet boundary.

## Decisions

1. **Use browser-owned toolbar UI.** Opening the toolbar displays a popup with the relevant status and actions. Give the document root a fixed width of 480 CSS pixels so Chrome's content-based sizing has a width to measure on initial open and reopen. Verify sizing in the actual toolbar popup. Sign-in can use the configured provider in a tab, and the popup checks current state when the user returns. The unlock action starts from the popup and uses the existing vault security model. Confirm unlocked state for the current account and browser session. A sign-in cookie alone establishes only the signed-in state. Fail closed if confirmation disappears. Use an open-lock icon and green for a confirmed unlock, and pair every visual state with an accessible name. [Chrome action API](https://developer.chrome.com/docs/extensions/reference/api/action)

2. **Make save prompts opt-in by site.** The user enables the current HTTPS site in the extension UI. Use Chrome's optional permission flow when needed and keep a separate exact-origin approval check, including port. The extension can display a generic hint to open the toolbar after a supported password field is edited. The open toolbar popup presents an eligible login review directly. One explicit **Save login** or **Update login** action confirms the write. Keep it independent of form submission, and keep passwords and account values out of the hint. Confirm the actual origin in the popup. [Chrome optional permissions](https://developer.chrome.com/docs/extensions/reference/api/permissions)

3. **Separate review from writing.** The user reviews the current form in trusted extension UI. Recheck the approved top-level origin, current document, form, account, and lock state before reading values. Hold any reviewed credential only as long as needed for confirmation. Match update candidates only in the user's vault and only for the approved origin. Write through the existing encrypted item flow with a version check. Dismissing, navigation, a changed form, an expired request, or a revoked permission invalidate the pending action. Site scripts cannot create or confirm a vault write.

4. **Recover without carrying passwords through sign-in.** A sign-in redirect can return to the popup or an explicit resume action. Recheck the original tab and form before offering to resume. If its request expired, explain how to restart from the current tab. Preserve manual capture and fill for sites where the user leaves save prompts disabled.

5. **Keep the standalone storage boundary.** Use the existing configured provider, vault unlock, and client-side encryption. Keep the extension's lock status free of vault key material and its persistent settings free of pending credential values. An absent openWallet does not affect the password workflow. Passkey storage and lifecycle for the integration remain in openWallet.

6. **Keep filling separate from saving.** On an approved origin, put an accessible key button just to the right of an eligible current-password field while the vault is unlocked. If the field has no room beside it or Chrome cannot open the popup on request, keep **Choose a saved login** available in the toolbar. The browser-owned popup filters the exact-origin login list by title or username. Show the selected login's details beside the list and fill only after the user activates **Autofill**. Recheck the live vault session, item revision, approval, and original top-level form. Use the existing fill rules to preserve typed passwords and incompatible usernames. An extension-initiated fill never starts a save offer.

## Risks / Trade-offs

- **Stale state after a worker restart or browser sleep.** Clear unconfirmed status and recheck before offering save or accepting confirmation. Exercise both paths in the browser fixture.
- **A deceptive site imitates the review affordance.** Treat in-page hints as navigation to the browser-owned popup. Require confirmation in trusted extension UI and display the canonical site there.
- **A site navigates on submit or replaces the form.** Offer review before submission when possible. If the original form is gone at approval, clear the offer and explain how to retry.
- **Duplicate or stale updates.** Require a selected same-origin item for updates and retain revision and replay checks. Leave an ambiguous match for the user to choose.

## Migration Plan

Apply the popup to the existing Chromium extension. Existing vaults and item records continue to use their current formats. Enable save prompts only after explicit site approval, and verify that withdrawing approval restores the manual workflow. Qualify the change using disposable local accounts and synthetic sites, then link the results under V09. If save prompts need to be rolled back, disable the prompt path and keep manual capture and fill available.
