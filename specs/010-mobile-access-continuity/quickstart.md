# Quickstart — Recover access and limit device exposure

**openPass · 010-mobile-access-continuity · P31–P35**

[Plan](plan.md) · [Research](research.md) · [Data model](data-model.md) · [Interaction contracts](contracts/interactions.md) · **Quickstart**

## Local document check

Use a shell at the root of the matching spec worktree. Python 3 is sufficient. This read-only check compares the mapped cases with the adopted scenarios and checks the contract headings. It exercises no product behavior.

```sh
cd "$(git rev-parse --show-toplevel)/specs/010-mobile-access-continuity" || exit 1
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
sources = Path('../../openspec/changes/define-mobile-access-continuity/specs')
adopted = []
for source in sources.glob('*/spec.md'):
    text = source.read_text(encoding='utf-8')
    adopted.extend(re.findall(r'^#### Scenario: (\S+) ', text, re.M))
assert sorted(ids) == sorted(adopted)
assert len(ids) == len(set(ids)) == 64
print(len(ids), "distinct planned cases")
PY
```

Expect `64 distinct planned cases`. For the full review, open each [acceptance row](acceptance.md), including additional conditions in its linked scenario.

## Fictional walkthrough

Use an original and replacement kit ID, an offline lost phone, a distinct replacement phone and two private snapshots with pending edits. Simulate a clock reset and a travel exclusion.

Use a fresh copy for each branch. Advance a simulated clock and inject missing, delayed or conflicting replies at the stated boundary. Compare these results with the [interaction contracts](contracts/interactions.md).

| Action | Expected observation |
| --- | --- |
| Lose a kit activation response and inspect the confirmed ID. | One kit is active. The other is retired only after reconciliation. |
| Remove a disconnected phone and recover on another phone. | Registration loss, remaining offline exposure and new enrollment remain separate. |
| Expire one copy. Deliver a travel exclusion to the other before reconnect processing. | Ordinary expired edits remain protected. Excluded edits disappear with zero queued uploads. |

## Story checks

### 1. Recover the original vault

Interrupt activation and examine the active kit identifier after sign-in. Attempt recovery with helper approval but no current kit.

**SC-001** · Exactly one kit is authoritative after reconciliation. No replacement phone is enrolled merely by recovering Personal.

[P31-03](../../openspec/changes/define-mobile-access-continuity/specs/mobile-access-continuity/spec.md#scenario-p31-03-resolve-uncertainty) · [P33-10](../../openspec/changes/define-mobile-access-continuity/specs/mobile-access-continuity/spec.md#scenario-p33-10-distinguish-a-lost-factor-from-a-lost-kit)

### 2. Contain the missing phone

Remove a disconnected phone with a prepared snapshot. Compare confirmed session results, registration and offline exposure.

**SC-002** · Every confirmed action is distinguishable from outstanding exposure. No unconfirmed wipe is reported.

[P32-02](../../openspec/changes/define-mobile-access-continuity/specs/mobile-access-continuity/spec.md#scenario-p32-02-report-partial-containment) · [P32-10](../../openspec/changes/define-mobile-access-continuity/specs/mobile-access-continuity/spec.md#scenario-p32-10-show-a-disconnected-phone-separately)

### 3. Carry only what is allowed

Advance a prepared phone through expiry. Reconnect a second prepared phone with an excluded unsent edit.

**SC-003** · Offline access lasts at most 24 hours from the last authorized refresh or less under policy. A travel exclusion permits zero queued writes from the excluded copy.

[P34-15](../../openspec/changes/define-mobile-access-continuity/specs/mobile-access-continuity/spec.md#scenario-p34-15-resume-with-unreliable-time) · [P35-15](../../openspec/changes/define-mobile-access-continuity/specs/mobile-access-continuity/spec.md#scenario-p35-15-receive-a-travel-exclusion-on-reconnect)

## Approved clarification checks

**A06** · Reconnect with an excluded edit queued. No preview or upload is permitted. Exit travel online and try offline access before and after separate enrollment. Only the newly authorized scope becomes available. [P34-13](../../openspec/changes/define-mobile-access-continuity/specs/mobile-access-continuity/spec.md#scenario-p34-13-reconcile-a-lost-sync-reply) · [P35-15](../../openspec/changes/define-mobile-access-continuity/specs/mobile-access-continuity/spec.md#scenario-p35-15-receive-a-travel-exclusion-on-reconnect)

**R02** · T022 requires the vault project’s offline Android debug build at the revision containing the final activity change, plus its original type and browser checks. Later device evidence remains separate.

## Later qualification

Repeat on each supported client with disposable data and simulated dependencies. Check focus and reading order with a keyboard, enlarged text and a screen reader. Confirm that a locked or retired view exposes no protected value through history, notifications or accessible labels.

A missing required proof stops recovery. Apply known exclusions before access or upload. A remote receipt cannot prove deletion from a disconnected device.

Record the case, exact client and service revisions, fixture, preconditions, expected result and sanitized observation. Report pass, fail, blocked, skipped and unknown separately. Clear disposable state between runs. No product result is asserted here.
