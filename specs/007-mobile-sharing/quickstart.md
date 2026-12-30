# Quickstart — Share a login or a vault

**openPass · 007-mobile-sharing · P17–P20**

[Plan](plan.md) · [Research](research.md) · [Data model](data-model.md) · [Interaction contracts](contracts/interactions.md) · **Quickstart**

## Local document check

Use a shell at the root of the matching spec worktree. Python 3 is sufficient. This read-only check compares the mapped cases with the adopted scenarios and checks the contract headings. It exercises no product behavior.

```sh
cd "$(git rev-parse --show-toplevel)/specs/007-mobile-sharing" || exit 1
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
sources = Path('../../openspec/changes/define-mobile-sharing/specs')
adopted = []
for source in sources.glob('*/spec.md'):
    text = source.read_text(encoding='utf-8')
    adopted.extend(re.findall(r'^#### Scenario: (\S+) ', text, re.M))
assert sorted(ids) == sorted(adopted)
assert len(ids) == len(set(ids)) == 47
print(len(ids), "distinct planned cases")
PY
```

Expect `47 distinct planned cases`. For the full review, open each [acceptance row](acceptance.md), including additional conditions in its linked scenario.

## Fictional walkthrough

Use two links for Morgan and Casey in one issuer and tenant. Give the first link one remaining view. Create a shared vault with one direct Editor grant and one inherited Viewer path.

Use a fresh copy for each branch. Advance a simulated clock and inject missing, delayed or conflicting replies at the stated boundary. Compare these results with the [interaction contracts](contracts/interactions.md).

| Action | Expected observation |
| --- | --- |
| Race a last view against closure, reversing the service order for a second run. | Closure first discloses nothing. Delivery first consumes the final view once. The second link remains open. |
| Drop a confirmed save reply and close the link. | A status read finds one independent copy and consumes no view. |
| Remove the inherited path, then the last direct grant. Interrupt rotation. | Editor survives the first change. The second denies access and pauses writes until rotation is confirmed. |

## Story checks

### 1. Close exactly one shared link

Use two fictional links to one account. Drop the revocation reply and compare Sent, Expiring and the last view.

**SC-001** · The last available view is delivered at most once. Revoking one link changes zero other links.

[P17-10](../../openspec/changes/define-mobile-sharing/specs/mobile-sharing/spec.md#scenario-p17-10-reconcile-link-status-across-lists) · [P18-11](../../openspec/changes/define-mobile-sharing/specs/mobile-sharing/spec.md#scenario-p18-11-order-the-last-view-against-revocation)

### 2. Save an allowed copy deliberately

Use a permitted share and a locked destination. Compare cancellation before saving with an interrupted confirmed save.

**SC-002** · The same receipt accounts for at most one saved item. Reconciliation consumes no additional view.

[P19-02](../../openspec/changes/define-mobile-sharing/specs/mobile-sharing/spec.md#scenario-p19-02-save-to-a-vault) · [P19-11](../../openspec/changes/define-mobile-sharing/specs/mobile-sharing/spec.md#scenario-p19-11-settle-a-copy-at-closure)

### 3. Change a shared vault role safely

Compare two access paths, then remove the final path for a member who held the key. Interrupt rotation.

**SC-003** · Zero new writes succeed during a required rotation. Surviving authorized paths remain visible in the role comparison.

[P20-11](../../openspec/changes/define-mobile-sharing/specs/mobile-sharing/spec.md#scenario-p20-11-distinguish-direct-and-group-access) · [P20-13](../../openspec/changes/define-mobile-sharing/specs/mobile-sharing/spec.md#scenario-p20-13-complete-rotation-before-resuming-writes)

## Approved clarification checks

**A05** · Update an existing item, lose the reply and close the share. Resolve the original save without reading the share again. A committed update points to that item once. A non-commit leaves no copy. [P19-08](../../openspec/changes/define-mobile-sharing/specs/mobile-sharing/spec.md#scenario-p19-08-resolve-a-possible-duplicate) · [P19-09](../../openspec/changes/define-mobile-sharing/specs/mobile-sharing/spec.md#scenario-p19-09-confirm-the-independent-copy) · [P19-11](../../openspec/changes/define-mobile-sharing/specs/mobile-sharing/spec.md#scenario-p19-11-settle-a-copy-at-closure)

## Later qualification

Repeat on each supported client with disposable data and simulated dependencies. Check focus and reading order with a keyboard, enlarged text and a screen reader. Confirm that a locked or retired view exposes no protected value through history, notifications or accessible labels.

Never charge a view for status. Require a named eligible recipient and the complete link for delivery. Only the vault owner may change vault grants.

Record the case, exact client and service revisions, fixture, preconditions, expected result and sanitized observation. Report pass, fail, blocked, skipped and unknown separately. Clear disposable state between runs. No product result is asserted here.
