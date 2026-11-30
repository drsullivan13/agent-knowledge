## Reopen a booked shift with an empty directory cache
**Date:** 2026-11-30
**Context:** Harbor iOS, SwiftUI and first-week bookings
**Tags:** Harbor, office identity, simulator, first week

### Problem / Observation

Opening Plan directly could show a booked shift with no office name. The directory results loaded by browsing Find Care do not necessarily contain the office on the booking.

### Resolution / Insight

Resolve the booked shift’s provider_id through CareStore.publicOffice(id:), use catalogueName, and key the result by that office ID across refreshes. A preferred office and a pending responder can differ from the booked office.

### Commands / Code

From the iOS repository with the simulator booted:

```sh
DEVELOPER_DIR=/Applications/Xcode.app/Contents/Developer xcodebuild -scheme Harbor -destination 'platform=iOS Simulator,name=iPhone 17' -parallel-testing-enabled NO -only-testing:HarborUITests/HarborUITests/testBookedVisitShowsItsCatalogueOfficeWithAColdCacheAndAfterRefresh test
```
