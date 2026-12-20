## MODIFIED Requirements

### Requirement: Confirmed credential access and versioned writes

The extension SHALL use password-field interaction as a non-secret signal. Credential values SHALL be read only for the approved current form while presenting or confirming its review in the browser-owned popup. The open popup SHALL present the review without requiring an extra review click. One explicit activation of **Save login** or **Update login** SHALL confirm the write through the selected, authorized encrypted vault. A single-vault standalone account SHALL retain its Personal destination. Opening the popup, showing the review, and submitting the site's form SHALL leave vault records unchanged.

#### Scenario: Create a new login or update a selected login

- **GIVEN** the popup already shows the review for the eligible current form and, for an update, an eligible same-origin item is selected
- **WHEN** the user clicks **Save login** or **Update login** once, or activates that button with the keyboard
- **THEN** openPass SHALL create one encrypted login or update the selected item through one new revision and show the result in the popup
- **AND** it SHALL revalidate the approved origin, document, form, account, service, organization, vault, unlock, write permission and intended sharing scope before writing
- **AND** it SHALL reject a stale revision, account mismatch, or repeated confirmation and give the user a way to retry without overwriting another item

#### Scenario: Cancel, lock, or lose the form

- **WHEN** the user dismisses the offer, cancels confirmation, locks the vault, signs out, or navigates away before saving
- **THEN** the extension SHALL clear the pending interaction and any temporary credential values
- **AND** it SHALL leave vault records unchanged and keep credential values out of extension storage, logs, telemetry, and audit

#### Scenario: Save a company login from the popup

- **GIVEN** the selected company and the user's Personal vault both have a login for the same site
- **WHEN** the user reviews a save or update in the toolbar
- **THEN** the popup SHALL identify the selected organization and vault, the intended recipients and the company's administrative recovery and transfer rights before confirmation
- **AND** update candidates SHALL be limited to eligible items in that destination
- **AND** changing the destination for a new login SHALL refresh the review and require confirmation of the revised destination
- **AND** the extension SHALL NOT move an existing item or change ownership through an update

#### Scenario: Switch vaults with a pending action

- **WHEN** the user switches account, service, organization or vault, or access is withdrawn during a review, search, sign-in return or fill
- **THEN** the extension SHALL discard the prior results, suggestions, return target, confirmation and temporary values without filling, submitting or writing
- **AND** it SHALL require fresh authorization and selection before resuming and SHALL never fall back to a different destination

## ADDED Requirements

### Requirement: Organization scope in toolbar and inline suggestions

The extension SHALL distinguish the selected organization, vault and lock state in the native toolbar. It SHALL apply the current vault permissions to search, suggestions and confirmation independently of site permissions.

#### Scenario: Find a login for the same site in two companies

- **GIVEN** the user belongs to two businesses with same-named logins on the same site
- **WHEN** the user opens the site picker or inline suggestions
- **THEN** the extension SHALL offer only current, fill-authorized matches from the selected unlocked destination for the approved exact origin
- **AND** it SHALL require explicit Autofill confirmation and recheck destination, access, form, site and revision before filling
- **AND** separate vault-wide search SHALL stay within the selected unlocked vault, keep results out of the page and confer no fill authority
