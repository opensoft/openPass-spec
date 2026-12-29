# 008 · Move data without changing the live vault

**openPass · Beta 05 · Design approved by Brett · Delivery deferred · 2026-12-29**

[Joint decisions](../../requirements/mobile-deferred-beta.md#decisions) · [OpenSpec design](../../openspec/changes/define-mobile-data-portability/design.md#deferred-beta-review) · [Requirements](spec.md) · [Plan](plan.md) · [Acceptance](acceptance.md) · [Tasks](tasks.md) · [Scope](delivery-scope.md)

Separate file import, encrypted backup, readable migration and live synchronization. A result from one operation cannot authorize another.

**Predecessors** · [004](../004-mobile-onboarding/delivery-baseline.md), [005](../005-mobile-vault-items/delivery-baseline.md), [006](../006-mobile-organization-and-search/delivery-baseline.md)

Reuse 004 file eligibility and original-operation receipts, 005 restrictions on sensitive fields and 006 duplicate and revision checks. Keep the approved encrypted path at P36.13 independent of the deferred CSV branch.

**What stays separate.** P37-02, P37-07 and P37-08 have eight rows. Use US2, T015 and SC-002 for the primary sync assignments from selection and task coverage. Also apply the SC-003 check in the acceptance table. A comparison cannot displace the last verified backup, overwrite a live record during restore or restore a grant. P37-15 remains a separate US3 check. P36.14 cannot turn a plaintext file into the verified encrypted artifact required by P36-13.

## Screen index

24 deferred combinations · 11 scenarios · 8 source previews. Each review uses fictional inputs. Brett approved the suggested labels and expected outcomes for design and specification only. Every client remains outside delivery for these rows.

| Preview | Suggested label | Rows | Destination |
| --- | --- | ---: | --- |
| [P36.3 · 1Password](#screen-p363) | Review a 1Password export | 3 | P36.3 · openPass |
| [P36.4 · Bitwarden](#screen-p364) | Review a Bitwarden export | 3 | P36.4 · openPass |
| [P36.13 · Export options](#screen-p3613) | Choose export protection | 2 | P36.13 · openPass |
| [P36.14 · CSV warning](#screen-p3614) | Anyone with this file can read it | 4 | P36.14 · openPass |
| [P37.8 · Device sync](#screen-p378) | Check sync on each device | 3 | P37.8 · openPass |
| [P37.9 · Device activity](#screen-p379) | Inspect device activity | 3 | P37.9 · openPass |
| [P37.10 · Compare changes](#screen-p3710) | Compare both versions | 3 | P37.10 · openPass |
| [P37.11 · Conflict resolved](#screen-p3711) | Check the conflict result | 3 | P37.11 · openPass |

## How to read the checks

The combination ID links to the adopted scenario and its trigger. Apply the stated outcome on this screen only. The task order in each row is rule, view, flow, then feature close. A second criterion indicates an additional check. It adds no scenario. See the [row register](../../requirements/mobile-deferred-beta.csv) for exact source lines and return owners.

**When interrupted.** Require a documented client reader and output matrix, verified destination completion and authoritative revision checks. Keep live sync off for a recovered copy. An interrupted export may leave a partial external file, so never promise its removal. Return focus to the initiating control or a safe heading. Announce changes once in text, without reading protected values. On lost authority, redact the view and discard stale consent. Check the original operation before any retry.

### Screen P36.3

**1Password** · Suggested label “Review a 1Password export”

If the archive is unsupported, return to Choose file with the supported alternative. Never attempt a speculative import.

| Combination and visual | Observable result for this screen | Story and checks | Tasks |
| --- | --- | --- | --- |
| [008-US1-P36-15-P36.3](../../openspec/changes/define-mobile-data-portability/specs/mobile-data-portability/spec.md#scenario-p36-15-gate-source-readers-by-actual-content) · [View](../../requirements/mobile-previews/44-03.png) | Stop before expansion exceeds the supported size or item count. Separate a corrupt archive refusal from skipped records in an eligible one. | US1 · SC-001 · [FR-001](../../specs/008-mobile-data-portability/contracts/interactions.md#fr-001) | T005 · T006 · T010 · T021 |
| [008-US1-P36-01-P36.3](../../openspec/changes/define-mobile-data-portability/specs/mobile-data-portability/spec.md#scenario-p36-01-map-a-migration) · [View](../../requirements/mobile-previews/44-03.png) | Show mapped login fields and counts of unsupported entries before any write. Exclude passkey material and restricted fields. | US1 · SC-001 · [FR-001](../../specs/008-mobile-data-portability/contracts/interactions.md#fr-001) | T005 · T006 · T010 · T021 |
| [008-US1-P36-05-P36.3](../../openspec/changes/define-mobile-data-portability/specs/mobile-data-portability/spec.md#scenario-p36-05-identify-a-migration-source) · [View](../../requirements/mobile-previews/44-03.png) | Check the 1PUX structure and declared version against this client’s M08 reader list. Keep file paths and raw rows private. | US1 · SC-001 · [FR-001](../../specs/008-mobile-data-portability/contracts/interactions.md#fr-001) | T005 · T006 · T010 · T021 |

[Screen index](#screen-index)

### Screen P36.4

**Bitwarden** · Suggested label “Review a Bitwarden export”

Reject an encrypted or mismatched layout without renaming it as another type. Cancel leaves the vault unchanged.

| Combination and visual | Observable result for this screen | Story and checks | Tasks |
| --- | --- | --- | --- |
| [008-US1-P36-15-P36.4](../../openspec/changes/define-mobile-data-portability/specs/mobile-data-portability/spec.md#scenario-p36-15-gate-source-readers-by-actual-content) · [View](../../requirements/mobile-previews/44-04.png) | Check content and limits even when the suffix looks right. Reject an invalid envelope, or count unsupported individual entries separately. | US1 · SC-001 · [FR-001](../../specs/008-mobile-data-portability/contracts/interactions.md#fr-001) | T005 · T006 · T010 · T021 |
| [008-US1-P36-01-P36.4](../../openspec/changes/define-mobile-data-portability/specs/mobile-data-portability/spec.md#scenario-p36-01-map-a-migration) · [View](../../requirements/mobile-previews/44-04.png) | Preview supported login fields, malformed entries and omissions from this source. Never move wallet passkeys into a vault item. | US1 · SC-001 · [FR-001](../../specs/008-mobile-data-portability/contracts/interactions.md#fr-001) | T005 · T006 · T010 · T021 |
| [008-US1-P36-05-P36.4](../../openspec/changes/define-mobile-data-portability/specs/mobile-data-portability/spec.md#scenario-p36-05-identify-a-migration-source) · [View](../../requirements/mobile-previews/44-04.png) | Require a declared unencrypted JSON layout before local parsing. Distinguish migration data from a device backup or kit. | US1 · SC-001 · [FR-001](../../specs/008-mobile-data-portability/contracts/interactions.md#fr-001) | T005 · T006 · T010 · T021 |

[Screen index](#screen-index)

### Screen P36.13

**Export options** · Suggested label “Choose export protection”

Keep encrypted backup selected. If readable output is prohibited, explain the restriction and leave the protected option available.

| Combination and visual | Observable result for this screen | Story and checks | Tasks |
| --- | --- | --- | --- |
| [008-US1-P36-16-P36.13](../../openspec/changes/define-mobile-data-portability/specs/mobile-data-portability/spec.md#scenario-p36-16-bound-a-plaintext-migration) · [View](../../requirements/mobile-previews/44-13.png) | Preview only current login fields. Count omitted cards, codes, private attachments and passkeys before asking for passphrase proof. | US1 · SC-001 · [FR-001](../../specs/008-mobile-data-portability/contracts/interactions.md#fr-001) | T008 · T006 · T010 · T021 |
| [008-US1-P36-09-P36.13](../../openspec/changes/define-mobile-data-portability/specs/mobile-data-portability/spec.md#scenario-p36-09-warn-before-readable-export) · [View](../../requirements/mobile-previews/44-13.png) | Show the destination and scope when switching to readable CSV. Route to an exposure warning without creating a file. | US1 · SC-001 · [FR-001](../../specs/008-mobile-data-portability/contracts/interactions.md#fr-001) | T008 · T006 · T010 · T021 |

[Screen index](#screen-index)

### Screen P36.14

**CSV warning** · Suggested label “Anyone with this file can read it”

Back cancels consent. Do not show success until the reviewed write is confirmed at the selected destination.

| Combination and visual | Observable result for this screen | Story and checks | Tasks |
| --- | --- | --- | --- |
| [008-US1-P36-13-P36.14](../../openspec/changes/define-mobile-data-portability/specs/mobile-data-portability/spec.md#scenario-p36-13-return-from-a-verified-export) · [View](../../requirements/mobile-previews/44-14.png) | If the owner switches to encrypted output, return only after the destination confirms a readable encrypted artifact. Report time, safe label, counts and external custody. Clear deletion proof. | US1 · SC-001 · [FR-001](../../specs/008-mobile-data-portability/contracts/interactions.md#fr-001) | T008 · T006 · T010 · T021 |
| [008-US1-P36-16-P36.14](../../openspec/changes/define-mobile-data-portability/specs/mobile-data-portability/spec.md#scenario-p36-16-bound-a-plaintext-migration) · [View](../../requirements/mobile-previews/44-14.png) | Require a fresh vault passphrase, separate consent and a final revision match. If the source changed, discard consent and reopen scope review. | US1 · SC-001 · [FR-001](../../specs/008-mobile-data-portability/contracts/interactions.md#fr-001) | T008 · T006 · T010 · T021 |
| [008-US1-P36-03-P36.14](../../openspec/changes/define-mobile-data-portability/specs/mobile-data-portability/spec.md#scenario-p36-03-choose-export-protection) · [View](../../requirements/mobile-previews/44-14.png) | Name the vault and destination. Require an explicit decision to continue with exposed content or return to encrypted backup. | US1 · SC-001 · [FR-001](../../specs/008-mobile-data-portability/contracts/interactions.md#fr-001) | T008 · T006 · T010 · T021 |
| [008-US1-P36-09-P36.14](../../openspec/changes/define-mobile-data-portability/specs/mobile-data-portability/spec.md#scenario-p36-09-warn-before-readable-export) · [View](../../requirements/mobile-previews/44-14.png) | Keep exposure consent separate from authentication. Cancel leaves no completed export or success receipt. | US1 · SC-001 · [FR-001](../../specs/008-mobile-data-portability/contracts/interactions.md#fr-001) | T008 · T006 · T010 · T021 |

[Screen index](#screen-index)

### Screen P37.8

**Device sync** · Suggested label “Check sync on each device”

Keep pending work visible when the service is unavailable. Refreshing status cannot start a merge.

| Combination and visual | Observable result for this screen | Story and checks | Tasks |
| --- | --- | --- | --- |
| [008-US3-P37-15-P37.8](../../openspec/changes/define-mobile-data-portability/specs/mobile-data-portability/spec.md#scenario-p37-15-keep-restored-data-out-of-automatic-sync) · [View](../../requirements/mobile-previews/45-08.png) | Mark the recovered copy “Separate copy”. Preserve the original sync target and backup schedule. | US3 · SC-003 · [FR-002](../../specs/008-mobile-data-portability/contracts/interactions.md#fr-002) | T018 · T019 · T020 · T021 |
| [008-US2-P37-02-P37.8](../../openspec/changes/define-mobile-data-portability/specs/mobile-data-portability/spec.md#scenario-p37-02-resolve-concurrent-edits) · [View](../../requirements/mobile-previews/45-08.png) | Surface concurrent changes as “Review needed” with both device labels. Keep the candidates recoverable. | US2 · SC-002 + SC-003 · [FR-002](../../specs/008-mobile-data-portability/contracts/interactions.md#fr-002) | T015 · T013 · T016 · T021 |
| [008-US2-P37-07-P37.8](../../openspec/changes/define-mobile-data-portability/specs/mobile-data-portability/spec.md#scenario-p37-07-identify-the-origin-of-a-change) · [View](../../requirements/mobile-previews/45-08.png) | Separate last successful sync from queued work and errors on each profile. Do not re-enroll a removed device. | US2 · SC-002 + SC-003 · [FR-002](../../specs/008-mobile-data-portability/contracts/interactions.md#fr-002) | T015 · T013 · T016 · T021 |

[Screen index](#screen-index)

### Screen P37.9

**Device activity** · Suggested label “Inspect device activity”

A late update from a removed profile cannot change the current vault. Show its last confirmed status.

| Combination and visual | Observable result for this screen | Story and checks | Tasks |
| --- | --- | --- | --- |
| [008-US3-P37-15-P37.9](../../openspec/changes/define-mobile-data-portability/specs/mobile-data-portability/spec.md#scenario-p37-15-keep-restored-data-out-of-automatic-sync) · [View](../../requirements/mobile-previews/45-09.png) | Distinguish restore activity from live synchronization. Check an interrupted restore by the original receipt before a new comparison. | US3 · SC-003 · [FR-002](../../specs/008-mobile-data-portability/contracts/interactions.md#fr-002) | T018 · T019 · T020 · T021 |
| [008-US2-P37-02-P37.9](../../openspec/changes/define-mobile-data-portability/specs/mobile-data-portability/spec.md#scenario-p37-02-resolve-concurrent-edits) · [View](../../requirements/mobile-previews/45-09.png) | Identify the two edits based on the same version. Open a private comparison without choosing a winner by timestamp. | US2 · SC-002 + SC-003 · [FR-002](../../specs/008-mobile-data-portability/contracts/interactions.md#fr-002) | T015 · T013 · T016 · T021 |
| [008-US2-P37-07-P37.9](../../openspec/changes/define-mobile-data-portability/specs/mobile-data-portability/spec.md#scenario-p37-07-identify-the-origin-of-a-change) · [View](../../requirements/mobile-previews/45-09.png) | Show origin, last success, pending edits and failures by profile. Recheck its authority before applying any delayed result. | US2 · SC-002 + SC-003 · [FR-002](../../specs/008-mobile-data-portability/contracts/interactions.md#fr-002) | T015 · T013 · T016 · T021 |

[Screen index](#screen-index)

### Screen P37.10

**Compare changes** · Suggested label “Compare both versions”

Keep values masked until authorized. Cancellation or a new revision preserves both candidates and clears the proposed choice.

| Combination and visual | Observable result for this screen | Story and checks | Tasks |
| --- | --- | --- | --- |
| [008-US3-P37-15-P37.10](../../openspec/changes/define-mobile-data-portability/specs/mobile-data-portability/spec.md#scenario-p37-15-keep-restored-data-out-of-automatic-sync) · [View](../../requirements/mobile-previews/45-10.png) | Require an explicit choice to compare the isolated copy with the live vault. A successful restore cannot preselect a merge. | US3 · SC-003 · [FR-002](../../specs/008-mobile-data-portability/contracts/interactions.md#fr-002) | T018 · T019 · T020 · T021 |
| [008-US2-P37-02-P37.10](../../openspec/changes/define-mobile-data-portability/specs/mobile-data-portability/spec.md#scenario-p37-02-resolve-concurrent-edits) · [View](../../requirements/mobile-previews/45-10.png) | Show which fields differ and which device supplied each version. Offer a deliberate choice or preserving both when allowed. | US2 · SC-002 + SC-003 · [FR-002](../../specs/008-mobile-data-portability/contracts/interactions.md#fr-002) | T015 · T013 · T016 · T021 |
| [008-US2-P37-08-P37.10](../../openspec/changes/define-mobile-data-portability/specs/mobile-data-portability/spec.md#scenario-p37-08-resolve-concurrent-edits) · [View](../../requirements/mobile-previews/45-10.png) | Verify both current revisions and write rights before confirmation. If either moved, reload the private comparison. | US2 · SC-002 + SC-003 · [FR-002](../../specs/008-mobile-data-portability/contracts/interactions.md#fr-002) | T015 · T013 · T016 · T021 |

[Screen index](#screen-index)

### Screen P37.11

**Conflict resolved** · Suggested label “Check the conflict result”

Show “Resolution unconfirmed” until the service verifies the chosen outcome. Retry status without repeating the write.

| Combination and visual | Observable result for this screen | Story and checks | Tasks |
| --- | --- | --- | --- |
| [008-US3-P37-15-P37.11](../../openspec/changes/define-mobile-data-portability/specs/mobile-data-portability/spec.md#scenario-p37-15-keep-restored-data-out-of-automatic-sync) · [View](../../requirements/mobile-previews/45-11.png) | Identify exactly which merge was confirmed. A separate recovered copy stays outside automatic sync and retains its prior schedule. | US3 · SC-003 · [FR-002](../../specs/008-mobile-data-portability/contracts/interactions.md#fr-002) | T018 · T019 · T020 · T021 |
| [008-US2-P37-02-P37.11](../../openspec/changes/define-mobile-data-portability/specs/mobile-data-portability/spec.md#scenario-p37-02-resolve-concurrent-edits) · [View](../../requirements/mobile-previews/45-11.png) | Confirm the chosen version or both preserved entries before clearing the conflict. Recompute remaining work. | US2 · SC-002 + SC-003 · [FR-002](../../specs/008-mobile-data-portability/contracts/interactions.md#fr-002) | T015 · T013 · T016 · T021 |
| [008-US2-P37-08-P37.11](../../openspec/changes/define-mobile-data-portability/specs/mobile-data-portability/spec.md#scenario-p37-08-resolve-concurrent-edits) · [View](../../requirements/mobile-previews/45-11.png) | Bind the receipt to both compared revisions. A new conflict keeps both candidates available for another review. | US2 · SC-002 + SC-003 · [FR-002](../../specs/008-mobile-data-portability/contracts/interactions.md#fr-002) | T015 · T013 · T016 · T021 |

[Screen index](#screen-index)
