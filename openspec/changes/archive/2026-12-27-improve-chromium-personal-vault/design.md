## Context

The toolbar has a short-lived port to the worker. The web vault owns the unlocked key and decrypted item index. Approved HTTPS documents use a separate picker port.

## Goals / Non-Goals

Support the same Personal account and lock controls in Chrome. Reduce tab switches and provide both local suggestions and vault-wide lookup. Leave shared vault search, credential editing in the popup, access to secret fields and new site permissions outside this change.

## Decisions

- Keep the existing web vault as the only place to authenticate and unlock. Reuse its tab in the same window. Track a short-lived initiating tab and clear it on navigation, departure, timeout or use. Never fill or submit on return.
- Keep account navigation and search on the extension popup port. Return a small summary per active Personal item and recheck the selected revision before opening it inside the vault. Revoke results when the confirmed unlock changes.
- Display matching account labels inside an isolated field-side picker after interaction on a supported approved page. A choice directs the native popup to that account. Require a separate Autofill confirmation and retain document, form, origin and revision checks.

## Risks / Trade-offs

Web pages control the surrounding pixels. Only exact-site suggestions belong there. Keep the final action in browser-owned UI. Use the toolbar when the browser cannot open it automatically. Clear transient suggestions on blur, session changes, permission loss and page changes. Keep openWallet optional.
