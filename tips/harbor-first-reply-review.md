## Rehearse a first office reply alongside an earlier visit reminder
**Date:** 2026-11-30
**Context:** Harbor Friday discharge case projection
**Tags:** Harbor, PostgreSQL, Deno, iOS

### Problem / Observation

The stored case reminder represents a visit check. Before any visit is booked it can be null. It cannot independently tell the family when Harbor checks an unanswered inquiry.

### Resolution / Insight

Take the earliest applicable stored reminder, sent-office review deadline, and quote follow-up check. Preserve the specific office deadline when another event comes first. Leave a queued initial inquiry without an office deadline. Exercise a wrong-day reply alongside a pending approved office and compare list, detail and assistant. The migration replaces the case projection in place and preserves its grants.

### Commands / Code

Run from the iOS repository with agent-browser on PATH to include the office form:

```sh
deno test --no-lock --allow-net=127.0.0.1 --allow-read --allow-run=agent-browser scripts/first-week-qa
```

On iOS, even a nonempty local provider cache can contain only a brand name. Resolve a pending office by its exact public ID, prefer the resolved branch while that ID still matches, and retain the cached name during a lookup failure. To exercise the cold Plan path, run:

```sh
DEVELOPER_DIR=/Applications/Xcode.app/Contents/Developer xcodebuild -scheme Harbor -destination 'platform=iOS Simulator,name=iPhone 17' -parallel-testing-enabled NO -only-testing:HarborUITests/HarborUITests/testSavedWeekShowsOneOfficeReviewUnlessAnotherUpdateIsEarlier test
```
