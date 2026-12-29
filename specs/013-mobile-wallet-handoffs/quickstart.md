# Quickstart — Connect passkey and agent sign-ins

**openPass · 013-mobile-wallet-handoffs · X01–X02**

[Plan](plan.md) · [Research](research.md) · [Data model](data-model.md) · [Interaction contracts](contracts/interactions.md) · **Quickstart**

## Local document check

Use a shell at the root of the matching spec worktree. Python 3 is sufficient. This read-only check compares the mapped cases with the adopted scenarios and checks the contract headings. It exercises no product behavior.

```sh
cd "$(git rev-parse --show-toplevel)/specs/013-mobile-wallet-handoffs" || exit 1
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
sources = Path('../../openspec/changes/define-mobile-wallet-handoffs/specs')
adopted = []
for source in sources.glob('*/spec.md'):
    text = source.read_text(encoding='utf-8')
    adopted.extend(re.findall(r'^#### Scenario: (\S+) ', text, re.M))
assert sorted(ids) == sorted(adopted)
assert len(ids) == len(set(ids)) == 27
print(len(ids), "distinct planned cases")
PY
```

Expect `27 distinct planned cases`. For the full review, open each [acceptance row](acceptance.md), including additional conditions in its linked scenario.

## Fictional walkthrough

Use a fictional active Personal login at https://portal.example, a second app, a simulated wallet and a separate mock broker enrollment. Keep all connector and provider outcomes synthetic. Start with both integrations disabled.

Use a fresh copy for each branch. Advance a simulated clock and inject missing, delayed or conflicting replies at the stated boundary. Compare these results with the [interaction contracts](contracts/interactions.md).

| Action | Expected observation |
| --- | --- |
| Check a single login, let the result expire and disconnect the wallet. | No fresh match or verified negative remains. A pre-existing encrypted reference is unconfirmed. Standalone use still works. |
| Approve a link separately, then switch the requester before the ceremony returns. | Neither the new caller nor the expired view receives an assertion. No password is submitted automatically. |
| Present a wallet decision without broker enrollment, then simulate revocation before matching admission. | Both attempts stop with zero retrievals and zero dispatches. |
| Admit once under matching simulated decisions. Revoke before the response and withhold provider sign-out. | One original outcome can be reconciled. No second dispatch occurs. Provider closure stays unconfirmed. |

## Story checks

### 1. Check before linking a passkey

Compare a verified negative with an expired lookup. Enable the account connection without approving a login association.

**SC-001** · A lookup is usable for at most 60 seconds. It creates zero credential associations and performs zero sign-ins.

[X01-06](../../openspec/changes/define-mobile-wallet-handoffs/specs/mobile-wallet-handoffs/spec.md#scenario-x01-06-connect-the-chosen-accounts) · [X01-13](../../openspec/changes/define-mobile-wallet-handoffs/specs/mobile-wallet-handoffs/spec.md#scenario-x01-13-distinguish-a-lookup-failure-from-absence)

### 2. Return only to the original requester

Compare a normal site request with a switched app and a cancelled handoff. Check the return to the original login.

**SC-002** · A successful ceremony returns to one verified requester. No changed caller receives a result or a fallback password.

[X01-09](../../openspec/changes/define-mobile-wallet-handoffs/specs/mobile-wallet-handoffs/spec.md#scenario-x01-09-complete-a-web-sign-in) · [X01-14](../../openspec/changes/define-mobile-wallet-handoffs/specs/mobile-wallet-handoffs/spec.md#scenario-x01-14-reject-a-switched-caller)

### 3. Authorize a single enrolled agent operation

Provide a live wallet grant and vary the connector, destination and enrolled item. Compare with a request matching both approvals.

**SC-003** · Both authorities must agree on every admitted operation. One approval alone permits zero dispatches.

[X02-07](../../openspec/changes/define-mobile-wallet-handoffs/specs/mobile-wallet-handoffs/spec.md#scenario-x02-07-require-both-decisions) · [X02-12](../../openspec/changes/define-mobile-wallet-handoffs/specs/mobile-wallet-handoffs/spec.md#scenario-x02-12-deny-an-incomplete-admission)

### 4. Account for a revocation in flight

Revoke just before admission, then replay the example with revocation just after admission. Withhold the provider sign-out receipt.

**SC-004** · Revocation before admission leaves zero dispatches. Revocation after admission leaves at most one bounded result and zero repeat dispatches.

[X02-10](../../openspec/changes/define-mobile-wallet-handoffs/specs/mobile-wallet-handoffs/spec.md#scenario-x02-10-withdraw-an-active-sign-in) · [X02-13](../../openspec/changes/define-mobile-wallet-handoffs/specs/mobile-wallet-handoffs/spec.md#scenario-x02-13-reconcile-a-revoked-operation)

## Approved clarification checks

**A01** · Expire the lookup or switch the account. Show no match status, keep the previous encrypted reference unconfirmed and issue no credential link or assertion. [X01-13](../../openspec/changes/define-mobile-wallet-handoffs/specs/mobile-wallet-handoffs/spec.md#scenario-x01-13-distinguish-a-lookup-failure-from-absence) · [X01-14](../../openspec/changes/define-mobile-wallet-handoffs/specs/mobile-wallet-handoffs/spec.md#scenario-x01-14-reject-a-switched-caller)

**A10** · Lose the reply to a final shared use. Allow at most one debit and one dispatch. Check a hold on either side of admission and retain any unknown external result. [X02-07](../../openspec/changes/define-mobile-wallet-handoffs/specs/mobile-wallet-handoffs/spec.md#scenario-x02-07-require-both-decisions) · [X02-13](../../openspec/changes/define-mobile-wallet-handoffs/specs/mobile-wallet-handoffs/spec.md#scenario-x02-13-reconcile-a-revoked-operation)

**A11** · Keep the item and destination fixed. Change only issuer or tenant, or reach the earliest expiry before admission. Expect no credential read, upstream request or successful-use receipt. [X02-07](../../openspec/changes/define-mobile-wallet-handoffs/specs/mobile-wallet-handoffs/spec.md#scenario-x02-07-require-both-decisions) · [X02-12](../../openspec/changes/define-mobile-wallet-handoffs/specs/mobile-wallet-handoffs/spec.md#scenario-x02-12-deny-an-incomplete-admission)

**R07** · Qualify X01 and X02 independently. The lookup needs a versioned contract and matching wallet and consumer fixtures. Linking and a fresh ceremony each require their own consent and applicable platform evidence. Keep unsupported paths unavailable without blocking standalone vault access. Private passkey material stays in openWallet. For each fixed enrolled operation, require the current holder, live chain, one authoritative shared-use decision and independent broker authorization. Match issuer, tenant and earliest expiry. Bind the receipt to durable admission and the original operation. Never replay an unknown result or treat unconfirmed external closure as success.

## Later qualification

Repeat on each supported client with disposable data and simulated dependencies. Check focus and reading order with a keyboard, enlarged text and a screen reader. Confirm that a locked or retired view exposes no protected value through history, notifications or accessible labels.

Leave standalone password use available by explicit choice. A wallet match cannot sign in, and a wallet decision alone cannot admit an agent. Refuse mismatches before credential retrieval or upstream contact.

Record the case, exact client and service revisions, fixture, preconditions, expected result and sanitized observation. Report pass, fail, blocked, skipped and unknown separately. Clear disposable state between runs. No product result is asserted here.
