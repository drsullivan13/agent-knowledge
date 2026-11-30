## Compare requested and agreed Saturday care on the same iPhone
**Date:** 2026-11-30
**Context:** HarborMobile, native Plan, synthetic saved-week fixtures
**Tags:** harbor, swiftui, first-week, receipts, usability, xcuitest

### Problem / Observation

The week-list response can identify a next shift without providing its agreed interval or confirming office. An inquiry receipt only records outreach. Reusing either as booking evidence gives a family an unreliable answer about Saturday.

### Resolution / Insight

Compare the same family, office, day and window in the waiting and booked fixtures. Inspect the actual case's per-shift status, office evidence and agreed interval in Plan and Week details. Keep the separate uncertain-delivery check exercising status lookup on the original request.

### Commands / Code

From HarborMobile with a booted iPhone simulator:

```sh
export DEVELOPER_DIR=/Applications/Xcode.app/Contents/Developer
xcodebuild -scheme Harbor -destination 'platform=iOS Simulator,name=iPhone 17' -parallel-testing-enabled NO \
  -only-testing:HarborUITests/HarborUITests/testSaturdayCoverageBeforeAndAfterOfficeConfirmation \
  -only-testing:HarborUITests/HarborUITests/testUncertainDeliveryOffersOnlyStatusLookup test
```

The Saturday test uses the saved-week fixture with HARBOR_UI_SAVED_WEEK_REPLY_TIMING set to saturday-waiting and saturday-confirmed. Both resolve Senior Helpers Madison from the captured directory without contacting an office.
