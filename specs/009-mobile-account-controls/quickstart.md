# Quickstart — Manage an account and its sessions

**openPass · 009-mobile-account-controls · P27–P30**

[Plan](plan.md) · [Research](research.md) · [Data model](data-model.md) · [Interaction contracts](contracts/interactions.md) · **Quickstart**

## Local document check

Use a shell at the root of the matching spec worktree. Python 3 is sufficient. This read-only check compares the mapped cases with the adopted scenarios and checks the contract headings. It exercises no product behavior.

```sh
cd "$(git rev-parse --show-toplevel)/specs/009-mobile-account-controls" || exit 1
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
sources = Path('../../openspec/changes/define-mobile-account-controls/specs')
adopted = []
for source in sources.glob('*/spec.md'):
    text = source.read_text(encoding='utf-8')
    adopted.extend(re.findall(r'^#### Scenario: (\S+) ', text, re.M))
assert sorted(ids) == sorted(adopted)
assert len(ids) == len(set(ids)) == 62
print(len(ids), "distinct planned cases")
PY
```

Expect `62 distinct planned cases`. For the full review, open each [acceptance row](acceptance.md), including additional conditions in its linked scenario.

## Fictional walkthrough

Use a fictional owner with a single viable sign-in, four sessions, one incomplete organization inventory, an optional export and two retention versions. Simulate denied push permission.

Use a fresh copy for each branch. Advance a simulated clock and inject missing, delayed or conflicting replies at the stated boundary. Compare these results with the [interaction contracts](contracts/interactions.md).

| Action | Expected observation |
| --- | --- |
| Revoke the proposed replacement method during review. | The existing verified method survives. A fresh comparison is required. |
| Select three sessions, then add a fourth and lose one reply. | Only three results appear. The missing reply stays unresolved and the fourth session remains active. |
| Resolve the inventory, decline optional export and change retention terms before proof. | Disclosure reopens and prior proof cannot close the account. |

## Story checks

### 1. Keep a viable way to sign in

Change provider requirements during editing. Lock Personal shortly before verification expires and inspect the device deadline.

**SC-001** · A lock or a background check adds zero seconds to device readiness. No unverified method displaces the last approved method.

[P27-25](../../openspec/changes/define-mobile-account-controls/specs/mobile-account-controls/spec.md#scenario-p27-25-keep-the-last-approved-sign-in-route) · [P28-15](../../openspec/changes/define-mobile-account-controls/specs/mobile-account-controls/spec.md#scenario-p28-15-lock-without-resetting-verification)

### 2. Investigate a private alert and end selected sessions

Resolve three selected sessions while a fourth appears. Open an old alert after switching accounts.

**SC-002** · Three selected sessions have three separate results. No fourth session or device registration ends through that decision.

[P29-10](../../openspec/changes/define-mobile-account-controls/specs/mobile-account-controls/spec.md#scenario-p29-10-resolve-a-disconnected-sign-out) · [P30-11](../../openspec/changes/define-mobile-account-controls/specs/mobile-account-controls/spec.md#scenario-p30-11-follow-a-stale-private-alert)

### 3. Decide whether to close the account

Compare an unknown retention condition with an unavailable optional export. Revisit the checklist without confirming closure.

**SC-003** · Zero accounts close with unresolved ownership or retention obligations. Export alone never closes an account.

[P27-20](../../openspec/changes/define-mobile-account-controls/specs/mobile-account-controls/spec.md#scenario-p27-20-require-an-applicable-retention-schedule) · [P27-24](../../openspec/changes/define-mobile-account-controls/specs/mobile-account-controls/spec.md#scenario-p27-24-decline-an-unavailable-export)

## Approved clarification checks

**A07** · Replay a revision affecting two logins at one site and a third elsewhere. Each eligible site gets at most one generic update. A replay adds none and a read leaves remediation open. [P30-12](../../openspec/changes/define-mobile-account-controls/specs/mobile-account-controls/spec.md#scenario-p30-12-deduplicate-private-incident-alerts)

## Later qualification

Repeat on each supported client with disposable data and simulated dependencies. Check focus and reading order with a keyboard, enlarged text and a screen reader. Confirm that a locked or retired view exposes no protected value through history, notifications or accessible labels.

An unknown obligation blocks voluntary closure. Recheck coverage, policy version and proof before committing. Mandatory company removal remains independent.

Record the case, exact client and service revisions, fixture, preconditions, expected result and sanitized observation. Report pass, fail, blocked, skipped and unknown separately. Clear disposable state between runs. No product result is asserted here.
