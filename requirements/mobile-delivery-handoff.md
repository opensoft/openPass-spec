# openPass mobile delivery handoff

**Brett approved H01–H06 for all 14 features · Design and specification only · 2026-12-28**

[Delivery order](#delivery-order) · [Approved decisions](#approved-decisions) · [Presentation](#presentation) · [Scope rows](mobile-delivery-handoff/scope.csv) · [Decision record](mobile-delivery-handoff/record.md) · [Design catalog](mobile-design-catalog.md)

**openPass** · 10 features · 33 stories · 608 cases · 1606 scope rows

Start with [004 US1](../specs/004-mobile-onboarding/delivery-handoff.md#us1). Resolve one Personal vault after a lost reply with the wallet unavailable. Treat the skip-import branch at P01.14 as Beta. Keep the two linked sign-in paths in 013 last. No owner, revision, client, tier, implementation date or release has been selected.

**Combined approval** · Brett approved H01–H06, all 14 feature handoffs, 90 interaction examples across 45 stories and both blank decision templates on 2026-12-28. “Approved all. Keep it design and spec only.” The [readiness criteria](mobile-delivery-readiness.md#approved-decisions) remain approved. All 302 implementation tasks and 43 mobile OpenSpec items remain open.

## Delivery order

Open the feature to find its starting state, who can confirm the result, story actions, recovery behavior and what the next feature may rely on. For the other product use `opensoft/openWallet-spec/requirements/mobile-delivery-handoff.md`. Direct inputs describe product dependencies. Previous edits are listed separately.

| Step | Feature | Inputs | Stories | Tasks | Cases | Scope rows |
| --- | --- | --- | --- | --- | --- | --- |
| 01 | [004 · Sign in and open Personal](../specs/004-mobile-onboarding/delivery-handoff.md) | Independent | 3 | 22 | 79 | 117 |
| 02 | [005 · Save and use private items](../specs/005-mobile-vault-items/delivery-handoff.md) | 004 | 3 | 21 | 83 | 107 |
| 03 | [006 · Find, organize and recover items](../specs/006-mobile-organization-and-search/delivery-handoff.md) | 004, 005 | 3 | 21 | 67 | 104 |
| 04 | [007 · Share a login or a vault](../specs/007-mobile-sharing/delivery-handoff.md) | 004, 005 | 3 | 21 | 47 | 155 |
| 05 | [008 · Move and back up Personal](../specs/008-mobile-data-portability/delivery-handoff.md) | 004, 005, 006 | 3 | 21 | 31 | 114 |
| 06 | [009 · Manage an account and its sessions](../specs/009-mobile-account-controls/delivery-handoff.md) | 004, 007, 008 | 3 | 21 | 62 | 177 |
| 07 | [010 · Recover access and limit device exposure](../specs/010-mobile-access-continuity/delivery-handoff.md) | 004, 005, 008, 009 | 3 | 22 | 64 | 273 |
| 08 | [011 · Manage membership, succession and recovery](../specs/011-mobile-family-and-organization/delivery-handoff.md) | 007, 009, 010 | 4 | 25 | 49 | 138 |
| 09 | [012 · Review and fix security findings](../specs/012-mobile-security-fixes/delivery-handoff.md) | 005, 006, 009, 010 | 4 | 24 | 99 | 321 |
| 10 | openWallet 026 · Set up and recover a wallet | Independent | 3 | 21 | 38 | 156 |
| 11 | openWallet 027 · Register agents and delegate work | 026 | 3 | 21 | 38 | 135 |
| 12 | openWallet 028 · Protect and contain agents | 027 | 3 | 20 | 48 | 167 |
| 13 | openWallet 029 · Decide and audit agent requests | 026, 027, 028 | 3 | 20 | 46 | 191 |
| 14 | [013 · Connect passkey and agent sign-ins](../specs/013-mobile-wallet-handoffs/delivery-handoff.md) | 004, 005, 009, 026, 027, 028, 029 | 4 | 22 | 27 | 100 |

<a id="decisions"></a>

## Approved decisions

### H01

**Prepare a separate decision for each client and scope.** Use the [blank record](mobile-delivery-handoff/record.md) to capture the owner, exact assembly, both leg revisions, differences, selected build, routes, exclusions and dated decisions. Resolve [open reviews](mobile-delivery-readiness/open-reviews.csv) at their stated point. In particular, 004 item 2.4 still needs an authorized handoff and 2.5 still needs release testing. Keep the approved [delivery order](mobile-delivery-plan.md#delivery-order) and [baseline](mobile-delivery-baseline.md#reference-revisions).

### H02

**Select by original route and owned case.** Filter [scope.csv](mobile-delivery-handoff/scope.csv) by case feature, story and source tier. Check preview ownership, screen references and the destination separately. Keep feature numbers qualified by product. Task IDs are local to the case feature. Record the selected row IDs and reasons for any exclusions. Repeat for each supported client. A screen reference opens its catalog section. A preview opens the original image. All file paths inside the CSV are relative to this spec repository.

Compare `009-US2-P30-01-P30.4` and `012-US4-P21-13-P30.4`. Both use the same alert surface. Opening a private alert in 009 cannot prove that a current response checklist exists in 012.

There are 2,255 unique case and preview combinations across the two files. They cover 778 cases on 621 previews leading to 574 destinations. Count distinct scenario IDs for coverage. Fourteen rows have different preview and case owners. Ten of the 47 reused routes change tiers, affecting 27 rows. Never promote a source or infer support from a reused destination.

### H03

**Carry both inputs and unfinished returns forward.** For each of 34 dependencies capture the actual producer revision, entry check and receiving case. In 17 the receiving case comes after the first story. Compare the two ends again for all 11 forward routes and four additional acceptance surfaces when the later feature is available. Record an unresolved return even if the simulated local flow was satisfactory. See [handoff examples](mobile-delivery-readiness/handoffs.csv).

**Preserve file order.** Use [work-order.csv](mobile-delivery-planning/work-order.csv) for all prerequisites. Across 45 task pairs, eight need an earlier feature’s edit before starting the pair and eight have additional earlier edits at the next common task. Two stories appear in both groups. Observe all 71 transfers, including the 18 outside direct product dependencies. A prior edit conveys no permission.

### H04

**Use both examples in each story as a review aid.** Each pair links to two adopted cases. Compare the visible state, focus, authority and service outcome at interruption. Across the 45 stories these are 90 distinct examples. The suggested status text applies only to its matching state. Use the established [presentation](#presentation), the screen’s approved exceptions and the [full case map](mobile-delivery-readiness/case-evidence.csv) for the rest of the selected scope. A sample establishes no test result.

### H05

**Keep observations separate.** Obtain evidence for the rule, rendered view, user flow and final check against the same candidate. Include setup, foundation and record tasks from the original order. Capture the original operation alias and outstanding service result before deciding if another action is safe. Require separate browser evidence for the 76 proposed browser paths excluded by the default test pattern. Map the seven Android checks to their named projects and record physical behavior separately. See [qualification limits](mobile-delivery-readiness.md#e05). A planned selector supplies no evidence that a check exists or passed.

### H06

**Close each integration independently.** For W01.13 → X01.1, verify the caller, selected accounts, consent and lookup freshness. A wallet connection alone saves no association. For W12.9 → X02.3, a human selection alone permits no agent action. Require current wallet authority and a matching independent broker decision before admission. Repeat with the other path unavailable. Preserve ordinary openPass use, passkey custody in openWallet and any unconfirmed provider follow-up. See [E06](mobile-delivery-readiness.md#e06).

## Presentation

Use [Screen 32](mobile-design-catalog.md#32-shared-vaults) and its local review original `openpass-review-shared-vaults.html` as a reference for openPass. Retain the centered device shield and a separately named account action. Keep device verification distinct from vault unlock.

| Reference | Light | Dark | Application |
| --- | --- | --- | --- |
| `--paper` / `--tile` | #f6f8f6 / #fff | #131e1c / #1e2b29 | Page and grouped content |
| `--ink` / `--dim` | #172b29 / #516662 | #edf6f2 / #b5c9c5 | Primary text and explanation |
| `--leaf` / `--red` | #08694f / #a32840 | #94ebcf / #ffb1bc | Main action and destructive warning with text |

The reference uses system type at 14px with 1.43 line height, `--pad32` of 13px above and below shared rows and a 60px center column for the shield. At a container width of 358px or less the bar uses 9px side padding. At 350px or less the picker gap is 8px. The 388px review frame is illustrative. Let the content grow.

These are reference measurements from the design originals. Apply the selected screen’s own variants first. Brett approved the following interaction guidance for design and specification only.

| Component and inputs | Expected behavior |
| --- | --- |
| Heading and scope · identity, role, revision | Place context before the effect and confirmation. Show the full authorized destination before a consequential choice. Wrap long translated names and isolate mixed-direction identifiers. Preserve existing field limits. |
| Result list · scope, count, freshness, state | Distinguish empty, loading, incomplete, stale, denied and unavailable. Ignore responses for retired views. Retain safe current information on transient failure. Clear protected labels and counts on lock or loss of scope. |
| Action · target, permission, busy state | Use a full text label, 44px minimum control height and a visible focus indicator. Show disabled reasons in adjacent text. Hover and press provide feedback only. Confirm once on activation, prevent a second submission and offer status recovery after an uncertain write. |
| Review and receipt · before, after, remaining rights, pending effects | Describe effects in words, including surviving access. Put cancel before destructive confirmation in focus order. Closing a view after submission leaves the operation outstanding. Show the original result once known. |

Use one reading column on narrow phones. Stack actions when labels wrap, keep the focused field above the keyboard and allow scrolling at large text sizes. At wider widths keep the same decision order. Make every gesture available as a named control. Use native button roles or equivalents, Enter or Space for activation, Back or Escape for safe dismissal and return focus to the invoking control if still valid. If it vanished, focus the surviving heading. Announce changed status once through a polite status region. Reserve immediate alerts for blocking errors. Avoid repeating countdown ticks or revealing protected values. Use immediate state changes without required animation. Respect reduced motion.

## Review limits

Approval covers the written handoff. No delivery record has been issued and no work has been authorized for implementation. Preserve all prior approvals, pins, the QA vault, draft store listing and closed live pilot. Product testing, physical acceptance, implementation, publication and release remain deferred. The [approved readiness revision](mobile-delivery-readiness.md#review-fingerprint) is `2cff6cdbdb7d45114c82306a0f72777b9c57b107e23a81a2096fdfcf51b9c912`.

## Review fingerprint

| Combined revision | SHA-256 |
| --- | --- |
| Reviewed before approval | `59c448cbebfd0fd9610f4f950eb5b485266a434d1fab401290b6379cf83637cb` |
| Approved on 2026-12-28 | `b1af7165f8a6216b31955a8031dd4d53f1ab4943102f856c99a2ef2ced3e1e9a` |

The approved revision records Brett’s decision in the two guides and all 14 handoffs. The story examples, both blank templates and all 2,255 unselected scope rows are unchanged.

Hash the 14 feature handoff files in step order. Then for openPass followed by openWallet include the blank record, scope CSV and handoff guide through the newline after Review limits. Exclude this fingerprint section.
