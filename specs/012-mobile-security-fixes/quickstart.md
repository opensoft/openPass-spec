# Quickstart — Review and fix security findings

**openPass · 012-mobile-security-fixes · P21–P26**

[Plan](plan.md) · [Research](research.md) · [Data model](data-model.md) · [Interaction contracts](contracts/interactions.md) · **Quickstart**

## Local document check

Use a shell at the root of the matching spec worktree. Python 3 is sufficient. This read-only check compares the mapped cases with the adopted scenarios and checks the contract headings. It exercises no product behavior.

```sh
cd "$(git rev-parse --show-toplevel)/specs/012-mobile-security-fixes" || exit 1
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
sources = Path('../../openspec/changes/define-mobile-security-fixes/specs')
adopted = []
for source in sources.glob('*/spec.md'):
    text = source.read_text(encoding='utf-8')
    adopted.extend(re.findall(r'^#### Scenario: (\S+) ', text, re.M))
assert sorted(ids) == sorted(adopted)
assert len(ids) == len(set(ids)) == 99
print(len(ids), "distinct planned cases")
PY
```

Expect `99 distinct planned cases`. For the full review, open each [acceptance row](acceptance.md), including additional conditions in its linked scenario.

## Fictional walkthrough

Use two login IDs with overlapping reasons, one inaccessible vault, a simulated website, a held incident and two revisions of its source report. Keep the original device clock under fixture control.

Use a fresh copy for each branch. Advance a simulated clock and inject missing, delayed or conflicting replies at the stated boundary. Compare these results with the [interaction contracts](contracts/interactions.md).

| Action | Expected observation |
| --- | --- |
| Scan overlapping findings with one inaccessible source. | Count the login once and show incomplete coverage. |
| Lose the save reply after a confirmed website change. Find a committed save with reassessment pending. | Only reassessment runs again. No new website submission or update occurs. |
| Hold the incident, replay its older report and add a corrected newer step. | The same incident resumes. Completed unrelated actions survive and the new step needs review. |

## Story checks

### 1. Count the accounts needing attention

Use overlapping findings and a second vault whose check cannot finish. Compare scope and count with the last successful review.

**SC-001** · Every affected login counts once in the selected scope. Incomplete checks produce zero all-clear messages.

[P21-01](../../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#scenario-p21-01-count-affected-accounts) · [P21-03](../../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#scenario-p21-03-handle-incomplete-checks)

### 2. Replace one password at a time

Lose the site reply, return on the same phone, then compare expiry against a confirmed update awaiting reassessment.

**SC-002** · Each changed login earns at most one confirmed update. An eligible protected recovery draft lasts at most 24 hours from authorization.

[P22-26](../../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#scenario-p22-26-resume-only-the-original-pending-change) · [P24-11](../../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#scenario-p24-11-retire-an-expired-replacement)

### 3. Distinguish a protection gap from missing information

Compare a known gap, an unknown service status and recovery codes reported as held outside the vault.

**SC-003** · Unknown status contributes zero confirmed gaps. Reporting outside storage saves zero external recovery values.

[P25-04](../../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#scenario-p25-04-count-only-confirmed-gaps) · [P26-03](../../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#scenario-p26-03-record-external-storage)

### 4. Resume the same incident after a correction

Hold a report after a complete refresh. Replay an old revision, then add one new affected step.

**SC-004** · One material revision updates the same incident. Unaffected completed actions remain complete and duplicate reports add zero progress.

[P21-26](../../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#scenario-p21-26-hold-a-previously-eligible-report) · [P21-27](../../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#scenario-p21-27-reopen-only-affected-steps)

## Approved clarification checks

**A07** · Replay a correction for three affected logins on two sites. Each eligible site contributes at most one generic update. Keep existing completed actions and unresolved findings distinct. [P21-22](../../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#scenario-p21-22-apply-a-material-update-once)

**A09** · Expire the original device’s candidate with an unknown site result. Keep the finding open, offer a private site check and verify no automatic submission, factor change or new save. [P24-11](../../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#scenario-p24-11-retire-an-expired-replacement) · [P22-26](../../openspec/changes/define-mobile-security-fixes/specs/mobile-security-fixes/spec.md#scenario-p22-26-resume-only-the-original-pending-change)

## Later qualification

Repeat on each supported client with disposable data and simulated dependencies. Check focus and reading order with a keyboard, enlarged text and a screen reader. Confirm that a locked or retired view exposes no protected value through history, notifications or accessible labels.

The owner controls sign-in, challenges, website submission and vault save. The assistant receives no candidate or protected input. A dismissed alert supplies no mitigation evidence.

Record the case, exact client and service revisions, fixture, preconditions, expected result and sanitized observation. Report pass, fail, blocked, skipped and unknown separately. Clear disposable state between runs. No product result is asserted here.
