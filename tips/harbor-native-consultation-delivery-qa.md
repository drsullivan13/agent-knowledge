## Verify native consultation delivery and ambiguous receipts
**Date:** 2026-11-29
**Context:** HarborMobile, SwiftUI, XCTest
**Tags:** iOS, consultation, receipt, status, simulator

### Problem / Observation

A timeout after an office send leaves two possible outcomes. Creating a new ticket or enabling a second send can duplicate outreach. Office readiness is independent of whether an individual inquiry entered delivery.

### Resolution / Insight

Use public prepare_consultation with only office and ZIP for readiness. Issue the personalized ticket only after Send with Harbor. Keep its handle for consultation_status and require a confirmed sent receipt. Fail the synthetic UI fixture if a second send occurs during status recovery. Only a fresh status result of ready can support an explicit same-ticket retry.

### Commands / Code

From HarborMobile, boot an iPhone simulator and supply its UDID as HARBOR_SIM_ID. The fixture intercepts every network request.

```sh
DEVELOPER_DIR=/Applications/Xcode.app/Contents/Developer xcodebuild -project Harbor.xcodeproj -scheme Harbor -destination "id=$HARBOR_SIM_ID" -parallel-testing-enabled NO -only-testing:HarborUITests/HarborUITests/testDirectSendShowsCarrierReceipt -only-testing:HarborUITests/HarborUITests/testDirectSendPausedLeavesAssistantAvailable -only-testing:HarborUITests/HarborUITests/testUncertainDeliveryOffersOnlyStatusLookup test
```

The website MCP now checks delivery configuration when preparing an inquiry for a ZIP-covered office. Its anonymous call forwards only provider_id and zip to the delivery service. An upstream preview must match both fields and published coverage before its status is trusted. A timeout or mismatched office leaves delivery unknown and the local draft available. A disabled email route has no send tool. Run the regression from the website checkout:

```sh
node_modules/.bin/tsx --test tests/mcp-public-consultation.test.ts tests/mcp-server.test.ts
```

The readiness request works before login. Test the guest state in the selected office’s editor using the paused and ready fixtures; only the ready state should offer sign-in to send. Run from the iOS checkout:

```sh
DEVELOPER_DIR=/Applications/Xcode.app/Contents/Developer xcodebuild -project Harbor.xcodeproj -scheme Harbor -destination "id=$HARBOR_SIM_ID" -parallel-testing-enabled NO -only-testing:HarborUITests/HarborUITests/testGuestCanContactMadisonWhenEmailIsPaused -only-testing:HarborUITests/HarborUITests/testGuestCanSignInWhenOfficeEmailIsReady test
```
