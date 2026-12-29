# 005 · Save and use private items

**openPass · Step 02 of 14 · Evidence handoff approved by Brett · 2026-12-28 · Design and specification only**

[Approved EH01–EH06](../../requirements/mobile-delivery-evidence-handoff.md#approved-decisions) · [Approved readiness](delivery-evidence-readiness.md) · [Evidence plan](delivery-evidence.md) · [First](#first) · [Through Next](#through-next) · [Review obligations](#review-obligations) · [Blank transfer sheet](../../requirements/mobile-delivery-evidence-handoff/transfer.md)

**Collection on hold** · No candidate, reviewer assignment, attempt or result. All examples describe future comparisons with fictional inputs.

## Recipient and clipboard ownership

**Request** · Have the browser reviewer identify the current origin and the Autofill reviewer identify the requesting package and signer. Ask the vault reviewer separately which login revision could be written.

**What to return** · Return a changed caller to fresh selection. If delivery or storage cannot be counted independently, leave that effect unknown. Preserve an unrelated clipboard replacement when a timer expires.

**Keep separate** · Keep P06.2 with FILL for 005 → 012. P06-05 in 005 → 013 cannot verify a browser or Vault caller. Carry the P08-13 restriction into 006 without opening the deferred card workflow.

Use [packets](../../requirements/mobile-delivery-evidence-handoff/packets.csv) to find the proposed reviewer and the exact check, path and gate lines. Filter [lookup](../../requirements/mobile-delivery-evidence-handoff/lookup.csv) by the packet column for your scope. Each question below is one example. Retain every selected plan and the exclusions in [cases](../../requirements/mobile-delivery-evidence/cases.csv).

## First

| Packet | Plans | New in Next | Behavior | Isolate branches | Guard only | Conditional X01 |
| --- | --- | --- | --- | --- | --- | --- |
| `F-005-WEB` | 48 | — | 37 | 11 | 0 | 0 |
| `F-005-VAULT` | 29 | — | 29 | 0 | 0 | 0 |
| `F-005-FILL` | 19 | — | 8 | 11 | 0 | 0 |

**F-005-WEB** · [P06-03 · Invalidate the request](../../openspec/changes/define-mobile-vault-items/specs/mobile-vault-items/spec.md#scenario-p06-03-invalidate-the-request) · P06.1 · Isolate branches

`005-US1-P06-03-P06.1@WEB` · [Observation](../../requirements/mobile-delivery-evidence/observations.csv) line 259 · [Target](../../requirements/mobile-delivery-evidence-readiness/targets.csv) line 247 · [Indirect rechecks](../../requirements/mobile-delivery-evidence-handoff/impact.csv) `F-005-I01`

After an origin change, can the recipient and service separately account for zero fills and zero saves? Exclude Autofill.

**F-005-VAULT** · [P04-05 · Respect clipboard ownership](../../openspec/changes/define-mobile-vault-items/specs/mobile-vault-items/spec.md#scenario-p04-05-respect-clipboard-ownership) · P04.1 · Behavior

`005-US1-P04-05-P04.1@VAULT` · [Observation](../../requirements/mobile-delivery-evidence/observations.csv) line 214 · [Target](../../requirements/mobile-delivery-evidence-readiness/targets.csv) line 202 · [Indirect rechecks](../../requirements/mobile-delivery-evidence-handoff/impact.csv) `F-005-I01`

Which clipboard entry still belongs to Vault at lock? Ask for the timer and replacement sequence without copied text. Match 29 Vault targets to applicable verified builds.

**F-005-FILL** · [P06-03 · Invalidate the request](../../openspec/changes/define-mobile-vault-items/specs/mobile-vault-items/spec.md#scenario-p06-03-invalidate-the-request) · P06.2 · Isolate branches

`005-US1-P06-03-P06.2@FILL` · [Observation](../../requirements/mobile-delivery-evidence/observations.csv) line 260 · [Target](../../requirements/mobile-delivery-evidence-readiness/targets.csv) line 248 · [Indirect rechecks](../../requirements/mobile-delivery-evidence-handoff/impact.csv) `F-005-I01`

Which requesting app lost authority? Ask for a package and signer comparison, safe restart and independent zero delivery and save counts.

**Recheck here** · 6 [client comparisons](../../requirements/mobile-delivery-evidence-handoff/comparisons.csv) at step 02 for First. Joint comparison 6. Check each additional hold before interpreting coverage.

**Later reviews** · [006](../006-mobile-organization-and-search/delivery-evidence-handoff.md) (F-D005-006, F-RP13.2) · [007](../007-mobile-sharing/delivery-evidence-handoff.md) (F-D005-007) · [008](../008-mobile-data-portability/delivery-evidence-handoff.md) (F-D005-008) · [010](../010-mobile-access-continuity/delivery-evidence-handoff.md) (F-D005-010) · [012](../012-mobile-security-fixes/delivery-evidence-handoff.md) (F-D005-012) · [013](../013-mobile-wallet-handoffs/delivery-evidence-handoff.md) (F-D005-013, F-RX01.5). Send only scoped references or an explicit gap. A listed route can be excluded.

**[Rechecks](../../requirements/mobile-delivery-evidence-handoff/rechecks.csv)** · 4 applicable file comparisons, 0 excluded. Review F005-T021.

## Through Next

| Packet | Plans | New in Next | Behavior | Isolate branches | Guard only | Conditional X01 |
| --- | --- | --- | --- | --- | --- | --- |
| `N-005-WEB` | 61 | 13 | 49 | 11 | 1 | 0 |
| `N-005-VAULT` | 29 | 0 | 29 | 0 | 0 | 0 |
| `N-005-FILL` | 19 | 0 | 8 | 11 | 0 | 0 |

**N-005-WEB** · [P07-07 · Copy only the requested text](../../openspec/changes/define-mobile-vault-items/specs/mobile-vault-items/spec.md#scenario-p07-07-copy-only-the-requested-text) · P07.1 · Behavior

`005-US2-P07-07-P07.1@WEB` · [Observation](../../requirements/mobile-delivery-evidence/observations.csv) line 297 · [Target](../../requirements/mobile-delivery-evidence-readiness/targets.csv) line 1155 · [Indirect rechecks](../../requirements/mobile-delivery-evidence-handoff/impact.csv) `N-005-I02`

Does a stale range fail without a whole-note copy, and does a newer clipboard owner survive the older timer under P04-05? Separate selected assertions on [path](../../requirements/mobile-delivery-evidence-readiness/paths.csv) line 178. Review P04-05 on this client.

**N-005-VAULT** · [P04-05 · Respect clipboard ownership](../../openspec/changes/define-mobile-vault-items/specs/mobile-vault-items/spec.md#scenario-p04-05-respect-clipboard-ownership) · P04.2 · Behavior

`005-US1-P04-05-P04.2@VAULT` · [Observation](../../requirements/mobile-delivery-evidence/observations.csv) line 216 · [Target](../../requirements/mobile-delivery-evidence-readiness/targets.csv) line 1074 · [Indirect rechecks](../../requirements/mobile-delivery-evidence-handoff/impact.csv) `N-005-I01`

Would an earlier timer leave an unrelated later copy intact on this build? Keep browser note coverage separate. Match 29 Vault targets to applicable verified builds.

**N-005-FILL** · [P06-03 · Invalidate the request](../../openspec/changes/define-mobile-vault-items/specs/mobile-vault-items/spec.md#scenario-p06-03-invalidate-the-request) · P06.2 · Isolate branches

`005-US1-P06-03-P06.2@FILL` · [Observation](../../requirements/mobile-delivery-evidence/observations.csv) line 260 · [Target](../../requirements/mobile-delivery-evidence-readiness/targets.csv) line 1118 · [Indirect rechecks](../../requirements/mobile-delivery-evidence-handoff/impact.csv) `N-005-I01`

Could an old confirmation reach a replacement app? Check caller identity and zero effects again before comparing with 012. Keep 013 separate.

Reassess the applicability of 96 earlier targets. Preserve each earlier claim boundary and compare changed dependencies before reuse.

**Recheck here** · 6 [client comparisons](../../requirements/mobile-delivery-evidence-handoff/comparisons.csv) at step 02 for Through Next. Joint comparison 6. Check each additional hold before interpreting coverage.

**Later reviews** · [006](../006-mobile-organization-and-search/delivery-evidence-handoff.md) (N-D005-006, N-RP13.2) · [007](../007-mobile-sharing/delivery-evidence-handoff.md) (N-D005-007) · [008](../008-mobile-data-portability/delivery-evidence-handoff.md) (N-D005-008) · [010](../010-mobile-access-continuity/delivery-evidence-handoff.md) (N-D005-010) · [012](../012-mobile-security-fixes/delivery-evidence-handoff.md) (N-D005-012) · [013](../013-mobile-wallet-handoffs/delivery-evidence-handoff.md) (N-D005-013, N-RX01.5). Send only scoped references or an explicit gap. A listed route can be excluded.

**[Rechecks](../../requirements/mobile-delivery-evidence-handoff/rechecks.csv)** · 4 applicable file comparisons, 0 excluded. Review N005-T020, N-repeat-F005-T021.

## Review obligations

| Open item | When | Proposed reviewer | If missing |
| --- | --- | --- | --- |
| [3.1](../../openspec/changes/define-mobile-vault-items/tasks.md) | Scope review | Product and design reviewers | Return an ambiguous comparison for clarification before credit. |
| [3.2](../../openspec/changes/define-mobile-vault-items/tasks.md) | Before implementation | Delivery owner to be named | Hold implementation entry if any required decision or comparison is missing. |
| [3.3](../../openspec/changes/define-mobile-vault-items/tasks.md) | Before implementation | Product and security reviewers | Neither review supplies build, physical, pilot or release evidence. |

Use [gates](../../requirements/mobile-delivery-evidence-readiness/gates.csv) for the minimum record and timing. Return unresolved effects to the original authority with the permitted next lookup. Preserve the [decision](../../requirements/mobile-delivery-handoff/record.md) and [observation](../../requirements/mobile-delivery-evidence/observation.md) templates unchanged.

Previous [004](../004-mobile-onboarding/delivery-evidence-handoff.md) · Next [006](../006-mobile-organization-and-search/delivery-evidence-handoff.md)
