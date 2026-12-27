# Implementation plan · 003 Employee custody

## Summary
Extend the standalone organization directory with opt-in Employee destinations. Use separate, online-only company storage. Authorize every operation using current session, organization, travel and provider assurance. Bind the first recovery wrap before publishing a revision.

## Technical Context
Node 24, strict TypeScript, SQLite, Web Crypto and the existing HTTPS vault client. Disposable local HTTPS and SQLite tests run independently of QA.

## Constitution Check
Bind issuer, tenant, principal, organization, destination and revision to the operation. Keep keys in a protected file boundary outside the database. Permit human access only. Commit protected audit and custody mutations together before release. Preserve the separate Personal, broker and wallet paths. Repeat authorization after body reads. No production or migration approval is implied.

## Project Structure
The spec leg holds this feature and its acceptance matrix. The code leg contains company policy, envelope verification, transactional storage and an Employee web client under src/human-vault. Tests live under tests/acceptance and tests/browser.

## Complexity Tracking
Each revision has a new data key. A per-business key ring permits recovery across key changes. One transaction per transfer bounds failures. Explicit company grants follow current membership. Retain old keys until all protected revisions have been accounted for.
