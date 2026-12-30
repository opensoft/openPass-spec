# Quickstart — Sign in and open Personal

**openPass · 004-mobile-onboarding · P01–P03**

[Plan](plan.md) · [Research](research.md) · [Data model](data-model.md) · [Interaction contracts](contracts/interactions.md) · **Quickstart**

## Local document check

Use a shell at the root of the matching spec worktree. Python 3 is sufficient. This read-only check compares the mapped cases with the adopted scenarios and checks the contract headings. It exercises no product behavior.

```sh
cd "$(git rev-parse --show-toplevel)/specs/004-mobile-onboarding" || exit 1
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
sources = Path('../../openspec/changes/define-mobile-onboarding/specs')
adopted = []
for source in sources.glob('*/spec.md'):
    text = source.read_text(encoding='utf-8')
    adopted.extend(re.findall(r'^#### Scenario: (\S+) ', text, re.M))
assert sorted(ids) == sorted(adopted)
assert len(ids) == len(set(ids)) == 79
print(len(ids), "distinct planned cases")
PY
```

Expect `79 distinct planned cases`. For the full review, open each [acceptance row](acceptance.md), including additional conditions in its linked scenario.

## Fictional walkthrough

Use Morgan at morgan@example.test, one empty directory, a second simulated session and a registered phone without a vault-specific grant. Start with wallet and import unavailable.

Use a fresh copy for each branch. Advance a simulated clock and inject missing, delayed or conflicting replies at the stated boundary. Compare these results with the [interaction contracts](contracts/interactions.md).

| Action | Expected observation |
| --- | --- |
| Drop the creation response. Resume on a second session and choose Start empty. | One Personal ID and zero items. No file picker or wallet prompt appears. |
| At 144 seconds lock Personal. Deliver a silent check after 180 seconds. | The warning precedes expiry. The late result leaves Verify again visible and the vault locked. |
| Unlock by passphrase, filter and background the client before the list returns. | No protected row or search term appears on return. |

## Story checks

### 1. Reach Personal without optional services

Start signed out, confirm a fictional address and interrupt the creation reply. Compare the original vault identity after returning.

**SC-001** · Repeating setup after a lost reply leaves one Personal vault and preserves its existing keys and records.

[M05-04](../../openspec/changes/define-mobile-onboarding/specs/mobile-onboarding/spec.md#scenario-m05-04-lose-a-creation-response) · [M08-09](../../openspec/changes/define-mobile-onboarding/specs/mobile-onboarding/spec.md#scenario-m08-09-start-empty)

### 2. Choose a vault independently of phone trust

Use a registered phone with no Personal grant. Compare the shield, row lock and available recovery choices.

**SC-002** · A silent check every 15 seconds adds zero time to the three-minute verification period and opens zero vaults.

[M09-03](../../openspec/changes/define-mobile-onboarding/specs/mobile-vault-directory/spec.md#scenario-m09-03-read-the-remaining-time) · [M09-05](../../openspec/changes/define-mobile-onboarding/specs/mobile-vault-directory/spec.md#scenario-m09-05-unlock-or-cancel)

### 3. Resume browsing without leaking the last view

Filter a fictional vault, open an item, then lock during a pending search. Compare visible rows before and after.

**SC-003** · After any lock, zero protected rows, search terms or pending selections remain visible before a new unlock.

[M10-06](../../openspec/changes/define-mobile-onboarding/specs/mobile-vault-contents/spec.md#scenario-m10-06-combine-filters-and-return) · [M10-11](../../openspec/changes/define-mobile-onboarding/specs/mobile-vault-contents/spec.md#scenario-m10-11-lock-and-retire-the-view)

## Approved clarification checks

**A01** · With no Personal vault, cancel openWallet sign-in. Confirm that the original permitted methods remain available and no login lookup occurs. [M04-03](../../openspec/changes/define-mobile-onboarding/specs/mobile-onboarding/spec.md#scenario-m04-03-use-an-openwallet-passkey)

**A02** · Leave setup after losing a row receipt. Open Settings and find the same operation without importing the confirmed row again. [M08-07](../../openspec/changes/define-mobile-onboarding/specs/mobile-onboarding/spec.md#scenario-m08-07-reconcile-an-interrupted-import) · [M08-10](../../openspec/changes/define-mobile-onboarding/specs/mobile-onboarding/spec.md#scenario-m08-10-check-the-local-format-list)

**R01** · Interrupt the provider in the browser and retry in openPass. Require a fresh attempt, a locked Personal vault and no new vault session in the external browser. Keep the device clock independent.

**R02** · T022 requires the vault project’s offline Android debug build at the revision containing the final activity change, plus its original type and browser checks. Later device evidence remains separate.

## Later qualification

Repeat on each supported client with disposable data and simulated dependencies. Check focus and reading order with a keyboard, enlarged text and a screen reader. Confirm that a locked or retired view exposes no protected value through history, notifications or accessible labels.

A verified phone alone opens no vault. On backgrounding, lock immediately and recheck elapsed time before presenting readiness.

Record the case, exact client and service revisions, fixture, preconditions, expected result and sanitized observation. Report pass, fail, blocked, skipped and unknown separately. Clear disposable state between runs. No product result is asserted here.
