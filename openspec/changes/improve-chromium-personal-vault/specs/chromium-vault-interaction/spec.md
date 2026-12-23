## ADDED Requirements

### Requirement: Personal toolbar navigation

The 480 CSS pixel popup SHALL identify openPass by Opensoft, the selected Personal vault and its lock state, and provide an accessible account menu for a signed-in user.

#### Scenario: Open account controls
- **WHEN** the owner opens the account menu
- **THEN** it SHALL display their account name and offer Vaults, Offline Mode, Account and Sign out
- **AND** the selected vault control SHALL allow explicit locking or unlocking

### Requirement: Return after sign-in

The extension SHALL reuse the matching vault tab for provider sign-in or unlock without receiving provider credentials or a vault passphrase.

#### Scenario: Finish from the originating site
- **WHEN** the owner finishes unlocking from an extension-initiated visit with the original page still present
- **THEN** the extension SHALL return to that tab without filling or submitting
- **AND** a changed destination or expired return SHALL cancel the automatic switch

### Requirement: Inline account suggestions

The extension SHALL offer inline matching login choices on approved eligible login fields while the vault is unlocked.

#### Scenario: Choose an inline account
- **WHEN** a user selects an exact-origin suggestion
- **THEN** the native picker SHALL present that account for explicit Autofill confirmation
- **AND** loss of eligibility SHALL clear the suggestions
- **AND** the toolbar SHALL remain available when automatic popup opening fails

### Requirement: Search all active Personal items

The popup SHALL offer a separate vault-wide search by title, login username and site, including when no login form is available.

#### Scenario: Find an item outside the current site
- **WHEN** the owner searches Personal
- **THEN** results SHALL exclude archived and deleted items, expose only summary fields to the popup and open the selected current revision in the vault
- **AND** results SHALL NOT authorize filling another origin or expose global matches to page scripts
- **AND** closing search or losing vault access SHALL clear the results
