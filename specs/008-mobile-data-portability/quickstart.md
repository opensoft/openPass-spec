# Quickstart — Move and back up Personal

**openPass · 008-mobile-data-portability · P36–P37**

[Plan](plan.md) · [Research](research.md) · [Data model](data-model.md) · [Interaction contracts](contracts/interactions.md) · **Quickstart**

## Local document check

Use a shell at the root of the matching spec worktree. Python 3 is sufficient. This read-only check compares the mapped cases with the adopted scenarios and checks the contract headings. It exercises no product behavior.

```sh
cd "$(git rev-parse --show-toplevel)/specs/008-mobile-data-portability" || exit 1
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
sources = Path('../../openspec/changes/define-mobile-data-portability/specs')
adopted = []
for source in sources.glob('*/spec.md'):
    text = source.read_text(encoding='utf-8')
    adopted.extend(re.findall(r'^#### Scenario: (\S+) ', text, re.M))
assert sorted(ids) == sorted(adopted)
assert len(ids) == len(set(ids)) == 31
print(len(ids), "distinct planned cases")
PY
```

Expect `31 distinct planned cases`. For the full review, open each [acceptance row](acceptance.md), including additional conditions in its linked scenario.

## Fictional walkthrough

Prepare a fictional UTF-8 login CSV with a duplicate, a renamed unsupported archive, two missed daily slots and one verified copy marked Keep. Use a simulated destination with injectable write and listing faults.

Use a fresh copy for each branch. Advance a simulated clock and inject missing, delayed or conflicting replies at the stated boundary. Compare these results with the [interaction contracts](contracts/interactions.md).

| Action | Expected observation |
| --- | --- |
| Review the CSV, switch to the renamed archive, then return to the CSV. | The unsupported archive writes nothing. A new review identifies the duplicate and eligible rows. |
| Unlock after two missed slots. Interrupt verification and simulate a failed listing. | One opportunity is due. No new verified receipt or pruning occurs. |
| Restore one eligible record from the last verified archive. | The new private vault contains that record, with sync off. Live Personal and all grants stay unchanged. |

## Story checks

### 1. Choose what actually enters Personal

Compare a supported CSV containing duplicates with an unsupported archive bearing a familiar extension.

**SC-001** · Each reviewed row has one outcome. Added, updated, skipped, failed and unresolved counts sum to the reviewed total. Saved equals added plus updated. Completion requires zero unresolved rows. Unsupported files produce zero writes.

[P36-02](../../openspec/changes/define-mobile-data-portability/specs/mobile-data-portability/spec.md#scenario-p36-02-commit-a-reviewed-selection) · [P36-15](../../openspec/changes/define-mobile-data-portability/specs/mobile-data-portability/spec.md#scenario-p36-15-gate-source-readers-by-actual-content)

### 2. Keep a verifiable backup history

Miss two windows on a locked phone. Resume with authority and simulate a destination that cannot verify the new copy.

**SC-002** · Two missed windows leave one pending opportunity. Unverified output never displaces the last verified backup.

[P37-11](../../openspec/changes/define-mobile-data-portability/specs/mobile-data-portability/spec.md#scenario-p37-11-coalesce-missed-backup-windows) · [P37-12](../../openspec/changes/define-mobile-data-portability/specs/mobile-data-portability/spec.md#scenario-p37-12-check-retention-before-pruning)

### 3. Restore without overwriting live data

Select a verified backup, restore a subset and inspect both the active vault and the new destination.

**SC-003** · One successful restore produces one private copy, zero overwritten live records and zero restored grants.

[P37-14](../../openspec/changes/define-mobile-data-portability/specs/mobile-data-portability/spec.md#scenario-p37-14-restore-into-a-new-private-copy) · [P37-15](../../openspec/changes/define-mobile-data-portability/specs/mobile-data-portability/spec.md#scenario-p37-15-keep-restored-data-out-of-automatic-sync)

## Approved clarification checks

**A02** · Lose the reply after one row commits in setup. Resume from Settings, count the row once and recheck the destination before retrying eligible rows. [P36-02](../../openspec/changes/define-mobile-data-portability/specs/mobile-data-portability/spec.md#scenario-p36-02-commit-a-reviewed-selection) · [P36-08](../../openspec/changes/define-mobile-data-portability/specs/mobile-data-portability/spec.md#scenario-p36-08-reconcile-a-partial-import)

**A06** · Reconnect a device with a conflicting edit and a new exclusion. Confirm no upload or preview for that edit and preserve unaffected eligible work. [P37-08](../../openspec/changes/define-mobile-data-portability/specs/mobile-data-portability/spec.md#scenario-p37-08-resolve-concurrent-edits)

**R04** · [P36-08](../../openspec/changes/define-mobile-data-portability/specs/mobile-data-portability/spec.md#scenario-p36-08-reconcile-a-partial-import) covers a four-row example. One added, one updated, one skipped and one unresolved equals two saved out of four. Confirm the pending write once. The saved count becomes three and the reviewed total stays four.

## Later qualification

Repeat on each supported client with disposable data and simulated dependencies. Check focus and reading order with a keyboard, enlarged text and a screen reader. Confirm that a locked or retired view exposes no protected value through history, notifications or accessible labels.

Bind output to the current Personal revision and destination. Withhold a receipt on an incomplete write. Never substitute readable output for an unavailable encrypted export.

Record the case, exact client and service revisions, fixture, preconditions, expected result and sanitized observation. Report pass, fail, blocked, skipped and unknown separately. Clear disposable state between runs. No product result is asserted here.
