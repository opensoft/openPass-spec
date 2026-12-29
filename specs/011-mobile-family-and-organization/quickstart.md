# Quickstart — Manage membership, succession and recovery

**openPass · 011-mobile-family-and-organization · P38–P40**

[Plan](plan.md) · [Research](research.md) · [Data model](data-model.md) · [Interaction contracts](contracts/interactions.md) · **Quickstart**

## Local document check

Use a shell at the root of the matching spec worktree. Python 3 is sufficient. This read-only check compares the mapped cases with the adopted scenarios and checks the contract headings. It exercises no product behavior.

```sh
cd "$(git rev-parse --show-toplevel)/specs/011-mobile-family-and-organization" || exit 1
python3 - <<'PY'
from pathlib import Path
import re
for name in ('spec.md', 'plan.md', 'research.md', 'data-model.md', 'contracts/interactions.md', 'quickstart.md'):
    assert Path(name).stat().st_size > 0, name
mapping = Path('acceptance.md').read_text(encoding='utf-8')
ids = re.findall(r'^\| \[((?:MX|[MPWX]\d\d)-\d\d) ', mapping, re.M)
contracts = Path('contracts/interactions.md').read_text(encoding='utf-8')
headings = re.findall(r'^## (FR-\d{3})$', contracts, re.M)
assert headings == re.findall(r'^## (FR-\d{3})$', mapping, re.M)
sources = Path('../../openspec/changes/define-mobile-family-and-organization/specs')
adopted = []
for source in sources.glob('*/spec.md'):
    text = source.read_text(encoding='utf-8')
    adopted.extend(re.findall(r'^#### Scenario: (\S+) ', text, re.M))
assert sorted(ids) == sorted(adopted)
assert len(ids) == len(set(ids)) == 49
print(len(ids), "distinct planned cases")
PY
```

Expect `49 distinct planned cases`. For the full review, open each [acceptance row](acceptance.md), including additional conditions in its linked scenario.

## Fictional walkthrough

Use River household and Northstar at northstar.example. Give Jamie Reed a direct Editor grant to Northstar studio and a Design team Viewer path. Simulate DNS, notices, time and two independent helper identities.

Use a fresh copy for each branch. Advance a simulated clock and inject missing, delayed or conflicting replies at the stated boundary. Compare these results with the [interaction contracts](contracts/interactions.md).

| Action | Expected observation |
| --- | --- |
| Remove Jamie from Design team. Compare the same operation for a member losing the final path. | Jamie keeps direct Editor. Final access loss denies use and shows any required key rotation. |
| Start a company transfer and remove successor eligibility before acceptance. Repeat with a valid active admin. | The stale decision changes nothing. A fresh confirmed handoff leaves one owner and the former owner an Admin. |
| Submit one company helper twice, then present two eligible holders with complete owner proof. | A repeated vote counts once. A valid set permits one recovery and no helper access. |
| Start a seven-day emergency request across a zone change. Miss a required notice, then compare with a successful independent request. | Failure blocks release. The eligible request opens at 168 hours and closes by hour 192 even if first viewed late. |

## Story checks

### 1. Understand what membership grants

Withdraw a household invitation. Remove Jamie Reed from a Design team that provides Viewer access alongside a direct Editor grant.

**SC-001** · No membership action creates implicit Personal access. Every surviving independent grant appears in the preview.

[P38-07](../../openspec/changes/define-mobile-family-and-organization/specs/mobile-family-and-organization/spec.md#scenario-p38-07-resolve-the-original-invitation-once) · [P38-12](../../openspec/changes/define-mobile-family-and-organization/specs/mobile-family-and-organization/spec.md#scenario-p38-12-compare-effective-group-permissions)

### 2. Hand over management without losing coverage

Compare a verified acceptance with expiry and with a loss of administrator eligibility before the departing owner can leave.

**SC-002** · The scope has one owner before and after transfer. New invitations default to seven days and transfers to 24 hours, subject to shorter limits.

[P38-16](../../openspec/changes/define-mobile-family-and-organization/specs/mobile-family-and-organization/spec.md#scenario-p38-16-verify-the-intended-successor-independently) · [P38-22](../../openspec/changes/define-mobile-family-and-organization/specs/mobile-family-and-organization/spec.md#scenario-p38-22-recheck-a-departing-administrator)

### 3. Add independent recovery approval

Count repeated responses by one person, then compare a complete valid set with a request missing a current proof.

**SC-003** · A household plan needs one designated helper and a company plan two distinct approvers unless stricter policy applies. An assisted recovery request expires within 24 hours.

[P39-11](../../openspec/changes/define-mobile-family-and-organization/specs/mobile-family-and-organization/spec.md#scenario-p39-11-refuse-a-plan-without-enough-approvers) · [P39-13](../../openspec/changes/define-mobile-family-and-organization/specs/mobile-family-and-organization/spec.md#scenario-p39-13-consume-one-approved-recovery)

### 4. Release temporary viewing only when due

Use a seven-day plan, change time zone and simulate failed required notice delivery. Compare with an eligible late first view.

**SC-004** · Views are limited to the designated vaults for at most 24 hours after scheduled release. No viewing period starts from invitation acceptance.

[P40-12](../../openspec/changes/define-mobile-family-and-organization/specs/mobile-family-and-organization/spec.md#scenario-p40-12-set-both-service-deadlines) · [P40-13](../../openspec/changes/define-mobile-family-and-organization/specs/mobile-family-and-organization/spec.md#scenario-p40-13-resolve-notice-failure-or-cancellation)

## Approved clarification checks

**A08** · Lose a release receipt and withhold access. Let an earlier cancellation win. In a separate released case, lose a closure receipt and verify timely closure, an outstanding notice and an accurate record of prior viewing. [P40-06](../../openspec/changes/define-mobile-family-and-organization/specs/mobile-family-and-organization/spec.md#scenario-p40-06-check-waiting-and-alert-policy) · [P40-12](../../openspec/changes/define-mobile-family-and-organization/specs/mobile-family-and-organization/spec.md#scenario-p40-12-set-both-service-deadlines) · [P40-13](../../openspec/changes/define-mobile-family-and-organization/specs/mobile-family-and-organization/spec.md#scenario-p40-13-resolve-notice-failure-or-cancellation) · [P40-14](../../openspec/changes/define-mobile-family-and-organization/specs/mobile-family-and-organization/spec.md#scenario-p40-14-close-a-beneficiary-view)

## Later qualification

Repeat on each supported client with disposable data and simulated dependencies. Check focus and reading order with a keyboard, enlarged text and a screen reader. Confirm that a locked or retired view exposes no protected value through history, notifications or accessible labels.

Membership, admin status and domain proof grant no Personal data or recovery power. Preserve the current owner until the intended successor separately verifies and accepts.

Record the case, exact client and service revisions, fixture, preconditions, expected result and sanitized observation. Report pass, fail, blocked, skipped and unknown separately. Clear disposable state between runs. No product result is asserted here.
