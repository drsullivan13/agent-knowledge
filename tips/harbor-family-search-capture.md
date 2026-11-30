## Record signed-in directory search and assistant handoff
**Date:** 2026-11-30
**Context:** Harbor iOS physical-device XCUITest with deterministic public directory results
**Tags:** harbor, xcuitest, fixtures, directory, assistant

### Problem / Observation
The saved-week exact-office fixture deliberately returns HTTP 503 for /api/search. A signed-in UI test can reach the account and still fail on ZIP search. Also, signing in to Harbor on the phone does not automatically authorize the private ChatGPT connector.

### Resolution / Insight
For signed-in search, inject the directory response with the direct-sent account scenario, omit HARBOR_UI_SAVED_WEEK_OFFICE, and use the top-right Harbor account accessibility label. Allow the physical ChatGPT client to request its own authorization. Record the actual approval result before claiming a connected account.

### Commands / Code
```swift
app.launchEnvironment["HARBOR_UI_DIRECTORY_FIXTURE"] = try String(contentsOf: fixtureURL, encoding: .utf8)
app.launchEnvironment["HARBOR_UI_HANDOFF_FIXTURE"] = "direct-sent"
app.launch()
app.textFields["directoryZIP"].tap()
app.textFields["directoryZIP"].typeText("07928")
app.buttons["directorySearch"].tap()
XCTAssertTrue(app.buttons["provider-north-jersey-hp-hp0104400"].waitForExistence(timeout: 12))
```
