# Quickstart — Find, organize and recover items

**openPass · 006-mobile-organization-and-search · P11–P16**

[Plan](plan.md) · [Research](research.md) · [Data model](data-model.md) · [Interaction contracts](contracts/interactions.md) · **Quickstart**

## Local document check

Use a shell at the root of the matching spec worktree. Python 3 is sufficient. This read-only check compares the mapped cases with the adopted scenarios and checks the contract headings. It exercises no product behavior.

```sh
cd "$(git rev-parse --show-toplevel)/specs/006-mobile-organization-and-search" || exit 1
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
sources = Path('../../openspec/changes/define-mobile-organization-and-search/specs')
adopted = []
for source in sources.glob('*/spec.md'):
    text = source.read_text(encoding='utf-8')
    adopted.extend(re.findall(r'^#### Scenario: (\S+) ', text, re.M))
assert sorted(ids) == sorted(adopted)
assert len(ids) == len(set(ids)) == 67
print(len(ids), "distinct planned cases")
PY
```

Expect `67 distinct planned cases`. For the full review, open each [acceptance row](acceptance.md), including additional conditions in its linked scenario.

## Fictional walkthrough

Use two fictional vaults with similarly named logins, overlapping labels, one expired grant and two revisions of a note. Simulate code windows without real seeds.

Use a fresh copy for each branch. Advance a simulated clock and inject missing, delayed or conflicting replies at the stated boundary. Compare these results with the [interaction contracts](contracts/interactions.md).

| Action | Expected observation |
| --- | --- |
| Add one login to two collections and one matching rule, then delete the rule. | The same item remains in both collections with one identity. |
| Select the login near code expiry, then remove its grant. | Copy pauses. The results and shortcut lose access. |
| Restore a prior revision against a changed head and then a fresh comparison. | The first attempt stops. The confirmed one creates a single new revision. |

## Story checks

### 1. Find the same item in several views

File one login in overlapping collections and a saved rule, then delete the rule and change the login’s permissions.

**SC-001** · The same login keeps one identity across all views. A withdrawn grant leaves zero usable shortcuts to that item.

[P12-10](../../openspec/changes/define-mobile-organization-and-search/specs/mobile-organization-and-search/spec.md#scenario-p12-10-delete-only-the-rule) · [P16-07](../../openspec/changes/define-mobile-organization-and-search/specs/mobile-organization-and-search/spec.md#scenario-p16-07-run-an-eligible-shortcut)

### 2. Use the code for the right login

Prepare two same-named accounts, reject the first enrollment code and lock one source while viewing the code list.

**SC-002** · Zero unconfirmed enrollments count as enabled. Only current authorized accounts remain available to copy.

[P13-02](../../openspec/changes/define-mobile-organization-and-search/specs/mobile-organization-and-search/spec.md#scenario-p13-02-reject-incomplete-setup) · [P14-03](../../openspec/changes/define-mobile-organization-and-search/specs/mobile-organization-and-search/spec.md#scenario-p14-03-lose-visibility)

### 3. Recover the right version

Choose an earlier revision and change the current revision before confirmation. Repeat with an unchanged current revision.

**SC-003** · A confirmed restore creates exactly one new revision and preserves all earlier attribution.

[P15-06](../../openspec/changes/define-mobile-organization-and-search/specs/mobile-organization-and-search/spec.md#scenario-p15-06-restore-without-rewriting-history) · [P15-09](../../openspec/changes/define-mobile-organization-and-search/specs/mobile-organization-and-search/spec.md#scenario-p15-09-verify-permanent-removal)

## Approved clarification checks

**A04** · Give two vaults identical local item IDs. Switch vaults or advance the head after review. Reject the stale restore without exposing fields or changing either history. [P15-06](../../openspec/changes/define-mobile-organization-and-search/specs/mobile-organization-and-search/spec.md#scenario-p15-06-restore-without-rewriting-history)

## Later qualification

Repeat on each supported client with disposable data and simulated dependencies. Check focus and reading order with a keyboard, enlarged text and a screen reader. Confirm that a locked or retired view exposes no protected value through history, notifications or accessible labels.

Invalidate results and shortcuts on access loss. Recheck the source login, factor and time window before revealing or delivering a code.

Record the case, exact client and service revisions, fixture, preconditions, expected result and sanitized observation. Report pass, fail, blocked, skipped and unknown separately. Clear disposable state between runs. No product result is asserted here.
