# openPass-spec

The **spec leg** of the `openpass` project: requirements, decisions and
acceptance criteria. The implementation lives in
[`opensoft/openPass-code`](https://github.com/opensoft/openPass-code).

**Clone the assembly root, not this repository.** This leg is mounted as a
submodule at `spec/` inside
[`opensoft/openPass`](https://github.com/opensoft/openPass), which
is what pins the commit of this repository that the project currently is:

```sh
git clone --recurse-submodules https://github.com/opensoft/openPass.git
cd openPass
make bootstrap
```

Working here directly is fine — it is an ordinary repository with an ordinary
branch. What advancing this leg does NOT do is advance the project: that is a
commit in the assembly root moving the gitlink, `contracts/spec-pin.yaml` and
any workflow `@<sha>` reference together.

Being the spec leg confers no authority over specifications. The split is
navigation; authority travels in grants, and a project that keeps spec and
code in one repository is reviewed identically.

Topic: `xf-project-openpass`.

## Product design

- [Mobile design catalog and onboarding workflows](requirements/mobile-design-catalog.md)
- [Adopted mobile requirements and acceptance scenarios](requirements/mobile-spec-adoption.md)
- [Approved mobile Speckit handoff and dependency order](requirements/mobile-speckit-handoff.md)
- [Brainstorm overview](ideation/brainstorm/openpass-overview.md)
- [Agent Credential Broker MVP](specs/001-agent-credential-broker/spec.md)
- [Implementation plan](specs/001-agent-credential-broker/plan.md)
- [Ordered tasks](specs/001-agent-credential-broker/tasks.md)
- [Canonical capability spec](openspec/specs/agent-credential-broker/spec.md)
- [Archived OpenSpec proposal](openspec/changes/archive/2026-11-22-add-agent-credential-broker/proposal.md)

## Deferred mobile designs

Of the 904 deferred combinations approved across both products, 672 belong
to openPass. These include [14 MVP](requirements/mobile-deferred-mvp.md),
[430 Beta](requirements/mobile-deferred-beta.md) and
[228 Future](requirements/mobile-deferred-future.md). Each combination pairs
one scenario with one original preview. All remain outside the
[approved delivery scope](requirements/mobile-delivery-scope.md).

**Export review.** Read [P36.13](specs/008-mobile-data-portability/deferred-beta.md#screen-p3613)
with the [D6 custody limits](requirements/mobile-deferred-mvp.md#passkeys).
Count only omissions known in the selected local export. For passkeys, show
“Passkeys stay in openWallet.” Do not query the wallet, display a passkey count or
infer zero from a missing or expired link.
