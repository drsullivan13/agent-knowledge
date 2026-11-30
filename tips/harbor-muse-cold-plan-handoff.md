## Test a public office handoff from a cold Plan launch
**Date:** 2026-11-30
**Context:** Harbor iOS care weeks and Muse directory research
**Tags:** iOS, Muse, directory, QA

### Problem / Observation

A Today search fills CareStore.providers. Running it before a Plan test can hide that the selected Madison office is missing from the bundled catalog on a new device.

### Resolution / Insight

Start on Plan with searchZIP false. Use HarborAccountIDs.canonical to restrict the lookup to a public NJ registration, then resolve it by exact ID using the injected directory client. A nonempty private field can still contain arbitrary text. Check that an unsupported value makes zero directory requests. Paste the outgoing prompt back into a fixture field and compare the entire string. The ZIP and office registration belong in the Muse research prompt. The private care-week reference belongs only in a signed status request.

### Commands / Code

From the iOS checkout on a Mac with an iPhone 17 simulator:

```sh
DEVELOPER_DIR=/Applications/Xcode.app/Contents/Developer xcodebuild test -project Harbor.xcodeproj -scheme Harbor -destination 'platform=iOS Simulator,name=iPhone 17' -parallel-testing-enabled NO -only-testing:HarborUITests/HarborUITests/testSavedWeekMuseCopiesOnlyPublicOfficeResearchWhenAppIsUnavailable
```
