# Data model — Review and fix security findings

**openPass · 012-mobile-security-fixes · P21–P26**

[Plan](plan.md) · [Research](research.md) · **Data model** · [Interaction contracts](contracts/interactions.md) · [Quickstart](quickstart.md)

## Records and ownership

These are logical records for review. Field names describe meaning and scope. Storage formats, wire names and migrations remain outside this plan.

### Finding

**Fields** · scope revision, login reference, reasons, scan completeness, last successful check.

One login may have many findings. Exclude inaccessible records at once. Keep unknown, confirmed gap and verified safe distinct. Recompute the live count after each change.

### Replacement

**Fields** · operation ID, site, login revision, device, authorization time, site status, save status, reassessment.

Unsubmitted candidates are transient. Protect only eligible submitted or uncertain continuations on the original device. Exclude them from ordinary fill, sync, history, export, backup and assistant context. On expiry discard the candidate and reconcile any prior save. Expiry affects only the private candidate on the originating device. It changes neither the existing login nor any kit or recovery code.

### Incident

**Fields** · source ID, revision, affected logins, eligibility, completed steps, reminders.

A complete refresh can place a report on hold. An old revision cannot reopen work. A material eligible revision resumes the same incident and only affected steps. Each affected login contributes its private site identity to the current material revision. Collapse same-site logins for optional generic delivery, independently of remediation progress.

### Protection assessment

**Fields** · login, factor state, unused code count, outside confirmation, support status.

For an eligible protected account, two unused current local codes or a current confirmed outside backup can establish readiness. Store no external codes or locations by default.

## Consistency checks

- Unverified reports and incomplete scans cannot establish a clean result. Losing access removes the affected findings immediately.
- The optional navigation assistant cannot take over sign-in, challenges, website submission or saving. Unsubmitted candidates stay transient.
- After a confirmed save, an incomplete reassessment needs another check only. An expired draft cannot justify repeating a website submission.

## Exposure and lifetime

Keep private values inside their approved custody boundary. A view may retain opaque references only while authorized. On lock, remove protected contents from display, navigation and accessibility output. Keep any permitted protected continuation separate from view state.

When a reply is missing, the decision remains unresolved. Match the original operation and subject before displaying a later result. Never infer that a retry is safe from the absence of a receipt. See the [interaction and return rules](contracts/interactions.md).
