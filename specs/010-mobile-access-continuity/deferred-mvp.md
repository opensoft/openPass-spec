# 010 · Print a private Emergency Kit

**openPass · Design approved by Brett · Delivery deferred · 2026-12-29**

[Joint review](../../requirements/mobile-deferred-mvp.md) · [OpenSpec design](../../openspec/changes/define-mobile-access-continuity/design.md#deferred-mvp-review) · [Spec Kit requirements](spec.md#success-criteria) · [Plan](plan.md#review-sequence) · [Acceptance](acceptance.md) · [Task coverage](tasks.md#acceptance-coverage)

**Decision D2 · Keep printing conditional on the client’s private output capability.** Where that capability is unconfirmed, say “Printing is unavailable here.” Offer the existing private save path only if supported, or **Cancel setup**. P31.2 private save and P31.3 print have different exposure risks. An approved save path cannot qualify print.

## Screen decisions

**P31.3 · Print preview.** From Account → Security → Emergency Kit in unlocked Personal, distinguish **Current · K17** from **Not active · K18**. These are fictional labels. Never reconstruct K17. Before a print job, say “The page will include your full recovery code and QR. Use a printer you control and collect every copy.” Explain that a queued job or printed page may remain outside openPass. Require a deliberate **Open print dialog**. Hide and reveal both representations together. Keep the preview hidden again on return.

**After the dialog** show “Did you collect a readable copy?” with **I have my copy** and **I don’t have it**. The former opens a separate review with an unchecked acknowledgement and **Activate K18**. The latter permits a deliberate retry, format change or cancellation within the original setup. An uncertain print job never triggers automatic reprinting. If the destination was wrong or a copy is missing, advise against activating K18, cancel the unsubmitted proposal and prepare a different one under fresh proof. Cancellation cannot recall printouts.

**After activation was sent**, a lost reply locks Personal. Guide the owner to keep both copies, unlock and **Check active kit** online. Show the authoritative ID before disposal guidance. No status means no disposal advice. Return focus to the output choice or status heading, announce a changed state once and never announce secrets or each timer tick.

## Acceptance by combination

Each row describes an approved design check using fictional inputs. No product results are recorded. The ID links to the adopted scenario. The two source line numbers refer to [selection](../../requirements/mobile-delivery-scope/selection.csv) and [handoff](../../requirements/mobile-delivery-handoff/scope.csv), counting the header as line 1. All rows remain deferred on every client.

| Combination and source lines | Given or when | Expected result | Refusal or interruption |
| --- | --- | --- | --- |
| [010-US1-P31-01-P31.3](../../openspec/changes/define-mobile-access-continuity/specs/mobile-access-continuity/spec.md#scenario-p31-01-prepare-a-private-copy) · 779 / 779 | In unlocked Personal, Alex selects Print before preparing a copy. | Check output support and request the current vault passphrase or eligible phone proof before any code or job is available. | Cancel proof or use an unsupported client. Expose no code, start no job and leave the existing kit alone. |
| [010-US1-P31-02-P31.3](../../openspec/changes/define-mobile-access-continuity/specs/mobile-access-continuity/spec.md#scenario-p31-02-activate-a-replacement) · 784 / 784 | A page for K18 was collected. K17 is active. | Only confirmation of possession and separate successful activation switch the active ID atomically. Retire K17 and superseded grants at that point. | Cancel, lock or expire before submission. K17 remains active. A lost reply after submission goes to status, never a second activation. |
| [010-US1-P31-06-P31.3](../../openspec/changes/define-mobile-access-continuity/specs/mobile-access-continuity/spec.md#scenario-p31-06-choose-authority-for-this-vault) · 804 / 804 | A verified phone has permission for Work, but none for Personal. | Keep the current Personal passphrase route independent of openWallet. Phone proof requires an online authorized registration, current Personal unlock permission and fresh local PIN or biometric confirmation. | Revoke permission mid-prompt or return at 90 seconds. Reject the proof. No output or permission change follows. |
| [010-US1-P31-07-P31.3](../../openspec/changes/define-mobile-access-continuity/specs/mobile-access-continuity/spec.md#scenario-p31-07-prepare-equivalent-private-copies) · 809 / 809 | The owner switches between private PDF and print for a still-valid K18 proposal. | Both include the same vault, proposed ID, full text, equivalent QR and recovery steps. The concealed preview does not redact deliberate output. Reuse one proposal and deadline. | Cancel the sheet or get an uncertain queue result. Keep K18 inactive. Avoid silent retry and prevent printing an active secret from status. |
| [010-US1-P31-08-P31.3](../../openspec/changes/define-mobile-access-continuity/specs/mobile-access-continuity/spec.md#scenario-p31-08-confirm-a-readable-copy-before-switching) · 814 / 814 | The owner collected a readable copy outside openPass and explicitly acknowledges K18. | Recheck session, registration, vault generation and permission. Phone activation needs a second fresh prompt and a tested replacement permission. Preserve the passphrase and item revisions. | A dialog return alone leaves the box unchecked. A failed second check, stale setup or rejected write never activates or restores a grant. |
| [010-US1-P31-13-P31.3](../../openspec/changes/define-mobile-access-continuity/specs/mobile-access-continuity/spec.md#scenario-p31-13-protect-kit-material-and-accessible-feedback) · 839 / 839 | An assistive reader is active when the output sheet closes or Personal locks. | Return focus to the named control. Announce only state or errors. Keep generation local and the code and QR concealed outside deliberate protected viewing or output. | Lock or switch accounts. Clear visible material and pending consent. No secret may enter background images, service replies, logs, history, notifications or automatic speech. |
| [010-US1-P31-14-P31.3](../../openspec/changes/define-mobile-access-continuity/specs/mobile-access-continuity/spec.md#scenario-p31-14-identify-the-correct-recovery-material) · 845 / 845 | K17 and K18 are both on paper after an interrupted activation. | Check the authorized current ID online. An ID helps identify a copy but cannot recover the vault. Text and QR count as one credential. | Reject a superseded or consumed copy and a backup passphrase without affecting access. If authority is unavailable, keep all copies and retry status later. |

## Spec Kit trace

| Screen and original design | Contract | Primary story and criterion | Rule | View | Flow | Close |
| --- | --- | --- | --- | --- | --- | --- |
| [P31.3 · Print preview](../../requirements/mobile-previews/28-print.png) | [FR-001](../../specs/010-mobile-access-continuity/contracts/interactions.md#fr-001) | US1 · SC-001 | T006 | T007 | T010 | T022 |

[Recovery kit](data-model.md#recovery-kit) binds owner, vault, active and candidate IDs, request and deadline. Apply P31-09 and P31-10 to all output paths. Reject initial phone proof at or beyond 90 seconds from issue. Setup ends at the earlier of service expiry or ten minutes from challenge issue, including time in the system sheet. Recheck at resume, prompt return and each protected action. Clear expired pending material. A lock before submission permits resumption only after unlock with a still-valid same-session setup and an already accessed copy. Renew acknowledgement and required proof. Never replay an uncertain activation.

## Review boundary

**Before widening scope** document the supported private output surface per client, preview redaction, queue and cancellation limits, accessibility and the active-ID response. Never infer printer privacy, successful collection, a purge of queued jobs or permission to enroll a phone. The seven P31.3 rows stay out of First and Next.

These refinements supplement the approved criteria. The original screen tier, selected clients, story assignments, task checkboxes and evidence status stay as recorded. A change to First or Next requires a separate decision.
