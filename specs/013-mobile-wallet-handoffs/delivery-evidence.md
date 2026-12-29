# 013 · Connect passkey and agent sign-ins

**openPass · Step 14 of 14 · Evidence plan approved by Brett · 2026-12-28 · Design and specification only**

[Evidence guide](../../requirements/mobile-delivery-evidence.md) · [Approved scope](delivery-scope.md) · [Dependency decisions](delivery-dependencies.md) · [Examples](delivery-handoff.md) · [Criteria](acceptance.md) · [Tasks](tasks.md)

**Fictional setup** · Use an independently accessible Personal vault and an unavailable wallet. In Next model a versioned X01 response and distinct website and app callers. X02 is outside both scopes.

**Sources to check** · Compare the original caller, lookup scope, exact login revision and wallet consent independently. No account confirmation can substitute for registration or sign-in.

## Evidence by scope

| Review | Cases touched | Route and case rows | Behavior | Safeguards | Client observations |
| --- | --- | --- | --- | --- | --- |
| First | 3 | 15 | 0 | 29 | 29 |
| Through Next | 12 | 46 | 48 | 29 | 77 |

| Client | First | Next additions | Required distinction |
| --- | --- | --- | --- |
| WEB | 14 | 26 | Record browser and service separately. Include focus and status after the return. |
| VAULT | 15 | 22 | Require a matching Vault build and separate device evidence. |

**Build reference needed** · 31 Vault observations have no Vault build check directly linked by their setup, foundation, record, rule, view, flow or close tasks. Identify a matching build before relying on them. A browser or Autofill result cannot qualify the Vault client.

**X01 remains conditional** · Withhold positive sign-in claims across all 48 behavior targets, including returns without a direct N013-T008 tag. The 29 First targets cover safeguards only. Require compatible, versioned provider and consumer evidence. No X02 target is selected.

## Story observations

Counts below use original route and case rows before separating clients. Each linked example illustrates one selected row. Follow every applicable condition in [cases.csv](../../requirements/mobile-delivery-evidence/cases.csv) within the exact [client boundary](../../requirements/mobile-delivery-evidence/observations.csv). The full story title can include excluded work.

### US1 · Check before linking a passkey

