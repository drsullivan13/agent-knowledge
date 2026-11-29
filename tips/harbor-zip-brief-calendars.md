## Check a ZIP-specific handoff against the family-facing directory
**Date:** 2026-11-29
**Context:** Harbor iOS care brief
**Tags:** ios, directory, ZIP, intake, scheduling

### Problem / Observation
The general consultation calendars have their own office catchments. Appending them to every localized brief can imply local coverage even when the matching office list is empty.

### Resolution / Insight
Build each ZIP brief from the displayed service-area matches. Include a curated calendar only when its host matches a listed office’s official website. Use Provider.consultationURL for branch-specific inquiry links, and keep them distinct from confirmed bookings. This validator is shared by the profile and handoff.

### Commands / Code
```sh
DEVELOPER_DIR=/Applications/Xcode.app/Contents/Developer TEST_RUNNER_HARBOR_LIVE_DIRECTORY_QA=1 xcodebuild -scheme Harbor -destination 'platform=iOS Simulator,name=iPhone 17' -parallel-testing-enabled NO -only-testing:HarborUITests/HarborUITests/testChathamGuestCanCompareOfficesAndInspectProfile test
```
The test looks for the local intake link without calling the office and checks that unrelated calendars are absent.
