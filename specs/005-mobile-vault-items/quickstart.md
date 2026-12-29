# Quickstart — Save and use private items

**openPass · 005-mobile-vault-items · P04–P10**

[Plan](plan.md) · [Research](research.md) · [Data model](data-model.md) · [Interaction contracts](contracts/interactions.md) · **Quickstart**

## Local document check

Use a shell at the root of the matching spec worktree. Python 3 is sufficient. This read-only check compares the mapped cases with the adopted scenarios and checks the contract headings. It exercises no product behavior.

```sh
cd "$(git rev-parse --show-toplevel)/specs/005-mobile-vault-items" || exit 1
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
sources = Path('../../openspec/changes/define-mobile-vault-items/specs')
adopted = []
for source in sources.glob('*/spec.md'):
    text = source.read_text(encoding='utf-8')
    adopted.extend(re.findall(r'^#### Scenario: (\S+) ', text, re.M))
assert sorted(ids) == sorted(adopted)
assert len(ids) == len(set(ids)) == 83
print(len(ids), "distinct planned cases")
PY
```

Expect `83 distinct planned cases`. For the full review, open each [acceptance row](acceptance.md), including additional conditions in its linked scenario.

## Fictional walkthrough

Use two fictitious merchant origins, a dummy login, a masked card, a protected note and an address shared by two identities. Simulate an unrelated clipboard write.

Use a fresh copy for each branch. Advance a simulated clock and inject missing, delayed or conflicting replies at the stated boundary. Compare these results with the [interaction contracts](contracts/interactions.md).

| Action | Expected observation |
| --- | --- |
| Save a generated login and drop the reply. Look up the original save. | One confirmed revision is available for fill. |
| Switch the requesting merchant between preview and confirmation. | Zero fields reach the replacement origin. A new request is required. |
| Copy a permitted field then replace the clipboard before expiry. | The later value survives. The original reveal is masked. |

## Story checks

### 1. Save a login and fill it once

Generate a candidate, discard it, save a different login and change the requesting destination after selection.

**SC-001** · One confirmed save creates one login. A changed destination receives zero fields from the previous approval.

[P05-02](../../openspec/changes/define-mobile-vault-items/specs/mobile-vault-items/spec.md#scenario-p05-02-save-one-login) · [P06-03](../../openspec/changes/define-mobile-vault-items/specs/mobile-vault-items/spec.md#scenario-p06-03-invalidate-the-request)

### 2. Keep a note’s private fields private

Open a note containing a protected field and a file. Interrupt replacement and inspect the last confirmed revision.

**SC-002** · Opening a note automatically reveals zero protected values and exports zero files.

[P07-01](../../openspec/changes/define-mobile-vault-items/specs/mobile-vault-items/spec.md#scenario-p07-01-create-and-read-a-note) · [P07-03](../../openspec/changes/define-mobile-vault-items/specs/mobile-vault-items/spec.md#scenario-p07-03-interrupt-a-file-change)

### 3. Review a checkout before filling

Use a linked billing address and an alternative shipping address. Include a merchant request for the card security code.

**SC-003** · The merchant receives only the approved compatible fields. Zero security codes are stored or filled by the initial profile.

[P08-12](../../openspec/changes/define-mobile-vault-items/specs/mobile-vault-items/spec.md#scenario-p08-12-apply-the-restricted-card-profile) · [P10-13](../../openspec/changes/define-mobile-vault-items/specs/mobile-vault-items/spec.md#scenario-p10-13-keep-checkout-independent)

## Approved clarification checks

**A03** · Change the signer after selection. Expect no new matches, fill or capture. Repeat with a valid transfer alone and confirm zero vault writes. [P06-05](../../openspec/changes/define-mobile-vault-items/specs/mobile-vault-items/spec.md#scenario-p06-05-verify-the-android-app) · [P06-09](../../openspec/changes/define-mobile-vault-items/specs/mobile-vault-items/spec.md#scenario-p06-09-save-a-new-login)

**A04** · Use the same local item ID in two vaults. The other vault cannot authorize restoring a restricted card field. [P08-13](../../openspec/changes/define-mobile-vault-items/specs/mobile-vault-items/spec.md#scenario-p08-13-protect-a-preexisting-restricted-field)

## Later qualification

Repeat on each supported client with disposable data and simulated dependencies. Check focus and reading order with a keyboard, enlarged text and a screen reader. Confirm that a locked or retired view exposes no protected value through history, notifications or accessible labels.

Recheck field eligibility and the verified caller immediately before delivery. A changed destination gets no previously approved value.

Record the case, exact client and service revisions, fixture, preconditions, expected result and sanitized observation. Report pass, fail, blocked, skipped and unknown separately. Clear disposable state between runs. No product result is asserted here.
