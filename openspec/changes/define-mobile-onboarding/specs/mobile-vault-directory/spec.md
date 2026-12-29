## Purpose

Describe the signed-in My vaults screen at the end of mobile onboarding and on return visits. The directory provides independent controls for the account phone, each accessible vault and account navigation.

## ADDED Requirements

### Requirement: 09 My vaults

The mobile client SHALL display the signed-in owner's authorized directory, an account device shield, a distinct lock control for each available vault, **Add vault** and the account menu. An owner SHALL be able to open Personal with a passphrase without enabling device unlock or linking openWallet.

#### Scenario: M09-01 Enter or return to the directory

- **WHEN** the owner signs in with an existing Personal vault
- **THEN** My vaults SHALL show Personal locked with no item names, counts, passphrase fields or recovery inputs. Device verification SHALL remain available before selecting a vault.
- **AND** entering from onboarding or returning within the same authorized session SHALL preserve the actual lock state. The directory SHALL NOT itself open, relock or recreate Personal.

#### Scenario: M09-02 Check the account phone

- **WHEN** the owner taps the centered shield or its status line
- **THEN** the same dropdown SHALL show the protection level, registration, verification state and next eligible action. An unqualified device starts qualification, a qualified unregistered phone offers registration, and a registered device can verify or reverify.
- **AND** the shield SHALL use a dashed outline until qualified and a solid outline afterward. A green fingerprint SHALL require current verification. An unavailable fingerprint SHALL have a slash and text explaining the next action.

#### Scenario: M09-03 Read the remaining time

- **WHEN** the account phone is verified
- **THEN** a three-minute ring SHALL drain alongside a readable countdown, with an amber cue in the final 36 seconds. Silent 15-second authorization checks SHALL NOT reset the ring or vault inactivity.
- **AND** a successful eligible early recheck SHALL refresh the ring independently of the vault. Expiry or lost authorization SHALL immediately clear readiness. Reconnection SHALL require explicit verification before phone unlock is offered again.
- **AND** In the last 36 seconds the directory SHALL give the same textual warning as phone setup. A color change alone is insufficient.

#### Scenario: M09-04 Distinguish lock state from phone eligibility

- **WHEN** a vault row appears or its effective authorization changes
- **THEN** its shield lock SHALL show a closed shackle for locked or a visibly open shackle for unlocked, with a text equivalent and a named action for that vault.
- **AND** the lock SHALL show a green fingerprint only with usable device permission for that vault. A configured but unavailable phone SHALL show a crossed red fingerprint. No phone permission SHALL leave the shield empty with a passphrase alternative.

#### Scenario: M09-05 Unlock or cancel

- **WHEN** the owner taps a locked Personal row or its closed lock
- **THEN** the row SHALL offer authorized unlock choices and recovery. The lock shortcut SHALL start fresh device authentication when eligible or lead to passphrase entry with an explanation when verification is needed.
- **AND** cancellation or failure SHALL leave Personal locked and discard pending proof. A cancelled vault prompt SHALL NOT by itself invalidate good account verification. Success SHALL change only the intended vault.

#### Scenario: M09-06 Lock or enter an open vault

- **WHEN** Personal is open and the owner taps the open shackle
- **THEN** the app SHALL lock immediately, hide sensitive content, clear input and pending unlocks and keep any still-valid device verification. The same separation SHALL hold after the five-minute idle lock or a shorter policy limit.
- **AND** tapping the body of an unlocked row SHALL offer entry to its contents independently of the lock. Switching vaults SHALL clear the previous protected context and check access at the destination.

#### Scenario: M09-07 Add Personal once

- **WHEN** the owner opens **Add vault**
- **THEN** confirmed absence SHALL offer the same Personal creation flow as Screen 05, including cancellation without writes. Confirmed presence SHALL show **Already added** without a second creation action.
- **AND** an uncertain lookup SHALL offer retry and never infer absence. A stale submission SHALL NOT overwrite Personal. Family, Business, Join organization and Accept invitation SHALL remain non-actionable under **Coming soon** in the standalone MVP.

#### Scenario: M09-08 Group entries without granting access

- **WHEN** the directory has more than one eligible entry
- **THEN** it SHALL show at most one Personal and one Family, group companies separately from organizations and hide empty groups. An active Family SHALL retain Personal's private scope as required by the human vault policy.
- **AND** only an explicitly enabled preview MAY show inert sample rows. They SHALL have no real vault identifiers, permissions, network actions or saved content. They SHALL NOT substitute for missing results or appear as granted memberships.

#### Scenario: M09-09 Open account navigation

- **WHEN** the owner taps the top-right account icon
- **THEN** the anchored menu SHALL show the signed-in name prominently in bold, then **Vaults**, **Offline Mode**, **Account** and **Sign out** in order, with Help and version in the footer.
- **AND** navigating to Vaults or dismissing the menu SHALL preserve selection and authorization. Inspecting Offline Mode SHALL NOT opt in, download a vault or change connectivity.

#### Scenario: M09-10 Retire the view safely

- **WHEN** sign-out is confirmed, the session ends or an access restriction takes effect
- **THEN** the client SHALL dismiss menus and prompts, clear protected context and retire the affected directory before processing new results. Late membership, verification or unlock responses SHALL NOT repopulate it.
- **AND** sign-out SHALL clear the account name, verification and vault list without deleting saved items or revoking a registered device. A new sign-in SHALL start locked and require fresh verification.

#### Scenario: M09-11 Use touch or assistive navigation

- **WHEN** the owner uses enlarged text, a keyboard or a screen reader
- **THEN** the account shield, status, vault row, lock shortcut and account icon SHALL have distinguishable names, reachable touch targets and logical focus order. Status changes SHALL be understandable without color or a spoken timer tick every second.
- **AND** closing a panel SHALL return focus to its trigger when still present. Inert samples and future options SHALL NOT be announced as active controls.

#### Scenario: M09-12 Return from settings or help

- **WHEN** the owner opens Help from the account menu or settings for the selected open vault
- **THEN** the client SHALL show the relevant guidance or controls in the correct scope and return to the invoking screen if still authorized. Help SHALL omit account secrets and diagnostic exports SHALL require separate consent.
- **AND** losing access SHALL retire the protected settings and return to a safe locked or signed-out destination. Viewing settings SHALL NOT enable offline access or change a device permission.
