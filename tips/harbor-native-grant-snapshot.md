## Verify native assistant access after a lost reply
**Date:** 2026-11-29
**Context:** Harbor iOS, SwiftUI, family assistant settings
**Tags:** harbor, ios, oauth, replay, receipts

### Problem / Observation

A previous successful connector check can remain visible after a grant expires. A failed response to an end-access request can also mask a successful server-side change.

### Resolution / Insight

Use the current family access RPC for the active list and the separate historical receipt RPC for the prior check. Display when the active list was read. In the test fixture, apply the revocation before returning HTTP 503, then refresh the authoritative list. Check that the chosen client disappears while the sibling client and the earlier receipt remain. Put the simulated failure only in a debug URLProtocol scenario.

### Commands / Code

From the iOS project directory, using a booted simulator UUID in SIM_ID:

```sh
DEVELOPER_DIR=/Applications/Xcode.app/Contents/Developer xcodebuild -scheme Harbor \
  -destination "platform=iOS Simulator,id=$SIM_ID" -parallel-testing-enabled NO \
  -only-testing:HarborUITests/AssistantConnectionsTests test
```
