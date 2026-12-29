## 1. Toolbar and return

- [x] 1.1 Add the branded Personal toolbar, accessible account menu and vault controls.
- [x] 1.2 Reuse the web vault during sign-in, returning only to an unchanged initiating tab after confirmed unlock.

## 2. Search and suggestions

- [x] 2.1 Search active Personal item summaries and revalidate a selected revision before opening it in the vault.
- [x] 2.2 Offer inline exact-site suggestions with explicit confirmation in the native picker and toolbar fallback.

## 3. Acceptance

- [x] 3.1 Run browser tests covering navigation, return, selection, isolation, loss of access and existing save and fill behavior. Record results and remaining distribution gates.

## Local acceptance

Verified against the changes based on openPass-code 5b623b2, using loopback HTTPS, synthetic accounts and disposable browser profiles.

- TypeScript passed. The Node suite passed 149 tests. The optional SSH loopback test was skipped.
- The Personal toolbar scenario passed on Windows and Linux Chromium. The browser fixture controls the active site and popup invocation for this test. It verified vault tab reuse, return after unlock, cancellation after navigation, the four account actions, keyboard access, exact-site suggestions, form changes, and clearing search on lock. Searching by title, username or origin found records across Personal. An archived result was refused and a secure note opened in the vault without revealing protected fields in the popup.
- The existing Chromium sign-in, lock and item accessibility workflow passed. The account menu and Personal search passed the automated accessibility scans.
- All five native popup tests passed in Chrome for Testing 159 on Linux. Selecting an inline suggestion by pointer left the form blank until confirmation. Autofill used the exact revision 2 login without submitting. The toolbar fallback, permission withdrawal, navigation, form replacement, stale revision, save, update and recovery checks passed.

## Pinned RC1 source check

The [RC1 source rehearsal](../../expand-openpass-password-manager/parity-checklist.md#rc1-pinned-source-rehearsal) extracted assembly `ddcd916ad0fdbfdfe2f5b951e20fa59ff7511dc4` with code `c3ac81fc74636b75d7a1d8fee90a23eded0c23ab`. On that exact source, 51 standalone Chromium browser cases and seven native toolbar cases passed. The toolbar cases covered the popup, revision-2 save, update and fill, cancellation, navigation, form replacement, permission withdrawal, stale revision and Employee isolation. These local container results do not replace attended RC1 or store-distribution checks.

The matching web vault and extension must ship together. Hosted QA, other browsers, screen-reader speech and distribution remain separate checks. The Chrome Web Store listing stays in draft.
