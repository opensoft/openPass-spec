# W2-15 client and file-support comparison

This is a source-level comparison for task 2.3, against the
[approved client and file matrix](../define-mobile-data-portability/design.md#eligible-files-and-client-limits)
and the M07–M08 mobile design. It does not qualify a device picker, printed
Emergency Kit, provider export or restore operation. The last inspected code
baseline was openPass-code main `c3ac81fc74636b75d7a1d8fee90a23eded0c23ab`.

| Client or source | Observed code/documented slice | What remains unqualified |
| --- | --- | --- |
| Non-Apple browser, login CSV | The [current reader](https://github.com/opensoft/openPass-code/blob/c3ac81fc74636b75d7a1d8fee90a23eded0c23ab/src/human-vault/web/migration.mjs) accepts UTF-8 `.csv`, standard quoted fields and escaped quotes, with unique `Website` or `URL`, `Username` and `Password` headers. It also recognizes a fixed set of optional headers. It limits a file to 4 MiB, 1,000 rows and 64 columns. | The approved M08-10 preview and explicit optional-field omission must be checked on each supported browser. A renamed heading outside the fixed set is not automatically admitted. |
| Typed openPass migration JSON | The same reader accepts only `openpass-vault-migration` version 1 and rejects unknown item types or reports them separately. The [current vault guide](https://github.com/opensoft/openPass-code/blob/c3ac81fc74636b75d7a1d8fee90a23eded0c23ab/docs/standalone-vault.md#import-and-export-personal-records) limits this to current Personal records. | This is a plaintext migration file, not an encrypted Personal backup or Emergency Kit. Confirm the supported item list and exclusions in the selected client before offering it. |
| 1Password, Bitwarden and generic provider exports | A provider CSV is eligible only if its headers and fields match the admitted CSV profile. The current guide explicitly excludes 1PUX archives and native-client migration. | 1PUX and Bitwarden JSON remain unavailable without a versioned, bounded reader and separate qualification. A vendor name alone grants no compatibility. |
| Android Home Screen and native app | The browser vault has a file-input based migration control. The Android Autofill import activity is a separate credential transfer path and does not establish M08 vault import or M07 kit-output support. | Check the system picker, selected destination, background lock, private save/print path and receipt on a physical Android client at RC1. No downloads-folder scan or picker callback may activate a kit. |
| Windows and Linux native apps | The browser migration slice is documented; native-client migration remains separate in the current vault guide. | Qualify each native picker, export destination and verified output independently. Do not infer native support from the browser. |
| Emergency Kit and encrypted Personal backup | The [current guide](https://github.com/opensoft/openPass-code/blob/c3ac81fc74636b75d7a1d8fee90a23eded0c23ab/docs/standalone-vault.md#set-up-and-use-an-emergency-kit) documents an activated browser kit and the codebase has a separate encrypted backup path. | M07-09 requires proof that the selected phone can privately save, print or verify a readable kit copy. A kit, migration JSON and backup have different admission and recovery rules. |
| Apple clients | Apple qualification is deferred to a future release. | No Android, Windows, Linux or Chromium result establishes Apple support. |

The approved CSV profile v1 allows optional title and notes with explicit
omission after review. The current browser reader recognizes `Title` or `Name`
but treats a populated unrecognized column such as notes as unsupported, as
the [current guide](https://github.com/opensoft/openPass-code/blob/c3ac81fc74636b75d7a1d8fee90a23eded0c23ab/docs/standalone-vault.md#import-and-export-personal-records)
states. Its file selection starts the import operation; it is not evidence of
the M08-10 local mapping preview and user confirmation. Keep the fuller design
unavailable until an admitted reader and client-specific evidence exist.

The [M07-09 private-output case](specs/mobile-onboarding/spec.md#scenario-m07-09-handle-missing-private-output)
and [M08-10 format-list case](specs/mobile-onboarding/spec.md#scenario-m08-10-check-the-local-format-list)
remain open for observed outcomes. Task 2.3 cannot close from source inspection
alone. The physical non-Apple user test is deferred to RC1; this comparison
does not change that gate.
