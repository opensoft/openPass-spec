# 006 · Smart collections that explain each match

**openPass · Future 03 · Design approved by Brett · Delivery deferred · 2026-12-29**

[Joint decisions](../../requirements/mobile-deferred-future.md#decisions) · [OpenSpec design](../../openspec/changes/define-mobile-organization-and-search/design.md#deferred-future-review) · [Requirements](spec.md) · [Plan](plan.md) · [Acceptance](acceptance.md) · [Tasks](tasks.md) · [Scope](delivery-scope.md)

Propose a private, live rule per vault. Begin in Manage on Screen 15. Preview changes immediately and persist only on Save.

**Predecessors** · [004](../004-mobile-onboarding/delivery-baseline.md), [005](../005-mobile-vault-items/delivery-baseline.md)

Use 004 for the active vault and 005 for authorized item summaries. Recompute after a change, on return and on loss of access. The rule creates no data or authority for sharing.

**What stays separate.** P12.1 is a single original preview with twelve distinct checks. The Work sample has five logins in total, two of them in Work, plus a studio address in Work. All returns two. Any returns six. A smart result is a link to an authorized original, never a move destination or a grant.

## Screen index

12 deferred combinations · 12 scenarios · 1 source preview. Each review uses fictional inputs. Brett approved the suggested labels and expected outcomes for design and specification only. Every client remains outside delivery for these rows.

| Preview | Suggested label | Rows | Destination |
| --- | --- | ---: | --- |
| [P12.1 · Smart collections](#screen-p121) | Preview smart collection | 12 | P12.1 · openPass |

## How to read the checks

The combination ID links to the adopted scenario and its trigger. Apply the stated outcome on this screen only. The task order in each row is rule, view, flow, then feature close. A second criterion indicates an additional check. It adds no scenario. See the [row register](../../requirements/mobile-deferred-future.csv) for exact source lines and return owners.

**When interrupted.** Discard an outdated calculation. A deleted collection cannot be replaced by one of the same name. Keep built-ins immutable, prevent smart-to-smart references and reject names reserved by built-in or manual collections. Return focus to the initiating control or a safe heading. Announce changes once in text, without reading protected values. On lost authority, redact the view and discard stale consent. Check the original operation before any retry.

### Screen P12.1

**Smart collections** · Suggested label “Preview smart collection”

Invalidate the old preview when the rule changes. A missing reference requires repair even under Any. Clear every draft, count and suggestion on vault loss.

| Combination and visual | Observable result for this screen | Story and checks | Tasks |
| --- | --- | --- | --- |
| [006-US1-P12-01-P12.1](../../openspec/changes/define-mobile-organization-and-search/specs/mobile-organization-and-search/spec.md#scenario-p12-01-combine-filters) · [View](../../requirements/mobile-design-catalog.md#16-smart-collections) | In Work logins switch All to Any. Replace AND with OR and the count of two with six distinct matches, refreshing the explanation and rows together. | US1 · SC-001 · [FR-002](../../specs/006-mobile-organization-and-search/contracts/interactions.md#fr-002) | T007 · T006 · T009 · T021 |
| [006-US1-P12-02-P12.1](../../openspec/changes/define-mobile-organization-and-search/specs/mobile-organization-and-search/spec.md#scenario-p12-02-refresh-membership) · [View](../../requirements/mobile-design-catalog.md#16-smart-collections) | Follow the saved collection ID through renames. Returning from a changed original refreshes membership without altering its manual links or revision. | US1 · SC-001 · [FR-002](../../specs/006-mobile-organization-and-search/contracts/interactions.md#fr-002) | T007 · T006 · T009 · T021 |
| [006-US1-P12-03-P12.1](../../openspec/changes/define-mobile-organization-and-search/specs/mobile-organization-and-search/spec.md#scenario-p12-03-narrow-visibility) · [View](../../requirements/mobile-design-catalog.md#16-smart-collections) | Remove a revoked match and its count immediately. Discard late results from the old account even if the vault name matches. | US1 · SC-001 · [FR-002](../../specs/006-mobile-organization-and-search/contracts/interactions.md#fr-002) | T007 · T006 · T009 · T021 |
| [006-US1-P12-04-P12.1](../../openspec/changes/define-mobile-organization-and-search/specs/mobile-organization-and-search/spec.md#scenario-p12-04-create-a-smart-collection) · [View](../../requirements/mobile-design-catalog.md#16-smart-collections) | Start New with All in the selected vault. Require a unique normalized name and a complete filter. Save opens the calculated results. | US1 · SC-001 · [FR-002](../../specs/006-mobile-organization-and-search/contracts/interactions.md#fr-002) | T007 · T006 · T009 · T021 |
| [006-US1-P12-05-P12.1](../../openspec/changes/define-mobile-organization-and-search/specs/mobile-organization-and-search/spec.md#scenario-p12-05-choose-a-filter) · [View](../../requirements/mobile-design-catalog.md#16-smart-collections) | Changing fields clears incompatible choices. Reject blank or equivalent duplicate conditions. Limit name comparisons to titles and expose only eligible values. | US1 · SC-001 · [FR-002](../../specs/006-mobile-organization-and-search/contracts/interactions.md#fr-002) | T007 · T006 · T009 · T021 |
| [006-US1-P12-06-P12.1](../../openspec/changes/define-mobile-organization-and-search/specs/mobile-organization-and-search/spec.md#scenario-p12-06-group-related-filters) · [View](../../requirements/mobile-design-catalog.md#16-smart-collections) | Indent one group level. Preview Home AND (Billing OR Physical) as two matching addresses. Removing the last child removes the group. | US1 · SC-001 · [FR-002](../../specs/006-mobile-organization-and-search/contracts/interactions.md#fr-002) | T007 · T006 · T009 · T021 |
| [006-US1-P12-07-P12.1](../../openspec/changes/define-mobile-organization-and-search/specs/mobile-organization-and-search/spec.md#scenario-p12-07-explain-each-result) · [View](../../requirements/mobile-design-catalog.md#16-smart-collections) | Tap a row for a plain-language test breakdown. Changing match mode here edits the same unsaved draft without opening the item. | US1 · SC-001 · [FR-002](../../specs/006-mobile-organization-and-search/contracts/interactions.md#fr-002) | T007 · T006 · T009 · T021 |
| [006-US1-P12-08-P12.1](../../openspec/changes/define-mobile-organization-and-search/specs/mobile-organization-and-search/spec.md#scenario-p12-08-distinguish-empty-and-unavailable-results) · [View](../../requirements/mobile-design-catalog.md#16-smart-collections) | Allow Save at zero valid matches. Disable it for empty or broken rules. Unknown findings and inapplicable roles pass neither test direction. | US1 · SC-001 · [FR-002](../../specs/006-mobile-organization-and-search/contracts/interactions.md#fr-002) | T007 · T006 · T009 · T021 |
| [006-US1-P12-09-P12.1](../../openspec/changes/define-mobile-organization-and-search/specs/mobile-organization-and-search/spec.md#scenario-p12-09-edit-or-duplicate-a-rule) · [View](../../requirements/mobile-design-catalog.md#16-smart-collections) | Duplicate stages a separate name. Offer Keep editing or Discard changes on exit. Omit editing on built-in views. | US1 · SC-001 · [FR-002](../../specs/006-mobile-organization-and-search/contracts/interactions.md#fr-002) | T007 · T006 · T009 · T021 |
| [006-US1-P12-10-P12.1](../../openspec/changes/define-mobile-organization-and-search/specs/mobile-organization-and-search/spec.md#scenario-p12-10-delete-only-the-rule) · [View](../../requirements/mobile-design-catalog.md#16-smart-collections) | Confirm “Delete this rule?” with its name and explain that all items stay. Never offer a smart rule as a move target. | US1 · SC-001 · [FR-002](../../specs/006-mobile-organization-and-search/contracts/interactions.md#fr-002) | T007 · T006 · T009 · T021 |
| [006-US1-P12-11-P12.1](../../openspec/changes/define-mobile-organization-and-search/specs/mobile-organization-and-search/spec.md#scenario-p12-11-protect-competing-changes) · [View](../../requirements/mobile-design-catalog.md#16-smart-collections) | Hide changes for readers. Compare access and revision again on Save or Delete. Offer the latest rule on conflict and reconcile a lost reply before retry. | US1 · SC-001 · [FR-002](../../specs/006-mobile-organization-and-search/contracts/interactions.md#fr-002) | T007 · T006 · T009 · T021 |
| [006-US1-P12-12-P12.1](../../openspec/changes/define-mobile-organization-and-search/specs/mobile-organization-and-search/spec.md#scenario-p12-12-make-the-rule-accessible) · [View](../../requirements/mobile-design-catalog.md#16-smart-collections) | Label outer and inner modes separately, announce count changes once and return focus to the edited filter. Keep rule details out of external messages. | US1 · SC-001 · [FR-002](../../specs/006-mobile-organization-and-search/contracts/interactions.md#fr-002) | T007 · T006 · T009 · T021 |

[Screen index](#screen-index)