**First** · 15 limit · [X01-13](../../openspec/changes/define-mobile-wallet-handoffs/specs/mobile-wallet-handoffs/spec.md#scenario-x01-13-distinguish-a-lookup-failure-from-absence) on X01.1 · **Next additions** · 16 behavior · [X01-06](../../openspec/changes/define-mobile-wallet-handoffs/specs/mobile-wallet-handoffs/spec.md#scenario-x01-06-connect-the-chosen-accounts) on X01.1

**Record** · First distinguish unavailable or stale lookup from absence and preserve standalone exit. Next model exact account and relying-party comparison separately from consent. **Interruption** · Expire lookup by 60 seconds or lock the source. Require a fresh lookup, zero automatic bindings and no fallback submission.

Positive X01 remains on hold. Passkeys stay in openWallet. Review T005, T006, T007, T008 for VAULT, WEB only where the row matches.

### US2 · Return only to the original requester

**First** · — · **Next additions** · 15 behavior · [X01-09](../../openspec/changes/define-mobile-wallet-handoffs/specs/mobile-wallet-handoffs/spec.md#scenario-x01-09-complete-a-web-sign-in) on X01.9

**Record** · Keep browser origin evidence separate from Android Vault package and signer evidence. Require a matching original request and distinct wallet confirmation. **Interruption** · Change origin, package, signer or selected login before return. Require zero results and zero fallback passwords delivered to the replacement caller.

Conditional design only. Android Autofill cannot qualify this return. Review T010, T011, T012 for VAULT, WEB only where the row matches.

### US3 · Authorize a single enrolled agent operation

**Deferred in both scopes** · X02 agent sign-in stays deferred. A human review cannot establish wallet authority and broker admission for one operation. No dispatch or account selection.

### US4 · Account for a revocation in flight

**Deferred in both scopes** · X02 revocation and provider follow-up remain deferred. A lost response cannot authorize another debit or dispatch. Unconfirmed external sign-out remains unknown. No linked operation or provider result.

## Dependencies and returns

| From | Producer → entry → joint case | First / through Next | Required comparison |
| --- | --- | --- | --- |
| [004](../004-mobile-onboarding/delivery-evidence.md) | M10-11 → X01-07 → X01-07 | Absent / Paired | In Next discard the lookup if Personal locked or the selected revision changed while away. |
| [005](../005-mobile-vault-items/delivery-evidence.md) | P06-05 → X01-07 → X01-14 | Absent / Paired | In Next reject a changed caller without using a password. Verify web and Android callers independently. |
| [009](../009-mobile-account-controls/delivery-evidence.md) | P27-08 → X01-12 → X01-12 | Limit / Limit | Check standalone exit only. Account-method approval supplies no link or sign-in authority. |
| openWallet 026 | W01-12 → X01-13 → X01-13 | Limit / Limit | Keep the unsupported-version response. Withhold positive X01 until compatible provider and lookup fixtures are independently established. |
| openWallet 027 | W04-14 → X01-06 → X02-07 | Absent / Absent | No agent operation is selected. A personal wallet link cannot establish workload identity or a grant. |
| openWallet 028 | W10-05 → X01-13 → X02-12 | Absent / Absent | No agent operation is selected. Keep policy, ancestor and hold checks independent of personal lookup. |
| openWallet 029 | W12-15 → X01-07 → X02-13 | Absent / Absent | No agent operation is selected. A human choice cannot grant admission or clear an outstanding provider result. |

**Return records** · X01.5 → P04.1 (013 to 013), X01.18 → P03.1 (013 to 013), W01.13 → X01.1 (026 to 013), W12.9 → X02.3 (029 to 013). Check both the original and stale return. The originating product holds the plan.

Use [joint.csv](../../requirements/mobile-delivery-evidence/joint.csv) for separate entry, client and authority results. A local return leaves the joint outcome open. Revisit earlier records if permissions, operation or revision change.

## Required comparisons

| Review | Tasks | Distinct TS / browser / Python paths | Direct decisions | Earlier decisions to repeat | File transitions in scope |
| --- | --- | --- | --- | --- | --- |
| First | 8 | 4 / 3 / 0 | F013-T008, F013-T022 | — | 3 |
| Through Next | 13 | 6 / 5 / 0 | N013-T008, N013-T022 | — | 7 |

**Independent branch** · If the separate incident revision enters a future comparison, recheck src/human-vault/server.ts at T008, T012, T018, T021. Limit the claim to the applicable tasks and repeat affected later checks. No branch evidence is imported.

Trace each [task](../../requirements/mobile-delivery-evidence/checks.csv) to its retained predecessors and peer, including inherited restrictions. For each [recheck](../../requirements/mobile-delivery-evidence/rechecks.csv), compare the accepted input and receiving revision. Keep earlier results separate. A missing original result prevents credit for the dependent effect.

## Review status

| Open item | Timing | Proposed reviewer |
| --- | --- | --- |
| [3.1](../../openspec/changes/define-mobile-wallet-handoffs/tasks.md) | Scope review | Product and design reviewers |
| [3.2](../../openspec/changes/define-mobile-wallet-handoffs/tasks.md) | Before implementation | Delivery owner to be named |
| [3.3](../../openspec/changes/define-mobile-wallet-handoffs/tasks.md) | Before implementation | Product and security reviewers |

Brett approved this evidence plan on 2026-12-28 under [EP01–EP06](../../requirements/mobile-delivery-evidence.md#approved-decisions) for design and specification only. Preserve every [open obligation](../../requirements/mobile-delivery-evidence/reviews.csv). No candidate, owner or product result is recorded. Keep the [observation worksheet](../../requirements/mobile-delivery-evidence/observation.md) blank.

Previous openWallet 029
